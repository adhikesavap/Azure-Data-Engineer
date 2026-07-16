# Chapter 19 — Azure Databricks Overview: Architecture, Control Plane vs. Compute Plane & Workspace Setup

> **Part V — Azure Databricks, Spark & Delta Lake**
>
> Databricks is described repeatedly across the industry (and by this course) as **the most in-demand technology in data engineering right now**. This chapter builds the foundational mental model — what Databricks actually *is* relative to Apache Spark, its **Control Plane / Compute Plane** split, and the mandatory setup path (resource group → storage account/data lake → Azure Databricks workspace) — before Unity Catalog (Chapter 20) and hands-on Spark work (subsequent chapters) build on top of it.

---

## 19.1 Concept Overview

### Definition
**Azure Databricks** is a **managed platform built on top of Apache Spark** — specifically, a *management layer* that eliminates the operational overhead of manually provisioning, configuring, and scaling Spark clusters. The company Databricks was founded by the original creators of Apache Spark, who then built a product to solve the exact operational pain of running Spark clusters themselves.

### Why it exists
Running raw Apache Spark requires manually managing a cluster of machines: provisioning nodes, configuring networking, handling scaling, patching, and orchestrating job submission. Databricks abstracts **all of it** — you request compute with a few clicks/settings, and the platform provisions, scales, and tears down the underlying virtual machines automatically.

### Real-world analogy
If Apache Spark is a powerful but unassembled engine, Databricks is the finished car: dashboard, ignition key, cruise control — the raw horsepower is identical, but you no longer hand-assemble and tune the engine yourself before every trip.

---

## 19.2 Architecture — Control Plane vs. Compute Plane ⭐⭐⭐

Every Databricks deployment splits cleanly into two architectural planes:

