---
type: concept
title: Anticorruption Layer for Agent Tools
description: >
  When an agent must work with an external or legacy system whose model
  differs from its own domain, a translation layer in code should present
  that system as operations in the agent's vocabulary, so foreign concepts
  never leak into the agent's context or reasoning.
sources:
  - title: "Domain-Driven Design: Tackling Complexity in the Heart of Software"
    resource: "Eric Evans, Part IV, ch. 14 (Anticorruption Layer, Conformist, Separate Ways, Open Host Service, Published Language)"
---

Evans's **anticorruption layer** is an isolating layer that gives a client
the other system's functionality in terms of the client's own domain model.
It talks to the other system through that system's existing interface and
translates in both directions. Its job is to translate concepts, not to
move bytes: the common mistake is to assume that data passing between
systems is primitive and unambiguous, when its meaning depends on how each
system associates it. A low-level interface also throws away the other
system's model, which is what explained and constrained the data, and
leaves the client to interpret raw values.

An agent's tools are such a boundary. A tool that exposes a raw vendor API
or legacy schema puts the foreign model straight into the agent's window:
its field names, its codes and its idea of what a record is. The agent then
has to do the translation in its head on every call, inconsistently, and
the foreign terms start to mix with the domain's own, producing the false
cognates described under [bounded context as agent
scope](../orchestration/bounded-context-as-agent-scope.md). Putting an
anticorruption layer between the tool and the external system moves that
translation into deterministic code, done once and tested, and lets the
tool surface speak the domain's language. This is the domain-modelling
reason behind [designing tools from the questions users
ask](question-driven-tool-design.md) rather than copying the platform's
API, and the same move as [normalising model labels onto a fixed
vocabulary](label-normalization-across-models.md), applied in the other
direction.

## Inside the layer

Evans builds the layer from three parts. A **facade** simplifies the other
system's interface to the features actually needed, written strictly in the
other system's model. An **adapter** implements each service the client
sees and knows how to make the equivalent request. A **translator**, a
stateless object, converts the conceptual objects and data. The public face
is usually a set of services, each with one coherent responsibility in the
client's model, which may not correspond one-to-one with the other system's
components. The layer is also the right place for features specific to the
boundary, and Evans names an audit trail of calls to the external system
and trace logic for debugging them: for an agent tool, that is where its
external calls get logged.

## When not to build one

The layer is expensive, and Evans's cautionary image is the Great Wall,
which protected a civilisation and bankrupted a dynasty. He gives two
alternatives:

- **Conformist.** If the upstream model is reasonably good and the interface
  is large, adopt the upstream model outright and skip translation. For an
  agent working mostly inside one well-designed external platform, letting
  it speak that platform's vocabulary can be cheaper than translating
  everything.
- **Separate ways.** If two capabilities do not call on each other, share
  no data and do not interact, they need no integration at all, even if
  they appear in the same use case. Giving the agent two independent tools
  is then better than building a bridge between them.

Where many consumers need the same system, Evans's **open host service**
publishes one clean protocol for all of them, ideally in a **published
language** that is documented well enough for independent consumers to
interpret it the same way. A [Model Context Protocol](model-context-protocol.md)
server written in domain terms plays this role for a fleet of agents.
