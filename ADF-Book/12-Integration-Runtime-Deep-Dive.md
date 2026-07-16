# Chapter 12 — Integration Runtime: Architecture, Types & On-Premises File Migration

> **Part III — Azure Data Factory: Real Project & Advanced Patterns**
>
> Starting here, the book shifts into the course's dedicated **end-to-end ADF masterclass project** — deliberately scoped to use *only* Azure Data Factory (no Databricks/Synapse yet), so every advanced ADF capability gets full attention: **Integration Runtime**, medallion architecture, modern incremental-load patterns (without legacy watermark tables), production alerting via Logic Apps, and Git/Azure DevOps. This chapter covers **Integration Runtime (IR)** — the compute layer underneath every single activity you've built so far — and walks through the trickiest real-world setup in the whole course: migrating files from an **on-premises machine** into Azure using a **Self-Hosted Integration Runtime**.

---

## 12.1 Concept Overview

### Definition
**Integration Runtime (IR)** is the **compute infrastructure** Azure Data Factory uses to actually execute your activities — move data, run Data Flows, dispatch external compute (e.g., trigger a Databricks job). Every pipeline activity runs *on* some IR; you've been using one implicitly since Chapter 7 without naming it.

### Why it exists
ADF itself is a **control-plane** service — it orchestrates, but the actual data movement/transformation compute has to live *somewhere*, with network reachability to both source and destination. IR is Azure's abstraction for "where and how that compute actually runs," and it comes in flavors depending on **where the data lives**.

### Real-world analogy
If ADF is the air-traffic control tower planning routes, Integration Runtime is the actual aircraft fleet flying the routes. Different routes need different aircraft: routes entirely within controlled airspace (Azure-to-Azure) use standard aircraft Azure already owns and maintains; routes into "restricted airspace" behind a corporate firewall need a aircraft *you* provide and register with the tower.

---

## 12.2 The Three Integration Runtime Types ⭐⭐⭐

| Type | Who manages the compute | Where it runs | Use case |
|---|---|---|---|
| **Azure Integration Runtime (Auto-Resolve)** | **Microsoft** | Azure's managed infrastructure, public network | Default IR, auto-created with every ADF instance; handles Azure-to-Azure movement and Data Flow execution; always running |
| **Self-Hosted Integration Runtime (SHIR)** | **You** | A machine **you** own — on-prem server, VM, laptop — running the downloadable IR agent | Reaching data behind a private network / firewall: on-prem SQL Server, on-prem file shares, local drives, hosted/network drives — anything Azure's public network cannot directly touch |
| **Azure-SSIS Integration Runtime** | Microsoft (provisioned per your spec) | Dedicated Azure VMs sized for SSIS execution | **Lift-and-shift of legacy SSIS packages** (SQL Server Integration Services, the on-prem ETL tool that predates ADF) into Azure without rewriting them |

```mermaid
flowchart TD
    Q{"Where does the data live,<br/>relative to Azure's public network?"}
    Q -->|"Already in Azure<br/>(SQL DB, Data Lake, Cosmos...)"| Auto["Azure IR (Auto-Resolve)<br/>Microsoft-managed"]
    Q -->|"Behind a firewall / on-prem /<br/>private network / local drive"| SHIR["Self-Hosted IR<br/>you install + manage the agent"]
    Q -->|"Legacy SSIS packages<br/>need lift-and-shift"| SSIS["Azure-SSIS IR<br/>Microsoft-provisioned VMs"]
```

> 📌 **Interview framing:** IR selection isn't a preference — it's dictated entirely by **network reachability**. If Azure's managed network can reach the source/sink directly, use Auto-Resolve. The moment a firewall, private network, or "this only exists on a machine in our building" enters the picture, Self-Hosted IR becomes mandatory — there is no way around it.

---

## 12.3 Why On-Prem File Migration Matters More Than Ever

The course makes a deliberate, current-industry point: on-prem **SQL Server** migration is largely a *solved, legacy* problem — most organizations completed those migrations years ago and have stable pipelines running. The **emerging** demand is migrating **on-prem files** (not databases): finance/accounting teams keep invoices, contracts, and unstructured documents on restricted local/network drives for compliance reasons, but increasingly need that data in the cloud for **AI, data lakehouse, and analytics use cases**. Learning Self-Hosted IR for **file systems** (not just databases) is explicitly framed as the more valuable, less-documented skill.

