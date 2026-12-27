---
type: concept
title: Cost-Sensitive Memory Expiry
description: >
  Deleting facts judged stale helps only when that judgment is reliable, because wrongly dropping a needed fact costs more than wrongly keeping an old one.
evidence: weak
sources:
  - title: "When Should LLM Agents Forget? Memory Filtering Under Query-Critical Resolver Errors"
    resource: "arXiv 2611.17338, Nov 2026, abstract (preprint) — https://arxiv.org/abs/2611.17338"
---

Expiry has two parts: a resolver that decides which facts are stale, and an
action taken on that decision. A 2026 preprint varied the resolver's reliability
while hard-deleting whatever it marked stale. Across three models, deletion
moved from accuracy gains of 0.186 to 0.230 with perfect decisions to losses of
0.176 to 0.181 at the lowest reliability tested.

The two errors are not equal. Dropping a fact the next query needed did
significantly more damage than keeping a stale one. Keeping everything is not
automatically safe either: a store that deletes nothing can still fail when a
wrong staleness label steers the answer.

So treat deletion as a cost-sensitive choice:

- Measure how often the resolver drops facts that later queries need, on data
  that resembles the real workload.
- Without that measurement, the preprint's default is to retain facts without
  staleness labels.
- Do not copy its crossover points as thresholds. They depended on the model and
  the task, and needed gold labels to compute.

Explicit supersession, where a new fact names the one it replaces, gives the
resolver better evidence than age alone; that inference is this note's, not the
preprint's. [Structured memory updates](structured-memory-updates.md) gives the
rule set. How often to rewrite what is kept is the separate question in
[gated memory consolidation](gated-memory-consolidation.md).
