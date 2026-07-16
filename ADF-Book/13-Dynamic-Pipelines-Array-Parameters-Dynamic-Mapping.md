# Chapter 13 — Dynamic Pipelines: Array-of-Dictionary Parameters, Parallel For Each & Dynamic Mapping

> **Part III — Azure Data Factory: Real Project & Advanced Patterns**
>
> A pipeline that copies exactly one hardcoded file is a toy. This chapter converts the on-prem-to-lake pipeline from Chapter 12 into a **fully dynamic, metadata-driven pipeline** capable of ingesting any number of files with a single Copy Activity — the pattern every real ADF project depends on. It also covers two genuinely advanced, frequently-tested topics: **file format choice (CSV vs. Parquet) and its Java Runtime dependency**, and **dynamic column mapping** for scenarios where schema-sensitive files cannot simply be dumped "as-is."

---

## 13.1 Concept Overview — Why Hardcoded Pipelines Don't Scale

**The question that forces this chapter to exist:** if you have 100 files to ingest, do you build 100 Copy Activities? Obviously not — you build **one** Copy Activity and drive it with a **loop** whose input is a list describing every file. This is precisely the **For Each + parameterized Dataset** pattern from Chapter 9, now applied to a real ingestion scenario with a twist: instead of *discovering* the file list at runtime via Get Metadata, this chapter **supplies the list explicitly as a pipeline parameter** — useful when the exact set of files/tables to process is known in advance (e.g., a fixed set of dimension tables) rather than "whatever happens to be in this folder right now."

---

## 13.2 File Format Choice: CSV vs. Parquet ⭐⭐

When creating the **sink** Dataset for landing on-prem data into the lake, you choose a file format. Two realistic options surface immediately:

| Format | Schema-carrying? | Storage efficiency | Typical role |
|---|---|---|---|
| **CSV** | No — schema must be inferred/declared separately every time it's read | Larger (plain text) | Simple, universally readable interchange; fine for bronze/raw landing when downstream tooling expects text |
| **Parquet** | **Yes — schema is embedded in the file itself** | Much smaller (columnar, compressed) | **The standard big-data file format** — self-describing, splittable, column-pruned reads |

> 📌 **Why Parquet is "the best file format for the big data industry":** because it carries its own schema, any consuming engine (Spark, Synapse, ADF itself) knows column names and types without a separate schema-registry lookup — critical at scale when hundreds of files/tables flow through a lake with no human re-declaring structure each time.

### The Java Runtime Environment (JRE) dependency ⭐⭐⭐ (a genuine gotcha)
Writing to (or reading) **Parquet or ORC** format through a **Self-Hosted Integration Runtime** requires the **Java Runtime Environment** to be installed on the machine hosting that SHIR. Without it, the Copy Activity fails with an error resembling:
```
Runtime environment cannot be found on the self-hosted integration runtime.
It is required for parsing or writing parquet files.
Make sure Java Runtime has been installed on the Self-Hosted Integration Runtime.
```
**Why this dependency exists:** ADF's Parquet/ORC readers and writers, when running through the Self-Hosted IR, rely on a Java-based library under the hood (unlike CSV, which needs no such library). CSV has no such requirement — hence the pragmatic workaround: **land data as CSV in bronze if Java isn't installed**, and convert to Parquet/Delta later in a subsequent (silver) stage running on Azure-native compute (Data Flow / Databricks) where the Java dependency is already satisfied by the platform.

> 💡 **Real-world framing:** in production, installing JRE on the SHIR host is a one-time networking/infrastructure-team task, not something a data engineer repeats per pipeline — but knowing *why* the error occurs, and that a CSV fallback exists for prototyping, is exactly the kind of practical judgment interviewers probe for.

---

## 13.3 Building the Dynamic Pipeline

### Step 1 — Parameterize both Datasets
As in Chapter 9, both the source and sink Datasets get a string parameter (e.g., `p_filename`) wired via `@dataset().p_filename`, with no static file name left hardcoded.

