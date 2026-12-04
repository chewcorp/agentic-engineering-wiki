---
type: concept
title: Thinking Mode and Budget per Step
description: >
  Reasoning models expose a switch for thinking and a cap on reasoning tokens,
  so an agent should turn thinking on, with a budget sized to the step, for
  planning, decomposition, tool selection and verification, and off for short,
  low-risk turns and steps whose plan is already validated.
evidence: weak
sources:
  - title: "AI Agents"
    resource: "AI Agents (Koenigstein), ch. 4, Thinking modes; Thinking budget; Conclusion"
---

Many reasoning models can run in a thinking mode, which writes a reasoning
trace before the answer, or a fast mode that answers directly. The switch is
deployment-specific. Koenigstein's examples are a chat-template flag
(`enable_thinking`) in Hugging Face Transformers, the same flag passed
through `chat_template_kwargs` to an OpenAI-compatible vLLM server, and simply
telling the model in the prompt not to think. Many models keep the slot for
the hidden trace even with thinking off, so the output format stays the same
and downstream parsing does not change when the switch flips.

That makes thinking a per-call decision, not a per-model one. The book's
rule for an agent:

- **Think** for planning, decomposition, tool selection and verification,
  where a wrong step propagates.
- **Don't think** for short, low-risk turns, and for steps that execute a
  plan that has already been validated.

This is [role-tiered model
assignment](../orchestration/role-tiered-model-assignment.md) one level down:
the same model, switched by step rather than swapped by role.

**Budget the trace.** Reasoning tokens are hidden from the answer but are
still generated, so they cost money and add latency like any other output
token (see [token and cost metrics](../llm-token-and-cost-metrics.md)). Many
models accept a cap on thinking tokens. When the cap is hit, the harness can
end the trace and force the answer: the book's example watches for the
end-of-thinking token and, if the budget runs out first, injects a short
handoff sentence ("Considering the limited time by the user, I have to give
the solution based on the thinking directly now.") before letting the model
answer. Two sizing notes come with it. Too small a budget removes the benefit
of multi-step reasoning and makes answers less consistent; the book finds
budgets of about 1,000 tokens or more work for nontrivial reasoning and
raises them for maths, code generation and plans that span several tools.
And the overall output limit must leave room for the forced-stop text and
the answer after the thinking budget, or the remaining allowance can go
negative.

The guidance comes from one book's worked examples on open-weight models,
hence the weak rating. Which steps need thinking, and how much, is best
settled by running the agent's own [offline
tests](../evaluation/per-task-offline-harness-tests.md) at each setting,
because the setting changes behaviour as much as a prompt edit does.
