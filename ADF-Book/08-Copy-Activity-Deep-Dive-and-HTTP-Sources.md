# Chapter 8 — Copy Activity Deep Dive: Architecture, Settings & Pulling from HTTP/REST Sources

> **Part II — Azure Data Factory: Core Concepts**
>
> Copy Activity is the single most-used activity in Azure Data Factory — "you cannot imagine an ADF pipeline without it." This chapter formalizes its architecture and settings (retry, timeout, fault tolerance), then extends Chapter 7's lake-to-lake lab to a **real-world ingestion pattern**: pulling files directly from an HTTP endpoint (e.g., a GitHub raw file or any web-hosted CSV) straight into the data lake — no manual download step.

---

## 8.1 Concept Overview

### Definition
**Copy Activity** is ADF's data-movement activity: it reads from a **source** and writes to a **sink**, using whatever connectors both sides require, with configurable performance, fault-tolerance, and format-conversion settings along the way.

### Why it exists
In an estimated **99.99% of ADF solutions**, moving data from one place to another is the core job. Rather than requiring custom code per source/sink pair, Copy Activity provides one unified activity type with pluggable connectors on both ends — the same activity moves SQL→Lake, HTTP→Lake, Lake→Lake, Lake→SQL, and hundreds of other combinations.

### Real-world analogy
Copy Activity is a universal shipping container system: the container (the activity) is standard, but cranes exist at the source dock (source connector) and destination dock (sink connector) for whatever cargo format arrives — the container doesn't care if the ship is from a lake, a database, or an ocean of HTTP responses.

---

## 8.2 Deep Technical Explanation — Architecture & Settings

### The two required inputs
Every Copy Activity needs, on **both** the source and sink side:
1. A **Linked Service** (the connection).
2. A **Dataset** (the specific data/location).

```mermaid
flowchart LR
    subgraph Source
        LS1["Linked Service"] --> DS1["Dataset"]
    end
    DS1 --> CA["Copy Activity"]
    CA --> DS2["Dataset"]
    subgraph Sink
        DS2 --> LS2["Linked Service"]
    end
```

