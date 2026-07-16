# Appendix D — Final Revision Notes & Master Cheat Sheet

> A compressed, exam/interview-ready pass over the entire book. Use this the night before an interview, or as a weekly spaced-repetition review. Each section links back to its full chapter.

## D.1 Azure Foundations Cheat Sheet (Ch. 1–6)

| Concept | One-line memory hook |
|---|---|
| IaaS / PaaS / SaaS | "I manage the OS, Azure manages the OS, Azure manages everything" |
| Region vs. Availability Zone vs. Availability Set | Region = geography, AZ = separate building, Set = separate rack in the same building |
| LRS → ZRS → GRS → GZRS | Increasing cost & DR scope: 1 site/3 copies → 1 region/3 zones → 2 regions → 2 regions + zone redundancy in primary |
| Tenant → Subscription → Resource Group → Resource | The four-level Azure hierarchy, top to bottom |
| Blob Storage vs. ADLS Gen2 | ADLS Gen2 = Blob Storage + hierarchical namespace (real folders + ACLs) |
| Hot / Cool / Cold / Archive | Decreasing storage cost, increasing retrieval cost/latency; Archive needs rehydration |
| Cosmos DB partition key | Choose high-cardinality, evenly-distributed access pattern key — bad key = "hot partition" |

**Flashcard:** *Q: What single checkbox turns a Blob Storage account into a data lake? A: "Enable hierarchical namespace" at creation time.*

## D.2 ADF Core Cheat Sheet (Ch. 7–11)

- **Linked Service** = connection. **Dataset** = the specific table/file the connection points to. **Pipeline** = the workflow. **Activity** = one step.
- **Copy Activity** needs: source dataset + sink dataset (each backed by a linked service) + optional mapping.
- **Mapping Data Flow** = visual transforms, compiles to Spark under the hood, runs on ADF-managed clusters (spin-up/spin-down handled for you).
- **Wrangling Data Flow** = Power Query-style, business-analyst-friendly, less common in enterprise pipelines than Mapping Data Flow.
- **Parameter vs. Variable**: Parameter = set by caller, immutable during run. Variable = mutable, changed mid-pipeline via Set/Append Variable.
- **Control flow activities**: Get Metadata (inspect), For Each (loop), If Condition (branch), Switch (multi-branch), Until (loop-until-condition), Lookup (fetch a value/row set), Execute Pipeline (call another pipeline), Web/REST Activity (arbitrary HTTP call).
- **Triggers**: Schedule (calendar-based), Tumbling Window (fixed-size time slices with retry/dependency support), Storage Event (blob created/deleted, needs Event Grid provider registered).
- **Debug vs. Publish**: Debug runs against your draft, uncommitted state; Publish compiles the current Git branch into the live factory + generates ARM templates.

**Flashcard:** *Q: What's the key architectural difference between Parameters and Variables? A: Parameters are read-only inputs set at invocation; Variables can be reassigned during the pipeline run.*

## D.3 Integration Runtime Cheat Sheet (Ch. 12)

| IR Type | Use when | Key trait |
|---|---|---|
| Azure IR (Auto-Resolve) | Everything reachable over public internet / Azure backbone | Fully managed, no install |
| Self-Hosted IR (SHIR) | On-prem or private-network source/sink | You install + maintain the agent; one SHIR can serve multiple factories |
| Azure-SSIS IR | Lift-and-shift existing SSIS packages | Provisions a managed VM cluster running the SSIS engine |

**Flashcard:** *Q: Your source is an on-prem SQL Server with no public endpoint. Which IR? A: Self-Hosted Integration Runtime, installed on a machine with network line-of-sight to that server.*

## D.4 Dynamic Pipelines & Incremental Load Cheat Sheet (Ch. 13–14, 33)

- Dynamic pipelines commonly use an **array-of-dictionaries parameter** + For Each, referencing each item's fields via `item().propertyName`.
- `range(0, N)` generates a numeric sequence for month/day iteration when building dynamic date-based API calls.
- **Watermarking pattern**: Lookup(last watermark) → Lookup(current max value from source) → Copy Activity filtered `WHERE column > @{lastWatermark} AND column <= @{newWatermark}` → update the watermark store (SQL table or JSON file) only after a successful copy.
- **CDC vs. Watermarking**: CDC = automatic, ADF-only, less transparent. Watermarking = manual, fully portable (works in ADF and Synapse identically), easier to debug.

**Flashcard:** *Q: Why update the watermark only after the copy succeeds, never before? A: If the pipeline fails mid-copy, the next run must retry the same window — updating early would silently skip unprocessed rows.*

## D.5 Git / DevOps / CI-CD Cheat Sheet (Ch. 18)

