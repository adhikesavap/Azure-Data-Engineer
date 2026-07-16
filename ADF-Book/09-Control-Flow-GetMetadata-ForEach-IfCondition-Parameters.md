# Chapter 9 — Control Flow in Practice: Get Metadata, If Condition, For Each & Parameterized Datasets

> **Part II — Azure Data Factory: Core Concepts**
>
> This chapter is the course's first genuinely "senior-looking" pipeline, and one of the most commonly asked real-world/interview scenarios in Azure data engineering: **from a folder containing multiple files, copy only the files whose name matches a rule (e.g., starts with "fact") into a separate location** — without hardcoding file names. It combines four concepts that must each be understood alone before they click together: **Get Metadata**, **For Each**, **If Condition**, and **parameterized Datasets** with **dynamic content expressions**.

---

## 9.1 Concept Overview — The Business Problem

**Scenario:** a `destination` folder receives many files from various upstream processes — some are `fact_sales*.csv` files meant for the **reporting team** (BI developers, Power BI, data analysts building dashboards off facts/dimensions), others are unrelated files that must **not** reach that audience for data-governance reasons. The requirement: **automatically route only the fact files into a new `reporting` container**, regardless of how many files exist or what they're named at report time.

### Why it exists / problem it solves
Hardcoding file names in a pipeline breaks the moment file counts or names change. Real pipelines must **discover what exists** (metadata), **decide** per item whether it qualifies (a condition), **repeat** the decision across every item (a loop), and **act dynamically** — copying whichever file actually matched, not a name typed in advance. This is the foundational "dynamic pipeline" pattern used constantly in production ADF.

### Real-world analogy
Think of a mailroom clerk sorting a bin of mixed packages: they first list everything in the bin (Get Metadata), then for each package (For Each) check whether the label says "Reporting Dept" (If Condition), and if so, physically route that specific package (parameterized Copy Activity) — without ever needing to know in advance how many packages or what labels would show up that day.

---

## 9.2 Get Metadata Activity

### Definition
**Get Metadata** returns information *about* a file or folder — not the data itself, but facts about it: what files exist inside a folder, a file's last-modified date, whether a particular file exists, its size, structure, etc. "Metadata is data about data."

### Key field list options
| Argument | Returns |
|---|---|
| **Child items** | Array of items (files/subfolders) inside the target folder — **the one used for this scenario** |
| **Exists** | Boolean — whether the specified file/folder exists |
| **Item name** | Name of the target item |
| **Item type** | File or folder |
| **Last modified** | Timestamp of last modification |
| *(others)* | Size, structure/column list (for structured sources), content MD5, etc. |

### Hands-on setup
1. New pipeline (e.g., `only_selected_files`).
2. Drag **Get Metadata** onto the canvas.
3. **Dataset**: create/point at the `destination` folder **without specifying a file name** — pointing at a specific file would return that file's metadata only; pointing at the *folder* is required to enumerate its contents.
4. **Field list → + New → Child items**.
5. **Debug** → open the activity's **Output** (the eyeglasses/output icon) to inspect the JSON returned.

**Example output shape:**
```json
{
  "childItems": [
    { "name": "fact_sales1.csv", "type": "File" },
    { "name": "file2.csv", "type": "File" }
  ]
}
```
`childItems` is an **array**; each element is an object with (at minimum) `name` and `type`. This array is exactly what the next activity, **For Each**, will iterate over.

> 💡 **Why point at the folder, not a file:** Get Metadata's `childItems` argument only returns content when the target Dataset resolves to a **directory**. This is the #1 setup mistake — creating the metadata dataset with a specific filename pre-filled leaves `childItems` empty.

---

## 9.3 For Each Activity — Looping Over the Array

### Definition
**For Each** is ADF's iteration activity: it runs a nested set of activities once **per element** of an array, without you writing any loop-control code (no manual indexing) — analogous to a `for` loop in any programming language, but entirely no-code.

### Configuration
- **Settings → Sequential vs. Batch:**
  - **Sequential**: one iteration completes before the next starts. Safer, easier to reason about and debug, avoids concurrency issues on shared resources.
  - **Batch (non-sequential)**: iterations run in parallel (configurable batch count) — faster for large item counts, but riskier if activities inside the loop aren't safe to run concurrently (e.g., writing to the same file, or exceeding a downstream API's rate limit).
