# Chapter 21 — Unity Catalog Hands-On: External Locations, the Location-Priority Hierarchy, Undrop & Views

> **Part V — Azure Databricks, Spark & Delta Lake**
>
> With the metastore and Access Connector wired up (Chapter 20), this chapter puts Unity Catalog to work inside a notebook: **magic commands**, **storage credentials and external locations** (the final piece letting a notebook actually read/write a Data Lake path), the **location-priority hierarchy** that determines exactly where a managed table's data lands, the genuinely valuable **7-day undrop safety net**, **querying files directly without a table**, and **permanent vs. temporary views**.

---

## 21.1 Notebooks & Magic Commands

### Creating a notebook
**Workspace → Create → Folder** (organize by project, e.g., `modern_db`) → inside it, **Create → Notebook**. Attach a cluster (Chapter 20's Compute) via the notebook's cluster selector — **this is what actually gives the notebook compute power**; an unattached notebook can be edited but not executed.

### Magic commands ⭐⭐
A **magic command** changes what language/behavior a specific cell uses, overriding the notebook's default language:

| Command | Effect |
|---|---|
| `%python` | Python code in this cell (the default language, usually implicit) |
| `%sql` | SQL code in this cell — equivalently, `spark.sql("...")` works from Python cells too, as a good alternative when staying in a Python-default notebook |
| `%r` | R code (not covered further — a personal aside notes it's rarely used by the instructor) |
| `%md` | **Markdown** — the cell's content is rendered as formatted text (headings via `#`, `##`, `###`; **bold**; bullet lists via `-`) rather than executed as code — used for documentation, section headers, and comments within a notebook |
| `%fs` | **File system** commands — list files, test paths, etc. The course notes a personal preference for the programmatic equivalent, **`dbutils.fs`**, over `%fs`, for reasons covered in later, more advanced sessions |

> 📌 A notebook mixing `%md` headers, `%sql` cells, and `%python` cells in one document is completely normal and is exactly how the rest of this chapter's walkthrough is structured — markdown headers organize each demonstrated "scenario."

---

## 21.2 Storage Credentials & External Locations — Completing the Access Chain

### Why this step is required
Even with a metastore and Access Connector configured (Chapter 20), a notebook **cannot yet read/write an arbitrary Data Lake path** until that path is registered as an **external location**, backed by a **storage credential**.

### The concept, restated precisely
- A **Storage Credential** is essentially an **ID card** — it packages the **Access Connector's identity** into a named credential object Unity Catalog can reference.
- An **External Location** binds that storage credential to a **specific storage path** (a container, or — per the course's explicit guidance below — ideally no deeper than container level), making that path usable from any attached workspace.

> 💡 **Cross-technology parallel worth knowing:** if you have a Synapse Analytics background, **Storage Credential ≈ Database Scoped Credential**, and **External Location ≈ External Data Source** — the same two-layer "identity, then location" pattern appears in both platforms.

### Building it
1. **Catalog → (right-click, "Open link in new tab" for a parallel working view) → External Data → Credentials → Create credential**: name it (e.g., `an_creds`), paste the **Access Connector's Resource ID**.
2. **Catalog → External Data → External Locations → Create**:
   - **Name**: e.g., `my_ext_loc`.
   - **URL**: `abfss://<container>@<storageaccount>.dfs.core.windows.net/`.
   - **Storage credential**: the one just created.
   - **Create.**

### The container-level pro tip ⭐⭐
**Create external locations at the container level, not deeper (not per-folder).** Some guidance suggests registering a separate external location per specific folder — the course explicitly recommends **against** this: register once at the container root, then any subfolder created later under that container is automatically usable without needing a brand-new external location registered for it. This avoids re-registering a new external location every time a new folder appears — a meaningful maintenance saving at scale.

---

## 21.3 The Location-Priority Hierarchy for Managed Tables ⭐⭐⭐

This is the chapter's single most important, and most commonly interview-tested, mechanic: **where does a managed table's data actually land**, when location can optionally be specified at three different levels?

### The rule
> **Priority flows from the bottom of the hierarchy upward: Table → Schema → Catalog → Metastore.** A managed table's data lands at the **most specific level that actually has a location defined**, falling back upward only when a level provides none.

```mermaid
flowchart TD
    T["Table<br/>(location? usually none for managed tables)"] -->|"no location? check up"| S["Schema/Database<br/>(location? optional)"]
    S -->|"no location? check up"| C["Catalog<br/>(location? optional)"]
    C -->|"no location? check up"| M["Metastore<br/>(has a default storage location, e.g. metastore-root)"]
```

### Four worked scenarios, exactly as demonstrated

**Scenario 1 — fully managed, no locations specified anywhere:**
```sql
CREATE CATALOG man_cata;
CREATE SCHEMA man_cata.man_schema;
CREATE TABLE man_cata.man_schema.man_table (id INT, name STRING) USING delta;
```
Neither the catalog nor the schema specifies a location → the table's data lands in the **metastore's own default storage location** (`metastore-root/metadirectory/`) — the top of the fallback chain, reached because nothing below it specified anything.

**Scenario 2 — external catalog, managed schema, managed table:**
```sql
CREATE CATALOG ext_cata MANAGED LOCATION 'abfss://mycontainer@storageaccount.dfs.core.windows.net/external_catalog/';
CREATE SCHEMA ext_cata.man_schema;   -- no location specified
CREATE TABLE ext_cata.man_schema.man_table2 (...) USING delta;
```
The **catalog** now has an explicit `MANAGED LOCATION`. The schema still specifies none → falls back to its parent, the catalog's location → the table lands under `external_catalog/` in `my_container`, **not** the metastore's default storage.

**Scenario 3 — external catalog, external schema (location moves one level deeper):**
```sql
CREATE SCHEMA ext_cata.ext_schema MANAGED LOCATION 'abfss://mycontainer@storageaccount.dfs.core.windows.net/external_schema/';
CREATE TABLE ext_cata.ext_schema.man_table3 (...) USING delta;
```
Now the **schema itself** specifies a location — being more specific than the catalog, it wins → the table lands under `external_schema/`, not `external_catalog/`.

**Scenario 4 — a genuinely external *table*, regardless of catalog/schema settings:**
```sql
CREATE TABLE man_cata.man_schema.external_table (...)
USING delta
LOCATION 'abfss://mycontainer@storageaccount.dfs.core.windows.net/ext_table/';
```
Even though `man_cata`/`man_schema` are the fully-managed catalog/schema from Scenario 1 (whose default resolves to the metastore root), specifying an explicit `LOCATION` **at the table level** overrides everything above it — proving the priority rule holds at every level, table included, and that a table's own `LOCATION` clause always wins regardless of what its parent catalog/schema would otherwise resolve to.

> 📌 **The one-sentence version for an interview:** *"A location specified at a more specific level (table > schema > catalog > metastore) always wins; if a level doesn't specify one, resolution falls back up to the nearest ancestor that does."*

### Syntax note: `MANAGED LOCATION` keyword
When specifying a location on a **catalog** or **schema** (as opposed to a table), the keyword is **`MANAGED LOCATION`**, not simply `LOCATION` — a small but real syntax distinction the course's own live coding stumbles over and corrects.

---

## 21.4 The 7-Day Undrop Safety Net ⭐⭐

A direct, hands-on demonstration of a genuinely valuable Unity Catalog safety feature:

```sql
DROP TABLE man_cata.man_schema.man_table;
-- The catalog entry disappears immediately.
-- But the underlying data files in the storage account are NOT deleted yet.

UNDROP TABLE man_cata.man_schema.man_table;
-- Restores the table (and its data) — but only within a 7-day window.
```

**Why this exists:** even for a **Managed** table (Chapter 20's rule: "DROP deletes metadata AND data"), Unity Catalog does **not** physically delete the underlying data files the instant `DROP TABLE` runs — it retains them for **7 days**, specifically to give a **mistake-recovery window** for exactly the kind of "oops, wrong table" accident every engineer eventually makes. After 7 days, the data is genuinely and permanently removed.

> 💡 **Practical implication:** the "Managed tables lose data on DROP" rule from Chapter 20 is still fundamentally correct as the *long-term outcome* — but it is **not instantaneous**, and `UNDROP TABLE` is the real, usable recovery mechanism during that week-long grace period. Know both halves of this fact; interviewers sometimes probe specifically for the 7-day detail as a follow-up to the basic managed-vs-external question.

---

## 21.5 Querying Files Directly — No Table Required ⭐⭐

Unity Catalog (via Spark SQL) supports querying a file/folder's contents **directly with `SELECT`**, without first defining a table or view over it:

```sql
SELECT * FROM delta.`abfss://mycontainer@storageaccount.dfs.core.windows.net/external_table/man_table3`;
```

- The **format name** (`delta`, `parquet`, `csv`, `json`, etc.) precedes the path, separated by a **dot**.
- The path itself is wrapped in **backticks** (`` ` ``, the key to the left of the `1` key, above `Tab`) — **not** single quotes — because the whole `format.path` expression is being treated as an identifier, not a string literal.
- **A precise format must be specified** — omitting it (or getting the path wrong) produces a *"table or view cannot be found"* error, even though the actual issue is a missing/incorrect format qualifier, not a genuinely missing object; this is a realistic, easy-to-misdiagnose live mistake in the walkthrough.

> 📌 **Cross-technology parallel:** this is functionally similar to Synapse Analytics' **`OPENROWSET`** function — both let you query raw files in a lake directly, without a pre-defined table, using serverless/on-demand compute against the file itself.

---

## 21.6 Views — Permanent vs. Temporary ⭐⭐

### Why views exist
A **view** stores a **named, reusable query definition** — not a physical copy of data — so a commonly-needed filtered/transformed result doesn't need to be retyped every time.

### Permanent views
```sql
CREATE VIEW man_cata.man_schema.view1 AS
SELECT * FROM delta.`abfss://.../ext_table/man_table3` WHERE id = 1;
```
Registered at the **catalog/schema level**, exactly like a table — **persists across cluster restarts**, discoverable in the Catalog Explorer alongside regular tables.

### Temporary views
```sql
CREATE OR REPLACE TEMP VIEW view_temp AS
SELECT * FROM delta.`abfss://.../ext_table/man_table3` WHERE id = 1;
```
> ⚠️ **Syntax gotcha demonstrated live:** a temp view **only accepts a single-part name** — attempting to qualify it with a catalog/schema prefix (`man_cata.man_schema.view_temp`) fails with *"only accept single part view name"*. This makes sense once you know *why*: a temp view is never registered in any catalog/schema at all — it exists purely within the current session, so a fully-qualified three-level name is meaningless for it.

**Two temp view flavors** (the second only named, not built, in this section): a plain **temp view** is scoped to the current **notebook session/cluster attachment**; a **global temp view** has slightly broader (but still session/cluster-bound, never catalog-persisted) scope — covered by the course as a follow-up topic.

### The lifecycle proof
The course demonstrates the defining difference directly:
1. Query the **permanent** view and the **temp** view — both work.
2. **Detach** the notebook from its cluster (Notebook menu → Detach), then **reattach**.
3. Query the **permanent** view again → **works fine** (it's registered in the metastore, independent of any specific cluster session).
4. Query the **temp** view again → **fails** — it was automatically discarded the moment the cluster session ended, precisely because it was never persisted anywhere beyond that session.

**When to use temp views:** any time you need a named, queryable intermediate result **only for the current notebook run** — never intended to outlive that session, and therefore not worth registering permanently in the catalog.

---

## 21.7 Real Project Examples

| Industry | Unity Catalog hands-on patterns |
|---|---|
| **Healthcare** | External locations registered once per compliance-zone container (e.g., "PHI-restricted-zone"), reused across every new patient-data folder created later without re-registration overhead. |
| **Banking** | Managed tables for curated risk-model outputs (metastore should own their full lifecycle); external tables for raw regulatory filings that must survive any accidental table redefinition. |
| **Retail** | Temp views used heavily in ad hoc analyst notebooks for iterative exploration; permanent views published only once a query is validated and meant for repeated dashboard use. |
| **Manufacturing** | The 7-day undrop window has genuinely saved production incidents where an engineer dropped the wrong sensor-aggregation table during a refactor — recovered via `UNDROP` before the grace period expired. |

---

## 21.8 Interview Preparation

### Beginner
**Q1. What is a Storage Credential, and how does it relate to an External Location? ⭐⭐**
A Storage Credential packages an identity (backed by the Access Connector) Unity Catalog can use to access storage; an External Location binds that credential to a specific storage path, making the path usable from attached workspaces.

**Q2. What does `%md` do in a Databricks notebook cell?**
Renders the cell's content as formatted Markdown (headings, bold, bullets) rather than executing it as code — used for documentation/section headers within a notebook.

### Intermediate
**Q3. State the location-priority rule for managed tables. ⭐⭐⭐**
Priority flows from most specific to least specific: Table location (if specified) wins outright; otherwise Schema location; otherwise Catalog location; otherwise the Metastore's default storage location.

**Q4. Does `DROP TABLE` on a managed table delete the data immediately? ⭐⭐⭐**
No — Unity Catalog retains the underlying data for a **7-day grace period**, during which `UNDROP TABLE` can fully restore it; permanent deletion only occurs after that window.

**Q5. How do you query a file/folder directly without defining a table, and what's the syntax gotcha? ⭐⭐**
`SELECT * FROM <format>.`<path>`` — the format (delta/parquet/csv/json) precedes the path with a dot, and the path must be wrapped in **backticks**, not single quotes.

**Q6. Why does a temp view reject a fully-qualified `catalog.schema.name`?**
Temp views are never registered in any catalog/schema — they exist only for the current session — so a three-level namespace, which presumes catalog/schema registration, doesn't apply.

### Senior / Architecture
**Q7. Why does the course recommend registering external locations at the container level rather than per-folder?**
It avoids re-registering a new external location every time a new subfolder is created under an already-covered container — a meaningful reduction in ongoing governance/maintenance overhead as a lake's folder structure grows.

**Q8. Design a table-location strategy for a catalog holding both disposable staging tables and long-lived curated tables.**
Leave staging tables fully managed (no explicit location — falls back to metastore/catalog default), accepting that DROP fully removes them (after the 7-day grace period) since they're disposable by design; explicitly set `LOCATION` on curated tables (making them external) so their data lifecycle is independent of any accidental table-level DROP.

### Scenario / Tricky
**Q9. "We created a schema with `LOCATION` instead of `MANAGED LOCATION` and got a syntax error."** Catalogs and schemas use the `MANAGED LOCATION` keyword; plain `LOCATION` is reserved for table-level declarations — this exact mix-up occurs live in the course's own walkthrough.
**Q10. "Our `SELECT * FROM delta.`path`` query says the table or view cannot be found, even though the path is correct."** Very likely a missing/incorrect format qualifier or a quoting mistake (single quotes instead of backticks) — both produce this same misleading error message rather than a clearer "bad syntax" message.

---

## 21.9 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| "Table or view cannot be found" when querying a file directly | Missing/incorrect format qualifier, or path wrapped in quotes instead of backticks | Use `<format>.`<path>`` with backticks |
| Syntax error creating a catalog/schema with a location | Used `LOCATION` instead of `MANAGED LOCATION` | Use `MANAGED LOCATION` for catalogs/schemas; `LOCATION` for tables |
| "Only accept single part view name" | Attempted to fully-qualify a temp view with catalog.schema | Temp views take a single, unqualified name |
| Temp view query fails after reattaching the cluster | Temp views don't survive session/cluster detachment | Use a permanent view if persistence across sessions is needed |
| Table data still visible in storage right after DROP | Expected immediate deletion, unaware of the 7-day grace period | This is by design — data persists for 7 days, recoverable via `UNDROP` |
| Need to re-register an external location for every new folder | Registered at folder level instead of container level | Register once at the container root |

---

## 21.10 Best Practices

- **Register external locations at the container level**, not per-folder, to minimize ongoing governance overhead.
- **Understand the full table/schema/catalog/metastore location-priority chain** before assuming where a managed table's data will land.
- **Use `MANAGED LOCATION` for catalogs/schemas, `LOCATION` for tables** — don't conflate the two keywords.
- **Rely on the 7-day undrop window as a safety net, not a substitute for care** — it's a grace period, not permanent versioning.
- **Use temp views for session-scoped intermediate results only**; use permanent views for anything meant to persist and be discoverable by others.

---

## 21.11 Revision Notes

### Key takeaways
1. **Storage Credential** (an identity) + **External Location** (a registered path bound to that identity) complete the access chain a notebook needs to touch arbitrary Data Lake paths.
2. **Location priority for managed tables: Table > Schema > Catalog > Metastore** — most specific defined location always wins.
3. `CREATE CATALOG`/`CREATE SCHEMA` use **`MANAGED LOCATION`**; `CREATE TABLE` uses **`LOCATION`**.
4. Dropping a managed table doesn't delete data instantly — a **7-day grace period** allows `UNDROP TABLE` recovery.
5. Files can be queried directly with `SELECT * FROM <format>.`<path>`` — no table/view needed, but format and backtick-quoting are mandatory.
6. **Permanent views** persist in the catalog across cluster sessions; **temp views** vanish on detach/reattach and take only a single-part name.

### Cheat sheet
```
Storage Credential  : identity (backed by Access Connector)
External Location   : credential + registered path (register at CONTAINER level)
Location priority   : Table > Schema > Catalog > Metastore (most specific wins)
Catalog/Schema loc  : MANAGED LOCATION '...'      Table loc: LOCATION '...'
DROP TABLE (managed): metadata gone now; DATA retained 7 days -> UNDROP TABLE
Query files directly: SELECT * FROM delta.`abfss://.../path`   (format.path, backticks!)
Views               : permanent = catalog-registered, persists across sessions
                       temp = single-part name only, dies on cluster detach
Synapse parallels   : Storage Credential ~ Database Scoped Credential
                       External Location ~ External Data Source
                       Query-files-directly ~ OPENROWSET
```

### Flashcards
| Q | A |
|---|---|
| Keyword for a catalog/schema's location? | `MANAGED LOCATION` |
| Keyword for a table's location? | `LOCATION` |
| Grace period before a dropped managed table's data is truly gone? | 7 days |
| Command to recover a dropped managed table within that window? | `UNDROP TABLE` |
| Quoting style for a direct file-query path? | Backticks, not single quotes |
| Does a temp view accept a catalog.schema-qualified name? | No — single part name only |
| Where should external locations be registered — container or folder level? | Container level |
| What survives a cluster detach/reattach — permanent or temp views? | Permanent views only |

### Quick revision (30 seconds)
A Storage Credential (identity) plus an External Location (path + credential, registered at container level) lets a notebook touch arbitrary lake paths. Managed-table data location resolves by priority — Table > Schema > Catalog > Metastore, most specific wins (`MANAGED LOCATION` for catalogs/schemas, `LOCATION` for tables). Dropping a managed table doesn't erase data instantly — a 7-day grace period allows `UNDROP TABLE`. You can query files directly with `SELECT * FROM format.`path`` (backticks, explicit format, no table needed) — a Synapse-`OPENROWSET`-like capability. Permanent views persist in the catalog across sessions; temp views (single-part names only) vanish the moment the cluster session ends. Next: Volumes for unstructured data, and then Delta Lake itself in depth — time travel, deletion vectors, and streaming.