### Step 2 — Declare a pipeline-level array parameter carrying a list of dictionaries
Rather than looping over a *discovered* array (Get Metadata's `childItems`), this scenario **declares the file list explicitly** as a pipeline **parameter** of type **Array**:

```json
[
  { "filename": "dim_passenger.csv" },
  { "filename": "dim_airline.csv" },
  { "filename": "dim_flight.csv" }
]
```

**Why a list of dictionaries/objects, not a flat list of strings?** A flat array (`["dim_passenger.csv", "dim_airline.csv"]`) only carries **one** piece of information per element. Real pipelines frequently need to carry **multiple, correlated values per iteration** — e.g., a filename *and* its target table name *and* its specific schema mapping. Wrapping each element in an object (`{ "filename": ..., "target_table": ..., ... }`) future-proofs the pattern for that richness even when — as here — only one field (`filename`) is actually used yet.

> 💡 **Populating this array at scale:** for a handful of files, typing the JSON by hand (or asking an AI assistant to generate it) is fine. For hundreds or thousands of files, **generate the array programmatically** — any scripting language (Python, PowerShell) or even a preceding Get Metadata + Set Variable step can build this list dynamically rather than requiring a human to hand-author thousands of JSON entries.

### Step 3 — Wire the array into For Each
1. Pipeline → **Parameters** tab → `+ New` → name `files`, type **Array**, default value = the JSON array above.
2. Drag **For Each** → **Settings → Sequential** checkbox:
   - **Checked (Sequential)** → one iteration at a time.
   - **Unchecked (parallel/batch)** → iterations run concurrently, governed by **Batch count**.
3. **Items → Add dynamic content** → `@pipeline().parameters.files`.

### Step 4 — Batch Count ⭐⭐ (interview-relevant performance knob)
**Batch count** caps how many inner-activity iterations run **in parallel** at once.

| Consideration | Guidance |
|---|---|
| Small file counts (a handful to a few dozen) | Batch count/parallelism is largely irrelevant — everything finishes quickly regardless |
| Large file counts (hundreds to thousands) | **Cap batch count around 50** — running thousands of parallel iterations effectively spins up thousands of concurrent threads/connections against source and sink systems, which is neither necessary nor kind to shared infrastructure |
| Programming-language equivalent | Directly analogous to **multi-threading** / a **thread pool executor** — a bounded pool of workers processing a queue, rather than one thread per item |

### Step 5 — Reference the loop variable inside Copy Activity
Inside the For Each canvas: the current element is available via the built-in **`item()`** function (not `input()` — that's a *Databricks* notebook-parameter concept, an easy cross-tool mix-up the course itself makes and self-corrects). Since each element is a dictionary, drill into its field: `item().filename`.

```
Source dataset param  (p_filename) = @item().filename
Sink dataset param     (p_filename) = @item().filename
```

### Step 6 — Debug and observe parallel execution
With Sequential unchecked, running Debug shows **all matching Copy Activities executing concurrently** in the Monitor/Debug output pane — directly visualizing the parallelism Batch Count governs.

```mermaid
flowchart TD
    Param["Pipeline parameter: files (Array)<br/>[{filename:'dim_passenger.csv'}, {filename:'dim_airline.csv'}, {filename:'dim_flight.csv'}]"] --> FE["For Each<br/>items = @pipeline().parameters.files<br/>Sequential = unchecked (parallel), batch count <= 50"]
    FE --> CA["Copy Activity<br/>source p_filename = @item().filename<br/>sink p_filename = @item().filename"]
    CA --> Result["bronze/onprem/ now has all 3 files,<br/>copied concurrently"]
```

---

## 13.4 Mapping Errors in Parallel Copy — Why "Remove the Mapping" Is Often Correct

Running the dynamic pipeline for the first time, the course hits a real failure: one file copies successfully, the others fail with an error like *"column airline_id specified..."* — because a **static column Mapping** was defined against the *first* file's schema (from an earlier single-file test) and doesn't match the other files' actual columns.

**The fix, and the underlying principle:** for a **bronze/raw landing layer**, you typically want to **dump data as-is**, with **no explicit mapping** — let the Copy Activity pass columns straight through without validation. **Schema validation and enforcement belong in the silver/enrichment layer**, not bronze. Removing the static Mapping (leaving it on auto/passthrough) fixed all three files at once.

> 📌 **Medallion-architecture principle stated plainly:** *bronze = land raw, unvalidated; silver = validate, conform, enrich.* Baking schema expectations into a bronze-layer Copy Activity's mapping violates that separation and is precisely why the failure occurred — a genuinely instructive real-world debugging moment, not just a syntax fix.

---

## 13.5 Dynamic Mapping — When You *Do* Need Per-File Schema Control ⭐⭐⭐

Sometimes bronze-layer "dump as-is" isn't acceptable — highly sensitive or schema-critical files may require **explicit, enforced mapping even at ingestion**, so nothing is silently miscoped. ADF supports this via **dynamic mapping**: driving the Mapping tab's configuration from an expression rather than a static, one-size-fits-all definition.

### Building it, step by step

**1. Capture each file's mapping definition as a parameter.**
For each distinct file, temporarily build a *throwaway prototype pipeline*: point a Copy Activity's source at that one specific file, click **Import schemas** on the Mapping tab (this generates the exact column-to-column JSON mapping ADF would use), then **View source code** on the activity to reveal the underlying JSON — copy everything from the `"translator"` property onward. This JSON blob becomes the value of a new pipeline parameter, e.g. `p_mapping_passenger` (type **Object**, so the raw JSON can be used directly without re-parsing).

**2. Declare one Object-type parameter per distinct file's mapping** (e.g., `p_mapping_passenger`, `p_mapping_airline`, `p_mapping_flight`), each holding that file's captured mapping JSON.

> 💡 **Object vs. String parameter type — a genuine interview nuance:** declaring the parameter as **Object** lets you paste the mapping JSON directly, usable as-is in an expression. Declaring it as **String** instead means the value must be wrapped with the `json()` function wherever it's consumed (`json(pipeline().parameters.p_mapping_passenger)`), converting the string back into a usable object at expression-evaluation time. Either works — but the choice changes how every downstream expression must reference it.

**3. Select the correct mapping per iteration using nested `if()` + `equals()` expressions.**
Since the Copy Activity's Mapping tab needs *one* value per run, but different files need *different* mappings, the expression must branch on the current file name:

```
@if(
  equals(item().filename, 'dim_passenger.csv'),
  pipeline().parameters.p_mapping_passenger,
  if(
    equals(item().filename, 'dim_airline.csv'),
    pipeline().parameters.p_mapping_airline,
    pipeline().parameters.p_mapping_flight
  )
)
```
- `equals(a, b)` → boolean equality check.
- `if(condition, trueValue, falseValue)` → ADF's ternary/conditional expression function.
- Nesting `if()` inside the false-branch of another `if()` implements a multi-way branch (equivalent to `elif`/`switch` chains) — since ADF's expression language has no native multi-branch construct beyond nested `if()` (or, for many-branch scenarios, a **Switch activity** at the activity level, distinct from this inline expression-level branching).

### When to actually use this pattern
| Scenario | Approach |
|---|---|
| Bronze/raw landing, non-critical schema drift acceptable | **No mapping** — dump as-is; validate downstream in silver |
| A handful of files, each schema-critical, cannot tolerate silent miscoping even at ingestion | **Dynamic mapping** (this section) — worth the setup complexity |
| Hundreds/thousands of files | **Never hand-build per-file mappings** — rely on passthrough (no mapping) or programmatically generated mapping definitions, not manual JSON authoring per file |

---

## 13.6 A Note on Realistic Debugging Expectations

The course is unusually candid here, worth preserving verbatim in spirit: **data engineers spend roughly 50–60% of real working time debugging**, not writing new pipelines from scratch. A small syntax error in a dynamic expression can consume a full day of troubleshooting. This is not a reflection of competence — it's the nature of the work. The professional differentiator is **patience and systematic troubleshooting discipline** (see the `/systematic-debugging` workflow philosophy: reproduce, isolate, hypothesize, verify — never guess-and-check blindly), not the absence of errors.

---

## 13.7 Real Project Examples

| Industry | Dynamic pipeline / mapping usage |
|---|---|
| **Healthcare** | A fixed, known list of dimension/reference files (procedure codes, provider registries) ingested nightly via one parameterized Copy Activity driven by an explicit array parameter — the exact "known file list, not discovered" pattern of this chapter. |
| **Banking** | Highly regulated reference data (chart of accounts, currency tables) requiring dynamic mapping to guarantee no column is silently miscoped during ingestion, even at the raw layer. |
| **Retail** | Bronze-layer POS ingestion deliberately using **no mapping** (schema drift across store versions is common and expected; validation happens in silver) — directly illustrating the bronze-vs-silver validation boundary. |
| **Manufacturing** | Batch-count-capped parallel ingestion of hundreds of per-machine sensor export files nightly, balancing throughput against not overwhelming the on-prem file share's I/O capacity. |

---

## 13.8 Interview Preparation

### Beginner
**Q1. Why use an array of dictionaries instead of a flat array of strings for a pipeline parameter? ⭐⭐**
A flat array only carries one value per element; wrapping each in an object supports multiple correlated fields per iteration (filename, target table, mapping key, etc.), even if only one field is used today — it future-proofs the pattern.

**Q2. What does Batch Count control in a For Each activity? ⭐⭐**
The maximum number of iterations executed in parallel when Sequential is unchecked — analogous to a thread pool's size, bounding concurrency against source/sink systems.

### Intermediate
**Q3. Why does writing Parquet through a Self-Hosted IR sometimes fail with a Java-related error, and how do you work around it? ⭐⭐⭐**
Parquet/ORC read/write through Self-Hosted IR depends on a Java-based library; if the SHIR host lacks JRE, the activity fails. Workaround: land as CSV (no Java dependency) and convert to Parquet/Delta downstream on Azure-native compute; long-term fix is installing JRE on the SHIR host (an infrastructure/networking task).

**Q4. Object vs. String parameter type when passing a captured JSON mapping — what changes? ⭐⭐**
Object lets the JSON be used directly as-is in expressions; String requires wrapping with `json()` at every point of use to convert it back into a usable object.

**Q5. Why did removing a static column Mapping fix a multi-file dynamic Copy Activity that was failing on all but one file?**
The mapping was captured against one specific file's schema and didn't match others'; bronze-layer ingestion should generally pass data through unmapped/unvalidated, deferring schema enforcement to the silver layer.

### Senior / Architecture
**Q6. Design an ingestion pattern for a known, fixed set of ~15 critical reference tables where schema drift must be caught at ingestion, not downstream.**
Use dynamic mapping: capture each table's mapping once via the Import-Schemas/View-Source-Code prototype technique, store each as an Object pipeline parameter, and select the correct mapping per iteration via nested `if(equals(...), ..., ...)` expressions keyed on filename/table name — accepting the added setup complexity because per-file schema integrity is the explicit requirement.

**Q7. Why is "dump raw, validate later" (bronze passthrough) generally preferred over enforcing mapping at ingestion for large, evolving file sets?**
Enforcing mapping at bronze couples the ingestion layer to every source schema's current shape, breaking ingestion the moment any upstream schema drifts — exactly what happened in this chapter's lab. Deferring validation to silver isolates ingestion from source-schema volatility and centralizes validation logic in one layer designed for it.

**Q8. What's the practical ceiling for For Each parallelism, and why not simply maximize it?**
Roughly 50 concurrent batch iterations is the course's practical guidance — beyond that, you risk overwhelming source/sink connection limits and IR compute, with diminishing throughput returns; unbounded parallelism (e.g., 1,000 concurrent threads) is not a real-world pattern.

### Scenario / Tricky
**Q9. "Our Copy Activity works for one hardcoded file but fails the moment we parameterize it across multiple files, citing a missing/mismatched column."** Check for a leftover static Mapping captured against the first file's schema — remove it (passthrough) for heterogeneous bronze ingestion, or move to dynamic mapping if per-file schema enforcement is truly required.
**Q10. "We need multi-way branching in an expression, not just true/false."** Nest `if()` calls (each false-branch becomes another `if()`), or reconsider whether a **Switch activity** (branching at the activity/control-flow level, not inline expression level) better fits the scenario.

---

## 13.9 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| "Runtime environment cannot be found... required for parsing or writing parquet files" | JRE not installed on the Self-Hosted IR host | Install JRE on that machine, or land as CSV instead and convert format downstream |
| Only the first file in a parallel Copy loop succeeds; others fail on column mismatch | Static Mapping captured against one file's schema applied to all | Remove the Mapping for heterogeneous bronze ingestion, or implement dynamic mapping |
| Pipeline won't publish until a parameter has *some* value | Empty/placeholder parameter values not accepted at publish time | Provide a placeholder value to publish, then wire the real dynamic expression before running |
| `item()` returns unexpected/undefined | Used `input()` instead (a Databricks-notebook concept, not ADF) | Use `item()` inside For Each; `item().<field>` for dictionary elements |
| Nested `if()` expression errors on parentheses/quotes | Manual JSON/expression authoring mistakes (very easy at this complexity) | Build and test incrementally in a throwaway prototype pipeline before pasting into production |

---

## 13.10 Best Practices

- **Default to no mapping (passthrough) at the bronze layer**; reserve dynamic/static mapping for genuinely schema-critical ingestion scenarios.
- **Cap For Each batch count around 50** for large file sets — don't maximize parallelism blindly.
- **Prototype complex dynamic expressions (mapping JSON, nested `if()`) in a disposable test pipeline** before wiring them into production — exactly the workflow the course models live.
- **Generate large array-of-dictionary parameters programmatically** (script or upstream metadata activity), never hand-author them at scale.
- **Choose Parquet over CSV for anything beyond simple bronze landing** — the embedded schema and storage efficiency pay off immediately in silver/gold layers.

---

## 13.11 Revision Notes

### Key takeaways
1. Dynamic pipelines replace N hardcoded Copy Activities with **one**, driven by a **For Each** over an **array (of dictionaries) parameter**.
2. **Parquet** carries its own schema and is far more storage-efficient than CSV — but writing it via **Self-Hosted IR requires Java Runtime Environment**; CSV has no such dependency.
3. **Batch Count** bounds For Each parallelism — cap around 50, analogous to a thread pool.
4. A static **Mapping** captured against one file's schema breaks heterogeneous multi-file Copy Activities — **bronze layers should generally pass data through unmapped**.
5. **Dynamic mapping** (Object-type parameters + nested `if(equals(...), ..., ...)` expressions) exists for the rarer case where per-file schema enforcement is required even at ingestion.

### Cheat sheet
```
Array param        : [{ "filename": "dim_x.csv" }, ...]  (dict, not flat strings)
For Each items      : @pipeline().parameters.files
Loop variable       : item()   ->  item().filename
Batch count         : cap ~50 for large sets; analogous to thread pool
Parquet vs CSV      : Parquet=schema embedded, smaller; CSV=no schema, simpler
SHIR + Parquet/ORC  : requires Java Runtime Environment installed
Bronze mapping rule : none (passthrough); validate in silver
Dynamic mapping     : Object param + @if(equals(item().filename,'x'), p_mapping_x, ...)
```

### Flashcards
| Q | A |
|---|---|
| Function to access the current For Each element? | `item()` |
| What does Batch Count bound? | Parallel iterations in a For Each loop |
| File format requiring JRE on Self-Hosted IR? | Parquet (also ORC) |
| Format with no embedded schema? | CSV |
| Recommended cap for parallel batch count? | ~50 |
| Where should schema validation happen? | Silver layer, not bronze |
| Expression function for equality checks? | `equals(a, b)` |
| Expression function for conditional branching? | `if(condition, trueVal, falseVal)` |
| Parameter type letting JSON be used directly? | Object |

### Quick revision (30 seconds)
Replace N hardcoded Copy Activities with one driven by For Each over an array-of-dictionaries pipeline parameter (`item().filename` per iteration); cap batch count near 50 for large sets. Parquet embeds its schema and is far more efficient than CSV, but needs Java Runtime Environment when written through a Self-Hosted IR — fall back to CSV if JRE isn't installed. A static Mapping captured against one file breaks multi-file ingestion; default to no mapping at bronze, reserving dynamic mapping (Object parameters selected via nested `if(equals(...))` expressions) for genuinely schema-critical files. Expect to spend more time debugging these expressions than writing them — that's normal, not a competence signal. Next: bringing SQL Database and GitHub/REST sources into the same medallion architecture, and the modern watermark-table-free approach to incremental loading.
