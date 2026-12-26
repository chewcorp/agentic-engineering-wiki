---
type: concept
title: Four Fundamental Unit Topologies
description: Distinguish units producing outcomes from units supplying temporary help, specialist subsystems or shared platform services. Establish an interface and ownership for each role.
sources:
- title: 'Team Topologies, Second Edition'
  resource: 'Team Topologies, Second Edition (Matthew Skelton, Manuel Pais), ch. 5'
evidence: weak
---

Skelton and Pais propose four organizational roles for human software teams. A stream-aligned team owns a continuing flow of useful outcomes and operates its own service; the other roles help it do that work. An enabling team transfers a capability, a complicated-subsystem team owns work requiring unusual domain depth, and a platform grouping provides shared services that teams can use without building them independently. The authors distinguish the categories by purpose, not the number of people or a fixed list of job titles.

Possible applications to agent arrangements are:

- Assign each delivery unit a coherent outcome and name who owns the resulting artifact or service through release and operational support. Cover the needed capabilities across the unit; do not require a different delegate for every skill.
- Use [enabling engagements](enabling-unit-planned-exit.md) to improve a delivery unit's ability to work without recurring help. An enabling unit is not an extra approval tier.
- Reserve specialist-unit ownership for a genuinely difficult subsystem where safe changes require uncommon expertise, rather than every shared component. Establish how consuming units can request changes and how interfaces become stable as the work matures.
- Offer platform services through usable, documented interfaces with clear owners. Start with the smallest service that reduces the consumers' work, check reliability and actual adoption, and expand only if the consumers need it. A platform can contain several separately owned services and depend on lower-level platforms; it does not take over the delivery units' accountability.

The chapter's platform examples include centralized configuration tooling that developed coupling and upgrade problems, illustrating why a service built for one central goal can become burdensome for its consumers. The authors advocate treating internal platforms as products, responding to feedback and guarding against needless service breadth. They also describe keeping support close to delivery streams and bringing the relevant specialists together for cross-stream incidents, rather than making every incident wait for a central support team. For agents, choose a specific coordination arrangement and preserve required operational approvals. Determine whether it improves consumer effort and independent delivery, rather than treating a team taxonomy as evidence of improvement.

The four roles are a practitioner framework; the authors' case accounts and approximate organization ratios do not establish optimal topology or episode performance for agents. See [separable units](separable-agent-units.md) and [interaction modes](interaction-modes-between-agent-units.md) for boundary and relationship choices.
