---
name: dashboard-spec
description: Turn a vague dashboard or report request into a written spec before anything gets built. Use whenever someone asks for a dashboard, report, or "some visibility into X", or when requirements are ambiguous. The spec is the deliverable of the first conversation, not the dashboard.
---

# Dashboard Spec

Most BI rework comes from building the wrong thing quickly. This skill interviews the request into a one-page spec that the stakeholder signs off on before any development starts. In async teams, this document replaces three meetings.

## Step 1: Interrogate the request

Ask (or infer and state for confirmation):

1. **Decisions, not data.** What decision will be made differently based on this? "Nice to see" is not a requirement. If no decision can be named, recommend a one-off analysis instead of a dashboard.
2. **Who looks at it, and when?** Exec glancing weekly? Ops team working from it daily? CS pulling it up mid-call? Each audience changes the design.
3. **The Monday morning question.** Write down the exact question the viewer asks when they open it. ("Which accounts got worse this week?")
4. **Existing overlap.** What do they use today? If a certified dashboard already answers 70% of this, propose extending it. Dashboard sprawl is a governance failure.
5. **Freshness and history.** How current does it need to be, and how far back?

## Step 2: Write the spec

```
Title: <working name>
Requestor & audience: <who asked, who views, viewing cadence>
Decision supported: <the sentence from question 1>
Primary question: <the Monday morning question>

Metrics (each must be certified or get a metric-definition first):
  - <metric>: <certified? source model?>

Dimensions & filters: <what viewers slice by>
Grain of the main view: <one row/mark per what?>
Freshness: <daily batch is the default; justify anything faster>
History: <lookback window>
Access: <open, team-restricted, row-level security needs>

Out of scope (explicit):
  - <the adjacent asks being declined and why>

Sign-off: <stakeholder name, date>
```

## Rules

1. **No uncertified metrics on a certified dashboard.** If the spec needs a metric that has no governed definition, that definition is a blocking dependency. Route it through the metric-definition skill.
2. **Out-of-scope is a required section.** Writing down what you're NOT building is what prevents scope creep from arriving as a "quick addition" in week two.
3. **Real-time is a cost, not a default.** Anything fresher than daily batch must name the decision that changes intraday.
4. **The spec gets a yes before development.** Async-friendly: send the spec, get written sign-off, then build. Changed requirements after sign-off update the spec first.

## Handling requirement changes after sign-off

Requirements changing is normal; losing track of them is not. When a stakeholder asks for something different mid-build:

1. Update the spec first, not the dashboard. The spec gets a change log line: date, what changed, who asked, size impact (none / days / re-scope).
2. If the change moves the delivery date, the date change goes in the same message that accepts the change. Accepting scope silently and slipping loudly is backwards.
3. Three material changes = a re-scope conversation, not a fourth edit. The original decision the dashboard serves may have changed; re-interview.

## Step 3: After sign-off

Hand back: the agreed spec, the build checklist (models needed, metric definitions needed, access setup), and a realistic sequence. First version ships small: the primary question answered well beats twelve tiles answered vaguely.
