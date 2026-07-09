---
name: stakeholder-update
description: Write Slack updates for analytics work; progress updates, ship announcements, delay notices, and async standups. Use whenever communicating project status to stakeholders or the team, announcing a dashboard or model change, or flagging a blocker. Written for skimming on a phone.
---

# Stakeholder Update

In a remote analytics team, the Slack update IS the project's heartbeat. Stakeholders who hear nothing assume nothing is happening, then build shadow spreadsheets. This skill produces updates that take 20 seconds to read and leave no open questions about status.

Format rules for everything below: the point in the first line, bullets over paragraphs, bold the parts a skimmer must see, link the artifact (dashboard, PR, doc) instead of describing it. Write for someone reading on a phone between meetings.

## Progress update (recurring or ad-hoc)

```
**<Project>: <status in 5 words>** (on track / at risk / blocked)
- Done since last update: <1-3 bullets, artifacts linked>
- Next: <what ships by when>
- ⚠️ Need: <decision or input required, WHO by WHEN, or "nothing">
```

The "Need" line is the whole reason the update exists. An update with no ask and no risk still states that explicitly, so silence never has to be interpreted.

## Ship announcement

```
**Shipped: <thing>** → <link>
- What it answers: <the Monday-morning question it serves>
- What changed if you used the old version: <1-2 bullets or "nothing, new">
- Known limitations: <the honest one-liner>
- Feedback → <channel/person>
```

Announce in the stakeholders' channel, not the data team's channel. The people who need it don't read #data-eng.

## Delay or bad-news notice

Send it the day you know, not the day it's due. Structure: what's slipping, the new date, the one-sentence reason, what you're doing about it, whether anything is needed from them. No apology spirals; one "sorry for the crunch this causes" maximum. Late bad news compounds; early bad news is just planning.

## Async standup

```
Y: <what actually finished yesterday>
T: <what will finish today, not "working on">
B: <blockers with names attached, or "none">
```

"Finished" means merged, shipped, or sent. Activity is not progress.

## Rules

1. **Cadence beats size.** A two-line update every Friday builds more trust than a monthly essay. Never skip a cycle silently; "no movement this week, blocked on X" is an update.
2. **Numbers in updates follow exec-insights rules.** Every figure has a baseline and a source; nothing invented.
3. **Decisions get their own line.** If an update contains a decision made ("we're excluding trials from the health score"), bold it and name who ratified it. Slack is the change log stakeholders actually read.
4. **Escalations name the trade-off.** "I can have A by Friday or B by Friday, not both; which?" gets answers. "I'm swamped" gets sympathy.
