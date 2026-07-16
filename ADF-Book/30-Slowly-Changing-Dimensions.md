# Chapter 30 — Slowly Changing Dimensions (SCD Types 0–3)

> **Part VI — Azure Synapse Analytics & Dimensional Data Warehousing (closing topic)**
>
> Fact and dimension tables (Chapters 28–29) assume dimensions are static. In reality, **dimension attributes change over time** — a customer moves city, a product gets recategorized. **Slowly Changing Dimensions (SCD)** is the design vocabulary for handling exactly this, and it is described as "very, very, very popular" and near-guaranteed in interviews — even though the actual *implementation* is always project-specific (typically hand-coded in Spark or Data Flows), the **design pattern and vocabulary are universal**.

---

## 30.1 Concept Overview

### Definition
**Slowly Changing Dimensions (SCD)** are a family of standardized techniques for handling changes to dimension attribute values over time, without breaking historical reporting accuracy. There are types **0 through 6** documented in data warehousing literature; this chapter covers the four the course treats as the practically important ones: **Type 0, 1, 2, 3**.

### Why it exists
A product's category, a customer's address, an employee's department — these are not immutable. When they change, a data warehouse has to decide: **overwrite silently? preserve history? keep just the previous value?** Each choice has different implications for historical report accuracy, storage cost, and query complexity — SCD types are the named, standardized answers to that decision.

### The interview framing to internalize
> 📌 *"Implementation differs across every organization — you cannot expect identical code for slowly changing dimensions anywhere you go. But the **design** and the **fundamentals** are the same everywhere. Know the concepts; the code is something you build per-project (commonly in Spark or Data Flows)."* This is exactly why interviewers ask SCD as a **design/conceptual** question far more often than a "write the code" question.

---

## 30.2 SCD Type 0 — No Changes Allowed

**Definition:** the dimension is assumed **never to change**. Once a value is loaded, it stays exactly as-is forever — no updates, no history tracking.

**When used:** genuinely immutable attributes — e.g., a customer's original signup date, a transaction's original timestamp. This is essentially the "baseline" every dimension in Chapters 28–29 has implicitly used so far (no update handling was built for `dim_customer`, `dim_product`, etc. — that *is* Type 0 by default).

---

## 30.3 SCD Type 1 — Overwrite (Upsert) ⭐⭐⭐ (the most common — ~60% of solutions)

**Definition:** when a dimension attribute changes, **simply overwrite** the old value with the new one. No history is kept — the row is updated in place (or inserted if new). This is exactly the **upsert** pattern (Update + Insert) built hands-on in Chapter 16's Delta Lake sink.

**Example:** a product named "Comb" is categorized as "Clothing." The organization later reclassifies it. Type 1 response: simply **update** the `product_category` field from "Clothing" to its new value — the fact that it was ever "Clothing" is gone, with no trace.

**Why it's the most common (~60%):** it's the **simplest to implement and maintain** — no extra columns, no history-management logic, no growing table size from retained old versions.

```mermaid
flowchart LR
    Before["product_id=1<br/>name=Comb<br/>category=Clothing"] -->|"category changes"| After["product_id=1<br/>name=Comb<br/>category=NewCategory<br/>(old value gone, no trace)"]
```

---

## 30.4 SCD Type 2 — Preserve Full History ⭐⭐⭐ (~30% of solutions)

**Definition:** when an attribute changes, **do not overwrite** — instead, **insert a new row** representing the new state, while **marking the old row as historical/expired**. Three extra columns typically drive this:

| Column | Purpose |
|---|---|
| **Effective start date** | When this version of the row became active |
| **Effective end date** | When this version stopped being active (a far-future sentinel date, e.g., `9999-12-31` or `3000-01-01`, while still current) |
| **Active flag** (e.g., `is_current`) | Boolean/flag marking whether this is the currently-valid row for that entity |

**Example, worked through exactly as in the course:**
```
Row 1 (original): product=Comb, category=Clothing, start=2020-01-01, end=3000-01-01, active=Yes
```
When the category changes on 2024-01-02:
```
Row 1 (now historical): product=Comb, category=Clothing,    start=2020-01-01, end=2024-01-02, active=No
Row 2 (new, current):   product=Comb, category=NewCategory, start=2024-01-02, end=3000-01-01, active=Yes
```

