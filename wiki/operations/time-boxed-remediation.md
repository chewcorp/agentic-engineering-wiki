---
type: concept
title: Time-Boxed Remediation for an Underperforming Agent
description: >
  When an agent keeps falling short on a task without a single failure that forces reallocation, give it a fixed window with small, measurable goals and frequent check-ins, and decide at the window's end whether to keep it on the task, rather than waiting and hoping that the gap closes.
sources:
  - title: "Software Engineering at Google"
    resource: "Titus Winters, Tom Manshreck, Hyrum Wright (eds.), ch. 7 (How to Lead a Team: the \"ignore low performers\" antipattern; \"hope is not a strategy\"; a time-boxed coaching plan)"
---

The Google chapter describes a common managerial failure: a leader hopes that a
low performer will improve or leave, and in the meantime the team carries the
gap, high performers lose time and morale, and the leader's own credibility
falls. The remedy it gives is to set a specific period, two months as its example,
with small and measurable goals and weekly check-ins that state the milestones
expected. Early action is kinder than waiting, because the choice of helping the
person up or moving them on is still open. This is the wiki's application to
agents, not a claim the chapter makes about them, and its advice about humility
and respect between people does not carry over.

## When this applies

Sudden failures that threaten the work are a job for the
[triggers for re-allocating delegated work](reallocation-triggers.md), which
move the task at once. Time-boxed remediation is for the slower case: an agent
that is not failing dangerously but keeps producing output that needs
correction, or whose results sit below the bar on a task it was given as
ready for. Its [task-relevant maturity](task-relevant-maturity.md) on that task
is lower than the assignment assumed.

## The shape of the box

- **A fixed end.** Set a date or a count of runs at the start. The end is the
  moment of decision, so the box must not be renewed by default.
- **Small measurable goals.** Pick one or two checks the agent can pass or fail
  on each run, drawn from the failure it keeps repeating. Use the same criteria
  the [skill and discipline scores](skill-and-discipline-scored-apart.md) use,
  so progress is visible in the same terms.
- **Frequent check-ins.** Review progress at each set interval, as the
  [scheduled review cadence](scheduled-review-cadence.md) does, and correct the
  agent's standing instructions where the failure has a cause that instructions can
  reach. The corrections go into the brief, as
  [actionable corrective feedback](actionable-corrective-feedback.md) describes.
- **An explicit decision at the end.** Either the agent has met the goals and
  stays on the task, possibly with a raised level of [decision rights](decision-rights-per-topic.md)
  set back to where it began, or the task is re-allocated by the triggers that
  govern that move.

## Why not wait

A director who keeps an underperforming agent on a task without a plan spends
review time on it that other streams need, which is the cost that
[span of control](span-of-control.md) limits. Waiting also removes the information
the director needs: a box with a fixed end produces a result to act on, and an
open-ended wait produces none.
