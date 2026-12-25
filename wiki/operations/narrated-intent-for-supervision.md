---
type: concept
title: Narrated Intent for Supervision
description: >
  Have an agent narrate its intent, its assumptions and its doubts while it works, so the director can see where the run is heading and step in at the right moment without watching every step, and treat a stated uncertainty as information to act on rather than a failure to hide.
sources:
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 14 (\"A New Ship\": thinking out loud; the language for doubt and uncertainty; monitoring the level of discussion)"
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 11 (\"I intend to ...\": announcing a planned action with its reasons before taking it; the captain's \"Very well\")"
  - title: "Leadership is Language"
    resource: "Leadership is Language (L. David Marquet), introduction"
---

Marquet's submarine crew had a formal language for reporting, and it left no
room for doubt. Reports were certain or they were not made, so a junior officer
who had a hunch said nothing, and the captain could not see the reasoning behind
a manoeuvre until it had already happened. He introduced what the crew called
"thinking out loud": the captain says where the ship needs to be and why, and
the officers say what they are planning, what worries them and what they expect
to happen next. Marquet's reason was that a captain who hears the plan can let
the officer execute it, and needs to step in only when the officer's plan is
wrong. This is the wiki's application to agents, not a claim the book makes
about them.

## What the agent narrates

The narration is a running statement of four things: the intent (what the
agent is trying to achieve on this step, as in a [commander's intent](commanders-intent-for-agents.md)), the next action and why, the
assumptions it is working on, and the doubts it has. Marquet's crew also
reported what they feared and hoped, which for an agent is the same as flagging
the input it has not been able to check.

## Why it lets the director hold back

Marquet found that he stepped in most when his officers were silent, because he
did not know what they would do next. The narration removes that reason to
intervene. The director can let a run continue while the stated plan is sound,
and can stop it at the one line where the plan goes wrong. This is a monitoring
channel, and it sits between [outcome versus process monitoring](outcome-versus-process-monitoring.md):
it shows the intermediate state of the work, without requiring the director to
read every tool call.

The narration is evidence about the agent's reasoning, not proof of it. An
agent can state a plausible intent and then act otherwise, so the director
checks the narrated plan against the actions taken. The
[CoT path correctness gap](../reasoning/cot-path-correctness-gap.md) note makes
the same point about reasoning traces: a stated path can be wrong even when the
answer is right.

## Uncertainty stated, not hidden

Marquet's crew had no language for uncertainty, and that gap was itself a
problem. Phrases such as "I think", "I am assuming" and "it is likely" were the
ones inspectors marked as informal and undesirable, yet they were what the
captain needed to hear. For an agent, the equivalent is a requirement to mark
the assumptions and the unverified parts of its output, and a director who
reads those marks as signal. Hedging is not treated as failure. An agent
that presents a guess as settled gives the director nothing to check, so the
instruction should reward the marked doubt and not penalise it. This is distinct
from [confidence is not authority](confidence-is-not-authority.md): the agent's
stated uncertainty informs the director, but does not change what the agent is
allowed to do.

## Watch the volume of discussion

Marquet monitored how much the officers talked to each other more than what
was said, treating the level of discussion as a gauge of how well the ship was
running. For a fleet of agents, the count of open assumptions, unresolved doubts
or questions raised per run can serve the same role as a
[leading indicator](leading-indicators.md). A sudden fall in stated doubt is
not automatically good, since the agent may have stopped reporting what it
does not know.

## Announce the step before taking it

Marquet's officers used a narrower form of the same practice. A junior officer
who wanted to take a consequential step said "Captain, I intend to ...", gave
the reasons, and listed the checks already made (the water was deep enough,
everyone was below, the watch was certified). The captain answered "Very well"
and the officer acted without asking for permission first. Marquet's point is
about where the initiative sits: "request permission to" leaves the decision
with the superior, while "I intend to" leaves it with the person who will do the
work, and the superior keeps a cheap chance to object. This is the wiki's
application to agents, not a claim the book makes about them.

For an agent, the pattern is a non-blocking announcement before a consequential,
reversible step: the action, the preconditions it has checked, and the concrete
effect (the command, the target, the files touched), with the reason. The
director can say "hold" within a window agreed in advance; otherwise the agent
proceeds. This is cheaper than a [human approval gate](../harness/human-approval-gates.md),
which blocks until a person answers, and it shows the plan before the step, where
the narration above shows it while the step runs.

Two limits apply. The window works only if someone reads the announcements. A
stream that nobody reads becomes the rubber stamp that "Very well" can turn into,
and its review load belongs in the [span of control](span-of-control.md). The
second limit is that an announcement persuades. An agent can write a convincing
reason for a harmful step, which is why an approver should be shown the concrete
effect of the call and not only the agent's rationale ([an agent can persuade its
approver](../security/agent-persuades-approver.md)). Reversibility sets the use:
a short window suits a reversible step, while an irreversible one needs a gate
that blocks, as [reversible agent actions](../harness/reversible-agent-actions.md)
requires.

In a later account, Marquet describes an agreement with his officers to announce what they planned to do rather than wait for a new order. He argues that expecting compliance alone can propagate errors without eliciting independent judgment. This supports testing a supervision format in which an agent announces a proposed action and its reasoning; whether it may proceed remains governed by its explicit authority, not by the announcement. Marquet reports improved outcomes from his command, but this is not evidence of the effect of wording alone.
