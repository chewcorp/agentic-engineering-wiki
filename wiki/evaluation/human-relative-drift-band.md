---
type: concept
title: Human-Relative Drift Band
description: The Netflix monitor flags a judge score more than two standard deviations below the mean individual rater score on the same sample, a warning that warrants investigation.
sources:
- title: The Lifecycle of LLM-as-a-Judge for Large-Scale Recommendation Explanations
  resource: 'The Lifecycle of LLM-as-a-Judge for Large-Scale Recommendation Explanations (Kong, Tan, Gupta, Olds, Campbell, Fagnan, Kavuri, Balin, Gosain, Garcia, Jang (Netflix)), arXiv:2608.18300v3, §7 Phase IV: Monitoring, Eq. 5'
evidence: moderate
---

A model-based judge that is well aligned with human quality judgements at deployment does not stay aligned. The inputs it grades shift over time — the Netflix paper on the lifecycle of an LLM-as-a-judge for streaming-title explanations names catalog change (new categories, seasonal content) and an evolving meaning of "high quality" — so the paper monitors the deployed judge against a panel of human raters on a fixed weekly cadence.

The weekly sample draws roughly 300 generated explanations, stratified across the judge's own decision outcomes (explanations served without revision, served after revision, and dropped) and biased toward newer items, where shift shows up first; the stratification is fixed week to week so periods stay comparable. At least three raters label each explanation under the standing labelling guidelines, and the majority label is treated as ground truth. The panel serves two purposes at once: it produces a consensus reference to grade the judge against, and it directly measures how much the humans themselves disagree on the sample.

The band: for each alignment metric M, score both the judge and each individual rater against the same majority label on the same sample, giving M(J) and the raters' scores {M(h₁)…M(h_R)} for R ≥ 3, and require M(J) ≥ mean(M(H)) − 2·sd(M(H)). For each metric, the lower floor is the mean of the individual rater scores minus two standard deviations of those scores. A judge score below that floor on any metric raises an alert. The rule imposes no upper cutoff.

Why a band rather than a fixed threshold: a harder weekly sample raises human disagreement, which widens the standard deviation and widens the band with it, so the judge is not penalised for being tested on cases that humans also find hard. A threshold calibrated on established content misfires exactly where shift appears first — the newly added items — so the band is applied to the full sample and separately to newly added titles. The authors use the separate check on new titles to detect possible shifts. An alert alone does not establish genuine drift.

The response: an alert triggers re-tuning of the judge on a benchmark augmented with the relabelled weekly sample (the panel's labels are appended to the train/validation pool with subsampling for class balance, continuously benchmarking against the content the judge actually sees). The resulting rubric is staged behind a manual review gate before deployment and the previous rubric is retained for rollback. The authors report that during their A/B deployment the judge stayed within the band on every metric, including new titles, so the automated re-tune path never fired online — that path had been validated offline only, and they flag it as such.

A possible adaptation for another model-based grader is to use the same approach. In the Netflix example, a human-rater panel produces both the reference labels and the noise floor, the acceptance band is relative to that noise floor rather than a fixed number, the same comparison is re-run on the items shift reaches first, and the relabelled sample doubles as fresh evaluation (and training) material so the benchmark keeps pace with the distribution.