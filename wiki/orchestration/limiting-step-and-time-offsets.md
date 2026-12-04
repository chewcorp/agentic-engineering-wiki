---
type: concept
title: Limiting Step and Time Offsets
description: >
  Shape a multi-stage agent workflow around its limiting step (the longest,
  scarcest or most expensive one), schedule the other steps back from it, spend
  cheap screening to protect it, and never let a cheap step throttle it.
sources:
  - title: "High Output Management"
    resource: "Andrew S. Grove (1983, 2015 ed.), ch. 1 (The Three-Minute Egg, Production Operations, A Few Complications)"
---

Grove opens with a breakfast (soft-boiled egg, toast, coffee) as a production
flow and argues the same principles run college recruiting, sales training,
compiler development and the criminal justice system. Agent workflows are one
more such flow: a sequence of process, assembly and test steps producing a
specific output.

## Build the flow around the limiting step

The **limiting step** is the step that sets the overall shape of the
operation. In the breakfast it is the egg: it takes the longest and matters
most to the customer. Grove's rule is to start from the longest, or most
difficult, sensitive or expensive, step and **work back from the delivery
time**, staggering every other step by its own throughput time. He calls these
stagger intervals **time offsets**.

Applied to an agent workflow, the limiting step need not be the model call: it
can be a human review, a slow test suite, or one expensive model or tool. Identify it
first and schedule the rest so that it is never idle and never fed work that
will be discarded.

## Spend cheap work to protect the expensive step

Grove's recruiting example: the plant visit (travel plus managers' time) is the
expensive step, so Intel added a **phone screen** before issuing invitations.
That raised offers per visit and cut use of the limiting step per hire. The
agent equivalent is a cheap check (a lint, a schema check, a smaller model's
triage) before the expensive stage, which is the same placement logic as
putting cheap [sensors](../harness/guides-and-sensors.md) early.

## Capacity moves the limiting step

With a queue at the toaster, toast becomes the new limiting step even though
the egg still sets quality, and the offsets must change. Grove lists the ways
out, each with a cost: specialists (overhead), help from a neighbour (less
predictable), more equipment (capital), or an inventory of ready toast
(waste). The principle is that capacity, workers and inventory trade against
each other and then against delivery time, and he insists there is a right
answer: the best delivery time and quality at lowest cost. The value lies less
in exact calculation than in "the thinking you force yourself to go through"
about the relationships.

## Don't let the wrong step limit

Grove's criminal justice example estimates over $1 million spent per
conviction against about $80,000 for a cell, yet convicts are released for
lack of cells. The wrong step was allowed to limit a process whose real
investment sat elsewhere. In agent terms, do not let a cheap resource (a rate
limit, a reviewer queue, a missing sandbox) waste the expensive work upstream
of it.

Grove's high-volume variant adds a caution: a continuous line gains
predictability at the expense of flexibility, and if a condition drifts out of
spec unseen, everything produced until discovery is lost. That is the case for
[inspection at the lowest-value stage](../operations/inspection-at-the-lowest-value-stage.md).
