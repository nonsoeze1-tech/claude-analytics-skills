---
name: dbt-model
description: Build or modify dbt models following warehouse layer conventions. Use whenever creating staging, intermediate, or mart models, editing model SQL, or adding sources. Tests and documentation are part of the model, not a follow-up task.
---

# dbt Model Builder

Every model ships as a set: SQL + schema.yml entry + tests. Producing model SQL without its yml is an incomplete answer.

## Layer conventions

**Staging (`stg_<source>__<entity>`)**
- One model per source table. Nothing else.
- Allowed: rename, cast, basic cleaning (trim, lower, null-if placeholder values), boolean derivation.
- Forbidden: joins, aggregations, business logic.
- Materialize as view.

**Intermediate (`int_<entity>_<verb>`)**
- Where joins and business logic live (`int_subscriptions_enriched`, `int_events_sessionized`).
- Each intermediate model does one conceptual job. If you can't name it with one verb, split it.
- Materialize as ephemeral or view unless there's a measured reason not to.

**Marts (`fct_`, `dim_`)**
- Business-facing. Grain declared in the model's yml description, first sentence, always: "One row per account per day."
- No mart references another mart's SQL logic; shared logic gets promoted to intermediate.
- Materialize as table (or incremental with an explicit uniqueness key and a late-arriving-data strategy).

## Non-negotiables

1. **Declare the grain before writing SQL.** If the request doesn't specify grain, ask. Most modeling bugs are grain bugs.
2. **Every model gets tests.** Minimum: `unique` + `not_null` on the primary key. Foreign keys get `relationships` tests. Enums get `accepted_values`.
3. **Sources are declared, never hardcoded.** All raw references go through `source()`; all model references through `ref()`. A raw `database.schema.table` string in model SQL is an automatic revision.
4. **Preserve history on refactors.** When replacing or renaming a model that consumers depend on, plan the transition: keep the old relation as a view over the new one, or confirm every downstream exposure is updated in the same PR. Zero-disruption cutovers are the standard.
5. **Docs written for the business reader.** The yml description answers: what is one row, what filters are baked in, which fields are commonly misread.

## Workflow

1. Restate the request as: entity, grain, layer, consumers.
2. Check existing models for the entity first; extend before creating.
3. Write SQL following the layer rules above.
4. Write the schema.yml entry: description with grain sentence, column docs for anything non-obvious, tests.
5. State what should be verified before merge: row counts vs source, spot-check against a known-good report, test run results.

## Style

- CTE-first structure: imports (ref/source pulls), logic, final select.
- Explicit final column list. No `select *` leaving any model.
- Business rules commented inline with a date or ticket reference.
