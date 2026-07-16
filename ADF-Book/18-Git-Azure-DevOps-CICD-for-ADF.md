# Chapter 18 — Source Control for ADF: Git Integration, Azure DevOps & the Publish/ARM Workflow

> **Part IV — Source Control & CI/CD for Data Factory**
>
> Every pipeline built so far was edited directly against the live ADF instance — fine for solo learning, dangerous for a real team. This chapter covers how ADF integrates with **GitHub** and **Azure DevOps (ADO)**, the **feature-branch → pull-request → main-branch** collaboration model, and what actually happens when you click **Publish**: ADF compiles your entire factory into **ARM templates**, stored in a special `adf_publish` branch — the artifact a separate CI/CD pipeline then deploys to QA/production.

---

## 18.1 Why Source Control for a Data Factory?

### The problem
Without Git, every developer edits the **same live ADF instance** directly. Two engineers working simultaneously risk overwriting each other's changes; there's no history, no code review, no safe way to test a change before it affects the shared instance, and no clean path to promote work through Dev → QA → Prod environments.

### The solution
ADF supports connecting a **Git repository** (GitHub or Azure DevOps Repos) as its authoring backend. Once connected, developers work in **feature branches**, raise **pull requests** for review, and merge into a **collaboration branch** (commonly `main`) — standard software-engineering practice, applied to a visually-authored resource instead of hand-written code (ADF actually serializes every pipeline/dataset/linked service as JSON under the hood, which is exactly what makes Git integration possible at all).

---

## 18.2 GitHub Integration — Setup Walkthrough

