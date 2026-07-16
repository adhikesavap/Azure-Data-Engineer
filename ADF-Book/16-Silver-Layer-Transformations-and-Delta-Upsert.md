# Chapter 16 — Building the Silver Layer: Data Flow Transformations & the Delta Lake Upsert Pattern

> **Part III — Azure Data Factory: Real Project & Advanced Patterns**
>
> With bronze populated (Chapters 12–14), this chapter builds **silver** — the cleaned, conformed, business-rule-applied layer of the medallion architecture — entirely inside ADF **Mapping Data Flow**. It covers a full toolbox of practical transformations (rename, uppercase/lowercase, regex replace, type casting, string splitting) and, critically, **how to actually write upserted data into Delta Lake from a no-code Data Flow** — the single most valuable technical capability in this chapter.

---

## 16.1 The Medallion Architecture Recap (Applied)

| Layer | Purpose | This project's implementation |
|---|---|---|
| **Bronze** | Land raw data as-is, minimal/no validation | SQL, on-prem files, GitHub JSON — copied verbatim (Chapters 12–14) |
| **Silver** | Clean, conform, rename, type-cast, deduplicate, apply business-required schema | This chapter — Data Flow transformations + Delta Lake upsert |
| **Gold** | Aggregate into business-consumable views / star schema | Next chapter — aggregated "business views" |

> 📌 **Myth-busting note the course insists on:** the idea that "real data engineers only prove themselves on messy/garbage data" is called out explicitly as an industry-hype falsehood. **Schema-consistency and adaptability to change** — not the data's inherent messiness — are what actually differentiate skilled data engineers. Clean, well-governed source data (SQL databases, business-mapped requirements) is the *normal* professional reality, not a lesser challenge.

---

## 16.2 Silver-Layer Transformation Toolbox — Worked Examples

Building on Chapter 10's transformation vocabulary, this project's silver layer applies a concrete sequence of realistic operations across four sources (`dim_airline`, `dim_flight`, `dim_passenger`, `fact_bookings`, `dim_airport`):

### Import Projection — the prerequisite everyone forgets
Before *any* transformation referencing column names, you must click **Import projection** on the source. Skipping this is the single most common "why can't I see my columns" mistake in Data Flow — the schema simply hasn't been read yet.

### Uppercase/Lowercase via Derived Column
```
Derived Column: country = upper(country)
Derived Column: airport_name = lower(airport_name)
```
`upper()`/`lower()` are standard string functions in the Expression Builder — pick the function, then insert the target column from **Input schema** into its argument.

### Renaming & Dropping Columns via Select
The **Select** transformation both renames (type a new name next to the existing column) and removes columns (delete the mapping). Example: `gender` → renamed to `gender_flag`; `departure_time` → renamed to `departure_timestamp`.

### Value Replacement via `regexReplace()`
To convert coded values (`M`/`F`) into readable labels, apply **two sequential Derived Column steps** (Data Flow's expression model doesn't support multiple simultaneous replacements on one column within a single step in this pattern):
```
Derived Column 1: gender_flag = regexReplace(gender_flag, 'M', 'male')
Derived Column 2: gender_flag = regexReplace(gender_flag, 'F', 'female')
```
`regexReplace(string, pattern, replacement)` — regex-based find/replace. **A genuine trade-off worth naming in interviews:** low-code visual tools require *more visible steps* than equivalent code (each replacement is its own canvas node) — but that same verbosity is exactly what makes the pipeline's logic **inspectable step-by-step** by anyone reviewing it, technical or not.

### Row Filtering via Filter, with Compound Conditions
```
Filter: age > 25
```
Compound conditions use the `&&` (AND) operator directly in the expression:
```
age > 25 && country != 'Mexico'
```
(Demonstrated, then removed — the course is explicit this was purely illustrative, not a real business rule.)

