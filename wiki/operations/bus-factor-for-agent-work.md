---
type: concept
title: Bus Factor for Agent Work
description: Test whether another authorised operator or delegate can resume the work if one person, session or service becomes unavailable.
sources:
- title: Software Engineering at Google
  resource: "Software Engineering at Google (Titus Winters, Tom Manshreck, Hyrum Wright, eds.), How to Work Well on Teams (Brian Fitzpatrick)"
- title: "Software Engineering at Google"
  resource: "Software Engineering at Google (Titus Winters, Tom Manshreck, Hyrum Wright, eds.), ch. 8 (Leading at Scale)"
evidence: moderate
---

Software Engineering at Google defines bus factor as "the number of people that need to get hit by a bus before your project is completely doomed." Its chapter on working well on teams (B. Fitzpatrick) reaches the term through an argument about working style: hidden, solo work leaves a project one departure from disaster; working with at least one colleague doubles bus factor; and a small team with good documentation and explicit primary and secondary owners per area increases it further. The chapter notes the risk is not only literal accidents — people leave companies, take leave, get married and move away — and closes with the preference to be one part of a successful project rather than the sole critical part of a failed one. It also ties the hoarding pattern to a human motive: programmers hide unfinished work out of insecurity, fearing they will be exposed as imperfect or that early sharing will cost them their idea.

For agent work, consider what a replacement could actually recover. A model may be readily replaceable while working state exists only in a session. A replacement may lack the context, persisted records or authorised access to credentials required to continue. A single person may also be the only one able to reconstruct the brief.

One possible adaptation is to test a handoff to a secondary owner. Write the responsibility down so it does not depend on any single context: what should stay true over time, which sources to read, and what deserves the director's attention. Assign primary and secondary ownership of each area rather than concentrating all knowledge of an area in one agent. Document enough of the work's shape that a replacement agent, or the same agent with a fresh context, can take up an area from the record rather than from a dead session. And keep the ability to re-brief: if only one person can construct the brief for a stream, the stream has a bus factor of one however many agents run it.

Two fleet checks are related but distinct. Diversifying delegates protects against a shared weakness spreading when all the work went to the same model, prompt or agent; bus factor protects against the loss of one specific delegate or brief-writer. A director deciding how to accept or re-allocate delegated work tests both conditions: no single point of loss, and no single mode of failure.

The chapter on leading at scale relates bus factor to the distinct failure mode of a leader becoming indispensable. It suggests asking whether the organisation continues to succeed without the leader and whether the leader needed to check work during a vacation. One possible agent-operation test is to let a designated, authorised backup run a bounded responsibility from the recorded context and observe whether unresolved decisions accumulate. A leader's temporary absence is a probe of dependence, not a reason to remove approval gates or ownership.
