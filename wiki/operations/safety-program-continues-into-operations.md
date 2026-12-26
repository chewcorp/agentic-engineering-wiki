---
type: concept
title: The Safety Program Continues into Operations
description: A safety program does not end when a system is declared operational — hazards keep arising in operations from design gaps, controls never fully implemented, changes that violate design assumptions, and newly identified hazards — a risk to check in agent engineering after deployment.
sources:
- title: 'Engineering a Safer World: Systems Thinking Applied to Safety'
  resource: 'Engineering a Safer World: Systems Thinking Applied to Safety (Nancy G. Leveson), ch. 12, §12.1–12.3, pp. 391–400'
- title: 'Engineering a Safer World: Systems Thinking Applied to Safety'
  resource: 'Nancy G. Leveson, ch. 2, Table 2.1 (old vs. new assumptions)'
---

Leveson observes that in some industries safety is treated as a development-phase activity: once a system is declared operational, its safety organizations lose influence and resources. As an example, the Challenger report's chapter "The Silent Safety Program" describes the Shuttle's safety, reliability and quality organizations being reduced and reorganized after the orbital flight test phase, on the premise that less safety activity would be needed in "routine" operations. Her position is that system safety does not stop after development — it is just getting started — and that the operational phase may need the safety program even more than development did (Engineering a Safer World, ch. 12, §12.1, p. 391).

She lists four ways hazards and losses still arise in operations even when the design was safety-guided (her account, p. 391):

1. **Inadequate design-time elimination or control of hazards**, for example through wrong assumptions about operations.
2. **Controls that the designers assumed would exist during operations were inadequately implemented.** The design credited a control with making the system safe, but the control was not actually in place once the system ran.
3. **Changes over time, including violation of the assumptions underlying the design.** The system or its operating context drifted away from what the design assumed.
4. **Unidentified hazards, including new ones arising over time.**

Leveson writes about engineered systems. By analogy, an agent that passes design-time checks may still need ongoing controls. A team could incorrectly treat those checks as sufficient, especially if assumptions change. Consider four possible analogues.

- a harness or instruction set built on assumptions about production usage that were never checked against how operations actually use the agent;
- a required guardrail, approval gate or escalation path that is absent from production, a different problem from an installed control that proves ineffective,
- model swaps, prompt and harness edits, changing user behaviour or changing tool environments that quietly violate the assumptions the harness's safety behaviour rests on;
- failure modes that only appear in operation, which design-time testing never covered.

Review changes in proportion to the risk and the assumptions they affect. Decide what monitoring or testing those changes warrant.

Leveson's comparison of assumptions in Table 2.1 distinguishes component reliability from system safety and argues that systems can move toward higher-risk conditions over time. Applied to agent work, a proposed operational check is to look for changes in permissions, task context, tool behavior or oversight that invalidate prior safety assumptions, even when the completion or check-pass rate appears healthy. This is an analogy from systems safety, not measured evidence about agent systems. The point is complementary to [blameless learning review](blameless-learning-review.md): investigate the conditions that contributed instead of treating a single actor's mistake as an explanation.
