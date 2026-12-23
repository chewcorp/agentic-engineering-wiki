---
type: concept
title: Imagined Versus Actual Work
description: >
  Written rules and procedures are much less effective than they are normally believed to be, so a director has to observe how the work is actually done before judging a rule, because a procedure written for an imagined scenario is either too rigid to fit the work or too general to act on.
evidence: weak
sources:
  - title: "Resilience Engineering: Concepts and Precepts"
    resource: "Hollnagel, Woods, Leveson (eds.), ch. 19, commentary by Yushi Fujita on rules and procedures (read through a note of 13 Aug 2026)"
---

A written procedure describes the work as someone imagined it. Yushi Fujita's short commentary on Woods's chapter in *Resilience Engineering: Concepts and Precepts* argues that work rules and operating procedures are much less effective than they are normally believed to be. Its conclusion is that how people actually behave matters more than the way a procedure is specified.

The commentary is a short piece of argument. It reports no measurements, so the claim here rests on reasoning rather than a study, and the note's evidence rating reflects that.

## Why a rule fails to fit the work

Fujita draws on what he calls "Situated Cognition", a school of sociology. On this view, controlling work through rules and procedures is only an administrative picture of the work. Critical decisions are often governed by social convenience and common sense, and they may need to be.

The commentary also points to a tension in how a procedure can be written. A rule tuned to the scenarios it describes may be too specific and rigid for the cases that actually arise. A rule loose enough to absorb the real variation may be too general to tell anyone what to do. The commentary states this as a tension in how rules can be written.

Fujita's view is that trying to fix a system at an optimal point for an extended time through work rules and procedures "may be a feeble idea". The commentary does not say that rules are useless. It says the decisive question is how people behave, and that observation is the prerequisite for knowing that.

## What the director should do

The commentary's conclusion makes observation the first step. Knowing how people actually behave, and the background behind their choices, requires watching the work. The wiki's reading of the commentary is that a rule can then be judged against what happens, not against what was intended when it was written.

The wiki's related notes describe the ways to watch the work without making every check a verdict. [Visibility without top-down tracking](visibility-without-top-down-tracking.md) describes state reports that pass no verdict. [Outcome versus process monitoring](outcome-versus-process-monitoring.md) describes tracking intermediate state during the work. [Narrated intent for supervision](narrated-intent-for-supervision.md) describes an agent that says what it is doing and why.

## What this means for an agent

The points below are the wiki's application to agents, not Fujita's claims about them.

- An agent's standing instructions are a written procedure. The director learns what the agent actually does from its traces and outputs, and should compare them with the instructions before deciding that the instructions are being followed.
- When an agent departs from a written step, that departure is information about the step, not only a fault in the agent. It may show that the step does not fit the cases the agent meets. Whether it is a fault or a misfit is a question for observation.
- A rule that is too specific tends to fail on cases its author did not foresee. A rule that is too general gives the agent nothing to act on. The [lean skill instructions](../instructions/lean-skill-instructions.md) note covers the same balance from the side of wording.
- Adding a new rule after a failure, without watching what happened, is the pattern the [compliance ratchet](../instructions/compliance-ratchet.md) describes. Observation before a rule is written is the check on it.
