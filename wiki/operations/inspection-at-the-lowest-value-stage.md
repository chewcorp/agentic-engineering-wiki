---
type: concept
title: Inspection at the Lowest-Value Stage
description: >
  Work gains value as it moves through an agent workflow, so place inspection
  to reject a defect at the cheapest stage it can be caught, choose between
  gating and sampling by how likely big problems are, vary the inspection rate
  with recent quality, and never compromise where a defect is unrecoverable.
sources:
  - title: "High Output Management"
    resource: "Andrew S. Grove (1983, 2015 ed.), ch. 1 (Adding Value; high-volume breakfast factory)"
  - title: "High Output Management"
    resource: "Andrew S. Grove (1983, 2015 ed.), ch. 2 (Assuring Quality)"
  - title: "Management 3.0: Leading Agile Developers, Developing Agile Leaders"
    resource: "Jurgen Appelo, ch. 18 (certification and supervision; prevention before inspection; zero-defect goal)"
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 10 (the perfect but irrelevant charts; review layers that check procedure, not effectiveness)"
---

Grove calls it a basic characteristic of every production flow that material
**gains value as it moves through the process**: a boiled egg is worth more
than a raw one, a served breakfast more than its parts, a finished compiler
more than its modules. His rule follows: **detect and fix any problem at the
lowest-value stage possible**, or "reject before investing further value."
Reject the rotten egg on delivery, not at the customer's table; reject a
candidate at the campus interview, not after the plant visit; find compiler
performance problems at unit test, not at final test.

For agent work the value added at each stage is tokens, wall-clock time, later
steps built on the output, and finally a human's review time. A wrong
assumption caught in a plan is cheaper than the same assumption caught in a
finished diff. The rule sets where checks go.

## Where to inspect

Grove names three inspection points, which map onto an agent workflow:

- **Incoming inspection**, on raw material at its lowest value: the task
  spec, retrieved context and tool inputs before the agent acts on them.
- **In-process inspection**, at points inside the black box: the plan before
  execution and each intermediate artifact before the next stage consumes it,
  as a [validation boundary gate](../orchestration/validation-boundary-gate.md)
  does in a pipeline. Grove prefers in-process checks to tests that destroy
  product (opening an egg to check it), and an alarm on a drifting boiler to a
  person paid to watch it. A long unattended run needs the same thing, because
  if a condition drifts out of spec unseen, everything produced until
  discovery is lost.
- **Final inspection**, before the output ships.

When incoming material fails, Grove's options are to return it or to waive the
spec and use it, accepting more rejects later, which can cost less than
stopping the line. He gives that call to a balanced group weighing all the
consequences, not to one function.

## Gate or monitor

- A **gate** holds all material until the test finishes; failures go back to
  be reworked or scrapped. It adds throughput time.
- A **monitor** samples, records a failure rate, and lets the bulk flow on,
  stopping the line only on a signal such as three successive failed samples.
  It costs no delay but lets some bad material escape to a higher-value stage.

For the same money you can monitor far more than you can gate, which may
improve quality more overall. Grove says the choice must fit the case, with
a rule of thumb: **lean toward monitoring when experience shows big problems
are unlikely.** For agents, that is the choice between a blocking
[approval gate](../harness/human-approval-gates.md) and reviewing a sample of
completed runs.

**The reliability exception.** Most accept-or-reject calls are economic, but
Grove makes one absolute: never let material proceed when its defect could
cause complete failure for the customer, because "we can never assess the
consequences of an unreliable product." His example is a pacemaker part. In
agent terms, an irreversible or customer-facing action is gated, not sampled.

## Vary the rate

Quality varies over time, so inspection frequency should too: check less often
after weeks without trouble, more often when problems appear, until quality
returns. Grove's US Embassy visa example shows the payoff: with about 98% of
applications approved, a sampling test chosen by predetermined criteria could
replace a 100% check without materially raising the risk. He notes variable
inspection is rarely used, "probably because we are creatures of habit."

Grove carries the same logic to managers: examining everything subordinates
do is meddling, which wastes the manager's time and teaches subordinates not
to own their work. Variable inspection of a delegate's output is the
supervision form of this rule (see
[delegation with monitoring](delegation-with-monitoring.md)), and a
[leading indicator](leading-indicators.md) watched during the run tells you
when to raise the rate.

## Check the purpose, not only the procedure

Marquet's submarine built a navigation chart that every review layer passed, and
that was useless: the route was correct by procedure and not the one the enemy
would have taken. He calls the result "perfect, but irrelevant." The review chain
checked correctness and missed effectiveness. For an agent, an inspection that
only tests the form of the output, such as a schema, a format or a passing
check, can pass a result that does not address the goal. The final inspection
should therefore test the purpose the output serves, with a criterion the reviewer
can apply, as well as the procedure that produced it.

## Prevent first, and rank what to chase

Prevention built into the agent's setup comes before inspection of its output,
and inspection is the last of several layers, as
[layered controls for agent competence](layered-controls-for-agent-competence.md)
sets out. Appelo also rejects zero-defect inspection as a goal, since its cost
rises steeply as the defect rate falls. So defects should be ranked by cost, and
the lowest-ranked may be left to a later stage where detecting them is cheaper.
