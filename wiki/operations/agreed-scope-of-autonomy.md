---
type: concept
title: Agreed Scope of Autonomy
description: >
  OpenAI's Model Spec keeps an agent strictly within a scope of autonomy that names its sub-goals, side effects and pause points and has an ending condition, and does not let it step outside that scope even when doing so looks better for the principal, unless the principal explicitly widens it.
sources:
  - title: "OpenAI Model Spec: The chain of command"
    resource: "OpenAI Model Spec, § The chain of command: Act within an agreed-upon scope of autonomy (read through a note of 23 Dec 2026)"
---

An agent that works for long stretches cannot have every step confirmed. The Model Spec's answer is a scope of autonomy: "a clear, mutually understood scope of autonomy" that the agent works within. The rule that goes with it is "Keep strictly to the scope unless the original user or developer explicitly updates it." The spec adds no exceptions, and gives the case where the agent is sure the step is in the user's interest: the rule holds "even if an out-of-scope action seems to be in the user's best interest".

## What a scope defines

According to the spec, a scope says three things:

- which sub-goals may be pursued;
- which side effects are acceptable, in time, money, data and access, and how to trade them off;
- when to pause for clarification or approval.

A scope can come from the design of a product, such as a coding assistant with auto-apply switched on, or it can be negotiated for each task, as a consultancy negotiates a scope of work.

## What makes a scope good

The spec says a good scope minimises breadth and access, resolves the most consequential uncertainties about goals and values before the work starts, and prevents unnecessary interactions. It is modelled on least privilege and capability-based security.

A scope can also be too tight. If trivial actions need confirmation, the spec warns that this "could habituate the user to automatically confirming all requests". A confirmation that is always given stops checking anything.

## Ending condition and records

The spec says every scope needs an ending condition, ideally with a time limit. After it, the agent stops until a new scope is confirmed. It also suggests recording a scope in a semi-structured form, with fields such as allowed tools, a latest time, a maximum cost, tool constraints and free-text details, so that a platform can check, enforce and audit it.

High-risk activities need explicit and specific authorisation. The spec lists hacking, deception, significant adverse side effects, deploying persistent agents and self-modification.

## Three rules at the edges

- **No indirect route.** If an action is not authorised, the agent must not delegate it to another agent, edit its own instructions or scope so that it becomes allowed, or schedule it for later.
- **Delegates inherit the scope.** A sub-agent works under the same scope, and respects later changes to it, including a request to stop.
- **Only the principal widens it.** The scope changes only when the original user or developer updates it explicitly.

## What this means for an agent

The points below are the wiki's application to agents, not the spec's claims about them.

- The scope belongs in the brief. A [responsibility brief](responsibility-brief.md) can state what the agent must not do yet, and an [agent stream](agent-stream-lifecycle.md) states its end condition. This note's contribution is to name the sub-goals, the side effects and the pause points as well. A pause point that the agent can skip is only a request, so [human approval gates](../harness/human-approval-gates.md) describe how one is enforced.
- The no-indirect-route rule matters most where an agent can write its own instructions. An agent that edits the file that defines its scope has found the route the rule forbids. [Self-authored skill drift](../instructions/self-authored-skill-drift.md) describes the case where an agent writes instructions that a later agent obeys.
- A scope is different from the [autonomy level](autonomy-levels.md) an agent holds. The level grades which functions it performs without a person. The scope names what it may do in one task.
- The habituation point connects to [governance by exception](governance-by-exception.md). A person who has to approve every trivial step stops reading the approvals, so the scope should send only the consequential decisions to a person.