- **Items**: the array to iterate. Supplied via **Add dynamic content** referencing the upstream activity's output — here, `@activity('GetMetadata1').output.childItems`. In ADF's expression language, `@activity('<name>').output` reaches an upstream activity's output object, and `.childItems` drills into the specific array field.

### The connection type between activities (the four wires)
Every activity-to-activity connector in ADF carries one of four semantics — critical for building correct dependency chains:

| Connector | Meaning |
|---|---|
| **On Success** (green, default) | Next activity runs only if the previous one succeeded |
| **On Failure** (red) | Next activity runs only if the previous one failed (used for error-handling branches — Chapter 12) |
| **On Completion** (blue/gray) | Next activity runs regardless of success or failure |
| **On Skip** | Next activity runs if the previous one was skipped (e.g., inside a conditional branch not taken) |

For this scenario, Get Metadata connects to For Each via **On Success** — no point looping over an array that failed to materialize.

### Inside the loop — the iterator variable
Inside a For Each activity's inner canvas, the current item is referenced with the built-in function **`item()`** — equivalent to indexing the array at the current position (`childItems[0]`, `childItems[1]`, … automatically, with no manual index management). To reach the current item's `name` field: `item().name`.

```mermaid
flowchart TD
    GM["Get Metadata<br/>(folder dataset, Child items)"] -->|On Success| FE["For Each<br/>items = @activity('GetMetadata1').output.childItems"]
    subgraph Loop["Inside For Each (runs once per item)"]
        IC["If Condition<br/>@startswith(item().name, 'fact')"]
        IC -->|True| CP["Copy Activity<br/>(parameterized file name)"]
        IC -->|False| NOOP["(nothing happens)"]
    end
    FE --> Loop
```

---

## 9.4 If Condition Activity

### Definition
**If Condition** evaluates a boolean expression and branches into a **True activities** container or a **False activities** container — the no-code equivalent of `if/else`.

### Building the condition for this scenario
Requirement: *"only proceed if the current file's name starts with `fact`."* ADF's expression language provides a **`startsWith(string, substring)`** string function.

```
@startswith(item().name, 'fact')
```
- `item().name` → the current loop element's `name` field (e.g., `"fact_sales1.csv"`).
- `startswith(<text>, <prefix>)` → returns `true`/`false`.
- The whole expression is placed in the If Condition activity's **Expression** box (built via **Add dynamic content**, which offers a **Functions** browser — grouped by category, e.g., *String functions*: `concat`, `endsWith`, `guid`, `indexOf`, `lastIndexOf`, `replace`, `split`, `startsWith`, `substring`, `toLower`, `toUpper`, etc. — useful when you don't remember exact syntax).

> ⚠️ **Case sensitivity:** `startsWith` performs an exact, case-sensitive comparison by default. Confirm the real casing of your target prefix (e.g., `fact` vs `Fact`) against actual file names before relying on this condition — a mismatch silently evaluates to `false` for every file, and *nothing* gets copied with no error raised.

### Inside the True branch: parameterized Copy Activity
If the condition is true, a Copy Activity runs — but it must copy **whichever specific file matched**, which changes every iteration. Hardcoding a filename here would defeat the entire point of looping. This is solved with **parameterized Datasets**.

---

## 9.5 Parameters & Dynamic Content — Making Datasets Reusable

### Definition
A **Dataset parameter** is a named placeholder (e.g., `p_filename`) declared on the Dataset itself, with no fixed value — the value is supplied **at pipeline-run time** by whatever activity references that Dataset. This is functionally identical to a variable in programming (the course draws the math-class analogy: "we call it *x*, *y*, *z*" — same idea, Azure just calls it "parameter" in this context).

### Why not just hardcode the file path in the Dataset?
Because the whole point of For Each + If Condition is that **the matching filename isn't known until runtime** — it could be `fact_sales1.csv` this run, `fact_sales_q3.csv` next run, or three different fact files in a single run. A parameterized Dataset lets **one Dataset definition** serve every iteration, with the actual value injected dynamically by the calling activity.

