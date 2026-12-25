---
type: concept
title: Look Left and Right Before Building Tooling
description: Before a unit builds a custom solution, test whether the problem is really task-specific, then reuse existing tooling, and build with reusability in mind — otherwise overlapping custom solutions proliferate and knowledge transfer becomes harder.
sources:
- title: 'Site Reliability Engineering: How Google Runs Production Systems, 2nd Edition'
  resource: 'Site Reliability Engineering: How Google Runs Production Systems, 2nd Edition (Betsy Beyer, Chris Jones, Christof Leng, David Huska, Jennifer Petoff, Niall Richard Murphy), ch. 6'
---

The SRE handbook's internal-collaboration section (ch. 6, SRE-Internal Collaboration) describes the failure mode of empowered small teams solving problems quickly without heavy process: overlapping and redundant solutions proliferate, effort is wasted, and the opportunity cost is not having built one high-quality ecosystem instead; training and ramp-up get harder, and the lack of standards makes what does exist less transferable between units.

The remedy the source describes is a standing build-versus-reuse rule with a fixed sequence:

1. **Investigate whether the problem is truly specific to this unit or task.** Problems that look service-specific often belong to a class shared by many services, and more so across team boundaries.
2. **If it is not specific, research the tooling others already built and apply it**, contributing back to make it reusable where reuse is blocked by a missing capability.
3. **If nothing exists, build — with reusability in mind**, since local solutions sometimes grow into widely used infrastructure products.

Then communicate the solution through channels where other units will see it, and canonicalize solutions proven across scenarios into reference or training modules for whoever comes next, rather than leaving them local and undocumented.

For a fleet, the rule is the check a director applies before letting a unit write a new script, skill or tool. Without it, each unit quietly reinvents the same utility under a different name, and the cost grows with the number of units; the check keeps the inventory lean and makes a proven local solution lift into the shared skill or knowledge store rather than stay local and duplicate. It is the governance-side complement to preferring a small, general tool surface over large bespoke tool sets: the surface design decides what the inventory should look like, and this rule decides when a new unit's need justifies touching it at all.