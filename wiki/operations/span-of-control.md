---
type: concept
title: Span of Control
description: >
  How many agent streams one director can run is set by the review time each
  stream needs, so size the fan-out to the director's capacity, refuse work
  beyond it at the outset, and keep slack for the unexpected.
sources:
  - title: Critical thinking when agents do the work
    resource: Critical thinking when agents do the work (Addy Osmani), Actually paying attention to what's generated
  - title: "High Output Management"
    resource: "Andrew S. Grove (1983, 2015 ed.), ch. 3 (Speeding Up the Line; Built-In Leverage: How Many Subordinates Should You Have)"
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §2.3 Delegation in Human Organizations (Span of control)"
  - title: "SDAD: Spec-Driven Agentic Development for the AI-Native SDLC"
    resource: "Vu Hung Nguyen, Thanh Nguyen, ch. 7 (The Metamorphosis of Agile: human accountability; AI supervisor roles)"
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §3 Previous Work on Delegation (human-in-the-loop: verification load as a scalability bottleneck)"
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


## Unreviewed output is a queue the span must absorb

A source on agile practice for agent-driven development (SDAD, ch. 7) calls the
backlog of generated work that nobody has checked "prompt-review debt", and it
expects human supervisory roles to form around that debt when most
implementation is done by agents. The prediction is the source's, and it is not
measured. The span rule gives a way to watch the same thing as a number: the
unreviewed outputs waiting for the director, and how old they are. When the
queue grows week on week, the span is wider than the review time the director
has, whatever the number of streams on paper. The fix is to narrow the span, or
to set an explicit intake rate for the queue, not to hope the backlog clears
itself.

Adding a reviewing agent does not, by itself, remove the debt. A reviewer that
shares the generator's blind spots adds output to review without adding an
independent check, which is the reason for keeping the
[generator and evaluator separate](../evaluation/separate-generator-from-evaluator.md).

The review time per stream also rises with what the reviewer must read. The
framework's survey of human-in-the-loop work says that the cognitive load of
verifying long reasoning traces and managing context switches impedes reliable
error detection, so human expertise becomes the scaling bottleneck. A stream with
long traces, or one that a reviewer must keep switching into, costs more span
than its count suggests. That is the source's observation from its survey, not a
measurement.

Osmani uses *orchestration tax* for the gap between output volume and what a supervisor can responsibly accept. He describes using agents to flag items against agreed guidelines while reserving the final judgment for himself. If unchecked work accumulates, he suggests improving checks where they genuinely reduce review load or slowing dispatch. This is a practitioner heuristic without a quantified cost model.
