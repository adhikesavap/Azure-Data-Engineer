# Chapter 11 — Triggers, Set Variable & Execute Pipeline: Building a Fully Automated Production Workflow

> **Part II — Azure Data Factory: Core Concepts**
>
> This chapter closes out Part II by removing the last manual step from every pipeline built so far: **someone clicking Debug**. You'll learn all three trigger families (Schedule, Tumbling Window, Storage Event), the **Set Variable** activity for capturing intermediate values, the **Delete** activity for cleanup, and **Execute Pipeline** for composing small pipelines into one production-grade parent workflow — assembling everything from Chapters 7–10 into a single, self-running system.

---

## 11.1 Concept Overview — Why Triggers Exist

A pipeline that only runs when a human clicks **Debug** isn't production software — it's a demo. **Triggers** are ADF's mechanism for **automatic pipeline execution**, removing human intervention from the loop entirely. The right trigger type depends on *what event should cause the pipeline to run*: a clock, a data arrival, or (in Fabric/Synapse-adjacent tooling) an upstream pipeline's completion.

---

## 11.2 The Three ADF Trigger Types ⭐⭐⭐

| Trigger type | Fires when | Can it run for past dates? | Typical use case |
|---|---|---|---|
| **Schedule Trigger** | A defined recurrence (e.g., every 15 minutes, daily at 9 AM) | **No** — future-only | Regular batch loads on a fixed cadence |
| **Tumbling Window Trigger** | Fixed, contiguous, non-overlapping time windows, with built-in **retry, dependency chaining, and backfill** | **Yes** — can be scheduled to process historical windows | Time-series/windowed processing needing exactly-once, ordered, backfillable runs |
| **Storage Event Trigger** | A **blob storage event** — e.g., a file being created/deleted at a matching path | N/A (event-driven, not time-driven) | React the instant new data lands, with no dependency on knowing *when* it will arrive |

```mermaid
flowchart TD
    T{"What should cause<br/>the pipeline to run?"}
    T -->|"A fixed clock cadence,<br/>future runs only"| Schedule["Schedule Trigger"]
    T -->|"Time windows needing<br/>backfill/retry/ordering"| Tumbling["Tumbling Window Trigger"]
    T -->|"Data arriving unpredictably,<br/>must react immediately"| Storage["Storage Event Trigger"]
```

