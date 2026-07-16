# Chapter 22 — Volumes: Governing Unstructured & Semi-Structured Files in Unity Catalog

> **Part V — Azure Databricks, Spark & Delta Lake**
>
> Tables and views govern **tabular** data. **Volumes** — a genuinely new Unity Catalog object type — extend that same governance to **files that have no fixed schema**: CSVs, images, PDFs, raw JSON, anything sitting in the lake as plain files rather than structured rows. This short chapter covers what volumes are, why they exist, and the managed/external distinction that (predictably, by now) mirrors tables.

---

## 22.1 Concept Overview

### Definition
A **Volume** is a Unity Catalog object representing a **logical volume of storage in a cloud object storage location**, sitting in the same object hierarchy as tables and views (Catalog → Schema → **Volume**), but governing **non-tabular data** — files accessed, stored, and organized as files, not as query-able rows and columns.

### Why it exists / the problem it solves
Before volumes, Unity Catalog could govern **tables** (structured data with metadata: schema, columns, types) but had **no first-class way to govern plain files** — a folder of CSVs, images, or arbitrary documents sitting in the lake was invisible to the catalog's access-control and discovery model unless wrapped in a table definition it didn't naturally fit. Volumes close that gap: **any file format — structured, semi-structured, or unstructured — can now be registered, discovered, and access-controlled through Unity Catalog**, without forcing it into a table's tabular shape.

### Real-world analogy
If a Table is a filing cabinet drawer with labeled, uniform folders (every folder has the same fields), a Volume is a supervised storage locker: the contents can be anything — loose documents, photos, mixed file types — but the locker itself is still tracked, access-controlled, and auditable by the same governance system.

---

## 22.2 Managed vs. External Volumes — The Familiar Pattern Again

Exactly as with tables (Chapter 20–21), volumes come in two flavors:

| | Managed Volume | External Volume |
|---|---|---|
| Location | Defaults to the metastore/catalog/schema's storage location (same priority-fallback logic as tables) | Explicitly specified by you |
| Keyword | *(no special keyword needed — omitting a location implies managed)* | **`EXTERNAL`** keyword is **required** in the `CREATE VOLUME` statement — unlike tables, where merely specifying a `LOCATION` was sufficient to imply "external" |

> ⚠️ **A syntax distinction worth flagging precisely:** for **tables**, specifying a `LOCATION` clause is *itself* sufficient to make the table external — no separate keyword needed. For **volumes**, you must **explicitly write `CREATE EXTERNAL VOLUME`** — merely adding a location clause without the `EXTERNAL` keyword still produces a **managed** volume. This is a small but real inconsistency between the two object types' DDL, and a realistic point of confusion the course's own live coding hits and corrects.

```sql
-- Managed volume (no location -> falls into metastore/catalog/schema default storage)
CREATE VOLUME man_cata.man_schema.my_volume;

-- External volume (EXTERNAL keyword is mandatory, plus a LOCATION)
CREATE EXTERNAL VOLUME man_cata.man_schema.external_volume
LOCATION 'abfss://mycontainer@storageaccount.dfs.core.windows.net/volumes/';
```

---

## 22.3 The Volume Path Syntax

Files inside a registered volume are addressed with a dedicated path convention:
```
/Volumes/<catalog>/<schema>/<volume_name>/<optional_subfolder>/<file_name>
```
- **Databricks also supports** an older `dbfs:/` path style, but the course explicitly **recommends against it** in favor of the `/Volumes/...` convention (or full `abfss://` paths where relevant), reflecting Unity Catalog's governed access model rather than the legacy DBFS mount approach.

---

## 22.4 Hands-On: Creating and Using a Volume

### Step 1 — Prepare a folder (via `dbutils.fs`, a useful utility)
```python
dbutils.fs.mkdirs("abfss://mycontainer@storageaccount.dfs.core.windows.net/volumes")
```
`dbutils.fs` (the **Databricks File System utility**) offers file-system operations callable directly from a notebook cell — `mkdirs` creates a directory, exactly like the earlier-mentioned `%fs` magic command, but as a **programmatic API preferred over `%fs`** for reasons of composability (usable inside loops/conditionals, unlike a magic command).

### Step 2 — Create the external volume
```sql
CREATE EXTERNAL VOLUME man_cata.man_schema.external_volume
LOCATION 'abfss://mycontainer@storageaccount.dfs.core.windows.net/volumes/';
```
Verify: **Catalog tab → catalog → schema → Volumes** (a new object category alongside Tables) → the volume appears.

### Step 3 — Copy a file into the volume via `dbutils.fs.cp`
```python
dbutils.fs.cp(
  "abfss://mycontainer@storageaccount.dfs.core.windows.net/source/sales.csv",
  "abfss://mycontainer@storageaccount.dfs.core.windows.net/volumes/sales.csv"
)
```

### Step 4 — Query the file governed by the volume
```sql
SELECT * FROM csv.`/Volumes/man_cata/man_schema/external_volume/sales.csv`;
```
**The crucial distinction from Chapter 21's "query files directly" trick:** the *syntax* is nearly identical to querying an ungoverned file directly by its raw `abfss://` path — but querying **through the Volume path** means **Unity Catalog is now actively governing that file** (access control, discovery, auditing all apply), whereas querying a raw, unregistered `abfss://` path bypasses that governance layer entirely, even though both return the same data. **The value of volumes isn't a new query capability — it's bringing previously ungoverned files under the same access-control and audit umbrella as your tables.**

---

## 22.5 Real Project Examples

