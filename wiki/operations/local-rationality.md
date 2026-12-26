---
type: concept
title: Local Rationality
description: Reconstruct the information and capabilities available at the decision point without attributing human reasoning to an agent.
sources:
- title: The Field Guide to Understanding 'Human Error'
  resource: The Field Guide to Understanding 'Human Error' (Sidney Dekker), ch. 1
---

Dekker's *The Field Guide to Understanding 'Human Error'* (ch. 1), building on cognitive systems engineering work by Rasmussen, Woods and Cook, states the local rationality principle: what people do makes sense to them at the time, given their goals, their attentional focus, their knowledge, and the constraints they faced — otherwise they would not be doing it. This is not an excuse; it is a claim about where the explanation for an action lives.

The principle drives an investigative shift in how a failure review opens. Dekker replaces the retrospective questions "what did they fail to do, and what should they have done?" with the empathetic internal question "why did it make sense for them to do what they did?" For a failed agent run, adapt the question to what instructions, context, tool results and capabilities were available at that step.

Dekker's accompanying metaphor is the tunnel. Two pictures of the same run exist: the outside view, which knows the outcome and sees the operator's actions against the full field with hindsight, and the inside view, which is the operator's limited field of view and timeline without outcome knowledge. Hindsight bias is the pull of the outside view. Compare the trace at that point with what became known only later.

A trace records behaviour and generated statements. It cannot establish cognition or rational intent. A missing check, inaccessible tool or absent context can itself be an actionable finding.

Dekker also cautions that replacing an individual, issuing another procedure, calling for greater attention or introducing automation may leave the conditions of failure unchanged. Production demands can make departures from an intended process useful to the organisation, even when they introduce other risks. An agent-work analogue is to compare the expected workflow with actual successful and unsuccessful runs before changing the model or adding controls. When introducing automation, check which decisions and monitoring tasks move to other parts of the system rather than assuming the old risks disappear. This is a proposed investigation principle, not evidence of how an agent reasons internally.
