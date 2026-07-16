# Chapter 3 — Getting Started: Free Account, the Azure Portal & the Resource Hierarchy

> **Part I — Azure Foundations for Data Engineering**
>
> Theory ends, hands-on begins. This chapter creates your free Azure account, tours the portal, and — most importantly — installs the **governance hierarchy** in your head: *Tenant → Subscription → Resource Group → Resource*. Every single thing you build in the rest of this book lives inside that hierarchy, and interviewers use it as a basic competence check.

---

## 3.1 Creating a Free Azure Account

**Why:** every lab in this book requires an account. Azure's free tier gives you **USD 200 of credit valid for 30 days** plus a set of always-free service quantities — more than enough for the entire course.

**How:**
1. Search the web for **"Azure free account"** → open the official Microsoft page ("Try Azure for free / Pay as you go" — vocabulary from Chapter 1 in the wild).
2. Click **Try Azure for free**.
3. Sign in with a **Microsoft account** (an Outlook.com account works; create one via the link on the page if needed).
4. Fill in the signup form: name, address, personal details.
5. Provide **card details**. ⚠️ *This does not charge you.* It is **identity verification** — proof a real person owns the account. When the 30 days / $200 end, services are **nullified, not billed**. Converting to pay-as-you-go afterward is an explicit, optional step.
6. Sign up → account ready.

**Expected result:** you can sign in at **portal.azure.com** with your new account.

**Common mistakes**
- Abandoning signup at the card step out of fear of charges — unnecessary (see above).
- Creating the account with a work/school identity you don't control — use a personal Microsoft account for learning; corporate tenants restrict what you can create.

> 💡 **Best practice from day 1:** even with free credit, practice hygiene — delete resources when a lab ends, keep everything in one resource group per topic so cleanup is one click (see 3.4).

---

## 3.2 Touring the Azure Portal

Navigate to `portal.azure.com` and sign in. Landmarks to know:

| Area | What it is | How much you'll use it |
|---|---|---|
| **Home page** | Recently used services, Recent/Favorites tabs | Constantly (as a launchpad) |
| **☰ Menu / "hamburger" area** | Global navigation: Create a resource, Dashboard, All services, Resource groups, popular services, Entra ID, Monitor, Cost Management, Help + Support | Honestly? For 3–5 items |
| **🔍 Top search bar** | **Your real go-to.** Type any service or resource name and jump straight to it | The single most-used UI element |
| **Marketplace** | Catalog you land in when you "Create a resource" — Microsoft *and third-party* offerings (Red Hat VMs next to Microsoft VMs, etc.). Anyone (including you) can publish services there | Whenever creating resources |
| **Dashboard** | Personal, customizable boards to pin/organize resources per project | Rarely; organizational nicety |
| **All resources** | Flat list of everything you've created | Occasionally |
| **Microsoft Entra ID** | Identity admin center — *renamed from Azure Active Directory (Azure AD)*. Manages all users, groups, service principals, and external/guest users of your organization | Admin-flavored; data engineers touch it for service principals & RBAC (Part IV/security chapters) |
| **Monitor** | Central monitoring of resources | Grows with you (ADF monitoring in Part III) |
| **Cost Management + Billing** | Track and manage spend | Vital in real jobs; startups especially expect engineers to watch cost |
| **Help + Support** | Raise tickets with Microsoft when something misbehaves | When stuck |

> 📌 **Renaming alert (current guidance):** *Azure Active Directory (Azure AD)* is now **Microsoft Entra ID**. Older docs, blogs, and interviewers may say "Azure AD" — same thing. Answer with both names to show you're current.

**The habit to build:** ignore the menu; **use the search bar** for everything ("resource group", "storage account", "data factory", …). It's faster and it's how professionals drive the portal.

---

## 3.3 The Azure Hierarchy — Tenant → Subscription → Resource Group → Resource

This is the single most important mental model of the chapter.

```mermaid
flowchart TD
    T["🏢 Tenant (Microsoft Entra ID)<br/>The identity boundary — 'who you are'<br/>e.g. yourcompany.com, or your personal account"]
    T --> S1["💳 Subscription: IT"]
    T --> S2["💳 Subscription: Finance dept"]
    T --> S3["💳 Subscription: Marketing"]
    S1 --> RG1["📁 Resource Group: azure-fundamentals"]
    S1 --> RG2["📁 Resource Group: project-sales-dw"]
    RG1 --> R1["⚙️ Azure SQL DB"]
    RG1 --> R2["⚙️ Storage account"]
    RG2 --> R3["⚙️ Data Factory"]
    RG2 --> R4["⚙️ Databricks workspace"]
```