**The payoff:** you can reconstruct **exactly what the dimension looked like at any point in history** — critical when a report generated last year must still show last year's categorization, even though the product has since been reclassified. This is the direct, interview-ready answer to *"which SCD type would you use if you need to preserve history?"*

```mermaid
sequenceDiagram
    participant T as Time
    T->>Row1: 2020-01-01 — Comb/Clothing created (active, end=3000-01-01)
    T->>Row1: 2024-01-02 — category changes; Row1 EXPIRED (end=2024-01-02, active=No)
    T->>Row2: 2024-01-02 — Row2 INSERTED: Comb/NewCategory (active, end=3000-01-01)
```

---

## 30.5 SCD Type 3 — Track Only the Previous Value (~10% of solutions)

**Definition:** a middle ground between Type 1 (no history) and Type 2 (full history) — add **one extra column** storing just the **immediately previous value** of the changing attribute. No full history chain, just "current" and "one-step-back."

**Example:**
```
Before change: product=Comb, category=Clothing, previous_category=Clothing   (no prior change yet, so same value)
After change:   product=Comb, category=NewCategory, previous_category=Clothing
```

**When used:** when the business only ever needs to answer *"what was this value most recently, before the current one?"* — not a full multi-version history — trading Type 2's completeness for a much simpler, single-extra-column implementation.

---

## 30.6 Choosing a Type — Comparison Table ⭐⭐⭐

| Type | History kept? | Extra columns | Complexity | Usage frequency (per course) |
|---|---|---|---|---|
| **Type 0** | None — immutable | None | Trivial | Baseline for truly static attributes |
| **Type 1** | None — overwrite | None | Low | **~60%** — the default choice |
| **Type 2** | **Full history** | Start date, end date, active flag | Higher | **~30%** — when history genuinely matters |
| **Type 3** | Only the immediately previous value | One extra column | Low-medium | **~10%** — narrow "what changed last" need |

> 📌 **The decision heuristic to state in an interview:** *"Default to Type 1 unless there's a specific business requirement to preserve history — then use Type 2. Type 3 is a narrow special case for when only the single most recent prior value matters, not a full history."*

---

## 30.7 Real Project Examples

| Industry | SCD type in practice |
|---|---|
| **Healthcare** | `dim_provider` uses Type 2 — a provider's specialty/department reclassification must not retroactively alter historical encounter reports; regulatory audits require reconstructing "what was true at the time." |
| **Banking** | `dim_customer` risk-tier uses Type 2 — historical risk-based reporting must reflect the tier that was active when a transaction occurred, not the customer's current tier. |
| **Retail** | `dim_product` category uses Type 1 in most cases (~60% baseline) — current-state reporting is what merchandising teams usually need; a Type 2 variant is used specifically for regulatory/financial product categorization where audit history matters. |
| **Manufacturing** | `dim_equipment` location uses Type 3 — operations only need "where is it now vs. where was it last," not a full relocation history. |

---

## 30.8 Interview Preparation

### Beginner
**Q1. What is a Slowly Changing Dimension? ⭐⭐⭐**
A design pattern for handling changes to dimension attribute values over time — deciding whether to overwrite, preserve full history, or track only the previous value.

**Q2. Name the four SCD types covered and their core behavior. ⭐⭐⭐**
Type 0: no changes allowed (immutable). Type 1: overwrite (upsert), no history. Type 2: insert a new row, preserve full history via start/end dates and an active flag. Type 3: add one column tracking just the previous value.

### Intermediate
**Q3. Which SCD type is most commonly used, and why? ⭐⭐⭐**
Type 1 (~60% of solutions) — simplest to implement and maintain, appropriate whenever historical accuracy of the changed attribute isn't a business requirement.

**Q4. Which SCD type would you use if a report generated last year must still reflect last year's product categorization? ⭐⭐⭐**
Type 2 — it preserves the exact historical state via effective start/end dates and an active flag, allowing point-in-time reconstruction.

**Q5. What three columns typically implement SCD Type 2?**
Effective start date, effective end date (a far-future sentinel while current), and an active/current flag.

