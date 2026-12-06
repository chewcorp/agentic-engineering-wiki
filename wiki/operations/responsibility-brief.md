---
type: concept
title: Responsibility Brief
description: >
  Hand an agent a standing responsibility rather than a one-off request by saying what should stay true over time, which sources to read, what deserves the director's attention, and what it must not do yet, then correct its first result before widening the job.
evidence: weak
sources:
  - title: "A deep dive into OpenAI dots"
    resource: "Flavio Copes, § Give it a responsibility, not a request"
---

A chat request asks for an answer once. A responsibility asks for something to
be kept true over time. Copes, describing a personal agent he set up, puts the
difference this way: "you describe something you want kept true over time,
point it at the sources, and tell it when to bother you." The brief that
hands over a responsibility should answer four questions:

1. **What should stay true or get done?** The outcome is stated as a state of
   the world or a standing summary, not as a single action. Copes's example
   keeps a summary of user reports current as new ones arrive, rather than
   producing one report.
2. **Which sources should it read?** Naming the inputs bounds what the agent
   looks at and makes the result checkable against the same inputs.
3. **What deserves attention?** The brief sets the thresholds for when the
   agent should bring something to the director, such as a problem that affects
   many people, not every item it sees.
4. **What must it not do yet?** The brief names the actions the agent must
   leave alone. In Copes's example the line is "Don't reply to anyone."

The four questions are a fuller version of the objective and shared context that
[delegation with monitoring](delegation-with-monitoring.md) asks for. The
difference is duration. A responsibility outlives one run, so its brief has to
say when to act and what counts as trouble, and the agent is expected to keep
its output current instead of starting afresh. This is the shape that
[stateful task agents](../harness/stateful-task-agents.md) take when they are
bound to one work item.

Copes adds a rule for a fleet of responsibilities: each job should have one owner.
He does not want two agents doing the same job, and he says he would rather
"have one agent own each job." Two owners of one responsibility produce
duplicate or conflicting output and spend twice. The rule is the agent-level
form of [single-threaded writes](../orchestration/single-threaded-writes.md),
which allows only one actor to write to a given piece of state. A brief should
therefore name the responsibility and check that no other agent already holds it.

The first result is a test of the brief, and it should be corrected before the
job grows. Copes's agent reported that "can't log in" was really two problems,
a password-reset email that never arrived and a Google login that redirected
to a blank page. He asked for them to be split and the summary kept current from
then on. The correction is a signal about the brief, so the director should fix
the brief as well as the output. The same goes for the standing instructions
the agent will rely on in later runs ([training is the director's job](training-is-the-directors-job.md)).

The prohibition in question 4 needs a caveat. The wiki's guidance is that a
negative instruction can make the forbidden behaviour more likely, so a
prohibition is best kept as a hard guardrail and paired with a positive target
([negation in agent instructions](../instructions/negation-in-agent-instructions.md)).
A brief that says "don't reply to anyone" is therefore only half of the control.
The other half is enforced outside the prompt: an outbound action should be
blocked by the harness, not by the agent's compliance, through
[human approval gates](../harness/human-approval-gates.md) or
[layered agent permissions](../security/layered-agent-permission-stack.md).

Copes reports this from his own use, with one agent on one set of sources. He
does not measure how often a brief held over a long run, so the evidence is
weak and the guidance is a practice rather than a result.
