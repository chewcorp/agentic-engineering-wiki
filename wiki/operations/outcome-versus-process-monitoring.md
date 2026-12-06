---
type: concept
title: Outcome Versus Process Monitoring
description: >
  Checking an agent's final result tells a director whether the work succeeded, but only tracking its intermediate state and resource use during the work lets the director intervene while it is still running, so the monitoring depth should follow how long, how critical and how much the method matters.
evidence: weak
sources:
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §4.5 Monitoring, Table 2 (Target axis)"
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §6.1 Towards Delegation-centred Protocols (monitoring stream with granularity levels)"
---

Monitoring a delegated task can look at two things. Outcome-level monitoring
checks the result once the work is done: a success flag, a quality score, or
feedback from a trusted reviewer. Process-level monitoring tracks the work as it
happens, through intermediate states, consumption of time and money, and the
methods being used. The framework's monitoring section calls the first
lightweight and the second intensive, and it says process monitoring is
"essential for tasks that are long-running, critical, or where the how is as
important as the what."

The difference matters most for agents because an outcome check arrives after
the fact. A run that loops, stalls or spends its budget in the middle leaves
nothing to grade until it has already stopped. Process monitoring is what lets a
director act on the run itself. The directing work named in this wiki, watching
for stuck or runaway runs and for spend against budget, depends on having
process signals at all. A [session budget circuit breaker](../harness/session-budget-circuit-breaker.md)
or [doom-loop detection](../harness/doom-loop-detection.md) is a harness-side
version of the same idea, and it acts without a person.

Process signals come in two forms, and the framework names both. Direct
observation is explicit: the director or a system polls a status endpoint or
receives events such as "task started", "checkpoint reached" and "resource
warning". Indirect observation infers progress from side effects in a shared
environment, such as files written or commits made. Indirect observation is
cheap and does not depend on the agent's cooperation, but it is less precise,
and it fails when the environment is not fully visible to the director.

Outcome checks keep their place. They are the only check that tells the director
what actually changed in the environment, and the agent's own account of its
progress should not replace them. A transcript can narrate success that did not
happen ([agent eval outcome vs transcript](../evaluation/agent-eval-outcome-vs-transcript.md)),
and a reasoning trace may not reflect what the model actually did
([CoT path correctness gap](../reasoning/cot-path-correctness-gap.md)). So process
signals tell the director when to look, and the outcome tells the director what
happened.

For choosing a depth, the framework's dimensions give a rough rule. Routine,
short, low-stakes work can be checked by outcome and sampled, as
[delegation with monitoring](delegation-with-monitoring.md) does. Long or
high-stakes work needs process signals, and the set of signals is what a
director then watches, paired with the [leading indicators](leading-indicators.md)
chosen for the fleet and the [error budget](agent-error-budget.md) that the
service has agreed to spend.

The source is a conceptual taxonomy in a preprint. It reports no measurements of
which depth catches more failures, so the rule of thumb above is a reasoned
design choice, not a finding.

## Choose how much of the process to see

The framework's proposed monitoring stream for an agent protocol offers graded
levels of visibility: operational status only, then high-level plan updates, then
the reasoning trace, then the full internal state. An overseer subscribes to the
level it needs, and the authors note that the level also controls how much
oversight load the overseer takes on. The proposal is illustrative and was not
tested, but the design choice it names is useful for a director. Set the depth of
the process view per task, and make the depth an explicit setting rather than an
accident of what the harness happens to log. Status for routine work, plan updates
for anything with a checkpoint, and the trace only where a failure must be explained,
since a trace is the most expensive view to read and, as noted above, the least
reliable record of what the agent did.