---

## 12.4 Deep Technical Explanation — How Self-Hosted IR Works

### The registration handshake
1. In ADF Studio → **Manage → Integration runtimes → + New** → **Azure, Self-Hosted** → **Self-Hosted** → name it → **Create**.
2. ADF generates **authentication keys** (two are shown — either works; treat them like secrets).
3. Download the **Self-Hosted Integration Runtime** installer application to the machine that can actually see your data (your laptop, an on-prem server, a VM with a mapped network drive — "it does not care *where* your data is, it cares which machine the IR agent is registered on").
4. Install the application, then paste one of the **authentication keys** into it to **register** the agent with your specific ADF instance.
5. Once registered, the agent shows **Running** in both the local Configuration Manager app and back in ADF Studio's Integration Runtime list.

```mermaid
sequenceDiagram
    participant ADF as ADF Studio (Manage tab)
    participant Key as Authentication Key
    participant Agent as Self-Hosted IR Agent (installed locally)
    participant Data as On-prem file/drive
    ADF->>Key: Generate key when SHIR is created
    Key->>Agent: Paste key during agent installation
    Agent->>ADF: Registers itself using the key
    ADF-->>Agent: Confirms link (status: Running)
    Agent->>Data: Reads/writes local files using YOUR machine's compute & network access
    Agent-->>ADF: Returns results over the registered connection
```

### The critical consequence: whose compute, whose responsibility
Once registered, **the Self-Hosted IR uses your machine's own compute and network resources** to perform the activity — it is explicitly **no longer managed by Azure/Microsoft**. If your laptop sleeps, loses network, or is shut down, any pipeline depending on that SHIR **fails** — this is a genuine operational consideration for production deployments (in real organizations, SHIR agents run on dedicated, always-on on-prem servers or VMs, never a random laptop).

---

## 12.5 Hands-On: Linking to an On-Prem File System — The Trickiest Setup in ADF

This is presented as **the single hardest, least-documented setup** in the entire course — worth understanding in full because it recurs in real jobs whenever "just point ADF at our file share" turns out to be non-trivial.

