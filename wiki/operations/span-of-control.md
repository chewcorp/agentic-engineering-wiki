---
type: concept
title: Span of Control
description: >
  How many agent streams one director can run is set by the review time each
  stream needs, so size the fan-out to the director's capacity, refuse work
  beyond it at the outset, and keep slack for the unexpected.
sources:
  - title: "High Output Management"
    resource: "Andrew S. Grove (1983, 2015 ed.), ch. 3 (Speeding Up the Line; Built-In Leverage: How Many Subordinates Should You Have)"
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §2.3 Delegation in Human Organizations (Span of control)"
---

Grove treats the number of people reporting to a manager as built-in
[leverage](managerial-leverage.md). Too few wastes it; too many bogs the
manager down, with the same result. His rule of thumb for a mostly supervisory
manager is **six to eight** direct reports, derived from about **half a day per
week per subordinate**: two days a week per subordinate would probably lead to
meddling, and an hour a week is not enough to monitor.

Agents do not tire, but the person or orchestrator directing them does. The
transferable part of Grove's rule is the derivation, not the number: span is
the director's available review time divided by the review time each stream
needs. That per-stream cost falls as the agent's
[task-relevant maturity](task-relevant-maturity.md) on the task rises, so a
director can run more mature streams than new ones. Grove also counts
non-supervisory load: half a day a week on a coordinating group counts as one
subordinate, and the total should stay within the same range.

Grove adds loading rules from the factory:

- **Don't overload the line; say no at the outset.** A factory will not start
  material that would back up behind a bottleneck. Say no early, explicitly or
  by not delivering, because abandoning work after it reaches a higher-value
  stage costs more. For agents: do not dispatch work whose output nobody has
  time to review, because it queues at the director (compare
  [stage-specific WIP accounting](../orchestration/stage-specific-wip-accounting.md)).
- **Allow slack.** Like a freeway past its optimum load, a fully loaded
  schedule halts on one unexpected call. Leave enough slack that one
  escalation does not wreck the rest of the review schedule.
- **Keep a raw-material inventory of discretionary projects.** Distinct from
  work in process, which spoils. Grove's warning is pointed: without such an
  inventory, a manager will probably spend free time
  [meddling](managerial-leverage.md) in subordinates' work.
- **Use the calendar as a production plan.** Identify the immovable
  commitments (the limiting steps), schedule the flexible work around them,
  and batch like tasks, such as reading a stack of reports in one block, to
  spread the set-up cost. Reviews held on a
  [scheduled cadence](scheduled-review-cadence.md) are where that batching
  happens.

The right fan-out also depends on what is at stake. The framework's treatment of
span of control, borrowed from human organisations, says the optimum is set by
the goal and the domain, and by how a director trades cost against reliability.
Sensitive, critical work may need more accurate oversight, and a higher cost for
it, while routine, less consequential work can accept a looser watch at the
expense of granularity. The same limit applies to a central agent that coordinates
others, which the framework notes can face latency and computational bottlenecks.
This is a conceptual argument with no measured thresholds.

