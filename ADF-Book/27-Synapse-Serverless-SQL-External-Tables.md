# Chapter 27 — Serverless SQL Pools & External Tables: Turning Files into Queryable Tables

> **Part VI — Azure Synapse Analytics & Dimensional Data Warehousing**
>
> Chapter 26 ended with data safely transformed into silver-layer Parquet files — but "where's the table?" A file is not a table. This chapter is the answer: **Serverless SQL Pools** and the three-part setup (**master key → database scoped credential → external data source → external file format**) that lets Synapse build a genuine, queryable **external table directly on top of lake files** — the architectural core of the modern lakehouse-warehouse hybrid.

---

## 27.1 Serverless SQL Pool vs. Dedicated SQL Pool ⭐⭐⭐

### The fundamental architectural difference
| | **Dedicated SQL Pool** | **Serverless SQL Pool** |
|---|---|---|
| Data ownership | The pool **owns** the data — data is physically loaded/imported *into* the dedicated pool's own storage | The pool **never owns the data** — files remain in the Data Lake; the pool provides *compute only*, layered on top |
| Compute/storage coupling | Coupled — you provision and pay for a fixed compute tier regardless of usage | **Decoupled** — compute is billed per query (~$5/TB scanned), storage is billed separately as ordinary Data Lake storage |
| Cost model | Provisioned, continuous (like a traditional warehouse appliance) | Pay-per-query, no idle cost |
| Industry trend | The **traditional** approach — increasingly less favored | **The modern default** — "every organization is switching from dedicated to serverless" |

### Why this matters architecturally
> 📌 **This is the exact same "isolate compute from storage" principle underlying the lakehouse movement broadly** (Databricks' Unity Catalog external tables, Chapter 20–21; ADF/Synapse's own medallion patterns): storing data as **files** in cheap, elastic lake storage, and creating **compute on demand** on top of it, is cheaper and more flexible than the classical pattern of physically loading data into an expensive, always-on proprietary warehouse engine.

### What Serverless SQL Pool enables: External Tables
The mechanism that makes "a table that is really just files" possible is the **external table** — a **logical/skeleton structure** (schema, column names, types) that, when queried, transparently reads from the underlying lake files. **"You can create a table on top of a file — the table is the blueprint; the actual data lives in the files."**

---

## 27.2 The Three-Part Setup for External Tables ⭐⭐⭐

Creating an external table requires three prerequisite objects, built once and reused for every table afterward:

```mermaid
flowchart TD
    MK["1. MASTER KEY<br/>(encrypts credentials in this database — created once per database)"]
    MK --> DSC["2. DATABASE SCOPED CREDENTIAL<br/>(identity: e.g. Managed Identity)"]
    DSC --> EDS["3. EXTERNAL DATA SOURCE<br/>(binds the credential to a storage LOCATION,<br/>at CONTAINER level)"]
    EDS --> EFF["4. EXTERNAL FILE FORMAT<br/>(e.g. PARQUET + SNAPPY compression, or DELTA)"]
    EFF --> ET["CREATE EXTERNAL TABLE<br/>= schema definition + LOCATION (relative to data source)<br/>+ DATA_SOURCE + FILE_FORMAT"]
```

### Step 1 — Master Key (once per database)
```sql
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<a genuinely complex password>';
```
Every database needing scoped credentials requires a master key first — a foundational SQL Server/Synapse concept, not Synapse-specific. **Create it once and never touch it again** — the password itself is not something you'll need to remember or reuse for normal operations.

### Step 2 — Database Scoped Credential
```sql
CREATE DATABASE SCOPED CREDENTIAL synapse_creds
WITH IDENTITY = 'Managed Identity';
```
> ⚠️ **A real, common mistake caught live:** running this while the active database context is `master` instead of the actual data warehouse database (`sales_data_warehouse` in this project) produces an error — database-scoped objects must be created **inside the target database**, not master.

**Why Managed Identity over a SAS token:** Microsoft's own documentation examples often show SAS-token-based credentials, but the course explicitly recommends **Managed Identity** — no secret ever appears in the script (SAS tokens are literal embedded secrets; nobody wants that in version-controlled SQL). This directly parallels the same "prefer managed identity over embedded keys" guidance already established for ADF Linked Services (Chapter 12) and Databricks Access Connectors (Chapter 20).

