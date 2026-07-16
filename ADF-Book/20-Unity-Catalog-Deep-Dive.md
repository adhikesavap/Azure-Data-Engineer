# Chapter 20 — Unity Catalog: Metastores, the Object Model, Access Connectors & Managed vs. External Tables

> **Part V — Azure Databricks, Spark & Delta Lake**
>
> **Unity Catalog** is described as *the* major architectural shift in modern Databricks and is treated by the course as this section's centerpiece. This chapter demystifies it fully: what problem it solves relative to the legacy Hive metastore, its object hierarchy (Metastore → Catalog → Schema → Table/View/Volume/Function), and the concrete, occasionally fiddly setup path — an **Access Connector**, a dedicated storage container, and finally attaching a workspace to a metastore — that makes it all work.

---

## 20.1 Concept Overview

### Definition
**Unity Catalog** is a **unified data governance solution** for all data roles (data engineers, analysts, scientists) across an **entire organization's Databricks workspaces** — covering **lineage, auditing, data discovery, access control, and a shared catalog of data assets**, all centralized under one **metastore**.

### Why it exists — the problem before Unity Catalog
**Before Unity Catalog**, each Databricks workspace had its own **Hive metastore** (a legacy metadata store), managed **completely independently**. Two workspaces meant two separate, disconnected metadata stores — no shared catalog, no cross-workspace lineage, no unified access-control model, no single place to audit "who accessed what, from where." Every workspace was its own island.

### The Unity Catalog fix
With Unity Catalog, **one Unity Metastore serves many Databricks workspaces simultaneously** — all metadata, lineage, and access policies live under "one hood." Any workspace attached to that metastore can see (subject to permissions) the same catalogs, schemas, and tables as any other attached workspace. This is the literal meaning of "**define once, use everywhere**" — a credential, an external location, or a catalog defined once is usable across every attached workspace, not redefined per-workspace.

### Real-world analogy
The pre-Unity-Catalog world is like every department in a company keeping its own private, paper filing cabinet with no shared index — finding "who has access to the HR data" required physically checking each cabinet separately. Unity Catalog is a single, centralized digital records system: one index, one access-control policy engine, visible (with appropriate permissions) from any department's desk.

---

## 20.2 The Unity Catalog Object Model — Memorize This Hierarchy ⭐⭐⭐

```mermaid
flowchart TD
    MS["Metastore<br/>(one per Azure region)"]
    MS --> C1["Catalog 1<br/>(e.g., per-project or per-team)"]
    MS --> C2["Catalog 2"]
    C1 --> S1["Schema (= Database)<br/>same terminology, interchangeable"]
    S1 --> T1["Table"]
    S1 --> V1["View"]
    S1 --> Vol1["Volume<br/>(unstructured/semi-structured files)"]
    S1 --> F1["Function<br/>(e.g., ML/data-science registered functions)"]
```

| Level | What it is | Key facts |
|---|---|---|
| **Metastore** | The top-level container for all metadata, governance, and lineage | **Exactly one Unity Metastore per Azure region** — you cannot create two in the same region; one metastore can serve **multiple workspaces** |
| **Catalog** | A logical grouping of schemas — e.g., one per project, per team, per environment | Unity Catalog allows **multiple catalogs** (a major upgrade from the legacy single-catalog-per-workspace limitation) |
| **Schema** (= **Database**) | A container for tables/views/volumes/functions — the two terms are used interchangeably, same underlying concept | Familiar from any SQL background (SQL Server calls it "schema," MySQL calls it "database") |
| **Table / View** | Standard structured data objects | Can be **Managed** or **External** (§20.5) |
| **Volume** | A **new** Unity Catalog object type for **unstructured/semi-structured, non-tabular data** in cloud storage | Can be **Managed** or **External**, mirroring the table distinction |
| **Function** | Registered functions, often ML/data-science-oriented | Not deeply covered in this course; relevant primarily to ML personas |

