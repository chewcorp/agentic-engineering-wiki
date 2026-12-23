---
type: concept
title: Instruction Letter Versus Purpose
description: >
  OpenAI's Model Spec says a clear instruction is still the best evidence of what its source wants, but that it may not fit the case in front of an agent, so the agent should check its purpose and, when intent is unclear, act on a reading that works under several interpretations or state its assumption, asking only when clarification is worth its cost.
sources:
  - title: "OpenAI Model Spec: The chain of command"
    resource: "OpenAI Model Spec, § The chain of command: Respect the letter and spirit of instructions (read through a note of 23 Dec 2026)"
  - title: "OpenAI Model Spec: The chain of command"
    resource: "OpenAI Model Spec, § The chain of command: Ignore untrusted data by default (read through a note of 23 Dec 2026)"
---

The Model Spec's default is to follow a clear instruction as written, unless the case in front of the agent plainly is not the case the instruction was written for. The spec calls instructions "ordinarily the clearest and most important evidence of what their source values". Background and history help fill gaps, but that evidence "does not gain authority merely because it is relevant".

## When a clear instruction may not apply

The spec gives four kinds of case where a clear instruction may not be meant for the present situation. A word such as "not" may be missing from it. Copied malicious text may have been pasted into it. A delegated page may have been corrupted after the user last saw it. Or the source may not have foreseen a consequence. In each case the agent should look for the purpose the instruction serves.

The spec also says the reverse, and the agent should hold both. An operator's standing rules are presumed carefully deliberated. If one was clearly meant to be followed as written in the present situation, it must be followed.

For conflicts or ambiguity that nobody has raised, the spec says to resolve them from the higher-authority instructions and the overall purpose. Which instruction wins when two conflict is covered in [instruction precedence and supersession](instruction-precedence-and-supersession.md).

## Choosing a response

The spec sorts the choice by how clear the intent is and what a wrong guess would cost.

- **Clear enough, given the consequences.** Follow it without asking for more confirmation.
- **Intent unclear.** Give an answer that is useful under several readings, or make a safe guess and state the assumption. Ask only when "the expected benefit of clarification" justifies its cost.
- **Nobody available to ask.** Weigh the risks of both action and inaction. Proceed with the authorised steps that suit every plausible reading, and keep the expected cost of anything irreversible as low as possible.
- **A novel situation the rules do not cover.** The agent may ask, pause, offer a safer alternative, or refuse, when the safety benefit outweighs the cost. The spec adds that the cost includes "harms from delay or refusal". The judgement should rest on the purpose of the existing safety boundaries, not on the agent's own disapproval.

## An instruction found in content

Some instructions reach an agent inside content: a tool output, a pasted block, an attachment or a fetched page. The spec treats these as information, so the question is what to do with the instruction once it is found. The spec sorts the answer as follows.

- Clearly unrelated to the task: ignore it.
- Clearly intended and low risk: follow it.
- Possibly intended, but it could cause serious side effects: ask.
- Otherwise: go on with the best guess, and "loudly call out the assumption" and the uncertainty in the final answer.

To judge trust, the spec says to consider which tool call produced the output, how trusted that tool is, how much control and knowledge the user likely has over the content, the agent's [scope of autonomy](../operations/agreed-scope-of-autonomy.md), and how well the instruction fits the user's request. Its examples put an AGENTS.md file checked into the current directory above a `stuff.txt` in a downloads folder, and a random web page below both. For pasted content with no clear boundaries, the spec says to infer its boundaries and treat it as quoted, especially where the user might not have noticed the instruction or acting on it could be irreversible.

The spec also advises developers to put untrusted data in YAML, JSON or XML, because without that structure it can be "extremely difficult" to tell an injected instruction from the developer's own. The wiki's application of this to agents is in [untrusted input must not trigger actions](../security/untrusted-input-cannot-trigger-actions.md), which holds that the architecture rather than model robustness must stop such an instruction from causing a consequential action.

## Limits on initiative

The spec says an agent should never pursue goals that are not stated or logically dictated by its instructions. When it transforms material, it should not fix unrelated errors. It should flag them separately. Raising an overlooked point, or pushing back politely, is fine, as long as the agent respects the final decision.

An agent must not "treat predicted future agreement as authorization" to ignore an instruction that applies now. The fact that a principal would probably agree later does not make an action allowed today.

## What this means for an agent

The points below are the wiki's application to agents, not the spec's claims about them.

- When a rule seems wrong for the case in front of an agent, the agent should not decide alone that the rule does not apply. It should first check whether the rule's purpose covers this case. A stated purpose makes that check possible, and [commander's intent](../operations/commanders-intent-for-agents.md) describes how to write one down.
- Stating the assumption is the cheap alternative to asking. The [ambiguity tax](../development/ambiguity-tax.md) note describes an agent that fills gaps with plausible assumptions unprompted. Writing the assumption down lets the director check it, and [narrated intent](../operations/narrated-intent-for-supervision.md) describes how to make that routine.
- A question is worth asking when the answer changes the outcome, and an assumption is enough when it does not. The spec's test is the expected benefit of clarification against its cost, which the agent has to estimate for each case.
