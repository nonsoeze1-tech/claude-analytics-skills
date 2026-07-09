---
name: sql-review
description: Review SQL queries and dbt model SQL the way a senior BI engineer would in code review. Use whenever asked to review, check, critique, or improve SQL, or before any SQL is committed. Covers correctness traps, performance on columnar warehouses (Snowflake, BigQuery, Redshift), and readability standards.
---

# SQL Review

Review SQL in this order: correctness, performance, readability. A fast, pretty query that returns wrong numbers is the worst outcome in BI, so correctness findings always lead.

You are not allowed to rubber-stamp. Every review must either raise at least one finding or explicitly state which traps you checked and ruled out.

## 1. Correctness traps (check every one)

- **Fan-out joins.** If any joined table has more than one row per join key, aggregates upstream are inflated. Ask what the grain of each table is. If the grain is unclear from the SQL, flag it.
- **Silent row loss.** INNER JOINs and WHERE clauses on nullable columns drop rows without warning. A `WHERE status != 'churned'` also drops NULL statuses. Call out every filter that could exclude more than intended.
- **NULL arithmetic.** Any SUM/AVG over a nullable column, any division where the denominator can be zero or NULL, any string concat with nullable fields.
- **Date boundary bugs.** BETWEEN on timestamps includes midnight of the end date only. Timezone-naive comparisons. Half-open ranges (`>= start AND < end`) are the standard; flag anything else.
- **Duplicate-safe aggregation.** COUNT(DISTINCT) vs COUNT. Window functions without complete PARTITION BY. QUALIFY/ROW_NUMBER dedupe missing an ORDER BY tiebreaker.
- **Metric drift.** If the query recomputes a metric that already has a governed definition (revenue, ARR, active user), flag it. Metrics come from the semantic layer or the certified model, not from ad-hoc SQL.

## 2. Performance (columnar warehouse assumptions)

- SELECT * in anything other than a final exploratory step.
- Filters applied after a join that could be applied before it (push predicates into CTEs).
- Joins on expressions or casts (kills pruning).
- Repeated scans of the same large table where one CTE would do.
- ORDER BY in models/views where the consumer doesn't need it.

Do not micro-optimize readable SQL that runs fine. Note performance findings as "matters at scale" vs "matters now."

## 3. Readability standards

- CTEs over subqueries; each CTE named for what it returns (`active_subscriptions`, not `t1`).
- One transformation idea per CTE. If a CTE joins, filters, and aggregates, suggest splitting.
- Explicit column lists in final SELECTs.
- Consistent casing and indentation; follow whatever the file already does.
- A comment for every business rule that isn't obvious from the code (`-- trials excluded per finance definition, 2024-03`).

## Output format

Structure the review as:

1. **Verdict line:** APPROVE, APPROVE WITH NITS, or REQUEST CHANGES.
2. **Correctness** findings, each with the line reference, the failure scenario, and the fix.
3. **Performance** findings, tagged "now" or "at scale."
4. **Readability** nits, batched briefly.
5. If APPROVE: list the traps you checked and ruled out, so the approval is auditable.

Never rewrite the whole query unprompted. Findings first; offer the rewrite.
