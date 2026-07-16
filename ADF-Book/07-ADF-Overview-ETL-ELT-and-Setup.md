# Chapter 7 — Azure Data Factory Overview, ETL vs ELT & Resource Setup

> **Part II — Azure Data Factory: Core Concepts**
>
> Part I built your Azure vocabulary. From here on, **Azure Data Factory (ADF) is the backbone of Azure data engineering** — every later part (Databricks, Synapse, the capstone) assumes you can build pipelines in it. This chapter defines ADF, resolves the "do I still need ADF if Synapse/Fabric exist?" question, covers ETL vs ELT, and gets the ADF resource created and opened for the first time.

---

## 7.1 Concept Overview

### Definition
**Azure Data Factory** is Azure's **cloud ETL/ELT orchestration service** — a fully managed **PaaS** tool (Chapter 1) for building, scheduling, and monitoring data pipelines that move and transform data between virtually any source and destination.

### Why it exists / problem it solves
Every organization has data scattered across databases, APIs, files, SaaS applications, and on-prem systems. Someone has to **move it, on a schedule, reliably, with retries and monitoring, and often transform it along the way**. Writing bespoke scripts for every source/destination pair doesn't scale — ADF supplies **pre-built connectors** (Chapter 7.3), a **visual pipeline designer**, built-in **scheduling/triggers**, **monitoring**, and a **code-free transformation engine (Data Flows)** running Spark under the hood.

### Real-world analogy
Think of ADF as an air-traffic control system for data: it doesn't manufacture the cargo (your data) or own the airports (source/destination systems) — it plans routes (pipelines), operates the connecting bridges (linked services), decides what cargo goes on which flight (datasets/activities), and keeps a log of every flight's status (monitoring).

### "Do I still need ADF if Synapse and Fabric exist?" ⭐⭐⭐
A near-guaranteed interview question, and the course's own framing answer:
- **Azure Synapse Analytics** embeds ADF's pipeline engine directly — inside Synapse it's branded **"Pipelines"** (also historically compared to **SSIS — SQL Server Integration Services** for on-prem heritage), but it is the **same engine, same UI**.
- **Microsoft Fabric** also ships a component literally named **Data Factory** — again the same underlying orchestration technology, wrapped into Fabric's SaaS experience.
- **Conclusion:** ADF's pipeline model is not a product you'll "graduate away from" — it is the constant thread through Synapse and Fabric. Learning it once pays off across all three platforms.

```mermaid
flowchart TD
    ADF["Azure Data Factory<br/>(pipeline engine)"]
    ADF -.->|"embedded as 'Pipelines'"| SYN["Azure Synapse Analytics"]
    ADF -.->|"embedded as 'Data Factory'"| FAB["Microsoft Fabric"]
    ADF -->|"standalone PaaS service"| STD["Classic Azure Data Factory resource"]
```

| Platform | Name for the pipeline engine | Positioning |
|---|---|---|
| **Azure Data Factory** (standalone) | Pipelines | Classic, most flexible, works with any Azure/non-Azure source |
| **Azure Synapse Analytics** | Pipelines (ADF embedded) | Same engine, unified with SQL pools/Spark pools in one workspace |
| **Microsoft Fabric** | Data Factory (SaaS) | Same engine, no infrastructure management, unified with OneLake |

---

## 7.2 ETL vs. ELT ⭐⭐⭐

| | **ETL** (Extract, Transform, Load) | **ELT** (Extract, Load, Transform) |
|---|---|---|
| Order | Transform *before* loading to destination | Load raw data first, transform *after*, in the destination |
| Where transformation happens | A separate processing tier/engine, in flight | Inside the destination system itself (e.g., a warehouse, a lakehouse) |
| Best suited for | Smaller, well-understood, structured data; on-prem/legacy heritage | **Big data** — volume, variety, velocity; cloud-native data lakes |
| Why it emerged | Historical constraint: destinations (data warehouses) were expensive to store raw/messy data in | Cloud storage is cheap; compute (Spark/warehouse) is powerful and elastic — load first, decide transformations later, keep raw copy for reprocessing |
| ADF fit | Achievable (Data Flow before Copy, or transform in staging) | **ADF's default posture** — Copy Activity lands raw data in the lake first; transformation (Data Flow / Databricks / Synapse) happens afterward |

