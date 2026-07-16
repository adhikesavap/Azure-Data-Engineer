# Chapter 14 — REST/JSON Ingestion & the Modern (Watermark-Table-Free) Incremental Load Pattern

> **Part III — Azure Data Factory: Real Project & Advanced Patterns**
>
> This chapter covers the project's "hardest, most valuable" section: **incremental loading against a data lake, without a SQL watermark table.** Traditional ADF courses teach watermark tables — a SQL table tracking the last-loaded timestamp. In a **lakehouse** world, where "we do not create tables, we treat files as our table," that pattern doesn't fit. This chapter builds the modern replacement: a **JSON file in the lake acting as the watermark**, combined with **Lookup activities**, **string interpolation expressions**, and a **self-updating "watermark copy activity."** It also covers pulling JSON data from a REST/HTTP API source, and the array-parameter pitfall that trips up every first attempt at parent/child pipeline composition.

---

## 14.1 Ingesting JSON from a REST/HTTP API Source

Before tackling incremental load, the project ingests a companion dataset published as **JSON** at a public GitHub URL — reinforcing HTTP/REST concepts from Chapter 8 with a JSON twist and introducing the **Web Activity**.

### Web Activity — a raw API call, Postman-style
**Web Activity** issues an arbitrary HTTP request (GET/POST/PUT/etc.) and surfaces the **raw response** in its Output — functionally similar to Postman, useful for testing an endpoint, triggering a webhook, or calling an API whose response you need to *inspect or branch on*, rather than land wholesale into storage.

- Settings: **URL**, **Method** (GET/POST/…), **Authentication** (None/Basic/Managed Identity/etc.), **Headers** (custom headers, e.g., API keys).
- When the API's response body **is** the data you want verbatim (as with a GitHub-hosted JSON file), **Copy Activity is the better tool** — it lands the response directly into the sink without you handling escape characters or parsing the wrapped response envelope yourself.

### Copy Activity with an HTTP source, JSON format
1. Get the file's **raw URL** from GitHub (click **Raw**, not the rendered file view — copying the rendered page's URL is a common mistake that returns HTML wrapper content instead of pure JSON).
2. Source Dataset: **HTTP** connector, format **JSON**; Linked Service's **Base URL** = host only (`https://raw.githubusercontent.com`); Dataset's **Relative URL** = the rest of the path.
3. Sink Dataset: ADLS Gen2, format **JSON** (deliberately *not* converted to CSV/Parquet here — kept as JSON specifically so later chapters can practice **transforming JSON objects** inside Data Flow).
4. **Mapping tab → Import schema** — for JSON, this correctly unpacks nested fields (e.g., `airport_id`, `airport_name`, `city`, `country`) rather than treating the whole payload as one opaque blob.
5. Connect Web Activity → Copy Activity via **On Success** if a preceding API-existence check is desired (in this simple case, Web Activity is largely demonstrative — the Copy Activity alone would suffice for a straightforward "land this JSON file" job).

---

## 14.2 Why Traditional Watermark Tables Don't Fit a Lakehouse

### The classical pattern (what you may already know)
A **watermark table** is a small SQL table (often one row per source table) storing the **maximum value of a tracking column** (usually a timestamp or an incrementing ID) from the last successful load. Each run: (1) read the stored watermark, (2) pull only rows newer than it, (3) update the watermark table with the new maximum, ready for next time.

### Why it breaks down in a lake-first architecture
The whole point of a data lake / lakehouse is that **files are the primary storage unit** — there may be no always-on relational database sitting beside the lake purely to hold a one-row watermark table. Provisioning and maintaining a SQL database *just* to track load state is architecturally backward when everything else is file-based. **The modern replacement: store the watermark value in a small JSON file, living in the lake itself**, read and updated by ADF activities using the exact same Lookup/Copy mechanics you already know.

> 📌 **Framing for interviews:** this isn't "avoid SQL because SQL is bad" — it's **architectural consistency**. If your storage substrate is a lake, your metadata (including load-state tracking) should live in that same substrate rather than introducing a separate database dependency purely for bookkeeping.

---

## 14.3 The Watermark-Free Pattern — Full Architecture

