---
type: concept
title: Escalation Budget
description: >
  Treat each agent's escalations to a human as a scarce resource: cap how often it may escalate, and suspend it from new work when the budget runs out, so a burst of exceptions cannot flood the people who review them.
evidence: weak
sources:
  - title: "From Capabilities to Responsibilities: Designing contract-bound AI agents for high-stakes execution"
    resource: "Artur Huk, O'Reilly Radar, § Human-Over-The-Loop—autonomy at scale (Escalation Budget)"
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 10 (\"I have some questions\": making a pause possible; consequences of penalising a call for a pause)"
---

Escalation sends a decision to a person, and a person's review time is the
limit on how many decisions can be escalated. An agent that escalates freely
can exhaust that time, and each escalation also costs the agent reasoning
turns. The remedy is to give escalation its own budget, separate from the
spend and turn caps that govern a session.

Huk's design rate-limits escalations per agent with a token bucket, for
example three escalations an hour. When the bucket is empty, the runtime moves
the agent to a suspended state, records the change, and blocks new decision
flows until an operator intervenes. The stated purpose is twofold: to stop an
"escalation DDoS" on the reviewers, and to contain the cost of reasoning that
keeps reaching for a human.

The budget differs from its neighbours in what it counts. A
[session budget circuit breaker](../harness/session-budget-circuit-breaker.md)
counts spend and reasoning turns within one session. An
[agent error budget](agent-error-budget.md) is a service-level allowance for
safety violations. An escalation budget counts how often the agent asks a
person for help, across sessions, so it protects the director's attention.
The same cap-on-repetition idea appears in
[supervision-tree escalation](../orchestration/supervision-tree-escalation.md),
where repeated restarts, rather than requests to a person, are what hit the
limit.

Exhausting the budget is informative. An agent that uses up its escalations in
an hour is either working outside its envelope or running under a contract
that does not fit the work, and both call for a change to the contract
([governance by exception](governance-by-exception.md)) rather than a larger
budget.

A budget can also teach the agent the wrong lesson. Marquet found that a crew
that was penalised for calling a pause stopped calling them, even when a problem
was building, so calling a pause became a cost to avoid. An agent that is close
to its allowance faces the same pressure and may hold back a real doubt to save
an escalation. The design should therefore keep the path for an urgent doubt
open outside the budget, so that a safety question is never traded against the
agent's remaining allowance, and should treat an agent that goes quiet near the
limit as a case to check, not as a success.

Two design consequences follow, and the source does not settle either.
Suspending the agent stops all its work, including work that a risk line
requires a person to review, so the design must say what happens to escalations
that arrive while the budget is spent. The number itself should be set from how
many reviews a person can actually complete, not from the agent's wishes. The
evidence is a single practitioner design proposal without measured results.
