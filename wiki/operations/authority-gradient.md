---
type: concept
title: Authority Gradient
description: >
  A steep gap in authority between a delegator and a delegatee leads to under-specified requests and to concerns that are never raised, so a director should state the capability they are assuming and build a route by which the delegate can push back, since agents are prone to deferring to the party that delegates to them.
evidence: weak
sources:
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §2.3 Delegation in Human Organizations (Authority gradient)"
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
