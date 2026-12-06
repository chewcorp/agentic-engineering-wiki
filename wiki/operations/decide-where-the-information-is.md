---
type: concept
title: Decide Where the Information Is
description: >
  Let each agent decide the questions its own local information answers, because no director can hold a complete model of a fleet, and reserve for the director only the decisions that need a view across the whole fleet, fed by summaries the agents send up.
sources:
  - title: "Management 3.0: Leading Agile Developers, Developing Agile Leaders"
    resource: "Jurgen Appelo, ch. 13 (the Darkness Principle after Cilliers; the Conant-Ashby theorem; delegation of control as the way to control complex systems; distributed control)"
---

Appelo draws on two ideas from complexity thinking. The Darkness Principle says
that every agent in a system is ignorant of the system's behaviour as a whole.
If one member knew all of it, the complexity of the whole would have to sit inside
that member. So each person works from an incomplete model, and a team has to
combine those partial models to act well. The Conant-Ashby theorem says that
every good regulator of a system must have a model of it. Together they lead to
Appelo's conclusion that a manager of a complex system cannot control it by
making every decision, and that pushing decisions down to where the information
is smaller and more accurate is how a manager controls it. This is the wiki's
application to agents, not a claim the book makes about them.

## Fleets have the same limit

A director of many agents holds a model of the fleet that is necessarily partial.
The agent in each stream sees its own files, tool results and recent errors in
detail, and the director sees summaries. If the director makes every decision
about a stream, it is deciding on the summary, and those decisions may miss the
detail it does not see. The rule Appelo draws is to make as few decisions as
possible at the top and to leave most of them in the subsystems.

The director should still keep a model good enough to regulate the fleet, which
means the summaries that agents send up have to carry the state that matters for
the decisions the director keeps, as the
[scheduled review](scheduled-review-cadence.md) asks of each report. The model
the director needs is smaller than the model the agent needs, because it covers
only the decisions the director holds.

## Keep the global decisions global

Some decisions do need the whole fleet's view: a change to a shared interface,
spend that draws on a common budget, or a choice between two streams competing
for the same resource. These stay with the director, or with whichever agent
holds the shared state, as in [single-threaded writes](../orchestration/single-threaded-writes.md).
The test is which party holds the information the decision depends on, and
[decision rights per topic](decision-rights-per-topic.md) sets the level at which
each party may decide it.

## The cost of a central chooser

Appelo argues that a single controlling authority makes a system less robust,
since its failure stops the system.
Multi-agent designs that route every step through one supervisor show the same
trade-off: the [supervisor routing](../orchestration/supervisor-routing.md) pattern
gains control and avoids deadlock, but its central chooser is a bottleneck and a
single point of failure. Where the decisions can be made from local information,
pushing them down removes that dependency.
