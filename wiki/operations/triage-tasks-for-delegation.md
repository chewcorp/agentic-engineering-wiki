---
type: concept
title: Triage Tasks for Delegation
description: >
  Before assigning a task to an agent, judge its verifiability, reversibility, criticality, contextuality and subjectivity, because these set how much trust the delegate needs, how many firebreaks the action needs and how much oversight the director must keep.
evidence: weak
sources:
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §2.2 Aspects of Delegation (Task characteristics)"
  - title: "Team Topologies, Second Edition"
    resource: "Matthew Skelton, Manuel Pais, ch. 3 (Team-first thinking: classifying each domain as simple, complicated or complex; a complex domain should not share a team with other domains)"
---

Whether a task suits delegation to an agent depends on the task as much as on the
agent. The framework lists eleven characteristics of a task. Five of them decide
most of what the director has to arrange, and a triage before assignment can
check them.

- **Verifiability.** How hard and costly it is to validate the outcome. A task whose
  result can be checked automatically, such as a formal proof or a test suite, can
  be delegated with little trust in the delegate. A task that is hard to check, such
  as open-ended research, needs a more trusted delegate or expensive review. This is
  the reason for [delegating only verifiable units](delegate-only-verifiable-units.md).
- **Reversibility.** Whether its effects can be undone. Drafting an email or flagging
  a record is reversible. Sending an email, executing a trade or deleting a database
  is not. The framework says irreversible tasks need stricter firebreaks and steeper
  authority gradients, which the wiki covers as
  [reversible agent actions](../harness/reversible-agent-actions.md) and
  [human approval gates](../harness/human-approval-gates.md).
- **Criticality.** How much a failure or a poor result costs. Criticality raises
  the level of inspection in [inspection at the lowest-value stage](inspection-at-the-lowest-value-stage.md)
  and the amount of monitoring the director must keep.
- **Contextuality.** How much external state and history the task needs, and how
  sensitive it is. High-context tasks widen the privacy surface. Context-free tasks
  can be split off and given to less trusted delegates.
- **Subjectivity.** Whether success is a matter of taste or of fact. A subjective
  task, such as a design, needs a person to say what counts as good, with iterative
  feedback. An objective task can be governed by a binary check.

The point of the triage is to set the controls before the work starts. A task that
is hard to verify and irreversible should be assigned narrowly, reviewed before it
acts, and kept away from delegates whose trust is unproven. A task that is
verifiable, reversible and low in criticality can be given more latitude, as the
[atomic or open-ended choice](atomic-versus-open-ended-delegation.md) allows. The
triage is a judgment on the task, while [task-relevant maturity](task-relevant-maturity.md)
is a judgment on the delegate, and both are needed for each assignment.

The framework lists these characteristics as dimensions of delegation use cases.
It does not score them or test how well the triage predicts outcomes, so the list
is a checklist from one paper, not a validated instrument.
