---
type: concept
title: Leading Indicators
description: >
  Choose a few credible, countable indicators of an agent fleet's output,
  each paired with a counter-indicator for quality, and prefer ones that show
  trouble early enough to act, such as progress against a linear target and
  forecasts tracked against later forecasts and actuals.
sources:
  - title: "High Output Management"
    resource: "Andrew S. Grove (1983, 2015 ed.), ch. 2 (Indicators as a Key Tool, The Black Box, Controlling Future Output)"
  - title: "AI Agents"
    resource: "AI Agents (Koenigstein), ch. 7, Monitoring Your Agents (Table 7-2 and the monitoring-granularity sidebar)"
  - title: "Engineering a Safer World: Systems Thinking Applied to Safety"
    resource: "Engineering a Safer World: Systems Thinking Applied to Safety (Nancy G. Leveson), ch. 12, §12.4–12.8, pp. 400–414"
---

Grove treats any production-like activity, administrative work included, as a
**black box**: inputs and labour go in, output comes out. Indicators are how
you see the output, and **windows cut into the box** are how you see what the
output will be. A fleet of agents is such a box. This note is about choosing
its indicators and where to look; running the telemetry that collects them is
observability work.

## What makes a good indicator

- **Output, not activity.** Measure a salesman by orders, not calls. For
  agents: merged changes or resolved tickets, not tool calls or tokens spent.
- **A physical, countable thing.** And Grove's first rule: "a
  measurement—any measurement—is better than none."
- **Pair every indicator with its counter-effect.** "Indicators tend to direct
  your attention toward what they are monitoring," and pushing one measure
  pushes past its useful range: inventory measured alone gets cut until
  shortages appear. Pair quantity with quality (vouchers processed with
  errors found; breakfasts per waiter with complaints per waiter) and schedule
  with capability (avoiding both "the perfect compiler that will never be
  ready" and the inadequate one rushed out). For agents, a throughput count
  always needs a rejection or rework count beside it.
- **Few, focused, looked at early.** Grove's five morning indicators for the
  breakfast factory (forecast with yesterday's variance, raw materials,
  equipment, staffing, a quality log) are read first thing so a potential
  problem can be fixed before it becomes a real one that day.

## Indicators that lead

**Leading indicators** show trouble in advance and leave time to act, but only
if you believe them: "Unless you are prepared to act on what your leading
indicators are telling you, all you will get from monitoring them is
anxiety." Choose credible ones. Grove's forms:

- **Linearity.** Plot cumulative progress against a straight line to the
  target. A recruiting plan well below the line in April warns in time; the
  end-of-term count warns too late. It also exposes output bunched into the
  last week, which leaves no room for one late failure. A long agent batch
  checked this way shows whether it will finish before it finishes.
- **Trend against a standard.** Output this period against past periods and
  against an expected level. Trends prompt extrapolation; the gap from
  standard prompts the question of why.
- **The stagger chart.** Each period, add a new row of forecasts for the coming
  periods beside the earlier rows and the actuals. It shows the outlook and
  how the outlook is shifting, which Grove calls "the most valuable indicator
  of business trends that I have ever seen." Forecasters take it seriously
  because every forecast is later compared with the next one and the actual.
- **An archive.** Indicators kept systematically over time let you scan for
  unhealthy departures from the norm when something breaks, instead of
  researching in a hurry while the problem grows.

For agents, behaviour leads failure. Koenigstein warns that "silent
behavioral drift is often more dangerous than hard failures", because a
drifting agent keeps returning answers that look fine. His monitoring table
puts behaviour signals first: whether the agent keeps to its role and style
constraints, whether its output stays schema-valid, and how it uses its
tools. These show reasoning drift before a hard error does. Cost per run is
the leading indicator for a runaway loop or a budget regression. Schema
validity alone is a weak behaviour signal, because
[schema-valid decisions can still diverge](../evaluation/schema-valid-decisions-can-diverge.md).

## Forecasting the workload

Grove applies factory forecasting to administrative work: with credible
indicators, de facto standards inferred from trend data can size staffing to
forecast workload, and without that rigour work expands to fill the time
available. He also warns against giving the forecast to one accountable party:
have both the producing and the requesting side forecast, so each performs
against its own prediction. For an agent fleet, the forecast feeds
[planning](planning-as-gap-reconciliation.md) and the director's
[span of control](span-of-control.md); the indicators are what the agents
report at each [scheduled review](scheduled-review-cadence.md).

Leveson (§12.6) cautions against urging operators to watch for vaguely defined weak signals whose importance may only become obvious after a loss. She instead argues for hazard education that helps operators recognise meaningful precursors. An agent-supervision analogue is to investigate suspected warning patterns against failure and non-failure runs before using them to steer work. This is a proposed application, not evidence that any particular agent signal predicts failure.
