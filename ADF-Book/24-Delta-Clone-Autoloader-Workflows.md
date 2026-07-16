# Chapter 24 — Deep Clone vs. Shallow Clone, Autoloader Streaming & Databricks Workflows

> **Part V — Azure Databricks, Spark & Delta Lake**
>
> This chapter closes out the Databricks masterclass with three practically distinct capabilities: **cloning** a Delta table (deep vs. shallow), **Autoloader** — Databricks' incremental file-ingestion engine built on Structured Streaming — and **Workflows**, the notebook-orchestration/scheduling layer. Together with Chapters 19–23, this completes the modern Databricks toolkit before the book turns to Synapse Analytics and data warehousing.

---

## 24.1 Deep Clone vs. Shallow Clone ⭐⭐

### The concept
Both commands **clone** (copy) a Delta table — but differ in exactly what gets duplicated:

| | **Deep Clone** | **Shallow Clone** |
|---|---|---|
| What's copied | **Metadata AND data** — a full, independent physical copy | **Metadata only** — the data files are *referenced*, not duplicated |
| Analogy | Equivalent to `CREATE TABLE AS SELECT` (CTAS) — a genuinely new, independent copy | A lightweight "pointer" table sharing the source's underlying files |
| Source requirement | Works from **any** table type (managed or external) | **Only supported as a clone of a Managed table** — the course's own live attempt to shallow-clone an *external* table failed with an explicit error confirming this |
| Independence after cloning | Fully independent — updates to the source **never** affect the clone, and vice versa | Also logically independent for querying, but relies on the source's physical files existing |

```sql
-- Deep clone: full data + metadata copy
CREATE TABLE man_cata.man_schema.deep_clone_table
DEEP CLONE man_cata.man_schema.delta_table;

-- Shallow clone: metadata only — SOURCE MUST BE A MANAGED TABLE
CREATE TABLE man_cata.man_schema.shallow_table
SHALLOW CLONE man_cata.man_schema.man_table;  -- man_table must be Managed
```

### Verifying independence
After deep-cloning, updating the **source** table and re-querying the **clone** shows the clone **unchanged** — proof the clone is a fully separate physical copy. `DESCRIBE HISTORY` on the clone shows its own **version 0** with `operation = CLONE` and a recorded **source version** (e.g., "cloned from source version 4") — meaning the clone captures the source **as of that specific version**, ignoring any later source versions entirely, past or future.

### Verifying physical storage
`DESCRIBE EXTENDED` on the deep clone reveals its location under the metastore's managed storage, containing **both** a populated `_delta_log` **and actual Parquet data files** — confirming real data was physically copied. Repeating this on a **shallow clone** shows a location containing **only** the `_delta_log` (metadata) — **no data files physically present there** — the clone's queries transparently resolve back to the original source table's physical files.

```mermaid
flowchart LR
    subgraph Deep["Deep Clone"]
        DC["New table:<br/>_delta_log + FULL COPY of Parquet data"]
    end
    subgraph Shallow["Shallow Clone (managed source only)"]
        SC["New table:<br/>_delta_log ONLY — no data files;<br/>queries resolve back to source's files"]
    end
```

> 📌 **Interview one-liner:** *"Deep clone = physically independent full copy (works from any source type); shallow clone = metadata-only reference, faster/cheaper, but only supported when cloning a managed table."*

---

## 24.2 Autoloader — Incremental File Ingestion via Structured Streaming ⭐⭐⭐

### Concept overview
**Autoloader** is Databricks' mechanism for **incrementally ingesting new files** arriving in a source location, **without reprocessing files already ingested** — built on top of **Spark Structured Streaming**, but usable without deep streaming expertise.

### Why it exists
**The scenario:** a source folder has one file today; two more arrive tomorrow. A naive re-run of a batch job would reprocess **all three** files. Autoloader instead **tracks what's already been ingested** and processes **only the new arrivals** — the streaming equivalent of the watermark-based incremental load pattern from ADF (Chapter 14), but implemented via Spark's streaming engine and Databricks' own checkpoint mechanism rather than a hand-built JSON watermark file.

### How it tracks state — the checkpoint mechanism
Autoloader creates a **checkpoint location** containing two logical parts:
- **Schema tracking** — the source's inferred schema is cached at a schema location, so it doesn't need to be re-inferred on every micro-batch; if the schema evolves, this cached copy can be refreshed.
- **Sync/offset tracking** — a **RocksDB**-backed metadata store (visible as a `sources/.../rocksdb` folder inside the checkpoint directory) recording exactly which files have already been processed, so subsequent runs skip them.