> 📌 **Interview-ready one-liner:** *"One metastore per region, many catalogs per metastore, many schemas per catalog, many tables/views/volumes/functions per schema — and any workspace attached to that metastore can see all of it, subject to permissions."*

---

## 20.3 Creating the Unity Metastore — Full Setup Walkthrough

### Step 1 — Reach the account-level admin console
Unity Metastore configuration lives at the **Databricks account level**, not inside a single workspace. Access it via:
- In-workspace: click your username → **Manage account** (may not appear for all accounts), **or**
- Directly: navigate to **`accounts.azuredatabricks.net`** and sign in with the email associated with your Microsoft Entra ID user account (found via Entra ID → Manage → Users, in the Azure Portal).

> 💡 **A shortcut worth knowing:** newer Databricks workspaces are sometimes **automatically pre-connected** to a default Unity Catalog metastore at creation time — check the **Catalog** tab first; if you already see a non-"hive_metastore" catalog available, Unity Catalog may already be active without any of the manual steps below. This chapter's manual walkthrough remains valuable because **understanding the mechanics** (and being able to create your *own* metastore with a chosen storage location) is the actual interview-relevant skill.

### Step 2 — Understand the storage dependency *before* creating the metastore
A Unity Metastore needs a **default storage location** — a dedicated container in a Data Lake — where **managed tables with no explicit location** will physically store their data. This is **optional** per Databricks' own UI wording, but the course strongly recommends **always attaching a storage location**, because it lets you create catalogs/schemas immediately without having to specify a location for every single object.

### Step 3 — Prepare two containers in the storage account
In the storage account created in Chapter 19:
1. **`metastore-root`** — dedicated exclusively to the metastore's own managed-table storage. In a real production setup, an entire storage account (not just one container) is often dedicated to this purpose; for a lab, one container is sufficient.
2. **`my-container`** (or any name) — a **separate** container that *you* will manage directly, used later to demonstrate **external tables** (§20.5) that are deliberately *not* under the metastore's automatic management.

### Step 4 — Create an Access Connector for Azure Databricks
This is a **distinct Azure resource type** (search "Access Connector for Azure Databricks" in the Marketplace — easy to confuse with the "Azure Databricks" resource itself) whose sole purpose is providing a **secure identity** the metastore can use to read/write the Data Lake:
1. Create it in the same resource group; give it a clear name.
2. Once deployed, go to the **storage account → Access Control (IAM) → Add role assignment**.
3. Assign the role **Storage Blob Data Contributor** to the Access Connector's **managed identity**. (If this role doesn't immediately appear in the picker, **refresh** — a known, occasionally-reported UI quirk. Assigning **Owner** as a fallback works but is broader than necessary; Storage Blob Data Contributor is the correct, least-privilege role.)
4. **Wait 2–3 minutes** for the role assignment to propagate before proceeding — attempting the next step immediately can produce misleading "can't access this path with the credential provided" errors that are actually just **propagation delay**, not a real configuration mistake.

```mermaid
flowchart LR
    AC["Access Connector for Azure Databricks<br/>(a managed identity)"] -->|"Storage Blob Data Contributor role"| SA["Storage Account / Data Lake<br/>(metastore-root container)"]
    MS["Unity Metastore"] -->|"uses this connector's identity to read/write"| AC
```

### Step 5 — Create the metastore itself
In the account console → **Catalog → Create metastore**:
- **Name**: e.g., `modern-metastore`.
- **Region**: pick one — remember, **one metastore per region**.
- **Storage path**: syntax `<container>@<storageaccountname>.dfs.core.windows.net/<optional-subfolder>/` — e.g., `metastore-root@storagemoderndb.dfs.core.windows.net/metadirectory/`.
  > ⚠️ **A genuine, instructive live error:** a bare container path *without a trailing directory* was rejected — **"Metastore requires a directory path"** — the fix was creating an actual subfolder (e.g., `metadirectory`) inside the container and including it in the path with a trailing slash. **Lesson:** the metastore storage path must resolve to a real *directory*, not merely a container root.
