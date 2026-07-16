# Chapter 26 — Synapse Pipelines, Incremental Loading & Mapping Data Flow Transformations

> **Part VI — Azure Synapse Analytics & Dimensional Data Warehousing**
>
> With the workspace provisioned (Chapter 25), this chapter builds the **staging (bronze) and transform (silver) layers** using Synapse's embedded pipeline and Data Flow engines — the same technology as standalone ADF, wearing Synapse's UI. It also nails down the **incremental loading concept** conceptually (a "delta of previous load vs. current load" framing that recurs across every data platform in this book) before Chapter 27 turns the silver-layer files into an actual queryable data warehouse.

---

## 26.1 Touring Synapse Studio

| Area | What it is |
|---|---|
| **Data** | Workspace/Linked — connect and browse storage accounts and databases |
| **Develop** | Author SQL scripts, notebooks, Data Flows — everything you *write* lives here |
| **Integrate** | **This is Azure Data Factory, embedded and renamed.** Same pipelines, activities, Linked Services, datasets — everything from Part II–III applies directly |
| **Monitor** | Pipeline run history — identical concept to ADF's Monitor tab |
| **Manage** | Linked Services (connections), plus Synapse-specific resources |
| **Apache Spark pools** | Synapse's own Spark compute — an alternative to hand-writing PySpark if you don't yet know Spark: use **Mapping Data Flow** instead (§26.3), which compiles to Spark behind a drag-and-drop UI, identical in concept to ADF's Data Flow (Chapter 10) |

> 📌 **The core message worth repeating for interviews:** *"Integrate in Synapse **is** Azure Data Factory — same engine, same UI, just embedded and renamed."* Everything learned in Parts II–III (Linked Services, Datasets, Copy Activity, pipelines, triggers) transfers **directly**, with zero conceptual translation needed.

---

## 26.2 Building the Bronze/Staging Ingestion Pipeline

### The linking prerequisite: Access Control on the external Data Lake
Because this project's Data Lake is a **separate, external resource** from Synapse's own managed storage (Chapter 25), Synapse's workspace identity must be **explicitly granted access** before any pipeline can touch it:

1. Storage account → **Access Control (IAM) → Add role assignment** → role: **Storage Blob Data Contributor**.
2. **Assign access to**: Managed identity → select the **Synapse workspace** itself (its system-assigned managed identity).
3. **Review + assign.**

> 📌 **This is the identical pattern used for Databricks' Access Connector (Chapter 20)** — a workspace's managed identity granted a storage role before it can read/write external storage. The specific mechanics (a dedicated "Access Connector" resource for Databricks vs. a direct managed-identity role assignment for Synapse) differ, but the underlying security model — **grant the compute platform's own identity a role on the storage account** — is the same across both platforms.

### Building the Copy Activity
1. **Integrate → + → Pipeline**, name it (e.g., `raw_ingestion`).
2. Drag **Copy data** → rename.
3. **Source**: **+ New dataset** → Azure Data Lake Storage Gen2 → **CSV** → Linked Service: **System Assigned Managed Identity** authentication (now that the role assignment from above permits it) → **Test connection** → browse to `source/` → select the day-zero file.
4. **Sink**: **+ New dataset** → ADLS Gen2 → **Parquet** (recommended over CSV for the same reason as always — Parquet carries its schema) → browse to `bronze/sales/` → filename e.g. `order_day0.parquet`.
5. **Mapping**: **Import schema** — reveals source column types, adjustable (e.g., `unit_price`/`total_amount` to `Int64`, dates to proper date type) before landing.
6. **Debug** → verify the Parquet file lands in `bronze/sales/`.

**Expected result:** the extract step of ETL is complete — data pulled from the lake-as-source and staged into bronze, in Parquet, as a **persistent** staging layer (retaining history, rather than being cleared after each run — a deliberate choice for this project).

---

## 26.3 Incremental Loading — The Concept, Stated Precisely ⭐⭐⭐

### The scenario
Data has been accumulating in the source since January 1st. On **April 13th**, you run your ETL for the first time, loading **everything from Jan 1 through April 13**. On **April 14th**, new data has arrived for that one day. **Do you reload everything from Jan 1 through April 14?**

**No.** You already have Jan 1–Apr 13 safely staged, transformed, and warehoused. Reloading it all again is wasteful — re-reading the same historical data from the source, re-processing it, and potentially re-writing duplicate rows into the warehouse. **Incremental loading loads only the delta** — in this case, just April 14th's new data — appending it to what's already been processed.

