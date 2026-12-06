---
type: concept
title: Authority Separate from Objective
description: >
  Keep what an agent may do (a versioned authority contract that bounds its actions) apart from what it should optimise for inside that authority (a fixed mission), so that two agents can share one authority envelope while pursuing different aims, and neither can change its aim or its limits in the middle of a run.
evidence: weak
sources:
  - title: "From Capabilities to Responsibilities: Designing contract-bound AI agents for high-stakes execution"
    resource: "Artur Huk, O'Reilly Radar, § The engineering pillars of an ROA (Pillar 1: Responsibility contract; Pillar 2: Mission)"
---

A delegation has two parts that are easy to blur. One is the authority the
agent holds: which decisions it may make and where it must stop. The other is
the objective it is working toward. Huk's contract-bound design keeps them in
separate artifacts. The contract defines the admissible action space, and the
mission defines the ranking inside that space. In his phrasing, "Contract
answers *may*; Mission answers *should*." Two agents with the same authority
can therefore pursue different outcomes, such as minimising delivery penalties
against minimising cost, without either gaining authority the other lacks.

The contract is versioned, machine-readable and deployed from outside the agent.
The agent does not register itself, and it cannot read or edit its own contract.
That is the same posture as
[immutable agent guardrails](../security/immutable-agent-guardrails.md), and
the contract is the concrete form of
[the instruction file as operating envelope](../instructions/instruction-file-as-operating-envelope.md)
once the boundaries it states are enforced in code. The mission can change only
through a deliberate update to the contract, never by prompt tuning, user
feedback or negotiation at runtime. Huk's stated reason is that a mission which
drifts with each conversation makes the agent "a session" rather than a durable
production actor.

Huk makes the mission two artifacts. A human-readable statement guides the
agent's reasoning. A machine-verifiable fingerprint of that statement is computed
at deployment and checked on every proposal. A proposal whose fingerprint does not
match the registered one is rejected without the runtime interpreting the
mission text. The source frames the hash as one implementation and the
requirement as "deterministic integrity at the boundary". The agent's own account
of its objective is therefore never the thing being checked.

For a director this separates two decisions that are often made together. The
authority decision says what the agent may hand off and where it escalates, and
it belongs in the [autonomy](autonomy-levels.md) and [envelope](../harness/envelope-bounded-autonomy.md)
choices. The objective decision says what it should aim for, and it belongs in
[objectives and key results](objectives-and-key-results.md). Changing either should
go through the same review, and changing the objective mid-run should be treated
as a change of agent, not a tweak. The finish line for a single run is a
different matter, covered by [pinned goals with acceptance checks](../harness/pinned-goal-acceptance-checks.md).

The evidence is one practitioner design proposal. It describes the separation
without measuring whether it reduces misdirected work.
