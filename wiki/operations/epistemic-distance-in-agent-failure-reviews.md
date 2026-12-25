---
type: concept
title: Epistemic Distance in Agent Failure Reviews
description: A reviewer with access to the run’s technical context and some distance from recovery pressure may be less inclined to stop at naming a culprit.
sources:
- title: 'Resilience Engineering: Concepts and Precepts'
  resource: 'Resilience Engineering: Concepts and Precepts (Erik Hollnagel, David D. Woods, Nancy Leveson, editors), ch. 20'
evidence: weak
---

Chapter 20 of *Resilience Engineering: Concepts and Precepts* examines how distance from an accident shapes an investigation. Its clean-room case concerns people. The following applications to agent runs are diagnostic analogies.

**At the epicentre.** The chapter describes participants overwhelmed by immediate consequences. An on-call operator may need to focus on restoring service. An agent asked to review its own run might repeat its earlier assumptions. An independent review can test those assumptions against the run record.

**Far from the epicentre.** A distant reviewer may see only a skeletal account. The chapter describes how hindsight can encourage a reviewer to stop at a culprit. With only a ticket and a final score, a reviewer might settle on “the agent hallucinated” without checking what information was available.

**Near, but not at, the epicentre.** The chapter describes personnel who hold the detailed technical context of the work while keeping enough distance from the immediate fallout and the pressure to resume. From there a reviewer can reach "second stories" — how safety was actually created or lost in the conditions of the work. In the clean-room case, the formal internal investigation, mandated to complete within days, returned a list of local, concrete superficial items; the later contextual review found systemic traps it had missed: a procedural overload in which detailed checklists had to be managed concurrently, leaving workers to improvise their own sequencing under time pressure, and a mandated two-worker check that the physical layout and task division made impossible to exercise during the critical steps. The agent analogues are checkable from the same position: standing instructions that have accumulated several concurrent checklists between which the agent must improvise, and approval, verification or hand-off controls that the environment makes unusable on exactly the steps they were writ for — a control that cannot be exercised where it matters exists on paper only. Reading those conditions requires the run's own materials: the trace, the instructions actually in context at each step, the tool outputs seen, and the state of the environment, not the agent's summary of them.

**A segregated review function may not supply that position.** In the clean-room case, safety was handled by a dedicated safety group disconnected from the daily realities of the work, holding an idealized view of the procedures and inclined to see errors as originating in workers rather than in work conditions. The analogue for agents: an audit or evaluation function that reviews agents only through benchmarks, summary metrics and sampled scorecards, without contact with how runs actually unfold, may locate faults in the agent as a capability gap rather than in the conditions a particular run met. Separation of duties has value — but only if the separated function still reads the actual traces and instruction set, not solely its own instrumented view.

**Pressures on the review.** The chapter identifies emotional distress, demands for quick fixes, legal and financial pressures and the difficulty of revising assumptions. Consider giving a learning review its own schedule. A team under pressure to resume operations might add a standing instruction before establishing whether it addresses the conditions behind the failure.