---
type: concept
title: Managerial Leverage
description: >
  The output of whoever directs agents is the output of the agents they direct
  and influence, so the director's time should go to the few activities that
  change that output most, not to doing the work.
sources:
  - title: "High Output Management"
    resource: "Andrew S. Grove (1983, 2015 ed.), ch. 3 (What Is a Manager's Output?, Leverage of Managerial Activity, High-Leverage Activities)"
  - title: "High Output Management"
    resource: "Andrew S. Grove (1983, 2015 ed.), ch. 13 (Reviewing the Ace: improving the strongest performers as the highest-leverage review)"
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 1 (the Will Rogers attempt: reverting to personal control, becoming \"indispensable\")"
  - title: "Software Engineering at Google"
    resource: "Software Engineering at Google (Titus Winters, Tom Manshreck, Hyrum Wright, eds.), ch. 8 (Leading at Scale)"
---

Grove defines a manager's output as **the output of the organization under
her supervision plus the output of neighbouring organizations under her
influence**. Her own activities (gathering information, deciding, nudging,
teaching) are not output. They matter only through what they change
downstream. Applied to someone directing agents, a person or an orchestrating
agent, the measure is what the fleet ships, not how much of the work the
director did personally.

Grove writes the relation as an equation:

> Managerial output = L1 × A1 + L2 × A2 + …

Each activity A raises the group's output by an amount set by its leverage L.
The director's productivity rises in three ways: do activities faster, raise
the leverage of each activity, or shift the mix toward higher-leverage
activities. Grove's summary: the art is choosing, from many activities of
seemingly equal weight, the one to three that give leverage well beyond the
others.

Grove names three sources of high leverage, each with a direct reading for
agent work:

- **One action affects many workers.** Robin, who defined in advance what
  each stage of annual planning needed and who owned it, shaped the work of
  about two hundred people. Grove stresses that this leverage depends on
  timing: done in advance it is large, done as a later rescue it is small.
  For agents the equivalent is a standing instruction, a tool or a check set
  up once and read by every run.
- **A brief action shapes behaviour for a long time.** Grove's example of a
  one-time mechanical aid (a tickler file) has "very, very high" leverage
  because it keeps paying. A single well-placed correction written into an
  agent's environment works the same way, which is the argument for
  [fixing the environment rather than the output](../instructions/fix-the-environment-not-the-output.md).
- **One supplier of key knowledge affects a large group's work.** The person
  holding the critical facts has outsized influence. For an agent fleet that
  is whoever writes the shared context the agents work from.

Leverage can also be **negative**. Grove's cases:

- **Waffling.** Delaying a decision that others' work depends on: "no green
  light is a red light", and work stops. An agent blocked on a pending
  approval or an unanswered question is idle in exactly this way, which is a
  cost to weigh when placing [approval gates](../harness/human-approval-gates.md).
- **Meddling.** Using superior knowledge to dictate a subordinate's detailed
  actions instead of letting them work it through. Grove's charge is that it
  lowers long-run output; he ties it to the lack of a shared information base,
  without which a delegate can act only on specific instructions, a
  low-leverage mode.

Grove's practical answer to both is to delegate with monitoring (see
[delegation with monitoring](delegation-with-monitoring.md)) and to raise
the delegate's [task-relevant maturity](task-relevant-maturity.md) so the
cheapest supervision style becomes safe.

## Put improvement where the volume is

Grove's observation about performance reviews carries over to review time. Supervisors
tend to spend their effort either justifying a strong rating or writing step-by-step
corrective plans for weak performers, while the strongest people, who do a large
share of the work, are reviewed least for improvement. For a fleet the equivalent is
the agent stream that produces the most output. A small gain there moves the fleet's
total more than a large repair of a low-volume stream, so some review time should go
to improving the busiest agents that are already doing well, not only to fixing the
ones that are failing.

## A director who checks everything is the bottleneck

Marquet's first attempt to share decisions on his submarine failed, and he
went back to personal control: he briefed every event, approved every decision,
took messages at all hours, and caught most errors himself. He describes himself
as "indispensable" and worried about what would happen when he was "tired,
asleep, or wrong". This is the Will Rogers account, and the lesson he draws is
that a unit whose quality depends on one person's attention is capped by that
person's time, and its errors reach the work unchecked whenever that person is
absent or wrong. This is the wiki's application to agents, not a claim the book
makes about them.

Grove's leverage argument points the same way. A director's own checks are one
activity among many, and the ones that matter most are those that change what
the agents do next time. For a fleet, a director who reads every output before
it moves on is the single point of failure in the design. The way out is to move
the checks into the environment the agents work in, through standing
instructions, deterministic checks and inspection stages (see
[inspection at the lowest-value stage](inspection-at-the-lowest-value-stage.md)),
so the director sees the exceptions and a sample rather than the whole stream,
which is the move [governance by exception](governance-by-exception.md) describes.
Marquet's wider claim is that competence cannot rest with one leader; for a fleet
it cannot rest with the director's attention either.

## Protect the work only the director can do

The leading-at-scale chapter describes management as identifying assumptions and resolving trade-offs in ambiguous work, assigning subproblems to owners and adjusting the arrangement after observing results. It favours teams defined by enduring responsibilities rather than one current product, with boundaries that can change as the work changes. A manager who personally completes every accessible task becomes a recurring bottleneck, even if that choice saves time for a single task; the authors advise developing other leaders and reserving time for strategy. They also describe the pressure created when success leads to additional responsibilities without additional people. A possible agent-work adaptation is to review which decisions genuinely require the director, make reversible assignments within verified capability, protect time for shared strategy and stop or defer discretionary work explicitly when capacity is exhausted. Required escalations and safety controls remain in force; the chapter's suggested management ratios are not validated capacity rules for agents.
