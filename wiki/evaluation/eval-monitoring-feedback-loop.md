---
type: concept
title: Eval/Monitoring Feedback Loop
description: >
  Couple an agent's offline eval suite and its production telemetry in both
  directions: eval scores should predict what production shows, and
  production failures that matter to the agent's purpose should come back as
  eval cases.
sources:
  - title: "AI Engineering: Building Applications With Foundation Models"
    resource: "AI Engineering: Building Applications With Foundation Models (Chip Huyen), ch. 10"
  - title: Demystifying evals for AI agents
    resource: "Demystifying evals for AI agents (Anthropic), Evaluating research agents"
  - title: Observability Engineering
    resource: "Observability Engineering, 2nd ed. (Majors, Fong-Jones, Miranda), ch. 21"
  - title: "AI Agents"
    resource: "Nicole Koenigstein, ch. 8, Observing Agents in the Wild: Post-Deployment Evaluation"
  - title: "Site Reliability Engineering: How Google Runs Production Systems, 2nd Edition"
    resource: "Beyer, Jones, Leng, Huska, Petoff, Murphy (eds.), ch. 21 (Eliminating toil; Case study: AI Operator)"
---

Offline evaluation and production monitoring have the same job: catching
failures, regressions, and drift before they hurt users. The difference is
only where in the lifecycle each one runs. Treat them as one loop rather than
as separate pre-deploy and post-deploy stages:

- **Eval scores should predict production.** If the suite passes a change and
  monitoring then catches a regression the suite could never have caught, the
  blind spot is in the eval suite, not just in monitoring. This is the
  production-side test of whether your
  [offline evaluation proxies](offline-evaluation-proxies.md) actually track
  the target.
- **Production failures become eval cases.** Promote real traces into eval
  fixtures. A failure found in telemetry, or a rejected agent proposal,
  becomes tomorrow's [regression case](capability-vs-regression-evals.md), so
  the same class of failure is caught before the next deploy. Promote the
  failures that matter to the agent's purpose, not every one: a finding that
  was correctly declined doesn't earn a test because someone can write one
  that fails (the wiki's own limit, for the reason given in
  [decide whether a lasting fix is warranted](../operations/decide-whether-a-lasting-fix-is-warranted.md)).
  Prune fixtures that no longer reflect real usage. This is the continuous form of
  [mining real usage for eval samples](eval-sample-sourcing.md).
  Google's SRE book wires two such triggers into operating agents. When a
  person reopens a ticket an agent resolved, the ticket enters evaluation,
  which works out why the fix failed and retunes the playbook the agent ran.
  And its AI Operator's evaluation framework compares the agent's actions on
  past incidents with how human experts handled them ("golden data"), with an
  LLM judge writing a critique and a suggested fix for each misdiagnosis.

**Expect a drop on first contact.** A suite built before launch usually
scores sharply lower once real traffic arrives. Generic public benchmarks
mislead in the same way: an agent can score well on them and still fail its
actual users. Track eval pass rate as a service-level indicator, and rerun
the suite against the history of past cases after every prompt, harness, or
model change. That rerun is the main defence against the
[silent model swaps and prompt edits](harness-drift-awareness.md) that change
behaviour without a code diff.

**Collect the signals that become cases.** Koenigstein's point is that
before deployment you control the variables and after it they control you,
so the loop depends on collecting the right production signals. Her list,
read for what each feeds back:

- **Latency and token cost**, broken down by model call, workflow step,
  session and user, which expose slow tools and runaway loops (the case for
  a [session budget circuit breaker](../harness/session-budget-circuit-breaker.md)).
- **Tool-usage patterns**: frequency, order and appropriateness of calls,
  because many failures arise in the tool interaction rather than the final
  answer.
- **Execution traces** across the agent runtime, tool servers and external
  APIs, which locate the failing step.
- **Sessions**, grouping traces into multi-turn flows, which reveal intent
  drift, repeated clarification loops, failed escalations and mid-session
  goal changes that no single trace shows.
- **User segments**, since new users need more clarification and experts hit
  more edge cases; segmenting shows who experiences the failures and keeps
  the eval set representative.
- **User feedback and expert annotation**, alongside the
  [implicit signals](implicit-user-signals-as-failure-proxies.md) users give
  without rating anything; structured labels from
  subject-matter experts become the highest-quality eval cases.

The same production record is the baseline for any change: before shipping
a new model, prompt or architecture, check that it performs at least as
reliably as the current release on what production has shown.

**Change failure rate (CFR) tells you whether the loop works.** CFR is the
share of deploys that need a fix or a rollback. Not knowing your CFR is itself
a sign the system lacks observability. A high CFR doesn't automatically mean
monitoring failed. It can equally mean the eval suite needs rework so that bad
changes are caught before deploy instead of after.

**The human criteria drift too.** Developers' sense of a good or bad output
shifts as they see more real production data (Shankar et al., 2024). Sampled
manual review of production traces therefore stays valuable after automated
graders exist. Automated judges report pass or fail but miss the *why*, and
human reading surfaces new failure modes, such as an agent confidently acting
on a meaning the user never gave. Those findings should flow back into the
eval rubric and into
[recalibrating model-based graders against human judgment](grounding-llm-assessment-in-human-evaluation.md).
Score these production signals at
[episode scale rather than per request](episode-scale-evaluation-vs-request-apm.md).