### Extracting a Substring via `split()` + List Indexing
**Goal:** derive a `first_name` column from a `full_name` field like `"John Smith"`.
```
Derived Column: full_name_parts = split(full_name, ' ')      -- produces a LIST: ["John", "Smith"]
Derived Column: first_name      = full_name_parts[1]          -- 1-based indexing, NOT 0-based
```
> ⚠️ **A genuine, instructive live bug worth remembering:** the first attempt used `full_name_parts[0]`, expecting standard 0-based indexing (as in Python/PySpark) — it returned `null`. The working index was **`[1]`** — **ADF Data Flow's expression language uses 1-based array indexing**, unlike most general-purpose programming languages. This exact index-base mismatch is a realistic, easy-to-lose-time-on bug; know it going in rather than discovering it live.

### Type Casting via the `Cast` Transformation
```
Cast: ticket_cost -> Integer
```
**Why this matters operationally:** numeric source columns frequently arrive with **inconsistent precision** across loads (sometimes decimal, sometimes exponential notation, varying decimal places) — casting explicitly to a fixed target type (e.g., `Integer`) **normalizes this drift once, at the silver layer**, rather than letting inconsistent types propagate downstream and break every consumer differently.

### Flatten — for Nested/Hierarchical JSON (mentioned, not needed here)
The **Flatten** transformation exists specifically for **nested JSON structures** — unpacking hierarchical fields into flat columns. This project's GitHub JSON source happens to be already flat, so Flatten wasn't required, but it's the standard tool the moment a source contains nested objects/arrays.

---

## 16.3 The Delta Lake Upsert Sink — The Chapter's Core Technique ⭐⭐⭐

### Why silver needs **upsert**, not plain append
Bronze accumulates raw batches over time (Chapter 14). Silver, by contrast, should hold **one current, conformed record per business key** — if a passenger's record already exists and arrives again with updated fields, silver should **update** it; if it's genuinely new, silver should **insert** it. This is **upsert** semantics (update + insert), and it's precisely what **Alter Row + a Delta Lake sink** achieves, entirely without code.

### Step 1 — Alter Row with a pseudo-true condition
Add an **Alter Row** transformation before the sink (mandatory before any sink writing to a table-like target). Configure:
```
Insert if: 1 == 1     (or any tautology, e.g. 0 == 0)
```
**Why a pseudo-condition, not a real filter here:** Alter Row's job is to *tag* each row's intended operation (insert/update/upsert/delete) — it is **not** the place to exclude rows (that's Filter's job, applied earlier in the chain). Marking every row with an always-true condition means "every row that survived filtering upstream should be upserted" — the row-exclusion decision was already made; Alter Row now only decides *how* each surviving row is written.

### Step 2 — Sink as an Inline Dataset, format Delta
This is the pattern's pivotal, non-obvious step: **you cannot upsert into Delta Lake using a normal, pre-defined Dataset.** Instead:
1. Sink → **Dataset type: Inline** (not a saved Dataset object).
2. **Inline dataset type: Delta.**

