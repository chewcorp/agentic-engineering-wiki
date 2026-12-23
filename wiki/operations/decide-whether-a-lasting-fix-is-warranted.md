---
type: concept
title: Decide Whether a Lasting Fix Is Warranted
description: >
  After an agent mistake, failure or review finding, correct the work if it needs it, then decide separately whether a lasting change is warranted, from how likely and severe a repeat is and what the change costs; no further action is a valid result, and a failing test alone does not justify a change.
evidence: weak
sources:
  - title: "RCA2: Improving Root Cause Analyses and Actions to Prevent Harm (Version 2)"
    resource: "National Patient Safety Foundation, § I. Risk-Based Prioritization; Close Calls; Appendix 1. The Safety Assessment Code (SAC) Matrix"
  - title: "RCA2: Improving Root Cause Analyses and Actions to Prevent Harm (Version 2)"
    resource: "National Patient Safety Foundation, § III. Why Is “Human Error” Not an Acceptable Root Cause? (who may accept risk; rejected actions documented)"
  - title: "Engineering a Safer World: Systems Thinking Applied to Safety"
    resource: "Nancy G. Leveson, ch. 12, § 12.4.1 (audits and performance assessments)"
  - title: "The Field Guide to Understanding 'Human Error', 3rd Edition"
    resource: "Sidney Dekker, ch. 8 (Abandoning the Fallacy of a Quick Fix)"
  - title: "Working Backwards"
    resource: "Colin Bryar, Bill Carr, ch. 6 (Pitfall 1: disaster meetings; Pitfall 2: noise obscuring the signal)"
  - title: "Leadership is Language"
    resource: "L. David Marquet, ch. 7 (IMPROVE; the funnel experiment and when to adjust)"
---

Correcting the work in front of you and changing the system are two decisions. The first is settled by what the task asked for. The second is whether anything lasting should change, and the answer is often no. This note covers the second.

The sources are a patient-safety guide and books on accidents and management. Their application to agents is the wiki's own reading, which is why the evidence is rated weak.

## The possible results

- **No lasting change.** Correct this piece of work if the task needs it, accept the remaining risk, and record why.
- **Simplify or remove** a step, rule or control that caused the failure or doesn't help.
- **Improve an instruction** that was missing, unclear or in conflict.
- **Add or strengthen a control.** [Corrective action strength](corrective-action-strength.md) compares the options.

## Questions to ask

1. **How likely is a repeat, and how bad could it be?** RCA2 sets priority by risk, not by harm done. It scores both the actual outcome and a reasonable worst case, and uses the more severe. A run that broke nothing by luck is scored by what it could have broken. RCA2 calls probability the most subjective input, so write down the estimate.
2. **Is it a signal or normal variation?** Bryar and Carr warn that attaching meaning to variation within normal bounds can end in root-causing a "fix" for an imaginary problem. Marquet describes Deming's funnel experiment, where adjusting after every random miss makes the spread wider. His rule is to adjust for a systematic bias, not for random variation. A severe failure can still justify action the first time it happens.
3. **Did an earlier fix fail?** When the same causes recur, Leveson asks why the earlier fix didn't hold: it was unsuccessful, the system drifted back, or a factor was missed. Answer that before adding a second control.
4. **Does the assumption behind the existing control still hold?** Leveson's audits check both that a constraint is enforced and that its underlying assumptions are still true.
5. **What would the change cost?** Dekker lists adding a procedure among the false quick fixes, because it addresses one pathway seen in hindsight and makes the system more opaque. He adds that new technology creates new work and new failure modes. For an agent, a new rule is read on every run and can conflict with other rules, and a new check can stall or fail.

If the risk is low and the change costs more than it saves, stop there. If the change is nearly free to make and to keep, it may be worth making even at low risk. RCA2's example is a set of poisonous plants in a children's waiting room, which scored lowest, needed no review, and were removed anyway.

The same questions apply to adding, tightening, relaxing and removing a rule. [Retire a control by trial](retire-a-control-by-trial.md) covers controls already in place, and the [compliance ratchet](../instructions/compliance-ratchet.md) describes what happens when changes only go one way.

## A failing test shows that the behaviour exists

A reviewer may write a failing test for a finding that was correctly declined. The test proves that the behaviour is real. It doesn't show that the behaviour matters to what the work is for, so it doesn't by itself justify the fix or adding the test to the suite. A kept test is also a lasting control, with its own upkeep.

Reopen the decision only if the test shows something the decision got wrong, such as a trigger that is more likely or a result that is more severe than was assumed. Otherwise the finding stays declined, with its reason recorded. This section is the wiki's inference. No source discusses it.

## Watch minor failures together

RCA2 says close calls occur "10 to 300 times" more often than the harm they precede, and sends frequent similar events to a periodic review of the whole category. For agents, one minor failure caught by a check usually needs no lasting change. A pattern of them can. This depends on failures being reported, and Bryar and Carr note that fear of humiliation makes people hide variances.

## Who decides

In RCA2 the reviewers recommend and leadership decides. Only an organisation's top leadership can accept risk on its behalf, and a rejected action has its reason documented and shared. Who may accept a given risk in an agent deployment is a matter for its own [decision rights](decision-rights-per-topic.md).
