---
type: concept
title: Delegation With Monitoring
description: >
  Delegating work to an agent leaves the director responsible for the result,
  so delegate with an agreed objective and a shared base of context, then
  monitor with quality-assurance rules: check early drafts, sample at a rate
  set by the agent's record on that task, and spot-check details at random.
sources:
  - title: "High Output Management"
    resource: "Andrew S. Grove (1983, 2015 ed.), ch. 3 (Delegation as Leverage)"
  - title: "High Output Management"
    resource: "Andrew S. Grove (1983, 2015 ed.), ch. 12 (delegating versus abdicating)"
  - title: "Observability in the AI-Native Era"
    resource: "Hilliary Lipsig, Andreas Grabner, Robert Rati, ch. 10 (Evolving trust; A trust framework was born)"
  - title: "AI Agents"
    resource: "AI Agents (Koenigstein), ch. 7, Monitoring Your Agents (Table 7-2 and the monitoring-granularity sidebar)"
---

Grove's rule is short: **"Delegation without follow-through is abdication."**
Handing a task to someone does not hand off responsibility for it, and
monitoring is the only practical way to make sure of the result. He separates
monitoring from meddling: monitoring checks that the work is proceeding as
expected; meddling takes the work over (see
[managerial leverage](managerial-leverage.md)). The same holds when the
delegate is an agent: whoever dispatched the work still owns what ships.

## Preconditions

Delegator and delegate need a **common information base** and a **common set
of operational ideas** about how to solve problems. Grove notes this
condition is often unmet, and without it the delegate can act as a proxy only
on specific instructions. Transmitting objectives, priorities and preferred
approaches is, in his words, the key to successful delegation. For an agent
that means the objective, the [completion criterion](../instructions/completion-criterion.md)
and the house preferences are written down before dispatch.

Grove also warns against **insincere delegation**, handing over a task while
keeping hold of it (his pencil experiment), which he says carries large
negative leverage. Keeping a task is fine if it is a conscious decision.

## What to delegate

Grove's advice runs against instinct: delegate **the activities you know
best**, because those are the ones you can monitor well. The transfer to
agents is to hand them first the work whose good and bad outputs you can
recognise quickly.

## Monitoring as quality assurance

Grove applies production quality-assurance principles to monitoring:

- **Inspect at the lowest-value stage.** Review the rough draft of a delegated
  report, not the polished final, so a basic problem with the content is found
  before more work is built on it. For agents: review the plan or the first
  slice before the full change. This is the production rule in
  [inspection at the lowest-value stage](inspection-at-the-lowest-value-stage.md).
- **Vary the sampling rate by delegate and task.** Monitor a newly delegated
  task more and a familiar one less, and base the rate on experience and past
  performance on **that specific task**, not on general ability. Reduce
  monitoring as performance improves. This is
  [task-relevant maturity](task-relevant-maturity.md) applied to review.
- **Go into detail at random.** Check details often enough to confirm
  satisfactory progress. Checking every detail is like testing 100% of a
  factory's output.
- **Sample failures fully and successes partly, and go back to full when
  conditions change.** Koenigstein's rule for an agent's traces is the same
  rule written as numbers: keep every trace in development and test; in
  production keep every failed run but only about 10 to 25% of successful
  ones, enough to still see reasoning drift; and return to 100% during an
  incident or after a major architectural change. The return to full
  sampling is the monitoring side of tightening supervision when the
  environment changes.

## A worked trust ladder

Lipsig, Grabner and Rati's case study shows the sampling rate coming down in
practice, one task at a time. Their fictional company's working group
generalised what its teams did into three phases per task:

1. **Experiment.** Dry-run the agent outside production, build a benchmark
   for the task, and set a team-specific score threshold for readiness.
   Start with a low-risk, high-value task and decide how much access the
   agent gets.
2. **Trust.** Review every suggestion against the threshold, adjust the
   agent's knowledge or prompts, and test on production data until
   confident; then let suggestions for that task apply without review.
3. **Verify.** Replace per-suggestion review with scheduled after-the-fact
   review, its cadence set by volume and criticality and loosened as trust
   holds. The SRE team's cadence went from every change to daily, every
   other day, weekly and finally almost nothing, with alerts on applied
   changes throughout. Then pick the next task and start again.

Two details make the ladder work. Accuracy was defined operationally, as a
suggestion accepted without modification, with a target of 80%, so the
threshold was countable; it is the same measure as the helpfulness
objective in an [agent error budget](agent-error-budget.md). And review had to be consistent across a team:
when some developers scrutinised suggestions and others accepted them
blindly, the record of the agent's performance meant nothing until the
practice was made uniform.

## Delegating decisions

When the delegate makes a decision, Grove monitors the decision process, not
the decision itself. Intel's capital approval asks the requester to think the
case through, and reviewers then ask specific questions: convincing answers
mean approval. That tests the quality of the thinking without redoing it. For
an agent asking for approval of a consequential action, the transfer is to ask
for its reasoning and evidence and probe that, which is where a
[human approval gate](../harness/human-approval-gates.md) earns its cost.