```mermaid
flowchart TD
    Source["Source folder<br/>(files arrive over time)"] --> RS["spark.readStream<br/>.format('cloudFiles')<br/>.option('cloudFiles.format','parquet')<br/>.option('cloudFiles.schemaLocation', schemaPath)<br/>.load(sourcePath)"]
    RS --> WS["df.writeStream<br/>.format('delta')<br/>.option('checkpointLocation', checkpointPath)<br/>.trigger(processingTime='10 seconds')<br/>.start(sinkPath)"]
    WS --> Checkpoint["checkpoint/<br/>├─ offsets & commits (progress tracking)<br/>└─ sources/.../rocksdb (which files already processed)"]
    WS --> Sink["Sink location<br/>(only NEW files land here on each run)"]
```

### Building it, step by step
```python
from pyspark.sql import functions as F

df = (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "parquet")          # the SOURCE file format
    .option("cloudFiles.schemaLocation", "abfss://mycontainer@storageaccount.dfs.core.windows.net/autosync/check")
    .load("abfss://mycontainer@storageaccount.dfs.core.windows.net/autosource")
)

(df.writeStream
   .format("delta")                                   # the SINK format
   .option("checkpointLocation", "abfss://mycontainer@storageaccount.dfs.core.windows.net/autosync/check")
   .trigger(processingTime="10 seconds")
   .start("abfss://mycontainer@storageaccount.dfs.core.windows.net/autosync/data")
)
```

**Key pieces explained:**
- **`format("cloudFiles")`** — the special Autoloader source format (not a literal file format like `parquet`/`csv` — it's Databricks' incremental-file-detection engine wrapping whatever real format you specify via `cloudFiles.format`).
- **`cloudFiles.format`** — the actual format of the files arriving in the source (parquet, csv, json, etc.).
- **`cloudFiles.schemaLocation`** — where the inferred schema is cached; **mandatory** for Autoloader, since streaming queries need a stable schema reference across micro-batches rather than re-inferring it every time.
- **`readStream` vs. `read`** — the entire distinction between batch and streaming DataFrames in PySpark boils down to swapping `spark.read` for `spark.readStream` (and correspondingly `df.write` for `df.writeStream`) — conceptually simple, even though it activates a fundamentally different (continuous, micro-batch) execution model underneath.
- **Lazy evaluation reminder:** defining `df` via `readStream` does **nothing** on its own — Spark's lazy evaluation means no data moves until an **action** (here, `.writeStream(...).start(...)`) actually triggers execution. This is the same lazy-evaluation principle governing ordinary batch DataFrames, just applied to the streaming API.
- **`checkpointLocation`** — mandatory on the **write** side; this is what lets subsequent runs know which files were already processed, enabling the "only ingest what's new" behavior.
- **`trigger(processingTime="10 seconds")`** vs. **`trigger(availableNow=True)`**:
  - `processingTime="<interval>"` — **continuous/live streaming**: the query stays running, checking for new data every interval (here, every 10 seconds) indefinitely, until manually stopped.
  - `availableNow=True` — **batch-style trigger**: processes all currently-available new data once, then **stops automatically** — appropriate when you want incremental behavior but not a continuously-running query.

### Verifying it works
1. Start the stream with one file already in the source — the **Raw Data / query progress log (QPL)** panel (a live graph plus structured batch-by-batch metrics: batch ID, timestamp, processing time) shows it ingesting.
2. Upload a **second** file to the source while the stream is running — the graph visibly spikes again, confirming the new file was picked up **automatically**, with no manual re-trigger.
3. Check the sink — it now contains **exactly two files** (the two that were ever uploaded), **not three** and not duplicated — proof the incremental, exactly-once-per-file behavior works as intended.

> ⚠️ **Critical operational reminder, stated directly by the course:** **stop a continuously-running (`processingTime`) stream when you're done** — an unattended streaming query billed continuously is a classic way to receive an unpleasant surprise from your manager (or your own cloud bill). `availableNow=True` avoids this risk entirely for workloads that don't genuinely need continuous, always-on processing.

---

## 24.3 Workflows — Orchestrating Notebooks as Scheduled Jobs

### Concept overview
**Workflows** is Databricks' native job-orchestration layer: define one or more **tasks** (typically notebooks), connect them into a **DAG** (Directed Acyclic Graph — sequential/dependent execution order), and run or schedule the whole thing.

### Building a simple two-task workflow
1. **Workflows → Create Job.**
2. **Task 1**: name it, type **Notebook**, point at an existing notebook path, **Confirm**.
3. **Task 2**: **+ add task**, type **Notebook**, point at a second notebook, connected to depend on Task 1's completion.
4. **Run now** — Databricks executes Task 1, then (on its success) Task 2, visualized as a running DAG with per-task status, start time, run ID.

