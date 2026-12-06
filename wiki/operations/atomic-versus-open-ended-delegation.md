---
type: concept
title: Atomic Versus Open-Ended Delegation
description: >
  Choose at assignment whether a delegate receives a strict specification for one bounded action or authority to decompose an objective and pursue its own sub-goals, and set the reporting cadence and monitoring agreed in advance to match.
evidence: weak
sources:
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §4.2 Task Assignment; Fig. 1"
---

When a director assigns work, the most consequential choice is how much latitude
goes with it. The framework distinguishes two forms. Atomic execution gives the
delegate a strict specification and a narrow scope: it does the stated thing and
returns the result. Open-ended delegation gives the delegate authority to decompose
the objective and pursue sub-goals of its own choosing. The assignment sets the
role, the boundaries and the level of autonomy, so the form of delegation is part
of the assignment, not something the delegate picks up as it goes.

The two forms ask for different controls. An atomic assignment can be checked
against its specification, and a reviewer can tell whether the result is right.
An open-ended assignment can be judged only against the objective and the
boundaries, because the sub-goals are not fixed in advance, so the director must
watch the path as well as the result ([outcome versus process
monitoring](outcome-versus-process-monitoring.md)). An open-ended mandate given to an
agent that has shown reliability only on atomic work is the risky case. That is a [task-relevant maturity](task-relevant-maturity.md) question: the
latitude should match what the agent has shown on this kind of task.

The framework adds two points. Autonomy is not static. It can be narrowed
implicitly, by the cost of the delegate's actions, or explicitly, by the
director's trust model, and either can be changed later. And delegation can be
recursive. An agent may be assigned to split a task and assign the pieces, which
delegates the act of delegation itself. Each level then needs the same
assignment fields, and a nested delegate's authority should not exceed the one it
was given.

The assignment should also settle how the work will be watched before it starts.
The framework asks that the cadence of progress reports, and whether they come
from the delegate or from direct inspection, be agreed up front. Those terms fit
the [scheduled review cadence](scheduled-review-cadence.md) and the
[responsibility brief](responsibility-brief.md), which state what to report and
what deserves attention.

The source is a conceptual framework in a preprint, and it reports no measured
comparison of atomic and open-ended assignments, so the distinction is offered as
a design choice to make explicitly.
