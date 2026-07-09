---
name: data-incident
description: Handle a data incident; wrong numbers on a dashboard, broken pipeline, metric discrepancy reported by a stakeholder, or an executive asking why two reports disagree. Use the moment someone says "this number looks wrong". Covers triage, communication, root cause, and postmortem.
---

# Data Incident

When a stakeholder says "this number looks wrong," two clocks start: one on the fix, one on their trust. The second clock runs faster. This skill's priority order is: confirm, communicate, contain, fix, prevent. Fixing before communicating is the classic mistake; people who are staring at a wrong number need to know you know.

## 1. Triage (first 30 minutes)

- **Reproduce it.** Confirm what the stakeholder sees. "Wrong" often means "different from my spreadsheet", which may be a definition mismatch, not an incident (route to metric-definition).
- **Scope it.** Which dashboards, metrics, and consumers are affected? One tile or the whole mart? Since when?
- **Severity:**
  - SEV1: certified metrics wrong in front of execs/board, or revenue-impacting decisions being made on bad data
  - SEV2: visible errors in team-level reporting, workaround exists
  - SEV3: internal/non-certified assets, no decisions at risk

## 2. Communicate (before you start fixing)

Post in the affected stakeholders' channel within the first hour:

```
⚠️ **Data incident: <asset/metric>**
- What's wrong: <one sentence, no jargon>
- Affected: <dashboards/metrics/date range>
- Do not use <X> for decisions until the all-clear.
- Cause: <known / under investigation>
- Next update: <specific time>
```

Then actually send the next update at that time, even if it's "still investigating." Missed update times during an incident cost more trust than the incident.

## 3. Contain

- Take clearly-wrong assets out of circulation: banner on the dashboard, unpublish, or annotate. A visible "under maintenance" beats a silently wrong number.
- If the bad data came from a pipeline write, stop the schedule before it compounds (incremental models especially).

## 4. Root cause & fix

Trace lineage upstream: dashboard → mart → intermediate → staging → source. Diff against the last known-good run. Common culprits in rough order: upstream schema/source change, silent join fan-out from new duplicates, timezone/date boundary, backfill collision, definition drift between layers.

Fix with the same rigor as any change: PR with validation evidence (analytics-pr skill), reconciliation against known-good, then backfill affected periods. Speed does not waive review on SEV1; it's when review matters most.

## 5. All-clear & postmortem

All-clear message mirrors the incident message: what was wrong, root cause in one sentence, what was fixed, what data was restated (with date ranges), what now prevents recurrence.

For SEV1/SEV2, write a blameless postmortem within a week: timeline, root cause, detection gap (why didn't a test catch this before a human did?), and prevention items filed as real tickets. The postmortem's key question is always the detection gap. Every incident a stakeholder reports before monitoring does is a monitoring failure by definition.

## Rules

1. Never argue a number is right until you've reproduced the stakeholder's view of it.
2. Never fix silently. Restated numbers with no announcement teach people to screenshot dashboards "before data changes them again."
3. Every incident ends with at least one new test or alert. Zero-learning incidents repeat.
