---
type: concept
title: Triggers for Re-Allocating Delegated Work
description: >
  Decide in advance which events, both changes outside the work and failures inside it, should make a director re-allocate a delegated task, and let the task's reversibility and urgency choose between adjusting, re-delegating, re-planning or stopping.
evidence: weak
sources:
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §4.4 Adaptive Coordination (external and internal triggers; adaptive response cycle; Fig. 2)"
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §6.1 Towards Delegation-centred Protocols (checkpoint artifacts for swapping delegatees)"
---

A static plan is not enough for work that is uncertain or long-running. Once a
task is under way, the director needs to know which events mean the allocation
should change. The framework lists the triggers in two groups. External triggers
come from outside the work: the specification changes, the task is cancelled, the
price or availability of a resource changes, a higher-priority task pre-empts the
resources, or a security system flags the delegate's actions. Internal triggers
come from the delegate: it misses its agreed service-level objectives, it exceeds
its budget or asks for more resources, an intermediate artifact fails verification,
or it stops responding.

Naming the triggers before the work starts lets the director act on them quickly.
Several of the internal triggers are the measurable signals of
[outcome versus process monitoring](outcome-versus-process-monitoring.md), and the
budget trigger is the spend limit that a
[session budget circuit breaker](../harness/session-budget-circuit-breaker.md)
enforces mechanically. The framework's response cycle runs from monitoring to
detection, then diagnosis of the root cause, then a choice of response.

The response is chosen on two scales. The first is urgency. A less urgent problem
leaves time to re-delegate, while an urgent one needs a response that was settled
in advance. The second is the reversibility of the task, which the framework says
governs the choice. A reversible sub-task that fails may be re-delegated
automatically. A failure in an irreversible, high-criticality task should trigger
immediate termination or escalation to a person, which matches the stricter
handling in [reversible agent actions](../harness/reversible-agent-actions.md) and
the [prepared envelope](../harness/envelope-bounded-autonomy.md).

The possible responses form a scale, from the smallest change upward. The
delegate's operating parameters can be adjusted, sub-tasks can be given to another
delegate, or the decomposition can be redone and the new pieces allocated. A
[degradation ladder](../orchestration/degradation-ladder.md) sets the same kind of
fallbacks for a whole system in advance. Any response can also be escalated up the
chain to the original delegator or to a human overseer, as
[supervision-tree escalation](../orchestration/supervision-tree-escalation.md) does for
restarts.

Each switch has a cost. Handing work to a new delegate wastes what the first one
did and adds overhead for negotiation and verification, so a trigger should lead to a
change only when the expected gain is greater. The framework also notes a
structural limit on the centralised option, in which one coordinating agent sees
every task and re-allocates them. Like a human manager, that node faces limits of
latency and attention, and [span of control](span-of-control.md) describes how such
limits set the number of streams a single director can run.

The framework's triggers and response scale come from a conceptual proposal in a
preprint. It gives no measured thresholds, so the choice of triggers and their
levels is a design decision for each deployment.

## Checkpoints make a switch cheaper

The cost of re-delegation is the work the first delegate has already done, which is
lost if the next delegate must start again. The framework's proposed protocol
extensions answer this with checkpoint artifacts: the agent commits its state to
shared storage at intervals, the task refers to the latest snapshot, and a
replacement can resume or restart from it with little overhead. The authors add that
partial completion and compensation for work already done must be settled for this to
hold, and they present the design as a proposal. For a director the lesson is to
decide in advance what state a run must save, so that a trigger which moves the work
to another delegate costs the completed steps only as far as they were not saved.
Where a run cannot checkpoint, the trigger's cost rises, and that is a reason to
keep the task narrower, as [atomic versus open-ended delegation](atomic-versus-open-ended-delegation.md)
describes.
