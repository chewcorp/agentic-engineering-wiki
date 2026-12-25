---
type: concept
title: Fitness Functions Versus Input Metrics
description: Amazon found its weighted composite less useful for steering than the underlying input metrics with a specific goal for each.
sources:
- title: Working Backwards
  resource: Working Backwards (Colin Bryar, Bill Carr), ch. 3
evidence: moderate
---

Working Backwards (Bryar & Carr), ch. 3, includes composite "fitness functions" — single scores that combine several metrics under negotiated weights — among the clever ideas that did not survive contact with real use. The book's account of why: teams burned time debating the weightings (whether 50/30/20 or 45/40/15 was right) as arguments to win rather than as engineering decisions; functions with seven or more combined metrics, some themselves composite, produced trend lines nobody could interpret; and whenever weights shifted, the score's history was rewritten, so past and present stopped being comparable. The resolution was to revert to the agreed underlying **input metrics** and set a specific goal for each — which the book reports was sufficient to steer without any of the composite's pathologies. This is a practitioner account from one company, not a controlled comparison, and the number of metrics in the example is not a general threshold.

For an agent fleet, the wiki proposes checking three risks. Do arguments over weights displace decisions about the work? Does a blended score obscure whether throughput, error rate, escalation rate or spend changed? Have revisions to weights made historical comparisons misleading?

Where the composite obscures what to do, examine the underlying measures against their individual goals. This case does not rule out a composite that serves a defined decision and leaves its inputs inspectable.