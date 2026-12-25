---
type: concept
title: Operational Load Threshold
description: Cap the share of a fleet's capacity spent on reactive operational duty well below half, and size staffing so the cap holds, because the remaining capacity is what funds the improvement work that permanently reduces the load.
sources:
- title: 'Site Reliability Engineering: How Google Runs Production Systems, 2nd Edition'
  resource: 'Site Reliability Engineering: How Google Runs Production Systems, 2nd Edition (Betsy Beyer, Chris Jones, Christof Leng, David Huska, Jennifer Petoff, Niall Richard Murphy), ch. 6'
---

Google's SRE handbook (ch. 6, On-Call Considerations) caps operational duty as a share of capacity: at most 50 percent of an SRE's time on operational work (on-call, tickets, maintenance), with at least 50 percent on engineering work (coding, analysis, design), and no more than 25 percent of time on on-call. The numbers are **thresholds, not targets** — the source says to aim substantially lower — and actual load varies with the maturity, breadth of scope and user growth of the services. These are Google's figures for engineers; the mechanism, not the numbers, transfers to a fleet.

The mechanism is that reactive duty competes with the work that permanently reduces it. If the operational share is left uncapped, a fleet (or its director) drifts toward full-time firefighting: the standing instructions, tooling and harness never improve, so the operational load never falls, and the loop closes in the wrong direction. The cap is also what justifies the corresponding investment in automation and self-service, because it keeps capacity available to spend on it. The handbook's formulation of the charter direction is worth keeping with it: an operations-focused team is a software engineering team responsible for **minimizing the need for ops, not taking over the role of the ops team** — an operations stream exists to shrink the load, not to become the permanent container for it.

The same chapter supplies the scaling rules that make a threshold attainable rather than aspirational:

- **A singleton is not sustainable.** A single engineer — and by extension a single unit holding a responsibility alone — is a single point of failure, has no one to learn from or exchange ideas with, and cannot take on larger responsibilities such as multi-unit projects or staffing a rotation. Where headcount does not support a small team, the source says it is often better to establish the equivalent of a DevOps mindset within the development side and make production expertise a shared responsibility.
- **Maintain thresholds through minimum scale.** Google's two-site pattern staffs at least six engineers per site on a split rotation across moderately offset time zones, yielding roughly two to three on-call weeks per quarter (15–25 percent of time) — enough uninterrupted project time without getting out of practice on incident response. A single-site, round-the-clock rotation needs at least eight on-callers.
- **Grow and split rather than found.** Teams can and often should grow beyond the minimum, but at about twice the minimum it makes sense to split into two teams to limit cognitive load; growing and splitting is much less disruptive than creating new teams from scratch. Teams below the minimum size are possible but require more conscious, disciplined monitoring of the operational workload to stay under the threshold.

For agents, translate the operational share into the fraction of the fleet's budget and of the director's review time consumed by monitoring, ticket handling, escalation shifts and reactive checks. Creep toward the cap is the signal to add capacity or reduce load at the source — not to silently starve the improvement work.