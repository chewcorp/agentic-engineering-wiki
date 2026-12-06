---
type: concept
title: Skill and Discipline Scored Apart
description: >
  Score an agent's skill, meaning the quality of what it delivers, separately from its discipline, meaning whether it followed the agreed routine, so that a run that gets the right answer while skipping a required step is seen as a risk rather than as a success.
sources:
  - title: "Management 3.0: Leading Agile Developers, Developing Agile Leaders"
    resource: "Jurgen Appelo, ch. 18 (tips for performance metrics: distinguish skill from discipline; do not rate knowledge or experience)"
---

Appelo separates two things a performance measure can mix up. **Skill** is
about delivering: few build failures, few bugs, a customer accepting the
demonstration. **Discipline** is about following the agreed routine: the task
board kept up to date, meetings started on time, a coverage threshold always met.
He asks that the two be rated separately. A measure that blends them hides the
case that matters most, the skilled worker who does not follow the routine,
and it can punish a disciplined worker whose output is weaker for reasons the
routine does not cover. This is the wiki's application to agents, not a claim
the book makes about them.

## The two scores for an agent

For a fleet of agents the skill score is the quality of the result on the task:
whether the tests pass, whether the change is accepted in review, whether the
output meets its stated completion criterion. The discipline score is whether
the agent did what the director agreed it would: it ran the required checks,
stayed within the scope in its brief, recorded the changes it made, and stopped
at the point where its instructions said to ask.

A run can score high on skill and low on discipline. A correct patch that skipped
the security scan is the typical case. Its output looks good, so an outcome-only
score records a success, yet the next patch from the same routine may ship the
defect the skipped step would have caught. The discipline score is the signal that
flags it.

## Do not score prerequisites

Appelo also refuses to rate knowledge and experience, because those are what a
person brings to the job, not what they deliver. The agent analogue is that a
score should not reward a model's general capability, its size or its context
window, which are prerequisites in the same way. The
[task-relevant maturity](task-relevant-maturity.md) of an agent is measured by
its results on the specific task, not by those attributes.

## Fix discipline in the environment

Appelo's examples of discipline are routines that a team keeps. For an agent, a discipline failure that recurs is better fixed in the harness than
by asking the agent to try harder: make the required check a step the run cannot
skip, as in [verify before done](../harness/verify-before-done.md), and
record the discipline score from the run's trace rather than from the agent's own
report of what it did.
