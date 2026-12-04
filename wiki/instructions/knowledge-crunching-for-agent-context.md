---
type: concept
title: Knowledge Crunching for Agent Context
description: >
  The domain knowledge an agent reads should be a selective model crunched out
  of expert knowledge by walking concrete scenarios and testing them against
  running code, not a transcript of what the experts know.
sources:
  - title: "Domain-Driven Design: Tackling Complexity in the Heart of Software"
    resource: "Eric Evans, Part I and ch. 1 (Crunching Knowledge; Ingredients of Effective Modeling; Knowledge-Rich Design; Deep Models)"
---

Evans calls effective domain modellers knowledge crunchers. They take a
torrent of information from experts, documents, legacy systems and
conversation, and try one organising idea after another until a small set of
concepts accounts for the detail. The result is a model: knowledge made
selectively simpler and deliberately structured, aimed at the problem in hand.
It is not the contents of an expert's head, and it is not the most realistic
picture possible.

The domain context an agent receives in its standing instructions, glossary
or skills is such a model, whether anyone crunched it or not. Pasting an
expert's raw explanation or a requirements document into context hands the
agent the torrent and leaves the crunching to the model, on every call.
Evans's method shows how to do the crunching once, up front:

- **Walk scenarios, don't collect nouns.** Evans had the experts walk each
  new feature as an interaction between model objects. Where the model could
  not carry a scenario, they invented or changed a concept. Corrections from
  the experts during the walk were the learning, and so were terminology
  collisions between experts. Scenarios also test agent context: if a
  realistic task cannot be explained in the context's terms, the context is
  missing a concept.
- **Keep only what the current work needs.** For the first feature of his
  circuit-board tool, Evans and the experts dropped net topology from the
  model because the feature did not use it, and planned to bring it back
  when one did. Hundreds of true facts the engineers knew stayed out. When an
  unneeded concept was tied to a needed one, they looked for a model that
  separated the two so the unneeded one could go. That is the same
  discipline that keeps context inside the [smart
  zone](../context/smart-zone.md): a fact that bears on no current task
  costs attention and adds nothing.
- **Make hidden rules explicit and named.** In Evans's booking example, a
  10% overbooking allowance sat as an unexplained multiplier inside a
  booking method. Neither an expert nor a newcomer could connect it to the
  requirement. Extracting it as a named overbooking policy made the rule
  visible to everyone. Business rules are where crunching gets hard,
  because experts reconcile contradictions and fill gaps with common sense
  without noticing. An agent cannot do that silently either, so the rules it
  must follow have to be stated, reconciled or ruled out of scope in its
  context. They should be stated as business rules, in the
  [shared language](shared-language-glossary.md), not as implementation
  detail.
- **Close the loop through running code.** Evans built a crude prototype
  within days, driven by tests, with no interface or persistence, so the
  experts could see the model's meaning in working behaviour and judge their
  ideas against it. For an agent, the equivalent check is running it on real
  tasks with the crunched context and treating where it goes wrong as
  evidence of a missing or wrong concept.
- **Crunch with the experts, not for them.** Evans contrasts two failures. In
  one, analysts digest expert input and pass it on without feedback from the
  build, so knowledge flows one way and does not accumulate. In the other,
  developers build feature after feature without abstracting, so they learn
  what the software should do but not the principles behind it. Interviewing
  the expert in rounds, as in [grilling the design
  tree](../development/grilling-the-design-tree.md), is the agent-era form
  of the joint session.

Expect the model to change. Evans's probe simulation, the feature that drove
the first model, was later dropped, and the shipping system's real model only
emerged after months: the business was a chain of transfers of
responsibility between parties, not the movement of containers. The early
work still mattered because it started the shared language and the feedback
loop. Agent context crunched early should be revised in the same way, not
treated as finished. Evans also warns that knowledge leaks out of a project
when people leave or work is outsourced, because code and documents rarely
hold it in usable form; a crunched model written where agents and people both
read it is one way to keep it, and its loss is the failure described in
[tacit knowledge erosion](../development/tacit-knowledge-erosion-under-ai-assisted-work.md).
