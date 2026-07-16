# Chapter 10 — Mapping Data Flow: Code-Free Transformation at Spark Scale

> **Part II — Azure Data Factory: Core Concepts**
>
> Copy Activity handles the "E" and "L" of ELT. **Data Flow** — specifically **Mapping Data Flow** — is ADF's answer to the "T": a visual, drag-and-drop canvas that **compiles to Spark and executes on Spark clusters behind the scenes**, without you writing a single line of code. This chapter builds a real transformation chain (select → filter → conditional split → derived column → aggregate → sink) and explains the Spark-cluster mechanics that make it work.

---

## 10.1 Concept Overview

### Definition
A **Mapping Data Flow** is a visually authored data transformation pipeline within ADF. You connect **transformation blocks** (Source → Select → Filter → Join → Aggregate → … → Sink) on a canvas; at execution time, ADF translates this graph into a **Spark job** and runs it on ephemeral Azure Integration Runtime compute (or a Databricks-backed runtime, depending on configuration) — entirely managed, no cluster administration on your part.

### Why it exists / problems it solves
Not every team member who needs to understand or build a transformation is a Spark/Python engineer. Data Flow makes non-trivial transformations — filtering, joins, aggregations, even window functions — **accessible via GUI**, while still executing at genuine Spark scale. It is explicitly **not a replacement for hand-written Spark/PySpark** (Databricks, Part V) — it is a complementary tool for scenarios where code-free, visually transparent logic is the better fit (e.g., collaborating with non-technical stakeholders, rapid prototyping, simpler transformation chains).

### Real-world analogy
Data Flow is to Spark what a visual circuit-diagram tool is to writing raw assembly: the underlying execution is the same powerful engine, but the authoring surface trades some low-level control for accessibility and instant comprehensibility — a non-technical stakeholder can look at "Source → Filter → Aggregate → Sink" and understand exactly what happens to their data, without reading code.

---

## 10.2 Deep Technical Explanation — How Data Flow Executes

