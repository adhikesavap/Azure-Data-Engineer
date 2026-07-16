# Chapter 15 — Production Alerting with Azure Logic Apps

> **Part III — Azure Data Factory: Real Project & Advanced Patterns**
>
> A pipeline running unattended at midnight must be able to **wake someone up** when it fails. This chapter builds that capability using **Azure Logic Apps** — a separate Azure resource, called *from* ADF, that receives an HTTP request and performs an action (sending an email) in response. This is the standard production-readiness pattern used across real ADF deployments, and a near-guaranteed "how do you monitor your pipelines?" interview topic.

---

## 15.1 Concept Overview

### Definition
**Azure Logic Apps** is a low-code workflow automation service: you define a **trigger** (the event that starts the workflow — here, "an HTTP request is received") and one or more **actions** (what happens next — here, "send an email"), connected visually in the **Logic App Designer**.

### Why it exists / the problem it solves
ADF pipelines run unattended, often overnight or on tight SLAs. If a pipeline fails silently, downstream dashboards go stale, dependent teams get wrong numbers, and no one knows until someone notices — often hours later. **Logic Apps closes that gap**: ADF calls it the moment a failure (or any other status you choose) occurs, and it immediately notifies a human or on-call system.

### Why not just use ADF's built-in Alerts & Metrics?
ADF Studio → **Monitor → Alerts & Metrics** *can* create alert rules directly — but the course explicitly notes that **organizations rarely rely on this alone** for production pipelines, because it's not easily visible or composable **within the pipeline's own visual flow**. A Logic App, by contrast, is wired in as an **activity node** in the pipeline canvas itself — visible in the same diagram as the rest of the orchestration, and reusable across many pipelines without reconfiguration.

### Real-world analogy
A Logic App is a dedicated intercom system: ADF (the building's automated systems) presses a button (an HTTP POST) whenever something needs attention, and the intercom (the Logic App's configured action) relays that message to whoever is supposed to hear it (an email, a Teams message, a PagerDuty page — anything the Logic App connector ecosystem supports).

---

## 15.2 Why Logic Apps Are Not Created *Inside* ADF

A common point of confusion: **can Azure Data Factory create a Logic App directly?** No — **Logic Apps are a separate Azure resource type**, created in their own right (Marketplace → search "Logic App" → Create), and then **called from ADF** as an ordinary HTTP endpoint via a **Web Activity**. ADF orchestrates; Logic Apps notify. They are two different services, cooperating through a plain HTTP contract.

---

## 15.3 Deep Technical Explanation — Building the Alert Workflow

### Architecture
```mermaid
flowchart LR
    ADF["ADF Pipeline<br/>(Web Activity, connected<br/>On Failure / On Skip)"] -->|"HTTP POST + JSON body:<br/>{pipelineName, runId, status, error}"| LA["Logic App<br/>Trigger: 'When an HTTP request is received'"]
    LA --> Action["Action: Send an email (v2)<br/>using dynamic content from the request body"]
    Action --> Inbox["On-call engineer's inbox<br/>(check spam folder!)"]
```

### Step 1 — Create the Logic App resource
Resource group → **+ Create** → search **Logic App** → choose the **Workflow Service Plan** hosting option (a lighter-weight, per-app plan vs. the fuller "App Service Plan" model) → name it (globally unique) → default networking (public access enabled for this lab) → **Review + Create**.

