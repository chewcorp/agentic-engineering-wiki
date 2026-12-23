---
type: concept
title: Blanket Rules Erase Risk Differences
description: >
  A rule written for a risky case and then applied to every case, on the assumption that the strictest rule is the safest, blurs which work is risky and spreads the attention that risky work needs, so a rule should say where it applies rather than apply everywhere.
sources:
  - title: "Safety clutter: the accumulation and persistence of 'safety' work that does not contribute to operational safety"
    resource: "Rae, Provan, Weber, Dekker, § Characterizing safety clutter: Clutter by generalization (read through a note of 23 Dec 2026)"
---

When a rule from a high-risk setting is applied everywhere, every task looks the same to the people or agents checking it. The safety authors call this a generalization problem, and they describe the assumption behind it as "the opposite of risk-based decision making". That assumption is "the strictest requirements always provide the most safety". The rest of this note explains what that assumption costs.

## Discretion removed on the way down

A high-level rule often allows discretion. Lower levels then apply it with the discretion removed. The authors give examples. Protection to be used "when appropriate" becomes required at all times. Requirements for high-risk work are applied to all work in a unit. A list of options is read as a list of things that must all be done.

## Indifferentiation costs the focus

The main cost is that it stops being clear which activities are dangerous and where resources should go. The authors describe one site where permits, first used for safety-critical tasks, were extended to all tasks. Cleaning a lunch room and hot work in an explosive atmosphere then went through the same process. With no more people to do the work, "the quality of the outputs for all permits suffered".

## Why a blanket rule is tempting

The authors say a blanket rule replaces case-by-case judgement because it is simpler in three ways. It is cognitively simpler, since no one has to judge the context. It is socially simpler, since the same rule applies to everyone. And it is administratively simpler, since a violation can be spotted without asking whether there was a local reason. So an effort to simplify tends to produce more generalization, not less activity.

The same pattern appears in the least common denominator case. A practice designed for inexperienced people is imposed on everyone. The authors' example is a permit and a supervisor's observation for every chainsaw use, including use by an arborist who works with one every day.

A high-risk rule can also be applied in low-risk places purely as a sign that safety is taken seriously. The authors say participants know the instance has no value but may believe the symbolism helps.

## What this means for an agent

The points below are the wiki's application to agents, not the authors' claims about them.

- A standing rule that says "always" can be written for the one task where it matters and then read as a rule for every task. A rule that fits a risky step, such as a change to a deployed configuration, can slow a routine documentation edit and leave the agent's attention spread thin when the risky step comes.
- A blanket rule is easy to audit, because a violation shows without any context. That is the administrative simplicity the authors describe, and it is why such a rule is kept even when it adds little. Ease of checking is not evidence that the rule helps.
- The authors' remedy is to match the control to the case. [Task-relevant maturity](../operations/task-relevant-maturity.md) makes the same point about how closely an agent is instructed and watched: the level should follow its demonstrated competence on the task, not a single rule for all of them.
- Whether a blanket rule still earns its place in a given case is a question that can be tested. [Retire a control by trial](../operations/retire-a-control-by-trial.md) describes one test, and [compliance ratchet](compliance-ratchet.md) describes why rules spread this way in the first place.