1. ADF Studio → **Manage tab → Git configuration → Configure**.
2. **Repository type**: GitHub.
3. Authorize the **Azure Data Factory GitHub App** — ADF requests permission to act on your behalf against repositories you have access to (a standard OAuth-style authorization flow).
4. **GitHub organization or account**: the owner of the target repository (e.g., for `github.com/contoso/repo`, the owner is `contoso`; for a personal account, it's your username).
5. Provide GitHub credentials to complete authorization.
6. **Select repository**: pick an existing repo, or create a new one directly from GitHub first, then select it here (ADF does not create a brand-new GitHub repository for you from within this dialog — the repo must already exist on GitHub's side).
7. Choose the **collaboration branch** (typically `main`).

> ⚠️ **A genuine, project-specific security consideration the course flags directly:** if your Data Factory contains **Linked Services referencing on-prem credentials, private connection details, or any PII/sensitive configuration**, think carefully before connecting it to a **public** GitHub repository — that configuration becomes serialized into the repo's JSON. The safe options: use a **private** repository, or route sensitive values through **Azure Key Vault** references (Chapter — see the security chapters) rather than embedding raw credentials in Linked Service JSON at all.

---

## 18.3 Azure DevOps Integration — Setup Walkthrough

Azure DevOps (ADO) is Microsoft's more enterprise-oriented alternative to GitHub, adding **Boards** (sprint/task tracking) alongside source control — which is why ADO calls its container a **"Project"** rather than simply a "repository": a Project can hold multiple Git repos plus work-tracking artifacts.

1. Create (or reuse) an **Azure DevOps organization** — a one-time account-level setup, distinct from your Azure subscription (get-started flow at `dev.azure.com`).
2. **Always select "Default Directory"** when prompted for a directory/tenant during ADO setup — **never** the bare "Microsoft Account" option, which leads to a disconnected, harder-to-manage identity context.
3. **Create a new Project** (e.g., `ADF_project`) — this is the ADO-level container.
4. Inside the Project, **create a new Repository** — best practice: **name it to match your Data Factory's name**, so the mapping between factory and repo stays obvious to anyone browsing ADO later.
5. Back in ADF Studio → **Manage → Git configuration → Configure** → **Azure DevOps Git**:
   - **Azure Active Directory**: your directory.
   - **Azure DevOps organization name**, **Project name**, **Repository name** — all pointing at what you just created.
   - **Collaboration branch**: `main`.
6. **Apply.**

### GitHub vs. Azure DevOps — is one "better"?
The course is explicit: **it doesn't matter which one you use — the underlying Git concepts (branches, commits, pull requests, merges) are identical.** GitHub is often more familiar to individual developers (larger open-source ecosystem); Azure DevOps is more common in enterprise Microsoft-shop environments and bundles project-management tooling. Choose based on organizational standard, not technical necessity.

| | GitHub | Azure DevOps |
|---|---|---|
| Container name | Repository | Project (can hold multiple repos + Boards) |
| Git concepts | Standard | Identical — same branches/PRs/merges |
| Typical fit | Open-source-adjacent teams, individual devs | Enterprise Microsoft-stack organizations |
| Cost | Free tier available | Free tier available |
| Extra tooling | GitHub Actions, Issues | Boards (sprints/tasks), Pipelines (release/CI-CD) |

---

## 18.4 The Feature Branch → Pull Request → Merge Workflow

Once Git is connected, ADF Studio's UI gains a **branch selector** and enforces the collaborative pattern:

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant FB as feature_branch
    participant Main as main (collaboration branch)
    participant Reviewer as Approver/Senior Engineer
    Dev->>FB: Create new branch from main
    Dev->>FB: Build/edit pipeline, click Save (= a commit)
    Dev->>Reviewer: Create Pull Request (feature_branch -> main)
    Reviewer->>Reviewer: Review changed files/pipelines
    Reviewer->>Main: Approve + Complete (fast-forward merge)
    Main->>FB: (optional) delete feature_branch after merge
```

### Step-by-step
1. **Never edit `main` directly** for real development — from the branch dropdown, **+ New branch**, based on `main`.
2. Build/edit pipelines in the feature branch; each **Save** in ADF Studio while on a feature branch is a **Git commit** (you'll be prompted for a commit message).
3. Note: changes in a feature branch are **not visible in `main`** until merged — this is exactly the isolation Git branching is meant to provide.
4. **Create Pull Request** — ADF Studio's UI hands off to the Git provider's web interface (GitHub or ADO), showing the changed files/pipelines, commit history for the branch, and a review interface.
5. An **approver** (a senior engineer, or — in solo learning — yourself) reviews and **Approves**.
6. **Complete** the pull request using a **fast-forward merge** (a Git concept: replays the feature branch's commits directly onto `main` without an extra merge commit, keeping history linear) — the specific merge strategy is a Git fundamentals topic worth studying separately if unfamiliar.
7. Optionally, **delete the feature branch** after a successful merge, keeping the repository tidy.
8. Additional Git operations available at this point (referenced, not required for basic workflows): **Revert** (undo a completed PR's changes), **Cherry-pick** (apply one specific commit from one branch onto another, without merging the whole branch) — both standard Git capabilities exposed through ADO/GitHub's UI.

> 📌 **Framing for interviews:** the specific Git mechanics (fast-forward vs. merge commit, cherry-pick, revert) are **general Git fundamentals**, not ADF-specific trivia — but knowing *that* ADF pipelines are just JSON files under Git, subject to exactly these same operations, is the ADF-specific insight interviewers actually want to hear.

---

## 18.5 Publish — What Actually Happens, and the `adf_publish` Branch ⭐⭐⭐

### The two things Publish does
Once changes are safely merged into `main`, clicking **Publish** (only available from the collaboration branch, never from a feature branch) does **two things**:

1. **Deploys the changes to the live ADF instance** — the actual running Data Factory resource is updated to match what's now in `main`.
2. **Generates ARM (Azure Resource Manager) templates** — the entire factory's pipelines, datasets, linked services, and triggers are serialized into **ARM template JSON**, and that generated artifact is committed to a **special branch called `adf_publish`**.

```mermaid
flowchart LR
    Main["main branch<br/>(source: pipeline/dataset/LS JSON)"] -->|"click Publish"| Deploy["Live ADF instance updated"]
    Main -->|"click Publish"| ARM["ARM templates generated<br/>(ARMTemplateForFactory.json, parameters.json)"]
    ARM --> Pub["adf_publish branch<br/>(auto-created/updated, read-only in UI)"]
```

### Why `adf_publish` is grayed out / can't be edited directly
`adf_publish` is **not a development branch** — it exists purely as the **deployment artifact repository**: a machine-generated, always-current snapshot of "what ARM template would deploy this exact factory state." You never hand-edit it; ADF Studio manages it automatically every time `main` is published.

### What happens after `adf_publish` — and whose job it is
This is where the course draws a **firm, explicit line between data-engineering and DevOps-engineering responsibilities**:

> **A data engineer's Git/CI responsibility ends at generating the ARM template in `adf_publish`.** Taking that ARM template and building **release pipelines** to actually deploy it into **QA** and **Production** environments is a **DevOps engineer's job** — a distinct role/discipline, not an extension of the data engineering role.

The course is candid that some smaller organizations *do* ask data engineers to also own release pipelines — but frames this as **not the ideal separation of concerns**, and notes it's realistically only asked of **senior data engineers (often 10+ years' experience)** who've picked up DevOps skills as a secondary competency, not an expectation for someone early in the data engineering track.

> 💡 **Practical takeaway for career planning:** master Git fundamentals thoroughly (branches, PRs, merges, the publish/ARM-template flow) as a **core data engineering skill** — but treat **release-pipeline authoring** (the actual QA/Prod deployment automation) as an adjacent DevOps specialization to pick up **after** data engineering fundamentals are solid, not before.

---

## 18.6 Real Project Examples

| Industry | Git/DevOps practice |
|---|---|
| **Healthcare** | Private Azure DevOps repos (never public GitHub) for any factory touching PHI-adjacent Linked Services, with mandatory PR approval from a second engineer before any merge to `main`. |
| **Banking** | Strict branch-protection policies on `main` (no direct pushes, minimum 2 approvers) given regulatory audit requirements around change control. |
| **Retail** | GitHub-based workflow for a smaller data team; feature branches per sprint ticket, PRs linked to Jira/GitHub Issues for traceability. |
| **Manufacturing** | Azure DevOps chosen specifically for its integrated Boards, letting the data team track ingestion-pipeline work items alongside the Git history in one tool. |

---

## 18.7 Interview Preparation

### Beginner
**Q1. Why connect ADF to a Git repository instead of editing it live? ⭐⭐⭐**
Enables safe parallel development via feature branches, code review via pull requests, change history, and a clean promotion path across environments — instead of multiple engineers overwriting a shared live instance directly.

**Q2. What are the two things that happen when you click Publish? ⭐⭐⭐**
The live ADF instance is updated to match `main`, and ARM templates representing the entire factory are generated and committed to the `adf_publish` branch.

### Intermediate
**Q3. Why is `adf_publish` grayed out / not directly editable? ⭐⭐**
It's a machine-generated deployment-artifact branch, not a development branch — ADF Studio regenerates it automatically on every publish; manual edits would be overwritten and serve no development purpose.

**Q4. Whose responsibility is deploying the ARM template to QA/Prod, and why does that distinction matter? ⭐⭐⭐**
That's a DevOps engineer's responsibility (building release pipelines) — distinct from the data engineer's responsibility, which ends at generating the ARM template via Publish. The distinction matters because it defines the actual scope of a data engineering role versus an adjacent specialization.

**Q5. What must you consider before connecting a Data Factory with on-prem/sensitive Linked Services to a public GitHub repo?**
Linked Service configuration (potentially including credentials or connection details) gets serialized into the repo's JSON; use a private repository and/or route sensitive values through Key Vault references rather than exposing them via a public repo.

### Senior / Architecture
**Q6. Design a Git branching and release strategy for a data engineering team of 8, shipping weekly to Dev, biweekly to QA, and monthly to Prod.**
Feature branches per ticket → PR with mandatory review → merge to `main` (collaboration branch) → Publish generates ARM templates in `adf_publish` on every merge → a DevOps-owned release pipeline consumes `adf_publish`'s ARM templates on the team's actual cadence (auto-deploy to Dev on every publish, gated/scheduled promotion to QA and Prod with appropriate approvals) — cleanly separating the data engineering Git workflow from the deployment cadence, which is governed independently.

**Q7. Why does it matter that ADF's underlying representation is JSON, in the context of Git integration?**
Git is fundamentally a text-diffing/version-control system; because every ADF artifact (pipeline, dataset, linked service, trigger) serializes to JSON, standard Git operations (diff, merge, blame, revert, cherry-pick) work meaningfully on Data Factory changes exactly as they would on any codebase — this is *why* visual, low-code ADF development is nonetheless fully Git-compatible.

### Scenario / Tricky
**Q8. "A junior engineer accidentally merged a broken pipeline straight to main."** Use **Revert** on the completed pull request to cleanly undo the merge, then have the engineer rebuild the fix properly in a new feature branch with review — rather than manually hand-editing `main` to "fix" it.
**Q9. "We need one specific commit from a feature branch, but not the rest of that branch's changes, applied to a hotfix branch."** That's exactly the **Cherry-pick** use case — apply a single commit onto a different branch without merging the whole source branch.

---

## 18.8 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| Changes invisible to teammates | Working directly in a feature branch, not yet merged to `main` | Complete the pull request / merge to make changes visible in the collaboration branch |
| Publish button missing/disabled | Currently on a feature branch, not the collaboration branch | Switch to `main` before publishing |
| Sensitive Linked Service data exposed in a public repo | Connected a factory with on-prem/credential-bearing Linked Services to a public GitHub repo | Use a private repository, or route secrets through Key Vault references |
| Can't edit `adf_publish` branch | By design — it's a generated deployment artifact | Never attempt manual edits there; all changes flow from publishing `main` |
| Confusion about who deploys to QA/Prod | Data engineer assumed release-pipeline ownership | That's a DevOps engineer's role; the data engineer's scope ends at Publish/ARM generation |

---

## 18.9 Best Practices

- **Never develop directly on the collaboration branch (`main`)** — always work in feature branches.
- **Require pull request review before merging**, even on small teams — code review catches mistakes before they reach the shared branch.
- **Name your Git repository to match your Data Factory's name** for unambiguous mapping, especially in organizations managing many factories.
- **Use a private repository (or Key Vault references) whenever Linked Services carry sensitive/on-prem credentials.**
- **Treat release-pipeline ownership (QA/Prod deployment) as a distinct DevOps responsibility** — don't conflate it with core data engineering scope unless your role explicitly extends that far.
- **Learn Git fundamentals deeply** (branches, commits, merges, PRs, revert, cherry-pick) — they are directly, literally applicable to ADF's Git-backed JSON artifacts, not a separate skill to defer.

---

## 18.10 Revision Notes

### Key takeaways
1. ADF integrates with **GitHub or Azure DevOps** — the underlying Git concepts are identical either way.
2. Standard workflow: **feature branch → commit (Save) → pull request → review/approve → merge to `main`.**
3. **Publish** (only from `main`) does two things: deploys to the live factory, and generates **ARM templates** committed to the auto-managed **`adf_publish` branch**.
4. **`adf_publish` is a generated artifact, never hand-edited.**
5. **A data engineer's responsibility ends at ARM template generation; deploying to QA/Prod via release pipelines is a DevOps engineer's job.**
6. Every ADF artifact is JSON under the hood — which is precisely why full Git tooling (diff, merge, revert, cherry-pick) applies meaningfully to a visually-authored resource.

### Cheat sheet
```
Git setup      : Manage tab -> Git configuration -> Configure -> GitHub or Azure DevOps
ADO container  : "Project" (repos + Boards)     GitHub container: "Repository"
Workflow       : feature branch -> commit (Save) -> Pull Request -> approve -> merge to main
Publish (main only) does TWO things:
  1) deploys changes to the live ADF instance
  2) generates ARM templates -> commits to adf_publish branch (read-only, auto-managed)
