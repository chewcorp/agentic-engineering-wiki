---
type: concept
title: Quality as an Explicit Constraint
description: >
  Name the quality bar in a delegation as a constraint of its own, alongside scope, time and budget, because an agent will hold to the constraints the brief states and may trade away any quality the brief leaves unstated.
evidence: weak
sources:
  - title: "Management 3.0: Leading Agile Developers, Developing Agile Leaders"
    resource: "Jurgen Appelo, ch. 16 (Align Constraints II: constrain quality; the Iron Square; managers get what they measure)"
  - title: "Software Engineering at Google"
    resource: "Software Engineering at Google (Titus Winters, Tom Manshreck, Hyrum Wright, eds.), ch. 8 (Leading at Scale)"
---

Appelo starts from a triangle that most project management is taught with: scope,
cost and schedule. Quality is missing from it. He gives three reasons the omission
persists. Customers assume quality, managers assume the team knows how to build
it, and most people rate the quality of their own work above average (he reports
that about four in five do). His rule is that managers get what they measure. A
team pushed hard on deadlines ships on time, possibly badly. A team pushed on
reliability and security ships well, possibly late. He extends the triangle to an
"iron square" with quality as the fourth corner, since moving one corner moves the
others. The consequence he draws is that a quality bar has to be stated, because
nobody delivers the quality that nobody asked for. This is the wiki's application
to agents, not a claim the book makes about them.

## What a brief usually leaves out

A director's brief for an agent tends to name the constraints the director tracks:
the deadline, the token or time budget, the scope of files. Quality is often
unnamed. Whether the existing tests still pass, whether a new runtime dependency
was added, whether the change can be reversed, whether behaviour changed silently
are all things a brief may assume. When a run has to trade something to finish
inside its budget, it trades what the brief did not name. That is an inference from
Appelo's principle applied to agents, and his book does not test it on agents.

## Stating the quality bar

- Write each quality constraint as a checkable statement next to the other
  constraints: "all existing tests pass", "no new runtime dependency", "the
  migration can be rolled back". A constraint that cannot be checked cannot be
  held to, which is the same demand as a [completion criterion](../instructions/completion-criterion.md)
  and a [pinned acceptance check](../harness/pinned-goal-acceptance-checks.md).
- When a budget tightens, name the corner that gives. "The full suite is not run
  under this budget" is a decision for the director to make and record, not one
  for the agent to make silently.
- Keep the list short, and give each item a check. A quality constraint with no
  check is decoration, and it fails the way an unmeasured goal fails.
- Pair each throughput measure with a quality counter-indicator, as
  [leading indicators](leading-indicators.md) describes, so the measure the agent
  is pushed on is never the only one watched.

The guidelines and restrictions in a [results-over-methods assignment](results-over-methods-assignment.md)
are the natural home for the quality bar. Delivering a result well is a different thing from following the routine that
produces it, which [skill and discipline scored apart](skill-and-discipline-scored-apart.md)
keeps separate. The quality bar belongs in the brief, and the routine belongs in
the instructions the agent reads.

The leading-at-scale chapter reports that richer Google Search results incurred both serving-capacity and user-latency costs, while improvements in result usefulness could be undermined by slower delivery. Periodic latency remediation did not keep the problem from returning. The authors describe making the three competing objectives visible and using measured engagement effects to guide subsequent launch decisions. An agent-work analogue is to account for quality, latency and resource use together, rather than treating latency as a hidden cost of a quality improvement or optimising their composite without showing the components. Make a bounded, reversible decision when the evidence is sufficient, then re-evaluate its measured effects. This illustrates a particular human-engineering case, not a universal tradeoff law or proof of an optimal model selection policy.
