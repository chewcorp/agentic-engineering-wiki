---
type: concept
title: Implemented Is Not Effective
description: >
  A process measure shows that a control is in place and an outcome measure shows whether it worked, so a fix for an agent needs both before it is credited with a reduction, and a control that runs without helping is a candidate for review.
evidence: weak
sources:
  - title: "Engineering a Safer World: Systems Thinking Applied to Safety"
    resource: "Nancy G. Leveson, ch. 12, § 12.4.2 (follow-up; recurring causes), § 12.4.1 (audits and performance assessments)"
  - title: "RCA2: Improving Root Cause Analyses and Actions to Prevent Harm (Version 2)"
    resource: "National Patient Safety Foundation, § III. Measuring Action Implementation and Effectiveness; Appendix 7. Cause, Action, Process/Outcome Measure Table; Measuring the Effectiveness and Sustainability of the RCA2 Process"
---

When a fix is put in place, the first thing anyone can see is that it exists. RCA2 separates two measures for that reason. A **process measure** confirms that the action was implemented. An **outcome measure** determines whether it was effective. A control can pass the first and fail the second, so a fix is not credited with a result until the outcome measure has been read.

## What the guide asks for

- Every action needs at least one measure, and a review should use both kinds. Process data often arrives sooner. The guide's example pairs 95% compliance over 100 observed encounters in 7 days, which is a process measure, with a 20% fall in infections, which is the outcome measure.
- Each measure states what is measured, by whom, the expected level, and the date it will be assessed.
- How precise the measure must be is a risk-based choice. The precision needed is weighed against the harm of misjudging whether the action worked.
- The guide asks for the control itself to be tested. For metal detectors at the doors of a scanner room, the measure was to pass five ferrous objects through each detector, one of them an oxygen cylinder, and to require every one to raise the alarm.
- Each action has one named individual, not a committee, with a completion date. The guide says that shared responsibility "dilutes accountability and undermines the probability of successful implementation".

## Most programme measures count process

RCA2 also lists measures for the review programme as a whole. Most of them are process measures: the share of contributing factors that meet the guide's causal rules, the share of reviews with at least one stronger or intermediate action, and the share of actions completed on time. The one measure on that list that looks at effect over time is independent checks that a mitigation has been sustained over time. The wiki's inference is that a dashboard built from the process measures would show a programme that is busy and complete, and would say little about whether the failures stopped.

Leveson's chapter on investigations makes the same point from the other side. It asks for deadlines and a named responsibility for implementing recommendations and for verifying that they work. When the same causes recur, it asks why the earlier fix failed: whether the fix was unsuccessful, whether the system drifted back to the same high-risk state because the underlying causes were never controlled, or whether some factors were missed at first. The wiki's inference is that a repeat is evidence about the earlier fix, and should be read before a new fix is chosen.

## What it means for an agent

The points below are the wiki's application to agents, not RCA2's claims about them.

- For an agent, a process measure shows that the rule is present in the standing instructions, or that the check runs on each run. An outcome measure shows whether the failure happens less often in later runs. The first is necessary and does not establish the second.
- The outcome measure needs a window long enough to show a change. A rate counted over a few runs can look like improvement or decline by chance, which is the same variation problem the [decide note](decide-whether-a-lasting-fix-is-warranted.md) covers.
- Test the control the way the guide tests the detector. Give the agent known bad inputs and check that the control stops them. A control that has never been shown to catch its target has only a process measure.
- A control that runs but does not help is a candidate for review. This is the wiki's inference from the two measures, not a claim RCA2 makes, and what happens next is the subject of the [decide note](decide-whether-a-lasting-fix-is-warranted.md).

Leveson's chapter on audits gives a related check. An audit of a safety control should ask whether the control is being enforced in operation and whether the assumptions behind it are still true. A process measure that says the control is present does not answer either question. The chapter also notes that behaviour and conditions can change while people expect an audit and then revert afterwards, so a measure taken during a review may not show the usual run. The wiki's inference is that the same applies to an agent that is observed while a new control is being tested.

The measures themselves follow the general advice about monitoring. [Outcome versus process monitoring](outcome-versus-process-monitoring.md) describes when to check a run's final result and when to watch what happens during it. A process measure is the kind of signal that tells a director when to look, and the outcome measure is what shows the fix worked.
