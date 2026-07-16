# Appendix B — Acronym Dictionary

| Acronym | Expansion | Meaning in Context |
|---|---|---|
| ACID | Atomicity, Consistency, Isolation, Durability | Transaction guarantees provided by Delta Lake tables. (Ch. 23) |
| ACL | Access Control List | Folder/file-level permission list in ADLS Gen2. (Ch. 6) |
| ADF | Azure Data Factory | The core orchestration/ETL/ELT service this book is built around. |
| ADLS | Azure Data Lake Storage | Gen2 = hierarchical-namespace-enabled storage account (a true data lake). |
| AQE | Adaptive Query Execution | Spark's runtime query re-optimization feature. (Ch. 33) |
| ARM | Azure Resource Manager | The deployment/management layer; also the JSON template format ADF publishes to. (Ch. 18) |
| CDC | Change Data Capture | ADF's automatic changed-row tracking feature. (Ch. 33) |
| CETAS | Create External Table As Select | Synapse statement combining query execution + file write + external table creation. (Ch. 29) |
| CI/CD | Continuous Integration / Continuous Deployment | The Git → build → release pipeline for promoting ADF ARM templates across environments. (Ch. 18) |
| CLI | Command-Line Interface | e.g., Azure CLI, Databricks CLI. |
| CRUD | Create, Read, Update, Delete | Basic data operation set. |
| CSV | Comma-Separated Values | Row-based, uncompressed, schema-less text file format. (Ch. 4) |
| DAG | Directed Acyclic Graph | The dependency-graph structure underlying pipeline/activity execution order. |
| DDL | Data Definition Language | SQL statements like CREATE/ALTER/DROP; also refers to the shorthand PySpark schema string format. (Ch. 33) |
| DML | Data Manipulation Language | SQL statements like INSERT/UPDATE/DELETE. |
| DW / DWH | Data Warehouse | A structured, modeled, query-optimized store — e.g., a Synapse Dedicated SQL Pool. (Ch. 25) |
| ELT | Extract, Load, Transform | Load raw data first, transform in the target system (modern cloud/big-data pattern). (Ch. 7) |
| ETL | Extract, Transform, Load | Transform data before loading into the target (traditional/on-prem pattern). (Ch. 7) |
| GRS | Geo-Redundant Storage | Storage replicated to a secondary, geographically distant region. (Ch. 2) |
| GZRS | Geo-Zone-Redundant Storage | Combines zone redundancy in the primary region with geo-replication to a secondary region. (Ch. 2) |
| HDFS | Hadoop Distributed File System | The distributed storage system Databricks/Spark heritage traces back to (conceptually referenced). |
| HTTP(S) | Hypertext Transfer (Secure) Protocol | Protocol used by Web Activity and REST/API linked services. |
| IaaS | Infrastructure as a Service | Cloud service model providing raw VMs/networking. (Ch. 1) |
| IR | Integration Runtime | ADF's compute layer for executing activities. (Ch. 12) |
| JSON | JavaScript Object Notation | The format ADF pipelines, ARM templates, and dynamic content expressions are authored in. |
| KV | Key Vault | Azure Key Vault — centralized secrets management. (Ch. 15, 32) |
| LRS | Locally Redundant Storage | Three synchronous copies within a single data center. (Ch. 2) |
| MI | Managed Identity | An Azure-AD-backed identity automatically managed for a resource, avoiding stored credentials. (Ch. 20, 27) |
| MPP | Massively Parallel Processing | The architecture behind Synapse Dedicated SQL Pools' Control + Compute node design. (Ch. 25) |
| NoSQL | Not Only SQL | Non-relational database category (e.g., Cosmos DB). (Ch. 5) |
| PaaS | Platform as a Service | Cloud service model where the platform (not just infra) is managed — e.g., Azure SQL DB, ADF itself. (Ch. 1) |
| PII | Personally Identifiable Information | Sensitive personal data requiring careful handling — see also PHI. |
| PHI | Protected Health Information | HIPAA-regulated healthcare data — never log or expose in URLs/errors. |
| RBAC | Role-Based Access Control | Azure's permission-assignment model (roles bound to identities on scopes). (Ch. 6, 20) |
| REST | Representational State Transfer | The API architecture style consumed via Web/REST activities and linked services. |
| SaaS | Software as a Service | Cloud service model delivering a complete application (e.g., Power BI Service). (Ch. 1) |
| SCD | Slowly Changing Dimension | Data-warehouse pattern for handling dimension attribute changes over time. (Ch. 30) |
| SHIR | Self-Hosted Integration Runtime | Customer-installed ADF compute agent for on-prem/private-network connectivity. (Ch. 12) |
| SP | Stored Procedure (context: SQL) / Service Principal (context: Azure AD) | Disambiguate by context — both abbreviated "SP" colloquially in the transcript. |
| SPN | Service Principal | An Azure AD application identity used for programmatic authentication. (Ch. 36) |
| SQL | Structured Query Language | The query language for relational databases and Synapse SQL pools. |
| SSIS | SQL Server Integration Services | Legacy on-prem ETL tool; ADF's Azure-SSIS IR runs existing SSIS packages in the cloud. (Ch. 12) |
| TSQL / T-SQL | Transact-SQL | Microsoft's SQL dialect used in Azure SQL DB and Synapse. |
| UC | Unity Catalog | Databricks' unified governance layer. (Ch. 20) |
| UI | User Interface | e.g., the ADF Studio authoring canvas. |
| URL | Uniform Resource Locator | Web address; never place PHI/secrets in one. |
| UTC | Coordinated Universal Time | Standard timezone reference for trigger schedules — avoid daylight-saving drift. (Ch. 11) |
| VM | Virtual Machine | Compute unit underlying IaaS and cluster nodes. |
| ZRS | Zone-Redundant Storage | Three synchronous copies across different availability zones in one region. (Ch. 2) |
