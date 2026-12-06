---
type: concept
title: Bounded Context as Agent Scope
description: >
  Drawing each agent's or subagent's scope along a domain-driven-design
  bounded context, the boundary inside which one model and one vocabulary
  hold, keeps every term in its window meaning one thing and makes every
  crossing an explicit translation.
sources:
  - title: "Domain-Driven Design: Tackling Complexity in the Heart of Software"
    resource: "Eric Evans, Part IV, ch. 14 (Bounded Context, Context Map, Continuous Integration, Choosing a Model Context Strategy)"
  - title: "Learning Domain-Driven Design"
    resource: "Vlad Khononov, ch. 3 (Bounded Contexts)"
  - title: "Domain-Driven Design Distilled"
    resource: "Vaughn Vernon, ch. 2 (Strategic Design with Bounded Contexts and the Ubiquitous Language); ch. 3 (Strategic Design with Subdomains)"
  - title: "From Capabilities to Responsibilities: Designing contract-bound AI agents for high-stakes execution"
    resource: "Artur Huk, O'Reilly Radar, § The engineering pillars of an ROA (Pillar 1: Responsibility contract, second-order effect)"
---

Evans observes that a model only means something inside a context: the set
of conditions under which its terms have one definition. Large systems
always contain several models, and the failure is not having several but
not knowing where each applies. His remedy is the **bounded context**: an
explicit boundary, set by team, code base and data store, inside which one
model is kept strictly consistent and outside which other models, and other
dialects of the domain's language, apply. Anything that crosses the boundary
goes through a translation that can be named and tested.

For agent systems, the bounded context is the natural unit for scoping an
agent's work. When a job is [split across
subagents](multi-agent-architecture.md), cut along the boundaries where the
vocabulary changes rather than along arbitrary task sizes. Each subagent's
instructions, glossary and retrieved documents then come from one context,
so a word in its window has one meaning, and the hand-off between subagents
becomes the place where one model's terms are converted into the other's.
Evans's rule of one team per bounded context carries over as one owning
agent per context's state, which is the same discipline as [single-threaded
writes](single-threaded-writes.md).

A scope can also be enforced rather than suggested. In Huk's design the agent's
role is declared in its authority contract, and the context assembler supplies
only the signals that the role's dimensions cover, so the agent's working
context is narrowed deterministically before each call. Huk's argument is that
this is an architectural matter as well as a governance one: a context limited
to one domain is smaller and easier to reason over than an open-ended one. The
source gives no measurement of that effect, so the claim is a design argument
rather than a finding ([authority separate from objective](../operations/authority-separate-from-objective.md)).

## What goes wrong without a boundary

Evans's opening case is two teams that both built on an object called
Charge. One meant a charge billed to a customer, the other a charge paid to
a vendor; the second team reused and extended the first team's object, and
the bill-payment module later crashed on records it could not interpret. He
names the two symptoms that appear when models from different contexts mix:

- **Duplicate concepts.** Two elements represent the same thing and drift
  apart, because every change has to be made twice and never is.
- **False cognates.** One term is used for two different things, and each
  side assumes the other means what it means. These are the more harmful,
  because nothing looks wrong until behaviour does.

An agent is especially exposed to false cognates. It retrieves by word
match, so when its context mixes documents, schemas or tool outputs from
two contexts, same-named terms get conflated with no signal that they
differ. Evans's early warning, a confusion of language, is also the signal
to look for in an agent's transcripts: the agent using one term in two
senses, or two terms for one thing.

## Naming the contexts

Evans's **context map** names every bounded context, makes those names part
of the shared vocabulary, and describes each point of contact and how it is
translated. The map describes the system as it actually is, not as it should
be, and changes only after reality does. For agents the payoff is that
instructions can say which model applies: "in the Booking context, a
Shipment is…" rather than a bare term that the agent will resolve against
whatever it last read. The names belong in the [shared language
glossary](../instructions/shared-language-glossary.md).

