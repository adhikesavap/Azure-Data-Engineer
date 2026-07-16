# Chapter 37 — Capstone Project Phase 3: Delta Tables, the Transaction Log, Time Travel & Serving to Power BI

> **Part VII — Interview Mastery & the End-to-End Capstone Project**
>
> This final capstone chapter completes the NYC Taxi project: turning silver-layer Parquet data into **Delta tables** in gold, understanding *why* the Delta transaction log makes versioning and time travel possible (reinforcing Chapter 23's internals with a fresh, hands-on walkthrough), and — the step the course insists is too often skipped — **actually serving the finished data to Power BI**, closing the loop from raw API to business-ready dashboarded data.

---

## 37.1 The Silver → Gold Flow, Restated Precisely

```mermaid
flowchart LR
    Silver["Silver container<br/>(Parquet, from Phase 2)"] -->|"spark.read"| DF["DataFrame"]
    DF -->|"df.write.format('delta')<br/>.mode('append')<br/>.option('path', goldPath)<br/>.saveAsTable('gold.table_name')"| Gold["Gold container<br/>(Delta format: Parquet data + _delta_log)"]
    Gold --> Table["gold.trip_type / gold.trip_zone / gold.trip<br/>(queryable Delta tables)"]
```

**Why Delta specifically for gold, when bronze/silver used plain Parquet:** gold is the **serving layer** — the place from which BI tools and analysts actually query. Delta's transaction log unlocks capabilities plain Parquet cannot offer at this layer: **ACID updates/deletes**, **full version history**, and **time travel** — exactly the properties a serving layer benefits from (correcting a bad load, auditing a change, rolling back a mistake) that a raw/enriched staging layer typically doesn't need.

---

## 37.2 `saveAsTable` — The Step That Actually Creates a Table

The single pivotal syntax change from every prior write in this project:
```python
(df_zone.write
    .format("delta")
    .mode("append")
    .option("path", f"{gold}/trip_zone")
    .saveAsTable("gold.trip_zone"))
```
- **`.saveAsTable("gold.trip_zone")`** replaces the `.save()` used throughout Phases 1–2. This single change is what registers the written data as a **genuine, queryable table** (not just a folder of files) — the "magic step," in the course's own words.
- **A database must exist first**, exactly as in any SQL system: `CREATE DATABASE gold;` — run once, before any `saveAsTable` call targeting that database — otherwise the table has nowhere to register.
- **A reusable, cleaner path pattern**: rather than retyping the full `abfss://...` URL for every read/write, define **Python f-string variables** once per layer:
  ```python
  silver = "abfss://silver@<storageaccount>.dfs.core.windows.net"
  gold   = "abfss://gold@<storageaccount>.dfs.core.windows.net"
  # then reference: f"{silver}/trip_zone", f"{gold}/trip_zone"
  ```
  This is presented explicitly as "not a hack, a very good practice" — reducing repetition and the chance of a copy-paste typo in a long URL, directly parallel to declaring reusable Linked Service/parameter values in ADF.

### Querying the result with Spark SQL — no DataFrame API needed
```sql
%sql
SELECT * FROM gold.trip_zone WHERE borough = 'EWR';
```
Once `saveAsTable` has registered the table, it behaves as a **genuine SQL-queryable object** — any `%sql` cell (or `spark.sql("...")` call from Python) can query it directly, exactly like a normal database table, **even though it is, under the hood, files in a Data Lake**. This is the same conceptual payoff as Synapse's external tables (Chapter 27) and Unity Catalog managed/external tables (Chapter 20–21) — a recurring theme across this entire book: **modern data platforms let you treat lake files as tables without sacrificing SQL ergonomics.**

---

## 37.3 The Delta Transaction Log — A Fresh, Concrete Walkthrough

### What's physically on disk
Opening any Delta table's folder in the Data Lake reveals: the expected **Parquet data file(s)**, plus a **`_delta_log/`** directory containing **JSON files** (the actual transaction records) and **`.crc` files** (Cyclic Redundancy Check — integrity verification only, not part of the actual history).

### The mental model, restated with this project's own data
> 📌 *"When we add this transaction log on top of a plain Parquet file, it becomes Delta Lake. Every CRUD operation — insert, update, delete, even a mistaken/no-op command — gets recorded in this log. When you run `SELECT * FROM table`, the query doesn't just read the raw files — it reads through every version recorded in the log, replays them in order, and shows you the final, latest, reconciled state."*

This is presented via a live, three-step demonstration:
1. **`UPDATE gold.trip_zone SET borough = 'EMR' WHERE location_id = 1;`** → *"1 row affected."* Re-querying confirms `borough` is now `EMR` for `location_id = 1`.
2. **`DELETE FROM gold.trip_zone WHERE location_id = 1;`** → the row disappears entirely from a subsequent `SELECT`.
3. **`DESCRIBE HISTORY gold.trip_zone;`** → reveals **all recorded versions**: version 0 (table creation), version 1 (the `UPDATE`), version 2 (the `DELETE`) — and, in this live demonstration, an accidental **version 3** from a mistakenly re-run `DELETE` that matched zero rows (*"0 rows affected"*) — **even a no-op command that matches nothing still gets recorded as its own version**, a subtle but real detail worth internalizing: `DESCRIBE HISTORY` tracks every **executed operation**, not just operations that changed data.

### Time Travel — restoring a prior version
```sql
RESTORE TABLE gold.trip_zone TO VERSION AS OF 0;
```
- Reverting to **version 0** (the table's original, as-created state) brings `location_id = 1`'s row **back**, with its **original** `borough` value (`EWR`, not the later `EMR` update) — because version 0 predates *both* the update and the delete.
- **Verification discipline**: the course explicitly re-queries with a `WHERE location_id = 1` filter both *before* and *after* the restore, to concretely confirm the row's absence, then its return with the pre-update value — not just trusting the command succeeded silently.

> 📌 **The exact framing worth reusing in an interview:** *"It's like Doraemon's time machine, but real, and it's called Time Travel in the industry — not my own naming convention."* This playful framing sticks precisely because "time travel" genuinely **is** the correct, industry-standard term for this Delta Lake capability (Chapter 23's `RESTORE ... TO VERSION AS OF` in full, now demonstrated end-to-end on the capstone's own real data).

---

## 37.4 A Callback: External vs. Managed Tables, Applied to This Project's Design Decision

Before building the gold-layer tables, the course explicitly revisits **why this project deliberately uses external (unmanaged) tables**, not managed ones (full mechanics in Chapter 20):

> 📌 *"We own this gold container — we have the rights to keep the data ourselves. That's why we use external tables here: because it's the recommended industry approach whenever you own the underlying data."* Concretely: `saveAsTable`, combined with an explicit `.option("path", ...)` pointing at a location **you** control (rather than letting the metastore choose a default managed location), produces an **external/unmanaged** table — running `DROP TABLE` against it removes only the table's registration; **the underlying Parquet + `_delta_log` files remain untouched**, since Databricks doesn't consider itself the owner of that data's lifecycle.

This is the exact same **Managed vs. External** distinction from Chapter 20 (§20.5), now applied as a **deliberate architectural decision** for this specific capstone, rather than an abstract rule — worth stating explicitly in a portfolio/interview discussion of this project: *"I used external tables because the gold container's lifecycle should be independent of any accidental table-level operation, and because our team, not the metastore, owns this data."*

---

## 37.5 Serving the Finished Warehouse to Power BI ⭐⭐⭐

### Why this step is explicitly framed as non-optional
> 📌 *"If you've built your warehouse, done all your transformations, but can't deliver that data to the right team — are you a good data engineer? No. Taking ownership of delivering the data is what makes you stand out — everyone focuses on learning transformations, almost no one demonstrates the actual end-to-end delivery."* This is presented as a genuine resume/interview differentiator: being able to say **"I connected my Databricks Delta tables to Power BI"** (not just "I built transformations") signals complete, end-to-end ownership — precisely the quality the course claims most tutorials never bother demonstrating.

### The connection steps
1. **Prerequisite**: Power BI Desktop installed locally (a standard download, no special configuration).
2. In Databricks: **Catalog → (with your gold tables visible) → Partner Connect** (left navigation) → scroll to BI tools → **Power BI**.
3. Click it → **Download connection file** — Databricks generates a **pre-configured Power BI Desktop file** with the connection string already embedded (host, HTTP path, catalog) — no manual connection-string assembly required.
4. Open the downloaded file in Power BI Desktop → a credentials prompt appears:
   - Choose **"Access token"** as the authentication method (not username/password).
   - **Generate the token in Databricks**: your username/profile icon → **Settings → Developer → Access tokens → Manage → Generate new token** → copy it immediately (shown once, exactly like a Service Principal secret — Chapter 36's same "copy it now, it won't be shown again" discipline applies here too).
   - Paste the token into Power BI's connection prompt → **Connect**.
5. Power BI now displays the full catalog structure — the **gold** database and all three tables (`trip_type`, `trip_zone`, `trip`) — visible and selectable, exactly like connecting to any conventional SQL data source.
6. Select the desired tables → **Load** → Power BI ingests the data, ready for report/dashboard building (explicitly **out of scope** for this project: *"we are data engineers — we serve the data; building the actual dashboard is a data analyst's job"*).

```mermaid
sequenceDiagram
    participant DBX as Databricks (Partner Connect)
    participant PBI as Power BI Desktop
    participant Token as Access Token (Databricks Settings > Developer)
    DBX->>PBI: Download pre-configured connection file
    PBI->>PBI: Open file -> prompts for authentication
    PBI->>Token: Requests an Access Token
    Token-->>PBI: Paste generated token -> Connect
    PBI->>DBX: Authenticated connection established
    DBX-->>PBI: Catalog browsable (gold.trip_type, gold.trip_zone, gold.trip)
    PBI->>PBI: Select tables -> Load (ready for report-building, out of this project's scope)
```

---

## 37.6 Capstone Wrap-Up — The Full Architecture, Restated End to End

```mermaid
flowchart TD
    subgraph P1["Phase 1 — ADF"]
        API["NYC TLC public API<br/>(monthly Parquet files)"] -->|"Dynamic pipeline: For Each + range(1,12)<br/>+ If Condition (zero-padding fix, Ch.35)"| Bronze["Bronze<br/>(Parquet, ADLS Gen2)"]
    end
    subgraph P2["Phase 2 — Databricks / PySpark"]
        Bronze -->|"Service Principal auth (Ch.36)<br/>read + transform (schema, split, date fns)"| Silver["Silver<br/>(Parquet)"]
    end
    subgraph P3["Phase 3 — Delta Lake"]
        Silver -->|"saveAsTable, format=delta"| Gold["Gold<br/>(Delta: Parquet + _delta_log)<br/>External tables"]
        Gold -->|"UPDATE / DELETE / DESCRIBE HISTORY / RESTORE"| Gold
    end
    Gold -->|"Partner Connect + Access Token"| PBI["Power BI<br/>(data served, ready for reporting)"]
```

**The end-to-end skills this capstone demonstrably covers, worth listing explicitly on a resume:**
1. **Fully dynamic, zero-manual-download API ingestion** in ADF (parameterized datasets, For Each, `range()`, and a real production-style bug fix via If Condition).
2. **Secure, identity-based cross-service access** (Service Principal granting Databricks access to a Data Lake).
3. **PySpark data transformation** (schema definition — both StructType and DDL — recursive file discovery, string/date functions, column projection, all four write modes).
4. **Delta Lake as the serving layer** (transaction log mechanics, versioning, time travel, external vs. managed table design decisions).
5. **End-to-end data delivery** (Power BI connectivity via Partner Connect and access tokens) — closing the loop from raw public data to a business-consumable connection.

---

## 37.7 Real Project Examples

| Industry | Applying Phase 3's patterns |
|---|---|
| **Healthcare** | Gold-layer patient-encounter Delta tables using `RESTORE ... TO VERSION AS OF` to reconstruct a specific historical state for a compliance audit, without a separate audit-log system. |
| **Banking** | External Delta tables in gold, deliberately chosen so a table-level `DROP` during a schema migration can never destroy years of regulatory transaction history. |
| **Retail** | Power BI connected directly to Databricks gold tables via Partner Connect for near-real-time sales dashboards, refreshed as new data lands without any separate export/import step. |
| **Manufacturing** | `DESCRIBE HISTORY` used to audit exactly when and how a quality-control threshold value was corrected in a reference dimension table. |

---

## 37.8 Interview Preparation

### Beginner
**Q1. What does `saveAsTable` do that `.save()` doesn't? ⭐⭐⭐**
It registers the written DataFrame as a genuine, catalog-queryable table (discoverable and query-able via SQL), not just a folder of files — the key step turning a write operation into "creating a table."

**Q2. Why does gold specifically use Delta format, when bronze/silver used plain Parquet? ⭐⭐⭐**
Gold is the serving layer, where update/delete correctness, full version history, and time travel genuinely matter for business consumption and auditability — capabilities plain Parquet doesn't provide.

### Intermediate
**Q3. Does `DESCRIBE HISTORY` only show versions where data actually changed? ⭐⭐**
No — even a command that matches zero rows (a no-op) still gets recorded as its own version in the history, since it was still an executed operation against the table.

**Q4. Why does this capstone deliberately use external, not managed, Delta tables in gold? ⭐⭐⭐**
Because the team owns the gold container's data and its lifecycle should be independent of any accidental table-level operation — `DROP TABLE` on an external table removes only the registration, never the underlying files.

**Q5. What two pieces does Databricks' Partner Connect for Power BI actually automate? ⭐⭐**
It generates a pre-configured Power BI Desktop connection file (host/path/catalog already embedded) and eliminates manual connection-string assembly — the only manual step remaining is authenticating with a generated Access Token.

### Senior / Architecture
**Q6. Why is "serving the data to Power BI" explicitly framed as a non-optional, resume-differentiating step rather than an afterthought?**
Because most tutorial-level projects stop at "transformations complete" — actually demonstrating the full path from raw ingestion to a business-consumable connection proves complete data-engineering ownership (not just pipeline-building skill), which is precisely what interviewers use to distinguish candidates who understand the *purpose* of the work from those who only know the mechanics.

**Q7. Design an audit strategy for a regulated gold-layer table using only native Delta Lake capabilities (no external audit-log system).**
Rely on `DESCRIBE HISTORY` as the built-in, tamper-evident audit trail of every operation (including no-ops); use `RESTORE ... TO VERSION AS OF` or point-in-time `VERSION/TIMESTAMP AS OF` queries to reconstruct historical state on demand for compliance reviews — avoiding the need to build and maintain a separate, custom audit-logging system.

### Scenario / Tricky
**Q8. "Our `DESCRIBE HISTORY` shows more versions than the number of actual data changes we made."** Expected — a mistakenly re-run command matching zero rows (a no-op) is still recorded as its own version; version count reflects executed operations, not just operations that changed data.
**Q9. "We restored a table to an earlier version, but a later report still shows the old, un-restored data."** Confirm the report/BI tool's connection isn't cached — `RESTORE` changes the table's live state (and itself becomes a new version), but downstream tools with stale cached query results may need a manual refresh to reflect it.

---

## 37.9 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| Written data isn't queryable as a table | Used `.save()` instead of `.saveAsTable()` | Use `saveAsTable("database.table_name")` to actually register the table in the catalog |
| `saveAsTable` fails referencing an unknown database | The target database wasn't created first | Run `CREATE DATABASE <name>;` once before any `saveAsTable` targeting it |
| `DESCRIBE HISTORY` shows an unexpected extra version | A command was accidentally re-run, even if it matched zero rows | Expected behavior — every executed operation is logged, including no-ops |
| Power BI connection prompt looks unfamiliar/fails | Wrong authentication method selected (username/password instead of Access Token) | Select "Access token" specifically, generated via Databricks Settings → Developer → Access tokens |
| Power BI shows stale data after a `RESTORE`/table change | Cached query results not refreshed | Manually refresh the Power BI report/connection |

---

## 37.10 Best Practices

- **Always create the target database before calling `saveAsTable`** against it.
- **Use `.saveAsTable()`, not `.save()`, whenever the goal is a genuinely queryable catalog table**, not just a landed file.
- **Define reusable path variables (f-strings) for each storage layer** rather than retyping full `abfss://` URLs repeatedly.
- **Choose external tables deliberately whenever your team owns the underlying data's lifecycle** — don't default to managed tables without considering the DROP-TABLE implications (Chapter 20).
- **Treat `DESCRIBE HISTORY` as a built-in audit trail**, and `RESTORE`/time-travel queries as a genuine recovery mechanism — know both cold for interviews.
- **Always complete the "serve the data" step** (Power BI, or any BI tool) in a portfolio project — it's explicitly what separates a complete demonstration from a partial one.

---

## 37.11 Revision Notes

### Key takeaways
1. **`saveAsTable`** (not `.save()`) is what actually registers a Delta write as a queryable catalog table — requires the target database to exist first.
2. Gold uses **Delta**, not plain Parquet, because the serving layer benefits from ACID updates/deletes, full history, and time travel.
3. **`DESCRIBE HISTORY`** logs every executed operation, including no-ops — version count isn't purely "number of actual data changes."
4. **`RESTORE TABLE ... TO VERSION AS OF <n>`** is Delta's time travel — reverts the table's live state, itself becoming a new version.
5. This project deliberately uses **external tables** in gold, since the team owns the data's lifecycle independent of any table-level operation.
6. **Serving the data to Power BI** (via Partner Connect + a generated Access Token) is presented as a mandatory, resume-differentiating final step — not optional polish.

### Cheat sheet
```
Register a real table : df.write.format("delta").mode("append")
                          .option("path", goldPath).saveAsTable("gold.table_name")
                          (requires: CREATE DATABASE gold; run first)
Path reuse pattern     : silver = f"abfss://silver@{account}.dfs.core.windows.net"
                          gold   = f"abfss://gold@{account}.dfs.core.windows.net"
Query as SQL           : %sql SELECT * FROM gold.table_name WHERE ...
Audit trail            : DESCRIBE HISTORY gold.table_name;  (logs every op, incl. no-ops)
Time travel            : RESTORE TABLE gold.table_name TO VERSION AS OF <n>;
External table rationale: team owns the data -> DROP removes registration only, not files
Power BI serving       : Databricks Catalog -> Partner Connect -> Power BI
                          -> download connection file -> auth via Access Token
                          (Settings -> Developer -> Access tokens -> Generate new)
```

### Flashcards
| Q | A |
|---|---|
| Method that registers a Delta write as a real table? | `saveAsTable` |
| Prerequisite before `saveAsTable` targets a new database? | `CREATE DATABASE` must run first |
| Command showing every version of a Delta table? | `DESCRIBE HISTORY` |
| Does that history include no-op commands? | Yes — every executed operation is logged |
| Command to revert to a prior version? | `RESTORE TABLE ... TO VERSION AS OF n` |
| Why does this project use external tables in gold? | The team owns the data's lifecycle |
| How does Databricks simplify the Power BI connection? | Partner Connect generates a pre-configured connection file |
| Authentication method used to connect Power BI to Databricks? | Access Token (generated in Settings → Developer) |

### Quick revision (30 seconds)
`saveAsTable` (after `CREATE DATABASE` once) registers a Delta write as a genuine, SQL-queryable catalog table — the key step distinguishing "wrote files" from "created a table." Gold uses Delta specifically for its transaction-log-powered capabilities: `DESCRIBE HISTORY` (a full audit trail, including no-op commands) and `RESTORE TABLE ... TO VERSION AS OF n` (time travel). This project deliberately builds external tables in gold, since the team owns the data's lifecycle. The capstone closes with the step most tutorials skip: serving the finished gold tables to Power BI via Databricks' Partner Connect (a pre-configured connection file) and an Access Token — completing the full arc from a public API to business-ready data, and demonstrating exactly the end-to-end ownership real interviews look for. This completes the capstone project and Part VII. The appendices that follow consolidate the entire book's glossary, acronyms, FAQ, and final revision notes.
