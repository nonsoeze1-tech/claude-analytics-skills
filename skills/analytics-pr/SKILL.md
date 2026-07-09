---
name: analytics-pr
description: Write pull request descriptions and manage the review workflow for analytics code changes (dbt models, SQL, BI configuration). Use when opening a PR, describing changes, or preparing validation evidence. In analytics, the PR description carries the proof of correctness, not just the diff.
---

# Analytics PR

In software, tests prove the code works. In analytics, the diff alone can't show that the numbers are right, so the PR description must carry the evidence. A reviewer should be able to approve an analytics PR without running anything, because the author already ran it and showed their work.

## PR description template

```
## What & why
One paragraph: the change, the ticket it closes, who's waiting on it.

## Changes
- <model/file>: <what changed at the logic level, not the syntax level>
  "Rebuilt account_health grain from account-week to account-day" not "edited account_health.sql"

## Validation evidence (required, this is the section reviewers read)
- Row counts: <old vs new, with the reconciliation query or a link to it>
- Spot checks: <3-5 known entities traced through, e.g. "Account X: expected $42k ARR, model returns $42k">
- Metric continuity: <for changed metrics, before/after values for the last 3 periods and why any differences are correct>
- dbt: <build + test results for the affected selection, `dbt build -s state:modified+`>

## Downstream impact
- Exposures/dashboards affected: <named, with owners tagged if the numbers they see will change>
- Breaking changes: <renamed/removed columns, grain changes> and the migration note for each

## Rollback
How to revert safely if something's wrong post-merge. "Revert the PR" is acceptable
only if the model isn't incremental and no backfill ran.
```

## Rules

1. **Validation evidence is not optional.** A PR that changes numbers without showing before/after reconciliation gets REQUEST CHANGES regardless of code quality. This is the difference between analytics engineering and hoping.
2. **If a certified metric's value will change, the PR says so loudly** and the metric owner is a required reviewer. Executives finding out from the dashboard is a fireable-offense-shaped event.
3. **One concern per PR.** Refactor and logic change in the same diff means the reviewer can't tell which line changed the numbers. Split them.
4. **Small PRs are a courtesy and a control.** Over ~400 changed lines of SQL, review quality collapses. Stack PRs instead.
5. **Merge = communicate.** If the change affects visible numbers or dashboard behavior, the merge triggers a stakeholder update (see stakeholder-update skill). Shipping silently is how trust erodes.

## Reviewing someone else's analytics PR

Run the sql-review skill on the code, then audit the evidence: do the row counts actually reconcile, were the spot-check entities cherry-picked, does "small expected difference" have a stated reason? Absent evidence is a finding, not a formality.
