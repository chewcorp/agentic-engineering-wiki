---
type: concept
title: Training Is the Director's Job
description: >
  Raising an agent's competence through its standing instructions is among the
  highest-leverage things its director can do, and the director should do it
  personally, as a continuing process tied to how the work is actually done,
  including teaching the agent to recognise when conditions have gone wrong.
sources:
  - title: 'Management 3.0: Leading Agile Developers, Developing Agile Leaders'
    resource: 'Management 3.0: Leading Agile Developers, Developing Agile Leaders (Jurgen Appelo), ch. 4 (dump indexed as ch. 11)'
  - title: "High Output Management"
    resource: "Andrew S. Grove (1983, 2015 ed.), ch. 16"
  - title: "Observability in the AI-Native Era"
    resource: "Hilliary Lipsig, Andreas Grabner, Robert Rati, ch. 6 (framing the agent as apprentice)"
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 19 (continually and consistently repeat the message)"
---

Grove argues that managers should train their own people rather than leave it
to training specialists. His premise is that a manager's output is the output
of the organization, and of the two levers on individual performance,
motivation and capability, training is the one that builds capability. For a
director of agents the motivation lever does not apply; capability is the lever
that is left, and an agent's capability on a task is set largely by what it is
given to read: its standing instructions, skills and examples. Writing those
is this note's sense of training.

## Why it is high leverage

Grove's arithmetic: four lectures cost him about 12 hours to prepare; ten
students work about 20,000 hours the next year; a 1% improvement returns about
200 hours for 12. He attaches the caveat that this holds only if the training
addresses what the learners actually need to do their jobs better. A standing
instruction read by every run of an agent compounds the same way (see
[managerial leverage](managerial-leverage.md)).

## Why the director, not a proxy

- **It must match practice.** Canned courses taught by outsiders often fail
  because they teach something other than how the organisation really works;
  Intel's academic career-planning course clashed with its free-market
  practice and demoralised its students. Generic agent instructions copied
  from elsewhere carry the same risk.
- **It must be a process, not an event.** Training should be systematic and
  scheduled, "not a rescue effort summoned to solve the problem of the
  moment." Grove's own pairing is with the
  [scheduled review](scheduled-review-cadence.md) where gaps surface.
- **It must come from a practising authority.** Only someone who does the work
  knows what to teach. Grove warns that "much deeper knowledge of a task is
  required to teach that task than simply to do it": skills you do in your
  sleep are hard to put into words, and you will be tempted to pile on
  background until the objective is lost. Writing an agent's instructions
  exposes the same tacit gaps.

## Teach the signs of trouble

Grove's costliest case was an ion-implanter operator trained in the basic
skills but not taught to recognise an out-of-tune machine. It drifted, she
kept running it, and over $1 million of nearly finished wafers were scrapped.
Teaching the operating steps is not enough; the learner also has to know the
signs that conditions are wrong. For an agent that means stating the symptoms
that should make it stop and escalate, which is the trigger
[autonomy bounded by the prepared envelope](../harness/envelope-bounded-autonomy.md)
depends on.

## Repeat the message until the work shows it

Marquet's crew had been told the new way of working many times and still acted on
the old one, because they pictured the new practice as a description of something
they already knew. For an agent the test is what its output shows, not whether the
instruction was read. If the agent keeps reproducing an old pattern, such as a
convention the codebase used to have, the message has not landed, and the fix is
to state it again in the standing material and to correct the existing examples the
agent copies, rather than to assume it was understood once. Marquet's own reminder
was a poster that repeated one instruction in every frame. For agents, that repetition
belongs in the standing instructions, where every run reads it.
## How to start

Grove's steps that transfer:

- List what needs teaching, from trivial facts (the restaurant's lost liquor
  licence, which the untrained reservations clerk never passed on) to the
  values and objectives of the group, which are what let a delegate decide as
  the director would (see [task-relevant maturity](task-relevant-maturity.md)).
- Start very small: one short course on the most urgent subject.
- Treat the first version as a throwaway and try it first where mistakes
  cost little; Grove gives his first run to his more knowledgeable
  subordinates, who will not be confused and whose critique improves it.
- Expect the teacher to learn most: building the course sharpens the
  director's understanding of the work.

## The apprentice cycle

Lipsig, Grabner and Rati frame a new operations agent the same way: as an
apprentice to be trained into a master. The cycle is to give it tools for
the data it needs, give it written guidance for the bigger tasks, then
measure its results, refine the instructions and feed back until it is
competent. Before the first run they ask four questions the director has to
answer, because an untrained agent cannot: how the agent knows which data
to query (whether a "problem" means a log line, a metric or a platform
concept), how to stop inefficient queries from running up cost (often by
[giving it use-case-specific tools](../harness/use-case-specific-query-tools.md)),
how to keep it away from confidential or irrelevant data, and how to stop
that data leaking to the other systems it talks to.

Once training is under way, the trigger for each new lesson is usually a
correction given more than once, which is
[a repeated correction becoming a skill](../instructions/skill-as-repeated-correction.md).


Appelo's Management 3.0 (ch. 4) reaches the same narrowing from the management side. Citing Buckingham and Coffman's First, Break All the Rules, it names four core activities of the manager as a catalyst: select people, set expectations, motivate them and develop them. Read for a director of agents, three of the four transfer and are owned elsewhere in this wiki — selecting the delegate (periodic delegate reselection), agreeing what the work must deliver and on which terms (results-over-methods assignment), and developing competence (this note) — while the fourth does not. Motivation, as that chapter defines it, is the activation or energization of goal-oriented behaviour: a state of a person's mind that a manager can encourage but not produce on demand, because there is nothing to program. Appelo’s account concerns human motivation. A director can shape an agent’s work through standing instructions, the brief and the harness, within the limits of the model and runtime. Appelo's chapter also records that process-maturity frameworks such as CMMI contain no people-management areas, which the SEI had to publish separately as the People CMM; the observation matters here as a scope reminder that building the agent's competence is a distinct work stream with its own owner, not a by-product of the frameworks that route and evaluate its work.