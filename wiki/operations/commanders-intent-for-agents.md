---
type: concept
title: Commander's Intent for Delegated Agents
description: >
  Give a delegated agent one plain statement of the purpose and the end state the work serves, so that it can choose sensible actions when the plan breaks, rather than a full step-by-step plan that only covers the cases its author foresaw.
sources:
  - title: "Management 3.0: Leading Agile Developers, Developing Agile Leaders"
    resource: "Jurgen Appelo, ch. 16 (Commander's Intent, after Heath and Heath, Made to Stick; the difference between vision and mission; a goal as a tool used daily)"
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 12 (giving the solution without its reasoning; alignment with the goal as control is divested)"
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 10 (\"Sled Dog\": a competent junior worker who was unclear what the work was for)"
  - title: "The Art of Action"
    resource: "Stephen Bungay, ch. 3 (Directed opportunism: breaking the alignment-autonomy trade-off; alignment on intent and autonomy over action as two dimensions)"
  - title: "The Art of Action"
    resource: "Stephen Bungay, ch. 3, on von Moltke's 1869 guidance for large-unit commanders (the higher the level of command, the shorter and more general the order; an order contains all, but only, what subordinates cannot determine for themselves)"
---

Appelo borrows the military idea of commander's intent: a short, plain-talk
statement of the goal and the desired end state of a plan, which lets people
at every level align their behaviour without play-by-play orders. The point is
what the subordinate does when the plan no longer fits the ground. He is told
what the work is for, so he can choose. This is the wiki's application to
agents, not a claim the book makes about them.

## What goes in the intent

Two things, kept short enough to remember. The purpose says why the work matters,
and the end state says what must be true when it is done. For a delegated agent,
"migrate the billing jobs so that a failed run can be re-run without
double-charging a customer" gives it something to test each choice against.
"Migrate the billing jobs as listed in ticket 412" gives it only the steps.

The [results-over-methods assignment](results-over-methods-assignment.md) asks for
a desired result, and the intent is what keeps that result meaningful when a
step is blocked. Where the two differ, the intent decides which way to go.

Marquet's worst tactical moment shows the failure this avoids. He worked out
the one position the submarine should reach and told the crew only "we need to
be here at 0600," without the reasons. The ship arrived in the wrong place and
heading the wrong way, because the crew had nothing to reason from when the
contacts changed. For an agent the equivalent is a patch that says what to change
and not why. It works until the code around it moves, and then the agent has no
purpose to adapt the patch to.

## Use it at the point of decision

Appelo's test for a goal is whether people use it daily to judge their actions,
so that they can answer "how does this action help achieve our goal?" The
agent-side version is a check it can run before a consequential step, and the
[narrated intent](narrated-intent-for-supervision.md) is where the director sees that
check during the run. The question is whether this
action moves toward the stated end state, or does it satisfy the letter of a
sub-step while working against the purpose? An agent that cannot answer the
question has been given steps without an intent, and the brief should be
revised.

Appelo distinguishes a vision, a future end state the work aims at, from a
mission, the fundamental purpose that says how to get there.
For a fleet, the director writes the purpose and end state, and each delegate
writes its own mission against it. A delegate's own mission should not replace
the director's purpose. When the two conflict, the conflict goes back to the
director rather than being settled by the agent alone, as
[authority separate from objective](authority-separate-from-objective.md)
requires of a fixed mission.

## Criteria depend on the decision

Appelo rejects a single template for measuring goals, since the criteria that
matter depend on the situation. Pick the few that help the decisions the agent
faces now. Appelo also warns against tying goals to rewards for people. The
agent analogue is a measure the agent is scored on: it may then optimise the
measure as a target instead of using it as a means to the purpose, so the
intent should be stated beside any number the agent is judged by.

## Competence does not supply the reason

Marquet reports a junior quartermaster, recently qualified and willing to work
until he dropped, who began to offer suggestions once he was given the context of
a chart-marking problem. The inconsistency he had been fixing, contour lines
highlighted in yellow on some charts and red on others, came from whichever
marker was to hand. The workers were technically competent and had been working
without knowing what the work was for. Marquet's remedy was to tell them the aim
and to make the conventions consistent, so that one colour meant one thing to
anyone reading a chart. This is the wiki's application to agents, not a claim the
book makes about them.

The agent version of the case is a run that does each step correctly and still
produces an output the director does not want, because the step list never said
what the output was for. The intent is the part of the brief that says why, and
the shared conventions, such as a fixed term for a state or a standard label for
an output, are what stop each agent reading the same signal differently. The
[shared language glossary](../instructions/shared-language-glossary.md) is where
those conventions usually live.

## Alignment on intent is what makes autonomy safe

Bungay argues that the usual picture of alignment and autonomy as a single trade-off
line is wrong. Most managers, on seeing that subordinates act on their own
judgment and drift from the plan, add detail and controls, which gives up some of
both. Moltke's answer was to treat them as two dimensions. Alignment is reached
around intent, which is what is to be achieved and why. Autonomy is granted over
actions, which is how it is done. In Bungay's words, the more alignment you have,
the more autonomy you can grant, because the one enables the other. This is the
wiki's application to agents, not a claim the book makes about them.

For a director this moves the work from the steps to the purpose. The brief spends
its words on intent, and in return the delegate gets latitude over the actions that
serve it. A brief that contains only steps offers no alignment to build on, so the
only way to keep the work on course is more control, which is the trade-off the
argument rejects. Bungay also notes the effect at the level of the organisation: a
delegate that shares the intent can correct course while it executes, so that
strategy and execution are not separate stages.

## How much to write

The intent is also a limit on the length of the brief. Von Moltke's guidance for
commanders of large units, as Bungay reports it, has two parts. The higher the
level of command, the shorter and more general the order, with detail added at
each level down. And an order should contain all, but only, what the subordinate
cannot determine for itself. Moltke also warned that a leader who believes that
continual personal intervention makes a positive difference is usually deluding
himself, since it multiplies his own work beyond his capacity. For a director the
test for each line in a brief is whether the delegate could have worked it out from
the intent and its own context. If it could, the line costs attention and adds a
point of conflict with the real situation, and it should go. This is the wiki's
application to agents, not a claim the book makes about them.
