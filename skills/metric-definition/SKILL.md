---
name: metric-definition
description: Define a new business metric or audit an existing one using a governance template. Use whenever someone proposes a new KPI, asks "how should we measure X", disputes a number, or two teams report different values for the same metric name.
---

# Metric Definition

A metric that isn't written down is a future incident. Two dashboards disagreeing on "active users" costs more trust than any outage. This skill forces every metric through the same template before it ships.

## The template

Produce this for every metric, no fields skipped:

```
Metric: <name, exactly as it will appear in BI tools>
Owner: <one named team or role, never "everyone">
Status: proposed | certified | deprecated

Definition (one sentence, business language):
  <e.g. "Count of accounts with at least one qualifying action in the trailing 28 days.">

Grain & unit: <account / user / seat / dollar; per day / week / point-in-time>

Inclusions & exclusions (the fights, settled in writing):
  - Trials: in or out?
  - Internal/test accounts: how identified, excluded where?
  - Refunds, credits, comps?
  - Deleted or merged entities?

Source of truth:
  - Model: <dbt model / semantic layer object>
  - Field(s): <columns>
  - Upstream systems: <CRM, billing, product events>

Edge cases & known limitations:
  - <late-arriving data, timezone convention, backfill behavior>

Tests:
  - <dbt tests, reconciliation checks, alert thresholds>

Related metrics & how this differs:
  - <e.g. "Differs from 'engaged accounts' by requiring a billable event">

Change log:
  - <date>: <what changed and why>
```

## Rules

1. **One name, one number.** If a proposed metric name already exists with a different definition, the new one must be renamed or reconciled. Never let two definitions share a name, even temporarily.
2. **The owner settles disputes.** Every definition names one owner. "Finance owns ARR" ends arguments that "the data team owns everything" cannot.
3. **Exclusions are the definition.** Most metric disputes are inclusion fights (trials, test accounts, refunds). Force them into writing at definition time, not at dashboard-disagreement time.
4. **Certified means tested.** A metric is not certified until its source model has tests covering the definition's claims (uniqueness at the declared grain, accepted values on status fields it filters by).
5. **Deprecate loudly.** When a definition changes, the old version gets a change log entry and downstream consumers get named. Silent redefinition is how trust dies.

## When auditing an existing metric

Work backwards through the template: find the SQL, reconstruct the actual definition, then compare against what stakeholders believe it means. Report gaps as: "The dashboard says X, the SQL computes Y, they differ when Z."
