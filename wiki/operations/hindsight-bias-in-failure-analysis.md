---
type: concept
title: Hindsight Bias in Failure Analysis
description: Words like 'could have' in a post-failure analysis are retrospective judgments, so the analyst's job is to explain why actors acted as they did, measuring what was observable to them at the time rather than what was retrievable after the fact.
sources:
- title: The Field Guide to Understanding 'Human Error'
  resource: The Field Guide to Understanding 'Human Error' (Sidney Dekker), ch. 2
- title: 'Engineering a Safer World: Systems Thinking Applied to Safety'
  resource: 'Engineering a Safer World: Systems Thinking Applied to Safety (Nancy G. Leveson), ch. 11 (secs. 11.6-11.7)'
---

Leveson's argument against hindsight bias in *Engineering a Safer World* (ch. 11): words like "could have" or "should have" in an accident report are almost always judgments made after the outcome was known, and it is always possible to identify a better decision in retrospect — otherwise there would not have been a loss or near miss to analyze. Her point is that the cost of hindsight bias is not primarily unfairness (though it usually is) but the lost opportunity to learn and prevent recurrence: a report that says what someone should have done says nothing about why they did what they did, so the conditions that produced the failure survive into the next one.

The analyst's role, in her account, is to record what people did — that part is just the record — and then to explain *why* they acted as they did, rather than render judgment about what they did or did not do. In the Citichem accident scenario she constructs to show how a chemical plant's defenses failed at every level, the maintenance manager accepted the explanation that water in a tank holding a water-reactive chemical was condensation rather than rain. Calling that acceptance wrong after the loss is easy and empty; explaining it — a long-time, safety-conscious employee, under extreme time pressure and inadequate staff, with no channel to anyone responsible for investigating hazardous conditions — is what exposes the fixable conditions.

Leveson cites Dekker's distinction as the tool that keeps the explanation honest: **data availability** is what can be shown to have been physically available somewhere in the situation; **data observability** is what was observable given the features of the interface the person was working through and the multiple interleaving tasks, goals, interests and knowledge of the person looking at it.

For an agent failure the distinction relocates the question. After a run goes wrong, the interesting question is rarely whether the information was *somewhere* in the agent's reach — in its context, its retrieval store, its transcript — but whether it was *observably* there, through the interface the harness gave it and under everything the agent was juggling at that step. "It was in the transcript" explains nothing about why the agent acted as it did, any more than "the gauge read zero at some point" explains why an operator did not see it. This is the stance behind writing causal statements for agent failures that name a preceding cause a fix can reach instead of a verdict, and behind preferring to fix the environment rather than telling the agent to try harder.

Dekker (ch. 2) distinguishes several ways an outcome can reshape a review. Knowing the ending can make a branching sequence look inevitable. Outcome bias makes the same choice look worse after a greater loss. The scale of that loss can also tempt reviewers to assume an equally large initial mistake.

An imagined alternative can suggest a useful test without explaining the original choice. Dekker contrasts judgments about what people should have done with accounts that reconstruct the signals they encountered and how they understood them at the time. Labels such as carelessness can obscure precisely what the investigator needs to explain.

A possible application to agent reviews is to inspect the inputs available at the decision point before reading the eventual result. Distinguish an alternative that was accessible then from one a reviewer discovered later. Check what the trace supports before drawing conclusions about why a particular action occurred.

Leveson's tank-overflow example illustrates why timing and interface matter. Several signals suggested that the tank was not filling, including a command-status indicator and a lack of indicated flow; the high-level alarm came later and its history gave operators reasons to question it. Trend data required a separate action to inspect amid competing demands. For an agent review, reconstruct what was presented at each decision point, then distinguish conflicting signals from information revealed only by later investigation. Do not describe all contemporaneous evidence as pointing in one direction.

Dekker also describes a tendency to focus investigations on the people and actions nearest a loss, obscuring decisions made earlier or elsewhere. A review of an agent run should trace the relevant constraints back to their owners, including interface design, instructions, budgets and the approval system. Reconstruct the connections between those decisions and the observed action instead of substituting blame of an agent or a manager for an explanation. The related note [imagined versus actual work](imagined-versus-actual-work.md) describes tracing these conditions beyond the immediate action. This is a diagnostic analogy, not a claim that a particular upstream choice caused an agent failure.
