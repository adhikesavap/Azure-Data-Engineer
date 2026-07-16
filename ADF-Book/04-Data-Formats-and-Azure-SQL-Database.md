# Chapter 4 — Data Formats & Azure SQL Database (Structured Data in Azure)

> **Part I — Azure Foundations for Data Engineering**
>
> A data engineer's first classification question about any dataset is: *structured, semi-structured, or unstructured?* The answer decides which Azure service stores it. This chapter covers the taxonomy, then goes deep on Azure's structured-data workhorse — **Azure SQL Database** — including its three deployment options (a beloved interview trap) and a full hands-on: create, connect, query, delete.

---

## 4.1 The Three Data Formats

### Structured data
Data stored as **rows and columns** with a fixed, enforced schema: data types, constraints, everything fixed up front. Lives in SQL tables. This was *the* dominant format before big data; today, transactional/OLTP systems still run on it (that's the DBA/application side), but **data engineering** increasingly revolves around the other two formats. Cloud's growth is tightly linked to big data — data that stopped fitting the rigid, single-machine relational mold.

### Semi-structured data
Has *some* structure but no fixed schema — the canonical example is **JSON** with its **key–value pairs**. Records can gain or lose fields over time ("schema evolution") and remain queryable. Currently the most popular format for modern applications: APIs emit it, NoSQL databases store it, event streams carry it.

### Unstructured data
No schema at all: **images, videos, audio, PDFs, free text**. Exploding in importance with AI/data science (text-to-image models, video summarization — all consume unstructured data). Stored as **files/blobs**, not rows.

| Format | Shape | Example | Azure home |
|---|---|---|---|
| Structured | Fixed rows/columns, enforced types & constraints | SQL tables | **Azure SQL Database** (+ Synapse for warehousing) |
| Semi-structured | Key–value / flexible schema | JSON, XML, CSV-with-drift | **Cosmos DB**, Table storage, Data Lake |
| Unstructured | None | Images, video, PDFs | **Blob Storage / ADLS Gen2** (Chapter 6) |

> 💡 Relational ⇒ structured; non-relational (NoSQL) ⇒ semi-structured — *as a first approximation*. Modern **lakehouse** tech (Delta Lake, covered in Part V) blurs this by imposing relational behavior on files in a lake. Park that thought; it becomes central later.

### How unstructured data is physically stored — blocks, blobs, files
Azure exposes three storage shapes for non-relational bytes:
- **Blocks / Disks** — like your PC's hard drive; Azure **Disks** back VMs.
- **Blobs** — *the* center of the industry conversation: object storage, and **the foundation of every data lake** (data lake = blob storage + hierarchy; Chapter 6).
- **Files** — classic shared folders (like local disk C:/D:) — Azure **File Shares**.

---

## 4.2 Azure SQL Database — Concept Overview

**Definition:** Azure SQL Database is Microsoft's **PaaS relational database** — the same engine family as SQL Server (and conceptually equivalent to MySQL/PostgreSQL workbenches you know), *but on the cloud*: no server to install, patch, or manage.

**Why it exists:** organizations need relational storage without owning database servers. Azure SQL DB handles infrastructure, OS, patching, high availability; you handle schema, queries, and data. It also scales to handle large data volumes more elastically than a self-managed box.

**Analogy:** SQL Server Management Studio on-prem is owning a car — you fuel, insure, maintain it. Azure SQL DB is a chauffeured car subscription: you just say where to go (queries), the driving infrastructure is someone else's job.

---

## 4.3 The Three Deployment Options ⭐⭐⭐ (interview classic)

Searching "Azure SQL" in the portal Marketplace offers three distinct products:

| Option | What it is | Service model | OS-level access | Best for |
|---|---|---|---|---|
| **SQL Server on Azure VM** | A VM with SQL Server installed on it | **IaaS** | **100%** — full OS control | **Lift-and-shift** migrations needing *exact* parity with on-prem SQL Server (admin-level, OS-touching features) |
| **Azure SQL Managed Instance** | Near-complete SQL Server surface, managed | **PaaS** | ~**99%** feature/access parity, no OS burden | **Most migrations to cloud** — near-full compatibility *without* managing infrastructure |
| **Azure SQL Database** | Single database, fully managed | **PaaS** | Database only | **Fresh/new applications** and new use cases born in the cloud |

```mermaid
flowchart TD
    Q1{"Need 100% OS-level access<br/>(exact on-prem parity)?"} -->|Yes| VM["SQL Server on Azure VM (IaaS)<br/>lift-and-shift ready"]
    Q1 -->|No| Q2{"Migrating an existing<br/>SQL Server estate?"}
    Q2 -->|Yes| MI["SQL Managed Instance (PaaS)<br/>~99% compatibility, no infra mgmt"]
    Q2 -->|"No — new application"| DB["Azure SQL Database (PaaS)<br/>fresh use cases"]
```

> ⚠️ **Transcript correction:** the instructor momentarily says Managed Instance "is your IaaS." It is **not** — *SQL Server on a VM is the IaaS option; Managed Instance and SQL Database are PaaS.* Interviewers deliberately probe this exact confusion (see Chapter 1, Q11).

---

## 4.4 Hands-On Walkthrough — Create, Connect, Query, Delete

**Why:** structured data is a source you will constantly pull from with ADF; you must be able to stand up a SQL DB unaided.
**When:** any time you need relational storage; here, as the Part I structured-data lab.

### Step 1 — Create the database (and its server)
1. Resource group → **+ Create** → Marketplace opens (Microsoft *and* third-party offerings — e.g., Red Hat VMs — anyone can publish here). Search **"Azure SQL"** → pick the Microsoft **Azure SQL** entry → Create → choose **SQL Database**.
2. *(Free-tier bonus the portal may offer: "Try SQL Database free — 100,000 vCore-seconds + 32 GB free per month." Apply it if shown.)*
3. **Database name** — but wait: a database needs a **server** first (fundamentals of SQL: one server hosts many databases). Click **Create new** under Server:
   - **Server name:** globally unique, e.g. `azure-fundamentals-<you>`.
   - **Region:** keep the default / nearest.
   - **Authentication method:** choose **"Use both SQL and Microsoft Entra authentication"** — you can then connect either with your Entra account *or* a SQL login. Set your Entra account as **admin** (*Set admin* → pick yourself), and also define a **SQL admin login + password** (save these!).
4. Back on the form: **Database name** e.g. `azurefundb`. Compute defaults are fine (≈ $5/month class of resource — deletable any time; free offer makes it $0).
5. **Networking tab — the step people break:** 
   - **Connectivity method:** **Public endpoint** (with *No access* you literally can't reach your own DB).
   - ✅ **Allow Azure services and resources to access this server** — required for other Azure services (like ADF later!) to connect.
   - ✅ **Add current client IP address** — lets *your* machine connect.
6. Security tab: skip Microsoft Defender for SQL for a lab (non-sensitive data). Additional settings: **Collation** (the rule set — sorting/comparison rules — applied to the database) — leave default. Tags (cost categorization) — skip.
7. **Review + Create** → Create. Watch deployment: server ✓, firewall rules ✓, database ✓ (takes a couple of minutes).

> ⚠️ **If you get connection errors later**, 95% of the time you missed a networking checkbox. Fix after the fact: SQL **server** resource → **Networking** → *Public network access: Selected networks* → ensure "Allow Azure services…" is checked and your client IP is added. Azure's error messages usually include a clickable recommendation that fixes it.

*(Small honesty note from the course: the instructor accidentally deployed into an old resource group — harmless, and instructive: watch the RG field when creating resources.)*

### Step 2 — Connect and query (Query Editor)
Two options to talk to your DB:
- **Azure Data Studio** — installable desktop client (like SSMS).
- **Query Editor (portal)** — the *online version* of the same experience: zero install. Perfect for learning.

Database resource → **Query editor** → log in with the SQL admin credentials (or Entra). You land in an SSMS-like UI: object tree (Tables, Views, Stored procedures) + query window.

### Step 3 — DDL, DML, SELECT
```sql
-- DDL: create a table (exactly as on-prem SQL — nothing exotic)
CREATE TABLE sales (
    id           INT,
    customer_id  INT,
    sale_amount  INT,
    customer_name VARCHAR(20)
);

-- DML: insert rows (don't forget VALUES — the course's live 'oops')
INSERT INTO sales VALUES (1, 101, 1000, 'ABC');
INSERT INTO sales VALUES (2, 101, 1000, 'ABC');
INSERT INTO sales VALUES (3, 101, 1000, 'ABC');

-- Query it
SELECT * FROM dbo.sales;   -- dbo = default schema since we created none
```
Line-by-line: `CREATE TABLE` defines schema (each column gets a **fixed data type** — that's what makes it *structured*); `INSERT INTO … VALUES` adds rows (omit `VALUES` and you get a syntax error — a classic slip); `SELECT * FROM dbo.sales` reads everything; `dbo` is the default schema owner used when you don't create a schema explicitly. Hit **Run**, then **Refresh** the tree to see the table appear.

**Expected result:** your rows return in a grid. *"Do not be afraid — Azure SQL is not something different. It is exactly the same SQL."*

### Step 4 — Delete (cost hygiene)
SQL **servers** are among the pricier lab resources. When done learning: SQL server resource → **Delete** → the portal asks you to **type the server name** to confirm (deliberate friction — copy/paste works) → Delete. **The lesson: finished learning ⇒ delete the resource.** The instructor confesses his own account is full of undeleted resources — do as he says, not as he does.

---

## 4.5 Real Project Examples

| Industry | Azure SQL DB usage |
|---|---|
| **Healthcare** | Appointment/admissions systems (OLTP). Analytics teams read from replicas — never hammer the production DB. Managed Instance common for migrated hospital systems. |
| **Banking** | Core ledgers historically SQL Server on-prem → **Managed Instance** is the default migration target (99% parity, no OS to secure). New fintech microservices → SQL Database. |
| **Retail** | Order management on SQL DB; ADF later extracts nightly to the lake. Elastic pools (many small per-brand DBs sharing capacity) is a common cost trick. |
| **Manufacturing** | MES/ERP databases lifted-and-shifted to SQL VMs when vendor software demands OS access; new plant-analytics apps use SQL Database. |

---

## 4.6 Interview Preparation

### Beginner
**Q1. What is Azure SQL Database? ⭐⭐**
Microsoft's PaaS relational database service — SQL Server family engine, fully managed (infra, OS, patching, HA by Microsoft), you manage schema/data/queries.

**Q2. Structured vs semi-structured vs unstructured — with examples? ⭐⭐⭐**
Fixed rows/columns + enforced schema (SQL tables); partial/flexible schema (JSON key–value); no schema (images/videos/PDFs). One Azure home each: SQL DB / Cosmos DB / Blob-ADLS.

**Q3. What is a schema in the default sense of `dbo.sales`?**
`dbo` is the default schema (namespace/owner) objects land in when none is specified.

### Intermediate
**Q4. Compare the three Azure SQL deployment options. ⭐⭐⭐ (near-guaranteed)**
VM = IaaS, 100% OS access, lift-and-shift; Managed Instance = PaaS, ~99% SQL Server parity, best for most migrations; SQL Database = PaaS, single-DB scope, best for new applications. Choose by *access-level needed* and *migration vs greenfield*.

**Q5. ADF later fails to reach your SQL DB with a firewall error. First checks?**
Server → Networking: public access enabled/selected networks, **"Allow Azure services…"** checked, client IP rules present. (This exact toggle bites nearly everyone once.)

**Q6. Query Editor vs Azure Data Studio vs SSMS?**
Same job (author/run T-SQL). Query Editor = zero-install, in-portal; Data Studio = cross-platform desktop; SSMS = full-fat Windows admin tooling.

### Senior / Scenario
**Q7. A bank wants to migrate 200 on-prem SQL Server databases with SQL Agent jobs, cross-database queries, and CLR. Which target and why?**
Managed Instance — those features (Agent, cross-DB queries, CLR) exist there but not in single SQL Database; VM only if something demands OS access. Discuss assessment tooling (Azure Migrate/DMA) for bonus points.

**Q8. Why is putting analytics workloads directly on the OLTP SQL DB an anti-pattern?**
Contention: analytical scans evict OLTP pages, lock/latch interference, unpredictable app latency. Correct pattern: extract (ADF) to a lake/warehouse — which is precisely this book's Part II–VI storyline.

**Q9. What does "collation" affect and when would you change it?**
Sort order, case/accent sensitivity of string comparison. Change for locale-specific ordering or case-sensitive requirements; mismatched collations cause JOIN errors in cross-DB work.

### Tricky
**Q10. "Is Azure SQL Managed Instance IaaS?"** No — PaaS. IaaS is *SQL Server on a VM*. (The transcript itself stumbled here; interviewers love it.)
**Q11. "Can other Azure services reach your SQL server by default?"** No — the *Allow Azure services* firewall exception (or private endpoints/VNet rules) must permit it.

---

## 4.7 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| *Cannot open server / firewall error* on connect | Client IP not in firewall rules; public access off | Server → Networking → add client IP; select networks; check "Allow Azure services…" |
| ADF/other services can't connect later | "Allow Azure services and resources…" unchecked | Check it (or use private endpoints properly) |
| `Incorrect syntax near ...` on INSERT | Forgot `VALUES` keyword | As demoed — read the error, it names the token |
| Table not visible after CREATE | Tree not refreshed | Click Refresh in Query Editor |
| Server name taken | Server names are globally unique | Add a distinctive suffix |
| Ongoing charges after the lab | Server left running | Delete the **server** (not just the DB); type-name-to-confirm |

---

## 4.8 Revision Notes

### Key takeaways
1. Format decides the store: structured → SQL DB · semi → Cosmos/Table · unstructured → Blob/ADLS.
2. Databases live **inside servers**; a server hosts many databases.
3. Three deployment flavors: **VM (IaaS, 100%) / Managed Instance (PaaS, ~99%, migrations) / SQL Database (PaaS, greenfield)**.
4. Networking checkboxes ("Allow Azure services", client IP) are the #1 source of connection pain.
5. Query Editor = in-portal SSMS-lite. SQL there is *exactly* the SQL you know.
6. Delete servers when done — they're expensive.

### Cheat sheet
```
Formats:  structured=rows+schema | semi=JSON/KV | unstructured=files
SQL options: VM=IaaS 100% OS | MI=PaaS 99% parity | SQL DB=PaaS greenfield
Connect fails? -> Networking: public access, client IP, Allow Azure services
Default schema: dbo
Auth: SQL login and/or Microsoft Entra
Free offer: 100k vCore-seconds + 32 GB/month (when shown)
```

### Flashcards
| Q | A |
|---|---|
| Which SQL option is IaaS? | SQL Server on Azure VM |
| Best option for most migrations? | SQL Managed Instance |
| Best option for brand-new apps? | Azure SQL Database |
| JSON is which data format? | Semi-structured |
| Foundation format of a data lake? | Blobs (object storage) |
| Checkbox letting ADF reach SQL server? | "Allow Azure services and resources to access this server" |
| In-portal query tool? | Query Editor (online Azure Data Studio) |

### Quick revision (30 seconds)
Classify data → pick the store. Azure SQL DB = PaaS SQL Server for structured data; created *server-first*, guarded by firewall checkboxes you must tick (client IP + Allow Azure services). Three flavors: VM/IaaS for exact parity, MI/PaaS for migrations, SQL DB/PaaS for new builds. Query via portal Query Editor with plain T-SQL. Delete servers after labs. Next: the semi-structured world — Cosmos DB and NoSQL.
