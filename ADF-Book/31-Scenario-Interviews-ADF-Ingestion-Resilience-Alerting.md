# Chapter 31 — Scenario-Based Interview Mastery I: On-Prem Migration, API Ingestion, Retry Policies & Alerting

> **Part VII — Interview Mastery & the End-to-End Capstone Project**
>
> This chapter begins the course's dedicated **scenario-based interview questions** section — explicitly designed to mirror how modern Azure data engineering interviews actually run: a realistic business scenario, followed by "how would you design/implement this?" Each scenario below is presented **exactly in that format** — situation, the real question being tested, the hands-on solution, and the follow-up questions a strong interviewer will ask next.

---

## 31.1 Setup Note

This chapter (and the rest of Part VII) assumes a fresh **Azure Data Factory + Data Lake** environment, built the same way as every prior lab (Chapters 1–3, 7). One genuinely useful reminder from the setup: **resource names must be globally unique across all of Azure** — a failed deployment with a generic "at least one resource deployment operation failed" message is very often just a **name collision**, not a real configuration problem. Always check the specific validation error before assuming something deeper is wrong.

---

## 31.2 Scenario: Migrating On-Premises Data to ADLS Gen2 ⭐⭐⭐

**The scenario:** *"Your company stores large volumes of structured and semi-structured data in an on-premises data warehouse and file servers. Leadership has decided to migrate this data to Azure Data Lake Storage Gen2. How would you approach this migration?"*

**Why this is a near-guaranteed question:** it is "strongly aligned with the intent of cloud" itself — migration is the single most common real-world task a cloud data engineer performs, regardless of source type (SQL Server, file shares, anything on-prem).

### The core answer
1. **Integration Runtime is the compute layer** for any data movement in ADF — but the default **Azure Integration Runtime (Auto-Resolve)** cannot reach on-prem/private-network resources.
2. **Create a Self-Hosted Integration Runtime (SHIR)** — Manage → Integration Runtimes → New → Azure, Self-Hosted → Self-Hosted → name it → generates authentication keys.
3. **Install the SHIR agent** on the machine that can reach the on-prem data, register it using the generated key — the machine now behaves as your compute for that connection (full mechanics in Chapter 12).
4. **Reference the Self-Hosted IR** (not Auto-Resolve) when creating the Linked Service to the on-prem SQL Server/file share — this is the field that's greyed out/unusable until a SHIR actually exists.

### Follow-up Q&A a strong candidate should expect
| Follow-up | Strong answer |
|---|---|
| *"In an interview, do you need to actually demonstrate live file transfer from your laptop?"* | No — interviewers want to confirm you **know the steps and can perform them in a sandbox**, not watch a live personal-machine demo; focus prep time on knowing the mechanics cold, not staging a live migration. |
| *"In the real world, would you use your personal laptop as the SHIR host?"* | No — organizations use a **dedicated virtual machine** as the SHIR host, precisely so the connection isn't tied to any one developer's personal machine and other team members can rely on it (directly answers "how would other developers move data if it's tied to your laptop?"). |
| *"Your SHIR virtual machine is hitting 90–100% CPU utilization — what do you do?"* | **Scale up** the virtual machine — a direct, concrete answer showing you understand SHIR is a real, resource-bound compute host, not a magic pass-through. |
| *"Where does the SHIR actually get used once created?"* | In the **Linked Service's "Connect via integration runtime"** field — swap **Auto-Resolve** for the newly created **Self-Hosted** entry. |

---

## 31.3 Scenario: Ingesting Third-Party REST API Data (JSON) ⭐⭐⭐

**The scenario:** *"Your company receives daily exchange-rate data from a third-party financial service via a REST API. The API returns JSON, requires an auth token refreshed hourly, and so on. Design and implement this ingestion using ADF."*

**The point behind the noise:** ignore the specific auth mechanism named in the prompt (token, API key, OAuth — "it can be any kind of authentication") — the **real task** is: ingest from a REST endpoint, land the response in the lake.

