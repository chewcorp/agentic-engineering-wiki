---
type: concept
title: Responsibility, Not Capability
description: >
  Define an agent by the bounded responsibility it holds, such as what it may decide, up to what amount and under which limits, rather than by the capabilities its tools make possible, because the gap between the two statements is the gap between a demo and a production deployment.
evidence: weak
sources:
  - title: "From Capabilities to Responsibilities: Designing contract-bound AI agents for high-stakes execution"
    resource: "Artur Huk, O'Reilly Radar, § From capabilities to responsibilities; Actor-model lineage; Definition of the Responsibility-Oriented Agent"
---

The usual way to describe an agent is by what it can do: which tools it has, which
systems it can reach, which actions it can take. Huk argues that for systems that
change the outside world this is "the wrong frame entirely". A capability statement
says what is possible. It does not say what the agent is authorised to do, how far,
or with what limits. Huk's remedy is to state a responsibility, which bounds the
authority of the role independently of any one task.

His examples show the difference. "Can execute equity trades" becomes "authorised
to execute up to $50,000 per order, in highly liquid equities only, with a maximum
daily drawdown of 2%." "Can reschedule patient appointments" becomes "authorised to
re-book non-critical outpatient visits within a 14-day window, strictly avoiding
specialist double-booking." The responsibility statement names the bounds that a
capability statement leaves out. Huk's point is that those bounds are the part a
production system needs, and that a demo can get by without them.

Organisations already draw this line. A role is stable and assigned, and like
role-based access control it defines what a person may do regardless of the task in
front of them. Huk notes that "we cannot dictate how a person thinks, but we can
strictly bound what they are permitted to do." Software, he argues, has lost that
distinction, and relies on the hope that better models or tighter prompts will hold
the line. A prompt that says "be careful with position sizing" is not a control,
and the bounds have to be enforced where the action happens, as
[contract authority](authority-separate-from-objective.md) and
[prompts-are-suggestions](../security/immutable-agent-guardrails.md) put it.

The lineage Huk draws on is the actor model from distributed systems. An actor keeps
its own state, shares none with others, communicates only by messages, and behaves
within the set of messages it accepts, not an open-ended set of capabilities. A
responsibility statement plays the part of that accepted-message set. Huk's
responsibility-oriented agent is narrower still. It is a decision actor that
reasons over context and emits a structured proposal, and the only step attributed
to it that changes state is the proposal itself. Authority for the change stays
with the enforcement layer, as in [the LLM proposes, code applies](../harness/llm-proposes-code-applies.md).

For a director this is the first design decision. Writing the responsibility
down before the agent is connected to anything gives the bounds, the escalation
points and the owner that the rest of the delegation depends on. The statement is
then what a [responsibility brief](responsibility-brief.md) puts into practice for a
standing job, and what [autonomy levels](autonomy-levels.md) grade. A responsibility
without bounds is a capability under another name.

The source is a practitioner design argument, with worked examples rather than
measurements. Its examples are illustrations, and the wording of the bounds is the
author's own.