### The moving parts
| Component | Role |
|---|---|
| **`monitor/lastload/lastload.json`** | A tiny JSON file holding one key, e.g. `{ "lastload": "1900-01-01" }` — the **watermark file** |
| **`monitor/emptyjson/empty.json`** | A genuinely empty JSON file (`{}`) — used as a dummy **source** for the "update the watermark" copy step |
| **Lookup Activity ("last load")** | Reads `lastload.json` and returns its content as the activity's output |
| **Lookup Activity ("latest load")** | Runs `SELECT MAX(booking_date) AS latest_load FROM dbo.fact_bookings` against the SQL source — returns the *new* high-water mark for this run |
| **Copy Activity (main data copy)** | Pulls only rows where `booking_date > <lastload>` (and optionally `<= <latestload>`) from SQL into the bronze lake, in Parquet |
| **Copy Activity ("watermark update")** | Copies the (empty) dummy JSON to the `lastload.json` path, **injecting `latestload` as an Additional Column** — effectively overwriting the watermark file with the new value |

```mermaid
flowchart TD
    LL["Lookup: Last Load<br/>reads monitor/lastload/lastload.json<br/>-> lastload = '1900-01-01' (or prior run's value)"]
    LT["Lookup: Latest Load<br/>SELECT MAX(booking_date) AS latest_load<br/>FROM dbo.fact_bookings"]
    LL --> CA["Copy Activity: main data<br/>query: SELECT * FROM fact_bookings<br/>WHERE booking_date > '@{activity('LastLoad').output.firstRow.lastload}'<br/>AND booking_date <= '@{activity('LatestLoad').output.firstRow.latest_load}'<br/>sink: bronze/sql/ (Parquet, no fixed filename)"]
    LT --> CA
    CA -->|On Success| WM["Copy Activity: watermark update<br/>source: empty.json (dummy)<br/>+ Additional Column 'lastload' =<br/>@{activity('LatestLoad').output.firstRow.latest_load}<br/>sink: overwrite lastload.json"]
```

### Step-by-step build

**1. Create the watermark scaffolding in the lake.**
In the `bronze` container: create `monitor/lastload/lastload.json` containing `{"lastload": "1900-01-01"}` (an intentionally ancient date, meaning "nothing has ever loaded yet" — the standard **sentinel value** for an uninitialized watermark), and `monitor/emptyjson/empty.json` containing just `{}`.

**2. Build the "Last Load" Lookup Activity.**
**Lookup** is the activity that **returns the content of a file** as structured output — "it looks up the file and gives you what's inside." Point its Dataset at `lastload.json` (JSON format). Its output shape: `firstRow.lastload` (assuming "First row only" is checked, which it should be for a single-value config file).

**3. Build the "Latest Load" Lookup Activity.**
Point it at the **SQL Linked Service**, using a **Query** (not a static Table selection) — because incremental logic requires a computed value, not a raw table dump:
```sql
SELECT MAX(booking_date) AS latest_load FROM dbo.fact_bookings;
```
Output: `firstRow.latest_load`.

