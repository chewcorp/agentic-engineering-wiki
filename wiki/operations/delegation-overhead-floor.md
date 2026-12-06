---
type: concept
title: Delegation Overhead Floor
description: >
  Below a certain value, the cost of negotiating, contracting, verifying and reasoning about a delegation exceeds the task's worth, so small, certain, short and low-criticality work should be executed directly rather than run through a full delegation process.
evidence: weak
sources:
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §4.3 Multi-objective Optimization (Delegation overhead)"
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §2.3 Delegation in Human Organizations (Transaction cost economics)"
---

Delegation is not free. The framework counts the aggregate cost of negotiation,
contract creation and verification, plus the compute the delegator spends
reasoning about the choice, as delegation overhead. Each of these is paid before
any useful work is done. The framework's conclusion is that this sets a complexity
floor. Tasks that are low in criticality, high in certainty and short in duration
may bypass intelligent delegation and be executed directly, because otherwise the
transaction cost can exceed the value of the task and make delegation infeasible.

For agent systems the floor is easy to cross by accident. A director who routes
every small step through a planner, a reviewer, a verifier and a second agent can
spend more tokens and time on coordination than on the work, a pattern the wiki
records as [multi-agent token inflation](../orchestration/multi-agent-token-inflation.md)
and as the compounding cost in an [agentic cost multiplier](../orchestration/agentic-cost-multiplier.md).
The floor gives a test for the cases where that happens. Compare the overhead of
the delegation path with the value of the task, and where the overhead is larger,
run the step in the direct path.

The floor depends on the three factors the framework names, and each keeps the
direct path safe only in a narrow band. Criticality is the first. A low-value step
can go direct, but a step whose failure is costly cannot, whatever its overhead.
Certainty is the second. A task with uncertain outcome needs checking, which is what
[delegating only verifiable units](delegate-only-verifiable-units.md) requires. Duration
is the third. Long work accumulates the risks that delegation's monitoring and
contracts exist to contain. A task that is short, certain and low in consequence
passes all three tests and can skip the process. A task that fails any one of them
should not.

The same comparison chooses among four options when an agent needs a task done. It
can do the task itself. It can delegate to a sub-agent whose capabilities are fully
known. It can delegate to an agent with an established record of trust. Or it can
delegate to an agent it has not worked with before. Each option carries a different
expected cost and a different confidence, and the overhead of checking a new delegate
is the largest of the four. For high-consequence tasks in critical domains, the
framework adds, the monitoring and assurance overhead can make a human delegate the
more cost-effective choice.

The framework gives no figures for the floor, and it is a reasoned threshold rather
than a measured one. Its practical use is to make the cost comparison explicit when
a director decides how to route a small step, rather than defaulting to delegation
for everything.
