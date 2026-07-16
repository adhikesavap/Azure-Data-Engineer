# Chapter 17 — Building the Gold Layer: Joins, Aggregations & Window Functions in Data Flow

> **Part III — Azure Data Factory: Real Project & Advanced Patterns**
>
> This chapter completes the medallion architecture, building **gold-layer business views** — the aggregated, business-ready outputs that executives and analysts actually consume — entirely inside Mapping Data Flow. It covers **Join**, **Aggregate** (GROUP BY), and **Window functions (DENSE_RANK)**, then closes with the critical **overwrite-vs-upsert** sink decision that trips up nearly everyone building a "top N" business view for the first time.

---

## 17.1 What Belongs in the Gold Layer

Gold is where data becomes **directly consumable by business stakeholders** — no further transformation needed before it hits a dashboard or an executive report. Two common shapes:
1. **Dimensional model** (star/snowflake schema) — if you haven't already built one (this project already has fact/dimension tables from bronze/silver, so this path isn't the focus here).
2. **Aggregated business views** — pre-computed, business-question-shaped tables (e.g., "top 5 airlines by revenue") — **this chapter's focus**, often called simply **"business views."**

> 📌 Note: Azure Data Factory has **no native data-warehousing engine** — Synapse Analytics, Databricks, and Snowflake are the typical gold-layer destinations in a real architecture. This project deliberately builds gold **using only ADF Data Flow** to keep the masterclass ADF-exclusive; production architectures would commonly hand this stage to Synapse or Databricks instead (Parts V–VI).

---

## 17.2 The Business Requirement

**"Which airline generates the most revenue?"** — a single, concrete business question, answered by joining the `fact_bookings` table (from silver) against `dim_airline`, aggregating ticket cost by airline, ranking the results, and keeping only the top 5.

---

## 17.3 Join — Combining Fact and Dimension Data

### Building it
1. Add three **Inline Delta sources**, all pointed at **silver** (not bronze — gold is built from cleaned, conformed data): `dim_airline`, `dim_flight`, `fact_bookings`.
2. On the fact stream, click **+** → **Join** → name it (e.g., `airline_join`).
3. **Join type: Left Outer Join** — the deliberate choice whenever joining a **fact table (left/primary stream) to a dimension (right stream)**: every fact row is preserved regardless of whether a matching dimension row exists, avoiding silent fact-row loss from an inner join if a dimension key is ever missing.
4. **Left stream**: `fact_bookings`. **Right stream**: `dim_airline`.
5. **Join condition**: `fact_bookings.airline_id == dim_airline.airline_id` — requires **Import projection on both streams** before the join UI can offer column pickers (the same "import projection first" discipline from Chapter 16).

### The duplicate-column cleanup
A join on a shared key name (`airline_id` present in both streams) produces **two `airline_id` columns** in the joined output — one from each side. Add a **Select** transformation immediately after the join and **delete the duplicate** (keeping, by convention, the fact-side key) — a small but universally necessary cleanup step after any join in Data Flow.

```mermaid
flowchart LR
    Fact["fact_bookings (silver, Inline Delta)"] --> Join{"Left Outer Join<br/>on airline_id"}
    Dim["dim_airline (silver, Inline Delta)"] --> Join
    Join --> Sel["Select: drop duplicate airline_id"]
```

---

## 17.4 Aggregate — GROUP BY Revenue per Airline

```
Aggregate: group by = airline_name
Aggregate function: total_sales = sum(ticket_cost)
```
Same **Aggregate** transformation from Chapter 10, applied here to answer "total revenue per airline" — group by the business dimension attribute (`airline_name`, pulled in via the join), sum the fact measure (`ticket_cost`).

---

## 17.5 Window Functions — DENSE_RANK for Ranking ⭐⭐⭐

### Why ranking is needed
The aggregate step produces one row per airline with its total revenue — but the business wants a **ranked** list ("who's #1, #2…"), not just unordered totals. This is a textbook **window function** use case, and Data Flow supports it **entirely without code** via the **Window** transformation.

### RANK vs. DENSE_RANK — the distinction to know cold ⭐⭐⭐
| Function | Behavior with ties | Example sequence (values: 100, 200, 200, 300) |
|---|---|---|
| **RANK** | Leaves **gaps** after ties — the next rank skips ahead by the number of tied rows | 1, 2, 2, **4** |
| **DENSE_RANK** | **No gaps** — the next rank is simply the next consecutive integer | 1, 2, 2, **3** |