### Senior / Architecture
**Q6. Why is SCD implementation described as "different in every organization" despite the design being standardized?**
Because the specific mechanics (which tool builds it — Spark, Data Flows, dbt; how the sentinel end-date is chosen; how the active flag is named/typed; how upserts are physically executed) vary by tech stack and team convention, even though the underlying Type 0/1/2/3 *design vocabulary and intent* is universal across the industry.

**Q7. Design an SCD strategy for a dimension where most attributes should overwrite (Type 1) but one specific attribute (e.g., risk classification) must retain full history.**
Apply Type 1 behavior to the bulk of the dimension's attributes (simple upsert), but implement Type 2 specifically for the risk-classification attribute — either via a separate mini-dimension tracking just that attribute's history with its own start/end/active columns, or by accepting Type 2's full-row versioning for the entire dimension if splitting isn't practical — a genuine design trade-off to reason through explicitly.

### Scenario / Tricky
**Q8. "Our Type 2 dimension's active-flag logic broke after a same-day double update."** A common real bug: two changes to the same entity on the same effective date can create ambiguous or overlapping start/end ranges — the fix requires deterministic ordering (e.g., timestamp precision beyond just date, or an explicit sequence number) so exactly one row is ever marked active for any given point in time.
**Q9. "Business wants to know only what a value was immediately before the current one — not a full history."** That's precisely SCD Type 3's use case — a single extra "previous value" column, avoiding the complexity of full Type 2 versioning when it isn't actually needed.

---

## 30.9 Common Errors & Misconceptions

| Misconception | Reality |
|---|---|
| "SCD is only relevant to fancy enterprise data warehouses" | Any dimension with attributes that can legitimately change over time needs an explicit SCD decision — even a simple project |
| "Type 2 is always the 'correct'/most sophisticated choice" | Type 1 is the majority default (~60%) precisely because most attributes don't need historical preservation — defaulting to Type 2 everywhere adds unnecessary complexity and storage |
| "SCD implementation code is standardized/reusable across companies" | The design vocabulary is universal; the actual code is always project/stack-specific |
| "SCD only applies to customer dimensions" | Applies to any dimension with attributes prone to change — products, employees, equipment, providers, accounts |

---

## 30.10 Revision Notes

### Key takeaways
1. SCD governs how a **dimension** responds when its attribute values change over time.
2. **Type 0**: immutable, no changes ever. **Type 1** (~60%): overwrite/upsert, no history — the default. **Type 2** (~30%): full history via start date/end date/active flag — new row per change. **Type 3** (~10%): track only the immediately previous value, one extra column.
3. **Design/vocabulary is universal; implementation is always project-specific** (typically hand-built in Spark or Data Flows).
4. Default to Type 1 unless a specific business requirement demands historical preservation (then Type 2), or only the single prior value matters (then Type 3).

### Cheat sheet
```
Type 0 : immutable, never changes
Type 1 : overwrite/upsert, NO history          (~60% of solutions — the default)
Type 2 : full history — new row + start_date/end_date/active_flag  (~30%)
Type 3 : ONE extra "previous value" column, no full history        (~10%)
Sentinel end date (while current): far-future, e.g. 9999-12-31 or 3000-01-01
```

### Flashcards
| Q | A |
|---|---|
| Most commonly used SCD type? | Type 1 (~60%) |
| SCD type that preserves full history? | Type 2 |
| Three columns typical of Type 2? | Start date, end date, active flag |
| SCD type tracking only the immediately previous value? | Type 3 |
| SCD type where the dimension never changes? | Type 0 |
| Is SCD implementation code standardized across companies? | No — design is universal, code is project-specific |

### Quick revision (30 seconds)
SCD governs how dimensions handle attribute changes over time. Type 0 = immutable. Type 1 (~60%, the default) = overwrite/upsert, no history. Type 2 (~30%) = full history via a new row plus start date/end date/active flag, enabling point-in-time reconstruction. Type 3 (~10%) = one extra column tracking just the immediately previous value. The design vocabulary is universal and near-guaranteed in interviews; the actual implementation is always project-specific, typically built in Spark or Data Flows. This closes Part VI. Part VII moves into scenario-based interview mastery, starting with self-hosted Integration Runtime and REST API ingestion follow-up questions.
