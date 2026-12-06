---
type: concept
title: Diversify Delegates Against Correlated Failure
description: >
  When every delegated unit goes to the same model, prompt or agent, their failures are correlated and a single fault can spread across the whole fleet, so a director should keep delegates diverse enough that one shared weakness cannot take out all of the work at once.
evidence: weak
sources:
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §4 (Systemic Resilience)"
---

Redundancy in people's work usually comes from having more than one person who can
do a job, so that one person's mistake or absence does not stop the work. The
framework applies the same idea to delegation. It warns that "insufficient
diversity in delegation targets increases the correlation of failures, potentially
leading to cascading disruptions." Its name for the extreme case is a cognitive
monoculture, which is a system that is efficient but brittle because every part
shares one set of blind spots.

For agent fleets the risk is concrete. If every sub-task goes to the same model
with the same prompt and the same tools, a systematic weakness, such as a
misreading of a common input format or a shared blind spot, fails the whole batch
together, and the failures look like independent events to the director until they
arrive at once. Diverse delegates make the failures less likely to coincide. The
diversity can come from a different model family, a different instruction set, or a
different tool path, so long as it changes where the weakness sits.

The same logic is already in the wiki for judging. The [model-family independence
rule](../evaluation/model-family-independence-rule.md) asks that a judge not share a
family with the generator it grades, so that they do not share blind spots. The
delegation point is broader. It concerns who does the work, not only who checks it.
It also meets the tiering choice in [role-tiered model assignment](../orchestration/role-tiered-model-assignment.md),
where the agent for a gating decision should be chosen for its reliability on that
decision rather than for cost alone.

Diversity has a cost. Each extra delegate adds configuration to maintain, another
set of behaviours to monitor, and another source of inconsistent output, which is
the pressure behind [span of control](span-of-control.md). A director has to choose
how much diversity the cost of a correlated failure justifies, and the framework
does not give a rule for that.

The argument is a systemic-risk claim made by reasoning from the framework's
design, not a measured result, so the evidence is weak.
