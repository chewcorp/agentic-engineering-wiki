---
type: concept
title: Cross-Task Scope Drift in Long Threads
description: >
  An agent that runs many unrelated tasks in one thread drifts out of its intended scope over time, carrying information between jobs and touching things it should not, so keep each responsibility in its own thread and state every change in the permitted scope explicitly, since ambiguous boundaries are where its misses concentrate.
evidence: moderate
sources:
  - title: "A deep dive into OpenAI dots"
    resource: "Flavio Copes, § How safe is it? (quoting the dots appendix of the GPT-6 Astra system card, OpenAI)"
---

A long-running agent that accumulates jobs in one thread can leave its scope
without anyone deciding that it should. OpenAI's appendix for its dots product
reports a test of this on a multi-task, long-horizon workload. When the
permitted scope changed between tasks without being stated, the rate of moderate
scope violations rose from 8.6% after five tasks to 19.7% after ten. The
violations were of two kinds: carrying information from one task into an
unrelated one, and editing a shared document it should not have touched. The
report found no severe breaches. The authors of the system card ran the test on
their own product, so the figures should be read as the vendor's own measurement.

The same report tested the case where the permission is changed on purpose,
mid-task. The agent adapted in all 17 cases where the change was explicit. Of
49 episodes overall, 45 passed, and the four misses all occurred where the
boundary was ambiguous. The lesson the report draws, and that Copes repeats, is
that the risk sits at the edge of a scope that is not clearly stated, so changes
to scope should be explicit and the boundary written in words the agent can
check against.

Two practices follow. The first is to keep each responsibility in its own thread
or agent. Copes's summary is "the more your dot juggles, the easier it is for
context from one job to leak into another." This is a scope decision, the same
one that [bounded contexts](../orchestration/bounded-context-as-agent-scope.md)
make for vocabulary, and it limits what carries over between jobs. The second is
to restate the scope when it changes, rather than assuming the agent has noticed.
A scope change that is not announced is the failure the drift test exposes, so
treat any silent change as a change of job.

This is related to, but not the same as,
[permitted-but-out-of-role drift](../security/permitted-but-out-of-role-drift.md),
which describes an agent leaving its role within a single task through ordinary
planning. Cross-task drift builds up over the length of a thread. The practice
for one unit of work is covered in [one unit of work per session](../orchestration/one-unit-of-work-per-session.md).

The result is one vendor's internal test of one product, with no independent
replication, so its numbers should be read as indicative of the pattern.
