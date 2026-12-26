---
type: concept
title: Blameless Learning Review
description: A blameless review assumes good faith by human operators. Its application to agents examines observations, capabilities, instructions and system conditions without imputing motives.
sources:
- title: Software Engineering at Google
  resource: "Software Engineering at Google (Titus Winters, Tom Manshreck, Hyrum Wright, eds.), How to Work Well on Teams (Brian Fitzpatrick)"
- title: 'The DevOps Handbook: How to Create World-Class Agility, Reliability, and Security in Technology Organizations'
  resource: 'The DevOps Handbook: How to Create World-Class Agility, Reliability, and Security in Technology Organizations (Gene Kim, Jez Humble, Patrick Debois, John Willis, Nicole Forsgren), ch. 4, The Third Way: The Principles of Continual Learning and Experimentation; Part I Conclusion'
- title: Site Reliability Engineering
  resource: Site Reliability Engineering (Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy), ch. 15
evidence: moderate
---

A blameless review begins from one core assumption: the human operators acted with good intentions on the information available to them at the time. A Google SRE chapter on postmortem culture makes this the opening premise of its review practice: look for design, tooling or process gaps without presuming malice or incompetence. The chapter is practitioner writing that describes Google's own operational practice rather than measured research findings.

The premise earns its place through what it protects: reporting. The chapter argues that a blameless culture gives engineers psychological safety to report mistakes openly without fear of punishment, and that this openness is what enables organisational learning from failure. The note on causal statements for agent failures develops the argument from the safety literature: blame filters what gets reported, so the contributing conditions and near-misses around a failure stay hidden and the causes go unfound.

For agents, the wiki adapts the chapter’s human-team practice by examining the observations available to the agent, its capabilities, the instructions it received and the conditions under which it worked. A mismatch between the task and the agent’s capabilities can contribute to failure. Examine the causes of that mismatch without attributing motives to the agent.

Blameless does not mean that nobody bears responsibility. Genuinely blameworthy acts still belong to whatever other process handles them, as the causal-statements note records. What the core assumption does is keep this learning review pointed at system conditions, including how well the required work matched the available capabilities.

The DevOps Handbook (ch. 4) describes a response to customer-affecting incidents in which managers blame an individual and add process or approvals. Drawing on Sidney Dekker’s critique of the Bad Apple Theory, the authors describe how perceived injustice can discourage people from reporting problems. The handbook recommends blameless postmortems to investigate causes and agree on countermeasures.

For an agent run, assigning blame to the agent may obscure instructions or operating conditions that contributed to the failure. Reflexively adding controls can increase friction. The human evidence does not establish that agents feel fear or stop reporting. If useful reports decline, test how reporting instructions, incentives and routing affect what reaches reviewers.

In “How to Work Well on Teams,” Brian Fitzpatrick describes a postmortem as a record of what was learned and what will change, accessible to people who missed the event. Include a summary, a timeline from discovery through resolution, the primary cause, impact, immediate fixes with named owners, preventive actions and lessons learned. Follow through on the proposed changes.

For an agent incident, record which reporting rules were in force and what the system actually routed to reviewers. After implementing a fix, check whether it helped.

The SRE chapter also describes sharing incident reviews in group reading sessions and checking that agreed remedial tasks are actually closed. For an agent operation, link each warranted fix to a named owner and a durable tracking item, record its disposition, and make the learning available to other owners who face the same class of failure. Completion of a tracking item is not evidence of effectiveness; check the outcome separately. This is an adaptation of the reported human operations practice, not a requirement to create a permanent control after every review.
