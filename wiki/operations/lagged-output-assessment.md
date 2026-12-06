---
type: concept
title: Assess Agent Output With Its Lag
description: >
  Judge an agent's output over a window that starts when its inputs changed, not when the output shows up, and when the output lags, weigh the agent's internal signals, such as retries, escalations and budget use, more heavily than the output that has not yet arrived.
sources:
  - title: "High Output Management"
    resource: "Andrew S. Grove (1983, 2015 ed.), ch. 13 (Assessing Performance: the time offset between activity and output, \"the light from distant stars\")"
---

Grove describes a manager whose organisation had a strong year on sales, margins
and products, and who was rated highly for it. The warning signs were there at the
time, in turnover and grumbling. The next year the organisation fell apart, and
Grove later concluded that the manager's performance had been improving in the second
year, and that the strong output of the first year reflected earlier, weaker work, the
"light from distant stars." The rating should have followed the internal measures rather
than the output that happened to be visible. He also gives the reverse case: a subordinate building a
production facility who had no output yet, and who deserved credit for progress
that had not yet shown up. This is the wiki's application to agents, not a claim
the book makes about them.

## Where the lag comes from in an agent fleet

A change to an agent's standing instructions, skills or tools reaches its output only
in the runs that start after the change, and its effects on the work can appear later
still, when the changed output is merged, deployed or used downstream. A defect that
shows up this week may have been introduced by a change made a fortnight ago. So a
review window that simply covers the last week judges the wrong period.

## What to do with the lag

- **Start the window at the change.** When judging a change to the standing material,
  compare the runs that started after it with the runs before, and allow for the
  time the output takes to show. The runs in the same week as the change are a poor test.
- **Trust the internal signals while the output lags.** Retries, escalations, budget
  overruns and repeated corrections move before the output does, which is the case
  Grove made against his own rating. These are the measures the
  [leading indicators](leading-indicators.md) note asks a director to pair with
  output, and they say most when the output is still arriving.
- **Credit progress that has not yet shown.** Where an agent has been set up for a
  slow task, such as a migration or a long evaluation, the director should judge
  whether its intermediate state is sound, as
  [outcome versus process monitoring](outcome-versus-process-monitoring.md) describes,
  and not treat the absence of output as failure.

The lag is also why a [short review period](objectives-and-key-results.md) matters:
a period that is too long averages the lag into the result, and one that is too short
judges changes before they could have shown.