- **Access Connector ID**: paste the Access Connector resource's **Resource ID** (found on its Azure Portal overview page).
- **Create.**

### Step 6 — Attach a workspace to the metastore
Still in the account console, on the metastore's assignment screen: select your Databricks workspace → **Assign** → **Enable**. Confirmation: *"Congratulations, you have assigned…"* — the workspace's **Catalog** tab now shows the **new Unity-governed catalog structure** instead of (or alongside) the legacy `hive_metastore`.

> 📌 **Recognizing the legacy catalog:** a catalog literally named **`hive_metastore`** in the Catalog tab is the tell-tale sign of the **pre-Unity-Catalog** state — it is a genuine catalog object, just backed by the old Hive metastore rather than Unity's; you cannot create *additional* catalogs until a real Unity Metastore is attached.

---

## 20.4 The First Cluster — Now Unity-Catalog-Aware

Once the workspace is attached to a metastore, creating **Compute** (Chapter 21 covers this fully) automatically defaults its **Access Mode/runtime** to a **Unity Catalog-enabled** configuration — a direct, visible confirmation the attachment worked.

- **Cluster mode**: **Single Node** is sufficient and cost-appropriate for learning-scale data (no need for multi-node clusters when data volume is small).
- **Node type**: a standard, modestly-sized VM (e.g., `Standard_DS3_v2`) is adequate.
- **Termination**: set **auto-termination after ~20 minutes of inactivity** — a critical cost-control habit; an idle cluster left running indefinitely bills continuously.

Once created, the cluster's underlying **virtual machine(s)** become visible inside the **Databricks-managed resource group** (Chapter 19) — direct, tangible proof that "Compute" configured in the Control Plane provisions real infrastructure in the Compute Plane.

---

## 20.5 Managed Tables vs. External Tables ⭐⭐⭐

This distinction governs **where data physically lives** and **what happens on `DROP TABLE`** — one of the most consistently asked Databricks interview topics.

| | **Managed Table** | **External Table** |
<br>
| Data storage location | **Automatically** placed in the metastore's default storage location (or the catalog/schema's configured default) — you don't specify a path | **Explicitly specified by you** — any location you choose, including outside the metastore's default storage |
| Metadata ownership | Metastore | Metastore (metadata is always tracked centrally either way) |
| Data lifecycle ownership | **The metastore owns the data** | **You own the data** |
| Effect of `DROP TABLE` | **Deletes both the metadata AND the underlying data files** — because the metastore considers the data fully its own responsibility | **Deletes only the metadata** — the underlying data files remain untouched, because the metastore never owned that data to begin with |

```mermaid
flowchart TD
    subgraph Managed["Managed Table"]
        M1["CREATE TABLE (no location specified)"] --> M2["Data written to metastore's default storage"]
        M3["DROP TABLE"] --> M4["Metadata deleted AND data files deleted"]
    end
    subgraph External["External Table"]
        E1["CREATE TABLE ... LOCATION 'abfss://...'"] --> E2["Data written to YOUR specified location"]
        E3["DROP TABLE"] --> E4["Metadata deleted; data files REMAIN"]
    end
```

> 📌 **Why this matters practically:** accidentally dropping a **managed** table you assumed was "just metadata" can **permanently destroy the underlying data** — a genuinely dangerous mistake if the distinction isn't internalized. Conversely, relying on an **external** table's `DROP TABLE` to actually clean up storage will silently leave orphaned files behind, accumulating storage cost over time if not separately managed.

**This chapter's setup deliberately created two containers reflecting this exact distinction:** `metastore-root` (where **managed** tables' data lands automatically) and a separate, self-managed container (where **external** tables would point, under your explicit control) — a concrete, hands-on illustration rather than an abstract rule.

---

## 20.6 Real Project Examples

