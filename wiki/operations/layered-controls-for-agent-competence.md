---
type: concept
title: Layered Controls for Agent Competence
description: >
  Stack an agent's controls as successive fallbacks, from the agent's own standing habits through coaching, verified skill, tools, peer norms and an inspection layer, to the director's ruling, so that a failure which passes every layer is a prompt to ask whether to move, strengthen, simplify or remove a control, or to accept the risk.
sources:
  - title: "Management 3.0: Leading Agile Developers, Developing Agile Leaders"
    resource: "Jurgen Appelo, ch. 18 (seven approaches to competence development, adapted from traffic management: self, coach, tests, tools, peers, supervisors, manager; each a fallback when the one before fails)"
---

Appelo lists seven ways an organisation keeps people doing their work properly,
adapted from the ways traffic is managed. They are used in order, each as a
fallback when the one before it fails. The first is the person's own discipline,
since competence is first a personal responsibility, and the last is the manager,
who leads, sets an example, and rules when someone acts against the organisation's
interest. If a problem passes all seven, the customer or top management pays for
it. This is the wiki's application to agents, not a claim the book makes about them.

## The stack for an agent

Each of Appelo's approaches has an agent form:

- **Self.** The habits the agent carries from its standing instructions, such
  as running the project's checks without being asked. These are the cheapest
  control, since they act before anything goes wrong. See
  [instruction file as operating envelope](../instructions/instruction-file-as-operating-envelope.md).
- **Coach.** Guidance aimed at one skill the agent lacks, kept separate from the
  director, as in [coaching separate from direction](coaching-separate-from-direction.md).
- **Tests.** A check of the skill before the agent is given the task. This is
  where [task-relevant maturity](task-relevant-maturity.md) is established, on a
  narrow first job.
- **Tools.** Signals and guards that steer the run, such as a hook that blocks a
  step, a linter, or an approval prompt. These act during the run rather than
  after it.
- **Peers.** Other agents in the same workflow who apply the shared conventions.
  Peers only help where their failures differ from the agent's, as
  [delegate diversity against correlated failure](delegate-diversity-against-correlated-failure.md)
  notes.
- **Supervisors.** An inspection layer that checks output on the director's behalf,
  such as a [separate evaluator](../evaluation/separate-generator-from-evaluator.md),
  placed where a defect is cheapest to catch (see
  [inspection at the lowest-value stage](inspection-at-the-lowest-value-stage.md)).
- **Manager.** The director's ruling, used when an agent acts against the purpose
  it was given: stop it, contain the damage, correct the instructions, and
  change the environment so the failure does not recur.

## Using the stack

The stack is a set of fallbacks, not a list of checks to run every time. An
agent with a strong record on a task may need only the tools layer, and a new
agent on an unfamiliar task needs the tests and coaching layers first. Which
layers are needed follows the same maturity and criticality judgments as the rest of
the operations pillar.

When a failure reaches the output after every layer has run, the stack let it
through. That isn't by itself a reason to add a layer. First
[decide whether a lasting fix is warranted](decide-whether-a-lasting-fix-is-warranted.md);
accepting the risk is one valid answer. If a fix is warranted, look at the controls
already there: one can be moved earlier, where it is cheaper, or made stronger, or
simplified, or removed if it got in the way. Add a new one when none of those would
have stopped the failure. Appelo's point that the cost lands on the customer if the stack fails
completely is the reason to keep the director's layer from being the only one.
