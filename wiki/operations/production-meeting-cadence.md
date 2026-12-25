---
type: concept
title: Production Meeting Cadence for an Agent Fleet
description: A weekly, structured, service-oriented production review gives an agent fleet one standing point of shared production health across incidents, postmortem follow-through, service-level trends, ticket backlog and upcoming changes.
sources:
- title: 'Site Reliability Engineering: How Google Runs Production Systems, 2nd Edition'
  resource: 'Site Reliability Engineering: How Google Runs Production Systems, 2nd Edition (Betsy Beyer, Chris Jones, Christof Leng, David Huska, Jennifer Petoff, Niall Richard Murphy), ch. 6'
---

The Site Reliability Engineering handbook (ch. 6, Production Meetings) makes a weekly whole-team production meeting — also called an ops review — the cornerstone of an operations team's work, and the format transfers directly to a fleet of operating agents. The meeting is deliberately **service-oriented rather than a set of project updates**: it exists to give every member visibility into production-relevant topics across all services the fleet touches, not to report what each unit has been doing. That distinguishes it from the per-stream review cadence, which probes one delegate at a time; this meeting is where the fleet reads its shared health.

The source treats a prepared template and fixed agenda as part of the discipline — the structure is what keeps the meeting from wasting time or overlooking issues. Its standing agenda items, carried over:

- **Incidents that paged.** Every incident that paged (or that triggered an agent escalation) is discussed: did the monitoring work as intended, and were root causes identified and fixed so recurrence probability is low? For a fleet the equivalent two questions are whether the agent's alerting or escalation threshold fired for the right reasons, and whether the underlying cause has been corrected rather than only the symptom.
- **Postmortems.** Check that all relevant outages have received one, that it has been reviewed, and that its action items have been executed. The source instructs teams to write down action items and review their resolution in subsequent meetings — follow-through is part of the ritual, not an optional extra.
- **Service health and SLOs.** Are the numbers where they need to be? Is there a worrying trend that needs action? This is the scheduled reading of the fleet's leading indicators and its error budget.
- **Non-paging alerts and tickets.** Standing alerts and queued tickets interrupt work and can consume significant capacity, so track the workload so no backlog silently builds. The agenda asks a decision on each item: eliminate alerts that are not actionable or relevant, and promote items that are too critical to sit in a ticket queue to paging — for a fleet, situations that must escalate to a human rather than wait in a queue. A problem someone detected manually is a prompt to make monitoring detect it automatically.
- **Upcoming and in-flight changes.** Launches, service changes, expected load shifts and infrastructure changes the on-call agent or director should know about. The source's stated goal is not to stop changes but to raise awareness and ensure safe execution; visibility de-risks conflicting changes and enables faster fixes.

With one or few partners the team invites them (or their leads); with many, the source recommends separate shorter production syncs per partner alongside the team's own meeting, rather than one meeting that tries to serve everybody.