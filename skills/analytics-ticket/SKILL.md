---
name: analytics-ticket
description: Write a Jira (or Linear/Asana) ticket for analytics and BI work. Use whenever scoping a new dashboard, model change, metric, data fix, or analysis into a ticket, or when a stakeholder request needs to be converted into trackable work. Also use to break an epic into shippable tickets.
---

# Analytics Ticket

A BI ticket is a contract between the requestor, the engineer, and future-you reading it in six months. Vague tickets are how "quick pulls" become three-week projects. Every ticket produced by this skill is scoped so someone else on the team could pick it up cold.

## Ticket template

```
Title: <verb + object + consumer>
  Good: "Add expansion-signal fields to account health model for CS dashboard"
  Bad: "Data updates"

Type: dashboard | model change | new metric | data quality fix | analysis | infra

Business context (2-3 sentences):
  Who asked, what decision or workflow this supports, what happens if we don't do it.

Requirement:
  What must exist when this is done. Reference the spec or metric definition
  doc if one exists; write the mini-spec inline if not.

Acceptance criteria (checkable, not vibes):
  - [ ] <model X exists at grain Y with tests passing>
  - [ ] <dashboard tile answers question Z, verified against source>
  - [ ] <stakeholder A confirmed the number matches their expectation>

Dependencies & blockers:
  - Upstream data availability (name the source and owner)
  - Metric definitions needed first
  - Access/permissions requests

Out of scope:
  What this ticket deliberately does NOT include. One sentence minimum.

Validation plan:
  How correctness will be demonstrated before this closes
  (reconciliation query, before/after comparison, UAT with requestor).

Size: XS (<half day) | S (1-2 days) | M (3-5 days) | L (needs breaking down)
```

## Rules

1. **No acceptance criteria, no ticket.** "Improve the dashboard" is not closeable. Every criterion must be a check someone can perform.
2. **L means split.** Any ticket sized L gets broken into tickets that each ship independent value. Propose the split rather than filing the L.
3. **The requestor is named.** Tickets with no named stakeholder get deprioritized into oblivion or, worse, built anyway for nobody.
4. **Data dependencies surface at scoping.** "Blocked: waiting on RevOps for the field mapping" discovered on day one is planning; discovered on day four is a slipped sprint.
5. **Out of scope is required.** It's the cheapest scope-creep insurance that exists.

## Breaking down epics

When handed something big ("build GTM reporting"), decompose by consumer value, not by technical layer. "Pipeline coverage dashboard v1" ships value; "build all staging models" does not. Sequence tickets so something demoable exists every week.