Scope line     : Data engineer -> ends at Publish/ARM.  DevOps engineer -> QA/Prod release pipelines.
Security       : private repo / Key Vault refs for on-prem or sensitive Linked Services
```

### Flashcards
| Q | A |
|---|---|
| What two things does Publish do? | Deploys to live factory + generates ARM templates in adf_publish |
| Can you edit adf_publish directly? | No — it's a generated, auto-managed deployment artifact |
| Whose job is deploying ARM templates to QA/Prod? | A DevOps engineer's, not the data engineer's |
| ADO's container name (vs GitHub's "repository")? | Project |
| What must you always select when setting up ADO directory access? | "Default Directory" (never bare Microsoft Account) |
| Git operation to undo a completed merge? | Revert |
| Git operation to apply one commit without merging the whole branch? | Cherry-pick |
| Why is Git integration possible for a visual ADF pipeline? | Every artifact serializes to JSON under the hood |

### Quick revision (30 seconds)
ADF connects to GitHub or Azure DevOps (same Git concepts either way); real development happens in feature branches, committed via Save, merged to `main` only after a reviewed pull request. Publishing from `main` both deploys the live factory and generates ARM templates into the auto-managed `adf_publish` branch — never hand-edited. A data engineer's Git responsibility ends there; building release pipelines to actually push those ARM templates into QA/Prod is a DevOps engineer's job. Master Git fundamentals (branches, PRs, merge, revert, cherry-pick) as a genuine data engineering skill, since every ADF artifact is just JSON under Git's hood. This closes Part IV — and the full ADF masterclass project. Part V shifts to Azure Databricks: Spark fundamentals, Delta Lake, and hands-on notebook development.
