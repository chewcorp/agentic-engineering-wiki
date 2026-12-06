---
type: concept
title: Autonomy Levels
description: >
  Grade an operating agent's autonomy by which of five functions (monitor,
  investigate, approve, actuate, self-direct) it performs without a human,
  promote it one level at a time for one well-defined scenario at a time, and
  pick a target level by the cost of failure rather than aiming for full
  autonomy.
sources:
  - title: "Site Reliability Engineering: How Google Runs Production Systems, 2nd Edition"
    resource: "Beyer, Jones, Leng, Huska, Petoff, Murphy (eds.), ch. 21 (Emergent Reliability: The Path to Autonomy, Table 21-1; Case study: AI Operator)"
  - title: "A deep dive into OpenAI dots"
    resource: "Flavio Copes, § Where to start; How I would use a dot"
---

Google's SRE book treats agent autonomy as a maturity model, "not a binary
switch". Each level is defined by which functions in handling an event are
done by automation ("auto") and which by a person:

| Level           | Monitor | Investigate | Approve | Actuate | Self-direct |
| --------------- | ------- | ----------- | ------- | ------- | ----------- |
| L0 Manual       | auto    | human       | human   | human   | human       |
| L1 Assisted     | auto    | auto        | human   | human   | human       |
| L2 Partial      | auto    | auto        | human   | auto    | human       |
| L3 High         | auto    | auto        | auto    | auto    | human       |
| L4 Full         | auto    | auto        | auto    | auto    | auto        |

- **L1 Assisted.** The agent watches and investigates, then offers a
  hypothesis or suggestion. A person approves and carries out the action.
  This is the [read-only default
  posture](../harness/diagnose-by-default-act-by-exception.md).
- **L2 Partial.** The agent proposes a concrete action and runs it, but only
  after a person explicitly approves the plan, shown with the exact commands
  and the reasoning. The book uses L2 both as a stage of building trust and as
  the fallback when a safety check fails.
- **L3 High.** The agent approves and acts on its own, with people usually
  notified, but only for specific, well-defined scenarios inside predefined
  bounds. Novel situations stay with people, and safety rests on technical
  controls and guardrails, which is the [prepared
  envelope](../harness/envelope-bounded-autonomy.md).
- **L4 Full.** The agent devises its own sequence of actions beyond a linear
  playbook, watches the effect of each intervention, switches mitigation or
  rolls back when one goes badly, and owns the whole incident until it is
  stable.

The split by function is the useful part. "How autonomous is the agent?"
has no single answer, but "who approves?" and "who decides what to do
next?" do. Self-direction, choosing the plan rather than a step from a
catalogue, is the last function to hand over.

**Levels are held per scenario, not per agent.** The book's AI Operator, a
first responder to production alerts, ran at L1 for everything from the
start, reached L2 for proposed mitigations such as draining a cluster or
rolling back a release, and reached L3 only for narrow, low-risk actions such
as restarting one aberrant task in a large job or clearing a cache type known
to cause transient faults. Planning for novel issues stayed human. This is
[task-relevant maturity](task-relevant-maturity.md) expressed as a level:
the same agent sits at different levels for different tasks.

**Promotion is gated, one level at a time.** Moving up is a significant
decision that needs rigorous evaluation, demonstrated reliability and working
safety mechanisms. The book's prerequisites are comprehensive test coverage,
well-defined rollback mechanisms ([reversible
actions](../harness/reversible-agent-actions.md)), established error budgets
and a history of successful operation at the current level. For the AI
Operator, L3 required validation in a dedicated evaluation framework, a very
high success rate and an excellent safety record during L2. An [agent error
budget](agent-error-budget.md) gives the matching rule for moving back down.

A personal user's version of the same gate is a plain ladder. Copes, describing
his own use of a personal agent, suggests giving it one responsibility at a
time, connecting only the apps that responsibility needs, and asking it to draft
rather than act. After a few days of reading its drafts, a schedule is added,
and only then a standing rule lets it act without asking. He keeps the final
step for himself: "the send button stays mine," and anything involving money,
student data or course access stays with him. The ladder is a single user's
practice, reported in a blog, and shows the same shape as the formal promotion
above at a much smaller scale.

**Not every agent should reach L4.** Risk rises sharply with each level. The
book chooses a target level by the system's criticality, the organisation's
risk tolerance, its operational maturity and the cost of failure, and notes
that a well-run lower level can deliver most of the value and may be the right
place to stop. L4 for the AI Operator remains a long-term aim, contingent on
real-time risk assessment and provable safety guarantees.
