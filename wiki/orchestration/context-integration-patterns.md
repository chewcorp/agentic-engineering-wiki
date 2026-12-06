---
type: concept
title: Context Integration Patterns
description: >
  When two agent contexts with different vocabularies must exchange work, choose among a shared kernel, conformity, a translation layer, a published open-host interface, partnership or separate ways, according to who sets the contract and how tightly the two sides' changes are coupled.
evidence: weak
sources:
  - title: "Learning Domain-Driven Design"
    resource: "Vlad Khononov, ch. 4 (Integrating Bounded Contexts: partnership and shared kernel under cooperation; conformist, anticorruption layer and open-host service under customer-supplier; separate ways; the context map)"
---

Domain-driven design treats the boundary between two models as a contract. Khononov
sorts the ways two bounded contexts can integrate by how their teams collaborate
and who holds the power over the contract. Under cooperation, the two sides work
together: in a **partnership** they coordinate ad hoc, and in a **shared kernel**
they maintain one small model that both contexts depend on, so a change lands in
every context at once. Under customer-supplier, one side provides a service. In a
**conformist** relationship the consumer adopts the supplier's model as it is, which
is acceptable when the model is a standard or good enough. An **anticorruption
layer** is the consumer's translation of the supplier's model into its own, and it
is the choice when the consumer's domain is core, the supplier's model is messy or
its contract changes often. In an **open-host service** the supplier publishes its
own protocol for consumers and translates internally, so consumers can migrate
between published versions. The last choice is **separate ways**: each side
duplicates the functionality, which is cheaper than coordinating a generic piece
that is easy to rebuild. Khononov says never to separate core subdomains. This is
the wiki's application to agent contexts, not a claim the book makes about them.

## The patterns for agent contexts

- **Conformist**: an agent uses a tool's own schema and vocabulary as they are.
  This suits a commodity tool whose model the agent can live with, and the agent's
  context then carries the tool's words.
- **Anticorruption layer**: a wrapper presents a tool or legacy system to the
  agent as operations in the agent's vocabulary, so foreign terms never reach its
  reasoning. This is the pattern in
  [anticorruption layer for agent tools](../harness/anticorruption-layer-for-agent-tools.md).
  Use it when the agent's domain is core or the tool's model is unstable.
- **Open-host service**: a provider exposes one stable, versioned interface to
  many agents and keeps its internal model free to change. A tool server with a
  published schema is an example, and consumers move between versions at their own
  pace. This is the interface side of [model context protocol](../harness/model-context-protocol.md)
  style integration.
- **Shared kernel**: a glossary, policy file or instruction block that several
  agents load. Any change to it reaches every agent that uses it, so it should be
  kept small, limited to what crosses the boundary, and tested against each consumer
  on every change. The [shared language glossary](../instructions/shared-language-glossary.md)
  is the common case.
- **Partnership**: two agents or units agree a contract and keep it in step through
  frequent, small exchanges, with their changes integrated often.
- **Separate ways**: each agent carries its own copy of a small generic helper. This
  is the choice when coordinating the shared copy costs more than the duplication.

## Choosing

Three questions decide between them. Who can dictate the contract: the provider,
the consumer, or neither? Is the piece core to what the agent is for, which rules
out separate ways and makes a translation layer worth its cost? And how often does
the shared part change? A shared kernel costs the most on a volatile part, since
every change must be tested against every consumer. The context map of an agent
system is the list of these choices. A pattern of many consumers each building a
translation layer over the same provider is a signal that the provider should
publish an open-host interface instead.

The [bounded context as agent scope](bounded-context-as-agent-scope.md) note covers
why each agent's context should have one vocabulary. This note covers what happens
at the seam where two of them meet.
