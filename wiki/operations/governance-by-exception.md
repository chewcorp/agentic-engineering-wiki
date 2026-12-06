---
type: concept
title: Governance by Exception
description: >
  A director of autonomous agents can stop reviewing each decision and instead design the contract the agent works within, stepping in only for cases the contract does not authorize, so supervision cost follows the rules and exceptions rather than the volume of decisions.
evidence: weak
sources:
  - title: "From Capabilities to Responsibilities: Designing contract-bound AI agents for high-stakes execution"
    resource: "Artur Huk, O'Reilly Radar, § Human-Over-The-Loop—autonomy at scale"
  - title: "From Capabilities to Responsibilities: Designing contract-bound AI agents for high-stakes execution"
    resource: "Artur Huk, O'Reilly Radar, § Human-in-the-Loop becomes an operational bottleneck (alert fatigue)"
  - title: "Management 3.0: Leading Agile Developers, Developing Agile Leaders"
    resource: "Jurgen Appelo, ch. 15 (Align Constraints: the three responsibilities of develop, protect and direct; a system self-organises only within a boundary)"
---

A human-in-the-loop design puts a person in front of every proposal. Its
supervision cost grows with the agent's volume, so it stops scaling once the
agent handles many decisions a day. Huk's alternative is to move the human
"from the execution loop to the design loop." The director becomes a policy
designer who writes and revises the contract that bounds what the agent may
decide alone, and the agent runs inside it. The director acts only on the
exceptions the contract routes back, which Huk calls governance by exception.

Huk's contract is a structured successor to the standing instruction file, which
already declares what an agent may reach and where its limits sit
([instruction file as operating envelope](../instructions/instruction-file-as-operating-envelope.md)).

The practice has three parts that a director has to get right:

- **Exceptions arrive with their context.** A person who is pulled in should see
  the state the agent acted on, the proposed action, and the reason it was
  escalated. Their options are targeted: override, modify or abort the proposal.
  They are not a bare approve-or-reject queue. The escalation triggers that
  send a case back are covered in [envelope-bounded autonomy](../harness/envelope-bounded-autonomy.md).
- **Repeated overrides mean the contract is wrong.** When the same legitimate
  edge case keeps needing a human's override, the right fix is a contract
  change, versioned and deployed like any other governance boundary, not a
  string of one-off overrides or a reworded prompt. This is the director's
  standing job of [training the agent through its instructions](training-is-the-directors-job.md),
  applied at the level of the rules.
- **The rate of exceptions is itself watched.** Governance by exception only
  works while exceptions stay rare. A rising rate is a signal that the agent is
  outside what the contract assumed, and it needs an explicit cap, covered in
  [escalation budget](escalation-budget.md).

Huk describes the failure that the practice is meant to avoid. When every
decision goes into a queue for approval, the reviewer's attention runs out. The
queue grows, the reviewer clicks through without reading the payload, and
approval becomes a way of managing the backlog. He calls this alert fatigue, and
says that governance under those conditions "degrades into manual throughput
management." His diagnosis is that the problem is the design of the queue rather
than the reviewer, and the remedy is fewer decisions routed to a person, not a
faster reviewer. The same argument is why an [escalation budget](escalation-budget.md)
caps how many exceptions reach a person at all.

This practice sits at one end of a range. Per-action approval gates, in
[human approval gates](../harness/human-approval-gates.md), keep the person in
the execution loop. [Autonomy levels](autonomy-levels.md) grade which functions
the agent performs without a person. Governance by exception is the way a
director runs an agent at the higher levels without reviewing its every
decision, and it depends on the contract being enforced by the runtime rather
than by the agent's own judgment, which is why a self-reported confidence should
not widen the contract ([confidence is not authority](confidence-is-not-authority.md)).

The practice also has costs, which the source states directly. Validation gates
and just-in-time checks add latency to each side-effecting decision. The
contract has to be authored, versioned, owned and reviewed, which is design
work that informal prompting avoids. Escalation thresholds and budgets need
tuning to the domain, and bad defaults do harm in both directions: they flood
the operators, or they hide the exceptions that matter. So the approach is
justified where an incorrect side effect is much more costly than the control,
and it is often more than a low-risk assistant needs. That is the same test
[autonomy levels](autonomy-levels.md) applies when it sets a target level by the
cost of failure.

The evidence is one practitioner design proposal, which describes an
architecture without reporting measured results. Treat the scaling argument as
a reasoned claim about the design, not an observed outcome.

## The director's three jobs

Appelo gives a director three responsibilities for a self-organising group, and
they describe the design work that governance by exception consists of. The first
is to **develop** the system: get the group going, which needs little more than a
boundary and a purpose, since any group with both will organise itself. The second
is to **protect** it, with basic controls over the people in it and the shared
resources it uses, so that it is treated fairly and cannot consume what others
need. The third is to **direct** it, by setting the boundaries and constraints
that shape what emerges. Appelo's argument is that a self-organising system can
organise only within a boundary, and that the way a manager draws the boundary
strongly influences what the system becomes. He puts it as "managers are
manipulators of the system, not the people". This is the wiki's application to
agents, not a claim the book makes about them.

On this reading, the contract in this note is the boundary, and the three jobs map
onto it. Developing a fleet is writing the first contract that lets units start.
Protecting it is the controls on shared pools and on what any unit may change, as
[shared resource commons](shared-resource-commons.md) describes. Directing it is
revising the contract as the work shows where the boundary is wrong, which is the
repeated-override signal described above. A director who finds that the fleet
behaves badly should first ask whether the boundary permits the behaviour, rather
than correcting each run by hand.
