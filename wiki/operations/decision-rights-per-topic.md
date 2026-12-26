---
type: concept
title: Decision Rights Set Per Topic
description: >
  Set how far an agent decides each kind of decision on its own, on a scale from the director deciding and announcing to the agent deciding and only reporting, and set that level topic by topic rather than once for the whole agent, since the right level depends on the decision, not only on the agent's competence.
sources:
  - title: Turn the Ship Around!
    resource: Turn the Ship Around! (L. David Marquet), ch. 27
  - title: "Management 3.0: Leading Agile Developers, Developing Agile Leaders"
    resource: "Jurgen Appelo, ch. 14 (How to Empower Teams: the seven levels of authority per topic; authority level and maturity level as separate scales; the individual-versus-team dimension)"
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 17 (competence before control: technical knowledge grows as decision authority is delegated)"
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 7 (\"Don't move information to authority, move authority to the information\")"
  - title: "Turn the Ship Around!"
    resource: "L. David Marquet, ch. 8 (the worries about delegating a decision sorted into competence and clarity)"
  - title: "Management 3.0: Leading Agile Developers, Developing Agile Leaders"
    resource: "Jurgen Appelo, ch. 16 (Boundary list of authority: invisible electric fences; authority levels paired with key decision areas)"
  - title: "Management 3.0: Leading Agile Developers, Developing Agile Leaders"
    resource: "Jurgen Appelo, ch. 17 (Subsidiarity Principle; Rules versus Constraints), as reported in a note of 6 Dec 2026"
---

Appelo gives each decision topic its own authority level on a seven-step
scale: **tell** (the manager decides and announces), **sell** (the manager
decides and wins commitment), **consult** (input is weighed, the manager
decides), **agree** (the group reaches consensus), **advise** (the agent states
its view, the director decides), **inquire** (the group decides first, and is
asked to convince the director afterwards), and **delegate** (the group decides,
and the director manages the system around it). His worked example is a team
that was told about a new business unit, sold a business model, consulted on its
name, agreed on its logo, advised on architecture, inquired on how tasks were
divided and was delegated the coding. The levels apply to an agent the same way.
This is the wiki's application to agents, not a claim the book makes about them.

## One agent, many levels

The same agent can hold different levels on different topics at once. A
coding agent may be at delegate for formatting and test scaffolding, at advise
for a change to a public interface and at tell for a schema migration. Writing
one blanket authority for the whole agent hides those differences, and the
agent's [authority contract](authority-separate-from-objective.md) is the
natural place to record the level beside each topic.

## Authority is not maturity

Appelo keeps two scales apart: the authority a team is given on a topic, and
its maturity on that topic. A team can have full delegation on coding
guidelines and only consult on how salaries are set, despite being mature. For
agents the same split holds. [Task-relevant maturity](task-relevant-maturity.md)
sets how tightly the agent is instructed and watched; the decision level sets
what it may settle on its own. A high-maturity agent can still be held to
advise on a decision where a wrong call is costly and hard to reverse, which is
the logic in [confidence is not authority](confidence-is-not-authority.md): the
agent's own sense that it is right does not widen the level.

## Authority needs the knowledge to use it

Marquet's rule is that competence comes before control. As decision authority
is passed down, the knowledge needed to decide well grows with it, because a
person who only follows orders needs no understanding of the system, while one
who decides needs it to act on. His own early failure was pushing authority
onto a department whose technical knowledge had worn away under specific
guidance. For agents the check is concrete: before a topic moves up a level,
confirm that the agent's standing instructions and context carry what a good
decision on that topic needs. An agent that has only been given step-by-step
instructions may be unable to decide the cases those steps do not cover, so a
higher level there would give it authority it cannot yet use.

## Start low and climb per topic

Appelo's advice is that each topic is earned in turn, and that starting low is
safe: a level is raised only after the one below it has worked on that topic.
Climbing one topic at a time is the same discipline as
[autonomy levels](autonomy-levels.md), which promote an agent one scenario at a
time. The difference is the axis. Autonomy levels grade which functions the
agent performs without a human; the decision level grades who makes the call on
each topic.

## Who decides when several agents share a topic

Appelo's individuals-versus-team dimension asks, topic by topic, whether one
person is authorised above the others, whether a group must agree, whether
members may act independently, or whether the group picks one person to hold it.
Two owners of one decision produce conflicting output, so the agent form of that
choice is the single-owner rule in the [responsibility brief](responsibility-brief.md).
Requiring agreement among agents costs time, and Appelo notes that sharing
responsibility lowers the risk of one error while a single responsible holder is
sometimes safer, so the choice depends on the decision.

## Who writes the rule

Appelo applies the subsidiarity principle to rules as well. Matters belong to the smallest, least centralised authority that can handle them effectively. A rule stays with the individual unless the individual cannot perform the work effectively that way, and then the rule moves up one level, with the same test repeated at each level. Appelo also says that a higher authority overriding a lower one must explain why its rule is more effective. His preference is for constraints rather than rules: the manager sets the boundary, and the people inside it write their own working rules, because fixed practices imposed as rules can take away the team's ability to adapt.

For an agent, the wiki applies this as follows. Writing a rule is a decision on its own topic, and the same level scale can apply to it. The director sets the boundary and the purpose, and a rule is added to the agent's standing instructions only where the agent cannot yet do that work well under its own judgement. The test applies in the same way whether a rule is being added, tightened, relaxed or removed: the author has to say why the rule is more effective than the alternative. This is the wiki's application to agents, not a claim the book makes about them.

## Write the fences next to the levels

Appelo pairs each authority level with a boundary list: the decision areas, the
level for each, and who is covered. He calls the limits people hit without
knowing them "invisible electric fences". Someone who learns where a limit is by
hitting it, again and again, eventually stops trying to move. For an agent the
fence is a refused write, a blocked deploy or a denied tool call, and each hit
costs a run and teaches the agent nothing it can use on the next run. So the
level and the fence should be written in the same place, in the agent's standing
instructions or authority contract: what it may settle, what it must refer, and
the condition under which it stops. This is the wiki's application to agents,
not a claim the book makes about them.

## Check competence and clarity before moving a decision

When Marquet asked a senior group to list the worries they had about delegating a
decision, the worries fell into two kinds. One was competence: can the people it
moves to do this? The other was clarity: do they understand what the organisation
is trying to achieve? Both can be worked on, and a worry that is neither is a reason
to look harder at the decision. For an agent, the two checks are: does its context
and tools cover the decision, and do its standing instructions state the purpose the
decision serves, as a [commander's intent](commanders-intent-for-agents.md) does? A decision that fails either check stays at its current level until
the gap is closed. This is the wiki's application to agents, not a claim the book
makes about them.

## Move the decision to where the information is

Marquet's phrase for this is to move authority to the information rather than
moving the information up to the authority. The design choice is treated from
Appelo's side in [decide where the information is](decide-where-the-information-is.md),
which sets out what the director keeps and what the agents decide locally.


## Choose the topics by tracing where excellence is created

Marquet closes Turn the Ship Around! (ch. 27) with an exercise for organizations moving toward leader-leader, and it can be read as a way to choose which topics get a decision level at all, rather than starting from an inventory of decisions. His steps are: identify where excellence is created in the organization, in its internal processes and its interface processes, with the two key interfaces generally being the customer and the physical world; work out what decisions the people responsible for those interfaces need to make to achieve excellence; and understand what it would take for those people to make those decisions.

Read as an analogy for an agent fleet, the two interfaces are the surfaces where the agent's work meets the outside: the user or customer it serves on one side, and the systems or environment it acts on — the counterpart of Marquet's physical world — on the other. The exercise then suggests an order of work: attend to decision levels for the topics at those interfaces first, and enumerate the decisions the agent actually needs to make there, rather than only the ones a director happens to think of when writing the authority contract. This is the wiki's application to agents, not a claim the book makes about them.

## Pair the level with responsibility for its consequences

Marquet describes what it takes for the people at the interfaces to make those decisions as typically the intersection of the right technical knowledge, a thorough understanding of the organization's goals, the authority to decide, and responsibility for the consequences (ch. 27). The first two are the competence and clarity worries this note already gathers from earlier chapters, and the third is the decision level itself. The fourth is the addition: he treats being answerable for what the decision produces as part of what it takes for the level to work, not as a separate arrangement made afterwards.

For an agent, the analogue is that a topic moved up a level should also move the reporting of that topic's outcomes into the agent's record, so the widened authority and the accountability for its results are set together; a level raised without that pairing leaves open who answers for what the agent decided. This is the wiki's application to agents, not a claim the book makes about them.