### Resource
Anything you use *from* Azure is a **resource** — a VM, an Azure SQL DB, a data lake, a data factory. "Resource" is just the fancy word for "a service instance you created."

### Resource Group (RG)
**A resource group is a folder.** That's the honest definition. Every resource must live in exactly one RG. You group things that share a lifecycle — typically one project or one environment — so you can manage, secure, bill, and **delete** them together.

### Subscription
A **billing and isolation boundary**. Organizations run multiple departments — HR, IT, Finance, Marketing — and want **separate monthly bills** and separated resources per department (or per environment, per client for consultancies). One department's subscription is isolated from another's. Every RG belongs to exactly one subscription.

### Tenant
The **top of the pyramid** — the Microsoft Entra ID instance that *owns the whole platform*: the identity directory for your organization (e.g., everyone with an `@yourcompany.com` account). When you created your free account, Azure automatically created a tenant for you, with your email as its first identity. All subscriptions hang off one tenant.

> 💡 **Beyond the transcript (worth knowing for senior interviews):** between tenant and subscriptions, large enterprises insert **Management Groups** — containers to organize many subscriptions and apply policy/RBAC at scale. Hierarchy in full: *Tenant → Management Groups → Subscriptions → Resource Groups → Resources*.

### Why interviewers care
Because **scope** determines everything in Azure governance: RBAC role assignments, Azure Policy, cost rollups, and locks are all applied *at a scope* (management group, subscription, RG, or resource) and **inherit downward**. If you can't recite the hierarchy you can't reason about access or cost.

| Level | Primary purpose | Typical owner |
|---|---|---|
| Tenant (Entra ID) | Identity & directory | Identity/platform admins |
| Management group | Policy & org structure at scale | Cloud platform team |
| Subscription | Billing & isolation | Department / environment owner |
| Resource group | Lifecycle & project grouping | Project team |
| Resource | The actual service | Engineers |

---

## 3.4 Hands-On: Create Your First Resource Group

**Why:** you need an RG before you can create anything else. **When:** right now; also at the start of every new project.

