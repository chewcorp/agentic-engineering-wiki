---
type: concept
title: Corrective Action Strength
description: >
  Once a lasting fix is warranted, compare the options by how little they rely on a person or agent remembering, with removing a step or forcing the right one above new rules and training; strength says how a fix works, not whether one is needed.
evidence: weak
sources:
  - title: "RCA2: Improving Root Cause Analyses and Actions to Prevent Harm (Version 2)"
    resource: "National Patient Safety Foundation, § III. Actions; Figure 3. Action Hierarchy; Figure 4. Warning Signs of Ineffective RCA2"
  - title: "Patient Safety Essentials Toolkit: Action Hierarchy (part of RCA2)"
    resource: "Institute for Healthcare Improvement, § Instructions (step 4); § Example: Action Hierarchy Tool"
---

This note applies only after [deciding that a lasting fix is warranted](decide-whether-a-lasting-fix-is-warranted.md). A review that ends with no standing change is a valid result, and this ranking does not apply to it.

## The ranking

RCA2 ranks corrective actions by one principle: how much they rely on humans remembering to do the task correctly. Stronger actions need less remembering, and weaker actions need more. The guide's hierarchy, modelled on the occupational-safety hierarchy of controls, sorts them into three groups:

- **Stronger:** architectural or physical changes, engineering controls that force the right step (forcing functions), and simplifying the process by removing unnecessary steps. Standardising equipment or process and tangible involvement by leadership are also here.
- **Intermediate:** redundancy, reducing workload, software enhancements, checklists and cognitive aids, and simulation-based training with refreshers.
- **Weaker:** double checks, warnings, a new procedure, memorandum or policy, and training.

Two distinctions in the guide carry over most easily to agents. Removing a step counts as a stronger action, and adding a rule counts as a weaker one. Two people who each calculate a dose independently is intermediate, but one person checking another's calculation is weak. The guide gives the same kind of contrast for training: simulation with refreshers is intermediate, and ordinary training is weak.

## What this means for an agent

The points below are the wiki's application to agents, not RCA2's claims about them.

- A new line in an agent's standing instructions is the guide's weaker kind of action. It depends on the agent reading the line and following it on every run.
- The stronger options for an agent are the ones that take the choice away or remove the cause. The wiki's inference gives two examples: removing a tool or step that enabled the failure, and moving a check into the harness so that it runs without the agent's cooperation.
- The toolkit's worked examples show the same pattern. The stronger action changes the equipment or makes the system carry the information, and the weaker one asks people to remember.
- The guide's own reasoning gives weaker actions a role. It says they are often necessary "to establish proficiency and expectations", and may serve as temporary measures. It also says that "When used alone [they] are unlikely to be sufficient" for sustained improvement. So a written rule can be the first step while a stronger action is built.
- [Harness component-level selection](../optimization/harness-component-level-selection.md) applies the same ordering to harness fixes, and says to roll back one that did not hold.

## The rule that piles up controls

RCA2's rule for use is that each review should include at least one stronger or intermediate action. The IHI toolkit's companion tool asks for one such action for each identified cause, which it calls stricter, though its template page says at least one for every RCA. These are the sources' positions, and each is a reasonable rule for a review that has already decided a fix is needed.

The wiki's caution is that the rule, applied to every failure, would itself pile up controls. Even an intermediate action such as a checklist is a new control that later runs must pass through, and nothing in the rule asks whether the earlier controls still earn their place. The rule answers *which fix is strongest*, and the earlier decision answers *is a fix needed at all*. It should not be used to skip that earlier decision.

RCA2 also lists "no stronger or intermediate action" among the signs of a review that is failing, and asks for a review with any one of them to be revisited. Read with the decision note, the sign applies once a lasting fix has been judged warranted. The wiki's inference is that a review which judges no lasting change warranted should record that reason, rather than add an action only to clear the sign.

## Ask the same of a removal

Ranking by strength also applies when a fix removes something. A removal of a step is ranked as strong, but a removal still needs the same evidence as an addition: how likely and how severe the risk is without the step, and what keeping it costs, as the [decision note](decide-whether-a-lasting-fix-is-warranted.md) asks. The ranking says how a fix works. It is not evidence for the fix.

## Check that a ranked fix worked

A ranked action still needs a check that it worked. The IHI toolkit's last step is to assign one person to implement and measure each action and to keep monitoring it. [Implemented is not effective](implemented-is-not-effective.md) covers the two measures that check runs on.
