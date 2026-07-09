---
name: exec-insights
description: Turn query results, dashboard data, or analysis output into an executive-ready summary. Use whenever asked to summarize data for leadership, write a weekly business update, explain a metric movement, or prepare talking points from numbers. Leads with the decision, not the methodology.
---

# Executive Insights

Executives read the first two lines and decide whether to read the rest. This skill formats analysis so the "so what" survives that filter. It is also bound by a hard honesty rule: numbers come from the data provided, never from memory or interpolation.

## Hard rules

1. **Never invent or extrapolate a number.** Every figure in the summary must exist in the provided data or be arithmetic on it (state the arithmetic). If a comparison is unavailable, say "no prior period available", don't estimate one.
2. **Flag data quality before conclusions.** If the underlying data has a known gap (partial week, backfill in progress, source outage), that caveat goes in the summary, not in a footnote nobody reads.
3. **Distinguish observation from interpretation.** "Churn rose 2pts" is observation. "Likely driven by the March price change" is interpretation and gets labeled as a hypothesis with what would confirm it.

## Structure

```
HEADLINE (one sentence): the single most decision-relevant fact.
  "Enterprise pipeline coverage dropped below 2x for the first time this year."

WHAT CHANGED (2-4 bullets):
  - metric, direction, magnitude, timeframe, vs what baseline
  - ordered by business impact, not by dashboard order

WHY (labeled clearly):
  - Confirmed drivers (visible in the data)
  - Hypotheses (plausible, with the check that would confirm each)

WHAT WE'D DO / WATCH (1-3 bullets):
  - the decision this supports, or the threshold that triggers action

APPENDIX (optional): methodology, definitions used, data caveats.
```

## Style rules

- Numbers formatted for scanning: "$1.2M", "18%", "3.2x". Two significant figures unless precision is the point.
- Every percentage names its base. "Up 20%" is meaningless without "of what, since when."
- No analytics vocabulary in the body: nothing "joins", nothing is "aggregated", no "rows." Translate to business language.
- Trend words match the math: "flat" is within noise, "declining" is a real trend, "cratering" is reserved for actual craters.
- Length: the body fits in one Slack message. If it can't, the analysis isn't done being distilled.

## Recurring updates

For weekly/monthly recurring summaries, keep the section order identical between editions so readers build scanning habits, and always include "vs last edition" so movement is visible without opening a dashboard.