The course expresses a clear, practical preference: **DENSE_RANK (and ROW_NUMBER) are used far more often in real projects than RANK** — RANK's gap behavior rarely matches actual business intent ("why does rank jump from 2 to 4?" is a question nobody wants to explain to a stakeholder), whereas DENSE_RANK's consecutive numbering is intuitive and directly usable.

### Building the Window transformation
1. **+** → **Window** → name it (e.g., `ranking`).
2. **Over** (this is the **PARTITION BY** equivalent — leave empty/unset here, since ranking should span *all* airlines, not be split into separate groups): no partition column needed for a single global ranking.
3. **Sort**: `total_sales`, **Descending** (highest revenue = rank 1).
4. **Range by**: **Unbounded** (the alternative, current-row-bounded framing, is for **running/cumulative sums** — a finance-team pattern, not needed for a simple rank).
5. **Window column** (the new output column name): e.g., `top` or `ranking`.
6. **Expression**: `denseRank()`.

> ⚠️ **A genuinely instructive live debugging moment worth internalizing:** the first attempt produced **every row ranked `1`** — an obviously wrong result. The root cause: an accidental **PARTITION BY** was left configured (a column mistakenly placed in the "partition by" slot rather than left empty), which meant *each airline was ranked within its own single-row partition* — trivially producing rank 1 for every row, since each partition contained exactly one row. **The fix: clear the partition-by field entirely** when a single, global ranking (not a per-group ranking) is intended. This exact mistake — accidentally partitioning when you meant a global sort — is one of the most common window-function bugs in *any* SQL/Spark environment, not just ADF; recognizing "all rows tied at rank 1" as the tell-tale symptom of an unintended partition is a genuinely transferable debugging skill.

```mermaid
flowchart LR
    Agg["Aggregate<br/>GROUP BY airline_name<br/>total_sales = SUM(ticket_cost)"] --> Win["Window: ranking<br/>PARTITION BY: (none — global ranking)<br/>ORDER BY: total_sales DESC<br/>top = DENSE_RANK()"]
    Win --> Filt["Filter: top < 6  (keeps ranks 1-5)"]
```

---

## 17.6 Filtering to Top N

```
Filter: top < 6
```
A deliberately simple numeric bound — "less than 6" keeps ranks 1 through 5, i.e., the **top 5 airlines by revenue**. This is the standard pattern for any "top N" business view: rank first, then bound the rank column with a simple comparison.

---

## 17.7 The Critical Sink Decision: Overwrite, Not Upsert ⭐⭐⭐

This is the chapter's most important conceptual point, and one every "aggregated view" pipeline must get right:

### Why upsert is *wrong* for a business view
Silver-layer sinks (Chapter 16) correctly used **Upsert**, keyed on a stable business key — because silver represents **one current record per real-world entity** (a specific airline, a specific booking), and new/changed source rows should update or insert against that stable identity.

