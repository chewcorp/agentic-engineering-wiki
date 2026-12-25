---
type: concept
title: "Interpreting Passing Checks"
description: "A passing check can conceal an unmet requirement when the test shares an assumption with the implementation."
sources:
- title: Critical thinking when agents do the work
  resource: Critical thinking when agents do the work (Addy Osmani), Verification as a habit
evidence: weak
---

A check can pass even when the intended behavior fails. One [proxy validation failure](../evaluation/proxy-validation-failure-pattern.md) occurs when the same misunderstanding determines both the code and the expected result.

Osmani recommends specifying acceptance in advance and inspecting what actually ran. In applying [verification before completion](../harness/verify-before-done.md), match scrutiny to risk. A fresh context may reveal gaps without providing independent assurance. For a synthesis, compare sampled claims with original sources and recompute figures that affect the decision. These are practitioner recommendations.
