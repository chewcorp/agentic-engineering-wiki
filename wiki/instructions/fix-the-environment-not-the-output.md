---
type: concept
title: Fix the Environment, Not the Output
description: >
  When an agent's mistake is likely to recur and costly enough to prevent,
  change its environment rather than telling it to try harder; otherwise
  correct the output and add nothing.
evidence: moderate
sources:
  - title: "My AI Adoption Journey"
    resource: "Mitchell Hashimoto, Feb 2026, read via Bloss0m summary (primary not fetched) — https://www.bloss0m.com/en/blog/16-mitchell-hashimoto-harness-origin/"
  - title: "Harness engineering: leveraging Codex in an agent-first world"
    resource: "Ryan Lopopolo, OpenAI, Feb 2026 — https://openai.com/index/harness-engineering/"
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 16 (the red-tag critique: refresher training, extra supervision and \"attention to detail\" rejected as remedies)"
  - title: "Safety clutter: the accumulation and persistence of 'safety' work that does not contribute to operational safety"
    resource: "Rae, Provan, Weber, Dekker (2018), explaining safety clutter; specific recommendations"
---

When an agent gets something wrong, the cheapest response is to correct the output by hand or re-prompt with firmer wording. Both fix one instance. If the cause is still there, the same mistake can come back in the next session or the next agent.

The alternative, attributed to Mitchell Hashimoto, is to treat each mistake as a defect in the environment. In his account of adopting AI tools (read here only through a secondary summary, because the primary post was not fetched), engineering the harness is the fifth of six stages, and his rule is that whenever an agent errs you change its environment so it cannot make that error again. He reports that almost every line of Ghostty's AGENTS.md came from a past bad agent behaviour. OpenAI's harness-engineering post, which is primary, makes the same move at organisational scale: when the agent fails, ask what capability is missing and make it legible and enforceable, rather than asking the agent to try harder.

## Not every mistake needs a lasting change

Hashimoto's rule covers every error. The safety literature gives a reason not to apply it that widely. Rae and colleagues studied how safety work piles up in four organisations. They report that investigations "almost always add or expand safety work, and rarely if ever replace or remove existing activities", and they argue that "something going wrong is not evidence that something needs to be done". An agent environment that gains a line or a check after every error can grow in the same way, which is the [compliance ratchet](compliance-ratchet.md).

So first [decide whether a lasting fix is warranted](../operations/decide-whether-a-lasting-fix-is-warranted.md). If the mistake is unlikely to recur, or cheap to catch and correct, fix the output and stop. Reconciling the two positions this way is the wiki's own judgement; neither source makes it.

## Where the lasting change goes

When a lasting change is warranted, make it in the environment rather than in the wording of the next prompt. The fix might be a line in a [steering file that acts as a map](steering-files-as-navigation-pointers.md), a [skill that captures a repeated correction](skill-as-repeated-correction.md), a new tool, or a deterministic check that supplies [back-pressure](../harness/back-pressure.md). What matters is that the fix lives in the repository or environment, where the next agent will meet it. Prefer the deterministic check when the rule is mechanical, because a check cannot be skipped the way a written line can.

It may also be a removal: a step, tool or instruction that made the mistake easy. [Corrective action strength](../operations/corrective-action-strength.md) covers how to choose between these.

For an agent that takes operational actions, such as a repair or operations agent, a failure class that is likely to recur can leave a durable trace, such as a runbook entry, a health check or a guard on the action that caused it. Grouping repeated failures first, as in [failure signature clustering](../optimization/failure-signature-clustering.md), keeps that from becoming one rule per incident. Each added line also has a cost, so the same discipline needs the opposite move too: pruning lines that no longer change behaviour or that make the outcome worse, as described in [sediment](sediment.md).

## Test the fix against the failure that happened

A proposed fix can look like a fix and still fail to stop the error it answers.
Marquet's crew had a case of this. A petty officer pushed aside a red tag and
operated a breaker, and the crew's first explanations were all remedies that did
not touch the mechanism. Refresher training was rejected because no one could name
a test question the sailor would have failed, so the problem was not knowledge.
Another supervisor was rejected because no one could say how one more person would
have stopped the first error, and might only have caught the second or third. And
"attention to detail" was rejected because the crew had been told to pay attention
before, and it had not helped. The useful discussion began only when the question
became where the error happened and how to prevent it at that point.

For an agent, the same test applies before a line is added to the instructions or
a check is added to the pipeline. Ask which step the failure passed through, and
whether the proposed fix would have stopped it at that step. A reminder to "be more
careful" usually fails this test, since the agent already has the instruction that
was broken. A deterministic check at the point where the error occurs usually passes
it. This is the wiki's application to agents, not a claim the book makes about them.