| Industry | Unity Catalog usage |
|---|---|
| **Healthcare** | One metastore per region governs Dev/QA/Prod workspaces; strict catalog-level access control ensures only authorized roles can query patient-data schemas; full audit/lineage trail supports compliance reviews. |
| **Banking** | Separate catalogs per business line (retail banking, markets, risk) under one shared metastore, enabling centralized governance while preserving line-of-business data isolation. |
| **Retail** | External tables point at a long-term, independently-lifecycle-managed data lake zone for historical sales archives, ensuring `DROP TABLE` during schema cleanup never risks deleting years of historical data. |
| **Manufacturing** | Managed tables for derived/curated analytics tables (safe to fully own lifecycle); external tables for raw sensor archives that other systems (beyond Databricks) also need to read directly from the lake. |

---

## 20.7 Interview Preparation

### Beginner
**Q1. What is Unity Catalog? ⭐⭐⭐**
A unified data governance solution centralizing metadata, lineage, auditing, and access control across all Databricks workspaces attached to one shared metastore.

**Q2. What was the situation before Unity Catalog? ⭐⭐**
Each workspace had its own independent Hive metastore — no shared catalog, no cross-workspace lineage, no unified access control; every workspace managed metadata in isolation.

**Q3. State the Unity Catalog object hierarchy. ⭐⭐⭐**
Metastore → Catalog → Schema (= Database) → Table / View / Volume / Function.

### Intermediate
**Q4. Managed vs. External table — what's the key difference, and why does it matter? ⭐⭐⭐**
Managed: metastore controls storage location and owns the data lifecycle — `DROP TABLE` deletes data too. External: you specify the storage location and own the data lifecycle — `DROP TABLE` deletes only metadata, data persists. It matters because assuming the wrong type before a DROP can either destroy needed data or leave orphaned storage.

**Q5. How many Unity Metastores can exist in one Azure region? ⭐⭐**
Exactly one per region; one metastore can serve multiple workspaces.

**Q6. What is a Volume in Unity Catalog?**
A newer object type for registering unstructured/semi-structured, non-tabular data (files) in cloud storage under catalog/schema governance — can be Managed or External, mirroring tables.

**Q7. What is the Access Connector for Azure Databricks, and why is it needed?**
A dedicated Azure resource providing a managed identity the Unity Metastore uses to securely read/write the Data Lake — granted the Storage Blob Data Contributor role on the target storage account.

### Senior / Architecture
**Q8. Design a Unity Catalog governance structure for an organization running Dev, QA, and Prod Databricks workspaces across two regions.**
One metastore per region (mandatory constraint); attach all Dev/QA/Prod workspaces within a region to that region's metastore for unified governance; use catalogs to separate environments or business lines, with role-based access control scoped at the catalog/schema level per environment's sensitivity.

**Q9. Why might an organization deliberately use external tables for raw/archival data even though managed tables are simpler to set up?**
External tables decouple the data's lifecycle from any single Databricks table definition — critical when other systems/tools also need direct access to the same files, when data must survive table redefinition/schema changes, or when regulatory retention requirements mean data must never be at risk of accidental deletion via a table-level DROP.

### Scenario / Tricky
**Q10. "We tried creating the metastore and got 'couldn't access it with the credential provided,' even though the role assignment looks correct."** Almost always a **propagation delay** — Azure RBAC role assignments can take a few minutes to take effect; wait 2–3 minutes and retry before assuming misconfiguration.
**Q11. "A junior engineer ran `DROP TABLE` on what they thought was just a metadata reference, and now production data is gone."** That table was very likely a **Managed** table — the classic managed-table danger; recovery depends on Delta Lake's time-travel/versioning (if the underlying storage still retains prior versions) or a separate backup, since managed-table drops delete the actual data files.

---

