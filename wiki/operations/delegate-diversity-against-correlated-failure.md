---
type: concept
title: Diversify Delegates Against Correlated Failure
description: >
  When every delegated unit goes to the same model, prompt or agent, their failures are correlated and a single fault can spread across the whole fleet, so a director should keep delegates diverse enough that one shared weakness cannot take out all of the work at once.
evidence: weak
sources:
  - title: 'Management 3.0: Leading Agile Developers, Developing Agile Leaders'
    resource: 'Management 3.0: Leading Agile Developers, Developing Agile Leaders (Jurgen Appelo), ch. 5 (Ten Desires of Team Members; Diversity? You Mean Connectivity!; Personality Assessments; Team Values; Personal Values; No Door Policy)'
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


Jurgen Appelo's Management 3.0 (ch. 5, "Diversity? You mean connectivity!" and "Personality assessments") adds two refinements to what the diversity should be and what must bound it, drawn from a practitioner management book and applied to agents by analogy. First, the axis of diversity. Drawing on social network analysis, Appelo argues that performance depends heavily on the system a person works in and on their connectivity within the social network, so the diversity worth paying for is diversity in the *kinds of connections* a member makes — different past connections, different knowledge sources, different network preferences — which he says predicts competence and performance better than surface demographic traits. Applied to a fleet, this shifts where the variation should sit: compose for delegates that reach different information sources, follow different retrieval and tool paths, and connect to different neighbours in the fleet's network, rather than for differences in model metadata alone. Shared sources or retrieval paths can create common blind spots. Appelo’s performance claim concerns human networks. Its value for agent fleets remains to be tested. Second, the floor of common ground. His treatment of personality diversity — which he credits with stimulating stability, resilience, flexibility and innovation — is explicitly *inclusive* diversity: alongside those benefits, sufficient common ground keeps the team cohesive and its conflicts resolvable. For a fleet, the analogue of that common ground is shared conventions: one vocabulary for the work, one output contract, shared review measures. A shared output contract can make results easier to compare and merge and may reduce coordination costs. The balance is a design judgement: keep the floor minimal enough that it does not erase the very differences the diversity was bought for.