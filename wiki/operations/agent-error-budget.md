---
type: concept
title: Agent Error Budget
description: >
  Give an operating agent its own service-level objectives for helpfulness
  and safety, let safety violations spend an error budget, and downgrade the
  agent from autonomous action to human-approved advice automatically when
  that budget, or the budget of the service it acts on, runs out.
sources:
  - title: "Site Reliability Engineering: How Google Runs Production Systems, 2nd Edition"
    resource: "Beyer, Jones, Leng, Huska, Petoff, Murphy (eds.), ch. 21 (Complexity, Scale, and Risk; The Safety and Reliability of AI Solutions)"
---

The second edition of Google's SRE book argues that an agent working in
production should be supervised the way a service is: with objectives, a
budget for failure, and an automatic response when the budget is spent. The
motivation is scale. A person following an ambiguous process makes a few
mistakes before someone notices; an agent applies the same process across
all of production, so the authors warn that "even a 1% error rate can
quickly lead to catastrophic impacts". Probabilistic behaviour has to be
managed as a rate, not caught case by case.

The mechanism borrows the service error budget, where an availability
objective (say 99.9%) leaves a budget of failure that governs how fast
changes may ship. For an agent:

- **A helpfulness objective**, for example 95% of its suggestions accepted
  by the humans who review them, measures whether it is worth running.
- **A safety objective** counts violations of its safety constraints.
  Violations spend an "AI error budget".
- **Performance objectives** cover the work itself, for example the latency
  of producing a mitigation proposal during an incident.
- **Exhausting the safety budget pauses autonomy.** The agent drops
  automatically to human-in-the-loop advisory mode until the budget
  recovers, and the event is treated like any other service degradation.

The same switch runs off the target service's budget too: when a service
has spent its own error budget, the agent acting on it is downgraded from
autonomous execution to advice, because that service can no longer absorb
an agent's mistake. Both rules turn [task-relevant
maturity](task-relevant-maturity.md) into a control loop. Autonomy is
granted on demonstrated performance and withdrawn on measured failure,
without waiting for a person to notice and decide, and the downgrade is one
rung of a pre-planned [degradation
ladder](../orchestration/degradation-ladder.md).

The budget is only as good as its counts, which come from the same
production record as the [eval and monitoring
loop](../evaluation/eval-monitoring-feedback-loop.md). Pair the helpfulness figure with
its counter-indicator, as with any [leading
indicator](leading-indicators.md): a high acceptance rate can mean
reviewers have stopped reading. The authors also feed every correction and
violation back into prompts and models, so the budget is the measuring end
of a loop whose other end is [training the
agent](training-is-the-directors-job.md).
