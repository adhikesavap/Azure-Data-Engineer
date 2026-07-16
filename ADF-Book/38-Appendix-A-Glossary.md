# Appendix A — Complete Glossary

> Alphabetical reference of every major term used across this book. Each entry cross-references the chapter where the concept is developed in depth.

**Access Connector (Azure Databricks)** — A dedicated Azure resource providing a managed identity that a Unity Catalog metastore uses to securely read/write a Data Lake, granted the Storage Blob Data Contributor role. (Ch. 20)

**Access Tier (Hot/Cool/Cold/Archive)** — Storage pricing classes trading storage cost against access cost/latency; Archive is offline and requires rehydration. (Ch. 6)

**Adaptive Query Execution (AQE)** — A Spark feature (default since Spark 3.0) that re-optimizes a query's physical execution plan at runtime using actual statistics: automatic join-strategy switching, skew-join splitting, and dynamic partition coalescing. (Ch. 33)

**ADLS Gen2 (Azure Data Lake Storage Gen2)** — A storage account with hierarchical namespace enabled, giving true nested directories and folder-level ACLs; the foundation of every data lake in this book. (Ch. 6)

**ARM Template** — Azure Resource Manager JSON representing a full deployable resource definition; ADF generates one for the entire factory on every Publish, stored in the `adf_publish` branch. (Ch. 18)

**Availability Set** — A VM-level construct spreading virtual machines across fault/update domains within one data center — not to be confused with an availability zone. (Ch. 2)

**Availability Zone** — A physically separate facility within an Azure region, with independent power/cooling/networking. (Ch. 2)

**Autoloader** — Databricks' incremental file-ingestion engine, built on Spark Structured Streaming, using `format("cloudFiles")` plus a schema location and checkpoint location to process only newly-arrived files. (Ch. 24)

**Batch Count** — The maximum number of parallel iterations a For Each activity runs at once; recommended cap ~50 for large item counts. (Ch. 13)

**Bronze Layer** — The medallion architecture's raw/staging layer; data landed as-is, minimal validation. Synonyms: raw, staging. (Ch. 13, 25)

**CETAS (CREATE EXTERNAL TABLE AS SELECT)** — A Synapse statement that runs a query, physically writes the result as files, and creates an external table over them in one step; Parquet output only, not Delta. (Ch. 29)

**Change Data Capture (CDC)** — An ADF-only, low-code feature automatically tracking changed rows from a (typically SQL) source; less transparent than watermarking, and unavailable in Synapse. (Ch. 33)

**Cluster** — A group of interconnected compute nodes (VMs) that execute Spark workloads; provisioned by Databricks' Compute Plane. (Ch. 19)

**Composite Key** — A natural key requiring more than one column to uniquely identify a row (e.g., `region_id` + `country`); the fact-to-dimension join must match every column of it. (Ch. 28–29)

**Compute Plane / Data Plane** — The Databricks architecture layer holding actual VMs and data storage, provisioned into the customer's own subscription. (Ch. 19)

**Control Plane** — The Databricks-managed layer: UI, access control, notebooks, and cluster configuration screens. (Ch. 19)

**Copy Activity** — ADF's universal data-movement activity, requiring a Linked Service + Dataset on both source and sink. (Ch. 7–8)

**Data Flow (Mapping Data Flow)** — ADF/Synapse's visual, code-free transformation canvas, compiling to Spark behind the scenes. (Ch. 10)

**Data Mart** — A business-unit-scoped subset of a core data warehouse. (Ch. 25)

**Data Redundancy Policies (LRS/ZRS/GRS/GZRS)** — Storage replication strategies trading cost against disaster-recovery scope. (Ch. 2)

**Database Scoped Credential** — A Synapse object packaging an identity (preferably Managed Identity) used to access an external data source. (Ch. 27)

**Dataset** — The specific data (table/file/folder) a Linked Service's connection points at. (Ch. 7)

**Deletion Vectors** — A modern Delta Lake optimization avoiding full-file rewrites on UPDATE by flagging superseded rows and writing only the changed rows to a small new file. (Ch. 23)

**Dimension Table** — A table holding descriptive, contextual columns for one independent business context (customer, product, geography, etc.). (Ch. 28)

**Dimensional Modeling** — Ralph Kimball's data-warehouse modeling technique using facts and dimensions, optimized for read performance. (Ch. 28)

**External Data Source (Synapse)** — Binds a database scoped credential to a storage location (ideally registered at container level), used by external tables. (Ch. 27)

**External File Format (Synapse)** — Declares the file format (Parquet, CSV, Delta) an external table's underlying files use. (Ch. 27)

**External Location (Unity Catalog)** — A registered storage path (ideally container-level) bound to a storage credential, making it usable from attached workspaces. (Ch. 21)

**External Table** — A table whose data location is explicitly specified by the user; `DROP TABLE` removes only metadata, never the underlying data. Contrast: Managed Table. (Ch. 20)

**Fact Table** — A table holding only numerical/measure columns plus surrogate keys used to join to dimensions. (Ch. 28)

**Fan-Out (Join)** — A bug where a fact table row multiplies because it joins against multiple matching (duplicate) rows in a dimension. (Ch. 29)

**For Each Activity** — ADF's loop/iteration activity, running nested activities once per array element (Sequential or Batch mode). (Ch. 9)

**Get Metadata Activity** — Returns metadata about a file or folder (e.g., Child items — an array of files/subfolders). (Ch. 9)

**Gold Layer** — The medallion architecture's curated/serving layer, typically a dimensional model or aggregated business views. Synonym: curated. (Ch. 17, 25)

**Hierarchical Namespace** — The storage-account checkbox that converts flat blob storage into ADLS Gen2 (a true data lake). (Ch. 6)

