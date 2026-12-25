---
type: concept
title: Proactive Agent Outreach
description: In an illustrative scenario, an agent watches for threats to a declared goal and invites people to review a proposed change before it reaches production.
sources:
- title: Observability in the AI-Native Era
  resource: Observability in the AI-Native Era (Hilliary Lipsig, Andreas Grabner, Robert Rati), ch. 6 (Defining personas; From manual pull to automated push; Reactive to proactive operations)
evidence: moderate
---

Specialist expertise in engineering organizations is traditionally obtained by pull: a team knows or suspects it needs help, then seek out a performance, security, FinOps, or observability review. Lipsig, Grabner and Rati describe a three-stage progression for delivering that scarce expertise, using the analogy of consumer engagement apps such as fitness trackers, which push a reminder shortly *before* a goal lapses rather than reporting the miss afterwards.

1. Center-of-Expertise knowledge becomes a self-service platform artifact, so teams can consult it without filing a ticket — but the burden of noticing that expertise is needed still sits with the team.
2. Prompting-based self-service raises the ceiling: an assistant in a chat tool answers expert questions on demand, still only when someone asks.
3. Autonomous agents close the gap by actively reaching out: they watch for conditions that put a declared goal at risk and initiate the conversation at the right time.

The scaling motivation is the same arithmetic that limits any scarce expert resource: with a hundred engineering teams, the organization cannot hire enough experts, and a traditional Center of Excellence consulted directly becomes the bottleneneck between the teams and their deadlines. Each stage of the progression removes one layer of waiting or gate-keeping from that path.

The authors' worked scenario (an illustrative design vision, not an evaluated deployment) shows what such an operating agent does. Rather than a conversation that begins with a customer complaint after a bad change reaches production, an observability-center assistant initiates a thread when a proposed pull request changes a database connection timeout in a way likely to block worker threads. The agent arrives with distributed-trace evidence pointing to the true root cause (inefficient queries and connection handling in a legacy data-access module) and a ready-for-review alternative change — not an applied one. It states explicitly why each invited participant is there: the person who proposed the change, the person who last touched the affected code, the owner of the service, and the on-call responder who would have absorbed the incident. The team adjusts the suggestion, reverts the original change, and treats the early catch as a save; the agent states that it will learn from the outcome for future recommendations.

Three properties of this pattern are the transferable design content:

- **Goal-anchored triggers.** Outreach is triggered by movement toward or away from named engineering goals — faster time to market, availability meeting service-level objectives, never operating with critical vulnerabilities, and optimal deployment cost — not by queries or complaints. The goals define what the agent watches for.
- **Timing before the event.** In the example, the agent raises the risk while the change is still under review. The story does not measure how much harm or expense this avoided.
- **Explained participation and a reviewable proposal.** The agent explains why it invited each participant and proposes an alternative pull request. The team decides what to apply. The scenario does not specify the agent’s actual write permissions.

The example illustrates how an agent might initiate a conversation about a specific goal. It provides no measured evidence of operational impact or of how much people would trust the agent.