## 20.8 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| "Metastore requires a directory path" | Storage path pointed at a bare container root, not a directory | Create a subfolder and include it (with trailing slash) in the storage path |
| "Couldn't access it with the credential provided" | Role assignment not yet propagated | Wait 2–3 minutes and retry |
| Storage Blob Data Contributor role missing from the picker | UI/caching quirk | Refresh the role-assignment page |
| Can't create additional catalogs | Workspace still on legacy `hive_metastore`, no Unity Metastore attached | Complete the metastore creation and workspace-assignment steps |
| Accidentally destroyed data on a routine cleanup DROP | Table was Managed, not External, and its lifecycle-deletion behavior wasn't accounted for | Know the table type before dropping; use External tables for data whose lifecycle must be independent |

---

## 20.9 Best Practices

- **Always attach a default storage location to the metastore** — avoids having to specify a location for every catalog/schema individually.
- **Use the least-privilege role (Storage Blob Data Contributor)** for the Access Connector, not a broad Owner assignment, unless genuinely necessary.
- **Wait for role-assignment propagation** before troubleshooting what looks like a credential error.
- **Deliberately choose Managed vs. External per table** based on whether the metastore *should* own that data's full lifecycle — don't default to one or the other without considering the DROP-TABLE implications.
- **Name the Access Connector and metastore clearly**, matching your project/organization naming conventions, for long-term discoverability.

---

## 20.10 Revision Notes

### Key takeaways
1. Unity Catalog centralizes metadata, lineage, and access control across many workspaces under **one metastore per region** — replacing the old, per-workspace, isolated Hive metastore model.
2. Object hierarchy: **Metastore → Catalog → Schema (=Database) → Table/View/Volume/Function.**
3. Setup requires an **Access Connector** (managed identity, Storage Blob Data Contributor role) linking the metastore to a Data Lake storage path that must resolve to a real **directory**.
4. **Managed tables**: metastore owns storage location and data lifecycle — `DROP TABLE` deletes data too. **External tables**: you own the location and lifecycle — `DROP TABLE` deletes only metadata.
5. A catalog literally named `hive_metastore` signals the legacy, pre-Unity-Catalog state.

### Cheat sheet
```
Hierarchy         : Metastore (1/region) -> Catalog -> Schema/Database -> Table/View/Volume/Function
Setup order       : Access Connector -> assign Storage Blob Data Contributor -> wait ~2-3 min
                     -> Create Metastore (storage path = container@account.dfs.core.windows.net/dir/)
                     -> Assign metastore to workspace -> Enable
Managed table     : metastore-owned location & lifecycle; DROP deletes metadata + data
External table    : you specify location; DROP deletes metadata ONLY, data persists
Legacy tell       : catalog literally named "hive_metastore" = no Unity Catalog attached yet
Volume            : new object type for unstructured/semi-structured files (managed or external)
```

### Flashcards
| Q | A |
|---|---|
| Metastores allowed per Azure region? | Exactly one |
| Object between Metastore and Schema? | Catalog |
| What deletes data on DROP TABLE — managed or external? | Managed (external only deletes metadata) |
| Role assigned to the Access Connector? | Storage Blob Data Contributor |
| What's the tell-tale sign of no Unity Catalog attached? | A catalog literally named `hive_metastore` |
| New Unity Catalog object type for files? | Volume |
| Common cause of a misleading "credential" error post-role-assignment? | RBAC propagation delay (wait a few minutes) |

### Quick revision (30 seconds)
Unity Catalog replaces per-workspace, isolated Hive metastores with **one shared metastore per region** governing many workspaces: Metastore → Catalog → Schema/Database → Table/View/Volume/Function. Setup: create an **Access Connector** (managed identity) granted **Storage Blob Data Contributor** on your storage account, wait for propagation, then create the metastore pointing at a real directory path, and finally assign/enable it on your workspace. **Managed tables** let the metastore own storage and lifecycle (DROP deletes data too); **External tables** keep you in control of location and lifecycle (DROP deletes only metadata) — know which is which before you drop anything. A catalog named `hive_metastore` means Unity Catalog isn't attached yet. Next: hands-on PySpark — DataFrames, transformations, and reading/writing across formats inside a Databricks notebook.