### Step 3 — External Data Source
```sql
CREATE EXTERNAL DATA SOURCE silver_source
WITH (
    LOCATION = 'abfss://silver@<storageaccount>.dfs.core.windows.net/',
    CREDENTIAL = synapse_creds
);
```
- **`LOCATION`**: the Data Lake path this data source represents.
- ⭐⭐⭐ **Critical best practice, learned via a real live mistake:** register the external data source **at the container level** (`.../silver/`), **not** deeper (e.g., not `.../silver/enriched_sales/`). The course's own first attempt registered it down to a specific folder — subsequent `OPENROWSET`/table queries then failed with *"content of directory cannot be listed"* until the data source was **dropped and recreated at the container root**. Registering at container level lets every table/query beneath it simply supply the **relative sub-path**, rather than requiring a brand-new data source per folder.
- **`CREDENTIAL`**: references the scoped credential from Step 2.

### Step 4 — External File Format
```sql
CREATE EXTERNAL FILE FORMAT parquet_format
WITH (
    FORMAT_TYPE = PARQUET,
    DATA_COMPRESSION = 'org.apache.hadoop.io.compress.SnappyCodec'
);

CREATE EXTERNAL FILE FORMAT delta_format
WITH (
    FORMAT_TYPE = DELTA
);
```
- **Parquet**: specify **Snappy** compression (the industry-standard codec for Parquet — consistent with Chapter 16's Data Flow sink guidance).
- **Delta**: no compression clause needed — Delta manages its own storage format internally (Chapter 23).
- **One external file format per distinct format** you'll use — reused across every table of that format, exactly like the external data source.

> 💡 **A genuinely instructive point the course makes explicitly:** *"You can see in front of your eyes how different this is from your fundamentals — always try to integrate your fundamentals with a technology. Grasping definitions alone isn't understanding; using a technology alongside the concept is what actually cements it."* This is the pedagogical thesis of the whole chapter — dimensional modeling concepts (next chapter) only click once seen implemented in a real platform.

---

## 27.3 Creating the External Table

```sql
CREATE SCHEMA silver;   -- and: CREATE SCHEMA gold;   (separate schemas per layer)

CREATE EXTERNAL TABLE silver.silver_table (
    order_id       VARCHAR(100),
    order_date     DATE,
    customer_id    VARCHAR(100),
    customer_name  VARCHAR(100),
    customer_email VARCHAR(100),
    product_id     VARCHAR(100),
    product_category VARCHAR(100),
    region_id      VARCHAR(100),
    country        VARCHAR(100),
    quantity       INT,
    unit_price     INT,
    total_amount   INT,
    domain         VARCHAR(100)
)
WITH (
    LOCATION   = 'enriched_sales',        -- relative to the data source's container root
    DATA_SOURCE = silver_source,
    FILE_FORMAT = parquet_format
);
```

### Discovering the schema before writing it — `OPENROWSET`
Before hand-authoring the `CREATE EXTERNAL TABLE` schema, you need to actually **know** the file's columns and types. Right-click a file in **Data → Linked → (storage account) → silver → enriched_sales** → **New SQL Script → Select TOP 100 rows** → choose file type **Parquet** → Synapse **auto-generates** an `OPENROWSET` query:
```sql
SELECT TOP 100 *
FROM OPENROWSET(
    BULK 'enriched_sales',
    DATA_SOURCE = 'silver_source',
    FORMAT = 'PARQUET'
) AS query1;
```
- **`OPENROWSET`** is Synapse's function for **querying a file directly**, without any table object — the exact same capability as Databricks' "query files directly" (Chapter 21) or ADF's implicit file-preview features, applied here via T-SQL syntax.
- Running this reveals the actual column names/types present in the Parquet file — the raw material for hand-authoring the `CREATE EXTERNAL TABLE` schema definition above.
- **`OPENROWSET` also supports an inline schema override via `WITH (...)`** — useful for renaming a column on the fly without altering the underlying file:
  ```sql
  SELECT * FROM OPENROWSET(
      BULK 'enriched_sales', DATA_SOURCE = 'silver_source', FORMAT = 'PARQUET'
  ) WITH (order_number VARCHAR(100) 1) AS query1;
  ```
  The trailing `1` maps the new alias `order_number` to the **first ordinal column position** in the file — a lightweight, no-DDL renaming trick for ad hoc querying.

### A realistic debugging sequence worth internalizing
The live build hits, in order: (1) a typo (`enrich_sales` vs. the actual folder `enriched_sales` — "location doesn't exist" is the tell for a bad path/typo, a genuinely useful heuristic to remember), (2) a Parquet/SQL type mismatch (`DATE` vs. `DATETIME2` — Parquet's physical `INT32`-encoded date type isn't directly compatible with SQL's `DATETIME2`; **the error message itself recommends the correct type** — read it and follow the recommendation rather than guessing), and (3) the data-source-registered-too-deep mistake from §27.2. **None of these are exotic** — they are the realistic, everyday friction of connecting a schema-on-write SQL layer to schema-on-read lake files, and reading error messages carefully resolves all three.

---

## 27.4 Making Table Creation Idempotent — the `IF NOT EXISTS` Pattern ⭐⭐

### The problem
A pipeline's Data Flow runs **every day**, landing new Parquet files into the same silver folder. The **external table itself** doesn't need to be recreated daily — it's just a schema/skeleton pointing at a folder; new files in that folder are automatically visible through the existing table with **zero DDL changes needed**. But the *first* time the pipeline runs, the table doesn't exist yet and must be created. Re-running `CREATE EXTERNAL TABLE` on a table that already exists **throws an error** ("table already exists").

### The fix — query system catalog views to check first
```sql
IF NOT EXISTS (
    SELECT 1
    FROM sys.tables t
    JOIN sys.schemas s ON t.schema_id = s.schema_id
    WHERE t.name = 'silver_table' AND s.name = 'silver'
)
BEGIN
    CREATE EXTERNAL TABLE silver.silver_table (...) WITH (...);
END
```
- **`sys.tables`** and **`sys.schemas`** are **built-in system catalog views** — every table (including system tables, not just your own) is registered here, alongside its `schema_id`.
- Joining them on `schema_id` and filtering by table name + schema name lets the script **check existence before creating** — a direct T-SQL equivalent of ADF's "check before you leap" patterns and a completely standard idempotent-DDL technique any SQL developer should recognize.

> 📌 **Why this matters architecturally, restated precisely:** *"Once the external table exists, it never needs to be recreated — it's a logical skeleton, not a physical copy. Only the underlying files change daily; the table transparently reflects whatever files currently exist at its location."* The `IF NOT EXISTS` guard exists purely to make the **pipeline** safely re-runnable, not because the table itself needs daily refreshing.

---

## 27.5 Embedding the Script into the Pipeline

1. **Integrate → pipeline (the transformation-layer pipeline from Chapter 26) → drag a Script activity** onto the canvas, connected **On Success** after the Data Flow activity.
2. **Settings → Linked service**: create a new one for the **Serverless SQL endpoint** — a distinct connection type from the Data Lake Linked Service used elsewhere:
   - Find the endpoint on the Synapse workspace's Azure Portal overview page (**"Serverless SQL endpoint"**).
   - Database name: the target warehouse database (e.g., `sales_data_warehouse`).
   - Authentication: SQL authentication (admin credentials set at workspace creation, Chapter 25).
   - **Test connection.**
3. **Script content**: paste the full `IF NOT EXISTS ... CREATE EXTERNAL TABLE ...` script via **Add dynamic content**.
4. **Debug** (with the upstream Data Flow activity temporarily **deactivated**, to avoid redundantly re-running the transformation while just testing the script) — confirms the script runs cleanly, whether the table already exists (no-op) or needs first-time creation.

**Expected result:** one pipeline now handles the full bronze→silver flow **and** ensures the silver table exists — reactivate the Data Flow, and the pipeline is a complete, re-runnable, idempotent silver-layer process.

---

## 27.6 Real Project Examples

| Industry | Serverless external table usage |
|---|---|
| **Healthcare** | Patient-encounter Parquet files exposed as an external table for BI reporting, with compute billed only when analysts actually run queries — no idle warehouse cost for infrequent reporting cycles. |
| **Banking** | Regulatory reporting queries run monthly against external tables over archived transaction files — paying only for the scan, not a continuously provisioned dedicated pool sitting idle 29 days a month. |
| **Retail** | Daily sales files exposed via one external table whose underlying folder simply gains new Parquet files each day — zero DDL changes needed as data grows. |
| **Manufacturing** | Sensor telemetry exposed as external tables directly over the lake, letting engineering teams query recent data without waiting for a separate load-into-warehouse step. |

---

## 27.7 Interview Preparation

### Beginner
**Q1. Serverless vs. Dedicated SQL Pool — core difference? ⭐⭐⭐**
Dedicated pools physically own/import data into their own storage with provisioned, continuous compute; Serverless pools never own the data — they provide pay-per-query compute layered on top of files still living in the Data Lake.

**Q2. What is an external table? ⭐⭐⭐**
A logical/skeleton table (schema, column names, types) that queries transparently read through to underlying Data Lake files, without the data being physically copied into the database.

**Q3. What is `OPENROWSET` used for? ⭐⭐**
Querying a file directly (with optional inline schema override), without needing a pre-defined table object — useful for discovering a file's actual schema before authoring `CREATE EXTERNAL TABLE`.

### Intermediate
**Q4. List the three (four, including schema/master key) prerequisites for creating an external table, in order. ⭐⭐⭐**
Master Key (once per database) → Database Scoped Credential (identity, preferably Managed Identity) → External Data Source (credential + location, registered at container level) → External File Format (e.g., Parquet+Snappy, or Delta) → then `CREATE EXTERNAL TABLE`.

**Q5. Why register an external data source at the container level rather than a specific folder? ⭐⭐⭐**
So every table/query beneath it can supply just a relative sub-path, rather than requiring a new data source per folder; registering too deep causes "content of directory cannot be listed" errors when the referenced path structure doesn't match expectations.

**Q6. Why does an external table not need to be recreated when new files land in its folder daily?**
It's a logical skeleton pointing at a location, not a physical copy of the data — new files appearing at that location are automatically visible through the existing table definition with no DDL changes.

**Q7. How do you make a `CREATE EXTERNAL TABLE` script safely re-runnable in a daily pipeline? ⭐⭐**
Wrap it in an `IF NOT EXISTS` check against `sys.tables` joined to `sys.schemas`, filtered by table and schema name, so the CREATE only executes on the table's actual first run.

### Senior / Architecture
**Q8. Why is Managed Identity preferred over a SAS token for a database scoped credential?**
No secret is embedded in the script/version control; Managed Identity delegates authentication to the platform's own identity system, consistent with the same preference already established for ADF Linked Services and Databricks Access Connectors — a uniform, secrets-free credential pattern across the whole Azure data stack.

**Q9. Design a cost-conscious warehousing strategy contrasting Serverless and Dedicated pools for a mixed workload: ad hoc analyst queries plus a always-on executive dashboard.**
Serverless for ad hoc/infrequent analyst querying (pay-per-scan, no idle cost); consider a Dedicated pool (or pre-aggregated Serverless views/materialized results) only if the executive dashboard demands consistently low, predictable latency at high query volume that per-query serverless billing/cold-scan costs would make more expensive than a provisioned tier — a genuine trade-off, not a universal "always serverless" rule.

### Scenario / Tricky
**Q10. "External table query fails with 'content of directory cannot be listed.'"** Almost always an external data source registered too deep (folder-level) combined with a table `LOCATION` clause that doesn't correctly resolve relative to it — drop and recreate the data source at container level, per this chapter's own corrected mistake.
**Q11. "CREATE EXTERNAL TABLE fails citing a type incompatibility between Parquet's physical type and the declared SQL column type."** Read the error message's specific recommendation (e.g., "use DATE, not DATETIME2") — Parquet's physical encoding (e.g., `INT32`-encoded dates) doesn't map to every SQL type; the engine usually names the compatible type directly in the error.

---

## 27.8 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| "Please create a master key" | Attempted a scoped credential before creating the database master key | `CREATE MASTER KEY ENCRYPTION BY PASSWORD = '...'` first, once per database |
| Credential/data source creation fails silently or errors about wrong database | Active database context is `master`, not the target warehouse database | Explicitly select/use the correct database before running scoped-object DDL |
| "Content of directory... cannot be listed" | External data source registered too deep (folder-level, not container-level) | Drop and recreate the data source at the container root |
| "Column X is of type Y, not compatible with external type" | Parquet physical type mismatch with the declared SQL column type | Use the type the error message recommends (often DATE instead of DATETIME2) |
| "External table already exists" on a re-run | No idempotency guard around `CREATE EXTERNAL TABLE` | Wrap in `IF NOT EXISTS` against `sys.tables`/`sys.schemas` |
| "External data source does not exist" | Typo (e.g., missing underscore) in the referenced data source name | Match names exactly; verify via `develop`/object explorer |

---

## 27.9 Best Practices

- **Prefer Serverless SQL Pools over Dedicated** for most modern lakehouse-warehouse workloads — pay-per-query, no idle compute cost, and full architectural alignment with cheap lake storage.
- **Always register external data sources at the container level**, letting individual tables specify relative sub-paths.
- **Use Managed Identity for database scoped credentials**, never embedded secrets/SAS tokens in script text.
- **Wrap `CREATE EXTERNAL TABLE` in an `IF NOT EXISTS` guard** whenever it's part of a pipeline that may run repeatedly.
- **Use `OPENROWSET` to discover a file's actual schema** before hand-authoring `CREATE EXTERNAL TABLE` DDL, rather than guessing column types.
- **Read the specific type/location recommendation in error messages** — Synapse's errors are frequently directly actionable, not generic.

---

## 27.10 Revision Notes

### Key takeaways
1. **Serverless SQL Pool**: compute-only, pay-per-query, never owns the data — the modern default over Dedicated pools.
2. External table setup order: **Master Key → Database Scoped Credential (Managed Identity) → External Data Source (container-level!) → External File Format (Parquet+Snappy, or Delta) → CREATE EXTERNAL TABLE.**
3. **`OPENROWSET`** queries files directly (with optional inline schema override) — the tool for discovering schema before writing `CREATE EXTERNAL TABLE`.
4. An external table is a **logical skeleton** — new files landing at its location need **no DDL changes**; only its *first-ever* creation matters, guarded by an **`IF NOT EXISTS`** check against `sys.tables`/`sys.schemas`.
5. Embed the table-creation script into the pipeline via a **Script activity**, connected to a **Serverless SQL endpoint** Linked Service.

### Cheat sheet
```
Serverless SQL Pool : compute-only, pay-per-query, data stays in lake (modern default)
Dedicated SQL Pool  : data physically owned/imported, provisioned continuous compute
Setup order         : MASTER KEY -> DATABASE SCOPED CREDENTIAL (Managed Identity)
                       -> EXTERNAL DATA SOURCE (container level!) -> EXTERNAL FILE FORMAT
CREATE EXTERNAL TABLE schema (...) WITH (LOCATION='relative/path', DATA_SOURCE=x, FILE_FORMAT=y)
OPENROWSET(BULK 'path', DATA_SOURCE='x', FORMAT='PARQUET')  -- query files directly
Idempotent creation : IF NOT EXISTS (SELECT 1 FROM sys.tables t JOIN sys.schemas s
                       ON t.schema_id=s.schema_id WHERE t.name='x' AND s.name='y') BEGIN ... END
Pipeline embedding  : Script activity -> Linked Service = Serverless SQL endpoint
```

### Flashcards
| Q | A |
|---|---|
| Which SQL pool type never physically owns the data? | Serverless SQL Pool |
| Object order before creating a scoped credential? | Master Key first |
| Preferred credential identity type? | Managed Identity (not SAS token) |
| Where should an external data source be registered — container or folder? | Container level |
| Function to query a file directly without a table? | `OPENROWSET` |
| Views used to check if a table already exists? | `sys.tables` joined to `sys.schemas` |
| Does an external table need recreating when new files land in its folder? | No — it's a logical skeleton, no DDL change needed |

### Quick revision (30 seconds)
Serverless SQL Pools decouple compute from storage — pay per query, data stays in the lake, the modern default over provisioned Dedicated pools. External tables are the mechanism: Master Key → Database Scoped Credential (Managed Identity) → External Data Source (registered at container level!) → External File Format (Parquet+Snappy or Delta) → `CREATE EXTERNAL TABLE` with a `LOCATION`/`DATA_SOURCE`/`FILE_FORMAT` clause. Use `OPENROWSET` to discover a file's schema first. Guard table creation with `IF NOT EXISTS` against `sys.tables`/`sys.schemas` so a daily pipeline can safely re-run — the table itself never needs recreating once it exists, since it's just a skeleton over whatever files currently live at its location. Next: dimensional data modeling — conceptual/logical/physical models, Kimball's fact-and-dimension approach, and building the actual star schema for the gold layer.
