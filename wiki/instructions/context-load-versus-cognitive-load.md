---
type: concept
title: Context Load Versus Cognitive Load
description: >
  Material placed permanently in an agent's context costs attention on every
  task for as long as it stays there, so it is usually better to accept the
  one-off cognitive load of invoking a skill deliberately than to auto-invoke it.
evidence: weak
sources:
  - title: "Podcast with Matt Pocock (personal listening notes)"
    resource: "notes, 2 Oct 2026"
  - title: "Team Topologies, Second Edition"
    resource: "Matthew Skelton, Manuel Pais, ch. 3 (Restrict responsibilities to match cognitive load; Sweller's intrinsic, extraneous and germane load, 1988)"
---

Cognitive load is the effort a person spends remembering to call a skill. Context load is the space and attention a skill consumes inside the agent's context window. They trade against each other, and they are not equal: cognitive load is paid once per use, context load is paid forever, on every task, whether the skill is relevant or not.

Auto-invoked skills feel convenient because they remove the cognitive load. But each one that loads automatically dilutes the instructions that matter for the current task and makes the agent's behaviour harder to predict. Matt Pocock's recommended default, from a podcast interview (so the evidence is one practitioner's experience, hence weak), is to turn off auto-invoke and call skills explicitly. His own skills repository later refines this into a split by who can invoke each skill, described in [model-invoked versus user-invoked skills](model-invoked-versus-user-invoked-skills.md).

This is also why skills should be [kept short](lean-skill-instructions.md): every line is a recurring cost, and longer contexts degrade attention, as [context rot](../context/context-rot.md) describes.

Boundary: a correction needed on nearly every task may justify standing context. The test is frequency of relevance, not frequency of forgetting.

## Three kinds of load in the context

The Team Topologies authors borrow Sweller's split of cognitive load into three
kinds, and it gives a useful way to sort what sits in an agent's context. Intrinsic
load comes from the problem itself, such as the structure of the code being
changed. Extraneous load comes from the working environment, such as the steps
needed to deploy again or the quirks of a tool. Germane load is the effort that
goes into the work of value. The authors' prescription is to reduce intrinsic load
through training, good tools and pairing, to remove extraneous load wherever it
can be automated, and to leave the most room for germane work. This is the wiki's
application to agents, not a claim the book makes about them.

For a context window the split says what belongs permanently. Material that every
task needs for its problem is intrinsic and can stay. Environment detail, such as
setup and deploy procedures, is extraneous, and standing text that repeats it costs
attention on every run. It is usually better to automate it, or to load it only for
the tasks that need it. The room left over is what the agent can spend on the work.
