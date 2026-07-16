# Chapter 34 — Scenario-Based Interview Mastery IV: Switch-Based Routing, Dynamic Column Mapping & the "World Famous" Spark Executor Sizing Question

> **Part VII — Interview Mastery & the End-to-End Capstone Project**
>
> This chapter closes the scenario-based interview series with three high-value topics: routing different files to different activities by name (**Switch activity**), building a **dynamic column mapping** pattern for schema-strict-but-not-hardcoded pipelines, and — described explicitly as *"one of the most popular questions... no matter what cloud platform, no matter what role, this question should be there and will be there"* — **calculating Spark executor count, cores, and memory** for a given data volume.

---

## 34.1 Scenario: Route Different Files to Different Activities by Name ⭐⭐⭐

**The scenario:** *"A pipeline triggers when a new file lands in a Data Lake container. Each file needs a different transformation activity depending on its name/type. Design the pipeline to automatically detect the file and run only the correct activity — not every activity for every file."*

### The build: Get Metadata → For Each → Switch
```mermaid
flowchart TD
    GM["Get Metadata<br/>(folder dataset, field: Child items)"] --> FE["For Each<br/>items = @activity('GetMetadata').output.childItems"]
    FE --> SW["Switch<br/>Expression = replace(item().name, '.csv', '')<br/>(strip the extension first!)"]
    SW -->|"Case: data_csv"| A1["Activity for CSV files<br/>(e.g., Wait 3s, or a real transform)"]
    SW -->|"Case: data_json"| A2["Activity for JSON files<br/>(e.g., Wait 6s, or a real transform)"]
    SW -->|"Default"| A3["Fallback activity / no-op"]
```

1. **Get Metadata** (field: **Child items**) over the target folder — returns an array of `{name, type}` objects for every file present.
2. **For Each**, iterating that array (`@activity('GetMetadata').output.childItems`).
3. **Switch** activity inside the loop — ADF's direct equivalent of a `switch`/`case` statement in any programming language: evaluate one expression, branch into whichever **Case** matches (or a **Default** case if none match).

### The genuine syntax gotcha — special characters in Switch case values ⭐⭐
A first attempt defining a case value literally as `data.csv` fails validation: *"Pipeline name should only contain letters, underscores..."* — **Switch case values cannot contain special characters like a literal dot.** The fix: **strip the offending characters from the comparison expression itself**, using the `replace()` function:
```
@replace(item().name, '.csv', '')
```
This transforms `"data.csv"` into `"datacsv"` before comparison — so the **Case** values in the Switch activity must be written to match the *transformed* string (`datacsv`, `datajson`), not the original filename with its dot intact.

> 📌 **The general lesson, stated directly:** *"Sometimes an engine can't handle special characters in a case/comparison context — the fix isn't to avoid Switch, it's to sanitize the compared value with a string function first (`replace`, in this instance), matching your Case values to the sanitized form."* This is a transferable debugging instinct: when a comparison/case construct rejects a value outright, suspect the value's *characters*, not the construct itself.

### Why this design satisfies the requirement
Because the loop runs **once per file** and the Switch only executes the **one matching branch** per iteration, **only the correct activity runs for each specific file** — never every activity for every file, exactly as required. This is a direct structural cousin of Chapter 9's Get Metadata + For Each + If Condition pattern, but generalized from a **binary** (matches/doesn't match) branch to a **multi-way** (Switch/Case) branch — the natural upgrade when there are more than two possible file-name categories to route.

---

## 34.2 Scenario: Dynamic Column Mapping ⭐⭐⭐

**The scenario:** *"Build a dynamic solution that reads a schema and maps source columns to destination columns automatically at runtime. How would you implement dynamic column mapping in Synapse/ADF pipelines? Explain your approach in detail."*

### Resolving the apparent contradiction in the question
"Apply strict schema rules, but don't hardcode the mapping" sounds contradictory — the resolution: **capture the mapping once as a reusable value (a parameter), rather than typing it directly into every Copy Activity's static Mapping tab.** The mapping is still exact/enforced (nothing loose about it) — it's just **externalized** into something that can be swapped, reused, or generated dynamically rather than living as fixed UI state.