**Why the shift to ELT matters:** with big data, you often don't know every transformation you'll ever need at ingestion time, and re-extracting from a fragile source system is expensive/slow. Landing raw data first (the **medallion architecture**'s "bronze" layer — Part III) preserves optionality: reprocess, backfill, or add new transformations without touching the source again.

```mermaid
flowchart LR
    subgraph ETL
        S1["Source"] --> T1["Transform<br/>(separate engine)"] --> L1["Load"] --> D1["Destination"]
    end
    subgraph ELT
        S2["Source"] --> L2["Load (raw)"] --> D2["Destination / Lake"] --> T2["Transform<br/>(in place)"]
    end
```

---

## 7.3 Deep Technical Explanation — How ADF Moves Data

Every ADF data-movement scenario has the same shape: a **source**, a **destination (called "sink" in ADF, not "destination")**, and ADF's own machinery bridging them via **connectors**.

```mermaid
flowchart LR
    Src["Source<br/>(SQL DB, CSV, API, HTTP, any system)"] -->|"connector"| ADF["Azure Data Factory"]
    ADF -->|"connector"| Sink["Sink / Destination<br/>(Data Lake, SQL DB, S3, external app...)"]
```

- **Connectors** exist for essentially every common source and destination — Azure-native (SQL DB, Data Lake, Cosmos DB) and external (AWS S3, on-prem SQL Server, SaaS APIs, HTTP endpoints, and hundreds more).
- The "T" (transform) is supplied by **Data Flows** — visual, drag-and-drop transformation canvases that **compile down to Spark clusters behind the scenes**. You never write Spark code; ADF generates and runs it for you (Chapter 10 goes deep on Data Flows).
- ADF consistently uses the term **sink** instead of "destination" in its UI and JSON — memorize this; it appears everywhere (activity settings, monitoring, error messages).

---

## 7.4 Hands-On: Creating the ADF Resource

**Why:** you need a running Data Factory instance before anything else in this book works.
**When:** once per project/environment.

1. Resource group (reuse or create, e.g. `rg-adf-course` — Chapter 3 conventions) → **+ Create** → search **"Data factory"** → pick the Microsoft offering (third-party alternatives exist in the Marketplace too, but use Microsoft's) → **Create**.
2. **Name:** globally unique, e.g. `adf-course-<you>`.
3. Click through the remaining tabs with defaults (**Git configuration** can be skipped for now — configuring it properly is Part IV's dedicated chapter; skipping here avoids half-configured repo bindings during learning) → **Review + Create** → **Create**.
4. Deployment is quick. **Go to resource**, then click **Launch studio** — this opens the **Azure Data Factory Studio**, the dedicated web app where all pipeline authoring happens (distinct from the Azure portal resource blade).

**Expected result:** the ADF Studio home screen loads, showing **Ingest / Orchestrate / Transform / Configure SSIS** shortcuts and, most importantly, the left-hand navigation rail.

**Common mistakes**
- Trying to author pipelines from the **Azure portal resource page** — that page only manages the *resource* (access control, monitoring alerts, networking); all pipeline building happens in **Studio**.
- Configuring Git integration immediately without understanding the collaboration/publish branch model — leads to confusing "why can't I see live changes" issues later (Part IV).

---

## 7.5 Tour of ADF Studio — The Four Tabs You'll Live In

| Tab | Purpose | How often you'll use it |
|---|---|---|
| **Author** | **Your go-to tab.** Build pipelines, datasets, data flows, and manage all activities. ~90% of hands-on time lives here. | Constantly |
| **Monitor** | Track pipeline runs after scheduling/triggering — statuses, durations, failures, rerun. | Daily in production; frequently while learning |
| **Manage** | Create **Linked Services**, manage **Git/DevOps configuration**, integration runtimes, triggers, and other cross-pipeline resources. | Setup-time heavy, then occasional |
| **Home** | Landing shortcuts: Ingest wizard, Orchestrate, Transform, Configure SSIS. | Rarely once you know your way around |

```mermaid
flowchart TD
    Studio["ADF Studio"] --> Home["Home<br/>(wizards/shortcuts)"]
    Studio --> Author["Author<br/>pipelines, datasets, data flows"]
    Studio --> Monitor["Monitor<br/>pipeline run history"]
    Studio --> Manage["Manage<br/>linked services, Git, triggers, IR"]
```

Inside **Author**, the resource tree shows: **Pipelines**, **CDC** (Change Data Capture — an incremental-loading feature, still evolving/preview-flavored in parts of the product; treat it as an emerging capability, not yet the default pattern taught here), **Datasets**, **Data flows**, **Power Query** (a Power BI-style query editor for transformation, for teams who prefer that authoring style over Data Flow's canvas).

The **Activities pane** groups every activity by category (Move & Transform, Iteration & Conditionals, Databricks, HDInsight, etc.). Once you know an activity's name, the fastest path is typing it directly into the activities search box rather than browsing categories — e.g., type `copy` to jump straight to Copy Activity.

---

## 7.6 Linked Service & Dataset — The Fundamental Pair ⭐⭐⭐

This is **the** foundational concept underlying not just ADF but data engineering generally (it recurs, renamed, in Synapse and Databricks). Get this exactly right.

### Linked Service = Connection
A **Linked Service** is the **connection** ADF establishes with an external system — a source, a sink, or a compute environment. If you need to reach a SQL Database, a Data Lake, an HTTP endpoint, or a Databricks workspace, you first create a Linked Service to it. ADF itself is not a data store — "it is just a bridge acting between a source and destination" — so every non-trivial pipeline needs at least one Linked Service per distinct system touched.

### Dataset = the Actual Data Being Pointed To
A **Dataset** identifies *which data, inside that connected system,* the activity should use — a specific table, view, folder, or file. The Linked Service gets you *to* the database; the Dataset says *which table in that database*.

```mermaid
flowchart TD
    LS["Linked Service<br/>= connection to SQL DB"] --> DB[("SQL Database<br/>(whole server)")]
    DB --> T1["Table 1"]
    DB --> T2["Table 2"]
    DB --> T3["Table 3 ← chosen"]
    DB --> V1["View 1"]
    T3 --> DS["Dataset<br/>= 'Table 3'"]
```

| | Linked Service | Dataset |
|---|---|---|
| Represents | A **connection** to an application/system | The **specific data** within that system |
| Analogy | The phone line to a building | The specific room/desk inside it |
| Reused across | Many datasets/activities can share one Linked Service | Each dataset points to one location within one Linked Service |
| Created in | **Manage** tab | **Author** tab (or inline when configuring an activity) |

**Also used on the sink side:** when writing to a Data Lake, the target *folder* or *file* you point to is likewise a Dataset — the concept isn't source-only.

### Hands-on: your first Linked Service
1. **Manage** tab → **Linked services** → **+ New**.
2. Search **Azure Data Lake Storage Gen2** → **Continue**.
3. Name it (e.g., `LS_DataLake`), pick your **subscription** and **storage account** (from Chapter 6).
4. Click **Test connection** *before* creating — confirms credentials/network access work.
5. **Create**.

**Expected result:** the Linked Service appears under Manage → Linked services, ready to be referenced by any Dataset or activity.

---

## 7.7 Real Project Examples

| Industry | ADF role |
|---|---|
| **Healthcare** | Nightly ADF pipelines extract from EHR/appointment SQL DBs and HL7 feeds, land raw in the lake (ELT), then trigger Databricks notebooks for de-identification and curation before Synapse reporting. |
| **Banking** | ADF orchestrates extracts from core-banking SQL Managed Instances and third-party fraud-API feeds (HTTP/REST connectors), enforcing retry/alerting for regulatory SLAs. |
| **Retail** | ADF pulls POS exports and e-commerce clickstream (files + API) into the lake nightly; Data Flows aggregate sales before loading a Synapse star schema (Part VI). |
| **Manufacturing** | ADF pipelines poll plant historian exports (files dropped to Blob/ADLS) and copy them into a central lake for cross-site analytics — the exact "copy source folder to destination folder" pattern this chapter builds. |

---

## 7.8 Interview Preparation

### Beginner
**Q1. What is Azure Data Factory? ⭐⭐⭐**
A cloud-based, fully managed ETL/ELT and orchestration service for building, scheduling, and monitoring data pipelines across virtually any source/destination, with a code-free Spark-backed transformation layer (Data Flows).

**Q2. ETL vs ELT — define both, and say which ADF favors. ⭐⭐⭐**
ETL transforms before loading; ELT loads raw data first and transforms in the destination. ADF's typical pattern (and the medallion architecture it enables) is ELT — land raw, transform where compute is cheap and elastic.

**Q3. What is a Linked Service? What is a Dataset? How do they differ? ⭐⭐⭐**
Linked Service = the connection to an external system. Dataset = the specific data (table/file/folder) within that connected system. One Linked Service, many possible Datasets.

### Intermediate
**Q4. Do you still need ADF if your company uses Synapse or Fabric? ⭐⭐⭐ (near-guaranteed)**
Yes — both embed the same pipeline engine (Synapse: "Pipelines"; Fabric: "Data Factory"). Skills transfer directly; the orchestration model doesn't change, only the surrounding platform.

**Q5. What is a "sink" in ADF terminology?**
ADF's term for the destination of a data-movement activity (e.g., Copy Activity) — used consistently in the UI, JSON, and monitoring views instead of "destination."

**Q6. Where in ADF Studio do you create a Linked Service, and why there?**
The **Manage** tab — because Linked Services (along with Git config, triggers, integration runtimes) are cross-pipeline, workspace-level resources, not pipeline-specific artifacts (which live under **Author**).

### Senior / Architecture
**Q7. Why does ELT dominate modern cloud data platforms over classical ETL?**
Cloud storage is cheap and elastic, so landing raw data first preserves reprocessing optionality and avoids re-hitting fragile source systems; transformation compute (Spark, warehouse engines) scales on demand, decoupling ingestion cadence from transformation logic changes. Classical ETL's up-front-transform model suited constrained, expensive on-prem warehouse storage that no longer applies at cloud scale.

**Q8. When would you still choose to embed ADF inside Synapse rather than run it standalone?**
When you want unified workspace governance — SQL pools, Spark pools, and pipelines under one authentication/monitoring surface, single Git repo, shared linked services — versus a standalone ADF instance serving many downstream systems independently.

### Scenario / Tricky
**Q9. "Our SQL linked service test connection fails from ADF but works from SSMS." What do you check?**
Firewall on the SQL server ("Allow Azure services and resources to access this server" — Chapter 4), the Linked Service's authentication method/credentials, and whether ADF's Managed Identity (if used) has been granted DB access.
**Q10. "Can one Linked Service serve both source and sink in the same pipeline?"** Yes — e.g., moving files between two folders of the same Data Lake reuses one ADLS Gen2 Linked Service for both Copy Activity source and sink Datasets (exactly the Chapter 7.9 lab below).

---

## 7.9 Hands-On Walkthrough — Your First Pipeline (Data Lake → Data Lake Copy)

**Why:** the simplest possible ADF pipeline, establishing the Copy Activity pattern used everywhere after.
**When:** immediately after your first Linked Service exists.

**Scenario:** a manager drops files into a `source` container; BI developers/data scientists need them in a `destination` container. Build the pipeline that moves them.

1. In your storage account, create two containers: `source` and `destination` (lowercase names required).
2. In `source`, create a directory (e.g., `csvfiles`) and upload a sample CSV.
3. ADF Studio → **Author** → **Pipelines** → **+ (new pipeline)** → name it, e.g., `pipeline_manager`.
4. In the **Activities** search box, type `copy` → drag **Copy data** onto the canvas → rename it (no spaces — ADF activity names reject spaces), e.g., `CopyCSVFiles`.
5. **Source** tab of the activity → **+ New** dataset → **Azure Data Lake Storage Gen2** → format **CSV** → name it `SourceCSV` → pick the existing Linked Service → **Browse** → select the `source` container / folder / file → check **First row as header** → skip schema import → **OK**.
6. **Sink** tab → **+ New** dataset → same storage type/format → name it `SinkCSV` → same Linked Service → **Browse** → point at `destination` (create a subfolder name inline if it doesn't exist yet — ADF creates it automatically) → leave the **file name** blank to let ADF auto-generate one, or specify a static name.
7. Click the blank canvas, then **Debug** to run it interactively (does not require publishing first).
8. Watch the activity go **Queued → In Progress → Succeeded** (green) or **Failed** (red).
9. Verify in the storage account: `destination` now contains the copied file; `source` is untouched — **Copy Activity copies, it does not move.**

**Expected result:** a green success mark, and the file physically present in both containers.

**Common mistakes**
- Spaces in activity names → validation error.
- Forgetting **First row as header** on CSV → header row treated as data.
- Selecting a *specific file* in the sink Dataset browse dialog when you actually want ADF to auto-name the output — pick the *folder* instead.

**Best practices**
- Name activities descriptively (`CopyCSVFiles`, not `Copy1`) — Monitor tab readability compounds across dozens of activities.
- Click **Publish all** periodically — Debug runs do *not* require publishing, but your pipeline *definition* is only durably saved once published (Chapter 15 covers Git/publish workflow in full).

---

## 7.10 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| Activity name rejected | Contains spaces/invalid characters | Use `PascalCase` or `snake_case`, no spaces |
| "Test connection" fails on Linked Service | Firewall/networking not opened on source (e.g., SQL DB) | Revisit Chapter 4's networking checklist |
| Copy Activity succeeds but sink file missing expected name | Left sink file name blank + auto-generated name not what was expected | Explicitly set static file name if determinism matters |
| Source data preview shows header as a data row | "First row as header" unchecked | Recheck the box on the source dataset |
| Can't find "Author" changes after closing browser | Not published, browser/session state only | **Publish all** regularly |

---

## 7.11 Revision Notes

### Key takeaways
1. ADF = cloud ETL/ELT + orchestration; its pipeline engine is embedded (same tech) inside Synapse ("Pipelines") and Fabric ("Data Factory").
2. ELT (load raw, transform after) is cloud-native's default; ETL (transform before load) is the classical/on-prem pattern.
3. **Linked Service = connection. Dataset = the specific data within that connection.** This pairing underlies everything.
4. ADF says **sink**, not "destination."
5. Studio tabs: **Author** (build), **Monitor** (watch), **Manage** (Linked Services, Git, triggers, IR), **Home** (wizards).
6. Copy Activity **copies**; source data is untouched.

### Cheat sheet
```
ADF           = cloud ETL/ELT + orchestration (PaaS)
Same engine as: Synapse "Pipelines" | Fabric "Data Factory"
ETL           = transform before load     ELT = load raw, transform after (ADF default)
Linked Service= connection                Dataset = specific table/file/folder
Sink          = ADF's word for destination
Studio tabs   : Author / Monitor / Manage / Home
First pipeline: Copy Activity, source dataset + sink dataset, Debug to test
```

### Flashcards
| Q | A |
|---|---|
| ADF's role inside Synapse? | Embedded as "Pipelines" |
| ADF's role inside Fabric? | Embedded as "Data Factory" |
| ELT step order? | Extract → Load → Transform |
| What connects ADF to a SQL DB? | A Linked Service |
| What identifies which table to use? | A Dataset |
| ADF's word for "destination"? | Sink |
| Where are Linked Services created? | Manage tab |
| Where are pipelines built? | Author tab |

### Quick revision (30 seconds)
ADF = managed ETL/ELT orchestration; same engine reused inside Synapse and Fabric. Cloud favors ELT — land raw, transform later. Linked Service connects to a system; Dataset picks the specific data inside it. Studio: Author to build, Monitor to watch, Manage for Linked Services/Git/triggers. First pipeline = Copy Activity with a source dataset and a sink dataset. Next: real scenarios — pulling from HTTP/API sources, and the Get Metadata + For Each + If Condition pattern for selective file processing.
