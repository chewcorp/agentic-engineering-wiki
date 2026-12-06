---
type: concept
title: Interaction Modes Between Agent Units
description: >
  For each pair of agent units, choose on purpose whether they collaborate closely, consume each other's output as a service, or help one another, and keep close collaboration to one partner at a time.
evidence: weak
sources:
  - title: "Team Topologies, Second Edition"
    resource: "Matthew Skelton, Manuel Pais, ch. 7 (Team Interaction Modes: collaboration, X-as-a-Service and facilitating; the constraints on how many teams a team may use each mode with)"
---

The Team Topologies authors argue that the design of a team's boundaries is
incomplete until each relationship between two teams is chosen. The recurring
decision is whether two teams work together closely or treat the other's output
as a service. They name three modes. In **collaboration**, two teams work closely
for a period to discover a new approach, sharing responsibility and blurring
their boundary. In **X-as-a-Service**, one team consumes what the other provides
through a clear interface, with minimal joint work, so the provider optimises for
being easy to consume. In **facilitating**, one team helps another clear an
impediment and does not build the main product itself. The authors' constraints
are about how many partners a team can hold in each mode at once: one partner at
a time for collaboration, many for X-as-a-Service, and only a few for facilitating.
This is the wiki's application to agents, not a claim the book makes about them.

## The three modes for agent units

- **Collaboration** is two agents sharing one problem, such as a planner and an
  implementer working through a design together over several rounds. Both answer
  for the joint result. Keep it to one partner at a time, since two agents
  co-working on one problem already share all their context, and a third would
  multiply the coordination traffic.
- **X-as-a-Service** is an agent or unit that calls another through a stable
  contract and does not read its internals. Many consumers can use one provider.
  This is the pattern a versioned tool or an agent with a published interface
  fits, as [context integration patterns](../orchestration/context-integration-patterns.md)
  describes for the open-host case.
- **Facilitating** is a reviewer or coaching agent that checks the process and
  tooling of other units and improves their inputs, without producing their
  output. Several units can use it, but it has limited capacity, so it should
  not be the default route for every pair. The [auditor-critic pattern](../orchestration/auditor-critic-inspection.md)
  is one form of it.

## Reading the edges

A director can draw the units as a graph and label each edge with its mode. Two
checks on that graph matter. First, a collaboration that continues for a long time
is a sign that the boundary is in the wrong place, or that the two units need
different skills. Collaboration is for discovering a boundary, and ongoing
collaboration is a reason to redraw it. Second, awkwardness is a diagnostic. If a
consuming unit spends much of its run asking the provider how its interface works,
the interface is poorly specified or the provider has not made it usable. The
source treats both as signals to act on rather than problems to live with.

The source also reports, as a cited finding, that groups which interacted only
intermittently produced solutions of about the same quality as constantly
interacting groups, while keeping more variety. That supports keeping the
collaboration edges few. It is a human-group finding cited by the authors, and
it is not measured on agents.

Where the boundary should fall in the first place is the question the
[bounded context as agent scope](../orchestration/bounded-context-as-agent-scope.md) note
answers: along the seams where the vocabulary changes.

## What changes for agents

The source's cost is human cognitive load: the extra context a person must hold
when two teams share a boundary. For agents the matching cost is context and
message volume. A collaboration edge puts both agents' context into each other's
window, and each message between units is paid for in tokens. The
[multi-agent token inflation](../orchestration/multi-agent-token-inflation.md)
pattern is the cost of the same choice seen from the budget. So the test is the
same in both cases: a close collaboration should earn its extra context, and an
X-as-a-Service edge should be cheap enough that consumers do not need to read the
provider's internals.