**If Condition Activity** — ADF's boolean branching activity (True/False Activities). (Ch. 9)

**Integration Runtime (IR)** — ADF's compute layer executing activities; three types: Azure (Auto-Resolve), Self-Hosted, Azure-SSIS. (Ch. 12)

**Linked Service** — The connection ADF/Synapse establishes to an external system (source, sink, or compute). (Ch. 7)

**Logic App** — A separate Azure workflow-automation resource (trigger + action) called from ADF via Web Activity, commonly used for pipeline-failure email alerting. (Ch. 15)

**Managed Table** — A table whose storage location and data lifecycle are fully owned by the metastore; `DROP TABLE` deletes both metadata and data (with a 7-day Unity Catalog grace period via `UNDROP`). (Ch. 20–21)

**Master Key** — A per-database encryption key required before creating scoped credentials in Synapse (or SQL Server generally). (Ch. 27)

**Medallion Architecture** — The bronze → silver → gold layering pattern for lakehouse data organization. (Ch. 13)

**Metastore (Unity Catalog)** — The top-level Unity Catalog container for metadata, lineage, and governance; exactly one per Azure region, serving many workspaces. (Ch. 20)

**OPENROWSET** — A Synapse T-SQL function querying a file directly, without a pre-defined table; also supports inline schema override. (Ch. 27)

**Parameter (ADF)** — A caller-supplied, immutable-within-a-run value on a pipeline, dataset, or linked service. Contrast: Variable. (Ch. 9)

**Parquet** — A columnar, schema-carrying, compressed file format; the industry standard for big-data storage. (Ch. 4, 13)

**Partition Key** — The attribute deciding which partition/machine a NoSQL entity or distributed dataset lands on. (Ch. 5)

**Polybase** — The underlying Synapse technology enabling external tables to query lake files without copying data into a warehouse. (Ch. 32)

**RANK vs. DENSE_RANK** — Window ranking functions; RANK leaves gaps after ties, DENSE_RANK doesn't. (Ch. 17)

**Redundant Storage** — See Data Redundancy Policies.

**Resource Group** — A logical container ("folder") for Azure resources sharing a lifecycle. (Ch. 3)

**Retry Policy** — An activity setting (retry count, retry interval, timeout) handling intermittent/transient failures without a full pipeline rerun. (Ch. 8, 31)

**RowKey** — In Azure Table storage, the unique identifier within a partition; combined with PartitionKey forms the composite primary key. (Ch. 5)

**Self-Hosted Integration Runtime (SHIR)** — An ADF compute agent installed on a customer-managed machine, required for reaching on-prem/private-network data. (Ch. 12)

**Serverless SQL Pool** — A Synapse compute option that never owns the data — pay-per-query compute layered over Data Lake files via external tables. Contrast: Dedicated SQL Pool. (Ch. 27)

**Service Principal** — An Azure AD application identity granted a storage role, used by Databricks (or other services) to authenticate against a Data Lake. (Ch. 36)

**Slowly Changing Dimension (SCD)** — A design pattern (Types 0–3+) governing how a dimension responds to attribute changes over time. (Ch. 30)

**Snowflake Schema** — A dimensional model where some dimensions connect to the fact table through other dimensions (a hierarchy), rather than directly. (Ch. 28)

**Star Schema** — A dimensional model where all dimensions connect directly to the fact table; used in ~90% of real-world cases. (Ch. 28)

**Storage Credential (Unity Catalog / Synapse)** — An identity object (backed by an Access Connector or Managed Identity) that Unity Catalog/Synapse uses to access storage. (Ch. 21, 27)

**Storage Event Trigger** — An ADF trigger firing on a blob-created/deleted event, requiring the Microsoft.EventGrid resource provider to be registered. (Ch. 11)

**Structured Streaming** — Spark's streaming engine, underlying Autoloader's `readStream`/`writeStream` API. (Ch. 24)

**Surrogate Key** — A simple, system-generated sequential integer replacing a complex natural business key for fast dimension-to-fact joins. (Ch. 28)

**Switch Activity** — ADF's case/switch-statement activity, branching into one of several named cases (or a default). (Ch. 34)

**Sync** — ADF's term for the destination/sink of a Copy Activity or Data Flow. (Ch. 7)

**Time Travel** — Delta Lake's capability to query or restore a table's state as of a prior version or timestamp, enabled by the retained (tombstoned) transaction log history. (Ch. 23, 37)

**Tombstoning** — Classical Delta Lake behavior where an UPDATE rewrites the entire containing file and marks the old file as removed (retained on disk, not deleted), enabling time travel. (Ch. 23)

**Transaction Log (`_delta_log`)** — The ordered sequence of JSON files recording every change to a Delta table, enabling ACID transactions, versioning, and time travel. (Ch. 23)

**Trigger (ADF)** — The mechanism for automatic pipeline execution: Schedule, Tumbling Window, or Storage Event. (Ch. 11)

**Unity Catalog** — Databricks' unified data governance layer: Metastore → Catalog → Schema → Table/View/Volume/Function. (Ch. 20)

**Variable (ADF)** — A mutable, pipeline-scoped value settable/updatable mid-run via Set Variable/Append Variable activities. Contrast: Parameter. (Ch. 11)

**Volume (Unity Catalog)** — A Unity Catalog object governing unstructured/semi-structured files (non-tabular data); can be Managed or External (requires the explicit `EXTERNAL` keyword). (Ch. 22)

**Watermarking** — The classical, fully explicit incremental-load design pattern: Lookup (last load) + Lookup (latest load) + parameterized Copy Activity query + watermark update, working identically in ADF and Synapse. (Ch. 14, 33)

**Web Activity** — ADF's activity for making arbitrary HTTP/REST calls and inspecting the raw response, distinct from Copy Activity's data-landing role. (Ch. 15, 31)