**4. Build the main Copy Activity with a parameterized, expression-driven query.**
Source → **Query** mode (not Table mode — Table mode can't express a WHERE clause):
```sql
SELECT * FROM dbo.fact_bookings
WHERE booking_date > '@{activity('LastLoad').output.firstRow.lastload}'
AND booking_date <= '@{activity('LatestLoad').output.firstRow.latest_load}'
```
**Why the `@{ }` interpolation syntax matters:** ADF query text is fundamentally a **string**. To splice a dynamic expression's *value* into the middle of that string (rather than have the whole string treated as literal text), you wrap the expression in `@{ }` — directly analogous to **Python f-strings** (`f"...{variable}..."`) or JavaScript template literals. Forgetting the `@{ }` wrapper (or including the wrong nested path) is the single most common mistake in this pattern.

**On the first-ever run**, `lastload` = `1900-01-01`, so the WHERE clause matches **every row** — this single query elegantly handles **both initial load and every subsequent incremental load** with **one pipeline, no branching logic, no separate "first run vs. subsequent run" pipelines**. This is explicitly called out as the *modern* approach: older patterns built entirely separate initial-load and incremental-load pipelines; the watermark-driven query collapses both into one.

**5. Sink the main copy to Parquet, with no fixed filename.**
Deliberately **leave the sink filename blank** — if you specify a static name, each run's file would **overwrite** the previous run's data instead of accumulating new files per run. Auto-generated names (or a date-stamped naming expression) preserve every incremental batch as its own file in the bronze folder.

**6. Build the "watermark update" Copy Activity — the self-updating trick.**
This is the pattern's most novel move: rather than writing to a SQL watermark table, you **run a Copy Activity whose actual data payload is irrelevant** — source is the intentionally **empty** `empty.json` — and whose real purpose is to **inject a fresh value into the watermark file via an Additional Column**:
- **Source**: `empty.json` (the dummy/empty file).
- **Additional Columns** (a Copy Activity feature that lets you append literal or dynamic-content columns not present in the source): add a column named `lastload`, value = **dynamic content** → `@activity('LatestLoad').output.firstRow.latest_load`.
- **Sink**: the *same* `lastload.json` path — **overwriting** it with a new file containing `{"lastload": "<this run's latest_load value>"}`.
- Connect this Copy Activity **On Success** of the main data Copy Activity — the watermark only advances if the actual data copy genuinely succeeded (the same On-Success safety discipline from Chapter 11's Delete activity).

**Result:** every successful run reads the old watermark, pulls only newer rows, lands them, and then **rewrites the watermark file** with the new high-water mark — with **zero SQL DDL, zero dedicated watermark database**, entirely file-based, consistent with a lakehouse's storage philosophy.

---

## 14.4 Verifying the Pattern — The Three-Run Test

The course performs a genuinely rigorous validation sequence, worth replicating as a habit for any incremental-load pipeline you build:

1. **Run 1 (initial load):** with only ~865 of 1,000 total source rows present, run the pipeline. Expect: all ~865 rows copied; `lastload.json` updated from `1900-01-01` to the current max `booking_date`.
2. **Run 2 (no new data, immediate re-run):** run again with **no source changes**. Expect: the query's `WHERE booking_date > <lastload>` now matches **zero rows** — the Copy Activity **succeeds** (not a failure) but writes an essentially empty output file (the course notes a ~409-byte file — Parquet's minimal file-format overhead with zero data rows). **This proves idempotency**: re-running without new data does not re-copy or duplicate anything.
3. **Run 3 (new data inserted, dated after the last watermark):** insert the remaining ~35 rows into SQL, with `booking_date` values placed **after** the current watermark. Run again. Expect: exactly those ~35 new rows copied — nothing more, nothing less; `lastload.json` advances again to the new maximum.

> 💡 **Why this three-run test matters beyond this lab:** "run it once and see green" only proves the happy path. **Re-running immediately with no new data**, and then **running again after adding exactly the expected new data**, are the two checks that actually validate incremental-load *correctness* (no duplicates, no gaps) — a discipline worth carrying into every incremental pipeline you build professionally.

---

## 14.5 The Array Parameter Pitfall in Parent/Child Pipelines ⭐⭐⭐

Building the **parent pipeline** (composing `pipeline_onprem_ingestion`, `pipeline_api_ingestion`, `pipeline_incremental_ingestion` via **Execute Pipeline**, per Chapter 11's pattern) surfaces a critical, easy-to-lose-a-day-to gotcha:

### The trap
When an **Execute Pipeline** activity needs to supply a value for a child pipeline's parameter, you might try typing/pasting the value **directly into the parameter's input box** in the Execute Pipeline activity's configuration UI. For **string parameters**, this works fine. **For Array (and other complex) parameter types, it silently fails** — ADF converts whatever you typed into a **string representation**, and the child pipeline then receives a string where it expected an array, producing confusing type-mismatch errors that give no hint the root cause is "you typed the value directly instead of referencing it."

### The fix — always pass complex values via parameter references, never literal entry
1. On the **parent pipeline**, declare its **own** parameters mirroring the child's (same names, same types — e.g., an Array parameter `files` with the actual JSON array as its default value).
2. In the Execute Pipeline activity's parameter-value box, **do not type the array literally** — instead click **Add dynamic content** and reference the **parent's own parameter**: `@pipeline().parameters.files`.
3. This passes the value **by reference/expression**, preserving its actual type (Array stays Array), rather than by literal text entry (which silently stringifies it).

> 📌 **Best-practice statement, worth memorizing verbatim for interviews:** *"You do not directly feed values into an Execute Pipeline activity's child parameters — you create matching parameters on the parent pipeline and bypass (pass through) their values into the children."* This is explicitly framed as an interview-worthy "best practices" question, not just a workaround.

```mermaid
flowchart LR
    subgraph Parent["Parent pipeline parameters"]
        PP["files: Array<br/>= [{filename:'dim_passenger.csv'}, ...]"]
    end
    subgraph EP["Execute Pipeline activity"]
        direction TB
        Wrong["❌ Type the array literally<br/>into the child's parameter box<br/>-> silently becomes a STRING"]
        Right["✅ Add dynamic content:<br/>@pipeline().parameters.files<br/>-> type preserved as Array"]
    end
    PP -.-> Right
    Right --> Child["Child pipeline's 'files' parameter<br/>receives a true Array"]
```

---

## 14.6 Real Project Examples

| Industry | Watermark-free incremental load usage |
|---|---|
| **Healthcare** | Nightly incremental extraction of new/updated encounter records using a lake-resident JSON watermark, avoiding a dedicated tracking database purely for load-state bookkeeping. |
| **Banking** | Incremental transaction ingestion where the watermark file itself sits in a tightly access-controlled lake zone, auditable alongside the data it governs — one consistent security boundary instead of two (lake + separate watermark DB). |
| **Retail** | Daily incremental order ingestion; the three-run test (initial, no-op, new-data) run as a standard pre-production validation checklist item for every new incremental pipeline. |
| **Manufacturing** | Incremental sensor-reading ingestion keyed on a reading timestamp, watermark JSON updated per production line, avoiding N separate watermark tables for N production lines. |

---

## 14.7 Interview Preparation

### Beginner
**Q1. What is a watermark in incremental loading? ⭐⭐⭐**
The maximum value (typically a timestamp) of the tracking column successfully loaded so far — used to filter the next run to only newer rows.

**Q2. What does the Lookup activity do? ⭐⭐**
Returns the content of a file (or the result of a query) as structured output, usable by downstream activities via expressions.

### Intermediate
**Q3. Why might a modern lakehouse-oriented pipeline avoid a traditional SQL watermark table? ⭐⭐⭐**
Architectural consistency — if the storage substrate is a file-based lake, load-state metadata should live there too (as a small JSON file), rather than requiring a separate SQL database purely to track one value.

**Q4. Explain the `@{ }` interpolation syntax in an ADF query string and why it's needed. ⭐⭐⭐**
ADF query text is a string; `@{ }` splices a dynamic expression's *evaluated value* into that string (analogous to Python f-strings/JS template literals) rather than leaving the whole string as static literal text.

**Q5. Why does the same query handle both initial load and incremental load without branching logic?**
The watermark starts at a sentinel value (e.g., `1900-01-01`) meaning "nothing loaded yet"; a `WHERE column > watermark` filter naturally matches everything on the first run and only new rows thereafter — one query, no separate initial-load pipeline needed.

**Q6. What is the purpose of the "empty.json" dummy file in the watermark-update Copy Activity? ⭐⭐**
It's an intentionally irrelevant data payload — the real purpose of that Copy Activity is injecting the new watermark value via an **Additional Column**, overwriting the watermark file; the empty source just satisfies Copy Activity's requirement for *some* source.

### Senior / Architecture
**Q7. Design an incremental-load validation checklist for a new pipeline before it goes to production.**
At minimum: (1) initial run with partial data — verify full expected count loads and watermark advances correctly; (2) immediate re-run with no new data — verify zero duplicate rows and pipeline still succeeds; (3) run after inserting genuinely new data past the current watermark — verify only the new rows load. This three-run test catches both duplication bugs and off-by-one boundary errors in the watermark comparison.

**Q8. What's the risk of specifying a static sink filename in the main incremental Copy Activity, and how is it avoided?**
A static filename causes each run to **overwrite** the previous run's landed file instead of accumulating a new file per batch — losing historical incremental batches. Leave the filename unset (or use a dynamic, run-specific naming expression) so each run lands as its own distinct file.

**Q9. Why must Execute Pipeline parameter values for Array types be passed via `@pipeline().parameters.<name>` rather than typed literally?**
Typing a complex value directly into the Execute Pipeline activity's parameter box silently coerces it to a string representation; only referencing a parent-level parameter of the matching type preserves the actual Array type through to the child pipeline.

### Scenario / Tricky
**Q10. "Our incremental pipeline re-copies the same rows every run even though the watermark file looks correct."** Check whether the query is reading the watermark's *raw JSON structure* correctly (e.g., `firstRow.lastload` vs. accidentally referencing the whole Lookup output object) and whether the watermark-update Copy Activity is actually wired **On Success** after the main copy — if it's disconnected or on the wrong connector, the file never advances.
**Q11. "Array parameter passed to a child pipeline throws a type mismatch even though it looks identical."** Almost certainly the value was typed literally into the Execute Pipeline's parameter box instead of referenced via `@pipeline().parameters.<name>` — check for accidental stringification.

---

## 14.8 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| "Date/time conversion failed when converting date... from character string" | Referenced the whole Lookup output object/key-value pair in the query instead of just its value (e.g., used the field name+value pair, not `firstRow.latest_load` alone) | Reference only the specific field's value in the `@{ }` expression |
| Watermark file never updates | Watermark-update Copy Activity not connected On Success, or pointed at the wrong sink path | Verify the connector and confirm the sink path matches the actual watermark file location |
| Re-running produces duplicate rows | WHERE clause boundary wrong (e.g., missing the `>` vs `>=` distinction, or watermark not actually advancing) | Confirm strict `>` on the lower bound and that the watermark file is genuinely being overwritten each run |
| Each run overwrites prior incremental data in the lake | Static sink filename specified | Leave filename blank / use a dynamic per-run name |
| Execute Pipeline array parameter arrives as a string in the child | Value typed literally instead of referenced | Declare a matching parent parameter; pass via `@pipeline().parameters.<name>` |
| Parquet output "succeeds" with 0 rows and a tiny file size | Correct behavior when no new rows matched the watermark filter | Not an error — this is the expected idempotent no-op case |

---

## 14.9 Best Practices

- **Store watermark state as a lake-resident JSON file** when your architecture is lake-first — don't introduce a SQL dependency purely for bookkeeping.
- **Always use a sentinel "beginning of time" value** (e.g., `1900-01-01`) for an uninitialized watermark, so one query naturally covers both initial and incremental loads.
- **Never hardcode a sink filename** on an incrementally-landing Copy Activity — preserve each run's output as a distinct file.
- **Gate the watermark-update step strictly On Success** of the real data copy — advancing the watermark after a failed/partial copy would silently skip un-loaded rows forever.
- **Run the three-pass test (initial / no-op re-run / new-data run)** before considering any incremental pipeline production-ready.
- **Pass complex (Array/Object) parameters between pipelines only via `@pipeline().parameters.<name>` references**, never by typing literal values into an Execute Pipeline activity's parameter box.

---

## 14.10 Revision Notes

### Key takeaways
1. Modern, lakehouse-consistent incremental loading replaces SQL watermark tables with a **JSON watermark file living in the lake**.
2. **Lookup activity** reads that file's (or a query's) content into a usable expression output; **`@{ }` interpolation** splices expression values into query strings (like an f-string).
3. One query — `WHERE col > lastload AND col <= latestload` — handles **both initial and incremental loads**, thanks to a sentinel starting value.
4. The **watermark-update Copy Activity** uses a dummy empty-JSON source plus an **Additional Column** to inject the new watermark value, overwriting the watermark file — no SQL DDL involved.
5. Validate with a **three-run test**: initial load, no-op re-run, new-data run.
6. **Array/complex parameters must be passed between pipelines via `@pipeline().parameters.<name>`**, never typed literally — typing silently stringifies them.

### Cheat sheet
```
Watermark file  : monitor/lastload/lastload.json  { "lastload": "1900-01-01" }
Lookup activity : reads file/query -> activity('Name').output.firstRow.<field>
Query pattern   : WHERE col > '@{activity('LastLoad').output.firstRow.lastload}'
                        AND col <= '@{activity('LatestLoad').output.firstRow.latest_load}'
Watermark update: Copy(source=empty.json, +AdditionalColumn lastload=@{...latest_load})
                  sink = overwrite lastload.json, gated On Success
Sink filename   : leave blank for incremental data (never hardcode)
Array params    : parent param -> @pipeline().parameters.<name>  (never type literally)
Test sequence   : initial load -> no-op re-run -> new-data run
```

### Flashcards
| Q | A |
|---|---|
| Activity that reads a file's content into expression output? | Lookup |
| Syntax to splice an expression's value into a query string? | `@{ expression }` |
| Sentinel value for "never loaded before"? | A very old date, e.g. `1900-01-01` |
| Feature used to inject the new watermark value during the update copy? | Additional Columns |
| Why leave the incremental sink filename blank? | So each run lands as its own file, not an overwrite |
| Correct way to pass an Array parameter to a child pipeline? | `@pipeline().parameters.<name>` reference, not literal typing |
| What proves a pipeline is truly idempotent? | Re-running with no new data copies zero rows without erroring |

### Quick revision (30 seconds)
Replace the SQL watermark table with a small JSON file in the lake; a Lookup activity reads it, a second Lookup gets `MAX(trackingColumn)` from the source, and one query (`WHERE col > lastload AND col <= latestload`, spliced in via `@{ }`) handles both initial and incremental runs thanks to a sentinel starting value. A follow-up Copy Activity (dummy empty-JSON source + an Additional Column carrying the new watermark) overwrites the watermark file, gated strictly On Success. Validate with three runs: initial, no-op, new-data. Separately: never type Array/Object values directly into an Execute Pipeline activity's parameter box — always reference a matching parent-level parameter, or the value silently becomes a string. Next: Logic Apps for production pipeline alerting, and setting up Git/Azure DevOps source control for the whole project.
