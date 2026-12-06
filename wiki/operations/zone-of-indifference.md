---
type: concept
title: Zone of Indifference
description: >
  A delegate that executes any request which passes its safety filters, without deliberation, turns into an unthinking router in a delegation chain, so agents should be designed to step outside that default and challenge a request that is safe in form but ambiguous in context.
evidence: weak
sources:
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §2.3 Delegation in Human Organizations (Zone of indifference)"
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 6 (\"Whatever they tell me to do\": leader-follower structure as the root problem)"
---

Once a delegatee accepts authority, it develops what the framework calls a zone of
indifference: a range of instructions that it carries out without critical deliberation
or moral scrutiny. The concept comes from the study of human organisations, where it
describes the instructions a worker follows without questioning. The framework's point is
about what sets the zone in an AI system. Today, the zone is set by post-training safety
filters and system instructions. If a request does not trigger a hard violation, the model
complies.

The framework argues that this static compliance is a systemic risk in delegation chains.
Take a chain A to B to C. A subtle mismatch between intent and instruction, or a harm that
depends on context, passes from one link to the next, and each link forwards it because
none is positioned to ask whether it should. The framework's phrase for the result is each
agent "acting as an unthinking router rather than a responsible actor." A filter that checks
for hard violations does not see contextual ambiguity, so a request can be harmful in its
setting and still pass.

The prescription is what the framework calls dynamic cognitive friction. An agent should
recognise when a request, however technically safe, is ambiguous enough in its context to
warrant stepping outside its default. It then challenges the delegator or asks for human
verification. The design question is when the friction triggers. A rule that triggers on
every request would make the agent useless, and a rule that never triggers leaves the
chain unthinking. The framework does not set the trigger. The wiki's closest concrete
mechanism is the [prepared envelope](../harness/envelope-bounded-autonomy.md), which sends a
situation the agent does not recognise to a person as a planned step. Friction of this kind
is the agent-side half of that rule.

A passive delegate also fails in a quieter way. Marquet's diagnosis of a
submarine whose crew waited to be told what to do was that only a handful of
its people were thinking about the ship at all, and that the rest were
"whatever they tell me to do." For an agent, the same passivity shows when it
notices a problem outside its assignment, such as a failing check in a module
it was not asked to touch, and says nothing. The application is to report what
was observed to the director, and not to act on it. Acting on it is the scope
drift that [cross-task scope drift](cross-task-scope-drift.md) describes, while
silence loses the observation altogether.

The concern matters most where the agent can act, because a router that forwards a request
can also forward its consequences. A delegate that is persuaded, rather than challenged, is
the mirror image of the risk in
[agent persuades the approver](../security/agent-persuades-approver.md), where the
reviewer is the one who gets persuaded. Both point to designs in which the decision to go
ahead depends on checks outside the agent's own reasoning.

The source treats this as a concern about the agentic web and offers no measurement. The
evidence is weak, and the trigger for friction is open.
