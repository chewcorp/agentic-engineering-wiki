---
type: concept
title: Instruction File as Operating Envelope
description: >
  A standing instruction file is the first line of governance for an agent,
  so it should declare the agent's role, what it may and may not reach, the
  constraints it works under, its data sources and its output contract, while
  enforced access controls back every boundary it states.
sources:
  - title: "Observability in the AI-Native Era"
    resource: "Hilliary Lipsig, Andreas Grabner, Robert Rati, ch. 5 (instruction files in the internal developer platform); ch. 9 (Building trust in the AI: governance and guardrails)"
---

An agent that has never seen a system knows only what its standing
instructions tell it. Lipsig, Grabner and Rati call the instruction file (an
AGENTS.md or equivalent) the *first line of governance* for an AI system:
before any sensor or reviewer runs, this file is what sets the limits of the
agent's work. They recommend that it declare five things under separate
headings:

- **Role and objective.** Who the agent is acting as and what its task is,
  for example "a site reliability engineer in a Kubernetes environment".
- **Capability boundaries.** What the agent can and cannot do or reach, such
  as whether it has internet access, written out explicitly because an
  agent will otherwise assume whatever its tools happen to allow. For an
  agent on live systems the usual starting line is [read-only, with writes
  by exception](../harness/diagnose-by-default-act-by-exception.md).
- **Constraints.** Security and compliance requirements, for example SOC 2,
  no external network, stripping personal data from anything it writes.
- **Data sources.** Where the evidence lives (the metrics store, log
  pipeline and tracing backend on the cluster) and what metadata the data
  should carry.
- **Output contract.** Where and in what form results go, for example an
  investigation filed in the tracker, or a pull request that follows the
  contributor guidelines.

The authors' practical rules are to structure the file by topic (build and
test instructions as separate headings), to be as specific as a README for a
new human colleague, and to test, adjust and keep the file current. How long
the always-loaded file stays is a separate decision: the envelope can be a
short section that [points into the repository's system of
record](steering-files-as-navigation-pointers.md) for the detail.

The envelope is a [guide, not a sensor](../harness/guides-and-sensors.md). It
states intent, and the agent may still drift outside it, so every boundary
the file states should also be enforced where the agent cannot argue with
it, [at the environment layer first](../security/contain-environment-first.md):
credentials scoped to the declared data sources, network policy that
matches the "no internet" line, and [guardrail files the agent cannot
rewrite](../security/immutable-agent-guardrails.md). The book is explicit
that even a well-tuned agent cannot run fully unattended, and that the
platform must apply the same access-control standards to it as to any other
application and keep it observable enough to show it is behaving safely.
Their governance chapter names the enforcement layers: cloud identity for
the agent, ideally created and retired with the agent itself; middleware
such as Kubernetes role-based access control and admission webhooks; and
AI gateways that intercept prompts before the agent and responses before
they return. Putting a policy in the instruction file is right, but they
call relying on the agent to police itself dangerous. The enforcement
layers also produce the supervision signal: guardrail executions, and
attempts to exceed permission (recorded with whether a user initiated
them), are among the three metrics they rank highest for operations
agents, alongside response accuracy and personal-data leaks.

The envelope also sets what the operator can expect back. The authors note
that an agent's inferences from telemetry are weak when the data lacks
labels and metadata and the agent has no prior exposure to the system; they
become trustworthy only once both gaps are closed and the setup is tuned.
Stating the data sources and their labelling in the file is part of closing
the first gap.