### Step 2 — Build the workflow: trigger + action (only two things needed)
Inside the resource → **Workflows** → **+ Add** → name it (e.g., `alerts`) → choose **Stateful** (durable, tracks run history — appropriate for anything you'll audit later; **Stateless** trades durability for lower latency, and is not the right choice for an auditable alerting workflow).

**Trigger — "When an HTTP request is received":**
1. **Add a trigger** → search/select **Request** → **When a HTTP request is received**.
2. Define the expected **request body's JSON schema** by supplying a sample payload — you don't need to hand-write JSON Schema syntax; paste a sample body like:
   ```json
   {
     "pipelineName": "blah",
     "runId": "blah",
     "status": "blah",
     "error": "blah"
   }
   ```
   and the Designer's **"Use sample payload to generate schema"** feature (click **Done**) auto-generates the formal schema for you.
3. Save the trigger — this **generates a unique callback URL** (only visible after saving), which ADF will POST to.

**Action — "Send an email (V2)":**
1. **+ Add an action** → search the email connector for your provider. **Practical note from the course:** a **Gmail** connector attempt failed to work smoothly in this configuration; switching to **Outlook** and specifically the **"Send an email (V2)"** action worked reliably — a useful, concrete tip if you hit the same friction.
2. Sign in with the account that will act as **sender**.
3. Configure: **To** (the on-call recipient — any email address), **Subject**, and a **Body** built from **dynamic content tokens** pulled from the trigger's parsed request body (`pipelineName`, `runId`, `status`, `error`) — so the email is **actionable**, not just "something failed." An email that only says "pipeline failed" with no context is nearly useless to someone paged at 2 AM; the whole point of passing structured fields in the request body is so the resulting email can quote them back with real diagnostic value.
4. **Save** the workflow — the callback URL is now live and ready to receive POSTs.

### Step 3 — Wire a Web Activity into the ADF pipeline
1. Drag **Web Activity** onto the pipeline canvas, name it (e.g., `FailureAlert`).
2. **Connector type — the decision that matters:** connect it **On Failure** (or **On Skip**, depending on the desired semantics) from the activity/pipeline being monitored — **never On Success** for a failure alert; that would invert the entire purpose.
3. **Settings:**
   - **URL**: paste the Logic App trigger's callback URL.
   - **Method**: **POST**.
   - **Body**: hand-construct the JSON matching the schema defined in Step 2, using ADF **system variables** and **activity output expressions**:
     ```json
     {
       "pipelineName": "@{pipeline().Pipeline}",
       "runId": "@{pipeline().RunId}",
       "status": "@{activity('ExecuteIncremental').output.status}",
       "error": "@{activity('ExecuteIncremental').output.error}"
     }
     ```
     - `pipeline().Pipeline` / `pipeline().RunId` — built-in **system variables**, always available, no configuration needed.
     - `activity('<Name>').output.<field>` — pulls a specific field from a named upstream activity's output; the *exact* field name depends on that activity type's actual output shape (see the debugging note below — this is where the course hits and fixes a real bug).

### Step 4 — Debugging the exact output field names (a genuinely instructive real bug)
First attempt used `activity('ExecuteIncremental').output.status` — but Execute Pipeline's actual output object does **not** expose a bare `status` field; the correct properties are things like **`pipelineName`**, **`pipelineRunId`**, **`pipelineReturnValue`** (and, on failure specifically, an `error` structure, *not* present at all on success). The fix path:
1. **Read the actual error message** — ADF's failure message explicitly listed the *available* properties ("pipeline name, pipeline run ID, pipeline return value") once the wrong property was requested — a directly actionable clue, not a generic failure.
2. A second attempt at referencing an error field (`output.errors[0].message`) also failed, because that exact nested shape didn't match either — again, the fix was **reading the specific error text**, not guessing blindly.
3. **The deeper realization:** an `.error` property **only exists on the activity's output when it actually failed**. Testing the Web Activity by wiring it to **On Success** (to "test the happy path first") means there **is no error object at all** to reference — referencing it unconditionally causes exactly this class of failure.

### Step 5 — The try/catch-style fix: conditional error handling with `if()`
The robust solution, applicable whenever an alert must fire on **both success and failure** (a common requirement for genuinely critical pipelines): wrap the error-field reference in an **`if()`** expression that only evaluates it when appropriate:
```
@if(equals(activity('ExecuteIncremental').output.status, 'Failed'),
    activity('ExecuteIncremental').output.error.message,
    'No error')
```
This is explicitly framed as the **try/catch equivalent** in ADF's expression language: check the condition first, only "touch" the property that might not exist inside the branch where it's guaranteed to exist.

> 📌 **When to use try/catch-style branching vs. simply changing the connector:** if you only ever need to alert **on failure**, the simplest fix is connecting the Web Activity **On Failure** only (no error existence-check needed, since it will never run except when an error object exists). The `if()`/try-catch pattern is specifically for the **more advanced case** — alerting on **both** success and failure from a single Web Activity — where the error field may or may not be present depending on which outcome actually occurred.

### Step 6 — Verify delivery
Run the pipeline (or the isolated Web Activity test) and confirm: (a) the Logic App's **Run History** shows a **Succeeded** trigger execution, and (b) the email actually arrives — **checking the spam/junk folder first**, since first-time automated senders are commonly filtered there by default.

---

## 15.4 Reusability — Build the Logic App Once, Call It From Everywhere

A key operational point: **you do not build a new Logic App per pipeline.** Because the request schema is generic (`pipelineName`, `runId`, `status`, `error` — all supplied dynamically by whichever pipeline calls it), **one Logic App workflow serves every pipeline in the workspace**. Each pipeline just adds its own Web Activity pointing at the same shared callback URL, with its own activity-specific expressions feeding the same four fields. This is exactly why real organizations "hardly create new logic apps" for alerting — they create one (or a small, well-organized few, perhaps split by severity/team), and **reuse** it everywhere.

---

## 15.5 Real Project Examples

| Industry | Logic App alerting usage |
|---|---|
| **Healthcare** | A shared alerting Logic App pages the on-call data engineering team the instant an overnight clinical-data ingestion pipeline fails, before compliance reporting deadlines are missed. |
| **Banking** | Critical settlement pipelines wire alerts for **both success and failure** (via the `if()`/try-catch pattern) — auditors and operations teams need positive confirmation a regulatory pipeline *did* run, not just silence-on-success. |
| **Retail** | A single shared Logic App receives failure alerts from dozens of per-store ingestion pipelines, routed to a shared ops inbox/Teams channel rather than dozens of bespoke notification setups. |
| **Manufacturing** | Alerts distinguish severity by pipeline: a missed daily aggregate report triggers email; a failed real-time quality-control feed triggers a higher-urgency channel (SMS/PagerDuty via a different Logic App action). |

---

## 15.6 Interview Preparation

### Beginner
**Q1. What is Azure Logic Apps and why is it used alongside ADF? ⭐⭐⭐**
A low-code workflow service with a trigger (e.g., HTTP request) and actions (e.g., send email); used alongside ADF to provide production alerting, since ADF calls it via a Web Activity when a pipeline fails.

**Q2. Can ADF create a Logic App resource directly?**
No — Logic Apps are a separate Azure resource, created independently, then invoked from ADF as an HTTP endpoint via Web Activity.

### Intermediate
**Q3. Why connect the alerting Web Activity On Failure rather than On Success? ⭐⭐**
The purpose is to notify when something goes wrong; On Success would invert the intent, alerting when nothing needs attention and staying silent during actual failures.

**Q4. Why might ADF's built-in Alerts & Metrics be insufficient for production monitoring? ⭐⭐**
It's not visually integrated into the pipeline's own control-flow diagram and is less composable/reusable across many pipelines compared to a Logic-App-based Web Activity node sitting directly in the orchestration graph.

**Q5. Why does referencing `activity('Name').output.error` sometimes fail even when the syntax is correct?**
The `.error` property only exists on an activity's output when that activity actually failed; referencing it unconditionally (e.g., while testing against a successful run, or when alerting on both outcomes) causes a property-does-not-exist error.

### Senior / Architecture
**Q6. Design an alerting strategy for a pipeline that must confirm both successful completion and failure to an audit-conscious business team.**
Wire a single Web Activity connected On Completion (both outcomes), with the body's error field computed via `@if(equals(activity('X').output.status,'Failed'), activity('X').output.error.message, 'No error')` — the try/catch-equivalent pattern — so both cases produce a valid, informative payload without referencing a field that doesn't exist in the success case.

**Q7. Why is reusing one Logic App across many pipelines preferable to building one per pipeline?**
The alert schema (pipeline name, run ID, status, error) is generic across any pipeline; a shared Logic App avoids duplicated maintenance, centralizes the notification channel/recipient logic, and lets teams change routing (e.g., email → Teams → PagerDuty) in one place rather than N places.

**Q8. What's the operational risk of a "silent" alerting failure, and how would you detect it?**
If the Logic App itself is misconfigured or its trigger URL becomes invalid, pipeline failures could go unnoticed exactly when they matter most; mitigate by periodically testing the alert path deliberately (e.g., a synthetic failure test) and monitoring the Logic App's own Run History for failed trigger executions, not just trusting it silently.

### Scenario / Tricky
**Q9. "Our alert email never arrives, but the Logic App's Run History shows Succeeded."** Check the spam/junk folder first — first-time or infrequent automated senders are commonly filtered there by mail providers.
**Q10. "We referenced `output.status` from an Execute Pipeline activity and got a 'property doesn't exist' error listing different available properties."** Read the exact property list the error message provides (e.g., `pipelineName`, `pipelineRunId`, `pipelineReturnValue`) — different activity types expose different output shapes, and guessing field names is unreliable; the error message itself is the authoritative source of truth here.

---

## 15.7 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| "Property X cannot be validated because it doesn't exist" | Referenced an output field that doesn't exist for that activity type / outcome | Read the error's listed available properties; adjust the expression accordingly |
| `.error` reference fails when testing On Success | Error object only exists on a failed run | Use `if()` conditional logic if alerting on both outcomes, or restrict the connector to On Failure only |
| Gmail connector configuration doesn't work smoothly | Provider-specific connector friction encountered in practice | Use the Outlook "Send an email (V2)" action instead |
| Email never arrives despite a Succeeded Logic App run | Spam/junk filtering | Check spam folder; whitelist the sender domain going forward |
| Web Activity fires on every run regardless of outcome | Connected On Completion when only-on-failure was intended | Change the connector to On Failure specifically |

---

## 15.8 Best Practices

- **Build one reusable, generic Logic App** (schema: pipeline name, run ID, status, error) and call it from every pipeline that needs alerting, rather than duplicating workflows per pipeline.
- **Connect alerting Web Activities On Failure** for simple failure-only notification; reserve the `if()`/try-catch pattern for the more advanced "alert on both success and failure" requirement.
- **Draft alert email bodies with real diagnostic content** (pipeline name, run ID, error message) — a bare "pipeline failed" notification wastes the on-call engineer's time.
- **Test the alert path deliberately** (a synthetic failure or a success-path test with try/catch logic) before relying on it in production — don't assume it works until you've seen the email arrive.
- **Check spam folders during setup** — a "missing" alert email is very often just filtered, not actually undelivered.

---

## 15.9 Revision Notes

### Key takeaways
1. **Logic Apps are a separate resource**, called from ADF via a **Web Activity** — ADF cannot create Logic Apps directly.
2. Two components only: a **trigger** (When an HTTP request is received) and an **action** (Send an email V2, via Outlook rather than Gmail per the course's practical experience).
3. Connect the alerting Web Activity **On Failure** for simple cases; use an **`if()` try/catch-style expression** when alerting on both success and failure from one activity.
4. Different activity types expose different **output property shapes** — read the actual error message's listed properties rather than guessing.
5. **One Logic App is reused across many pipelines** — it is not rebuilt per pipeline.

### Cheat sheet
```
Logic App    : separate resource; trigger = "When a HTTP request is received"
                action = "Send an email (V2)" via Outlook
ADF side     : Web Activity, POST, connected On Failure (or On Completion + if())
Body fields  : pipelineName=@{pipeline().Pipeline}  runId=@{pipeline().RunId}
                status/error = @{activity('Name').output.<field>}
Try/catch    : @if(equals(activity('X').output.status,'Failed'),
                     activity('X').output.error.message, 'No error')
Reuse        : one Logic App, many pipelines -> same callback URL
Debug tip    : missing email? check spam folder first
```

### Flashcards
| Q | A |
|---|---|
| Can ADF create a Logic App directly? | No — separate resource, called via Web Activity |
| Two building blocks of a Logic App workflow? | Trigger + Action |
| Which email connector did the course find more reliable? | Outlook "Send an email (V2)" |
| Correct connector for a failure-only alert? | On Failure |
| Expression pattern for alerting on both outcomes? | `if(equals(...status,'Failed'), error, 'No error')` |
| Where do system variables like run ID come from? | `pipeline().RunId` (built-in, no config needed) |
| First troubleshooting step for a missing alert email? | Check the spam/junk folder |

### Quick revision (30 seconds)
Logic Apps are a separate Azure resource with a trigger ("When an HTTP request is received") and an action ("Send an email V2" — Outlook, not Gmail, per practical experience); ADF calls it via a Web Activity connected On Failure (or On Completion, wrapped in an `if()` try/catch expression if alerting on both outcomes, since the `.error` field only exists on failed runs). Build one generic Logic App and reuse its callback URL across every pipeline. Check spam folders before assuming delivery failed. Next: transforming the bronze layer into silver using Data Flow — joining multiple sources, JSON flattening, and building toward the gold layer.
