---
type: concept
title: Error Avoidance Is Not the Objective
description: >
  Frame an agent's goal as the result the work exists to produce and use error counts as a diagnostic, because an objective framed as not failing pushes a delegate toward doing nothing, doing the minimum or asking for approval at every step.
evidence: weak
sources:
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 7 (Achieve excellence, don't just avoid errors: the crew became gun-shy, and the safest way to avoid a mistake was to do nothing); ch. 5 (hunker-down culture; the leave chit routed through seven people)"
  - title: "The Art of Action"
    resource: "Stephen Bungay, ch. 3 (Moltke's principle that sins of omission are more serious than sins of commission; no punishment for a failed calculated risk)"
  - title: "No Rules Rules: Netflix and the Culture of Reinvention"
    resource: "Reed Hastings, Erin Meyer (2020), ch. 6 (in a business that is not safety-critical, the risk is failing to create, and rapid recovery is the better model)"
---

Marquet's submarine was judged on its mistakes. Its crew became gun-shy, and he
reports the reasoning they arrived at: the safest way to avoid a mistake is to
do nothing or make no decisions. Success came to mean the absence of failure, and
the crew joked that their reward was no punishment. His diagnosis is that error
avoidance is useful for understanding procedures and for spotting trouble early,
but it is a poor organisational objective, because errors never reach zero in a
system that complex. He changed the goal to operational excellence, with error
reduction as a side effect rather than the thing people thought about each day.
This is the wiki's application to agents, not a claim the book makes about them.

The same pattern appears in his account of the wider crew. Under an error-avoidance
mood, people did the minimum the requirements demanded, and a request for leave
passed through seven people on its way to a signature. Marquet's conclusion was
that it was the system that failed, not the people in it.

Bungay, writing on the Prussian army's reforms, gives the older form of the same
point. Moltke held that sins of omission are far more serious than sins of
commission, and that a subordinate who takes a calculated risk and fails should not
be punished for it. An organisation that punishes the visible error and forgives
the silent omission teaches its members to omit.

Hastings adds a boundary. Netflix, he writes, is not a safety-critical business
like medicine or nuclear power. Its long-run threat is a lack of invention, not
the mistakes that come with trying, so it prefers fast recovery to prevention.

## What it looks like for an agent

An agent whose instructions and evaluation penalise any failure tends toward
refusals, hedged non-answers, requests for approval before trivial steps, and the
smallest edit that passes a check. None of these shows up as an error, so an
error count alone will report a healthy fleet while it stalls. The fix is to score
both sides of the bar: the rate of correct completions, and the rate of declined,
deferred or no-op runs, which a director should read as a warning, not as caution.

Set the objective as the result the work serves, as the [commander's intent](commanders-intent-for-agents.md)
note describes, and keep errors as a diagnostic. An error budget
says how much failure a service may spend, which is a bounded way of accepting
errors, as [agent error budget](agent-error-budget.md) describes. The same logic
judges the agent on its record across runs, not on any single one. Hastings's
test is the portfolio of bets. A delegate is judged on whether its choices, taken
together, moved the work forward (the [context before control](context-before-control.md)
note takes the same view of when a delegate should be left to decide), and a failed attempt that is recovered quickly
is not the failure that counts.

## Where prevention still governs

The argument is about the objective, not about lowering controls. Where a failure
cannot be undone, or its cost is high, prevention keeps its place, and the controls
are the ones that stop the action before it happens, such as
[human approval gates](../harness/human-approval-gates.md) and
[reversible agent actions](../harness/reversible-agent-actions.md). The
[triage of a task](triage-tasks-for-delegation.md) decides which regime applies.
Recovery-first suits reversible work with a quick check; prevention suits work
that cannot be taken back.