**A gold-layer aggregated "top 5" view is fundamentally different.** Each run **recomputes the entire ranked result from scratch** — this week's top 5 might be a completely different set of airlines than last week's. There is no stable "key" whose *existing row* should be updated; the entire result set is **transient and recomputed wholesale** every run. Using Upsert here would incorrectly **accumulate old top-5 lists alongside new ones** (or behave unpredictably, since the "key" concept doesn't map cleanly onto a recomputed aggregate).

### The fix: Update Method = **Overwrite**
```
Sink (Inline Delta): Update method = Overwrite
```
**Overwrite** replaces the entire target table's content with this run's result set — exactly matching the semantics of "this view reflects the current state of the world, computed fresh every time it runs," which is precisely what a business view is.

> 📌 **The general rule to carry forward:** **Upsert** for entity-state tables (dimensions, facts representing individual real-world records) where **individual rows** persist and evolve over time. **Overwrite** for **recomputed aggregate/summary views** where the *entire result set* is meaningless to merge incrementally — the whole point is that it's freshly derived every run.

### The debugging sequence that reinforced this
The course's own live build hits exactly the errors this distinction predicts: configuring the sink still set to **Upsert** (a copy-paste leftover from the silver-layer pattern) produces a **"No update method selected"**-style validation error once the **Alter Row** condition was also still set to `upsert if` instead of `insert if`. The fix required updating **both** the Alter Row condition (to `Insert if: 1==1`, since overwrite semantics still need "insert" as the row-level intent inside an otherwise-overwriting sink) **and** the sink's Update Method (to Overwrite) — a two-place consistency requirement worth remembering: **Alter Row's row-level operation and the Sink's table-level Update Method must agree** with each other and with the actual intended semantics.

---

## 17.8 Real Project Examples

| Industry | Gold-layer aggregated view usage |
|---|---|
| **Healthcare** | "Top 5 procedures by volume this quarter" — recomputed fresh each reporting cycle via Overwrite; DENSE_RANK avoids confusing gaps when procedures tie. |
| **Banking** | "Top 10 branches by new-account growth" — a leaderboard view refreshed nightly, Overwrite sink, ranked via DENSE_RANK partitioned by region (a genuine use of PARTITION BY, unlike this chapter's global ranking). |
| **Retail** | "Top 5 products by revenue per store" — here PARTITION BY *is* correctly used (partitioned by store) so each store gets its own top-5 ranking, contrasting with this chapter's deliberately global (unpartitioned) example. |
| **Manufacturing** | "Top 5 defect categories by count this month" for a quality dashboard — Overwrite sink, since last month's top defects are irrelevant to this month's fresh computation. |

---

## 17.9 Interview Preparation

### Beginner
**Q1. RANK vs. DENSE_RANK — what's the difference? ⭐⭐⭐**
RANK leaves gaps after ties (1,2,2,4); DENSE_RANK doesn't (1,2,2,3). DENSE_RANK is generally preferred in practice for more intuitive, gap-free numbering.

**Q2. Why use Left Outer Join when joining a fact table to a dimension? ⭐⭐**
It preserves every fact row even if a matching dimension key is missing, avoiding silent fact-row loss that an inner join could cause.

### Intermediate
**Q3. Why is Overwrite the correct sink update method for a "top 5" business view, while Upsert was correct for silver? ⭐⭐⭐**
Silver represents persistent, individually-evolving entity records (upsert by business key fits). A gold aggregate view is recomputed wholesale every run with no stable per-row key to merge against — the entire result set is meant to be replaced, which is exactly what Overwrite does.

**Q4. A window-ranking result shows every row as rank 1 — what's the most likely cause? ⭐⭐⭐**
An accidental (or leftover) PARTITION BY column, causing each row to fall into its own single-row partition and trivially rank first within it. Clear the partition-by field for a single, global ranking.

**Q5. What must stay consistent between Alter Row and the Sink when building an aggregated view?**
Alter Row's row-level operation (e.g., "Insert if") and the Sink's table-level Update Method (e.g., Overwrite) must both reflect the same intended write semantics — mismatching them (e.g., Alter Row still set to "upsert if" while the sink expects Overwrite) causes validation errors.

### Senior / Architecture
**Q6. Design the gold layer for a reporting suite needing both a stable "current top performers" view and a historical trend of rankings over time.**
The "current" view: Overwrite sink, recomputed each run (this chapter's pattern). The historical trend: a **separate** table, appended (not overwritten) each run with a run-date column, so each run's ranking becomes one more row in a growing history — a genuinely different requirement needing a different sink strategy (append, not overwrite, and likely not upsert either, since the same airline/date combination shouldn't be "updated," only ever added).

**Q7. When would PARTITION BY actually be the correct choice in a gold-layer ranking, given this chapter deliberately left it empty?**
Whenever ranking should be scoped **within groups** rather than globally — e.g., "top 5 products *per store*," "top 3 defect types *per production line*" — PARTITION BY the grouping column so DENSE_RANK restarts at 1 within each group instead of ranking across the entire dataset.

### Scenario / Tricky
**Q8. "Our top-5 view accumulates far more than 5 rows over time."** The sink is very likely still set to Upsert (or Append) instead of Overwrite — an aggregated, wholesale-recomputed view must fully replace its target each run.
**Q9. "Two airlines have identical revenue — how does our ranking output look with DENSE_RANK vs. RANK?"** DENSE_RANK: both get the same rank (e.g., both rank 2), and the next distinct value gets rank 3 (no gap). RANK: both get rank 2, but the next distinct value gets rank 4 (a gap equal to the number of tied rows).

---

## 17.10 Common Errors

| Symptom | Cause | Fix / prevention |
|---|---|---|
| Every row ranked 1 | Accidental/leftover PARTITION BY column | Clear the partition-by field for a global ranking |
| Duplicate key column after a join | Both join sides share a column name (e.g., `airline_id`) | Add a Select transformation, delete the duplicate |
| "No update method selected" / sink validation error | Alter Row still configured for upsert while sink expects Overwrite (or vice versa) | Align both to the same intended semantics (Insert if 1==1 + Overwrite, for a recomputed view) |
| Business view silently accumulates stale rows across runs | Sink set to Upsert/Append instead of Overwrite | Use Overwrite for wholesale-recomputed aggregate views |
| Fact rows disappear after a join | Used Inner Join instead of Left Outer Join against a dimension | Switch to Left Outer Join, fact table as the left stream |

---

## 17.11 Best Practices

- **Default to Left Outer Join (fact as left stream) when joining fact-to-dimension** — never risk silent row loss from an inner join.
- **Immediately clean up duplicate join-key columns with a Select transformation** — a universal post-join habit.
- **Prefer DENSE_RANK (or ROW_NUMBER) over RANK** unless a specific requirement genuinely calls for rank gaps.
- **Leave PARTITION BY empty for a single global ranking; set it explicitly whenever ranking should reset per group.**
- **Use Overwrite for recomputed aggregate/summary views; reserve Upsert for entity-state tables with a genuine, stable business key.**
- **Keep Alter Row's row operation and the Sink's Update Method mutually consistent** — treat them as one decision, not two independent settings.

---

## 17.12 Revision Notes

### Key takeaways
1. Gold-layer business views join silver fact/dimension data, aggregate a measure, rank it, and filter to a business-meaningful top N — all without code in Data Flow.
2. **Left Outer Join** (fact as left) is the standard fact-to-dimension join type.
3. **DENSE_RANK** (no gaps) is generally preferred over **RANK** (gaps after ties) in practice.
4. **All rows ranked 1** is the classic symptom of an accidentally-set PARTITION BY when a global ranking was intended.
5. **Overwrite**, not Upsert, is the correct sink strategy for wholesale-recomputed aggregate views — Upsert belongs to silver-layer entity-state tables with a stable key.
6. Alter Row's operation and the Sink's Update Method must be kept consistent with each other.

### Cheat sheet
```
Join fact->dimension  : Left Outer Join, fact as left stream
Post-join cleanup     : Select -> delete duplicate join-key column
Aggregate             : GROUP BY dimension_col, agg = SUM(measure)
Window (ranking)      : PARTITION BY (empty for global) | ORDER BY measure DESC
                         window fn = denseRank()   (prefer over rank())
Top-N filter          : rank_col < N+1
Sink update method    : Overwrite  (aggregated/recomputed views)
                         vs Upsert (silver entity-state tables, stable key)
Bug: all rows rank 1  -> check for accidental PARTITION BY
```

### Flashcards
| Q | A |
|---|---|
| Preferred join type for fact-to-dimension? | Left Outer Join |
| DENSE_RANK behavior on ties vs RANK? | No gaps (vs. gaps equal to tie count) |
| Symptom of an accidental PARTITION BY in a global ranking? | Every row ranks 1 |
| Correct sink Update Method for a recomputed top-N view? | Overwrite |
| Correct sink Update Method for silver entity-state tables? | Upsert (keyed on business key) |
| What must stay consistent with the sink's Update Method? | Alter Row's row-level operation |

### Quick revision (30 seconds)
Gold business views: Left Outer Join fact-to-dimension (fact as left, then Select away the duplicate key), Aggregate to GROUP BY + SUM, Window with DENSE_RANK (leave PARTITION BY empty for a global ranking — "everything ranks 1" means you accidentally partitioned), Filter to bound the rank (`rank < 6` for top 5). Sink with **Overwrite**, not Upsert — an aggregated view is recomputed wholesale each run, unlike silver's stable-key upserts — and keep Alter Row's operation consistent with the sink's Update Method. This closes out the medallion architecture (bronze → silver → gold) built entirely in ADF. Part IV: setting up Git and Azure DevOps source control for the whole project — feature branches, pull requests, and the publish-to-ARM-template workflow.
