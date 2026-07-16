# Chapter 5 — Cosmos DB, NoSQL & Table Storage (Semi-Structured Data in Azure)

> **Part I — Azure Foundations for Data Engineering**
>
> Structured data has SQL DB; now the most popular modern format — semi-structured / NoSQL — gets its Azure home: **Azure Cosmos DB**. This chapter explains the Cosmos API family (a rich interview seam), how a data engineer *actually relates* to Cosmos (as a **source**, via HTAP), and then gets hands-on with NoSQL mechanics — **partition key, row key, composite key, schema flexibility** — using Azure **Table storage**, which exposes the same fundamentals without Cosmos DB's cost.

---

## 5.1 Concept Overview

### Definition
**Azure Cosmos DB** is Azure's globally distributed, fully managed **NoSQL (non-relational) database service** — the one-stop solution for semi-structured data. **NoSQL = "Not only SQL."** Where Azure SQL DB is built for relational data, Cosmos DB is built for non-relational data: JSON documents, key–value pairs, graphs, wide columns.

### Why it exists / problems it solves
Applications evolve; rigid schemas fight evolution. NoSQL stores let every record carry its own shape — add a field, drop a field, no `ALTER TABLE`, no downtime. They also **scale horizontally** ("to infinity") by *partitioning* data across many machines — the distributed-computing trick that big data demands. Ask any software engineer on Azure where their app stores data: increasingly, the answer is Cosmos DB.