### Schedule Trigger vs. Tumbling Window Trigger — the key distinction
Both are clock-based, but **Schedule Trigger cannot be pointed at the past** — it only fires going forward from creation. **Tumbling Window Trigger** can be configured to process **historical windows** (backfill), and additionally supports:
- **Dependency chaining** between windows (window N+1 waits on window N's success).
- **Retry policy** per window.
- **Concurrency control** — how many windows can run in parallel.

> 💡 **Beyond the transcript:** Tumbling Window's backfill capability is precisely why it's the standard choice for **incremental load / watermark patterns** (Part III) — you can kick off a trigger today configured to "start" a month ago and it will systematically process every missed window in order, something Schedule Trigger structurally cannot do.

### Storage Event Trigger — reacting to data arrival ⭐⭐⭐
**The scenario this solves:** a stakeholder (manager, upstream system) drops files at unpredictable times — potentially 2 AM, potentially 3 PM — and the pipeline must react **the instant** the file lands, without a human watching or a schedule guessing the timing.

**How it works:**
1. Requires **Azure Event Grid** integration — Storage Event Triggers are built on Blob Storage's event notifications, delivered via Event Grid.
2. Configuration: pick the **subscription** and **storage account**, then define a **path filter**:
   - **Blob path begins with**: `<container>/<folder>/...` — e.g., `source/csvfiles/`
   - **Blob path ends with**: e.g., `.csv`
   - Both can combine into an effectively **exact path match** (e.g., `source/csvfiles/fact_sales1.csv`) if you need the trigger to fire **only** for a specific expected file, ignoring anything else dropped in the same folder by mistake.
3. **Event type**: typically **Blob created** (also available: Blob deleted).
4. **Publish** — required before the trigger becomes live.

**Critical one-time setup step:** the first time a subscription uses a storage-event-based trigger, Azure may report **"Failed to get subscription status on the storage event"** because the **Microsoft.EventGrid resource provider is not yet registered** on that subscription. Fix: Azure Portal → Subscriptions → your subscription → **Resource providers** → search **Microsoft.EventGrid** → **Register**. This is a one-time, per-subscription action; once registered, storage event triggers work immediately.

### Precision path matching — avoiding false triggers
If the exact path/filename is specified (not just a folder-level "begins with"), the trigger **only** fires for that precise file — uploading an unrelated file to the same folder does **not** trigger the pipeline. This directly solves the "manager might upload the wrong file by mistake" governance concern from Chapter 9's scenario, at the trigger level rather than inside pipeline logic.

---

## 11.3 Set Variable Activity

### Definition
**Set Variable** stores a value — computed from an expression, an upstream activity's output, or a literal — into a **pipeline variable** for later reuse by downstream activities.

### Why it matters
Any time you need to **capture and reuse** a value across multiple later steps (rather than re-deriving it every time), Set Variable is the mechanism. Typical payload: the output of a Get Metadata activity (an array of files), a computed watermark date (Part III), a pipeline run ID, or any dynamic-content expression result.

### Hands-on
1. Pipeline → **Variables** tab → **+ New** → name `v_files` → **Type: Array** (matches the shape of Get Metadata's `childItems` output).
2. Drag **Set Variable** onto the canvas, connect **On Success** from Get Metadata.
3. Settings → **Variable type: Pipeline variable** → pick `v_files`.
4. **Value → Add dynamic content** → `@activity('GetMetadata1').output.childItems`.
5. **Debug** → inspect the Set Variable activity's **Output** — it now holds exactly that array, retrievable by any later activity in the pipeline via `@variables('v_files')`.

### Pipeline Variable vs. Pipeline Return Value ⭐⭐
When configuring Set Variable, ADF offers two destination types:

| Option | Scope | Use case |
|---|---|---|
| **Pipeline variable** | Visible only within the current pipeline run | Standard intra-pipeline reuse (this chapter's example) |
| **Pipeline return value** | Exposed as an **output of the whole pipeline** | Enables a **calling** pipeline (via Execute Pipeline, §11.5) to read a value computed inside a **child** pipeline — cross-pipeline value passing |

> 📌 **Why "Pipeline return value" matters architecturally:** without it, a parent pipeline invoking a child via Execute Pipeline has no built-in way to retrieve a value the child computed. Return values close that gap — a genuinely powerful, if easy-to-overlook, feature for building modular, composable pipeline architectures.

---

## 11.4 Delete Activity — Preventing Re-Trigger Loops

### Why it's necessary
If a Storage Event Trigger fires on **"blob created"** and the source file is never removed, **every subsequent, unrelated trigger check would still see that file present** — worse, if any process re-touches/re-creates the blob, the pipeline could re-fire on the same stale file indefinitely. The clean pattern: **once the file has been successfully copied downstream, delete it from the trigger-watched source location.**

### Hands-on
1. Drag **Delete** onto the canvas, name it e.g. `DeleteFile`.
2. **Source**: the same dataset used by the triggering Copy Activity (e.g., `SourceCSV`).
3. **Logging settings**: optional (off is fine for a simple lab).
4. **Connect it with On Success** from the Copy Activity — **not** On Completion. This is deliberate: you only want the source file removed **if the copy actually succeeded**; deleting it unconditionally (even on failure) would silently destroy data that was never successfully persisted downstream.

> ⚠️ **This is a data-safety design decision, not a formality.** On Completion would delete the file even after a failed copy, permanently losing the data with no downstream copy to recover it. Always gate destructive cleanup activities on **On Success**, never On Completion, unless you have independently verified the data is safe elsewhere.

---

## 11.5 Execute Pipeline — Composing Parent/Child Workflows

### Definition
**Execute Pipeline** invokes another (child) pipeline from within a parent pipeline, letting you **compose small, single-purpose pipelines into one orchestrated production workflow** — rather than building one enormous monolithic pipeline.

### Why it matters
Building each capability (manager-file copy, GitHub pull, selective-file routing + transform) as its own pipeline, then composing them via Execute Pipeline, gives you:
- **Reusability** — the child pipelines (`pipeline_manager`, `pipeline_get`, `only_selected_files`) can be triggered/tested/debugged independently.
- **Single point of orchestration** — one trigger, attached to the **parent**, drives the whole workflow; child pipelines don't need their own triggers.
- **Clear dependency ordering** via the same On Success/On Failure/On Completion/On Skip connectors used everywhere else.

### Building the production (parent) pipeline
1. New pipeline `prod_pipeline`.
2. Drag **Execute Pipeline** → name `ExecuteManagerPipeline` → **Settings → Invoked pipeline**: `pipeline_manager`.
3. Drag a second **Execute Pipeline**, connected **On Success** from the first → name `ExecuteGetPipeline` → invoked pipeline: `pipeline_get`.
4. Drag a third **Execute Pipeline**, connected **On Success** → name `ExecuteOnlySelectedFiles` → invoked pipeline: `only_selected_files` (which itself internally contains Get Metadata → For Each → If Condition → Copy → Data Flow, all built in Chapters 9–10).
5. **Important:** remove/detach any triggers still attached to the **child** pipelines individually — the trigger should live **only** on the parent (`prod_pipeline`), otherwise you get duplicate/conflicting automatic runs and (as the course hits) a publish-time validation error like *"trigger cannot be activated and contains no pipeline"* if a trigger references a pipeline that's been detached elsewhere.
6. Attach the **Storage Event Trigger** (`man_trigger`, from §11.2) to `prod_pipeline`.
7. **Publish all.**

```mermaid
flowchart TD
    Trigger["Storage Event Trigger<br/>(fires on manager's file upload)"] --> Parent["prod_pipeline (parent)"]
    Parent --> EP1["Execute Pipeline:<br/>pipeline_manager<br/>(copy manager's file to destination)"]
    EP1 -->|On Success| EP2["Execute Pipeline:<br/>pipeline_get<br/>(pull companion file from GitHub)"]
    EP2 -->|On Success| EP3["Execute Pipeline:<br/>only_selected_files<br/>(Get Metadata → For Each →<br/>If Condition → Copy → Data Flow)"]
    EP3 --> Result["reporting/ contains only fact_* files<br/>reporting/dataflows/ contains aggregated output"]
```

### A real debugging moment worth internalizing
Testing the full flow, the course discovers that the `destination` folder ends up with **only one file instead of two** — the GitHub pull (`pipeline_get`) was never wired into the parent. The fix: open `ExecuteManagerPipeline`'s canvas area (or the parent), add a fourth Execute Pipeline invoking `pipeline_get`, connected **On Success** after the manager-file copy completes. This is a genuine, realistic lesson: **composing pipelines from Execute Pipeline still requires you to verify every child is actually wired into the parent's dependency graph** — a "silent gap" (a missing child call) produces no error, just incomplete output, and must be caught by validating actual results in the storage account, not just green checkmarks on the pipelines that *did* run.

> 💡 **Debugging discipline take-away:** "the pipeline ran green" only proves the activities that *executed* succeeded — it says nothing about activities that were *never invoked at all* because they weren't wired in. Always validate against expected data state (file counts, row counts), not just execution status.

---

## 11.6 Real Project Examples

| Industry | Trigger/orchestration pattern |
|---|---|
| **Healthcare** | Storage Event Trigger on a clinic's nightly EHR export drop; parent pipeline chains extraction → de-identification → curation child pipelines, so a single event drives the whole chain. |
| **Banking** | Tumbling Window Trigger for daily settlement reconciliation, with backfill capability used after a system outage to reprocess missed days in order. |
| **Retail** | Storage Event Trigger per store's nightly POS export; Execute Pipeline composes per-store ingestion into one central "all stores" parent pipeline for unified monitoring. |
| **Manufacturing** | Schedule Trigger for routine hourly sensor batch pulls; Storage Event Trigger reserved for urgent out-of-band quality-alert files needing immediate processing. |

---

## 11.7 Interview Preparation

### Beginner
**Q1. Name the three ADF trigger types. ⭐⭐⭐**
Schedule, Tumbling Window, Storage Event.

**Q2. What's the core difference between Schedule and Tumbling Window triggers? ⭐⭐⭐**
Schedule Trigger only fires going forward (no past dates); Tumbling Window Trigger supports backfilling historical windows plus built-in retry/dependency/concurrency control between windows.

**Q3. What does a Storage Event Trigger react to?**
Blob storage events (e.g., blob created) at a path matching configured filters — enabling immediate, event-driven pipeline execution instead of a fixed schedule.

### Intermediate
**Q4. Why register Microsoft.EventGrid before using a Storage Event Trigger, and where do you do it? ⭐⭐**
Storage Event Triggers depend on Azure Event Grid delivering blob notifications; a subscription must have the Microsoft.EventGrid resource provider registered once (Portal → Subscriptions → Resource providers → Register) before such triggers can activate.

**Q5. Pipeline Variable vs. Pipeline Return Value in Set Variable — difference and use case? ⭐⭐**
Pipeline variable is scoped to the current pipeline run only; Pipeline return value is exposed as an output of the whole pipeline, retrievable by a parent pipeline that invoked it via Execute Pipeline — enabling cross-pipeline value passing.

**Q6. Why should a Delete activity be gated On Success, never On Completion, after a Copy Activity?**
On Completion fires regardless of outcome — deleting the source file even after a failed copy would permanently lose data with no successful downstream copy to recover it. On Success guarantees deletion only follows a confirmed successful copy.

### Senior / Architecture
**Q7. Design a production orchestration for three independent ingestion pipelines that must run in sequence, driven by a single event, with clear ownership boundaries.**
Build each ingestion as its own standalone, independently testable pipeline; compose them via Execute Pipeline chained On Success inside one parent; attach a single trigger (matching the actual driving event — Storage Event if data-arrival-driven) only to the parent; detach any triggers from children to avoid duplicate/conflicting runs.

**Q8. What's a structural risk of composing many pipelines via Execute Pipeline, and how do you mitigate it?**
A child pipeline can be silently missing from the parent's dependency graph — everything that *did* run shows green, but a genuinely required step never fires, producing incomplete data with no error. Mitigate by validating actual output state (row/file counts) after each test run, not just execution status, and by diagramming/documenting the intended parent→child graph for review.

**Q9. When would Tumbling Window's backfill capability be essential rather than a nice-to-have?**
Any pipeline with a strict daily/hourly processing contract where an outage or late deployment causes missed runs — e.g., regulatory reconciliation that must process every calendar day exactly once, in order; Tumbling Window can be configured to replay the missed windows automatically rather than requiring manual backfill scripts.

### Scenario / Tricky
**Q10. "Publish fails with 'trigger cannot be activated and contains no pipeline.'"** Typically means a trigger is still referencing a pipeline that's been detached/renamed elsewhere — clean up orphaned trigger-pipeline associations (delete the stale trigger or reattach it correctly) and republish.
**Q11. "Our Storage Event Trigger fires on any file in the folder, including test/junk files."** Tighten the path filter to an exact match (`begins with` + `ends with` combined, or a fully specified path) rather than a folder-level wildcard.

---

## 11.8 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| "Failed to get subscription status on the storage event" | Microsoft.EventGrid provider not registered | Portal → Subscriptions → Resource providers → register Microsoft.EventGrid |
| Pipeline re-triggers repeatedly on the same file | No Delete activity cleaning up the trigger-watched source | Add Delete, gated On Success after the copy |
| Source file deleted despite a failed copy | Delete gated On Completion instead of On Success | Change connector to On Success only |
| Parent pipeline "succeeds" but expected output is incomplete | A required child pipeline was never wired into the parent's Execute Pipeline chain | Validate actual data state; diagram the intended parent→child graph and check every node is present |
| Publish error referencing a trigger and a pipeline mismatch | Trigger still points at a detached/renamed pipeline | Delete/recreate the stale trigger association |
| Trigger fires on unintended files | Path filter too broad (folder-only, no filename match) | Combine "begins with" + "ends with" for exact-path matching |

---

## 11.9 Best Practices

- **Attach triggers only to the parent/production pipeline**, never simultaneously to child pipelines it invokes — avoids duplicate or conflicting automatic runs.
- **Gate destructive activities (Delete) strictly On Success** of the activity whose output makes the deletion safe.
- **Use exact path filters on Storage Event Triggers** whenever a specific expected file matters, rather than broad folder-level matching, to avoid accidental triggers.
- **Validate real data state after every test run** (file counts, row counts in output), not just green pipeline status — composed pipelines can silently omit a step.
- **Prefer Tumbling Window over Schedule** whenever backfill, retry-per-window, or window-to-window dependency is a real requirement — Schedule Trigger cannot retroactively cover missed periods.
- **Use Pipeline Return Value** deliberately when a parent genuinely needs a value computed inside a child pipeline — don't default to re-deriving the same value redundantly in the parent.

---

## 11.10 Revision Notes

### Key takeaways
1. Three trigger types: **Schedule** (future-only recurrence), **Tumbling Window** (backfillable, retry/dependency-aware), **Storage Event** (fires on blob create/delete, needs Event Grid registered).
2. **Set Variable** captures a value for reuse; **Pipeline variable** = intra-pipeline only, **Pipeline return value** = exposed to a calling parent pipeline.
3. **Delete activity** must be gated **On Success** (never On Completion) to avoid destroying data after a failed copy.
4. **Execute Pipeline** composes independent child pipelines into one production parent; attach the trigger **only** to the parent.
5. Green pipeline status only proves what *ran* succeeded — it does not prove nothing is *missing* from the orchestration graph. Validate actual output data.

### Cheat sheet
```
Triggers      : Schedule(future only) | Tumbling Window(backfill,retry,deps) | Storage Event(on blob create/delete)
Storage Event : needs Microsoft.EventGrid registered on the subscription (one-time)
Set Variable  : Pipeline variable (local) vs Pipeline return value (exposed to parent)
Delete        : gate On Success ONLY, never On Completion
Execute Pipeline: compose child pipelines; trigger lives on the PARENT only
Debug rule    : green ≠ complete — validate actual data, not just status
```

### Flashcards
| Q | A |
|---|---|
| Trigger that can process historical dates? | Tumbling Window |
| Trigger that reacts to a blob being created? | Storage Event |
| Provider to register for storage event triggers? | Microsoft.EventGrid |
| Set Variable option exposing a value to a parent pipeline? | Pipeline return value |
| Correct connector for Delete after Copy? | On Success |
| Activity that invokes another pipeline? | Execute Pipeline |
| Where should the trigger live in a parent/child setup? | Only on the parent |
| Does a green pipeline run guarantee complete output? | No — validate actual data state |

### Quick revision (30 seconds)
Schedule Trigger = future-only clock; Tumbling Window = clock with backfill/retry/dependency; Storage Event = reacts to blob create/delete (needs Microsoft.EventGrid registered once). Set Variable captures values — Pipeline variable stays local, Pipeline return value surfaces to a calling parent. Delete activities must be gated On Success only. Execute Pipeline composes independent child pipelines into one production parent, which alone carries the trigger. Always verify actual output data — a fully green run can still be silently missing a wired-in step. Part II complete: you can now build, transform, schedule, and orchestrate ADF pipelines end to end. Part III moves into the medallion architecture, integration runtimes, and incremental-load patterns for a full production-grade project.
