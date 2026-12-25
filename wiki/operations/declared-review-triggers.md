---
type: concept
title: Declared Review Triggers
description: Commit in advance to a list of events that always require a learning review of an agent — breached service levels, damage to durable state, manual takeover and failed detection — so whether a failure is investigated is not re-judged case by case after the fact.
sources:
- title: Site Reliability Engineering
  resource: Site Reliability Engineering (Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy), ch. 15
evidence: moderate
---

Whether a failure gets reviewed should not be decided case by case after it happens. A Google SRE chapter on postmortem culture lists the events that trigger a postmortem for its services: a user-facing outage that exceeds a defined service-level threshold; any loss or corruption of data; an incident that needed an on-call engineer to intervene by hand for longer than an agreed time; and a monitoring failure that delayed incident detection.

For agents the list translates as follows. This translation, and the pre-commitment mechanism below, is the wiki's inference — the chapter writes about human-operated services, not agents, and states the trigger categories without saying when or how they were set.

- Work the agent serves misses an agreed service level, such as the error budget the agent or the service it acts on carries.
- An agent action destroys or corrupts durable data or state.
- A task the agent could not complete needed a person to take over for longer than an agreed time.
- A check that should have caught the agent's failure did not run or did not fire, delaying detection.

Two design points are the wiki's own, not the chapter's. First, the thresholds are written down before the next incident, so the argument over whether a given failure is worth a review cannot be settled by wishing it away in the moment; fixing the trigger list in advance takes that judgement out of the post-failure debate. Second, a trigger firing is itself not a finding: the review still has to locate the causes and write a causal statement, and what follows — a lasting fix, correcting the work only, or accepting the risk — is a separate decision.