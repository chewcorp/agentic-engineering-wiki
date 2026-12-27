---
type: concept
title: Gated Memory Consolidation
description: >
  Rewriting memories after every interaction can make an agent worse than having no memory, so keep the raw episodes and consolidate only when a check shows it helps.
evidence: weak
sources:
  - title: "Useful Memories Become Faulty When Continuously Updated by LLMs"
    resource: "arXiv 2605.12978, May 2026, abstract (preprint) — https://arxiv.org/abs/2605.12978"
  - title: "Are We Ready For An Agent-Native Memory System?"
    resource: "arXiv 2606.24775, Jun 2026, abstract (preprint) — https://arxiv.org/abs/2606.24775"
---

More frequent upkeep is not the same as better memory. A 2026 preprint studied
systems in which an LLM keeps rewriting past trajectories into a consolidated
memory bank. Usefulness first rose, then degraded, and could fall below the
no-memory baseline. Even when consolidating from ground-truth solutions, one
model failed 54% of a set of ARC-AGI problems it had previously solved without
memory. The authors trace the loss to the consolidation step, because the same
trajectories gave different memories under different update schedules.

Keeping the raw episodes was a strong alternative. In the preprint's controlled
stream, agents free to retain, delete or consolidate kept raw episodes by
default and reached double the accuracy of agents forced to consolidate.
Turning consolidation off entirely matched that result.

Two practices follow:

- **Keep the evidence.** Treat episodes as first-class records and store any
  derived lesson beside them, so a bad rewrite can be traced and undone. This is
  [source-memory-schema separation](source-memory-schema-separation.md) applied
  to an agent's own history.
- **Gate the rewrite.** Consolidate on an explicit condition, not after every
  interaction. Compare later-task accuracy with an episodic-only arm and a
  no-memory arm before raising the frequency.

When upkeep is needed, scope matters as well as timing. A separate preprint
comparing 12 memory systems found localized maintenance more cost-efficient than
global reorganization, and no architecture that won everywhere.

These are preprints on benchmark tasks. They do not measure upkeep in
long-running coding or operations agents, so they justify testing a schedule,
not banning consolidation. Removing stale facts is a different decision with its
own risk, covered in [cost-sensitive memory expiry](cost-sensitive-memory-expiry.md).