### Building it, step by step
1. On a Copy Activity, configure the Mapping tab normally (**Import schema**) to get ADF to generate the correct source→sink column mapping JSON.
2. **View the underlying code** (the "Code" view/`{}` icon on the activity) → locate the **`translator`** property — this is the exact JSON object representing the column mapping (the same technique from Chapter 13's dynamic-mapping pattern).
3. **Copy that JSON.**
4. Two ways to actually wire it back into the pipeline, one clearly better than the other:
   - **Inline as a string, wrapped in `json()`:** paste the mapping JSON directly into the Mapping box via Add Dynamic Content, wrapped as `@json('<pasted JSON>')` — works, but the mapping is now embedded as opaque inline text.
   - **Better: declare a pipeline parameter of type Object**, paste the same JSON as that parameter's value, and reference the **parameter** (`@pipeline().parameters.mapping`) in the Mapping tab. This is explicitly called the more efficient approach — the mapping now lives as a **named, reusable, inspectable parameter**, not buried inline in one activity's configuration.
5. **Delete the Mapping tab's static configuration** and replace it with **Add Dynamic Content** referencing the parameter.

**Verification:** running the Copy Activity with the mapping parameter wired in produces identical output to the original hardcoded mapping — proving the schema enforcement is unchanged, only its *storage location* (parameter vs. static UI state) changed.

### Why this matters at scale
> 📌 *"If you have multiple files, each with its own schema, you don't want to hardcode each one's mapping individually in the UI — you want to apply strict rules on the schema, but through a dynamic approach."* At scale, this generalizes to: **multiple parameters** (one per known file/schema type) or an **array parameter driving a For Each** (directly echoing Chapter 13's array-of-dictionaries pattern) — the specific mechanism depends entirely on the project's actual architecture and requirements, which is explicitly acknowledged: *"there can be thousands of possible ways to do it — it strongly depends on your architecture, your project, your requirements."*

---

## 34.3 The "World Famous" Question: Sizing Spark Executors, Cores & Memory ⭐⭐⭐

**The scenario, stated plainly:** *"You need to process 10 GB of data using Spark. How many executors would you need, how much memory per executor for maximum parallelism, and how many cores?"*

**Why this exact question is emphasized so strongly:** *"No matter what cloud platform you're using, this question will be there and should be there — because Spark is Spark, regardless of the platform running it."* This is a foundational, platform-agnostic Spark performance question, asked in "technical round one, two" — expect it as a near-certainty in any Spark-adjacent data engineering interview.

### The full worked calculation, step by step

**Step 1 — Total partitions, from data size and Spark's default partition size**
```
Default Spark partition size = 128 MB
10 GB = 10 × 1024 MB = 10,240 MB
Total partitions = 10,240 MB / 128 MB ≈ 80 partitions
```

**Step 2 — Cores needed for maximum parallelism**
> **"Maximum parallelism means each partition is processed independently, in its own dedicated resource, without waiting on another task's resource. Each parallel unit of work is handled by one core."**
```
Cores needed = 1 core per partition = 80 cores (for true maximum parallelism)
```

**Step 3 — Executors, from a cores-per-executor rule of thumb**
> **Rule of thumb: ~5 cores per executor** is the traditional, still-common guidance (the course notes the industry is gradually shifting some workloads toward ~8 cores per executor, but **5 is the safe, well-established default to state in an interview**).
```
Executors needed = Total cores / Cores per executor = 80 / 5 = 16 executors
```

**Step 4 — Memory per executor — the step where most candidates get it wrong ⭐⭐⭐**

The naive (incorrect) reasoning: *"5 cores × 128 MB per partition ≈ 640 MB — so each executor needs 640 MB."* **This is wrong**, and knowing *why* is precisely what separates a strong answer from a shallow one.

**Why 640 MB is not the whole answer:** 640 MB is only the memory needed for the **execution work itself** — it is **not** the executor's **total** memory requirement, because a Spark executor's memory is internally subdivided:

```mermaid
flowchart TD
    Exec["Executor's total memory (100%)"]
    Exec --> Other["~40%: reserved/user memory<br/>(JVM overhead, user data structures, etc.)"]
    Exec --> Pool["~60%: Spark's unified memory pool"]
    Pool --> Storage["~50% of the pool: STORAGE memory<br/>(caching, persist)"]
    Pool --> Execution["~50% of the pool: EXECUTION memory<br/>(shuffle, joins, aggregations — the actual task work)"]
```

- The **execution memory** portion (where the 640 MB of actual per-partition task work happens) is only about **50% of 60%** — roughly **30%** — of the executor's **total** memory.
- Therefore, to make 640 MB available *as the execution-memory slice*, the **total executor memory** must be substantially larger — calculated by **multiplying the 640 MB by a factor of roughly 3.5 to 4**:
```
Total executor memory ≈ 640 MB × 3.5 to 4 ≈ 2.24 GB to 2.6 GB
(commonly rounded to ~2.5 GB per executor)
```

### The full answer to recite
```
10 GB data -> 80 partitions (at 128 MB default partition size)
-> 80 cores needed for max parallelism
-> 16 executors (at 5 cores per executor)
-> ~640 MB execution-memory need per executor (5 cores x 128 MB)
-> ~2.5 GB total memory per executor (640 MB x ~3.5-4, accounting for
   the ~60% Spark pool / 50-50 storage-execution split within it)
```

> ⚠️ **The exact follow-up trap to prepare for:** *"Why did you multiply by 3.5 or 4?"* — a candidate who states the final multiplied number **without being able to explain the underlying memory-pool breakdown** (spark pool ≈60% of executor memory, further split ~50/50 storage/execution) will visibly stumble here. **Memorize the reasoning, not just the multiplier** — the multiplier is a *consequence* of the memory-fraction math, not an arbitrary rule to quote in isolation.

### Why this generalizes to any data volume
The course is explicit that this exact four-step method (partition count → cores → executors → memory-with-the-multiplier) applies **unchanged** to any input size — 100 GB, 1 TB, anything — only the raw numbers change; **the method is what's actually being tested.**

---

## 34.4 Real Project Examples

| Industry | Applying these three patterns |
|---|---|
| **Healthcare** | Switch-based routing directs `claims_*.csv` files to one transformation and `eligibility_*.json` files to another, from a single shared ingestion pipeline. |
| **Banking** | Dynamic column mapping (Object-type parameters) enforces strict, auditable schemas for a dozen distinct regulatory file feeds without hand-coding twelve separate static mappings. |
| **Retail** | Spark executor sizing calculations directly inform cluster autoscaling policies for nightly batch jobs whose input volume varies 5x between weekday and holiday-season processing. |
| **Manufacturing** | Switch activity routes sensor-export files by device-type prefix to device-specific parsing logic within one shared ingestion pipeline. |

---

## 34.5 Interview Preparation

### Beginner
**Q1. What does the Switch activity do in ADF? ⭐⭐⭐**
Evaluates one expression and branches execution into whichever matching Case (or a Default case), directly analogous to a switch/case statement in any programming language — used to route different inputs (e.g., file names) to different downstream activities.

**Q2. What is Spark's default partition size? ⭐⭐⭐**
128 MB.

### Intermediate
**Q3. Why did a Switch activity reject a case value like `data.csv`, and what's the fix? ⭐⭐**
Special characters (like a literal dot) aren't valid in that comparison context; the fix is sanitizing the compared expression with `replace()` (e.g., stripping the dot) and matching the Case values to the sanitized form.

**Q4. Explain the "better" way to implement dynamic column mapping, and why it's preferred over inline JSON. ⭐⭐⭐**
Capture the mapping JSON (from the activity's Code/translator view) as an **Object-type pipeline parameter**, then reference that parameter in the Mapping tab — preferred over pasting the JSON inline wrapped in `json()`, because the parameter is named, reusable, and inspectable rather than buried as opaque text in one activity.

**Q5. For 10 GB of data at Spark's default partition size, how many partitions result? ⭐⭐⭐**
Approximately 80 (10,240 MB / 128 MB).

**Q6. Given 80 required cores and a 5-cores-per-executor rule of thumb, how many executors are needed? ⭐⭐⭐**
16 (80 / 5).

### Senior / Architecture
**Q7. Why isn't "cores × partition size" the correct executor memory figure, and what's the correct approach? ⭐⭐⭐**
That figure (e.g., 640 MB) represents only the **execution-memory** requirement for the actual task work — it is not the executor's total memory, since Spark's unified memory pool (≈60% of total executor memory) is further split roughly 50/50 between storage and execution memory. The correct total executor memory is derived by multiplying that execution-memory figure by roughly 3.5–4 to account for this internal subdivision.

**Q8. Why does this sizing methodology remain valid regardless of cloud provider or data volume?**
Because it's a property of **Apache Spark's own internal memory architecture and default partitioning behavior**, not anything specific to Azure, Databricks, AWS, or GCP — the same calculation methodology (partitions → cores → executors → memory-with-multiplier) applies to any Spark deployment processing any data volume; only the raw numbers change.

**Q9. Design a Switch-based routing pipeline handling a category of files not anticipated at design time.**
Add a **Default case** in the Switch activity to catch any file name/type not matching an explicit Case — routing unrecognized files to a fallback activity (e.g., a quarantine folder, an alert, or a generic passthrough) rather than letting the pipeline silently do nothing or fail for genuinely new file types.

### Scenario / Tricky
**Q10. "Interviewer asks why you multiplied execution memory by 4 instead of 3.5."** Either value is defensible within the accepted range — the important part is being able to explain **why a multiplier is needed at all** (the ~60% pool / ~50-50 storage-execution split), not defending one specific decimal over another.
**Q11. "Our dynamic mapping pipeline works for one file's schema but breaks when applied to a second, differently-shaped file."** Confirms the mapping was hardcoded (even if parameterized as one single Object value) rather than genuinely made per-file-dynamic — at scale, this requires either multiple named parameters or an array-driven For Each supplying a different mapping value per iteration, matching each file's actual shape.

---

## 34.6 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| "Pipeline name should only contain letters, underscores..." on a Switch case | Special characters (e.g., a dot) in the compared value/case | Sanitize the compared expression with `replace()` before comparison |
| Dynamic mapping JSON fails to apply | Pasted directly without wrapping in `json()`, or referenced the wrong parameter | Wrap inline JSON in `json('...')`, or (preferred) use an Object-type parameter referenced via Add Dynamic Content |
| Executor memory estimate "looks too small" and jobs OOM | Used only the raw cores × partition-size figure as total executor memory | Apply the ~3.5–4x multiplier accounting for the storage/execution memory split within Spark's pool |
| Can't justify the multiplier under follow-up questioning | Memorized the final number without the underlying memory-fraction reasoning | Learn the pool breakdown (≈60% Spark pool, ≈50/50 storage/execution split) as the actual explanation |

---

## 34.7 Best Practices

- **Sanitize comparison values (via `replace()` or similar) before using them in Switch/If Condition case logic** whenever the raw value might contain special characters.
- **Prefer Object-type pipeline parameters over inline JSON strings** for any reusable configuration (mappings, schemas, thresholds) — inspectable and reusable beats opaque and embedded.
- **Always include a Default case in Switch activities** handling real-world, evolving file-naming patterns.
- **Learn the Spark executor-sizing calculation as a repeatable method, not a memorized final number** — the specific numbers change per scenario; the four-step method (partitions → cores → executors → memory-with-multiplier) does not.

---

## 34.8 Revision Notes

### Key takeaways
1. **Switch activity** = ADF's case/switch statement, routing different files/values to different downstream activities — sanitize comparison values of special characters first.
2. **Dynamic column mapping** = capture a Copy Activity's mapping JSON (`translator` property) as a reusable **Object-type parameter**, referenced via dynamic content, rather than hardcoding it per activity.
3. **Spark executor sizing (the "world famous" question)**: partitions = data size ÷ 128 MB default → cores = partition count (for max parallelism) → executors = cores ÷ ~5 (cores-per-executor rule of thumb) → total executor memory = (cores × partition size) × ~3.5–4 (to account for Spark's ~60% pool, further split ~50/50 storage/execution).
4. **The reasoning behind the memory multiplier, not just the final number, is what interviewers actually probe.**

### Cheat sheet
```
Switch case gotcha : sanitize with replace() — special chars (e.g. '.') break case matching
Dynamic mapping     : Copy Activity Code view -> copy "translator" JSON
                       -> Object-type pipeline parameter -> reference via dynamic content
Spark sizing (10 GB example):
  Partitions  = 10 GB / 128 MB default  ≈ 80
  Cores       = 1 per partition (max parallelism) = 80
  Executors   = cores / 5 (cores-per-executor rule of thumb) = 16
  Exec memory = (5 cores x 128 MB ≈ 640 MB) x 3.5-4  ≈ 2.5 GB total per executor
  Why the multiplier: Spark pool ≈60% of executor mem, split ~50/50 storage/execution
```

### Flashcards
| Q | A |
|---|---|
| ADF's case/switch statement activity? | Switch |
| Function to sanitize a Switch comparison value? | `replace()` |
| Best storage type for a reusable dynamic mapping? | Object-type pipeline parameter |
| Spark's default partition size? | 128 MB |
| Common cores-per-executor rule of thumb? | 5 |
| Approx. % of executor memory in Spark's unified pool? | ~60% |
| How is that pool split between storage and execution? | ~50/50 |
| Multiplier applied to raw execution-memory need for total executor memory? | ~3.5 to 4 |

### Quick revision (30 seconds)
Switch activity routes different files/values to different activities — sanitize comparison values with `replace()` when special characters would otherwise break case matching. Dynamic column mapping: capture a Copy Activity's mapping as an Object-type pipeline parameter (from its Code view's `translator` property), referenced dynamically rather than hardcoded per activity. The "world famous" Spark sizing question: for N GB of data, partitions = N GB ÷ 128 MB; cores = partition count for max parallelism; executors = cores ÷ ~5; total executor memory = (cores × 128 MB) × ~3.5–4, because Spark's unified memory pool is only ~60% of total executor memory, itself split ~50/50 between storage and execution — know *why* the multiplier exists, not just its value. This closes the scenario-based interview series. Next: the end-to-end NYC Taxi capstone project, combining ADF, Databricks/PySpark, Delta Lake, and the medallion architecture into one complete build.
