---
type: concept
title: Shared Resource Commons
description: >
  When several agent units draw on one limited budget, quota or environment, each unit's sensible local choice can exhaust it for all, so the director needs an outside rule for the shared pool and visibility of who uses what.
evidence: weak
sources:
  - title: "Management 3.0: Leading Agile Developers, Developing Agile Leaders"
    resource: "Jurgen Appelo, ch. 16 (Protect shared resources: the tragedy of the commons; Van Vugt's four I's: institutions, information, identity, incentives)"
---

Appelo's chapter on protecting shared resources starts from the tragedy of the
commons. Self-organising units that use a limited shared resource in their own
interest overuse it, even when they know the overuse harms everyone. His examples
are office space, budgets and system administrators. Against this he sets Van
Vugt's four levers for sustainable use. Institutions are rules that make sharing
acceptable, and managers build the trust that lets competing groups accept them.
Information reduces the uncertainty that pushes people toward self-interest.
Identity gives a shared sense of belonging that reduces competition. Incentives
reward responsible use and penalise overuse. Appelo adds that someone outside the
units has to watch long-term sustainability, since each unit can see only its own
short-term gain. This is the wiki's application to agents, not a claim the book
makes about them.

## Where agents share a pool

A fleet can draw on one token budget, one provider rate limit, one staging
environment, one database connection pool or one set of CI runners. Each agent's
local choice is reasonable: retry a little more, run a few more calls in
parallel, hold the environment a little longer. Added together, those choices
exhaust the pool for every unit. The harm is collective and the gain is private,
which is the commons pattern.

The four levers map onto a fleet in concrete ways:

- **Institutions.** A fair-share rule set by the director, such as a per-unit
  cap that the units cannot change, so the first unit to start does not take the
  pool.
- **Information.** Each unit can see its own usage and the pool's remaining
  capacity, from the spend the harness already logs, so no unit has to guess how
  much the others are using.
- **Identity.** A shared statement of the pool's purpose, so a unit weighs the
  health of the pool alongside its own task.
- **Incentives.** Cost allocated back to the units that use the pool, or priority
  for units that stay within their share.

A unit that exceeds its share is an internal trigger for re-allocation, as
[reallocation triggers](reallocation-triggers.md) describes. Enforcement belongs in the harness. A [session budget circuit breaker](../harness/session-budget-circuit-breaker.md)
caps one session mechanically, and the fair share is the rule that governs the
pool as a whole. The reason the pool needs its own rule is that
[the cost of an agent's request grows with the calls it makes](../orchestration/agentic-cost-multiplier.md),
so one unit's retries are paid by the other units' capacity.

The levers come from research on human groups, and their use for agents is an
application. The chapter reports no measurement of them, so the evidence is weak.