### General settings on every activity (not just Copy)
| Setting | Meaning | Default | Notes |
|---|---|---|---|
| **Name** | Activity identifier (no spaces) | — | Shows in Monitor; name descriptively |
| **Description** | Free-text documentation | blank | Good practice for complex pipelines |
| **Active/Deactivate** | Toggle whether the activity runs at all | Active | Useful for temporarily disabling a step without deleting it |
| **Timeout** | Max run duration before ADF force-fails it | **12 hours** (Copy Activity default in the course's demo) | Tune down for activities that should fail fast if hung |
| **Retry** | Number of automatic re-attempts on failure | **0** | Set >0 for transient-failure-prone sources (flaky APIs, network blips) |
| **Retry interval** | Wait time between retries | **30 seconds** | Increase for rate-limited APIs |
| **Secure output / Secure input** | Redacts activity input/output from logs (beyond transcript — important for **PHI/PII pipelines**) | Off | ⚠️ Enable when payloads may contain sensitive data — Monitor tab output is otherwise visible to anyone with pipeline read access |

> 💡 **Beyond the transcript — production guidance:** for any activity touching PHI/PII, set **Secure Output** (and Secure Input on activities that receive secrets) so Monitor logs don't leak sensitive values. This is a direct HIPAA/compliance concern in real deployments, not just a UI toggle.

### Source & Sink configuration
- **Source tab**: pick/create the source Dataset; options vary by format (e.g., CSV: header row handling, delimiter, compression).
- **Sink tab**: pick/create the sink Dataset; **file naming behavior** matters —
  - Point at a **folder only** (no file name) → ADF **auto-generates** a name for the output file.
  - Specify an explicit **file name** → deterministic output naming (useful when downstream systems expect a fixed name/path).
- **Mapping tab**: control column-to-column mapping between source and sink schemas (import schema, or map manually when names/order differ).
- **Settings tab**: fault tolerance (skip incompatible rows vs. fail the whole activity), logging of skipped rows, degree of copy parallelism, staging (for certain connector combinations that require a blob staging area, e.g., some Synapse/warehouse loads).

---

## 8.3 Real-World Ingestion: Copy Activity from HTTP / REST

**Scenario:** instead of manually downloading a CSV and uploading it to the lake, pull it **directly from a web URL** (e.g., a file hosted in a GitHub repository, or any HTTP-served file) straight into ADLS Gen2. This is a genuine, common production pattern — public datasets, partner-published files, and many SaaS export endpoints work exactly this way.

### HTTP vs REST connector — which to use?
| Connector | Microsoft's guidance | Typical case |
|---|---|---|
| **HTTP** | **Recommended** when pulling a static/semi-static file from a web server or file host (e.g., GitHub raw URL) | Downloading a file that lives at a fixed or templated URL |
| **REST** | Preferred for **true API calls** — JSON responses, pagination, query parameters, custom headers/auth flows | Calling a REST API endpoint that returns structured JSON, not a flat file |

> 📌 Functionally they overlap significantly; the distinction is about *intent and ergonomics* — HTTP is simpler for "just fetch this file," REST offers richer handling for API-shaped interactions (pagination tokens, OAuth, JSON body construction).

### Base URL vs. Relative URL — the pattern to memorize
When creating an HTTP Linked Service, ADF asks for a **Base URL**; the Dataset built on top of it then supplies a **Relative URL**. This split lets **one Linked Service serve many datasets** at different paths under the same host.

```
Full URL:      https://raw.githubusercontent.com/<user>/<repo>/main/raw-data/fact_sales2.csv
Base URL   →   https://raw.githubusercontent.com          (Linked Service)
Relative URL → /<user>/<repo>/main/raw-data/fact_sales2.csv (Dataset)
```

**How to find a GitHub raw URL:** open the file in the GitHub UI → click **Raw** → the browser address bar now shows the direct file URL — copy it, then split it into base + relative as above.

### Hands-on: HTTP → Data Lake pipeline

1. New pipeline, e.g., `pipeline_get`.
2. Drag **Copy data** → rename e.g. `CopyGet`.
3. **Source → + New dataset** → search **HTTP** → **Continue** → format **CSV** → **Continue** → name it `SourceGet`.
4. **Linked service → + New**:
   - Name: `LS_HTTP_GitHub`.
   - **Base URL**: the host portion only (e.g., `https://raw.githubusercontent.com`) — *not* the full file path.
   - **Authentication type**: **Anonymous** (public file, no credentials needed).
   - **Test connection** → **Create**.
5. Back on the dataset: **Relative URL** = the remainder of the path after the host (e.g., `/<user>/<repo>/main/raw-data/fact_sales2.csv`).
6. **Preview data** to confirm the file is reachable and parses correctly.
7. **Sink → + New dataset** → ADLS Gen2, CSV → name `SinkGetCSV` → same Data Lake Linked Service as before → browse to the target folder (e.g., `destination/csvfiles`) → **leave file name blank** to auto-generate, matching source naming conventions where relevant.
8. **Debug** → confirm green.
9. Verify in the storage account: the file now exists in the lake, pulled directly from the internet — no manual download/upload step was ever performed.

### The folder-vs-file naming gotcha
If the sink Dataset's file path ends with a trailing `/` (implying "this is a directory"), ADF may preserve the *entire remote path as nested folders* rather than a single file, because a trailing slash signals a folder to the connector. If instead you specify an explicit file name (e.g., `file2.csv`) in the sink dataset, ADF writes a single flat file with that name — no extra folder hierarchy. **Rule of thumb:** be deliberate about whether the sink path ends in `/` (folder semantics) or a filename (file semantics); mismatches are a common cause of unexpectedly nested output.

---

## 8.4 Real Project Examples

| Industry | HTTP/REST Copy Activity usage |
|---|---|
| **Healthcare** | Pulling public CMS quality-measure reference files or vendor-published code sets (ICD/CPT updates) directly from a publisher's HTTPS endpoint into the lake on a schedule. |
| **Banking** | Ingesting daily FX rate files or regulatory reference data published by a central bank/regulator at a fixed HTTPS URL. |
| **Retail** | Partner/marketplace feeds (supplier catalogs, price lists) published as downloadable files at partner-hosted URLs, pulled nightly via HTTP Copy Activity. |
| **Manufacturing** | Equipment vendors publishing firmware/calibration reference CSVs at a fixed manufacturer URL, ingested for compliance tracking. |

---

## 8.5 Interview Preparation

### Beginner
**Q1. What two things does every Copy Activity side (source and sink) require? ⭐⭐⭐**
A Linked Service (connection) and a Dataset (specific data/location).

**Q2. HTTP vs REST connector — when do you use each? ⭐⭐**
HTTP for fetching a file at a (semi-)static URL; REST for true API interactions (JSON payloads, pagination, auth flows, query parameters).

**Q3. What are Base URL and Relative URL for?**
Base URL (on the Linked Service) is the connection's host; Relative URL (on the Dataset) is the specific path under that host — enabling one Linked Service to back many Datasets.

### Intermediate
**Q4. Copy Activity default retry behavior, and when would you change it? ⭐⭐**
Default is 0 retries, 30-second interval. Increase retries for flaky/rate-limited sources (external APIs); increase the interval for rate-limited endpoints to avoid repeated immediate failures.

**Q5. What happens if you leave the sink file name blank vs. specify one?**
Blank → ADF auto-generates a filename. Specified → deterministic output name, important when downstream consumers expect a fixed file path/name.

**Q6. Why might a sink path produce nested folders instead of one file unexpectedly?**
A trailing slash or folder-only path signals directory semantics to the connector, which can preserve upstream path structure as folders rather than writing a flat file — fix by specifying an explicit file name.

### Senior / Scenario
**Q7. Design a resilient ingestion for a partner's public HTTPS file feed that occasionally times out.**
Set retry (e.g., 3) with a sensible retry interval (e.g., 60s+), a bounded timeout well under the default 12h, alerting on failure (Monitor + Web Activity/Logic App notification), and idempotent sink naming (deterministic filenames or a "landing zone with load-date partition") so reruns don't create duplicate ambiguous files.

**Q8. Would you use Secure Output for a Copy Activity in a healthcare pipeline? Why?**
Yes, whenever activity input/output could surface PHI in Monitor's stored run history — Secure Output/Input redact that view, addressing a genuine HIPAA logging concern (see [phi-logging-review checklist] in production reviews).

### Tricky
**Q9. "Does Copy Activity delete the source file after copying?"** No — it **copies**, never moves, unless explicitly configured with a separate delete step (there is no built-in "move" semantic; you'd add a Delete activity after a successful copy if you truly need move behavior).
**Q10. "Can a single Linked Service serve multiple Datasets pointing at different files/folders?"** Yes — that's precisely the point of separating Linked Service (connection) from Dataset (specific data).

---

## 8.6 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| HTTP Linked Service "test connection" fails | Base URL includes path beyond the host, or trailing slash mismatch | Base URL = host only; move path segments to the Dataset's Relative URL |
| Unexpected nested folders in sink | Folder-style path / trailing slash instead of explicit file name | Specify an explicit sink file name when flat output is required |
| Activity times out well before expected | Default 12h timeout too generous for a job that should fail fast | Lower timeout to match realistic SLA |
| Repeated transient failures on an external API | Retry = 0 (default) | Set retry count + interval appropriate to the source's rate limits |
| Sensitive values visible in Monitor run history | Secure Output/Input not enabled | Enable for any activity touching PHI/PII |

---

## 8.7 Best Practices

- **Name activities and datasets meaningfully** (`CopyGet`, `SourceGet`, `SinkGetCSV`) — Monitor and dependency graphs become unreadable otherwise at scale.
- **Prefer HTTP for simple file fetches, REST for genuine API interactions** — using REST for a flat file adds unnecessary complexity; using HTTP for a paginated JSON API under-serves the need.
- **Always test the Linked Service connection** before building the Dataset on top of it — catches Base URL/auth mistakes early.
- **Be deliberate with sink file naming** — auto-generated names are fine for "just land it," explicit names are necessary when downstream systems or later pipeline steps expect a specific path.
- **Set retries and timeouts to match the source's real-world reliability**, not the defaults blindly.

---

## 8.8 Revision Notes

### Key takeaways
1. Copy Activity = universal data-mover; needs a Linked Service + Dataset on **both** source and sink.
2. Default settings: **Timeout 12h, Retry 0, Retry interval 30s** — tune per real source reliability.
3. **HTTP** for static file fetches; **REST** for true API interactions.
4. **Base URL** (Linked Service, host only) + **Relative URL** (Dataset, path) = one connection, many datasets.
5. Blank sink filename → auto-generated; explicit filename → deterministic, flat output (watch trailing slashes).
6. Copy Activity **copies**; it never deletes/moves the source.

### Cheat sheet
```
Copy Activity needs: source(LinkedService+Dataset) + sink(LinkedService+Dataset)
Defaults: timeout=12h retry=0 retryInterval=30s
HTTP  -> simple file fetch (GitHub raw, static URL)
REST  -> real API (JSON, pagination, auth)
Base URL (LS) = host only        Relative URL (Dataset) = path
Blank sink filename -> auto-generated     Explicit filename -> deterministic
Secure Output/Input -> redact PHI/PII from Monitor logs
```

### Flashcards
| Q | A |
|---|---|
| What two things does Copy Activity need per side? | Linked Service + Dataset |
| Default retry count? | 0 |
| Default retry interval? | 30 seconds |
| Default activity timeout? | 12 hours |
| Connector for a static file at a URL? | HTTP |
| Connector for a JSON API with pagination? | REST |
| Where does Base URL live? | The Linked Service |
| Where does Relative URL live? | The Dataset |
| Setting that redacts Monitor logs? | Secure Output / Secure Input |

### Quick revision (30 seconds)
Copy Activity moves data using a Linked Service + Dataset pair on both source and sink; it copies, never deletes. HTTP suits static file fetches (Base URL on the Linked Service, Relative URL on the Dataset); REST suits real APIs. Tune retry/timeout to the source's actual reliability, and enable Secure Output for PHI-bearing activities. Next: Get Metadata, If Condition, and For Each combine into a real production pattern — selectively copying only files matching a naming rule, using parameterized datasets.