### A genuine, instructive cost/performance gotcha: Job Clusters vs. an existing all-purpose cluster
By default, each **task** in a Workflow can spin up its **own dedicated job cluster** — provisioned fresh for that run and torn down afterward. This is **correct for genuinely independent, schedulable production jobs** (isolation, clean cost attribution per job) but is **needlessly slow for learning/testing**, since every run pays a fresh cluster cold-start cost. The fix demonstrated live: explicitly **reassign each task to use an already-running, existing all-purpose cluster** (the one already created earlier in the session) instead of the default job-cluster behavior — dramatically speeding up iterative testing, at the cost of losing the clean per-job resource isolation a dedicated job cluster provides.

> 📌 **The trade-off to state precisely in an interview:** **Job clusters** (default): isolated, auto-provisioned/torn-down per run — the right choice for production, since cost and blast radius are cleanly scoped per job. **An existing/shared all-purpose cluster**: much faster iteration during development (no cold start), but shares compute (and cost/contention) across whatever else is using that cluster — not the production-appropriate default.

---

## 24.4 Real Project Examples

| Industry | Applying these three capabilities |
|---|---|
| **Healthcare** | Deep clone used to snapshot a patient-records table before a risky schema migration, providing a fully independent rollback copy; shallow clone used for cheap, fast dev/test copies of large managed reference tables. |
| **Banking** | Autoloader with `processingTime` continuous triggering ingests real-time transaction files as they land, with RocksDB-backed checkpointing ensuring exactly-once file processing even after job restarts. |
| **Retail** | Workflows orchestrate a nightly two-task job: ingest (Task 1) → transform-and-aggregate (Task 2), each running on a shared cluster during dev, switched to dedicated job clusters for the production schedule. |
| **Manufacturing** | Autoloader with `availableNow=True` used for a daily batch catch-up job processing whatever sensor files accumulated overnight, without needing an always-on streaming query. |

---

## 24.5 Interview Preparation

### Beginner
**Q1. Deep clone vs. shallow clone — key difference? ⭐⭐⭐**
Deep clone copies both metadata and data (a fully independent physical copy); shallow clone copies only metadata, referencing the source's existing files — and is only supported when the source is a Managed table.

**Q2. What problem does Autoloader solve? ⭐⭐⭐**
Incrementally ingesting only newly-arrived files in a source location, without reprocessing files already ingested — avoiding full reprocessing on every run.

### Intermediate
**Q3. What is `cloudFiles` in an Autoloader read stream, and how does it relate to `cloudFiles.format`? ⭐⭐**
`cloudFiles` is Autoloader's special streaming source format (Databricks' incremental file-detection engine); `cloudFiles.format` specifies the actual underlying file format (parquet, csv, json) of the files being ingested.

**Q4. Why is `cloudFiles.schemaLocation` mandatory, and what does it store?**
It caches the source's inferred schema so streaming micro-batches don't need to re-infer it every time; if the schema evolves, this cached location can be refreshed rather than requiring the whole stream to restart schema-blind.

**Q5. `processingTime` vs. `availableNow` triggers — when would you use each? ⭐⭐**
`processingTime="<interval>"` keeps the query continuously running, checking for new data on that interval indefinitely — for true real-time/near-real-time ingestion. `availableNow=True` processes all currently-available new data once and stops — appropriate for scheduled/batch-style incremental jobs that don't need a continuously-running query.

**Q6. Why did a shallow clone attempt fail against an external table?**
Shallow clone is only supported when cloning a Managed table — attempting it against an External table source produces an explicit unsupported-operation error.

### Senior / Architecture
**Q7. Design an ingestion strategy choosing between Autoloader with continuous triggering vs. availableNow triggering for two different pipelines.**
A pipeline needing near-real-time visibility into arriving transaction files: continuous `processingTime` trigger, accepting the always-on compute cost. A pipeline that only needs to catch up on overnight file accumulation once per day: `availableNow=True`, avoiding continuous billing for a workload that doesn't need it.

**Q8. When would you use dedicated job clusters vs. an existing all-purpose cluster for a Workflows job in production?**
Dedicated job clusters for production schedules — clean cost attribution and resource isolation per job, no contention with unrelated workloads. An existing all-purpose cluster only during active development/testing, purely to avoid repeated cold-start delays — never as the production default, since it shares (and obscures) cost and resource contention across whatever else uses that cluster.

### Scenario / Tricky
**Q9. "We forgot to stop a continuously-triggered Autoloader stream and got an unexpectedly high bill."** Exactly the risk `processingTime` triggers carry — they run indefinitely until manually stopped; either remember to explicitly stop them, or use `availableNow=True` for workloads that don't need continuous processing.
**Q10. "Our shallow clone command failed with an error about unsupported table type."** The source table is External, not Managed — shallow clone requires a Managed source; use deep clone instead if the source must remain External, or clone from a Managed table if one is available.

