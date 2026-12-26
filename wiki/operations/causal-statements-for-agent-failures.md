---
type: concept
title: Causal Statements for Agent Failures
description: >
  State why an agent failure happened as a specific cause that leads to an effect making the event more likely, with a preceding cause behind any agent error, so the statement points at a fix rather than at the agent for failing.
evidence: weak
sources:
  - title: "Engineering a Safer World: Systems Thinking Applied to Safety"
    resource: "Nancy G. Leveson, ch. 12, § 12.4.1 (audits); § 12.4.2 (root cause seduction)"
  - title: "RCA2: Improving Root Cause Analyses and Actions to Prevent Harm (Version 2)"
    resource: "National Patient Safety Foundation, § III. Analysis Steps and Tools; Appendix 2. Triggering Questions; Appendix 6. The Five Rules of Causation"
  - title: "The Field Guide to Understanding 'Human Error'"
    resource: "Sidney Dekker, ch. 8 (Abandoning the Fallacy of a Quick Fix; the list of hindsight-laden language)"
  - title: "RCA2: Improving Root Cause Analyses and Actions to Prevent Harm (Version 2)"
    resource: "National Patient Safety Foundation, § I. Identifying and Classifying Events: Blameworthy Events; § III. Why Is “Human Error” Not an Acceptable Root Cause?"
  - title: "The Field Guide to Understanding 'Human Error'"
    resource: "Sidney Dekker, preface (discussion of Fitts and Jones, 1947)"
---

When an agent failure is worth investigating, the review should end with a causal statement, which says why the failure happened in a form that someone can act on. The RCA2 guide gives a format and five rules for writing one. This note applies them to agents. The guide's examples are about clinical work, so the agent examples are the wiki's inference, and the evidence rating reflects that.

## Find the facts first

Before writing the statement, compare what happened with what should have happened, and find out why every deviation occurred. The guide also gives triggering questions to widen the inquiry across communication, training, fatigue and scheduling, environment and equipment, rules and procedures, and barriers. A "no" to one of them means the team has to find out why.

Two of the guide's questions suit agents well. The first asks whether the policies were actually used day to day, and if not, "what got in the way of their usefulness to staff?" For an agent, the equivalent is whether its standing instructions were ever in its context when it acted, and what made them hard to use. The second asks whether a similar event was investigated before and whether the fixes were made in time. The wiki's inference is that the agent's earlier failures, and the fixes made for them, are part of the facts.

The guide says not to stop at one contributing factor, and to give evidence for each one chosen.

## The format

A causal statement links a cause to an effect and the effect to the event. Something leads to something, which increases the likelihood of the event.

## The five rules

1. **Show the link between cause and effect.** The guide's example is not "a resident was fatigued" but a schedule of 80 hours that led to fatigue, which made misreading more likely. For an agent, "the agent was wrong" is not a cause. A cause is something like a missing instruction, a tool that returned an ambiguous result, or a context window that no longer held the rule.
2. **Use specific, accurate descriptions.** The guide asks for no negative or vague words such as poor, inadequate, wrong, bad, failed or careless. Its example is not "the manual is poorly written" but 8-point type and no illustrations, which meant staff rarely used it.
3. **A human error needs a preceding cause.** The guide's example is not "selected the wrong dose" but doses displayed too close together on screen. The wiki's inference is that an agent's wrong action needs the same treatment. Find the input, tool output or missing instruction that made the action likely.
4. **A violation of procedure is not a root cause on its own.** It needs a preceding cause, such as noise and production pressure that made missed steps more likely. For an agent, a skipped step needs the reason it was skipped, such as a step that could not run in the environment it was given.
5. **A failure to act is causal only when there was a duty to act beforehand.** The guide's example is not "the nurse did not check" but a case where nobody had been assigned to check at set times. For an agent, a missed check counts only when the instructions or the harness required that check. If nothing required it, the gap is in the instructions, not in the agent's choice.

The guide says: "Applying the rules is not a grammar exercise". A statement that follows the rules points at system fixes and makes the actions easier to justify.

## Saying the agent erred is not a cause

RCA2 says that an error shows the error can happen again. When a well-intentioned, well-trained person in a typical environment makes one, the guide holds that "there are system factors that facilitated the error". Its point is that disciplining or retraining that person may reduce recurrence with that person, but not with others in similar circumstances. The guide ranks remediation, training and policy as weak actions, because they act on the human directly, and changes to equipment, environment or process as much stronger, because they act on the system.

The wiki's inference is that the same holds for an agent. Changing one run's instructions acts on that agent's reading of them, and the next agent or the next context window can still meet the same conditions. The statement should name the conditions, since those are what a fix can change. A statement that stops at *the agent erred* leaves only the weakest kind of fix to choose from.

## Avoid the single root cause

Leveson's chapter on investigations calls the search for a single root cause "root cause seduction". Its point is that a single cause, usually near the event, gives an illusion of control. It lets the physical design or the low-level operator take the blame without implicating management, and it avoids the costly changes that a wider cause would need. The chapter says that prevention needs the weaknesses across the whole control structure around the loss. The wiki's inference is that the single-cause statement for an agent, such as *the prompt was unclear*, has the same appeal. It is easy to act on and it leaves the surrounding conditions out of the account. A statement should list the causes that link to the event, and say where each one sits in the agent's setup.

## Words that bring hindsight in

Dekker's chapter lists the phrasing that carries hindsight into an account. It names "failed to", "should have" and "lack of SA" as judgmental, hindsight-laden language. The same chapter warns against replacing one deficit label with another. A statement that says the operator lacked judgment, or that a manager should have supervised more closely, only moves the same judgment up a level. The wiki's inference is that a statement about an agent should describe what the agent could see at the time, and the conditions it was working under, in place of a verdict such as *the agent should have checked*.

## Keep the learning review apart from blame

RCA2 asks the organisation to define in advance which events are blameworthy, such as criminal acts or deliberately unsafe acts, and to handle them through its administrative or personnel processes. When a review finds that an event may be blameworthy, it refers the event to the body that convened it. The guide says learning is not lost in this, because the other body still looks for system fixes. Which acts count as blameworthy is the organisation's own definition, and this note does not set it.

The guide gives two reasons for keeping the learning review apart from blame. It says that "even the perception that an RCA2 review has led to punitive actions can permanently and negatively impact the effectiveness of future reviews". It also quotes an aerospace safety panel that blame filters what people report and causes the true causes to be missed. Discipline can give "a false sense of confidence", and the panel warns that "the root cause likely remains, and latent risk waits patiently for the next opportunity to strike".

Leveson's chapter on audits makes the same point for audits: they should aim at improving safety and evaluating the process, not at employees. The wiki's inference is that the same reasoning covers agents, though the guide does not discuss agents. If the people who review an agent's runs expect blame for a failure, they are less likely to report the close calls that the [decide note](decide-whether-a-lasting-fix-is-warranted.md) relies on, and the causes behind the failure stay hidden.

## Where the statement goes next

The statement feeds the [decision on whether a lasting fix is warranted](decide-whether-a-lasting-fix-is-warranted.md). Finding a cause doesn't mean it has to be fixed. If a fix is warranted, [corrective action strength](corrective-action-strength.md) compares the options.

Dekker's preface points to Fitts and Jones's 1947 study of cockpit controls, describing errors across experience levels that were associated with confusing controls and could be addressed through design. This is a secondary account of human interaction with equipment, not an experiment on agents. It suggests a testable question for an agent review: do failures recur in the same interface or tool arrangement across otherwise capable models, and does a targeted redesign change the observed error pattern? Treat the label attached to the error as the start of that investigation, not its explanation.
