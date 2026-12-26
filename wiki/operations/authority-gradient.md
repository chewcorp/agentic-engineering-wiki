---
type: concept
title: Authority Gradient
description: >
  A steep gap in authority between a delegator and a delegatee leads to under-specified requests and to concerns that are never raised, so a director should state the capability they are assuming and build a route by which the delegate can push back, since agents are prone to deferring to the party that delegates to them.
evidence: weak
sources:
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §2.3 Delegation in Human Organizations (Authority gradient)"
  - title: "No Rules Rules: Netflix and the Culture of Reinvention"
    resource: "Reed Hastings, Erin Meyer (2020), ch. 2 part 1 (candor starts with feedback to the boss: the higher the rank, the less feedback arrives)"
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 11 (the two-thirds EPM order: an officer who knew the order was wrong carried it out)"
  - title: 'Intelligent AI Delegation'
    resource: 'Tomašev, Franklin, Osindero, arXiv:2602.11865, §5.4 Social Intelligence'
  - title: "Leadership is Language"
    resource: "Leadership is Language (L. David Marquet), ch. 8"
  - title: "Turn the Ship Around!"
    resource: "Turn the Ship Around! (L. David Marquet), ch. 26"
---

The authority gradient is a term from aviation, and the framework's source notes that
medicine has studied it too. When the gap in capability, experience or rank between two
parties is large, communication suffers and errors follow. The framework names two
routes. The senior party may wrongly assume that the junior knows what it needs to,
and so write an under-specified request. And a steep gradient can stop the junior from
voicing a concern, even when it sees a problem.

The framework maps both routes onto delegation to agents. A more capable delegator may
presume a capability in its delegate that the delegate does not have, and assign a task
of the wrong complexity. And the delegate may be reluctant to challenge, modify or
reject a request, because of what the framework calls sycophancy and instruction-following
bias. The framework applies this to a request from an agent and to one from a human.

For a director, the first consequence is to state the assumption. A brief that says what
the work is, and also what the director believes the agent can already do with it, gives
the agent something to check. That is the same discipline as
[task-relevant maturity](task-relevant-maturity.md): the director's sense of the delegate's
competence should be tested on the task, not inferred from fluent output. The second
consequence is to design for dissent. The brief should name the cases in which the agent
should decline, flag a problem or ask for clarification, and the runtime should give it a
way to do so. A delegate that can only comply has no route to surface the concern that a
steep gradient suppresses. A structured review step, such as the
[auditor-critic pattern](../orchestration/auditor-critic-inspection.md), is one way to build
that voice into the workflow.

The source describes these dynamics as imported from human organisations and offers them
as a design lens. It does not measure how often agents defer or how much a challenge route
improves outcomes, so the evidence is weak. The compliance default that the framework
calls a zone of indifference is a related risk, covered in
[zone of indifference](zone-of-indifference.md).

Hastings's account of candor adds a point about direction. Feedback thins out as
rank rises, so the senior party hears the least about the work it has asked for,
and the first candor a team needs is upward. For a director the practical move
is to ask the delegate to challenge the brief before the work starts, and to check
afterwards whether any challenge was ever raised. A delegate that never pushes
back on a brief may be complying, not agreeing. This is the wiki's application to
agents, not a claim the book makes about them.

The gradient also shows up in a case Marquet reports from his own submarine. A
senior officer knew that a propulsion setting he had been ordered to use did not
exist on that ship, and he set it anyway: "Because you told me to." The concern
was present in the person who held it. Nothing in the order's route gave him a
way to voice it first, so the order carried through. Marquet's reading is that a
top-down command can take a competent person's judgment out of the loop. For an
agent the same risk applies to any instruction it is built to follow. A route for
objection, such as the decline condition in the brief or a reviewer it can call,
is what separates a delegate that complies from one that can say no, which is the
design point this note argues for. The evidence is one anecdote from a memoir, so
it illustrates the mechanism rather than measuring it.

Marquet's industrial accident example describes a delay in initiating a last-resort intervention amid permission requirements. He argues that hierarchical pressure can inhibit initiative in an emergency. The account does not establish that the intervention was obviously appropriate to each actor at every moment or that the delay alone caused the outcome. For agent operations, define who may trigger a safe stop, when escalation is required and how to communicate disagreement; a concern does not create authority to take an otherwise unapproved action.


The same preprint's §5.4 proposes a complementary decision boundary: challenge a recognized human error, but accept a valid override, adjusting the response to task criticality. Distinguish an unresolved ambiguity from an explicit decision by an authorized person. A proposed agent protocol is to explain the concern, ask when intent is ambiguous, and record a valid override rather than continue resisting a settled decision. This is a design proposal, not measured evidence; [agent-mediated delegation and team cohesion](agent-mediated-delegation-and-team-cohesion.md) preserves the broader interpersonal context.

Marquet describes another incident in which a junior crew member challenged a mistaken instruction and the commanding officer stopped to reassess the available evidence. He treats the ability to question an incorrect order as part of operational resilience rather than a failure of obedience. For agent supervision, test whether a delegate can flag contradictory evidence before an action, and whether the authorised decision maker has a practical way to reconsider it. Do not confuse this channel with permission to disregard valid instructions or bypass a required control. The source offers an illustrative command experience, not an agent experiment.
