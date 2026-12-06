---
type: concept
title: Recheck an Approved Action Against Drift
description: >
  A human's review of an agent's proposal is valid only for the world the agent saw, so the harness re-runs its deterministic checks when the approval is used and refuses to execute an approved action whose underlying state has moved beyond the bounds the approval assumed.
evidence: weak
sources:
  - title: "From Capabilities to Responsibilities: Designing contract-bound AI agents for high-stakes execution"
    resource: "Artur Huk, O'Reilly Radar, § Human-Over-The-Loop—autonomy at scale (Frozen Context + JIT)"
---

A reviewer who checks a proposal should judge it against the same data the agent
used. Otherwise the review audits one world while the action runs in another.
Huk's design therefore freezes the agent's working context at the moment it
decides, and shows the operator that exact snapshot. This avoids a time-of-check
to time-of-use gap at the review step.

The gap reopens later. An operator may take minutes or hours to decide, and
the world keeps moving in that time. Huk's design handles this in a second
step. When the operator chooses to override at time T1, the override does not
run directly. It passes through the runtime's just-in-time verification gate,
which checks the proposal against current state. If reality has drifted beyond
the contract's drift envelope since the snapshot, the runtime rejects the
override instead of executing an intent that was valid against stale state.

This is a different property from [durable approval state](durable-approval-state.md).
Durable state keeps an approval in force across a crash or restart. A drift
recheck asks whether the approval still describes the present world. A
persisted approval can be perfectly durable and still be stale.

An implementation needs three things. The approval should record which state it
relied on, for example a fingerprint or a snapshot identifier. The execution
step should compare the relevant fields against current state, using the
tolerance that the contract defines. On mismatch, the action should return to
review, not execute. That keeps the approval bound to the fixed payload that the
approver saw, as [agent persuades the approver](../security/agent-persuades-approver.md)
requires, and it fits with the ordering in [the effect sandwich](../orchestration/effect-sandwich.md),
where the external effect sits after the last check.

The drift envelope is a design choice, and the source gives no values. A
tolerance that is too tight sends routine approvals back for review. A
tolerance that is too loose executes against state the reviewer never saw. The
evidence is one practitioner design proposal without measured results.
