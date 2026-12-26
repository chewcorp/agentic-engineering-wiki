---
type: concept
title: Low-Friction Incident Declaration
description: Make incident declaration easy for human responders and test whether configured agent reporting routes surface problems missed by automated monitoring.
sources:
- title: 'Site Reliability Engineering: How Google Runs Production Systems, 2nd Edition'
  resource: 'Site Reliability Engineering: How Google Runs Production Systems, 2nd Edition (Betsy Beyer, Chris Jones, Christof Leng, David Huska, Jennifer Petoff, Niall Richard Murphy), ch. 10'
evidence: moderate
---

## The practice at Etsy

The Etsy incident-response case study in *Site Reliability Engineering*, 2nd edition (ch. 10, case study by Nick Bitzer) describes a deliberate shift from handling lower-priority incidents quietly in team channels to a practice where declaring one is nearly free. The declaration tooling sits where engineers already communicate, so raising an incident takes moments and automatically creates a dedicated channel that becomes the single place to help, gain context and follow along. Severity and impacted services have safe defaults at declaration and can be adjusted later, so nothing has to be argued at the moment of raising. Engineers at any seniority are encouraged to declare whatever the severity, under the norm of “when in doubt, open an incident.”

There are two creation routes. Automated systems create incidents from monitoring alerts, and manual creation covers the “something seems wrong, but I don’t see any alerts” moments — which the chapter presents as an acceptance that complex systems fail in ways monitoring cannot always anticipate.

For high-severity incidents, tooling automatically pages and adds the large-scale-event coordinator on call, taking that decision off the people already managing the response. The coordinator role deliberately separates business decisions from technical problem solving, so the engineers restoring service are not simultaneously adjudicating stakeholder communication and business impact.

## The cultural precondition

The chapter’s core claim is that this low-friction declaration rests on cultural investment rather than tooling. The authors write that “our blameless and supportive cultural foundation made the technical evolution possible, not the other way around,” and their stated lessons include “invest in culture, not just process. Build psychological safety before building dashboards.” Leaders at all levels commonly join incident channels to contribute and give direction rather than assign blame, signalling that incident response is everyone’s responsibility. Every non-sensitive incident at any severity is announced in a central channel of roughly a thousand people, and the most severe grades go to forums of over twelve hundred; monthly totals of incidents, follow-ups and postmortems are reported to senior leadership. The chapter states the dependency directly: “You can’t ask for transparency about mistakes if visibility leads to punishment.”

## Application to directing agents

The points below are the wiki’s adaptation; the chapter writes about human-run incidents, not agents.

- A production agent arrangement needs an equally low-friction route to raise an incident about the agent or its work, located where the work happens, with declaration automatically creating the coordination space so the handling context collects in one place rather than private threads.
- The same dual routes apply. Harness failure detectors are the analog of monitoring alerts; a manual “something seems wrong but nothing fired” route must stay open, because an agent can misbehave in ways its instrumentation does not catch. Default grading is revised after the fact rather than debated at the moment of raising.
- For a high-severity agent incident, the harness itself should engage the escalation contact or coordinator instead of leaving that choice to whoever is already responding, and the separation of business communication from technical remediation means the agent restoring service is not also answering stakeholders.
- Blameless norms can encourage people to raise concerns. For agents, inspect the configured reporting rules and harness. Test which signals reach responders under the actual escalation budget, including uncertain cases that do not trigger an alert.
- Incident records can support a later learning review. Recurring patterns may be less visible when incidents stay in separate channels. Check for gaps by comparing run records with declarations.

The case study separates the person coordinating the overall technical response from the specialists who help solve the problem. The incident lead updates the shared record, distributes tasks and keeps attention on the current objective. On resolution, the tooling prompts a postmortem decision; the two highest severity classes receive a review, while lower ones are a judgment call for those involved. Etsy also trains engineers to facilitate reviews and uses practitioners rather than managerial rank to lead them. For an agent incident, maintain a named technical coordination owner and a visible task record, prompt the review decision when work ends, and give the facilitator a clear remit. This does not mean reviewing every low-severity incident or reducing required human approvals. The chapter describes an early exploration of AI's value in interpreting incident context, not a demonstrated agent outcome.