```mermaid
flowchart LR
    subgraph Day1["April 13 (first run)"]
        D1["Load Jan 1 -> Apr 13<br/>(everything)"]
    end
    subgraph Day2["April 14 (incremental run)"]
        D2["Load ONLY Apr 14<br/>(the delta since last load)"]
    end
    D1 --> WH["Data Warehouse<br/>(accumulates all history:<br/>Jan 1 - Apr 14)"]
    D2 --> WH
```

### The hands-on illustration (deliberately simplified)
The course explicitly frames this as **conceptual, not a production-grade incremental pipeline** (that full treatment — watermark files, Lookup activities, parameterized queries — is Chapter 14's material, built in ADF; the mechanics transfer directly to Synapse's embedded Integrate tab since it's the same engine):
1. Upload a second file (`order_day1.csv`) to `source/`, representing "yesterday's new data."
2. Edit the Copy Activity's **source** dataset to browse and select **only the new file** (`order_day1.csv`), not both files together.
3. Edit the **sink** filename to `order_day1.parquet` (a distinct output name — critical, so the new load doesn't overwrite the existing `order_day0.parquet`).
4. Re-run — **`bronze/sales/` now contains two files**: `order_day0.parquet` (untouched, from the first run) and `order_day1.parquet` (the new incremental batch) — proof that only the delta was processed, and history was preserved rather than overwritten.

> 📌 **The general principle, restated for any platform:** *"Every incremental-loading solution differs by source type — SQL, files, and APIs each need a different mechanism to identify 'what's new' — but the underlying goal is identical: process only the delta between the previous load and the current one, never the whole history again."* This is precisely why Chapter 14's ADF watermark-JSON pattern, Chapter 24's Databricks Autoloader checkpointing, and this chapter's "just pick the new file" illustration are all different **implementations** of the same **one concept**.

---

## 26.4 Mapping Data Flow — Bronze to Silver Transformation

### Building the transformation pipeline
1. **Integrate → + → Pipeline**, name it (e.g., `transformation_layer`) → drag a **Data Flow** activity onto the canvas (this auto-navigates you into the Data Flow authoring canvas — a faster path than manually creating a Data Flow object first).
2. **Add Source** → rename (e.g., `source_bronze`) → **+ New dataset** → ADLS Gen2, **Parquet** → browse to `bronze/sales/` and select the **whole folder** (not a specific file) — the Data Flow should process every file that has ever landed there.
3. **Source options**: leave "Delete source files after completion" **unchecked** — deleting source files here would break the deliberate choice to keep bronze **persistent** (retaining full history), a direct callback to the transient-vs-persistent staging decision from Chapter 25.
4. Toggle **Data Flow Debug** on (takes 2–3 minutes to provision a cluster) — required for live preview during authoring; **not** required in production, where the pipeline instead runs on Auto-Resolve Integration Runtime without needing the debug cluster at all.

### Transformations demonstrated
**Filter** — keep only orders with `unit_price >= 100`:
```
Filter condition: unit_price >= 100
```
Straightforward row-level filtering, identical in concept to ADF Data Flow's Filter (Chapter 10).

**Derived Column — extracting a domain from an email, the hard way and the working way:**
```
split(customer_email, '@')
```
This produces a **list/array** (e.g., `["alice", "example.com"]`), not a scalar string — attempting to use it directly as a column value produces **null**, because a derived column expects a single value, not a list. The course's live troubleshooting explores several array functions before landing on a working approach:
```
slice(split(customer_email, '@'), 2, 1)
```
- **`slice(array, start, length)`** — extracts a sub-list. **A genuine syntax gotcha:** the start index is **1-based** (matching the Unity Catalog/Spark SQL array-indexing convention from Chapter 21, not 0-based Python/PySpark list indexing) — `slice(..., 2, 1)` means "starting at the 2nd element, take 1 element" — i.e., the domain portion after the `@`.

> 📌 **The deeper lesson, stated explicitly by the course:** *"Mapping Data Flow's function library is not a generic, universal standard — it's specific to Mapping Data Flow itself. When you need an unfamiliar function, look up its documented example rather than assuming it behaves like the equivalent function in PySpark, SQL, or any other language you already know."* This single practical habit — **check the example, don't assume** — resolves the majority of "why doesn't this work like it does in Spark" friction with low-code transformation tools.

### Sink to Silver
**+ Sink** → rename (e.g., `silver_destination`) → **+ New dataset** → ADLS Gen2, **Parquet** → browse to `silver/`, create folder **`enriched_sales`** → no existing schema to import (first run) → **OK**.

> 📌 **Naming convention across the layers, worth memorizing for interviews:** **Bronze = "raw"**, **Silver = "enriched"**, **Gold = "curated"** — common alternate/synonym names for the same three medallion layers, used interchangeably across different organizations' documentation and job postings.

### Running it
Return to the pipeline canvas → **Debug**. Note the **two distinct execution modes** for a Data Flow activity inside a pipeline:
- **Data Flow Debug** (interactive session) — used while *authoring/testing* the Data Flow itself, inside the Data Flow canvas.
- **Integration Runtime** (Auto-Resolve) — used when actually *running the pipeline* (whether via Debug or a real trigger) — provisions its own Spark compute per run, **not** dependent on a manually-toggled debug session.

**Expected result:** `silver/enriched_sales/` contains the transformed Parquet output (10 combined records from both bronze files, filtered and with the derived `domain` column) — but critically, **this is still just a file**, not yet a queryable table. That gap — "where's the table?" — is exactly what Chapter 27's Serverless SQL Pool and external tables resolve.

---

## 26.5 Real Project Examples

| Industry | Incremental loading + transformation patterns |
|---|---|
| **Healthcare** | Daily incremental loads of new/updated encounter records, landing as dated Parquet files in a persistent bronze layer for full auditability of every historical extract. |
| **Banking** | Filter transformations in silver excluding test/void transactions before they ever reach the core warehouse, keeping the gold layer's numbers clean without needing source-system-side filtering. |
| **Retail** | Derived-column domain extraction (this chapter's exact pattern) used to segment customers by email provider for a marketing analytics view. |
| **Manufacturing** | Incremental sensor-file loads keyed by date-stamped filenames, mirroring this chapter's "just pick the new file" illustration at a conceptual level, formalized with watermark logic in production. |

---

## 26.6 Interview Preparation

### Beginner
**Q1. What is the "Integrate" tab in Synapse Studio? ⭐⭐⭐**
Azure Data Factory, embedded directly into Synapse and renamed — same pipelines, activities, Linked Services, and datasets as standalone ADF.

**Q2. Define incremental loading in one sentence. ⭐⭐⭐**
Loading only the delta of new/changed data since the last successful load, rather than reprocessing the entire historical dataset every run.

### Intermediate
**Q3. Why must a Synapse workspace be explicitly granted a storage role before accessing an external Data Lake? ⭐⭐**
The Data Lake is a separate resource from Synapse's own managed storage; Synapse's managed identity needs an explicit role assignment (e.g., Storage Blob Data Contributor) on that storage account before any pipeline can read/write it — the same underlying security pattern as Databricks' Access Connector.

**Q4. Why did `split(email, '@')` alone fail to populate a derived column, and what fixed it? ⭐⭐**
`split()` returns a list/array, not a scalar value a derived column can directly hold; wrapping it with `slice(array, start, length)` extracts a specific element as a usable value — noting the 1-based indexing convention.

**Q5. Why does bronze remain "persistent" in this project rather than deleting source files after ingestion?**
To retain full historical extracts for auditability/reprocessing — a deliberate architectural choice (transient vs. persistent staging, Chapter 25), not the only valid option.

### Senior / Architecture
**Q6. Why is "every incremental loading solution is different" a genuinely important principle rather than a hedge?**
Because the mechanism for identifying "what's new" is fundamentally source-type-dependent — a timestamp/watermark column for SQL sources, file-arrival tracking (checkpoints) for file sources, pagination/cursor tokens for APIs — there is no single universal incremental-load recipe; understanding the *concept* (process only the delta) matters more than memorizing one implementation.

**Q7. When would you use Synapse's Spark Pools directly instead of Mapping Data Flow for transformation?**
When the team already has strong PySpark/Scala expertise and needs fine-grained control, custom libraries, or complex logic beyond what the visual Data Flow canvas expresses cleanly — Mapping Data Flow trades some flexibility for accessibility and transparency to non-Spark-fluent team members (the same trade-off discussed for ADF Data Flow in Chapter 10).

### Scenario / Tricky
**Q8. "Our Data Flow's derived column returns null for what should be a simple string extraction."** Very likely a function returning an array/list where a scalar was expected (as with `split()`) — check the function's actual return type via its documented example rather than assuming behavior from another language/tool.
**Q9. "After transforming data into the silver layer, we can't query it as a table."** Expected — Mapping Data Flow lands files, not tables; a separate step (creating an external table over those files, via a Serverless SQL Pool — Chapter 27) is required to make the data queryable as a table.

---

## 26.7 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| Copy Activity/Data Flow can't access the external Data Lake | Synapse's managed identity lacks a storage role assignment | Grant Storage Blob Data Contributor to the Synapse workspace's managed identity on the storage account |
| Incremental run overwrites the previous day's bronze file | Sink filename left the same across runs | Use a distinct filename per incremental batch (e.g., date-stamped) |
| Derived column shows null after using `split()` | `split()` returns an array, not a scalar | Extract a specific element via `slice()` (1-based indexing) or an equivalent array function |
| "Where is the table?" confusion after landing silver data | Mapping Data Flow only writes files, not queryable tables | A separate external-table creation step (Serverless SQL Pool) is required — see Chapter 27 |
| Data Flow preview never loads | Data Flow Debug cluster still starting (2–3 minutes) | Wait for the green ready indicator before expecting preview data |

---

## 26.8 Best Practices

- **Treat Synapse's "Integrate" tab as literally ADF** — apply every Part II–III convention (naming, retry policies, parameterization) without re-learning anything.
- **Grant the minimum necessary role (Storage Blob Data Contributor)** to a workspace's managed identity, not a broader role, when linking external storage.
- **Use distinct, non-overwriting sink filenames for every incremental batch** landing in a persistent bronze layer.
- **When an unfamiliar Mapping Data Flow function doesn't behave as expected, check its documented example rather than assuming parity with PySpark/SQL** — array-handling and indexing conventions differ.
- **Remember Mapping Data Flow output is always files, never tables** — plan for a separate table-creation step over those files.

---

## 26.9 Revision Notes

### Key takeaways
1. Synapse's **Integrate** tab **is** Azure Data Factory, embedded and renamed — zero conceptual translation needed from Parts II–III.
2. **Incremental loading** = process only the delta since the last load; the *concept* is universal, the *mechanism* is source-type-specific (SQL watermark, file-arrival checkpoint, API pagination cursor).
3. A workspace's **managed identity needs an explicit storage role** before touching an external Data Lake — same pattern as Databricks' Access Connector.
4. Mapping Data Flow functions (e.g., `split()`, `slice()`) are **specific to Mapping Data Flow**, not a universal standard — check documented examples, don't assume PySpark/SQL parity; array indexing is **1-based**.
5. Mapping Data Flow output is **always files** — a separate step (Chapter 27) is required to expose them as queryable tables.

### Cheat sheet
```
Synapse "Integrate" = embedded Azure Data Factory (identical engine)
Workspace access to external lake: Storage Blob Data Contributor -> workspace managed identity
Incremental load  : process only the delta since last load (mechanism = source-type-specific)
Layer synonyms     : bronze=raw | silver=enriched | gold=curated
split(email,'@')   -> returns an ARRAY, not scalar
slice(array, start, length) -> 1-based indexing! use to extract a scalar element
Data Flow output   : ALWAYS files, never a queryable table by itself
```

### Flashcards
| Q | A |
|---|---|
| What is Synapse's "Integrate" tab, really? | Azure Data Factory, embedded and renamed |
| Role needed for Synapse to access an external Data Lake? | Storage Blob Data Contributor (on the workspace's managed identity) |
| Alternate name for the silver layer? | Enriched |
| Alternate name for the gold layer? | Curated |
| Why did `split()` alone fail in a derived column? | It returns an array, not a scalar value |
| Indexing convention in Mapping Data Flow's `slice()`? | 1-based |
| Does Mapping Data Flow ever produce a queryable table directly? | No — only files |

### Quick revision (30 seconds)
Synapse's Integrate tab is literally embedded Azure Data Factory — everything from Parts II–III transfers directly. Grant the workspace's managed identity a Storage Blob Data Contributor role before it can touch an external Data Lake. Incremental loading means processing only the delta since the last run — universal concept, source-specific mechanism. Mapping Data Flow transforms bronze into silver using functions like `split()` (returns an array, not a scalar — extract with `slice()`, 1-based indexing) — but always produces files, never tables, on its own. Next chapter closes that gap: Serverless vs. Dedicated SQL Pools, and creating external tables over those silver-layer files.