| Plane | What lives here | Managed by |
|---|---|---|
| **Control Plane** | The web application UI/UX, access control, cluster **configuration** screens, notebooks (the authored code/documents themselves), workspace management | Databricks (the SaaS layer you interact with in the browser) |
| **Compute Plane** (also called **Data Plane**) | The actual **clusters** — virtual machines/nodes doing the real work — plus where your **data** physically resides (your cloud storage) | Provisioned into **your** cloud subscription (a "managed resource group," in Azure's case), backed by real VMs |

```mermaid
flowchart TD
    subgraph CP["Control Plane (Databricks-managed)"]
        UI["Web UI / UX"]
        Auth["Access control"]
        NB["Notebooks"]
        ClusterConfig["Cluster configuration screens"]
    end
    subgraph DP["Compute Plane / Data Plane"]
        VM["Virtual machines (the actual cluster nodes)"]
        Storage["Cloud storage (your data lake)"]
    end
    CP -->|"provisions & orchestrates"| DP
```

> 📌 **Why this distinction is interview-relevant:** it explains *where* things physically run and *who* is responsible for them. Cluster **configuration** (what size, what runtime) happens in the Control Plane; the actual **virtual machines** that configuration provisions land inside **your Azure subscription's managed resource group** — this is why, later in this chapter, creating a cluster causes real VMs to appear inside a resource group you can browse in the Azure Portal.

---

## 19.3 Community Edition vs. Cloud-Backed Account ⭐⭐

| | Community Edition | Cloud account (Azure/AWS/GCP-backed) |
|---|---|---|
| Cost | Free | Requires a cloud subscription (Azure free tier covers learning) |
| Unity Catalog | **Not supported** | Fully supported |
| External locations / storage credentials | Not available | Fully configurable |
| Interview credibility | Limited — doesn't demonstrate real cloud-integrated experience | Demonstrates genuine, industry-relevant experience |
| Recommended for | Very first taste of the Spark API | **Serious learning and interview preparation** |

> 📌 **The course's explicit guidance:** Community Edition cannot exercise Unity Catalog, external locations, or storage credentials — precisely the skills interviewers probe for. A **free Azure account** (Chapter 1's $200/30-day credit) paired with **Azure Databricks** (Azure's first-party Databricks offering) is the recommended path, even for AWS/GCP-focused learners: **Databricks itself is cloud-agnostic** — its core functionality is identical regardless of which cloud stores the underlying data — so the skills transfer directly once learned on any one cloud.

---

## 19.4 Hands-On: Setting Up the Prerequisite Resources

**Why:** Databricks needs a resource group (the organizing folder) and a data lake (the storage substrate) before the workspace itself can be created.

### Step 1 — Resource group
Portal → search **resource group** → **+ Create** → name it (e.g., `rg-modern-databricks`) → **Review + Create**.

### Step 2 — Storage account (the data lake)
Inside that resource group → **+ Create** → **Storage account** → unique name (e.g., `storagemoderndb`) → **Standard** performance → **LRS** redundancy (cheapest, appropriate for a free-tier lab — see Chapter 2's redundancy framework) → **Advanced tab: ✅ Enable hierarchical namespace** (the same data-lake-creating checkbox from Chapter 6 — a storage account is *not* a data lake until this box is checked) → **Review + Create**.

### Step 3 — The Azure Databricks workspace resource
Inside the same resource group → **+ Create** → search **Azure Databricks** (do **not** pick "Access Connector for Azure Databricks" here — that's a separate, related resource used later for Unity Catalog storage access, Chapter 20) → **Create**:
- **Workspace name**: globally unique (e.g., `modern-adb`).
- **Pricing tier**:
  - **Standard** — cheaper, but **compromises functionality** (no Unity Catalog support at the Standard tier historically, among other limits).
  - **Premium** — full functionality; the recommended tier for serious learning.
  - **Trial Premium (14-day free DBUs)** — free access to Premium-tier capability for two weeks; a good choice if using pay-as-you-go, since it avoids consuming that account's balance for Databricks Units specifically.
- **Managed Resource Group**: **explicitly name this yourself** (e.g., `rg-modern-db-managed`) rather than accepting Databricks' auto-generated random name — a random name makes this resource group needlessly hard to locate later. This managed resource group is where the **Compute Plane's actual virtual machines and default managed storage account** will appear once you start creating clusters — treat it as **Databricks' own territory: never manually modify resources inside it.**
- **Review + Create.**

**Expected result:** two resources in your primary resource group (storage account, Databricks workspace) plus a Databricks-managed second resource group holding infrastructure you should never touch directly.

**Common mistakes**
- Selecting the **Standard** pricing tier when Unity Catalog or other premium capabilities will be needed later — requires recreating the workspace.
- Accepting a random auto-generated name for the managed resource group, making it hard to locate/recognize later.
- Manually editing resources inside the managed resource group — this is explicitly Databricks' territory and can break the workspace.

---

## 19.5 Touring the Databricks Workspace UI

Launch the workspace (**Go to resource → Launch Workspace**). Key navigation areas:

| Area | Purpose |
|---|---|
| **Workspace** | Organize notebooks into folders, separate from one another |
| **Recents** | Recently touched notebooks, clusters, queries |
| **Catalog** | **This chapter's/Chapter 20's core topic** — the data catalog: schemas, tables, views, columns, all governed metadata |
| **Workflows** | Build pipelines / orchestrate notebooks as scheduled jobs (Databricks' answer to ADF-style orchestration, scoped to Databricks-native work) |
| **Compute** | Where you configure (not literally hand-build) **clusters** — Databricks provisions the actual machines behind your configuration |
| **SQL** | A SQL-editor/dashboard experience purpose-built for **data analysts** — familiar MySQL/PostgreSQL/T-SQL-like querying UI over your tables, plus dashboard-building |
| **Data Engineering** | Job runs, data ingestion connectors (a growing library of external-source connectors), **Delta Live Tables** (a distinct, deeper topic — a declarative pipeline framework, explicitly deferred to a dedicated future treatment; conceptually a *kind of workflow*, easy to confuse with plain Workflows) |
| **Machine Learning** | Data-scientist-facing tooling for building/training ML models |
| **Marketplace** | Databricks' own marketplace of externally provided resources/connectors |
| **Partner Connect** | One-click integration into **Power BI, Tableau**, and other BI tools — clicking a partner here can auto-configure a ready-to-use desktop application connection, no manual connector setup required |

> 💡 **Delta Live Tables vs. Workflows — a distinction worth flagging even though this course defers deep coverage:** Workflows orchestrate arbitrary notebooks/jobs on a schedule or trigger; **Delta Live Tables (DLT)** is a **declarative** framework specifically for building and maintaining Delta Lake pipelines (you declare *what* the pipeline should produce; DLT manages *how*, including dependency resolution and data quality expectations). They solve overlapping but distinct problems — don't conflate them in an interview answer.

---

## 19.6 Real Project Examples

| Industry | Databricks workspace usage pattern |
|---|---|
| **Healthcare** | Premium-tier workspace with Unity Catalog mandatory for HIPAA-aligned governance (row/column-level access control over patient data — Chapter 20). |
| **Banking** | Multiple workspaces (Dev/QA/Prod) each connected to one shared Unity Metastore for consistent governance across environments (Chapter 20's architecture). |
| **Retail** | SQL persona used heavily by BI/analyst teams for ad hoc querying and dashboard-building directly against curated Delta tables. |
| **Manufacturing** | Data Engineering persona (Workflows + ingestion connectors) driving nightly sensor-data pipelines; Machine Learning persona for predictive-maintenance model development on the same governed data. |

---

## 19.7 Interview Preparation

### Beginner
**Q1. What is Azure Databricks? ⭐⭐⭐**
A managed platform layer on top of Apache Spark that eliminates manual cluster provisioning/management, offered as Azure's first-party integrated Spark service.

**Q2. Explain Control Plane vs. Compute Plane. ⭐⭐⭐**
Control Plane: the Databricks-managed UI, access control, notebooks, and cluster configuration screens. Compute Plane (Data Plane): the actual provisioned virtual machines and the cloud storage holding your data — provisioned into your own cloud subscription.

**Q3. Community Edition vs. a cloud-backed account — key differences?**
Community Edition is free but lacks Unity Catalog, external locations, and storage credentials — the very capabilities interviews and real projects require; a cloud-backed account (even on Azure's free tier) supports the full feature set.

### Intermediate
**Q4. Why does creating a Databricks workspace also create a second, separate "managed" resource group?**
That managed resource group is where the Compute Plane's actual infrastructure (VMs when clusters run, a default managed storage account) lives — kept separate and explicitly "hands-off" because it's fully controlled by Databricks itself, not meant for manual administration.

**Q5. Standard vs. Premium vs. Trial Premium pricing tiers — practical guidance?**
Standard is cheaper but functionally limited (notably lacking full Unity Catalog support); Premium unlocks full functionality; Trial Premium offers 14 days of free Premium-tier DBUs — a good free option for focused learning without consuming a pay-as-you-go account's general credit.

**Q6. Is Databricks tied to a specific cloud provider?**
No — Databricks' core Spark-based functionality is cloud-agnostic; it integrates with Azure, AWS, or GCP as the underlying storage/infrastructure provider, and skills transfer directly across all three.

### Senior / Architecture
**Q7. Why would an organization deliberately name its Databricks-managed resource group rather than accept the auto-generated default?**
Operational clarity at scale — with many workspaces across an organization, auto-generated random names make it far harder for platform/infra teams to identify which managed resource group belongs to which workspace during troubleshooting, cost allocation, or auditing.

**Q8. When would Delta Live Tables be preferred over standard Workflows for a new pipeline?**
When the requirement is a declarative, dependency-aware pipeline with built-in data-quality expectations and automatic incremental processing — DLT manages the underlying execution graph and quality enforcement; Workflows are better suited to orchestrating discrete, already-written notebooks/jobs on a schedule without that declarative pipeline abstraction.

### Scenario / Tricky
**Q9. "Our team's Databricks workspace was accidentally created on the Standard tier, and now we need Unity Catalog."** Standard tier historically lacks full Unity Catalog support — the practical fix is provisioning a new Premium (or Trial Premium) workspace and migrating configuration/catalogs, since tier is typically not upgradable in place for this capability (verify current Azure documentation, as tier capabilities evolve).
**Q10. "Someone on the team manually deleted a resource inside the Databricks-managed resource group and broke the workspace."** This is exactly the risk of treating the managed resource group as ordinary infrastructure — it must be treated as fully Databricks-owned; recovery typically requires recreating the affected managed resource or, in severe cases, the workspace itself.

---

## 19.8 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| Storage account name rejected | Not globally unique | Add a distinctive suffix |
| Data lake features unavailable after storage account creation | Hierarchical namespace not enabled | Must be set at creation time; recreate if missed |
| Unity Catalog features unavailable in the workspace | Standard pricing tier selected | Recreate the workspace on Premium or Trial Premium |
| Can't locate the managed resource group later | Accepted the auto-generated random name | Always explicitly name it at workspace creation |
| Workspace malfunctions after manual changes to its managed resource group | Treated Databricks-owned infrastructure as ordinary, editable resources | Never modify resources inside the managed resource group directly |

---

## 19.9 Best Practices

- **Always explicitly name the managed resource group** at workspace creation time.
- **Choose Premium or Trial Premium** for any learning or project work involving Unity Catalog — Standard tier will block core governance features.
- **Never manually modify resources inside the Databricks-managed resource group** — treat it as fully owned and managed by the platform.
- **Use a cloud-backed account (not Community Edition) for any interview-relevant learning** — Unity Catalog, external locations, and storage credentials are core, expected knowledge.
- **Enable hierarchical namespace at storage account creation** — this cannot be easily added after the fact.

---

## 19.10 Revision Notes

### Key takeaways
1. Databricks = a managed layer over Apache Spark, eliminating manual cluster administration.
2. Architecture splits into **Control Plane** (UI, config, notebooks, access control — Databricks-managed) and **Compute Plane/Data Plane** (actual VMs and data storage — provisioned into your subscription).
3. **Community Edition lacks Unity Catalog**, external locations, and storage credentials — use a cloud-backed account for real learning.
4. Databricks is **cloud-agnostic** — skills transfer across Azure/AWS/GCP.
5. Workspace creation needs: resource group → storage account (with hierarchical namespace) → Azure Databricks workspace (Premium/Trial Premium, explicitly-named managed resource group).
6. The **managed resource group is Databricks' territory** — never edit it manually.

### Cheat sheet
```
Databricks           = managed layer over Apache Spark
Control Plane         : UI, access control, notebooks, cluster CONFIG (Databricks-managed)
Compute/Data Plane    : actual VMs + your data storage (in YOUR subscription)
Community Edition     : free, but NO Unity Catalog / external locations / storage credentials
Cloud account         : required for real Unity Catalog work; cloud-agnostic skillset
Setup order           : Resource group -> Storage account (+hierarchical namespace)
                        -> Azure Databricks workspace (Premium/Trial Premium, name the managed RG)
Managed RG            : Databricks-owned — never touch manually
```

### Flashcards
| Q | A |
|---|---|
| Two Databricks architecture planes? | Control Plane, Compute Plane (Data Plane) |
| Which plane holds the actual VMs? | Compute Plane / Data Plane |
| Does Community Edition support Unity Catalog? | No |
| Is Databricks tied to one cloud provider? | No — cloud-agnostic |
| What must be enabled on the storage account for a data lake? | Hierarchical namespace |
| Pricing tier needed for full Unity Catalog support? | Premium (or Trial Premium) |
| Should you manually edit the managed resource group? | Never |

### Quick revision (30 seconds)
Databricks is a managed layer over Apache Spark, splitting into a Databricks-managed Control Plane (UI, config, notebooks) and a Compute Plane living in your own subscription (actual VMs, your data). Community Edition lacks Unity Catalog/external locations/storage credentials — use a real cloud account, on any provider (Databricks is cloud-agnostic). Setup: resource group → storage account (hierarchical namespace enabled) → Azure Databricks workspace on Premium/Trial Premium, with an explicitly-named managed resource group you never touch directly. Next: Unity Catalog in full depth — metastores, catalogs, managed vs. external tables, and the Access Connector that ties it all together.