| Industry | Volume usage |
|---|---|
| **Healthcare** | Scanned intake forms and imaging files registered as an External Volume, so access to patient documents is governed by the same Unity Catalog permissions model as structured patient tables — one consistent audit trail across both. |
| **Banking** | Loan application PDFs and supporting documents in a Managed Volume, benefiting from the metastore's automatic lifecycle management (including the same DROP-with-grace-period behavior as managed tables). |
| **Retail** | Product image files for a catalog, registered as an External Volume pointing at a CDN-adjacent storage location, discoverable through the same Catalog Explorer analysts already use for sales tables. |
| **Manufacturing** | Raw sensor firmware/calibration files stored as an External Volume, auditable alongside the structured telemetry tables derived from them. |

---

## 22.6 Interview Preparation

### Beginner
**Q1. What is a Volume in Unity Catalog? ⭐⭐**
An object governing unstructured/semi-structured, non-tabular files in cloud storage, sitting at the same hierarchy level as tables and views under a catalog/schema.

**Q2. Managed vs. External volume — key syntax difference from tables? ⭐⭐**
Volumes require the explicit `EXTERNAL` keyword to be external (`CREATE EXTERNAL VOLUME ... LOCATION ...`); tables become external simply by specifying a `LOCATION`, with no separate keyword needed.

### Intermediate
**Q3. Why query a file through a Volume path instead of its raw storage path, if both return identical data? ⭐⭐⭐**
Querying via the Volume path means Unity Catalog governs that access — permissions, discovery, and audit trail all apply — whereas a raw path query bypasses governance entirely, even though the returned rows are the same.

**Q4. What is `dbutils.fs`, and why prefer it over the `%fs` magic command?**
A programmatic Databricks file-system utility for operations like `mkdirs`/`cp`; preferred over `%fs` because it's composable — usable inside Python loops, conditionals, and functions, unlike a magic command bound to a single cell.

### Senior / Architecture
**Q5. Design a governance approach for a data platform holding both structured sales tables and unstructured product images.**
Register product images as a Volume (External, if the images must be independently lifecycle-managed by another system; Managed if fully owned by the platform) under the same catalog/schema as the related sales tables — giving analysts and auditors one unified permission/discovery model spanning both structured and unstructured assets, rather than files living invisibly outside any governance layer.

### Scenario / Tricky
**Q6. "We created a volume with a `LOCATION` clause but no `EXTERNAL` keyword, expecting it to be external — but it behaved as managed."** This is the exact table-vs-volume DDL inconsistency: for volumes, `EXTERNAL` must be explicitly stated; a location alone isn't sufficient, unlike table creation.

---

## 22.7 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| Volume created as Managed despite specifying a location | `EXTERNAL` keyword omitted | Use `CREATE EXTERNAL VOLUME ... LOCATION ...` explicitly |
| File query succeeds but shows up nowhere in Catalog governance/audit | Queried the file via its raw storage path, not the Volume path | Use `/Volumes/<catalog>/<schema>/<volume>/...` to route through governed access |
| `dbutils.fs` command fails inside a loop when `%fs` worked in a single cell | Confusing magic-command scope with programmatic API usage | Use `dbutils.fs.<method>(...)` for anything needing composability |

---

## 22.8 Best Practices

- **Always route file access through the Volume path** once a volume is registered — querying the raw storage path directly defeats the governance purpose of creating the volume at all.
- **Use `dbutils.fs` over `%fs`** for any file-system operation that needs to run inside loops, conditionals, or reusable functions.
- **Remember the `EXTERNAL` keyword is mandatory for external volumes** — don't assume a `LOCATION` clause alone implies external status, as it does for tables.

---

## 22.9 Revision Notes

### Key takeaways
1. Volumes extend Unity Catalog governance to **non-tabular files** — same hierarchy level as tables, but for unstructured/semi-structured data.
2. **`CREATE EXTERNAL VOLUME`** requires the explicit `EXTERNAL` keyword — unlike tables, where a `LOCATION` alone implies external.
3. Volume path convention: **`/Volumes/<catalog>/<schema>/<volume>/<file>`** — preferred over legacy `dbfs:/` paths.
4. **`dbutils.fs`** is the preferred, composable programmatic alternative to the `%fs` magic command.
5. The real value of volumes: bringing files under **the same access-control, discovery, and audit umbrella** as tables — not a new query capability per se.

### Cheat sheet
```
Managed volume  : CREATE VOLUME cat.schema.name;                         (no location)
External volume : CREATE EXTERNAL VOLUME cat.schema.name LOCATION '...'; (EXTERNAL required!)
Volume path     : /Volumes/<catalog>/<schema>/<volume>/<file>
File ops        : dbutils.fs.mkdirs(...) / dbutils.fs.cp(src, dst)   (preferred over %fs)
Query via volume: SELECT * FROM csv.`/Volumes/cat/schema/vol/file.csv`
```

### Flashcards
| Q | A |
|---|---|
| What object type governs unstructured files in Unity Catalog? | Volume |
| Keyword required for an external volume? | `EXTERNAL` |
| Does a `LOCATION` clause alone make a volume external? | No — `EXTERNAL` keyword is mandatory |
| Recommended path prefix for volume files? | `/Volumes/...` (not legacy `dbfs:/`) |
| Preferred API over the `%fs` magic command? | `dbutils.fs` |

### Quick revision (30 seconds)
Volumes bring Unity Catalog governance to non-tabular files — same hierarchy level as tables, under a catalog/schema. Unlike tables, volumes need the explicit `EXTERNAL` keyword to be external; a location clause alone isn't enough. Use `/Volumes/<catalog>/<schema>/<volume>/<file>` paths (not legacy `dbfs:/`) and `dbutils.fs` (composable, preferred over `%fs`) for file operations. The point isn't a new way to read files — it's making previously ungoverned files auditable and access-controlled just like tables. Next: Delta Lake in depth — the transaction log, versioning, time travel, tombstoning, and deletion vectors.
