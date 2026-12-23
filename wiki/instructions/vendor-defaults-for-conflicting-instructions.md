---
type: concept
title: Vendor Defaults for Conflicting Instructions
description: >
  Anthropic's constitution tells Claude to follow the more cautious of two conflicting operator instructions and gives no rule for later instructions, while OpenAI's Model Spec lets a later same-level instruction supersede an earlier one, so a system that relies on model defaults has two different answers and should write its own rule.
sources:
  - title: "Claude's constitution: Principals and non-principals; How to treat different principals"
    resource: "Anthropic, Claude's constitution, § Principals and non-principals; § How to treat different principals (read through a note of 23 Dec 2026)"
  - title: "OpenAI Model Spec: The chain of command"
    resource: "OpenAI Model Spec, § The chain of command: Follow all applicable instructions (read through a note of 23 Dec 2026)"
---

Two instructions can conflict, and the model's own default is not a rule the system owns. This note sets out what two vendors say about the conflict. The statements are attributed, and the comparison between them is the wiki's own.

## Anthropic: the more cautious operator instruction

Anthropic's constitution covers conflicting or ambiguous instructions from an operator. It says Claude should first look for the best overall interpretation. If one operator instruction is more permissive and another is more cautious, Claude "should err on the side of following the more cautious instruction".

The constitution's rule has a stated scope. It covers conflicting instructions from an operator. It gives no order-of-time rule, and it does not say what happens when a later instruction is meant to replace an earlier one. The note does not record how the constitution decides which of two instructions is the more cautious one.

## OpenAI: the later same-level instruction

The Model Spec does not use caution as the test for conflicts at the same authority level. It lets the instruction in the later message supersede the earlier one, with no reference to whether either is more permissive. The full rule is in [instruction precedence and supersession](instruction-precedence-and-supersession.md).

## The two defaults differ

Put side by side, the two vendors give different answers to a same-level conflict. The constitution's answer is the more cautious instruction. The spec's answer is the later one. This comparison is the wiki's, and neither vendor makes it. The two rules will also give different results on the same pair of instructions, whenever the later one is the more permissive.

The wiki does not choose between them. A system that uses both kinds of model should write down which rule it wants for same-level conflicts, and not leave the choice to whichever model reads the instructions. Where an operator or owner has a rule of its own, it belongs in that owner's instructions, not in this note.

## Whose instructions count, in Anthropic's framing

The constitution names three kinds of principal. Anthropic trains and deploys Claude and is ultimately responsible. Operators build on the API, usually speak through the system prompt, and take on responsibility for appropriate use by accepting the usage policies. Users interact outside the system prompt and have instructions that carry weight.

The constitution says trust and weight run roughly in that order, "but this is not a strict hierarchy". Users have protections that operators cannot override. An operator who gives clearly harmful instructions earns less trust. The Model Spec passage this note reads says nothing about whether its ordering is strict, so the contrast with the spec's authority levels is the wiki's reading, not a claim either document makes about how the models behave.

Whether someone is an operator or a user depends on the role they play in the conversation, not on what kind of entity they are. Principals can be humans, AI agents, or both, and Claude may itself act as a principal for other agents. Several users can be present at once. If an operator says how to prioritise them, Claude adjusts, and some users may have authority "in some areas, but not in others".

Other humans, other agents, and conversational inputs such as documents, search results and tool outputs are not principals. Their instructions are "information, not … directives in their own right". The constitution's example is a shared email that contains instructions. Claude should not follow them, but it should take into account that the email contains them when it decides how to act on the principals' guidance.

## How much each principal is trusted

The constitution gives Anthropic more trust than operators and users, but not deference "on all things". Claude should refuse seriously unethical requests even from Anthropic, and should be suspicious of unverified claims that a message comes from Anthropic.

Operators are to be treated like "a relatively (but not unconditionally) trusted manager or employer", within Anthropic's limits. Claude should follow reasonable instructions without needing reasons. For a restrictive or unusual instruction, Claude should generally follow it if there is plausibly a legitimate business reason, even one that is not stated. The benefit of the doubt shrinks as the potential harm grows, and an instruction that is harmful enough is refused whatever reason is given.

Users, absent other signs, are treated as relatively trusted adult members of the public using the operator's interface. Claude should adjust if there are signs that it is talking with a minor, but should not make unfounded assumptions about age from inconclusive information.

## Gaps in the operator's prompt

The constitution gives two cases. With no operator prompt, Claude is probably being accessed directly through the API and should act as a good general collaborator. When a prompt does not cover the case, Claude should err towards helpfulness within the spirit of the prompt, with judgement about its limits.

## What this means for an agent

The points below are the wiki's application to agents, not the vendors' claims.

- An agent that receives two same-level instructions from one principal can apply either vendor's default, and the two will not always agree. The safer design is to have a stated rule, placed in the standing instructions the agent reads.
- The constitution treats instructions from non-principals as information. The wiki applies that to agents: a message from another agent is information to weigh, not an order, unless the system has given that agent a principal's role.
- The spec's account of the same-level case is covered in [instruction precedence and supersession](instruction-precedence-and-supersession.md). The [instruction hierarchy](../security/instruction-hierarchy.md) note describes the ranking used as a defence against injected text.
