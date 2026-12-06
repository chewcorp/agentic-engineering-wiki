---
type: concept
title: Transitive Monitoring by Attestation
description: >
  When work passes through an intermediary agent to a sub-delegate, the director monitors the intermediary's ability to monitor the sub-delegate, relying on signed summary reports from the intermediary, and only as far as that intermediary's own monitoring has been verified.
evidence: weak
sources:
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §4.5 Monitoring, Axis 5 (Topology and transitive monitoring)"
---

A delegation chain runs A to B to C. A has a contract with B and B has one with
C, but A has no contract with C. A may be unable to watch C directly, or
as closely as B does. B may not want to reveal its own supplier to its client,
and each link may have its own privacy limits. The framework calls this the
problem of transitive monitoring.

Its practical answer is to have A monitor B's monitoring. B watches C, writes a
summary of the sub-task (for example, that it is complete, with a quality score
and the resources it used), signs the summary, and sends it to A inside its own
regular status update. In the framework's words, "Agent A does not monitor C
directly, but instead monitors B's ability to monitor C."

Two conditions make this safe to rely on. The first is that A trusts B's
verification, which the framework proposes to secure by having B's monitoring
processes certified by a trusted third party. Without that, A is holding a signed
claim from an agent it has no independent reason to believe. The second follows
from the same concern. A summary that B writes is still a self-report, and an
agent whose own state is in doubt cannot be relied on to diagnose itself
([external supervisor over self-diagnosis](../orchestration/external-supervisor-over-self-diagnosis.md)).
Signing proves who wrote the summary, not that it is accurate.

A director should therefore treat attestation as a way to reach past an
intermediary, not as a substitute for the director's own checks. Where a sub-task
matters, the director should still ask for the outcome itself, as
[outcome versus process monitoring](outcome-versus-process-monitoring.md)
describes. The structural side, where B routes work to C and every supervisor
on the route is a place a fault can sit, is covered by
[hierarchical supervision](../orchestration/hierarchical-supervision.md).

The framework proposes this as a design for a future agentic web, with its
cryptographic and certification details left open. It is a conceptual proposal in a
preprint, and the note reports no implementation or measured outcome.
