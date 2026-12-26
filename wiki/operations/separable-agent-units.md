---
type: concept
title: Separable Agent Units
description: >
  Shape each agent unit so it can deliver its outcome without waiting on other units: a small scope it owns end to end, the inputs it can supply itself, and a published interface for whatever it gives to others.
evidence: weak
sources:
  - title: "Working Backwards"
    resource: "Colin Bryar, Bill Carr, ch. 3 (Separable, Single-Threaded Leadership: dependency as something a team needs but cannot supply for itself; \"growth multiplies our challenges\": coordination grows while headcount grows; the two-pizza team; the business owner who owns technology and results)"
  - title: "Management 3.0: Leading Agile Developers, Developing Agile Leaders"
    resource: "Jurgen Appelo, ch. 19 (Groups and boundaries: a team needs a shared goal and a boundary; permeable boundaries)"
  - title: "Team Topologies, Second Edition"
    resource: "Matthew Skelton, Manuel Pais, ch. 3 (Team-first thinking: each part of the system is owned by exactly one team; stewardship); Afterword (teams of AI agents: stewardship and responsibility for fixing mistakes)"
---

Bryar and Carr describe how Amazon's rapid growth in the late 1990s slowed its
innovation, because the company was spending more time coordinating than building.
Their core problem is that while headcount grows in a straight line, the possible
lines of communication between people grow much faster.
They define a dependency as something one team needs but cannot supply for itself,
and they treat every dependency as drag: it delays results, adds waiting and
disempowers the team that has to wait. Their response was small, autonomous teams
that needed no coordination with other teams and used only their published
interfaces, each led by one person and owning its design, its technology and its
business results. The two-pizza size was a human limit, and the authors say that
some of their tenets endured, some evolved and some perished. This is the wiki's
application to agents, not a claim the book makes about them.

Appelo's test for a unit is that it has a shared goal and a boundary. A group
without a clear membership is not a team, and the boundary should be permeable, so
that the unit accepts input without losing cohesion. Team Topologies adds that
each part of a system has exactly one owning team, and that a consumer may change
it through a request or a temporary grant while ownership stays where it is. The
authors' afterword expects groups of AI agents to need the same thing: clear
boundaries and stewardship, with responsibility for fixing the unit's own mistakes.

## Applying it to agent units

- **Count the dependencies of each unit.** Every input a unit cannot produce itself
  is a wait, a handoff and a failure point. Prefer units that carry their own
  inputs, through read access to what they use or a snapshot taken at the start.
- **Give each unit one owner.** The owner is the human or orchestrator that answers
  for the unit's output and for its failures, which is the single-owner rule in the
  [responsibility brief](responsibility-brief.md). Two owners of one artifact give
  conflicting output, as the [single-threaded writes](../orchestration/single-threaded-writes.md)
  pattern shows for state.
- **Draw the boundary as a list of artifacts.** If the set of files, data or tools
  a unit owns cannot be listed, the unit has no boundary yet, and the work will
  spill into other units.
- **Publish what the unit supplies.** Other units consume a stable interface with a
  promise about changes, not the unit's internals. This is the consuming side of
  the [interaction modes](interaction-modes-between-agent-units.md) between units.
- **Watch the links, not the head count.** Coordination paths grow much faster than
  the number of units when most of them depend on each other. Prefer more units
  with fewer links to a few large units that everyone must coordinate with.

The seam between two units is where the [bounded context](../orchestration/bounded-context-as-agent-scope.md)
note says a vocabulary changes, and that is the natural place to draw a unit's boundary.
The limit on size is the director's review capacity, which is set by
[span of control](span-of-control.md), not a head count. Some dependencies cannot
be removed, such as a shared model of a common concept. Those should be named as
shared, with their change process stated, rather than left implicit.

## Sequence the work before expecting autonomy to pay off

Bryar and Carr's account of Amazon's early autonomous teams emphasises alignment on purpose, ownership and metrics before leaving implementation choices to the team. One early team spent months reducing dependencies and improving measurement before visible feature delivery accelerated; the authors contrast this with teams that pursued features without that groundwork. An agent unit can use the same idea as a hypothesis to test: resolve avoidable handoffs and establish useful observation of results before expanding its assignment. When action is reversible and its effects observable, a preliminary decision can be followed by course correction rather than deferred for exhaustive information; the authors quote Bezos's approximate decision-information heuristic, not a measured threshold. Escalate costly or irreversible choices under the existing rules. Some shared initiatives still required coordination across Amazon's teams; an interface or named owner does not eliminate every dependency.

The same chapter describes limits discovered in practice. The small-team model was useful in product development with tangled dependencies but did not yield the same benefit in every business function. Leadership capability and authority to focus on an outcome mattered more than a fixed headcount; scarcity of experienced multidisciplinary leaders motivated a matrix arrangement with separate functional and delivery responsibilities. For an agent unit, choose staffing and responsibility boundaries based on the actual dependency and capability problem, not a team-size slogan. If responsibilities split between functional and delivery owners, document which decisions each owns. These are lessons from the authors' company history, not measured laws for agent fleets.