---

## 24.6 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| "Shallow clone... table type not managed" | Attempted shallow clone against an External table | Use deep clone, or clone from a Managed source |
| Autoloader query does nothing after being defined | Lazy evaluation — only `readStream` was defined, no `writeStream(...).start()` action triggered | Add the write-stream action to actually execute the query |
| Second uploaded file not picked up | Missing/incorrect `checkpointLocation`, or stream not actually running | Verify checkpoint path is set and the stream is active |
| Unexpectedly slow Workflow task execution during testing | Default job-cluster cold start on every run | Reassign the task to an already-running cluster for iterative development |
| Ongoing, unexpected compute cost | A `processingTime`-triggered stream left running indefinitely | Explicitly cancel/stop streaming queries when done; prefer `availableNow=True` where continuous processing isn't required |

---

## 24.7 Best Practices

- **Use deep clone for genuinely independent copies** (testing risky changes, cross-environment promotion); **use shallow clone only for quick, cheap, managed-table-sourced dev/test references** where physical data duplication isn't needed.
- **Always set `cloudFiles.schemaLocation` and `checkpointLocation`** for any Autoloader pipeline — both are foundational to correct incremental behavior, not optional tuning.
- **Choose `availableNow=True` by default** unless a workload genuinely requires continuous, low-latency ingestion — it avoids the "forgot to stop it" cost risk entirely.
- **Use dedicated job clusters for production Workflows**; reserve shared all-purpose clusters for development-time iteration speed only.
- **Always explicitly stop continuously-triggered streaming queries** once testing/monitoring is complete.

---

## 24.8 Revision Notes

### Key takeaways
1. **Deep clone**: full metadata + data copy, works from any source type. **Shallow clone**: metadata-only, **managed tables only** as source.
2. **Autoloader** = incremental file ingestion via Spark Structured Streaming (`readStream`/`writeStream`), using `format("cloudFiles")` plus `cloudFiles.format` for the real underlying format.
3. **`cloudFiles.schemaLocation`** caches inferred schema; **`checkpointLocation`** (RocksDB-backed) tracks which files are already processed.
4. **`processingTime` trigger** = continuous, must be manually stopped; **`availableNow=True`** = one-shot batch-style incremental catch-up, stops automatically.
5. **Workflows** orchestrate notebooks as DAG tasks; default **job clusters** (production-appropriate, isolated) vs. reassigning to an **existing cluster** (faster dev iteration, not production-appropriate).

### Cheat sheet
```
DEEP CLONE  : full data+metadata copy, any source type   (~ CTAS)
SHALLOW CLONE: metadata only, MANAGED table source ONLY
Autoloader  : spark.readStream.format("cloudFiles")
                .option("cloudFiles.format", "<real format>")
                .option("cloudFiles.schemaLocation", "<path>")
                .load("<source path>")
              .writeStream.format("delta")
                .option("checkpointLocation", "<path>")
                .trigger(processingTime="10 seconds")   OR   .trigger(availableNow=True)
                .start("<sink path>")
Checkpoint contents: offsets/commits + sources/.../rocksdb (already-processed tracking)
Workflows   : Create Job -> tasks (notebooks) -> DAG dependencies -> Run now / schedule
Job cluster (default, production) vs. existing cluster (dev-speed only)
```

### Flashcards
| Q | A |
|---|---|
| Which clone type only works from a Managed source? | Shallow clone |
| Which clone type physically copies the data? | Deep clone |
| Autoloader's special streaming source format name? | `cloudFiles` |
| What does `cloudFiles.schemaLocation` store? | The cached inferred schema |
| Trigger that runs continuously until stopped? | `processingTime="<interval>"` |
| Trigger that processes once and stops automatically? | `availableNow=True` |
| Metadata store tracking already-processed files? | RocksDB, inside the checkpoint location |
| Default cluster type per Workflow task? | A dedicated, auto-provisioned job cluster |

### Quick revision (30 seconds)
Deep clone = full independent copy (any source); shallow clone = metadata-only, managed-table sources only. Autoloader ingests incrementally via `readStream.format("cloudFiles")` (real format via `cloudFiles.format`, cached schema via `cloudFiles.schemaLocation`) into `writeStream` with a mandatory `checkpointLocation` (RocksDB-tracked) — `processingTime` triggers run continuously (remember to stop them!), `availableNow=True` runs once and stops. Workflows orchestrate notebooks as DAG tasks; default job clusters suit production isolation, while reassigning tasks to an existing cluster only speeds up development iteration. This completes the Databricks masterclass — Part VI turns to Azure Synapse Analytics and data warehousing fundamentals.