### The Spark cluster underneath
When you build a Data Flow, nothing actually *runs* until a Spark cluster is provisioned. ADF surfaces this through **Data Flow Debug** mode:
- Toggle **Data Flow Debug** on → ADF spins up a live (billable) Spark cluster dedicated to interactive preview, typically taking **1–2 minutes** to become ready.
- **Time to Live (TTL)** — a setting controlling how long that debug cluster stays warm after your last interaction (the course sets it to **1 hour**) — avoiding a fresh cold-start every time you tweak a transformation.
- Only once the cluster shows **green/ready** can you preview data at each transformation step.
- In **production** (non-debug) runs, the pipeline provisions its own Spark compute per run (governed by the Data Flow activity's **Integration Runtime** and core-count/compute-type settings) — this is why Data Flow activities in Monitor typically take noticeably longer (tens of seconds to minutes) than simple Copy Activities: cluster spin-up and Spark job execution time are both included.

### Schema import ("Import projection")
When you attach a Source to a Data Flow, **Import projection** infers the schema (column names + data types) from a sample of the actual data — conceptually identical to **PySpark's `inferSchema` option** (Part V) — Spark examines the data and decides types (string, short, timestamp, etc.) automatically. You can always override any inferred type manually.

```mermaid
flowchart LR
    subgraph Authoring["Design time (you)"]
        A["Drag transformation blocks<br/>on the Data Flow canvas"]
    end
    subgraph Debug["Data Flow Debug (interactive)"]
        B["Ephemeral Spark cluster<br/>(1-2 min startup, TTL keeps it warm)"]
    end
    subgraph Production["Pipeline run (scheduled/triggered)"]
        C["Spark cluster provisioned per run<br/>via Integration Runtime"]
    end
    A --> B
    A --> C
    B -->|"data preview at each step"| A
    C -->|"executes full transformation graph"| Sink[("Sink dataset")]
```

---

## 10.3 The Transformation Toolbox

Clicking **+** after any transformation step opens a categorized library. Key categories and the transformations this chapter's lab uses:

| Category | Transformations available | This chapter demonstrates |
|---|---|---|
| **Schema modifier** | Select, Derived Column, Aggregate, Pivot/Unpivot, Rank, Window (yes — **window functions**, fully supported code-free) | Select, Derived Column, Aggregate |
| **Row modifier** | Filter, Sort, Alter Row | Filter, Alter Row |
| **Multiple inputs/outputs** | Join, Conditional Split, Union, Lookup, Exists | Conditional Split |
| **Destination** | Sink | Sink |

### Select — projecting/dropping columns
**Select** controls which columns survive into the next step — remove unneeded columns (e.g., `loyalty_card`, `quantity`, `credit_card`, `cost` in the course's example) by selecting them and clicking **Delete**. Functionally equivalent to a SQL `SELECT col1, col2, ...` or PySpark's `.select()`/`.drop()`.

### Filter — row-level conditions
**Filter** keeps only rows matching a boolean expression, built via the **Expression Builder** (a rich, schema-aware formula editor — click any column to insert its reference, browse function categories). Example: `customerID != 12` removes all rows for that customer. Equivalent to SQL `WHERE` / PySpark `.filter()`.

### Conditional Split — branching a stream into multiple outputs
**Conditional Split** divides one incoming data stream into **multiple named output streams**, each defined by a condition, evaluated top-to-bottom with a catch-all default for whatever matches none of the explicit conditions.

**Example — splitting by payment type:**
| Stream name | Condition | Behavior |
|---|---|---|
| `Visa` | `payment == 'Visa'` | Rows where payment is Visa |
| `Mastercard` | `payment == 'Mastercard'` | Rows where payment is Mastercard |
| `MX` | *(no condition — default)* | Everything not matching the above (American Express and anything else) — catches all remainder rows |

```mermaid
flowchart LR
    Src["Incoming stream"] --> CS{"Conditional Split"}
    CS -->|"payment == 'Visa'"| Visa["Visa stream"]
    CS -->|"payment == 'Mastercard'"| MC["Mastercard stream"]
    CS -->|"default (else)"| MX["MX stream (catch-all)"]
```

> ⚠️ **Preview gotcha:** the Data Preview pane only shows *one* output stream at a time — you must explicitly select which output stream to preview (a dropdown above the preview grid); otherwise you'll see the same (often the first/default) stream repeatedly and wrongly conclude the split isn't working.

### Derived Column — transform or add a column
**Derived Column** either **overwrites an existing column** (pick its name from the dropdown) or **creates a new one** (type a new name) using an expression. Common use: null-handling.

**Example — replacing nulls with a sentinel value:**
```
payment = coalesce(payment, 'N/A')
```
`coalesce(value, default)` returns `value` if it's non-null, else `default` — exactly like SQL's `COALESCE()`. Applied here because the `MX` catch-all stream's condition-less definition can surface `NULL` payment values for rows that matched no explicit branch; `coalesce` replaces those nulls with a readable `'N/A'` sentinel instead of leaving them blank.

### Aggregate — GROUP BY, code-free
**Aggregate** performs a SQL-style `GROUP BY` with one or more aggregate functions.

**Example:**
```
Group by:   customerID
Aggregate:  max(productID)  AS  max_product_id
```
Equivalent SQL: `SELECT customerID, MAX(productID) AS max_product_id FROM t GROUP BY customerID;` Any standard aggregate function is available (sum, avg, min, max, count, collect, etc.) via the same Expression Builder.

### Alter Row — declaring insert/update/upsert/delete intent
**Alter Row** exists specifically for **database/warehouse sinks** that support row-level operations beyond plain append — it tags each row with an intended operation (**Insert If**, **Update If**, **Delete If**, **Upsert If**), each driven by its own boolean expression.

**Pattern for "always insert everything" (a pure append sink, like a flat file):**
```
Insert if: 1 == 1        (or any tautology, e.g. true() )
```
Any expression that always evaluates true marks every row for insertion — used here because the sink is a flat CSV file, not a database, so Alter Row is arguably optional, but the course models it as a **best-practice habit** before any sink, since **switching a sink type later** (e.g., from a file to a SQL table) then already has the row-operation semantics in place.

> 📌 **When Alter Row genuinely matters:** writing to Azure SQL DB, Synapse dedicated pools, or Delta Lake tables where **Insert/Update/Upsert/Delete** must be explicitly distinguished (e.g., an SCD Type 1/2 pattern, covered in Part III) — that's where Alter Row's conditions do real work, not just default-true busywork.

### Sink — writing the result
**Sink** is the terminal node: pick/create a Dataset (here, a new folder `reporting/dataflows`), and — as with Copy Activity — leaving the file name unset lets Spark auto-generate output using its native naming convention.

---

## 10.4 Understanding Spark's Output File Naming

When a Data Flow (or any Spark job) writes output **without an explicit file name**, it produces files like:
```
part-00000-<uuid>.csv
_SUCCESS
```
- **`part-0000N-...`** — Spark's native **partitioned output** naming; a distributed job writes one (or more) part-files per internal partition/executor rather than a single monolithic file, even if the visual result is "one CSV."
- **`_SUCCESS`** — an empty marker file Spark writes **only if the entire job completed without error** — a machine-checkable "this output is complete and trustworthy" signal, commonly used by downstream orchestration to verify a write finished before consuming it.

> 💡 **Beyond the transcript:** this partitioned-output behavior is a fundamental Spark characteristic (not ADF-specific) — the same naming pattern appears in Databricks (Part V) and any Spark-based writer. Downstream consumers reading "the folder," not "a specific file," handle this transparently; consumers expecting exactly one file need an explicit repartition/coalesce step or a post-processing rename.

---

## 10.5 Full Worked Example

```mermaid
flowchart TD
    Source["Source: reporting/*.csv<br/>(Import projection = infer schema)"] --> Select["Select<br/>drop: loyalty_card, quantity,<br/>credit_card, cost"]
    Select --> Filter["Filter<br/>customerID != 12"]
    Filter --> CS{"Conditional Split<br/>on payment"}
    CS -->|Visa| VisaStream["Visa stream"]
    CS -->|Mastercard| MCStream["Mastercard stream"]
    CS -->|default| MXStream["MX stream (nulls possible)"]
    MXStream --> Derived["Derived Column<br/>payment = coalesce(payment,'N/A')"]
    Derived --> Agg["Aggregate<br/>GROUP BY customerID<br/>MAX(productID)"]
    Agg --> Alter["Alter Row<br/>Insert if: 1==1"]
    Alter --> Sink["Sink: reporting/dataflows/<br/>(auto-named part files + _SUCCESS)"]
```

**Result after Debug:** the sink folder contains Spark's `part-00000-*.csv` and `_SUCCESS`; opening the part file shows exactly the two columns (`customerID`, `max_product_id`) from the Aggregate step.

---

## 10.6 Real Project Examples

| Industry | Data Flow usage |
|---|---|
| **Healthcare** | Conditional Split routing claims by payer type; Aggregate computing per-provider visit counts for compliance dashboards — all reviewable by non-technical compliance analysts via the visual canvas. |
| **Banking** | Filter + Derived Column cleaning transaction feeds (null-account handling, currency-code normalization) before an Alter Row upsert into a Synapse dedicated pool fact table. |
| **Retail** | Conditional Split by payment method (exactly this chapter's example) feeding separate reconciliation pipelines per card network; Aggregate for daily per-store revenue rollups. |
| **Manufacturing** | Aggregate computing per-machine average cycle time from sensor exports; Derived Column flagging out-of-tolerance readings before writing to a quality-control sink. |

---

## 10.7 Interview Preparation

### Beginner
**Q1. What is a Mapping Data Flow? ⭐⭐⭐**
A visually authored, code-free transformation pipeline in ADF that compiles to and executes as a Spark job on managed compute — no manual cluster administration, no code required.

**Q2. Name three Data Flow transformations and their SQL equivalents. ⭐⭐**
Select ≈ `SELECT`/column drop; Filter ≈ `WHERE`; Aggregate ≈ `GROUP BY` with aggregate functions.

**Q3. What does "Import projection" do?**
Infers column names and data types from sample data — the Data Flow equivalent of PySpark's `inferSchema`.

### Intermediate
**Q4. Why does output land as multiple `part-*` files instead of one CSV? ⭐⭐**
Spark writes output per internal partition/executor in a distributed job; this is standard Spark behavior, not an ADF quirk, and appears identically in Databricks.

**Q5. What is `_SUCCESS` and why does it matter operationally?**
An empty marker file Spark writes only on full job success — downstream systems can check for its presence before trusting/reading the output folder, avoiding partial-write consumption.

**Q6. When is Alter Row actually necessary vs. just a formality? ⭐⭐**
Necessary when the sink is a database/warehouse/Delta table requiring explicit Insert/Update/Upsert/Delete semantics (e.g., SCD patterns); a formality (an always-true "Insert if") when the sink is a plain append-only file.

**Q7. What does Data Flow Debug's "Time to Live" control?**
How long the interactive debug Spark cluster stays warm after your last action, avoiding a fresh 1–2 minute cold start on every small edit.

### Senior / Architecture
**Q8. When would you choose Data Flow over hand-written Databricks/PySpark, and vice versa?**
Data Flow: simpler transformation chains, need for transparency to non-technical stakeholders, faster initial development, teams without deep Spark expertise. PySpark/Databricks: complex custom logic, fine-grained performance tuning, ML integration, reusable libraries/testing frameworks, and scenarios needing version-controlled code review at the line level rather than a visual diff.

**Q9. Why can Data Flow activities take significantly longer in Monitor than a comparable Copy Activity?**
Each production run provisions its own Spark compute (cold start) and executes a full Spark job graph — cluster spin-up alone can dominate a small dataset's total runtime, unlike Copy Activity which uses lighter-weight, faster-starting Integration Runtime compute.

**Q10. How would you handle a Conditional Split scenario needing more than a simple string equality (e.g., date ranges, multiple AND/OR conditions)?**
The Expression Builder supports the full ADF/Spark-SQL-like expression language — compound boolean logic (`&&`, `||`), date functions, numeric comparisons — condition complexity is not limited to equality checks.

### Tricky
**Q11. "I built a Conditional Split into three streams but the preview keeps showing the same data for all three."** You must explicitly select which output stream to preview via the dropdown above the preview grid — it does not auto-switch.
**Q12. "Does Data Flow require Data Flow Debug to be on to run in production?"** No — Debug mode is only for **interactive authoring/preview**; production (triggered) runs provision their own execution compute independent of whether Debug was ever toggled on during authoring.

---

## 10.8 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| Can't preview data at any step | Data Flow Debug not turned on, or still starting | Toggle Debug on; wait for the green ready indicator (1–2 min) |
| Conditional Split preview looks wrong/identical across streams | Wrong output stream selected in the preview dropdown | Explicitly pick the stream you intend to inspect |
| Nulls appear in a catch-all split stream | Rows matched no explicit condition, default stream carries them with missing values | Add a Derived Column with `coalesce()` (or similar) to sanitize |
| Output is many small files, not one | Native Spark partitioned-write behavior | Expected; consume the folder, or add a coalesce/repartition step if a single file is truly required |
| Alter Row seems to do nothing | Sink is a plain file (append-only); Alter Row semantics only bind meaningfully to DB/warehouse/Delta sinks | Understand it's a no-op-equivalent for file sinks; still fine as a habit |
| Debug cluster keeps restarting mid-session | Time to Live too short for your working pace | Increase TTL (e.g., to 1 hour) during active development |

---

## 10.9 Best Practices

- **Name every transformation step meaningfully** (`FilterRows`, `SplitByPayment`, not default auto-names) — Data Flow graphs get visually dense fast.
- **Always explicitly select the output stream** when previewing after a Conditional Split.
- **Use Alter Row consistently before every sink**, even file sinks — it costs nothing and future-proofs the pipeline if the sink target ever changes to a database.
- **Set a sensible Debug TTL** for your session length, but remember debug clusters are billable — turn Debug off when stepping away for a long break.
- **Treat Data Flow as complementary to, not a replacement for, PySpark/Databricks** — pick based on audience (technical vs. non-technical stakeholders), transformation complexity, and need for testable/version-controllable code.

---

## 10.10 Revision Notes

### Key takeaways
1. Mapping Data Flow = visual, code-free transformations that **compile to and run on Spark**.
2. Debug mode needs a live (billable) Spark cluster (1–2 min startup; TTL keeps it warm) — production runs provision compute independently per pipeline run.
3. Core transformations: **Select** (project/drop), **Filter** (row condition), **Conditional Split** (branch into named streams + default), **Derived Column** (transform/add, e.g. `coalesce`), **Aggregate** (GROUP BY), **Alter Row** (Insert/Update/Upsert/Delete intent — matters for DB/warehouse sinks).
4. Spark writes output as multiple `part-*` files + a `_SUCCESS` marker — standard distributed-write behavior, not an ADF quirk.
5. Data Flow is complementary to hand-written Spark (Databricks), not a replacement — pick per audience and complexity.

### Cheat sheet
```
Debug cluster   : toggle Data Flow Debug, ~1-2 min start, TTL keeps warm
Select          : drop/keep columns          ~ SQL SELECT
Filter          : row-level boolean          ~ SQL WHERE
Conditional Split: branch stream, default catch-all
Derived Column  : coalesce(col,'N/A')        transform/add column
Aggregate       : GROUP BY + agg func        ~ SQL GROUP BY
Alter Row       : Insert/Update/Upsert/Delete If  (matters for DB/Delta sinks)
Sink output     : part-00000-*.csv + _SUCCESS (Spark native)
```

### Flashcards
| Q | A |
|---|---|
| What does Data Flow compile down to? | A Spark job |
| Setting that keeps the debug cluster warm? | Time to Live (TTL) |
| Transformation equivalent to SQL WHERE? | Filter |
| Transformation that branches a stream by condition? | Conditional Split |
| Function to replace nulls in Derived Column? | `coalesce(col, default)` |
| File marking a fully successful Spark write? | `_SUCCESS` |
| Activity needed for DB upsert semantics before a sink? | Alter Row |
| Is Data Flow a PySpark replacement? | No — complementary, audience/complexity dependent |

### Quick revision (30 seconds)
Mapping Data Flow = drag-and-drop transformations that compile to real Spark jobs; Debug mode needs a warm (billable) cluster. Chain: Select (drop columns) → Filter (row condition) → Conditional Split (branch + default) → Derived Column (`coalesce` for nulls) → Aggregate (GROUP BY) → Alter Row (Insert/Update/Upsert/Delete — matters for DB sinks) → Sink (writes `part-*` files + `_SUCCESS`). It's a complement to PySpark/Databricks, chosen for transparency and speed on simpler chains. Next: Triggers (Schedule vs. Tumbling Window vs. Storage Event) and the Set Variable activity for storing intermediate values across a pipeline.
