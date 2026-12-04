---
type: concept
title: Reversible Agent Actions
description: >
  An agent should take a production action only if it knows how to undo it,
  treating the action, a context-aware validation window and the automatic
  inverse operation as one transaction that either succeeds completely or
  fully reverts.
sources:
  - title: "Site Reliability Engineering: How Google Runs Production Systems, 2nd Edition"
    resource: "Beyer, Jones, Leng, Huska, Petoff, Murphy (eds.), ch. 21 (The Safety and Reliability of AI Solutions: principle of reversible operations)"
---

Google's SRE book states a principle of reversible operations for agents in
production: no action unless the agent knows how to undo it. Its example is
a configuration push to fix latency. After the push, the agent watches the
service for a window suited to the context; if health thresholds are not
met once normal warm-up has passed, it triggers the inverse operation
itself. Action, validation and rollback are designed as **one
transaction**: it succeeds completely or it fully reverts.

The authors note a paradox. Rollback is foundational to SRE, yet much of
the industry fixes forward, relying on an engineer's judgement to repair a
bad change in place. Agents lack the intuition to fix forward safely, so
they become the forcing function for guaranteed, automated rollback: a
system that wants to let agents act has to make its operations reversible
first.

In a harness this means each write the agent can take should come with its
inverse and its success check, defined in code rather than improvised by the
model. A [narrow action verb](narrow-action-verb-set.md) is the natural unit
to attach them to, and the [LLM proposes, code
applies](llm-proposes-code-applies.md) split keeps the rollback out of the
model's hands. An action with no defined inverse falls outside the agent's
[prepared envelope](envelope-bounded-autonomy.md) and needs a person.

Boundary: some operations cannot be undone this way. The book flags
destructive migrations as needing additional work, and the same applies to
anything that deletes data or sends a message outside the system; those
stay behind [human approval gates](human-approval-gates.md).
