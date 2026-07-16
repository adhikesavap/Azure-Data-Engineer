# Appendix C — Frequently Asked Questions

### Getting started

**Q: Do I need to know Python or Spark before learning Azure Data Factory?**
No. ADF's Copy Activity and Mapping Data Flow are low-code/no-code. Python/PySpark becomes necessary once you move into Databricks (Part V), which is typically the second tool an Azure Data Engineer learns after ADF.

**Q: Is ADF a replacement for SSIS?**
Partially. ADF is the cloud-native successor for orchestration and data movement, but it can also directly execute existing SSIS packages via the Azure-SSIS Integration Runtime (Ch. 12) — useful during a phased migration rather than a rewrite.

**Q: What's the very first thing I should practice hands-on?**
Create a storage account with hierarchical namespace enabled (ADLS Gen2), then build one Copy Activity pipeline moving a CSV from one container to another (Ch. 6–8). This single exercise touches Linked Services, Datasets, and the core Copy Activity — the foundation everything else builds on.

### ETL vs. ELT and architecture

**Q: Should I always use ELT instead of ETL now that we have cloud compute?**
Not always — it depends on data volume, target system compute cost, and compliance requirements (some regulated data must be transformed/masked before landing). ELT is the modern default for big data because compute scales independently of storage, but ETL remains valid for smaller, well-defined transformation loads. (Ch. 7)

**Q: Why does the medallion architecture (bronze/silver/gold) matter if I could just transform everything in one step?**
It isolates failure domains and enables reprocessing. If a gold-layer business rule is wrong, you reprocess from silver — you don't have to re-extract from the source system. It also lets different consumers query different levels of curation. (Ch. 13, 25)

### Integration Runtime

**Q: When do I actually need a Self-Hosted Integration Runtime (SHIR)?**
Only when the source or sink is not reachable from Azure's public network — an on-prem SQL Server, a file share behind a corporate firewall, or a private-endpoint-only resource. If everything is in Azure with public/service endpoints, Azure IR (Auto-Resolve) is sufficient. (Ch. 12)

**Q: Can one SHIR machine serve multiple ADF factories?**
Yes — a single SHIR installation can be shared/linked across multiple Data Factory instances, which is common in enterprise environments to reduce infrastructure footprint.

### Incremental load and CDC

**Q: Is Change Data Capture (CDC) always better than watermarking?**
No — CDC is less code but less transparent, and is unavailable in Synapse pipelines. Watermarking is more manual but fully explicit, portable across ADF and Synapse, and easier to debug when something goes wrong. Many senior interviews specifically probe whether you understand this trade-off rather than treating CDC as strictly superior. (Ch. 33)

**Q: Where should the "last watermark value" be stored?**
Either a dedicated SQL watermark table or a JSON file in the data lake — both patterns appear in this book (Ch. 14 uses the JSON-file variant). The SQL-table approach is more traditional; the file-based approach avoids a database round-trip and fits naturally into a lake-first architecture.

### Data Flow vs. Databricks

**Q: If Mapping Data Flow compiles to Spark anyway, why not just write PySpark in Databricks instead?**
Mapping Data Flow trades some flexibility for accessibility — no-code visual transforms usable by engineers without Spark/Scala/Python experience, with ADF managing cluster spin-up/spin-down transparently. Databricks gives full programmatic control, better performance tuning (AQE, caching, custom partitioning), and is generally preferred for complex, performance-sensitive, or ML-adjacent transformations. Many real projects use both: Data Flow for simple, business-user-adjacent transforms, Databricks for heavy lifting. (Ch. 10, 19)

### Unity Catalog and Delta Lake

**Q: What's the actual difference between a Managed table and an External table, in practice?**
`DROP TABLE` on a Managed table deletes the underlying data files; on an External table it only removes the catalog metadata entry, leaving the files untouched. Use External tables when other tools/pipelines also need direct access to the same files, or when you need the data to outlive the table definition. (Ch. 20–21)

**Q: Does Delta Lake time travel keep every version forever?**
No — retention is governed by table properties (default: 30 days as of typical configuration, `VACUUM`-controlled) and `VACUUM` will permanently remove old, tombstoned files past the retention window. Time travel is not an infinite audit log by default. (Ch. 23, 37)

**Q: What's a deletion vector, and why does it matter for performance?**
Instead of rewriting an entire Parquet file to reflect a small UPDATE/DELETE, Delta Lake can mark the affected rows in a lightweight deletion vector and defer the physical rewrite. This dramatically reduces write amplification for small, frequent updates. It's a performance detail interviewers use to test whether you understand modern Delta internals versus textbook-only Delta 1.0 behavior. (Ch. 23)

### Synapse

**Q: When would I choose Synapse Serverless SQL over a Dedicated SQL Pool?**
Serverless is pay-per-query and ideal for ad-hoc exploration or querying lake files directly (via external tables/`OPENROWSET`) without pre-loading. Dedicated SQL Pools are provisioned, billed-by-the-hour MPP compute, better suited for a heavily-queried, performance-critical enterprise data warehouse with concurrent BI workloads. (Ch. 27)

**Q: Is CETAS the same as a materialized view?**
No — CETAS physically writes new files to storage and creates an external table over them (a one-time snapshot); it does not auto-refresh. A materialized view (Dedicated SQL Pool only) is a stored, incrementally-maintained query result. (Ch. 29)

### Security

**Q: Should I ever put a connection string or secret directly into an ADF pipeline or linked service definition?**
No — always reference Azure Key Vault. This also keeps secrets out of Git when ADF's source control integration commits pipeline JSON. (Ch. 15, 32)

**Q: Managed Identity vs. Service Principal — which should I default to?**
Prefer Managed Identity whenever the calling resource is Azure-native (ADF, Databricks Access Connector, Synapse) — there's no credential to rotate or leak. Use a Service Principal when the caller is external to Azure's identity plane or when a tool doesn't yet support Managed Identity. (Ch. 20, 27, 36)

### Interview preparation

**Q: I only have a week before an interview — what should I prioritize from this book?**
Read Appendix D (Final Revision Notes) first for the compressed view, then focus on: Copy Activity vs. Data Flow (Ch. 7–10), Integration Runtime types (Ch. 12), incremental load design (Ch. 14, 33), triggers (Ch. 11), Delta Lake internals (Ch. 23), and the star schema/SCD chapters (Ch. 28, 30) — these are the most consistently asked topics across beginner-to-senior levels.

**Q: The interview asks "tell me about a challenging pipeline you built" — what should I say if I'm new and don't have real production experience?**
Use the capstone project (Ch. 35–37) as your narrative: the dynamic monthly API ingestion pipeline, the service-principal-authenticated Databricks transformation, and the Delta Lake gold-layer serving to Power BI. Be honest that it's a self-built learning project, but describe the design decisions (why Object-type parameters for dynamic column mapping, why Managed/External table choice, why time travel matters) — interviewers are testing reasoning, not tenure.

**Q: What's the single most common "red flag" answer interviewers watch for?**
Treating everything as a black box — e.g., saying Data Flow "just transforms data" without knowing it compiles to Spark, or saying CDC and watermarking are interchangeable without knowing the trade-offs. Depth on a smaller number of topics beats shallow familiarity with everything.