### Real-world analogy
A SQL table is a pre-printed form: every box exists for every applicant, empty or not, and changing the form means reprinting everything. A NoSQL store is a box of sticky notes: each note holds whatever facts that item has. You can still find and organize notes fast — *if* you sort the box cleverly (that's the partition key).

> 💡 The transcript's nuance, worth repeating: "relational = structured, non-relational = semi-structured" is the classical mapping, **but** modern capabilities blur it — you can enforce relational behavior on top of semi-structured storage. That's the **lakehouse** idea (Delta Lake, Part V). For now: learn where raw data *lives*.

---

## 5.2 The Cosmos DB API Family ⭐⭐ (know the map)

Creating a Cosmos DB account first asks: *which API?* Cosmos is a multi-model engine wearing several compatibility "masks" — managed layers over patterns the open-source world established:

| API | Data model | Use it when | Note |
|---|---|---|---|
| **Cosmos DB for NoSQL** | JSON **documents** / key–value | Default & most popular; Cosmos-native | Formerly called **Core (SQL) API** — renamed. You query documents **with SQL syntax**(!) |
| **Cosmos DB for MongoDB** | JSON documents, MongoDB wire protocol | Existing MongoDB apps | Think of it as a specialized document flavor: key → full **JSON document** value |
| **Cosmos DB for Apache Cassandra** | **Wide-column** (column families) | Existing Cassandra workloads | For data with a *hierarchy of columns* — e.g. column `customer` containing `first_name`,`last_name` sub-columns |
| **Cosmos DB for Apache Gremlin** | **Graph** (nodes + edges) | Relationship-centric data | Nodes linked to nodes ("child of", "connected to") — traversals over relations |
| **Cosmos DB for Table** | Key–value entities | Upgraded Azure Table storage apps | Managed, premium version of the Table storage we demo below |
| **Cosmos DB for PostgreSQL** | Relational (distributed Postgres/Citus) | Distributed relational at scale | The odd one out — relational model |

```mermaid
flowchart TD
    C["Azure Cosmos DB<br/>(one multi-model engine)"]
    C --> N["NoSQL API<br/>JSON docs — query with SQL<br/>(ex-'Core SQL')"]
    C --> M["MongoDB API<br/>key → JSON document"]
    C --> Ca["Cassandra API<br/>wide-column families"]
    C --> G["Gremlin API<br/>graphs: nodes + edges"]
    C --> T["Table API<br/>key-value entities"]
    C --> P["PostgreSQL API<br/>distributed relational"]
```

### Key–value vs document — the distinction the course draws
- **NoSQL API mindset:** entities as **key–value pairs** — `id: 01`, `name: "ABC"`. Keys are just names; values may be strings, ints… even JSON.
- **MongoDB API mindset:** the *value itself is a JSON document* — `customer1 → {id: 01, name: "ABC"}`, `customer2 → {id: 02, name: "XYZ"}`.
- The headline feature of the NoSQL API: **your data sits as JSON, yet you query it with familiar SQL** (`SELECT * FROM c WHERE …`) — flexibility of NoSQL, ergonomics of SQL. That's why it's the recommended default.

---

## 5.3 How a *Data Engineer* Relates to Cosmos DB — HTAP

Here's the perspective shift the course insists on: **data engineers usually don't build or feed Cosmos DB — software developers/DBAs do** (apps write to it via REST APIs). For us, Cosmos DB is a **source**, exactly like Azure SQL DB is a source.

The pattern is **HTAP — Hybrid Transactional/Analytical Processing**: the same data serves transactions (the app writing orders) *and* analytics (us reading it into a warehouse) without us disturbing the transactional side.

```mermaid
flowchart LR
    App["Apps / developers<br/>write via REST APIs"] --> CDB["Cosmos DB<br/>(transactional store)"]
    CDB -- "analytical store /<br/>analytical containers" --> DE["Data engineer<br/>(ADF / Synapse Link)"]
    DE --> DW["Data warehouse"]
```

- Cosmos's **analytical store / analytical containers** capability exposes a column-oriented copy for analytics — that's what makes it "crazy" popular for data engineering integration.
- In **Microsoft Fabric**, this goes further: **database mirroring** replicates Cosmos data into the warehouse *automatically* — you just query it.

> 📌 **Why the course doesn't create a Cosmos account:** free/trial subscriptions frequently hit **quota/regional restrictions** ("you do not have permission to create a Cosmos DB account in this location") because **Cosmos DB is expensive** and Microsoft rations trial capacity. Your account may or may not allow it. No matter — every NoSQL fundamental can be practiced on **Table storage**, next.

---

## 5.4 Hands-On — NoSQL Mechanics via Azure Table Storage

Azure **Table storage** (one of the four services inside every storage account — Chapter 6) stores **entities as key–value pairs**: the same conceptual model as Cosmos, minus the cost. Create a storage account (Chapter 6 §6.4) and:

### Step 1 — Create a table
Storage account → **Tables** → **+ Table** → name it `sales` → OK. Done in seconds — no schema, no columns declared. *It's a table, but a NoSQL table.*

### Step 2 — Find the data (the gotcha)
Clicking the table in the *Tables* blade does nothing — you can't open it there. Go to **Storage browser** (left menu) → Tables → `sales`. *Remember this; everyone gets stuck once.*

### Step 3 — Understand the three system attributes
Every entity (row) has:

| Attribute | Meaning | Who supplies it |
|---|---|---|
| **PartitionKey** | Decides **which partition (physical grouping/machine)** the entity lives in. Pick a column whose values group data sensibly — e.g. `category`: all `food` rows in one partition, `clothes` in another, `shoes` in another. This is *the* distributed-computing move: split big data across machines. | You (required) |
| **RowKey** | **Primary key *within* a partition** — must be unique *per partition*, not per table. | You (required) |
| **Timestamp** | Last-modified time | Azure, automatically |

**The table-wide primary key = PartitionKey + RowKey combined** — a **composite key**. Two entities may share a RowKey *if* their PartitionKeys differ; the *pair* must be unique.

```mermaid
flowchart LR
    subgraph T["Table: sales (logical)"]
        subgraph P1["Partition: food"]
            r1["RowKey 1 | amount 10 | subcat noodles"]
            r2["RowKey 2 | amount 15"]
            r3["RowKey 3 | amount 20"]
        end
        subgraph P2["Partition: clothes"]
            r4["RowKey 1 | amount 10 | size M"]
        end
    end
```

### Step 4 — Insert entities & feel the schema freedom
**Storage browser → table → + Add entity:**
1. Entity 1: PartitionKey `food`, RowKey `1`, **Add property** → `amount` (Int32) = 10, `subcategory` (String) = `noodles` → Insert. Note Azure added Timestamp itself.
2. Entity 2: PartitionKey `food`, RowKey `2`, `amount` = 15, subcategory **left empty** → inserts fine. ("SQL also allows NULLs — nothing special yet.")
3. Entity 3: PartitionKey `food`, RowKey `3`, `amount` = 20, and **delete the subcategory property entirely** — you are *changing the schema per row* — inserts fine. **That** is NoSQL.
4. Entity 4: PartitionKey `clothes`, RowKey `1` (reused RowKey — legal, different partition!), `amount` = 10, new property `size` (String) = `M` — inserts fine. Different rows, different columns, one table.
5. Now break the rule: PartitionKey `food`, RowKey `1` again → **fails** — "we already have a record for that" — the composite key must be unique.

Property types available: String, Boolean, DateTime, Double, GUID, Int32, Int64, Binary… but **no `Object`/JSON type** — storing JSON documents as values is Cosmos territory (MongoDB/NoSQL APIs). And in Cosmos there's a partition key but **no RowKey** (documents carry an `id` instead) — same fundamentals, slightly different costume.

### Step 5 — Query
Storage browser → **Add filter** → e.g. `amount = 10` → Apply → matching entities return. That's Table storage querying: filters, not SQL. **Cosmos NoSQL API's advantage:** full `SELECT` SQL over the same shape of data — that's what makes it the scalable big-brother solution.

**Expected result:** you can articulate *and demonstrate* partition key, row key, composite uniqueness, per-row schema, and typed properties.

**Common mistakes**
- Hunting for the table's data outside Storage browser.
- Choosing a partition key with almost-unique values (millions of one-row partitions) or one value (one giant "hot" partition) — partition keys should create *balanced, meaningful groups*.
- Expecting joins/SQL in Table storage — filters only.

---

## 5.5 Real Project Examples

| Industry | Cosmos/NoSQL usage |
|---|---|
| **Healthcare** | Patient-device telemetry and app-generated events as JSON documents; schema evolves per device generation — NoSQL absorbs it. Analytics via analytical store → Synapse. |
| **Banking** | Customer-360 profiles (every customer has different products → different fields). Fraud graphs on **Gremlin** (accounts—devices—merchants as nodes/edges). |
| **Retail** | Product catalogs are *the* canonical document use case: a shoe has `size`, a laptop has `cpu` — per-item schema. Session/cart state as key–value. Partition key: category or storeId. |
| **Manufacturing** | IoT sensor readings keyed by deviceId (partition key) + reading time (row key pattern); wide-column (Cassandra API) for high-write telemetry. |

---

## 5.6 Interview Preparation

### Beginner
**Q1. What is Cosmos DB? ⭐⭐**
Azure's fully managed, globally distributed NoSQL/multi-model database for semi-structured (non-relational) data; multiple APIs (NoSQL, MongoDB, Cassandra, Gremlin, Table, PostgreSQL).

**Q2. What does NoSQL stand for / mean? ⭐**
"Not only SQL" — non-relational stores with flexible schema and horizontal scaling.

**Q3. What is a partition key? ⭐⭐⭐**
The attribute whose values decide how data is split across partitions/machines. Rows sharing a value co-locate; distinct values distribute the data. Foundation of scale-out.

**Q4. PartitionKey vs RowKey in Table storage? ⭐⭐**
RowKey uniquely identifies an entity *within* its partition; PartitionKey+RowKey together form the table's (composite) primary key.

### Intermediate
**Q5. Why can Cosmos NoSQL API claim "SQL over JSON"? Why does it matter?**
The engine exposes a SQL grammar over documents — teams keep SQL skills while gaining schema flexibility. Table storage, by contrast, offers only filter expressions.

**Q6. When Gremlin vs Cassandra vs MongoDB APIs?**
Graph traversals over relationships → Gremlin. Wide-column/high-write telemetry & existing Cassandra apps → Cassandra. Existing MongoDB apps / document-with-driver ecosystems → MongoDB API.

**Q7. What is HTAP and where does Cosmos fit? ⭐⭐**
Hybrid Transactional/Analytical Processing: one platform serving app transactions and analytics. Cosmos's analytical store (and Fabric mirroring) lets data engineers read for analytics without impacting the transactional side; for us Cosmos is a **source**.

**Q8. What makes a *good* partition key?**
High-enough cardinality to spread load, low-enough to keep related data together; matches dominant query filter; avoids hot partitions (one value receiving most traffic).

### Senior / Scenario
**Q9. Retail catalog: 10M products, lookups by category and productId, seasonal write bursts. Model it in Cosmos.**
Documents per product; partition key candidates: `category` (query-aligned; risk: big categories → hot) vs synthetic key (`category_bucketN`). Discuss RU provisioning (autoscale for bursts), and reading via analytical store for BI instead of hammering the transactional container.

**Q10. Why not run analytics directly against the transactional Cosmos container?**
RU consumption/cost explosion, throttling risk to the app, scan-hostile row store. Use analytical store/Synapse Link (or extract with ADF).

**Q11. Table storage vs Cosmos Table API?**
Same programming model; Cosmos adds global distribution, SLAs, latency guarantees, and cost. Start cheap, upgrade when scale demands.

### Tricky
**Q12. "Can two rows in Table storage have the same RowKey?"** Yes — in different partitions. Uniqueness is per-partition; the composite pair is the table-wide key.
**Q13. "Cosmos DB used to be called…?"** The *NoSQL API* was formerly the **Core (SQL) API** — rebranding trips people reading old docs.
**Q14. "Can you store a JSON object as a property value in Table storage?"** No object type — that's Cosmos (document APIs). Classic feature-boundary check.

---

## 5.7 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| "Not permitted to create Cosmos DB account in this location" | Trial/regional quota (Cosmos is expensive; trials are rationed) | Try another region; or learn the model on Table storage as here |
| Can't open table contents in Tables blade | Wrong blade | Use **Storage browser** |
| Insert fails with conflict | Duplicate PartitionKey+RowKey pair | Composite key must be unique |
| One partition slow/hot | Poor partition key (skewed values) | Re-model key for balance; synthetic keys/bucketing |
| Expected SQL queries on Table storage | Feature confusion | Filters only; SQL-over-JSON is Cosmos NoSQL API |

---

## 5.8 Revision Notes

### Key takeaways
1. Cosmos DB = Azure's managed multi-model NoSQL service; APIs: NoSQL (ex-Core SQL), MongoDB, Cassandra, Gremlin, Table, PostgreSQL.
2. NoSQL = "not only SQL": per-row schema, horizontal scale via **partitioning**.
3. Table storage teaches the mechanics free: **PartitionKey** (placement) + **RowKey** (unique per partition) = **composite primary key**; Timestamp is automatic.
4. Data engineers consume Cosmos as a **source** (HTAP / analytical store; Fabric mirrors it automatically).
5. Cosmos NoSQL API's superpower: **query JSON with SQL**.

### Cheat sheet
```
NoSQL       = not only SQL; flexible schema; scale-out
PartitionKey= which machine/group   RowKey = PK within partition
Table PK    = PartitionKey + RowKey (composite)
APIs        : NoSQL(docs,SQL) Mongo(docs) Cassandra(wide-col)
              Gremlin(graph) Table(KV) PostgreSQL(relational)
HTAP        = transact + analyze on same data (analytical store)
Fabric      = database mirroring (auto-sync to warehouse)
Table data  : view via Storage browser, filters only
```

### Flashcards
| Q | A |
|---|---|
| Former name of Cosmos NoSQL API? | Core (SQL) API |
| API for graph data? | Gremlin |
| API for column families? | Cassandra |
| Uniqueness rule for RowKey? | Unique within its partition |
| Whole-table primary key? | PartitionKey + RowKey (composite) |
| Who populates Cosmos in real orgs? | App developers (via REST APIs); DEs consume it as a source |
| HTAP stands for? | Hybrid Transactional/Analytical Processing |
| Auto-added attribute on insert? | Timestamp |

### Quick revision (30 seconds)
Cosmos DB = managed NoSQL, six APIs, default = NoSQL API (JSON docs queried with SQL). Scale comes from partitioning: PartitionKey places data, RowKey identifies within a partition, the pair is the composite PK. Schema is per-row — add/drop properties freely. Data engineers treat Cosmos as a *source* (HTAP/analytical store; Fabric mirroring). Practice it all free on Table storage via Storage browser. Next: the storage account itself — blobs, data lake, tiers, files, queues.