- Feature branch → PR → merge to collaboration branch → **Publish** (compiles to ARM template, written to `adf_publish` branch) → release pipeline deploys the ARM template to the next environment.
- ADF's "Publish" button is doing the build step; Azure DevOps Release Pipelines do the deploy step.
- Never hand-edit `adf_publish` — it's generated output.

**Flashcard:** *Q: What branch does Publish write ARM templates to by default? A: `adf_publish`.*

## D.6 Databricks & Unity Catalog Cheat Sheet (Ch. 19–24)

- **Control Plane** (Databricks-managed: UI, notebooks, cluster config) vs. **Compute/Data Plane** (your subscription: VMs, storage).
- **Unity Catalog hierarchy**: Metastore (1 per region) → Catalog → Schema → Table / View / Volume / Function.
- **Access Connector** = managed identity granting Unity Catalog access to a storage account (Storage Blob Data Contributor role).
- **Managed table**: `DROP TABLE` deletes data + metadata. **External table**: `DROP TABLE` deletes metadata only.
- **Volume**: governs non-tabular files; Managed or External (External needs the explicit `EXTERNAL` keyword in `CREATE VOLUME`).
- **Delta Lake transaction log** (`_delta_log`): ordered JSON commit files → enables ACID, versioning, time travel.
- Classic UPDATE = full file rewrite + tombstone old file (retained for time travel until `VACUUM`). Modern optimization: **deletion vectors** avoid full rewrite for small changes.
- **Time travel**: `SELECT * FROM table VERSION AS OF n` / `TIMESTAMP AS OF ts`; restore with `RESTORE TABLE table TO VERSION AS OF n`.
- **Clone**: Shallow = metadata + pointers to original data files (fast, cheap, dependent on source). Deep = full physical data copy (independent, slower).
- **Autoloader**: `spark.readStream.format("cloudFiles")` + schema location + checkpoint location → processes only new files incrementally.

**Flashcard:** *Q: You DROP a Managed table by accident. Is the data gone? A: In Unity Catalog, no — `UNDROP TABLE` recovers it within a 7-day grace period; the underlying files are only hard-deleted after that window.*

## D.7 Synapse & Dimensional Modeling Cheat Sheet (Ch. 25–30)

- **Serverless SQL Pool**: pay-per-query, never owns data, queries lake files via external tables or `OPENROWSET`.
- **Dedicated SQL Pool**: provisioned MPP compute, billed hourly, owns and stores data physically.
- **Polybase chain**: Master Key → Database Scoped Credential → External Data Source → External File Format → External Table.
- **CETAS**: runs a query, writes Parquet files, creates an external table over them — one-shot, not auto-refreshing.
- **Star schema**: all dimensions join directly to the fact table (≈90% of real designs). **Snowflake schema**: some dimensions join through other dimensions.
- **Fact table**: measures + surrogate keys only. **Dimension table**: descriptive context columns + a surrogate key (and the natural/business key).
- **Surrogate key**: simple sequential integer, generated by the warehouse, used for all fact-dimension joins instead of the natural key.
- **SCD Types**: Type 0 = never changes. Type 1 = overwrite (no history). Type 2 = new row + effective/expiry dates + current flag (full history). Type 3 = add a "previous value" column (limited history).
- **Classic fan-out bug**: joining a fact table to a dimension with duplicate natural keys multiplies fact rows — always dedupe the dimension side (or join on the surrogate key) before joining to facts.

**Flashcard:** *Q: Business wants full history of every customer address change. Which SCD type? A: Type 2 (new row per change, with effective/expiry dates and a current-row flag).*

## D.8 Spark Performance Cheat Sheet (Ch. 33)

- **AQE (Adaptive Query Execution)**, default since Spark 3.0: re-optimizes the physical plan at runtime using real stats.
  - Switches join strategy (e.g., sort-merge → broadcast) once actual table sizes are known.
  - Splits skewed partitions in a join to prevent one task from bottlenecking the whole stage.
  - Coalesces excessive small shuffle partitions after a wide transformation.
- **Executor sizing**: balance cores-per-executor (too many → JVM GC/overhead issues; too few → underutilized parallelism) against available cluster memory; there's no universal number — size from actual data volume and shuffle behavior.

**Flashcard:** *Q: A join is slow before AQE kicks in but fast afterward — why? A: AQE observed the real (small) size of one side at runtime and switched from a sort-merge join to a broadcast join.*

## D.9 Security Cheat Sheet (Ch. 15, 20, 27, 32, 36)

