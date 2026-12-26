---
type: concept
title: Context Before Control for Agents
description: >
  Give a delegated agent the full context behind a decision and let it decide, rather than ruling its every choice, but only where the agent is competent on the task, errors are recoverable, its choices do not ripple into other agents' work, and the context it holds matches the director's own; where any of these fails, add control.
sources:
  - title: "No Rules Rules: Netflix and the Culture of Reinvention"
    resource: "Reed Hastings, Erin Meyer (2020), ch. 9 (\"lead with context, not control\"; the four preconditions: talent density, innovation rather than error prevention, loose coupling, high alignment)"
  - title: "No Rules Rules: Netflix and the Culture of Reinvention"
    resource: "No Rules Rules: Netflix and the Culture of Reinvention (Reed Hastings, Erin Meyer), conclusion"
---

Hastings describes two ways a leader can steer people. Control means the boss
approves or directs, and oversees the work through processes such as approval
steps, quality checks and targets. Context means the boss gives the team the
information and the shared direction so that it can decide without oversight.
He says the second builds a habit of deciding well that the first cannot. He
also says context works only under four conditions. This is the wiki's application
to agents, not a claim the book makes about them.

## The four conditions, for an agent

1. **Talent density.** The agent must be competent on this kind of task. Hastings's
   analogy is a hired chef, who is given the principles and the dietary limits
   rather than a dictated recipe, because the chef can be trusted with them. The
   check is the agent's record on the task, as in
   [task-relevant maturity](task-relevant-maturity.md). Where the record is thin,
   control is the right default.
2. **Innovation, not error prevention, as the goal.** Hastings contrasts a
   safety-critical operation, where control is warranted, with a business that is
   mainly at risk from failing to try new things. For agents, a task whose mistakes
   cause serious or irreversible harm needs control, such as an
   [approval gate](../harness/human-approval-gates.md), while a task where a
   wrong attempt is cheap and recoverable can run on context.
3. **Loose coupling.** Context works when one agent's decision stays within its
   own work. If the choice ripples into other agents' output or into shared state,
   the decision needs the coordination that control provides. This is the same
   boundary as [single-threaded writes](../orchestration/single-threaded-writes.md),
   which gives one actor the right to write a given piece of state.
4. **High alignment.** Hastings's mantra is "highly aligned, loosely coupled." An
   agent that is free to decide but was not given the constraints the director
   holds, such as the dietary limit that was never told to the chef, will decide
   wrongly for reasons that are the director's fault. So the shared context has to
   be written down and kept current, as in
   [the instruction file as operating envelope](../instructions/instruction-file-as-operating-envelope.md).

## When the agent gets it wrong

Hastings's rule for a team member who does something foolish is to ask first
what context the leader failed to set. For an agent the same question comes
before any correction is written: if the agent made a poor choice, did the
instructions it was given contain the constraint it broke? If not, the fix is
more context, not a tighter rule. This sits with
[actionable corrective feedback](actionable-corrective-feedback.md), which
puts the correction into what the next run reads.

## What control costs

Hastings's list of control mechanisms that the company removed, such as approval
processes, committees and fixed targets, has a direct analogue in agent
governance. Each approval step adds delay and each rule adds text the agent must
keep in view. So control is a cost to be paid only where one of the four
conditions fails. The rest of the decision volume is handled by
[governance by exception](governance-by-exception.md), where the director
supervises the exceptions rather than each decision.

The conclusion of No Rules Rules makes the choice local to the type of work. The authors describe keeping stringent checks in a company that otherwise favours discretion, including areas where mistakes threaten safety, confidentiality or financial reporting. They contrast repeatable production with exploratory work where variation and rapid redirection may be worthwhile; they caution that removing rules without the appropriate conditions is not the same as creating effective freedom. In an agent system, preserve mandatory controls for consequential work while testing whether low-risk exploratory work benefits from a wider authorised range of choices. Revisit the choice as risk, task and observed capability change. This is an analogy from a management account, not evidence that fewer checks universally improve agents.