## Sizing

Evans lists the forces on either side, and they map onto agent scoping.
Larger contexts give smoother flow between tasks, one coherent model instead
of two plus a mapping, and no translation that may prove lossy or
impossible. Smaller contexts cut coordination overhead, keep each unit
small enough to keep consistent, and let specialised sub-vocabularies
survive. For an agent, a larger scope means a heavier window and more terms
to keep straight, and a smaller one means more hand-offs, each needing its
own translation. He also warns against splitting a context merely because
its model feels too large to understand: fragmentation loses integration
that was worth having, so other ways of making the model tractable, such as
distilling it to its core, should come first.

## Purpose sets the boundary

Khononov sharpens the reasoning. A model is not a copy of the world but a
tool for one problem, and without a boundary it grows toward a copy of the
world. His example is a piece of cardboard cut to a refrigerator's width
and depth to check whether it fits through a kitchen door, with a tape
measure as a second model for height: two simple models, each bounded to
its question, beat one detailed 3D model. For an agent, the same rule
decides what to leave out of its window: material that belongs to another
context's problem is noise, however accurate.

His telemarketing case shows why prefixing is not a substitute for
boundaries. Marketing's "lead" is an event (contact details arrived); sales'
"lead" is a long-running process. One shared model is overbuilt for
marketing and too thin for sales. Renaming them "marketing lead" and "sales
lead" in one shared vocabulary adds cognitive load about which applies, and
no longer matches how people actually talk, so their requests will keep
saying "lead". Scoping each glossary to its context lets the word keep its
natural meaning inside each.

He adds three rules that carry straight into decomposing agent work:

- **Consistency of language marks only the widest boundary.** A context can
  be split further for other reasons, but should not be wider than the
  point where terms stop meaning one thing.
- **Do not split coherent functionality.** Use cases that operate on the
  same data and change together belong in one context; splitting them means
  every change hits both sides at once. For subagents, a split that forces
  two agents to edit the same state in lockstep is the wrong cut.
- **Ownership runs one way.** A context is owned by one team, but one team
  may own several contexts. One agent can serve several small contexts,
  provided its instructions say which applies when.

Vernon's insurance example makes the same point: underwriting, inspections
and claims each mean something different by "policy", so there are three
contexts, and inside each the concept is simply Policy, because the context
name supplies the scope.

## Challenge and unify

Vernon's tool for deciding what belongs in a context is a linguistic test
applied to every concept: does it belong to this context's language? His
Scrum tool had accreted tenants, permissions, support plans, payments,
forums and resource utilisation until the model was no longer about Scrum,
which he calls the road to a Big Ball of Mud: several languages tangled in
one unbounded model, with each added concept dragging in two or three more.
Applying the test sorts each concept into one of four outcomes: it is in
the context and stays; it is out of the context and moves to another (the
collaboration suite becomes its own context, integrated for the one
feature the core needs); it is in the context but out of scope for now
(calendar milestones, deferred); or the test reveals a missing concept that
the language needed all along (a team member who volunteers for a task).
The same test prunes an agent's standing context: each instruction, tool
and glossary entry either belongs to the job's language or belongs
somewhere the agent can reach only through a boundary.

He also separates **subdomains**, which are discovered from the business,
from bounded contexts, which are designed. Matching one context to each
subdomain is a reasonable default, not a requirement. Vernon treats the
one-to-one match as the goal, and where a supporting model has to live
inside the core context, he segregates it in its own module as an explicit
statement that it is not core. He uses subdomains for legacy code too: a
tangled monolith can be described as several imagined subdomains, each with
its own language, which is enough to reason about integrating with it, and
gives an agent working against such a system a way to say which part's
meaning applies.

Where an agent calls into a system that belongs to another context, the
translation at that boundary is an [anticorruption
layer](../harness/anticorruption-layer-for-agent-tools.md).
