---
type: concept
title: Delegation Is More Than Decomposition
description: >
  Delegating a task is a sequence of decisions that transfers authority and responsibility, sets clear roles and boundaries, matches capability and assesses risk, and keeps monitoring going, so splitting a task into sub-tasks is only one step of delegating it.
evidence: weak
sources:
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §1 Introduction (Delegation is more than decomposition) and §2.1 Definition"
---

Splitting a large job into smaller ones and handing the pieces out is task
decomposition, and agent frameworks do it routinely. Tomašev and colleagues argue
that it is not delegation. Drawing on earlier work by Castelfranchi and Falcone,
they define intelligent delegation as "a sequence of decisions involving task
allocation" that also transfers authority, responsibility and accountability,
sets clear specifications for roles and boundaries, makes the intent clear, and
establishes trust between the parties. Decomposition and capability matching can
be part of it for complex tasks, but the transfer of responsibility is what makes
it delegation.

For a director this changes what a hand-off has to include. Beyond a sub-task,
it needs a named owner, the authority the owner holds, the limits on that
authority, and an account of who answers for the outcome. The framework's
reading of delegation lists five further elements that a hand-off must address:
risk assessment, which trust can moderate, capability matching, continuous
performance monitoring with adjustment from feedback, and assurance that the
distributed task completes under its constraints.

Most of these are already in the wiki as separate notes. The director keeps
responsibility even after handing work over, as
[delegation with monitoring](delegation-with-monitoring.md) says. Authority is set
by [autonomy levels](autonomy-levels.md) and the [prepared
envelope](../harness/envelope-bounded-autonomy.md). Capability is judged per task
by [task-relevant maturity](task-relevant-maturity.md). Monitoring is covered by
[outcome versus process monitoring](outcome-versus-process-monitoring.md). This note
states the frame that joins them: a delegation is not complete when the sub-tasks
are issued, and an agent system that only decomposes has skipped most of the
decisions.

The framework's motive is that current practice relies on simple heuristics that
do not adapt to change or recover from failure. It presents intelligent delegation
as the answer for high-stakes deployments. That is a claim about what is needed, and
the paper reports no measured comparison with simpler approaches.

The definition is broad on purpose. It also covers humans delegating to agents,
agents delegating to agents, and agents delegating to people, which the
framework treats as equally relevant. This note is about the first two, the
delegation of agent work to agents. The human side of delegation, including the
welfare effects of managing people with algorithms, is outside this wiki's scope.
