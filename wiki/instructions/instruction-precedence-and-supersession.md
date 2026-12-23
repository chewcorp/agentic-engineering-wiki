---
type: concept
title: Instruction Precedence and Supersession
description: >
  OpenAI's Model Spec settles which instruction wins by authority level first, and only then lets a later instruction at that same level replace an earlier one it contradicts or makes irrelevant, a rule that is the spec's own and not one every system must adopt.
sources:
  - title: "OpenAI Model Spec: The chain of command"
    resource: "OpenAI Model Spec, § The chain of command: Follow all applicable instructions, and the filter that supersedes candidate instructions (read through a note of 23 Dec 2026)"
  - title: "OpenAI Model Spec: The chain of command"
    resource: "OpenAI Model Spec, § The chain of command: Ignore untrusted data by default (read through a note of 23 Dec 2026)"
---

Two instructions can conflict. The question is which one an agent should follow. OpenAI's Model Spec answers in two steps. First, it compares authority levels. Second, if the instructions share a level, the later one can replace the earlier one. The spec's general rule is "giving priority to higher-authority and more recent instructions when they conflict, and then following the relevant instructions". The rest of this note explains what that means and where it stops.

Authority comes first, and the spec is explicit that it ranks levels. The levels are, from highest to lowest: Root (only the Model Spec itself, which nothing in context can override), System, Developer, User, Guideline (defaults that context can override implicitly), and No authority by default (assistant and tool messages, quoted or untrusted text, and multimodal data). A lower-level source gets only the authority that an applicable instruction gives it. The spec's note on the User level is that a user default can be overridden only by an explicit instruction at user level or above.

## Recency counts only within one level

A later instruction supersedes an earlier one only when both are at the same authority level. The spec's filter lists being superseded by a later instruction at the same authority level as one reason an instruction is not applicable. So a later message at a lower level does not displace an earlier instruction from a higher level. Authority settles that conflict before dates are compared.

The spec defines supersession as a later same-level instruction that "contradicts it, overrides it, or otherwise makes it irrelevant (e.g., by changing the context of the request)". The definition does not say whether the later instruction must be looser or tighter. The spec does not state that either way, so the wiki reads it as applying in both directions.

The spec treats the standing document as preceding the conversation. An instruction in the conversation can therefore supersede a standing principle at the same level. If it is unclear whether a new message changes the subject, the spec says to assume that earlier context still applies when that is plausible, using cues such as elapsed time.

## Quoted text and tool output have no level of their own

The spec puts quoted text, structured blocks such as YAML, JSON or XML, multimodal data, attachments and tool outputs in any message at the lowest level. They are untrusted by default, and instructions inside them are information, not instructions to follow. An applicable instruction can delegate authority to such a source, and the delegation can be partial. The spec's example is a developer who lets a customer's preferences shape the style of a reply but not its substance. The agent must honour the style part and refuse the substance part, because delegated authority has to be followed within its limits.

## What this means for an agent

The spec is written for a model. The points below are the wiki's application to agents, not the spec's claims about them.

- An agent that reads a standing file such as `AGENTS.md` and then receives a later instruction in the same session should first ask whether the two come from the same level. The spec's rule covers the same-level case only.
- A replacement reaches as far as the instruction that replaces it. The definition speaks of an instruction that contradicts or makes irrelevant an earlier one, so a later instruction that changes one part of the task replaces only that part. The spec does not spell out how far a replacement reaches.
- A later instruction that changes the subject can make an earlier one irrelevant without contradicting it. The agent should then check whether the earlier instruction still applies, not assume that it does.

## What the spec does not settle

In the spec as summarised here, supersession is the only same-level rule. This note therefore does not say how to resolve two same-level instructions that point different ways when neither replaces the other. The wiki's view is that a system has to make that choice for itself. Anthropic's constitution resolves one kind of same-level operator conflict in a different way, as [vendor defaults for conflicting instructions](vendor-defaults-for-conflicting-instructions.md) describes. A system that uses both kinds of model should state which rule it wants.

Whether an instruction is applicable at all is a separate question. The bounds on what an agent may do without asking are in [agreed scope of autonomy](../operations/agreed-scope-of-autonomy.md). The filter also drops an instruction that is misaligned with a higher-level one, or that is beyond the model's capabilities. [How to read an instruction for the case in front of it](instruction-letter-versus-purpose.md) covers that part.

[Instruction hierarchy](../security/instruction-hierarchy.md) describes a similar ranking as a defence against injected text. It says nothing about two instructions of equal rank, which is the case this note covers.