### Building it
1. Create a new Dataset (or edit an existing one) pointing at the **root folder only** (no filename) — e.g., the `destination` folder for source, `reporting` folder for sink.
2. Open the dataset in **edit mode** (via the activity's **Advanced → Open this dataset** shortcut, or directly from the Datasets list).
3. On the dataset's **Parameters** tab, **+ New parameter** → name `p_filename` (the course's naming convention: `p_` prefix signals "parameter"), type String, no default value.
4. On the **Connection** tab, in the **File path/File name** field, click **Add dynamic content** → insert the parameter reference: `@dataset().p_filename`.

Now the dataset's file path is **empty until something supplies a value** — which happens back in the Copy Activity itself.

### Supplying the value from the Copy Activity
Back in the pipeline's Copy Activity (inside the If Condition's True branch):
- **Source tab** → the parameterized source dataset now shows an input box for `p_filename` → **Add dynamic content** → `@item().name` (the current loop iteration's file name).
- **Sink tab** → same pattern: a parameterized sink dataset (pointing at the `reporting` folder), with its `p_filename` parameter also set to `@item().name` — so the output file keeps the same name as the matched input file.

```mermaid
sequenceDiagram
    participant FE as For Each (iteration N)
    participant IC as If Condition
    participant CA as Copy Activity
    participant DS as Parameterized Dataset
    FE->>IC: item().name = "fact_sales1.csv"
    IC->>IC: startswith(item().name,"fact") = true
    IC->>CA: enter True branch
    CA->>DS: source dataset param p_filename = @item().name
    CA->>DS: sink dataset param p_filename = @item().name
    DS-->>CA: resolves to destination/fact_sales1.csv → reporting/fact_sales1.csv
```

**Result:** in iteration 1, the condition passes and Copy Activity copies exactly `fact_sales1.csv` into `reporting/`. In iteration 2 (`file2.csv`), the condition fails, so nothing in the True branch executes — that file is silently skipped, exactly as required by the data-governance rule.

---

## 9.6 Parameters vs. Variables — Clarifying the Terminology

The course uses "parameter" and treats it as conceptually identical to a "variable," but ADF actually distinguishes them as **two different first-class concepts** — worth knowing precisely for interviews:

| | **Parameter** | **Variable** |
|---|---|---|
| Scope | Pipeline-level or Dataset/Linked-Service-level | Pipeline-level only |
| Mutability | **Immutable** during a run — set once at invocation (pipeline parameters) or once per dataset reference (dataset parameters) | **Mutable** — can be reassigned mid-pipeline via **Set Variable** / **Append Variable** activities |
| Set by | The caller (a trigger, a parent pipeline via Execute Pipeline, or — for datasets — the referencing activity) | Activities within the same pipeline run |
| Typical use | Passing a file name, a table name, a date boundary into a reusable pipeline/dataset | Accumulating a running total, a loop counter, a flag toggled during execution |
| Declared in | Pipeline's **Parameters** tab / Dataset's **Parameters** tab | Pipeline's **Variables** tab |

> 📌 **Correction to the transcript's simplification:** the course says "parameter and variable are functionally the same, just naming." For the *specific pattern in this chapter* (a value flowing in from the caller, never reassigned), that's a fair simplification — but architecturally in ADF, **Variables are the only construct that can be changed mid-pipeline** (via **Set Variable**/**Append Variable** activities — covered alongside variables in the next chapter). Interviewers will expect you to know this distinction precisely.

---

## 9.7 The Complete Working Pipeline

```mermaid
flowchart TD
    Start(["Pipeline: only_selected_files"]) --> GM["Get Metadata<br/>Dataset: destination folder<br/>Field: Child items"]
    GM -->|On Success| FE["For Each<br/>Items = @activity('GetMetadata1').output.childItems<br/>Sequential"]
    FE --> IC["If Condition<br/>@startswith(item().name,'fact')"]
    IC -->|True| CP["Copy Activity<br/>source param p_filename=@item().name<br/>sink param p_filename=@item().name"]
    IC -->|False| Skip["No action"]
    CP --> End(["reporting/ now contains only fact_* files"])
```

**Expected result after Debug:** the `reporting` container contains **only** the file(s) whose names start with `fact` — verified by browsing the container in the storage account and confirming `file2.csv` (or any non-matching file) is absent.

---

## 9.8 Real Project Examples

| Industry | Selective-file-routing usage |
|---|---|
| **Healthcare** | A shared drop folder receives both clinical extract files (`claim_*.csv`) and unrelated admin exports; only `claim_*` files may reach the analytics team per data-governance policy — exactly this pattern. |
| **Banking** | Nightly settlement files (`txn_*.csv`) mixed with vendor logs in one landing zone; only transaction files are routed to the regulatory-reporting pipeline. |
| **Retail** | POS exports named by store (`store001_sales.csv`, `store001_returns.csv`…) — a For Each + If Condition pattern routes only `*_sales.csv` files to the sales dashboard pipeline, `*_returns.csv` to a separate returns-analysis pipeline. |
| **Manufacturing** | Plant sensors dump both calibration logs and production telemetry into one share; only `telemetry_*` files should reach the central analytics lake — governance-driven filtering identical to this chapter's scenario. |

---

## 9.9 Interview Preparation

### Beginner
**Q1. What does Get Metadata's "Child items" field return? ⭐⭐**
An array of the files/subfolders directly inside the target folder Dataset, each with (at least) a `name` and `type`.

**Q2. Sequential vs. Batch in For Each — difference? ⭐⭐**
Sequential runs iterations one after another; Batch runs multiple iterations concurrently (configurable batch count) — faster but riskier for non-concurrency-safe inner activities.

**Q3. How do you access the current loop element inside For Each? ⭐⭐**
The `item()` function; a field is reached via `item().<fieldname>`, e.g. `item().name`.

### Intermediate
**Q4. Why must the Get Metadata Dataset point at a folder, not a specific file? ⭐⭐⭐**
Because `childItems` only enumerates content when the target resolves to a directory; pointing at a specific file returns that file's own metadata, not a listing.

**Q5. Explain how a parameterized Dataset enables dynamic file copying across loop iterations. ⭐⭐⭐ (near-guaranteed if this scenario comes up)**
The Dataset declares a parameter (e.g., `p_filename`) with no fixed value; its connection/path expression references `@dataset().p_filename`. The Copy Activity referencing that Dataset supplies the actual value per invocation — here, `@item().name` from the current For Each iteration — so one Dataset definition serves every file without hardcoding.

**Q6. Why does `startswith(item().name,'fact')` silently return nothing copied if casing is wrong?**
String comparison functions are case-sensitive by default; a prefix mismatch (`Fact` vs `fact`) evaluates false for every item with no error, since the If Condition simply routes to the False branch — a common silent-failure trap.

### Senior / Architecture
**Q7. This pipeline discovers files dynamically every run — what happens if the folder has 10,000 files? Design considerations?**
For Each has a default/maximum iteration limit (historically capped, e.g., ~100,000 with batch-count constraints, but large counts strain performance); consider **Batch mode** with a tuned batch count for throughput, or restructure using **wildcard file paths** directly in a single Copy Activity (skip the per-file loop entirely) when the filtering logic is expressible as a glob pattern rather than requiring per-file branching logic.

**Q8. When would you prefer a wildcard path over this Get Metadata + For Each + If Condition pattern?**
When the selection rule is a simple filename pattern expressible in Copy Activity's built-in wildcard/file-filter settings (e.g., `fact*.csv`) — a single Copy Activity with a wildcard source path achieves the same result with far less pipeline complexity and better performance (no per-file activity overhead). Reserve the Get Metadata/For Each/If pattern for cases needing **per-file custom logic** beyond simple name matching (e.g., routing different files to different sinks based on multiple conditions, or combining metadata like last-modified date with name).

### Scenario / Tricky
**Q9. "The pipeline succeeds (green) but the reporting folder is empty." Root cause checklist?**
Check: (a) Get Metadata dataset points at a file not a folder (childItems empty), (b) `startswith` casing mismatch, (c) the array reference in For Each's Items box is wrong/empty, (d) the parameterized dataset's dynamic content expression has a typo.
**Q10. "Two files match the condition in one run — does Sequential mode handle that correctly?"** Yes — For Each iterates each matching element in turn; Sequential mode processes them one at a time safely. Parallel/Batch mode would process them concurrently, which is fine here since each iteration writes a distinctly named file (no write conflict).

---

## 9.10 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| `childItems` is empty/missing in Get Metadata output | Dataset points at a specific file, not a folder | Repoint dataset at the folder only |
| For Each "items" expression error | Wrong path into upstream output (e.g., missing `.output` or wrong activity name) | Use `@activity('<ActivityName>').output.childItems` exactly |
| If Condition always false, nothing copied, no error | Case-sensitivity mismatch in `startswith` | Verify exact casing of the real file-name prefix |
| Copy Activity fails with "parameter not provided" | Dataset parameter declared but no value wired from the Copy Activity | Supply `@item().name` (or the appropriate expression) in the activity's dataset parameter box |
| Sink files overwrite each other unexpectedly | Sink parameter not actually varying per iteration (hardcoded instead of `@item().name`) | Confirm dynamic content is truly bound to the loop variable, not a static string |

---

## 9.11 Best Practices

- **Prefer wildcard/file-filter settings on Copy Activity directly** when the selection rule is a simple name pattern — reserve the full Get Metadata + For Each + If Condition machinery for genuinely per-file custom logic.
- **Name dataset parameters consistently** (`p_` prefix, as used here) so anyone reading the pipeline instantly recognizes a parameterized value versus a hardcoded one.
- **Always test `startswith`/string-function casing against real sample file names** before trusting the condition in production.
- **Use Sequential mode by default**; only switch to Batch after confirming the inner activities are safe under concurrency (no shared-resource write conflicts, no downstream rate-limit violations).
- **Publish after building this kind of multi-layer pipeline** — nested canvases (For Each → If Condition → Copy) are easy to lose track of if the browser session ends before publishing.

---

## 9.12 Revision Notes

### Key takeaways
1. **Get Metadata** returns facts about a file/folder; **Child items** enumerates a folder's contents as an array — requires pointing at a folder, not a file.
2. **For Each** loops over that array with no manual indexing; `item()` accesses the current element; Sequential vs. Batch controls concurrency.
3. **If Condition** branches True/False on an expression — here, `startswith(item().name, 'fact')`.
4. **Parameterized Datasets** (`@dataset().p_filename`) let one dataset definition serve every loop iteration; the calling Copy Activity supplies the actual value (`@item().name`).
5. **Parameters ≠ Variables**: parameters are set by the caller and immutable within a run; variables can be reassigned mid-pipeline via Set/Append Variable activities.
6. Four activity-connector types: **On Success / On Failure / On Completion / On Skip.**

### Cheat sheet
```
Get Metadata  : point at FOLDER, field = Child items -> childItems[] {name,type}
For Each      : items = @activity('GetMetadata1').output.childItems ; item().name inside loop
If Condition  : @startswith(item().name, 'fact')   (case-sensitive!)
Dataset param : @dataset().p_filename   <- set by activity: @item().name
Connectors    : On Success | On Failure | On Completion | On Skip
Parameter vs Variable: parameter = caller-set, immutable | variable = mutable via Set/Append Variable
```

### Flashcards
| Q | A |
|---|---|
| Field that lists a folder's contents? | Child items |
| Function for the current For Each element? | `item()` |
| Expression form to reach an upstream activity's output? | `@activity('Name').output.field` |
| String function used to check a filename prefix? | `startswith()` |
| Symbol referencing a dataset parameter? | `@dataset().paramName` |
| Can dataset parameters change mid-run? | No — set once per activity reference; variables are the mutable construct |
| Default For Each execution mode? | Sequential (Batch is the parallel alternative) |
| Simpler alternative to this whole pattern for basic name filters? | Copy Activity's wildcard file path |

### Quick revision (30 seconds)
Discover files with Get Metadata's **Child items** (folder dataset only) → loop with **For Each** (`item()` per element, Sequential by default) → branch with **If Condition** (`startswith(item().name,'fact')`, case-sensitive) → copy dynamically via a **parameterized Dataset** whose `p_filename` is filled with `@item().name` per iteration. Parameters are caller-set and immutable within a run; Variables are the mutable, reassignable construct — don't conflate them in an interview. For simple name-pattern filters, a wildcard path on Copy Activity alone is simpler and faster than this whole pattern. Next chapter: Variables, expressions, and dynamic content in full — plus Data Flow, ADF's code-free Spark transformation canvas.