### Step 1 — Create the File System Linked Service
Manage → **Linked services → + New** → search **File System** (not "Azure File Storage" — that's a different, Azure-native service) → **Continue**.

### Step 2 — Configure the connection
| Field | What to provide |
|---|---|
| **Name** | e.g., `LS_OnPrem_File` |
| **Connect via integration runtime** | **Self-Hosted** (the one registered in §12.4) |
| **Host** | The folder path. On the *same machine* as the SHIR agent, this can be a local path (conceptually like `localhost` for a web app — the IR auto-detects it's local). In a **corporate environment**, this is a **UNC path** — `\\<server-name>\<shared-folder>\<folder>` — supplied by the networking team, since a data engineer isn't expected to independently know which physical server hosts a given share |
| **Username / Password** | **The critical gotcha** (below) |

### Step 3 — The username/password gotcha ⭐⭐⭐
This single step reportedly costs the course author **10–15 hours** of troubleshooting the first time, due to a lack of official documentation. The rule:

- **If your Windows machine logs in via a Microsoft account** (a PIN, not a typed password, is the tell): the Linked Service's username/password fields need your **Microsoft account email and Microsoft account password** — *not* your PIN, not any "computer password."
- **If your Windows machine logs in via a local account** (a typed password is the tell): the username/password fields need your **local Windows username and password**. Find the exact username via Command Prompt: `echo %username%`. If that alone doesn't authenticate, try `whoami` to get the full `MACHINENAME\username` form instead — backslash-escaping issues are common here.
- **How to check which login mode you're on:** Settings → Accounts → **Your info** (View profile) — if it offers *"Sign in with a Microsoft account instead,"* you are currently on a **local account**; if it shows the reverse, you're already on a **Microsoft account**.
- **Recommendation:** for any real (non-throwaway-lab) setup, use a Microsoft-account-based login — it's the modern, more consistent, better-documented path, and avoids the backslash/escaping edge cases of local accounts entirely.
- **Permissions check (rare but real):** right-click the target folder → **Properties → Security** → confirm your account has read/write access before assuming a credentials error is actually a *permissions* error — they produce similar failures but need different fixes.

> ⚠️ **Why this matters beyond the lab:** this exact confusion — "which password does ADF actually want?" — is one of the most common real-world blockers reported by data engineers setting up on-prem file connectivity for the first time, precisely because Microsoft's own documentation under-covers it. Knowing the Microsoft-account-vs-local-account distinction cold is a genuine differentiator.

### Step 4 — Test and use
Once credentials resolve correctly, **Test connection** should succeed; you can then browse the on-prem folder from within a Dataset exactly as you would a Data Lake folder, and use it as a Copy Activity source like any other.

---

## 12.6 Real Project Examples

| Industry | Integration Runtime usage |
|---|---|
| **Healthcare** | Self-Hosted IR reaching an on-prem file share of scanned patient intake forms, feeding an OCR/AI pipeline in the cloud — exactly the "finance/compliance drive that must stay local but feed cloud AI" pattern. |
| **Banking** | Self-Hosted IR against on-prem SQL Server core banking systems still mid-migration; Azure IR for everything already lifted to Azure SQL/Synapse. |
| **Retail** | Self-Hosted IR pulling nightly POS export files from in-store servers with no direct internet-facing endpoint, routed through a registered on-prem agent. |
| **Manufacturing** | Azure-SSIS IR lifting decades-old SSIS ETL packages that fed the plant's legacy reporting warehouse, avoiding a costly full rewrite while still running in Azure. |

---

## 12.7 Interview Preparation

### Beginner
**Q1. What is Integration Runtime? ⭐⭐⭐**
The compute infrastructure ADF uses to execute activities — move data, run Data Flows, dispatch to external compute — existing in three types based on where the data/target actually lives.

**Q2. Name the three IR types. ⭐⭐⭐**
Azure Integration Runtime (Auto-Resolve), Self-Hosted Integration Runtime, Azure-SSIS Integration Runtime.

**Q3. When is Self-Hosted IR mandatory? ⭐⭐⭐**
Whenever the source/sink is behind a private network or firewall Azure's public network can't reach directly — on-prem SQL Server, on-prem file shares, local/network drives.

### Intermediate
**Q4. Who manages the compute for each IR type? ⭐⭐**
Azure IR: Microsoft. Self-Hosted IR: you (installed on your own machine/VM/server). Azure-SSIS IR: Microsoft provisions dedicated VMs sized to your spec, but it's specifically for SSIS package execution.

**Q5. What happens to a pipeline if the machine hosting its Self-Hosted IR goes offline?**
The pipeline fails — SHIR compute and network access come entirely from that machine; Azure has no fallback for it. Production deployments run SHIR on dedicated always-on infrastructure, never ad hoc developer machines.

**Q6. Why is on-prem file migration considered a more in-demand skill currently than on-prem SQL migration?**
Most organizations already completed SQL Server-to-cloud migrations years ago with stable pipelines; the emerging need is unstructured/semi-structured file data (invoices, contracts) held on restricted drives for compliance, now needed in the cloud for AI/lakehouse use cases — a less mature, less-documented migration path.

### Senior / Architecture
**Q7. Design IR topology for a company with Azure-native analytics, an on-prem SQL Server not yet migrated, and legacy SSIS ETL jobs.**
Azure IR for all Azure-to-Azure movement and Data Flows; Self-Hosted IR (on a dedicated on-prem VM, not a laptop) for the SQL Server; Azure-SSIS IR sized appropriately to lift-and-shift the legacy SSIS packages without rewriting them, as an interim step while modernizing.

**Q8. What's the operational risk of using a personal laptop as a Self-Hosted IR host, and how would you mitigate it in production?**
Single point of failure tied to an individual's machine (sleep, reboot, network change, employee offboarding) — mitigate with a dedicated always-on VM/server, IR high-availability (multiple nodes registered to the same logical SHIR for failover), and monitoring/alerting on IR health.

### Scenario / Tricky
**Q9. "Test connection to our on-prem file share keeps failing with what looks like a credentials error."** Systematically check: (a) Microsoft-account vs. local-account login mode and matching credential type, (b) exact username via `echo %username%` or `whoami`, (c) folder-level NTFS permissions via Properties → Security — these produce similar symptoms but need different fixes.
**Q10. "Can a single Self-Hosted IR serve multiple Linked Services?"** Yes — one registered SHIR agent can back many Linked Services (on-prem SQL, on-prem files, etc.), all routed through the same registered compute.

---

## 12.8 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| Test connection fails with an auth-looking error on a file system Linked Service | Wrong credential type for the account's login mode (Microsoft vs. local) | Check Settings → Accounts → Your info to confirm login mode; supply matching credentials |
| `echo %username%` value doesn't authenticate | System uses a different naming convention | Try `whoami` for the full `MACHINENAME\username` form |
| SHIR shows "Disconnected"/not running | Host machine offline, agent service stopped, or network change | Restart the Configuration Manager app/service; verify host machine is on and networked |
| Pipeline using SHIR suddenly fails in production | SHIR host machine went to sleep/rebooted/lost network | Host SHIR on dedicated always-on infrastructure; monitor IR health |
| "Access denied" reading the target folder despite correct credentials | NTFS folder permissions don't grant the account read/write | Right-click folder → Properties → Security → grant appropriate access |

---

## 12.9 Best Practices

- **Never host a production Self-Hosted IR on a personal laptop** — use a dedicated, always-on VM or server with IR high-availability (multiple registered nodes) for anything beyond learning.
- **Confirm your login mode (Microsoft account vs. local) before troubleshooting credentials** — it resolves the single most common on-prem file Linked Service failure immediately.
- **Store Self-Hosted IR authentication keys like secrets** — treat them with the same care as connection strings or passwords.
- **Use UNC paths, supplied by the networking team, for corporate shared drives** — don't guess server names.
- **Match IR type to data location, not preference** — the decision is dictated by network reachability, not convenience.

---

## 12.10 Revision Notes

### Key takeaways
1. **Integration Runtime = the compute layer** underneath every ADF activity; three types: **Azure (Auto-Resolve)**, **Self-Hosted**, **Azure-SSIS**.
2. IR choice is dictated by **network reachability**, not preference — private/on-prem data mandates Self-Hosted IR.
3. Self-Hosted IR compute/network resources come from **your** machine, not Azure — an operational responsibility shift.
4. On-prem **file** migration (vs. SQL migration) is the emerging, less-documented, higher-value skill, driven by AI/lakehouse demand for compliance-restricted document data.
5. The #1 on-prem file Linked Service gotcha: **Microsoft-account vs. local-account credentials** — check login mode before assuming a permissions problem.

### Cheat sheet
```
IR types    : Azure (Auto-Resolve, MS-managed) | Self-Hosted (you manage) | Azure-SSIS (lift-and-shift SSIS)
Choose SHIR when: data is on-prem / behind firewall / private network
SHIR setup  : Manage > Integration runtimes > New > Self-Hosted > get key > install agent > register
File system LS credentials:
  Microsoft-account login (PIN)  -> Microsoft email + Microsoft password
  Local-account login (password) -> echo %username% (or whoami) + local password
Corporate shares: UNC path \\server\share\folder (ask networking team)
Permissions check: right-click folder > Properties > Security
```

### Flashcards
| Q | A |
|---|---|
| IR type for on-prem SQL Server? | Self-Hosted Integration Runtime |
| IR type for lift-and-shift SSIS packages? | Azure-SSIS Integration Runtime |
| Default, always-running IR? | Azure Integration Runtime (Auto-Resolve) |
| Who manages Self-Hosted IR compute? | You (the customer), not Microsoft |
| Command to find your local Windows username? | `echo %username%` (or `whoami` for full form) |
| Where to check Microsoft vs. local account login? | Settings → Accounts → Your info |
| What's needed to register a SHIR agent? | An authentication key generated in ADF |

### Quick revision (30 seconds)
Integration Runtime is ADF's compute layer, in three flavors chosen strictly by network reachability: Azure IR (managed, Azure-to-Azure), Self-Hosted IR (you manage, for on-prem/private-network data), Azure-SSIS IR (lift-and-shift legacy SSIS). Self-Hosted IR setup for on-prem files hinges on one notorious gotcha: matching credentials to whether the machine logs in via Microsoft account (email+password) or local account (`echo %username%` + password) — get this wrong and nothing else about the Linked Service matters. Next: building the medallion architecture (bronze/silver/gold) end-to-end using only ADF, plus the modern, watermark-table-free approach to incremental loading against a data lake.
