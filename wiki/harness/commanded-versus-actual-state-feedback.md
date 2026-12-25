---
type: concept
title: Commanded State Is Not Actual State
description: When a decision depends on a material state change, make the actual state reachable and verify it independently of command acceptance.
sources:
- title: 'Engineering a Safer World: Systems Thinking Applied to Safety'
  resource: 'Engineering a Safer World: Systems Thinking Applied to Safety (Nancy G. Leveson), ch. 11 (secs. 11.6-11.7)'
evidence: strong
---

In Leveson's tank-overflow case (*Engineering a Safer World*, ch. 11), the control-room panel showed the fill valve as closed while it stood open. The panel displayed only that a close signal had been sent: there was no valve stem position monitor, so nobody in the control room could distinguish "I commanded closed" from "it is closed." She notes similar designs had confused operators at Three Mile Island. The error here is structural: the feedback the interface gives must be about the effectuated state of the world, not about the message put into it.

By analogy, a harness may report that a write was accepted or a deployment requested while the actual state still differs. When that difference matters to a decision, check the resulting state before proceeding.

The second half of the rule is observability rather than existence. In the same accident the tank's level trend data were *available* in the system but not *observable* to the working operator: reading them required special actions he had no reason to take, while he handled critical alarms on other units. Make decisive state information easy to reach at the time of the decision. In a time-critical workflow it may need to appear directly on the working surface.