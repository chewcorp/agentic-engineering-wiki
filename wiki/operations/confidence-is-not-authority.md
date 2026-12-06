---
type: concept
title: Confidence Is Not Authority
description: >
  An agent's self-reported confidence should never, on its own, widen what the agent may do, so the runtime checks each proposal against fixed authority limits and blocks a high-confidence proposal that exceeds them.
evidence: weak
sources:
  - title: "From Capabilities to Responsibilities: Designing contract-bound AI agents for high-stakes execution"
    resource: "Artur Huk, O'Reilly Radar, § Human-Over-The-Loop—autonomy at scale (Uncertainty is not trusted; Confidence ≠ Authority)"
---

It is tempting to let an agent escalate when it is unsure and proceed when it
is sure. Huk's design does use a confidence threshold for escalation, and it
says plainly that the threshold is "a useful heuristic, not a ground truth."
Language models are poor judges of their own uncertainty, so the architecture
does not trust introspection to decide what the agent may do.

Two rules follow. First, escalation is forced when declared confidence falls
below the threshold, and also when a proposal violates a contract parameter that
the runtime can check deterministically. Second, the authority question is
answered by the contract alone. A proposal at confidence 0.99 that exceeds the
contract's authority limit is rejected, because "self-assessed certainty is not
permission." In Huk's phrasing, "the agent may signal uncertainty; the Runtime
decides whether that uncertainty matters."

For a director, the consequence is that authority limits are set in advance and
enforced outside the agent. An agent asked to justify a risky action will
usually produce a fluent justification, and a confident rationale is one of the
things an agent can produce most easily. That is why a check based on the
rationale is weak, and why the approver should see the concrete effect of the
call, as [agent persuades the approver](../security/agent-persuades-approver.md)
explains. Declared confidence can still be useful as a signal for escalation.
Its measurement is a separate problem, covered in [consistency as an
uncertainty signal](../reasoning/consistency-as-uncertainty-signal.md) and in the
caveats on [LLM self-assessment](../evaluation/llm-self-assessment-grading-bias.md).

The evidence is one practitioner design proposal without measured results.
