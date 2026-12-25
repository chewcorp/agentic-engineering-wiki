---
type: concept
title: Blameless Learning Review
description: A blameless review assumes good faith by human operators. Its application to agents examines observations, capabilities, instructions and system conditions without imputing motives.
sources:
- title: Site Reliability Engineering
  resource: Site Reliability Engineering (Betsy Beyer, Chris Jones, Jennifer Petoff, Niall Richard Murphy), ch. 15
evidence: moderate
---

A blameless review begins from one core assumption: the human operators acted with good intentions on the information available to them at the time. A Google SRE chapter on postmortem culture makes this the opening premise of its review practice: look for design, tooling or process gaps without presuming malice or incompetence. The chapter is practitioner writing that describes Google's own operational practice rather than measured research findings.

The premise earns its place through what it protects: reporting. The chapter argues that a blameless culture gives engineers psychological safety to report mistakes openly without fear of punishment, and that this openness is what enables organisational learning from failure. The note on causal statements for agent failures develops the argument from the safety literature: blame filters what gets reported, so the contributing conditions and near-misses around a failure stay hidden and the causes go unfound.

For agents, the wiki adapts the chapter’s human-team practice by examining the observations available to the agent, its capabilities, the instructions it received and the conditions under which it worked. A mismatch between the task and the agent’s capabilities can contribute to failure. Examine the causes of that mismatch without attributing motives to the agent.

Blameless does not mean that nobody bears responsibility. Genuinely blameworthy acts still belong to whatever other process handles them, as the causal-statements note records. What the core assumption does is keep this learning review pointed at system conditions, including how well the required work matched the available capabilities.