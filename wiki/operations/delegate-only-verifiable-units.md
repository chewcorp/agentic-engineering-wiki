---
type: concept
title: Delegate Only Verifiable Units
description: >
  Hand an agent a sub-task only when its output can be checked by a test, a formal proof or an explicit criterion, and keep decomposing a task that is too subjective or costly to verify until each unit matches a verification method the director can actually run.
evidence: weak
sources:
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §4.1 Task Decomposition (contract-first decomposition)"
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §6.1 Towards Delegation-centred Protocols (verification policy agreed before execution)"
---

A director can only delegate a result that can be checked. Tomašev and colleagues
make this a binding rule of their framework, which they call contract-first
decomposition. Delegation is conditional on the outcome having a precise
verification. If a sub-task's output is "too subjective, costly, or complex to
verify", the task should be decomposed again, recursively, until each unit of work
matches a verification method that exists, such as a formal proof or an automated
unit test.

The rule turns the question of how to split work into a question of checking. A
task is cut into pieces until each piece has a test, a check or a criterion that
a reviewer can run and trust. Splitting by size or by team alone can leave a piece
whose result has no reliable check, and a director who delegates that piece is
accepting a result they cannot confirm. The rule also fits with the
[completion criterion](../instructions/completion-criterion.md) an agent's
instructions should end on, since a criterion that can be checked is what a
delegated unit needs.

The rule is the director's side of [verify before done](../harness/verify-before-done.md),
which asks the agent to check its own work before it reports completion. A
delegator who has checked the unit in advance does not have to rely on the
agent's report alone, and the check the delegator runs is what makes the agent's
result usable. [Pinned validation contracts](../orchestration/pinned-validation-contract.md)
are one way to fix those checks for a run, so that the rules do not change while
the work is in progress.

Where a unit still cannot be checked, the framework leaves the delegator free to
mark it for human allocation, since delegators decide whether a sub-task needs a
person for oversight. The wiki's version of that choice is in
[human approval gates](../harness/human-approval-gates.md), which place review
before a consequential step.

The source is a conceptual framework in a preprint with no measured effect of
the rule on error rates, so it is best read as a design discipline.

## Agree the evidence before the work starts

The framework's proposed extensions to agent protocols include a verification policy
carried in the task itself. The delegator names the kinds of evidence it will accept
for the result, such as a test log, a signed artifact or a trace, and whether a
validator must sign them. The delegate has to confirm before accepting the task
that it can produce that evidence, and a delegate that cannot should decline during
matching rather than fail later. The authors present this as an illustrative design,
not a tested one. For a director working without a protocol, the same discipline is
a short line in the brief: the evidence the director will accept, and the agent's
confirmation that it can produce it before work begins. A unit whose evidence the
agent cannot produce is one the director has not yet made verifiable, and should be
split again, as the contract-first rule above requires.