- Secrets always live in **Azure Key Vault** — never hardcoded in pipeline JSON, notebooks, or ARM templates.
- Key Vault access needs RBAC granted to **both** the human/user (to manage secrets) and the consuming identity (Managed Identity/Service Principal) that reads them at runtime.
- **Managed Identity** — no credential to rotate, preferred whenever the caller is Azure-native.
- **Service Principal** — used when the caller is external to Azure's identity plane, or a tool lacks Managed Identity support.
- A classic real-world mistake: copying a Key Vault secret's **ID** (URI) instead of its **value** — always retrieve/reference the value, never assume the identifier is usable as a credential.

**Flashcard:** *Q: Why prefer Managed Identity over a Service Principal with a stored secret? A: No credential exists to leak, rotate, or expire — Azure AD manages the identity's lifecycle automatically.*

## D.10 Top 25 Interview Questions — Rapid Fire

1. **ETL vs. ELT?** — Transform-before-load vs. load-then-transform-in-target; ELT dominates modern cloud/big-data architectures. (Ch. 7)
2. **Linked Service vs. Dataset?** — Connection vs. the specific data the connection points to. (Ch. 7)
3. **Copy Activity vs. Data Flow?** — Simple move/light-transform vs. full Spark-backed visual transformation engine. (Ch. 7, 10)
4. **Three IR types and when to use each?** — Azure/Self-Hosted/Azure-SSIS; see D.3 above. (Ch. 12)
5. **Parameter vs. Variable?** — Immutable input vs. mutable in-run state. (Ch. 9, 11)
6. **How do you build a dynamic, metadata-driven pipeline?** — Array-of-dictionaries parameter + For Each + `item()` references. (Ch. 13)
7. **Watermarking vs. CDC?** — See D.4 above. (Ch. 14, 33)
8. **Three trigger types?** — Schedule, Tumbling Window, Storage Event. (Ch. 11)
9. **What does Publish actually do?** — Compiles the branch into ARM templates in `adf_publish`. (Ch. 18)
10. **Managed vs. External table?** — Data ownership on DROP. (Ch. 20)
11. **What is Unity Catalog's hierarchy?** — Metastore → Catalog → Schema → Table/View/Volume. (Ch. 20)
12. **How does Delta Lake enable time travel?** — Retained tombstoned files + ordered `_delta_log` history. (Ch. 23)
13. **Shallow vs. Deep Clone?** — Pointer-only vs. full physical copy. (Ch. 24)
14. **How does Autoloader avoid reprocessing files?** — Checkpoint location tracks already-ingested files. (Ch. 24)
15. **Serverless vs. Dedicated SQL Pool?** — Pay-per-query over lake files vs. provisioned MPP warehouse compute. (Ch. 27)
16. **What is Polybase, end to end?** — Master Key → Credential → External Data Source → File Format → External Table. (Ch. 27)
17. **Star vs. Snowflake schema?** — Direct dimension-to-fact joins vs. dimension-through-dimension hierarchy. (Ch. 28)
18. **What is a surrogate key and why use one?** — System-generated integer replacing complex natural keys for fast joins. (Ch. 28)
19. **Explain SCD Types 0–3.** — See D.7 above. (Ch. 30)
20. **What causes a join fan-out and how do you prevent it?** — Duplicate keys on the "one" side of the join; dedupe before joining. (Ch. 29)
21. **What does AQE actually do?** — Runtime join-strategy switching, skew handling, partition coalescing. (Ch. 33)
22. **Managed Identity vs. Service Principal — when each?** — Azure-native caller vs. external/unsupported caller. (Ch. 20, 36)
23. **Where do ADF secrets belong?** — Azure Key Vault, referenced not hardcoded. (Ch. 15, 32)
24. **Walk through your capstone project's architecture.** — Dynamic API ingestion (ADF) → PySpark transform (Databricks, Service Principal auth) → Delta gold layer → Power BI via Partner Connect. (Ch. 35–37)
25. **What's the biggest real mistake you've seen/made, and what did it teach you?** — Use a genuine example (e.g., zero-padding month bug, DISTINCT+ROW_NUMBER() fan-out, Key Vault ID-vs-value mixup) — interviewers value demonstrated debugging reasoning over a flawless-sounding fabrication.

## D.11 How to Use This Book Going Forward

- **First pass (learning)**: Read chapters in order, Part I → VII, building each mental model on the last.
- **Second pass (reinforcement)**: Re-read only the "Revision Notes," "Common Errors," and "Interview Prep" sections of each chapter.
- **Pre-interview (compression)**: This appendix (D) + Appendix C (FAQ) + the star-rated (⭐⭐⭐) interview points inside each chapter.
- **On-the-job reference**: Use Appendix A (Glossary) and the per-chapter Comparison Tables as a fast lookup when a design decision needs justification.
