# Chapter 36 — Capstone Project Phase 2: Service Principal Auth & PySpark Transformations (Bronze → Silver)

> **Part VII — Interview Mastery & the End-to-End Capstone Project**
>
> With bronze populated dynamically (Chapter 35), Phase 2 brings in **Azure Databricks**: granting it secure access to the Data Lake via a **Service Principal** (a distinct, non-Unity-Catalog authentication pattern worth contrasting against Chapter 20's Access Connector), then using **PySpark** to read, transform, and write bronze data into silver — covering schema definition (StructType vs. DDL), recursive file discovery, date functions, and Spark's four write modes.

---

## 36.1 Why Databricks Needs Explicit Permission to Read the Data Lake

> 📌 *"Data Lake will say 'get lost — I don't know you' if Databricks just tries to read the data directly. Databricks is a different identity."* Exactly the same principle established for Synapse (Chapter 26) and the Databricks Access Connector (Chapter 20) — **compute platforms need an explicitly granted identity before touching storage.** This chapter's version uses a **Service Principal**, a distinct (older, still widely used) authentication pattern worth knowing alongside Managed Identity/Access Connector approaches.

### The two-step pattern
1. **Create the application** (the Service Principal itself) — Microsoft Entra ID → **App registrations** → **+ New registration** → name it → Register.
2. **Grant that application the necessary storage role** — Storage account → **Access Control (IAM) → Add role assignment** → **Storage Blob Data Contributor** (read + write) → assign to the registered application (search by its name, since it won't appear under typical user/email search results by default).

### Collecting the three credentials Databricks needs
From the App Registration's **Overview** page:
- **Application (client) ID**
- **Directory (tenant) ID**
- A **Client Secret** — created via **Certificates & secrets → + New client secret** — copied **immediately**, since its value is **shown only once** at creation time.

> ⚠️ **A genuine, live-demonstrated mistake worth remembering:** copying the **Secret ID** (a GUID identifying the secret record) instead of the **Secret Value** (the actual credential string) produces a connection failure that looks unrelated to credentials at first glance. **The fix:** if authentication silently fails despite seemingly correct setup, verify you copied the secret's **Value** column, not its **ID** column — since the Value is only ever displayed once, a missed copy requires generating a **brand-new secret** (the old value can never be retrieved again).

### Wiring the credentials into a Databricks notebook
Using Databricks' own documented pattern for **Spark config-based OAuth via Service Principal** (searchable as "Databricks access ADLS Gen2 with Service Principal"):
```python
configs = {
    "fs.azure.account.auth.type": "OAuth",
    "fs.azure.account.oauth.provider.type": "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider",
    "fs.azure.account.oauth2.client.id": "<application-id>",
    "fs.azure.account.oauth2.client.secret": "<client-secret-value>",
    "fs.azure.account.oauth2.client.endpoint": "https://login.microsoftonline.com/<tenant-id>/oauth2/token"
}

dbutils.fs.mount(
    source = "abfss://<container>@<storage-account>.dfs.core.windows.net/",
    mount_point = "/mnt/<mount-name>",
    extra_configs = configs
)
```
*(The exact mount vs. direct-config-set approach varies by Databricks documentation version — the essential point is copying the official template and substituting your three real values for the placeholders.)*

### Verifying access
```python
dbutils.fs.ls("abfss://bronze@<storageaccount>.dfs.core.windows.net/")
```
`dbutils.fs.ls` (Databricks File System **utility**, list operation) confirms the connection by listing bronze's actual folder contents (`trip_type`, `trip_zone`, `trips_2023_data`) — **tangible proof** the Service Principal now has working read access, before attempting any real data processing.

---

## 36.2 Reading Data with the Spark Reader API

### Reading CSV with schema inference
```python
df_trip_type = (
    spark.read
    .format("csv")
    .option("inferSchema", "true")
    .option("header", "true")
    .load("abfss://bronze@<storageaccount>.dfs.core.windows.net/trip_type")
)
```
- **`spark.read`** — the **Spark Reader API**; no manual connection object is needed beyond the credentials already configured — this is repeatedly emphasized as PySpark's key ergonomic advantage: *"Do we need to create a connection? No — everything is handled by Databricks and PySpark."*
- **`inferSchema`** — Spark samples the data and automatically assigns column types (string, integer, etc.) — convenient, but not always precise or fast at true big-data scale.
- **No filename specified** in the `load()` path — pointing at the **folder** is sufficient; Spark reads every file present, which is exactly *why* the project deliberately organizes bronze into one dedicated folder per distinct dataset (`trip_type/`, `trip_zone/`, `trips_2023_data/`).
- **`.display()`** (Databricks-native, richer/preferred) vs. **`.show()`** (plain Spark, ASCII-table output) — the course expresses an explicit, strong preference for `.display()`'s interactive, visually cleaner output.

### Defining an explicit schema — two approaches ⭐⭐
Rather than trusting `inferSchema` for the main, larger trip dataset, the course deliberately hand-defines the schema — covering **both** standard PySpark schema-definition techniques:

**1. `StructType`/`StructField` (verbose, but fully typed and structured):**
```python
from pyspark.sql.types import StructType, StructField, IntegerType

schema = StructType([
    StructField("column1", IntegerType(), True),
    # True = nullable
    ...
])
```

**2. DDL-style schema string (concise — "exactly like defining a schema in SQL"):**
```python
schema = """
    column1 INT,
    column2 BIGINT,
    column3 FLOAT
"""
```
> 📌 **The course's own stated preference:** *"I personally use the DDL schema most of the time — it's quick, and if you already know SQL, there's nothing new to learn. But I use StructType too — it totally depends on my mood."* Know **both** for interviews (the follow-up "why would you use one over the other?" is common), but recognize DDL-style as the faster, SQL-transferable default for most day-to-day use.

Applying it:
```python
df_trip = (
    spark.read
    .format("parquet")
    .schema(schema)          # <-- .schema() instead of .option("inferSchema", "true")
    .option("header", "true")
    .option("recursiveFileLookup", "true")
    .load("abfss://bronze@<storageaccount>.dfs.core.windows.net/trips_2023_data")
)
```

### Recursive File Lookup ⭐⭐
```
.option("recursiveFileLookup", "true")
```
**Why it matters:** a real lake's folder structure is rarely flat — `trips_2023_data/` might itself contain nested subfolders per month, and future years would add sibling folders (`trips_2022_data/`, `trips_2021_data/`, each with their own 12 files). **`recursiveFileLookup`** tells Spark to descend through **any depth of nested subfolders** and read every file found, without the pipeline author needing to enumerate or even know the folder hierarchy in advance — directly eliminating the "I don't want to do this folder by folder, I'm not a kid" repetition problem.

---

## 36.3 Core PySpark Transformations Demonstrated

### Renaming a column
```python
df_trip_type = df_trip_type.withColumnRenamed("description", "trip_description")
```

### Splitting a compound column with `split()` + indexing ⭐⭐
**The scenario:** a `zone` column sometimes holds two zone values separated by a `/` (e.g., `"Bloomfield/Emerson Hill"`), and the requirement is to split it into two separate columns, with the second being `NULL` when only one zone is present.
```python
from pyspark.sql.functions import split

df_trip_zone = (
    df_trip_zone
    .withColumn("zone1", split(df_trip_zone["zone"], "/")[0])
    .withColumn("zone2", split(df_trip_zone["zone"], "/")[1])
)
```
- **`split(column, delimiter)`** produces an **array/list** for each row (e.g., `["Bloomfield", "Emerson Hill"]`, or `["Bloomfield"]` if there's no second zone).
- **List indexing** (`[0]`, `[1]`) then extracts each element — **`[1]` naturally returns `NULL` when the array has only one element**, exactly satisfying the "no second zone → null" requirement with no extra conditional logic needed.

### Date functions: `to_date()`, `year()`, `month()` ⭐⭐
```python
from pyspark.sql.functions import to_date, year, month

df_trip = (
    df_trip
    .withColumn("trip_date", to_date(df_trip["lpep_pickup_datetime"]))
    .withColumn("trip_year", year(df_trip["lpep_pickup_datetime"]))
    .withColumn("trip_month", month(df_trip["lpep_pickup_datetime"]))
)
```
- **`to_date(col)`** converts a full timestamp column into a date-only value.
- **`year(col)`** / **`month(col)`** extract just the year/month integer from a date or timestamp column.
> 📌 **Why this trio matters beyond this project:** date/time columns are described as "something you'll deal with constantly in day-to-day data engineering work" — these three functions (plus `split`+indexing) are flagged as genuinely high-frequency, likely-to-be-asked-about functions, not project-specific trivia.

### Column selection (projection)
```python
df_trip = df_trip.select(
    "VendorID", "PULocationID", "DOLocationID",
    "trip_distance", "fare_amount", "total_amount"
)
```
`.select()` narrows a wide DataFrame down to only the columns actually needed downstream — used here to trim the full trip schema to a business-relevant subset before writing to gold.

---

## 36.4 Spark's Four Write Modes ⭐⭐⭐

```python
df_trip_type.write.format("parquet").mode("append").save(
    "abfss://silver@<storageaccount>.dfs.core.windows.net/trip_type"
)
```

| Mode | Behavior when the target already has data | When to use |
|---|---|---|
| **`append`** | Adds the new DataFrame's rows alongside existing data | The default choice for most incremental loads — this project uses `append` throughout |
| **`overwrite`** | Discards existing data at the target, replaces it entirely with the new DataFrame | Full-refresh scenarios; recomputed/rebuilt datasets |
| **`error`** (a.k.a. `errorifexists`) | **Fails loudly** if the target already has data — refuses to write | Safety-first scenarios where accidentally re-running a write must be caught immediately, not silently handled |
| **`ignore`** | **Silently does nothing** if the target already has data — no write, **no error either** | Idempotent "only write if truly the first time" scenarios where a repeat attempt should be a harmless no-op |

> 📌 **The precise distinction between `error` and `ignore`, stated for clarity:** both refuse to write over existing data — but **`error` tells you loudly** (an exception is raised, forcing attention), while **`ignore` says nothing at all** (silent no-op). Choosing between them is a genuine design decision: do you want a repeat/accidental write to be **caught and investigated**, or **harmlessly absorbed**?

### Understanding Spark's output file naming (a callback to Chapter 10/16)
Writing without a specified filename produces Spark's native output: a `part-*.parquet` data file plus a `_SUCCESS` marker (and, in some configurations, `.crc` check files) — **files beginning with an underscore are automatically ignored by any subsequent Spark read** of that folder. This is deliberately **not a limitation** for big-data work: *"We are not data analysts, we don't need to specify exact file names — we deal with folders, not individual files."* (A direct, useful distinction for interviews: **data analysts** typically need named, singular files for downstream tools; **data engineers** working at scale deliberately design around folder-level, multi-file output.)

---

## 36.5 Built-In Visualization — A Quick, Interview-Relevant Feature

Databricks notebooks support building charts **directly from `.display()`'s output**, with no external plotting library:
1. Run `.display(df)`.
2. Click **+** below the result grid → **Visualization**.
3. Choose a chart type (bar, line, pie, etc.), map columns to axes, choose an aggregation (e.g., `MAX(fare_amount)` grouped by `VendorID`).
4. **Save** — the visualization persists as part of the notebook.

> 💡 Framed explicitly as an interview-relevant, "nice to know" capability: quick exploratory visualization without importing `matplotlib`/`plotly` or leaving the notebook — useful for rapid data validation during development, not a replacement for a proper BI tool (Power BI, per Phase 3).

---

## 36.6 Real Project Examples

| Industry | Applying Phase 2's patterns |
|---|---|
| **Healthcare** | Service Principal-authenticated Databricks reading raw claims files with `recursiveFileLookup` across a deeply nested, multi-year archive folder structure. |
| **Banking** | DDL-style schema enforcement on regulatory transaction files, rejecting silently-malformed records that `inferSchema` might otherwise misclassify. |
| **Retail** | `split()` + indexing used identically to this chapter's zone-splitting pattern, for parsing compound SKU/location codes in POS export files. |
| **Manufacturing** | `append` write mode accumulating daily sensor readings into a growing silver-layer history, contrasted with `overwrite` for a fully-recomputed daily aggregate table. |

---

## 36.7 Interview Preparation

### Beginner
**Q1. Why does Databricks need a Service Principal (or similar identity) to read a Data Lake? ⭐⭐⭐**
Databricks is a distinct identity from the storage account — without an explicitly granted role (e.g., Storage Blob Data Contributor) assigned to a registered application (Service Principal), the platform has no default access to the storage account's data.

**Q2. StructType vs. DDL schema string — what's the practical difference? ⭐⭐**
StructType/StructField is more verbose but fully programmatic/typed; a DDL schema string is a concise, SQL-like syntax — functionally equivalent, chosen based on preference/context (DDL is often faster to write for SQL-familiar developers).

### Intermediate
**Q3. What does `recursiveFileLookup` do, and why is it valuable at scale? ⭐⭐⭐**
It makes Spark descend through any depth of nested subfolders when reading, picking up every file automatically — eliminating the need to enumerate folder hierarchies manually as a lake's structure grows over time (e.g., new yearly/monthly subfolders).

**Q4. Explain the difference between the `error` and `ignore` write modes. ⭐⭐⭐**
Both refuse to write if the target already has data; `error` raises an exception (loud failure), while `ignore` silently does nothing (no write, no error) — the choice depends on whether a repeat write attempt should be investigated or harmlessly absorbed.

**Q5. Why does `split(col, delimiter)[1]` naturally return NULL for single-value entries?**
`split()` produces an array per row; indexing an array position beyond its actual length (a single-element array has no index 1) naturally yields NULL — satisfying the "no second value" case without extra conditional logic.

### Senior / Architecture
**Q6. Compare a Service Principal-based authentication pattern (this chapter) with a Databricks Access Connector (Chapter 20)/Managed Identity pattern — when would you choose each?**
Service Principal is an older, more universally portable pattern (works across many Azure services and even non-Azure integrations) but requires manual secret management/rotation. Managed Identity/Access Connector approaches avoid secret handling entirely (the platform's own identity is used), are more secure by default, and are Microsoft's increasingly recommended direction — prefer Managed Identity for new builds where the target service supports it; Service Principal remains relevant for broader compatibility or legacy integration needs.

**Q7. Why deliberately design bronze storage with one dedicated folder per dataset, rather than one shared folder for everything?**
Because Spark's `load()` reads at the folder level — separating datasets into distinct folders is what allows each to be read independently with its own schema/format, rather than requiring filename-based filtering logic within a single, mixed folder.

### Scenario / Tricky
**Q8. "Our Databricks-to-Data-Lake connection fails despite correctly following the documented Service Principal steps."** A very common, specific culprit: verify the copied credential is the secret's **Value**, not its **ID** — these look superficially similar but are functionally different, and the ID alone will never authenticate.
**Q9. "We need writes to fail loudly if accidentally re-run against already-populated data, rather than silently succeed or silently do nothing."** Use `mode("error")` (a.k.a. `errorifexists`) — the mode explicitly designed to surface, not hide or ignore, an accidental re-write attempt.

---

## 36.8 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| Databricks read/write to the Data Lake fails despite Service Principal setup | Copied the secret's ID instead of its Value | Generate a new secret if needed; always copy the Value column, immediately at creation |
| `inferSchema` misclassifies a column's type on a large/messy file | Schema inference is based on a data sample, not exhaustive scanning | Define an explicit schema (StructType or DDL) for production-critical reads |
| New nested subfolders silently excluded from a read | `recursiveFileLookup` not enabled | Add `.option("recursiveFileLookup", "true")` |
| Write fails unexpectedly on a re-run | Target already has data and mode is `error`/`errorifexists` | Expected behavior for that mode; switch to `append`/`overwrite`/`ignore` if that failure isn't actually desired |
| Write appears to do nothing, with no error | Mode is `ignore` and the target already had data | Expected behavior for that mode; switch to `append`/`overwrite` if data should actually be added/replaced |

---

## 36.9 Best Practices

- **Always verify Service Principal credentials with a lightweight `dbutils.fs.ls()` check** before attempting real data processing — isolates authentication issues from data-processing issues.
- **Prefer explicit schemas (StructType or DDL) over `inferSchema` for production/critical datasets** — inference is convenient for exploration, not guaranteed-correct for pipelines.
- **Use `recursiveFileLookup` whenever a lake's folder structure may grow nested over time** — don't hardcode assumptions about folder depth.
- **Choose write mode deliberately per requirement** — `append` for accumulating history, `overwrite` for full refresh, `error` for safety-critical no-repeat writes, `ignore` for harmless idempotent no-ops.
- **Organize bronze storage with one folder per distinct dataset** — Spark's folder-level reading model depends on this separation.

---

## 36.10 Revision Notes

### Key takeaways
1. Databricks needs an explicitly granted identity (here: **Service Principal** — App Registration + Storage Blob Data Contributor role) before it can read/write a Data Lake — the same underlying principle as Chapter 20's Access Connector, via a different mechanism.
2. **Copy the secret's Value, not its ID** — a genuinely common, easy-to-repeat mistake.
3. Two schema-definition approaches: **StructType/StructField** (verbose, fully typed) and **DDL string** (concise, SQL-like) — know both.
4. **`recursiveFileLookup`** reads through any depth of nested subfolders automatically.
5. **`split()` + indexing** naturally produces NULL for missing array elements — no extra logic needed.
6. Spark's four write modes: **append** (add), **overwrite** (replace), **error** (fail loudly on existing data), **ignore** (silently no-op on existing data).

### Cheat sheet
```
Service Principal setup: App Registration -> Storage Blob Data Contributor role
                          -> collect Application ID, Tenant ID, Client SECRET VALUE (not ID!)
Verify access          : dbutils.fs.ls("abfss://container@account.dfs.core.windows.net/")
Read w/ inferred schema: spark.read.format(fmt).option("inferSchema","true").option("header","true").load(path)
Read w/ explicit schema: spark.read.format(fmt).schema(schema).option("header","true").load(path)
Recursive read          : .option("recursiveFileLookup", "true")
Split + index           : split(col, delim)[0], split(col, delim)[1]  -- [1] is NULL if absent
Date functions          : to_date(col), year(col), month(col)
Write modes             : append (add) | overwrite (replace) | error (fail loud) | ignore (silent no-op)
```

### Flashcards
| Q | A |
|---|---|
| What role must a Service Principal have on a storage account? | Storage Blob Data Contributor |
| Common Service Principal setup mistake? | Copying the secret's ID instead of its Value |
| Option enabling reads through nested subfolders? | `recursiveFileLookup` |
| What does `split(col, delim)[1]` return if there's no second element? | NULL |
| Write mode that fails loudly on existing data? | `error` (errorifexists) |
| Write mode that silently does nothing on existing data? | `ignore` |
| Function extracting just the year from a date column? | `year()` |

### Quick revision (30 seconds)
Databricks needs an explicit identity (Service Principal: App Registration + Storage Blob Data Contributor role) to touch the Data Lake — a common mistake is copying the secret's ID instead of its Value. Read data via `spark.read`, with either `inferSchema` (quick, exploratory) or an explicit StructType/DDL schema (production-safe); use `recursiveFileLookup` for nested folder structures. Key transformations: `split()` + indexing (NULL-safe for missing elements), `to_date()`/`year()`/`month()` for date handling, `.select()` for column projection. Write with one of four modes: append, overwrite, error (fail loud), ignore (silent no-op) — chosen deliberately per requirement. Next: Phase 3 — Delta Lake tables in the gold layer, external vs. managed tables, and connecting the finished warehouse to Power BI.