> 📌 **What "inline dataset" means and why open table formats require it:** an **Inline Dataset** is a dataset definition created **on the fly, directly inside the Data Flow**, rather than as a separately saved, reusable Dataset object. This is specifically how ADF Data Flow integrates with **open table formats** — **Delta Lake, Apache Hudi, Apache Iceberg** — because these formats carry transactional/versioning metadata (Delta's transaction log) that a simple file-path Dataset definition doesn't model. Inline datasets exist *for exactly this class of format*; you'll see the same pattern (inline, not saved-Dataset) whenever Data Flow talks to any of these three technologies.

### Step 3 — Sink settings for the upsert
| Setting | Value / meaning |
|---|---|
| **Linked service** | The same ADLS Gen2 Linked Service used throughout |
| **Folder path** | e.g., `silver/dim_airline/` (browse to the target folder — **easy to forget**, as the course's own live mistake demonstrates: skipping this leaves the sink writing to an undefined/empty location) |
| **Allow schema drift** | If checked, new columns arriving in future runs are automatically accepted; if unchecked, **schema validation** is enforced and mismatches fail the Data Flow — directly analogous to the Copy Activity mapping-mismatch failure from Chapter 13, now at the Data Flow layer |
| **Compression type** | Typically **Snappy** — the standard, fast, moderate-ratio compression codec for Parquet/Delta in the industry |
| **Update method** | Choose **Upsert** (not plain Insert) — this activates the key-column requirement below |
| **Key columns** | The **business/primary key** used to decide insert vs. update — e.g., `airline_id` for `dim_airline`, `flight_id` for `dim_flight`, `booking_id` for `fact_bookings`. If an incoming row's key already exists in the target, it **updates**; if not, it **inserts** |
| **Partition pruning / vacuum** | Not used in this lab (no partitioning strategy needed at this data volume; vacuum — Delta's stale-file cleanup — deferred) |

```mermaid
flowchart TD
    Sources["Silver sources:<br/>dim_airline, dim_flight,<br/>dim_passenger, fact_bookings,<br/>dim_airport (from bronze)"] --> Transform["Derived Column / Select / Filter /<br/>Cast / (Flatten if nested)"]
    Transform --> AR["Alter Row<br/>Insert if: 1 == 1 (pseudo-true)"]
    AR --> Sink["Sink: Inline Dataset, type = Delta<br/>Update method: Upsert<br/>Key columns: <business key per table>"]
    Sink --> Silver[("silver/<table>/<br/>Delta table: transaction log + Parquet files")]
```

### Step 4 — Wrap the Data Flow in a pipeline, run it
Data Flows don't execute standalone — a **pipeline** with a **Data Flow activity** invokes them:
1. New pipeline (`silver_layer`) → drag **Data Flow** activity → point at the built Data Flow.
2. **Run on**: Azure Integration Runtime; **Compute type**: Small (sufficient for lab-scale data); **Verbose logging**: off (adds overhead, only needed when actively debugging).
3. **Debug dropdown — a genuine cost/performance tip:** two options —
   - **Use activity runtime** — the standard **production** choice; provisions its own Spark compute per run.
   - **Use data flow debug session** — reuses an **already-warm** interactive debug cluster (Chapter 10's TTL-governed session) — dramatically faster **while actively developing**, since it skips cold-start, but **should never be the production choice**: relying on a manually-toggled debug session in production is fragile and wasteful. Use it only to speed up iterative development; switch to "Use activity runtime" before scheduling/production.
4. Run — expect low single-digit minutes (transformation + Delta write overhead), not the ~10-second speed of a plain Copy Activity.

> ⚠️ **Cost warning, stated directly by the course:** the Data Flow Debug cluster is **"the most expensive thing in Azure Data Factory"** because it provisions and holds live virtual machines. Never leave it running idle for hours; turn it off when not actively iterating.

---

## 16.4 Real Project Examples

| Industry | Silver-layer upsert usage |
|---|---|
| **Healthcare** | Patient master records upserted by patient ID — new registrations insert, demographic updates (address, insurance) update in place, avoiding duplicate patient rows across loads. |
| **Banking** | Account dimension upserted by account number; balance/status fields refresh via update, brand-new accounts insert — critical for accurate daily snapshots without duplication. |
| **Retail** | Product catalog upserted by SKU — price/description changes update existing rows, new SKUs insert, with schema drift allowed for seasonal attribute additions (e.g., a new "holiday_tag" column). |
| **Manufacturing** | Equipment/asset dimension upserted by asset ID, with strict schema validation (drift **disallowed**) since asset metadata schema is tightly governed by maintenance systems. |

---

## 16.5 Interview Preparation

### Beginner
**Q1. What's the difference between bronze and silver in the medallion architecture? ⭐⭐⭐**
Bronze lands raw, unvalidated data as-is; silver cleans, conforms, renames, type-casts, and typically deduplicates/upserts into a business-key-aligned current state.

**Q2. What does the Cast transformation do, and why is it important in silver? ⭐⭐**
Explicitly converts a column to a target data type, normalizing inconsistent source precision/format (e.g., varying decimal formats) into one stable type downstream consumers can rely on.

### Intermediate
**Q3. Why must you use an Inline Dataset (not a saved Dataset) to write Delta Lake from Data Flow? ⭐⭐⭐**
Delta Lake (like Hudi/Iceberg) carries transactional/versioning metadata a plain file-path Dataset object doesn't model; Inline Datasets, defined directly in the Data Flow, are specifically how ADF integrates with these open table formats.

**Q4. What does Alter Row's "Insert if: 1==1" actually accomplish, given it looks like a no-op condition? ⭐⭐**
It marks every row that survived upstream filtering as eligible for the chosen write operation (here, upsert) — row exclusion belongs to Filter earlier in the chain; Alter Row's pseudo-true condition simply means "write every surviving row."

**Q5. Data Flow's array indexing bit someone using `split()` — what's the gotcha? ⭐⭐**
ADF Data Flow expressions use **1-based** array indexing, unlike 0-based indexing in Python/PySpark/most languages — `list[1]` returns the *first* element, not the second.

**Q6. "Use activity runtime" vs. "Use data flow debug session" when running a Data Flow — when does each apply?**
Debug session reuses an already-warm interactive cluster — fast, but appropriate only during active development. Activity runtime provisions fresh compute per run and is the correct, robust choice for production/scheduled execution.

### Senior / Architecture
**Q7. Design the silver-layer write strategy for five dimension/fact tables with different business keys and schema stability requirements.**
One shared Data Flow (or a small number, grouped sensibly) with per-table Alter Row (pseudo-true insert condition) → Inline Delta sink, each configured with its own **key column(s)** for upsert (e.g., `airline_id`, `flight_id`, `booking_id`) and **schema drift** toggled per table's governance needs (allow for evolving dimensions, disallow for tightly controlled fact tables).

**Q8. Why is "Allow schema drift" a governance decision, not just a technical toggle?**
Allowing drift means new columns silently propagate into silver without review — fine for low-risk dimension tables with evolving business attributes, risky for regulated/audited tables where an unreviewed new column could leak unvetted data downstream. The choice should follow data-governance policy per table, not a blanket default.

**Q9. Why not just re-run a full Copy Activity overwrite instead of upsert for silver?**
Full overwrite loses in-flight change tracking and forces reprocessing the entire dataset every run (expensive, slow, and erases the ability to distinguish "what actually changed" for downstream consumers or CDC-style processes); upsert scales with the size of the *change*, not the size of the whole table.

### Scenario / Tricky
**Q10. "Our Delta sink appears to write successfully, but the target folder is empty/wrong."** Almost certainly the sink's folder path was never set (an easy step to skip when copying a Data Flow pattern across many sources) — verify the Sink's browse/path selection explicitly for every source, as the course's own live mistake demonstrates.
**Q11. "Casting ticket_cost to Integer sometimes throws a conversion error."** Source precision/format may include values Integer casting can't cleanly represent (e.g., true fractional cents) — confirm with the business whether truncation/rounding is acceptable, or whether a Decimal type with fixed precision is actually the correct target type.

---

## 16.6 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| Columns not visible when configuring a transformation | Projection not imported on the source | Click Import projection first |
| `split()` + index returns null | Assumed 0-based indexing | Use 1-based indexing in ADF Data Flow expressions |
| Sink writes to an unexpected/empty location | Folder path never explicitly browsed/set on the Inline Delta sink | Explicitly set the folder path for every sink, especially when replicating a pattern across many sources |
| Data Flow fails with a schema mismatch | "Allow schema drift" unchecked and an unexpected column/type arrived | Decide deliberately per table: allow drift for flexible dimensions, keep validation strict for governed tables |
| Debug session painfully slow to start | Cold-starting a new debug cluster instead of reusing a warm one | Reuse "data flow debug session" during active development; still switch to "activity runtime" for production |
| Unexpectedly high Azure bill during development | Data Flow Debug cluster left running idle for hours | Turn off Debug when not actively iterating — it is explicitly the most expensive resource in ADF |

---

## 16.7 Best Practices

- **Always Import Projection before configuring column-referencing transformations** — the most-repeated "why doesn't this work" fix in Data Flow.
- **Separate filtering (Filter transformation) from write-intent (Alter Row)** — don't conflate "which rows survive" with "how surviving rows are written."
- **Use Inline Datasets, type Delta, for any Data Flow writing to an open table format** — never attempt Delta upsert via a plain saved Dataset.
- **Choose Update Method = Upsert with an explicit business key** for every silver-layer sink representing a "current state" table.
- **Set schema drift deliberately per table**, aligned with that table's actual governance requirements — not as a blanket default.
- **Reuse the Data Flow Debug session while developing; switch to "Use activity runtime" before scheduling for production.**
- **Turn off Data Flow Debug when not actively iterating** — it is the single most expensive ADF resource to leave running.

---

## 16.8 Revision Notes

### Key takeaways
1. Silver = clean, conform, type-cast, rename — using the same transformation toolbox as Chapter 10, applied with real business logic.
2. **`regexReplace()`** for value substitution; **`split()` + 1-based indexing** for substring extraction (a genuine gotcha vs. 0-based languages); **Cast** to normalize inconsistent numeric precision.
3. **Alter Row's pseudo-true condition** (`1==1`) marks every surviving row for the chosen write operation — it is not a filter.
4. **Delta Lake writes require an Inline Dataset (type Delta)**, not a saved Dataset — the same applies to Hudi/Iceberg.
5. **Upsert** (Update Method = Upsert + Key columns = business key) is how silver achieves "one current record per key," distinct from bronze's raw accumulation.
6. **Data Flow Debug is the most expensive ADF resource** — use it deliberately, switch to "Use activity runtime" for production.

### Cheat sheet
```
Import Projection      : required before referencing columns
regexReplace(col,find,replace) : value substitution
split(col,' ')[1]      : substring extraction — 1-BASED indexing!
Cast -> Integer/etc.   : normalize inconsistent numeric precision
Alter Row              : Insert if 1==1  (marks write-intent, not a filter)
Sink for Delta         : Inline Dataset, type = Delta (also: Hudi, Iceberg)
Update Method          : Upsert + Key columns = business key
Allow schema drift     : per-table governance decision
Debug run mode         : dev = data flow debug session | prod = use activity runtime
Cost warning           : Data Flow Debug = most expensive ADF resource
```

### Flashcards
| Q | A |
|---|---|
| Array indexing base in ADF Data Flow expressions? | 1-based (not 0-based) |
| Dataset type required for Delta/Hudi/Iceberg sinks? | Inline Dataset |
| What does Alter Row's `1==1` condition mean? | Mark every row for the chosen operation (not a filter) |
| Function for regex-based value replacement? | `regexReplace(string, pattern, replacement)` |
| Setting that determines insert vs. update per row? | Update Method = Upsert + Key columns |
| Most expensive resource in ADF? | The Data Flow Debug cluster |
| Correct debug mode for production Data Flow runs? | Use activity runtime (not debug session) |

### Quick revision (30 seconds)
Silver-layer Data Flow: Import Projection first, then transform (rename/select, `regexReplace` for value substitution, `split()[1]` — mind the 1-based indexing — for substring extraction, Cast to normalize numeric precision). Write with Alter Row's always-true condition marking every row, into an **Inline Dataset, type Delta**, with **Upsert** update method keyed on the business primary key — this is the only way Data Flow writes to open table formats. Use the warm debug session while developing, but switch to "Use activity runtime" for production, and turn Debug off when idle — it's the priciest resource in ADF. Next: the gold layer — aggregated business views built the same way, using Delta as the source this time.