1. Portal → **search bar** → type `resource group` → select **Resource groups**.
2. Click **+ Create**.
3. **Resource group name:** `azure-fundamentals` (the course uses "Azure fundamentals").
4. Pick a **Region** (where the RG's *metadata* lives; resources inside can technically be elsewhere, but keeping everything in one nearby region is the sane default).
5. **Review + Create** → **Create**.
6. Open it: **Go to resource**, or search *Resource groups* → click yours. It's empty — of course; you haven't created anything in it yet.

**Expected result:** an empty RG ready to receive the SQL DB, storage account, and every other lab resource of Part I.

**Common mistakes**
- Scattering resources across ad-hoc RGs → cleanup nightmare, cost confusion. *One topic/project = one RG.*
- Meaningless names (`rg1`, `test`) → adopt a convention now: `rg-<project>-<env>` (e.g., `rg-adf-dev`) is a widely used enterprise pattern (Microsoft's Cloud Adoption Framework naming).

> 💡 **Cleanup superpower:** deleting an RG deletes *everything inside it*. At course end, one delete wipes the lab. This is also a production hazard — see locks in the security chapters.

---

## 3.5 Real Project Examples

| Industry | How the hierarchy is used |
|---|---|
| **Healthcare** | Tenant = hospital group. Subscriptions per environment (`prod`, `non-prod`) to hard-isolate PHI. RGs per system: `rg-ehr-ingest-prod`, `rg-imaging-analytics-prod`. |
| **Banking** | Subscriptions per business line (retail, markets, risk) → clean regulatory cost attribution. Policies at management-group level enforce "no public endpoints" bank-wide. |
| **Retail** | Subscription per brand or region; RG per workload (`rg-ecom-recsys-dev`). Peak-season sandbox RGs are deleted after Black Friday — one click. |
| **Manufacturing** | A consultancy runs one subscription per client factory group; the monthly Azure invoice per subscription *is* the client bill. |

---

## 3.6 Interview Preparation

### Beginner
**Q1. What is a resource group? ⭐⭐⭐**
A logical container ("folder") for resources sharing a lifecycle; unit of grouped management, access, and deletion. Every resource lives in exactly one RG.

**Q2. What is the Azure resource hierarchy? ⭐⭐⭐**
Tenant (Entra ID) → [Management groups] → Subscriptions → Resource groups → Resources. Scope for RBAC/policy/billing inherits downward.

**Q3. What is a tenant? ⭐⭐**
The Microsoft Entra ID directory instance representing the organization — the identity boundary owning all subscriptions. Auto-created with your account.

**Q4. What is Microsoft Entra ID? ⭐⭐**
Azure's identity service (formerly **Azure Active Directory**): users, groups, service principals, guests; authentication for the platform.

### Intermediate
**Q5. Why would an organization have multiple subscriptions? ⭐⭐**
Separate billing per department/client/environment; isolation blast-radius; quota/limit separation; policy differences (prod vs dev). 

**Q6. Can a resource exist in two resource groups? Can it move?**
No — exactly one RG. Many resource types can be *moved* between RGs/subscriptions, with restrictions.

**Q7. RG region vs resource region — must they match?**
No. The RG's region stores its metadata; contained resources may be elsewhere. Co-locating is still the best practice for latency and clarity.

### Senior / Architecture
**Q8. Where do you assign RBAC and why does scope matter?**
At any scope (MG/subscription/RG/resource); assignments inherit downward. Principle: assign at the *narrowest scope that works* — e.g., a data engineer gets Contributor on the project RG, not the subscription.

**Q9. Design the subscription/RG topology for a company with dev/test/prod and three product teams.**
Common answer: subscription per environment (or per team×environment at scale), RG per team-workload inside; management groups group the environments; policies (allowed regions, required tags) at MG level. Tags for cost attribution. There's no single right answer — the reasoning is the assessment.

### Tricky
**Q10. "Deleting a resource group — what happens?"** Everything inside is deleted, irreversibly. Follow-up: *how do you prevent accidents?* → resource **locks** (CanNotDelete/ReadOnly), RBAC restrictions.
**Q11. "Is a subscription a security boundary or a billing boundary?"** Both — billing primarily, but also a strong isolation scope for RBAC, policy, and limits.
**Q12. "Azure AD vs Entra ID?"** Same service; renamed. Bonus: distinguish from on-prem *Active Directory Domain Services* (different product).

---

## 3.7 Common Errors

| Symptom | Cause | Resolution / prevention |
|---|---|---|
| "You do not have permission to create resources" | Working in a corporate tenant with restricted RBAC | Use your personal free-account tenant for learning |
| Card rejected at signup | Some prepaid/virtual cards unsupported | Use a standard credit/debit card; it's verification-only |
| Can't find a resource you created | Wrong subscription/directory filter in portal | Check the directory + subscription filter (top-right) |
| Bill after free credit? | Only if you explicitly upgraded to PAYG | Free account nullifies services at credit end; no silent charge |
| Orphaned resources costing credit | Resources scattered outside a known RG | One RG per topic; delete RG when done |

---

## 3.8 Revision Notes

### Key takeaways
1. Free account = **$200 / 30 days**; card = verification, no silent billing.
2. Portal driving skill #1: **the search bar**.
3. **Resource** = any service instance; **RG** = folder; **Subscription** = billing/isolation; **Tenant** = identity root (Entra ID, ex-Azure AD).
4. Scope inherits downward — RBAC, policy, cost all hang off the hierarchy.
5. Delete the RG ⇒ delete everything inside. Power + hazard.

### Cheat sheet
```
portal.azure.com          the console
Tenant  = Entra ID directory (identity, org root)
Subscription = billing + isolation boundary
Resource group = lifecycle folder (delete = wipe contents)
Resource = service instance (VM, SQL DB, ADF, ...)
Naming: rg-<project>-<env>   e.g. rg-adf-dev
Entra ID = renamed Azure Active Directory
Marketplace = MS + 3rd-party resource catalog
```

### Flashcards
| Q | A |
|---|---|
| Order of the hierarchy? | Tenant → (Mgmt groups) → Subscription → RG → Resource |
| What auto-creates with your account? | A tenant (Entra ID directory) |
| Unit of "delete everything for this project"? | Resource group |
| Why multiple subscriptions? | Per-department/env billing & isolation |
| New name of Azure AD? | Microsoft Entra ID |
| Free tier terms? | $200 credit, 30 days, then services nullified |
| Where do RBAC assignments inherit from? | The scope they're assigned at, downward |

### Quick revision (30 seconds)
Sign up free ($200/30d, card = ID check). Drive the portal by search bar. Everything lives in Tenant → Subscription → RG → Resource; scope inheritance powers RBAC/policy/cost. RG = folder = unit of cleanup. Entra ID is the renamed Azure AD. Next: data formats (structured/semi/unstructured) and your first real resource — Azure SQL Database.
