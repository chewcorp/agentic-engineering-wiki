---
type: concept
title: Retire a Control by Trial
description: >
  Decide whether to keep, narrow or remove a standing control, such as an approval step with no proven benefit, by trialling its removal on a small, reversible case with a stated measure, holding removal and addition to the same evidence bar.
sources:
  - title: "Safety clutter: the accumulation and persistence of 'safety' work that does not contribute to operational safety"
    resource: "Rae, Provan, Weber, Dekker (2018), § Dealing with safety clutter: Specific recommendations; § Conclusion and further work"
  - title: "Management 3.0: Leading Agile Developers, Developing Agile Leaders"
    resource: "Jurgen Appelo, ch. 17 (Risk Perception and False Security; Rules versus Constraints), as reported in a note of 6 Dec 2026"
---

To decide whether a control still earns its place, ask what would happen if it stopped, and find out by trial. The safety-clutter study recommends asking, for each process, activity and form, what the consequence would be if it were stopped. A trial is how that question gets a checkable answer. The wiki's reading of the study is that the same evidence that keeps a control should be required to add one, and that a trial which makes the outcome worse is a reason to restore the control.

## Start where there is consensus

The study recommends starting where there is consensus. Workers are asked what they would start, stop, do more of and do less of. Then every current process is listed and each one is questioned. The authors say clear consensus lets removal be tested without setting off the organisation's defences. A manager can open the conversation with a question such as "What is the stupidest thing that I am asking you to do to work here every day?"

The question has to be safe to ask. The study suggests changing the framing from opposing a practice to caring about the outcome. The suggested wording is "I'm challenging the company way of doing this because I care about safety". The aim is to question the practice without attacking the value of safety.

## Make the trial say what it is for

A trial forces a precise purpose. "We do this to make us safer" is too vague to test. The question becomes what specific local effect the control is meant to have, how that effect could be measured, and why it is good for safety overall. Many activities lose their plausibility at this step.

Investigating the trial also counts as doing something, and it produces a deliverable. The authors say that this satisfies the need to feel responsible. The results also answer later "what if?" challenges about why one activity is kept and another dropped.

## The same test applies to adding a control

The study's point is that a few trials change where the burden of proof sits. Anyone proposing a new activity must show that it is not another activity with no effect. The bar for adding rises and the bar for removing falls. The wiki's reading is that the evidence should be the same in both directions. For an agent, this means a new line or check goes through the same question as a removal: what specific effect is it meant to have, and how would the team see it? The test should not be applied to removal alone.

## Caveats

The study says the harms of clutter are well evidenced, but that this does not prove deliberate reduction brings matching benefits. Its words are "In a complex system, there is no such thing as a 'simple' intervention with predictable consequences." A trial can show that a control makes no difference, or it can show that removing it changes things in a way nobody expected.

Appelo reports a case where removal helped. Hans Monderman's experiments in the Netherlands removed traffic lights and signs at intersections. Appelo reports that throughput rose and casualties fell, and he explains this as people taking more responsibility when the false security of a sign is gone. Appelo's conclusion is that existing rules should be treated as rules of thumb, and that some should be abolished to prevent blind adherence. A traffic junction is a different setting from an agent's instructions, so this is one case, not evidence for agents. The wiki's inference is that a trial should watch the behaviour of the people and agents who remain, as well as the outcome the control was meant to protect.

## What this means for an agent

The points below are the wiki's application to agents, not the study's claims.

- Before a control is trialled off, name the outcome it protects, the measure that would show a change, and the case the trial runs on. A control that protects a rare, costly failure needs a different trial from one that protects a routine step.
- "Nobody has shown that it helps" is a reason to run the trial, not a result. The benefit may be missing, or nobody may have measured it.
- If the outcome gets worse, restore the control. If it got worse only for some cases, narrow the control to those. If a trial able to show a difference shows none, remove it.
- Don't trial removal on live work where a miss can't be undone. Test the control on known bad inputs instead. [Inspection at the lowest-value stage](inspection-at-the-lowest-value-stage.md) covers when a gate can become sampling.
- Keep the trial small and reversible. The rollback is part of the design, not an afterthought.
- Some controls can be removed without a trial. A line that changes nothing needs only the no-op test in [sediment](../instructions/sediment.md).
- The study's warning that something going wrong "is not evidence that something needs to be done" applies here too. An incident is a reason to look at a control, not a reason to remove or keep one.
- The pressure to add rules is described in [compliance ratchet](../instructions/compliance-ratchet.md), and a rule that fits a risky case but is applied everywhere is covered in [blanket rules erase risk differences](../instructions/blanket-rules-erase-risk-differences.md).