### The build
1. **Web Activity** first, purely to **inspect the raw response** — settings: URL, GET method, no auth (or whatever the scenario specifies) → Debug → inspect **Output** to see the actual JSON shape (nested keys, arrays) before building the real ingestion.
2. **Copy Activity** for the actual data movement:
   - **Source**: **REST** connector (not HTTP — see the distinction in §31.4) → Linked Service with **Base URL** (host + path up to the query-parameter-free portion) → Dataset's **Relative URL** carries the rest, including any query parameters (e.g., API keys passed as query params, not headers — a common, non-header form of "authentication" via query string).
   - **Sink**: ADLS Gen2, **JSON** format (the natural fit whenever the API's response is genuinely JSON-shaped, rather than forcing it into CSV/Parquet at ingestion time).
3. **Mapping — the "include" gotcha:** Import Schema on a nested JSON response can silently **drop root-level keys** that aren't explicitly included. If the mapping doesn't automatically pick up every relevant top-level key, uncheck/recheck the **"Collection reference"** and **"include"** options, then **re-run Import Schema** — this refreshes which keys are actually mapped through to the sink. Verify by browsing the landed file afterward — a key present in the raw API response but absent from the resulting file is the direct symptom of this exact mapping gap.

> 📌 **Why Web Activity and Copy Activity are used together, not interchangeably:** Web Activity surfaces the **full raw response** (useful for inspection, or for feeding a value into a downstream activity's expression) but its output **cannot itself be landed as a file** — that's Copy Activity's job. Use Web Activity to *understand* an unfamiliar API's shape first; use Copy Activity to actually *ingest* it.

---

## 31.4 Scenario: The API Response Is Actually CSV, Not JSON ⭐⭐⭐

**The twist:** a "brother" scenario, deliberately testing whether a candidate defaults to REST API out of habit without checking the actual response shape. *"You have an API — but the response is delimited text (CSV), not JSON. Do you still use the REST connector?"*

**The correct answer: No.** When an API's response **is itself already the raw data** (plain CSV/delimited text, not a JSON envelope), **use the HTTP connector, not REST** — this is Microsoft's own recommended distinction (also covered in Chapter 8):

| Connector | When to use | What you pick at Dataset-creation time |
|---|---|---|
| **REST** | Response is JSON — a structured payload you need to parse/map | Continue straight to naming the Dataset — **no explicit file-format choice for the response body itself** (it's inherently JSON) |
| **HTTP** | Response is the data directly — CSV, or any format Azure recognizes as a plain file type | **You explicitly pick the file format** (CSV, JSON, binary, etc.) on Dataset creation — proof the connector treats the response as a raw file, not a JSON object to parse |

> 📌 **A concrete diagnostic worth remembering:** *if choosing the REST connector never asks you what format the response is in, but HTTP does — that difference in the wizard itself is the tell for which connector you actually need.* Picking REST for a CSV-returning endpoint produces awkward results (the CSV text gets wrapped as a JSON-string value rather than parsed as tabular data) — a genuinely instructive live demonstration in the source material, worth replicating mentally: if you ever see delimited-looking text trapped inside what should be structured JSON, you likely used the wrong connector.

---

## 31.5 Scenario: Handling Intermittent API Failures Without Rerunning the Whole Pipeline ⭐⭐⭐

**The scenario:** *"An API call in your pipeline occasionally fails due to temporary network glitches or rate limiting. Design the pipeline to handle intermittent failures without rerunning the entire pipeline."*

**The keyword to catch:** **"intermittent."** This rules out any fix targeting a *systemic* problem (bad credentials, wrong URL, permanent auth failure) — intermittent failures are transient, networking-level blips that a **retry** genuinely resolves, unlike a persistent misconfiguration a retry would just repeat forever.

### The answer — Copy Activity's built-in retry policy
Every activity (General settings tab) exposes:
| Setting | What it controls | Sensible value for this scenario |
|---|---|---|
| **Retry** | Number of automatic re-attempts before the activity is marked failed | e.g., **3** |
| **Retry interval** | Wait time between attempts | e.g., **30 seconds** — enough for a typical transient network blip to clear |
| **Timeout** | Max total run duration before forced failure (default 12 hours; range ~10 minutes–hours) | Tune down to match the activity's realistic expected duration — don't leave a genuinely fast activity able to hang for 12 hours undetected |

> 📌 **Interview delivery style matters here, explicitly:** *"Be a person of few words in interviews — accurate and quick. 'Retry policy, bro' — that's it."* Long, meandering answers to a question with a crisp, specific mechanism (retry + retry interval + timeout) read as *less* confident, not more thorough. Know the mechanism, state it directly, move on.

---

## 31.6 Scenario: Designing Pipeline-Failure Alerting ⭐⭐⭐

**The scenario:** *"ETL pipeline failures have gone unnoticed, causing delayed business reporting. Design a monitoring/alerting mechanism to notify the team immediately on any failure, including pipeline name, resource, and environment."*

**Why this matters in the real world (not just interviews):** the course frames this as an extremely common, genuinely painful organizational failure mode — a pipeline silently fails, business teams notice stale data hours or days later, and the data team is left manually combing through **hundreds of pipelines** to find the failure. Good alerting exists precisely to prevent this scenario.

### Two valid mechanisms
1. **Logic Apps + Web Activity** — the fully custom approach (built hands-on in Chapter 15): a Web Activity POSTs pipeline name/run ID/status/error to a Logic App, which sends a formatted email.
2. **ADF's native Alerts & Metrics** (Monitor tab → Alerts & Metrics → New alert rule) — a **built-in, no-Logic-App-required** alternative:
   - **Severity**: rate the alert's urgency (0 = most urgent, up to 4 = least) based on the pipeline's actual business importance.
   - **Target criteria → Add criteria**: search a pre-built metric — **"Failed pipeline run metric"** (pipeline-level) or **"Failed activity run metric"** (finer-grained, per-activity) — pick pipeline-level for most cases; use activity-level only when you need to distinguish which specific step failed without opening Monitor.
   - **Failure type**: choose **User error, System error, and Bad Gateway** — select **all three**, since you generally can't predict in advance which category a given failure will fall into (network issues typically surface as System/Bad Gateway, but a genuine pipeline logic mistake would be a User error).
   - **Alert logic**: threshold **"greater than 1"** (not "greater than or equal to 0") — this deliberately **tolerates a single transient failure already absorbed by a retry policy** (§31.5), only escalating once retries have been exhausted and a real, persistent failure is confirmed. Evaluation frequency: e.g., every 1 minute.
   - **Configure notification → Action group**: create a named group (e.g., "Data Engineering Team"), add **email** as the notification channel (the standard channel for organizational alerts — "we don't send SMS in companies" for this kind of alert), add one or more recipient addresses.

> ⚠️ **A genuine, practical gotcha:** completing an alert rule may require the **Microsoft.Insights** (or similar alerting) resource provider to be **registered** on the subscription — in a personal/learning subscription this is often unregistered by default (since it's a metered, billable feature), producing an "unregistered" error at the final step. In a **real organizational subscription**, this is virtually always pre-registered, since the organization (not an individual) bears the cost — don't mistake this for a configuration mistake on your part in a learning context.

### Why choose Alerts & Metrics vs. a Logic App?
| | **Logic Apps + Web Activity** (Chapter 15) | **Native Alerts & Metrics** |
|---|---|---|
| Customization | Fully custom email body, any downstream action (Teams, PagerDuty, ticketing systems) | Limited to the built-in notification channels the Action Group supports |
| Reusability | One shared Logic App serves every pipeline | One alert rule per resource/metric combination (though reusable across evaluation criteria) |
| Setup complexity | Higher (build the Logic App workflow once) | Lower (a native, guided in-portal wizard) |
| Best fit | Rich, structured alerts needing custom formatting/routing | Fast, simple failure-count-based alerting without custom workflow logic |

---

## 31.7 Real Project Examples

| Industry | Applying this chapter's scenarios |
|---|---|
| **Healthcare** | Self-hosted IR on a dedicated VM ingests from an on-prem lab-results file server; retry policy (3× / 30s) absorbs transient VPN blips without paging anyone unnecessarily. |
| **Banking** | REST ingestion of a third-party FX-rate feed with query-parameter API keys; Alerts & Metrics severity 0 on the ingestion pipeline, since stale FX rates directly affect trading decisions. |
| **Retail** | A partner's daily inventory feed returns CSV, not JSON — correctly routed through the HTTP connector rather than REST, avoiding the CSV-trapped-in-JSON-string mistake. |
| **Manufacturing** | Alerts & Metrics on sensor-ingestion pipelines set to "greater than 1" failure threshold specifically to avoid alert fatigue from normal, retry-absorbed network blips on plant-floor connectivity. |

---

## 31.8 Interview Preparation — Meta Notes on This Chapter's Format

### What interviewers are actually testing across these scenarios
- **On-prem migration**: do you understand Integration Runtime's role and the Auto-Resolve/Self-Hosted split — and can you reason about *operational* realities (dedicated VMs, scaling) beyond just "click these buttons"?
- **REST vs. HTTP**: do you actually inspect the response shape before reflexively picking a connector, or do you default to REST out of habit?
- **Retry policy**: can you name the *specific* mechanism (retry count, interval, timeout) rather than a vague "add error handling"?
- **Alerting**: do you know **both** the custom (Logic Apps) and **native** (Alerts & Metrics) paths, and can you justify which fits a given scenario's complexity/reusability needs?

### Tricky follow-ups to rehearse
- *"Why greater-than-1, not greater-than-0, for your alert threshold?"* — Because retry policies already absorb single transient failures; alerting on every single retry-recoverable blip would create alert fatigue, defeating the alert's purpose.
- *"Your SHIR machine keeps hitting high CPU — what's your first move, and what's your second if scaling up doesn't help?"* — First: scale up the VM. Second (a strong, beyond-the-obvious answer): investigate whether the workload itself should be split across **multiple SHIR nodes** for high availability/load distribution, rather than simply scaling one machine indefinitely.
- *"An API's response looks like JSON, but a specific field is missing after Copy Activity ran."* — Check the Mapping tab's "Collection reference"/"include" toggles and re-run Import Schema; a silently-excluded root key is a well-known failure mode, not a data-source problem.

---

## 31.9 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| "At least one resource deployment operation failed" | A resource name collision (globally-unique names required) | Check the specific validation message; rename and retry |
| CSV data lands as a JSON-string blob instead of parsed rows | Used the REST connector for a plain-CSV-returning endpoint | Use the HTTP connector, which lets you explicitly pick the CSV format |
| A known JSON field is missing from the landed file | Mapping's Collection Reference/include options excluded that root key | Toggle include options and re-run Import Schema |
| Alert rule setup fails with an "unregistered" resource provider error | The alerting feature's resource provider isn't registered on a personal/learning subscription | Register it (or note this is a non-issue on an organizational subscription where it's pre-registered) |
| Alerts fire on every single transient failure | Threshold set too low (e.g., "greater than 0") | Set threshold to tolerate at least one retry-absorbed failure (e.g., "greater than 1") |

---

## 31.10 Revision Notes

### Key takeaways
1. On-prem migration = **Self-Hosted Integration Runtime**, hosted on a dedicated VM in production, referenced explicitly in the Linked Service — never a personal laptop.
2. **REST connector for JSON responses; HTTP connector when the response is already raw/delimited data** (CSV etc.) — the format-picker's presence/absence at Dataset creation is the tell.
3. **Intermittent failures → retry policy** (count + interval + timeout) on the activity itself — not a full pipeline rerun.
4. **Alerting**: either a custom Logic App + Web Activity (Chapter 15) or **native Alerts & Metrics** (Monitor tab) — threshold "greater than 1" to avoid alerting on retry-absorbed blips.
5. Interview delivery: **be crisp and mechanism-specific**, not long-winded, when the question has a known, named solution.

### Cheat sheet
```
On-prem migration    : Self-Hosted IR (dedicated VM) -> Linked Service "Connect via IR" field
Scaling under load    : scale up the SHIR VM; consider multiple SHIR nodes for HA
REST connector        : response IS JSON — no format picker at Dataset creation
HTTP connector        : response IS raw data (CSV etc.) — explicit format picker shown
Intermittent failures : Retry count + Retry interval + Timeout on the activity
Alerts & Metrics      : Monitor tab -> New alert rule -> Failed pipeline run metric
                        -> threshold "greater than 1" -> Action Group -> email
```

### Flashcards
| Q | A |
|---|---|
| IR type needed to reach on-prem data? | Self-Hosted Integration Runtime |
| Where is a SHIR hosted in production, not in a lab? | A dedicated virtual machine |
| Connector for a JSON API response? | REST |
| Connector for a raw CSV/delimited API response? | HTTP |
| Settings that handle intermittent API failures? | Retry count, retry interval, timeout |
| Native ADF feature for pipeline-failure alerting (no Logic App)? | Alerts & Metrics |
| Why threshold "greater than 1," not "greater than 0"? | Tolerates one retry-absorbed transient failure |

### Quick revision (30 seconds)
On-prem migration needs a Self-Hosted IR (dedicated VM in production, never a laptop), referenced in the Linked Service. Pick REST for JSON API responses, HTTP for raw/delimited responses (the format-picker's presence is the tell). Intermittent API failures are handled by an activity's retry policy (count/interval/timeout), not a full pipeline rerun. Pipeline-failure alerting is either a custom Logic App + Web Activity, or ADF's native Alerts & Metrics (threshold "greater than 1" to tolerate retry-absorbed blips, routed to an email-based Action Group). Deliver interview answers as crisp, named mechanisms, not long explanations. Next: Spark performance scenarios — caching/persist, executor memory management, and Adaptive Query Execution.
