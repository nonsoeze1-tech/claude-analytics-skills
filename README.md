# Claude Code Skills for Analytics Engineering

Reusable [Claude Code](https://code.claude.com) skills I use daily as a Senior BI Engineer. They encode the standards I hold my own work to, so the AI holds itself to them too: SQL that survives code review, dbt models that follow warehouse conventions, metrics with governed definitions, and executive summaries that lead with the "so what."

I built the originals for my team's internal workflows. These are generic, sanitized versions that work with any Snowflake/dbt/Tableau-style stack.

## Why skills instead of prompts

Pasting instructions into a chat works once. A skill is a standard: it loads automatically when the task matches, the whole team gets the same guardrails, and improving the skill improves everyone's output. After a correction in code review, I update the skill so the mistake can't happen twice. The AI compounds instead of resetting.

## The skills

They cover the full delivery lifecycle of a BI team, not just the code: intake → ticket → spec → build → review → ship → communicate → incident.

**Scoping & requirements**

| Skill | What it does |
|---|---|
| `analytics-ticket` | Converts stakeholder requests into Jira/Linear tickets with acceptance criteria, dependencies, and a validation plan |
| `dashboard-spec` | Interviews stakeholders' questions into a written spec, with sign-off and change handling, before any dashboard gets built |
| `metric-definition` | Forces every new metric through a governance template: definition, grain, edge cases, owner, tests |

**Build & review**

| Skill | What it does |
|---|---|
| `dbt-model` | Builds dbt models that follow layer conventions, with tests and docs treated as part of the model, not an afterthought |
| `sql-review` | Reviews SQL the way a senior engineer would: correctness traps first, then performance, then style |
| `analytics-pr` | PR descriptions that carry validation evidence: reconciliation, spot checks, metric continuity, downstream impact, rollback |

**Communicate & operate**

| Skill | What it does |
|---|---|
| `stakeholder-update` | Slack progress updates, ship announcements, delay notices, and async standups, written for phone-skimming |
| `exec-insights` | Turns query results into executive-ready summaries that lead with the decision, not the methodology |
| `data-incident` | "This number looks wrong": triage, stakeholder comms, containment, root cause, and blameless postmortems |

## Install

Copy any skill folder into your project's `.claude/skills/` directory (or `~/.claude/skills/` for all projects):

```
mkdir -p .claude/skills
cp -r skills/sql-review .claude/skills/
```

Claude Code picks them up automatically. Ask for a SQL review, a new dbt model, or a metric definition and the matching skill loads.

## Design principles

These are opinionated on purpose:

1. **Penalties over praise.** The skills tell Claude what to reject, not just what to aim for. An AI reviewer that can't fail your code is useless.
2. **Definitions before dashboards.** Most BI rework traces back to a metric nobody defined or a question nobody wrote down. Two of the five skills exist purely to force writing things down first.
3. **The artifact is the communication.** In async/remote teams, the PR description, the spec, and the summary ARE the meeting. The skills treat writing quality as part of engineering quality.

## License

MIT. Use them, fork them, adapt them to your stack.
