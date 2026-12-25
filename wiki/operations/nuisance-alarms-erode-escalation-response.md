---
type: concept
title: Nuisance Alarms Erode the Response to Real Escalations
description: Frequent nuisance alarms may dull human responses to escalation. Check the actual cause of missed alerts for each recipient.
sources:
- title: 'Engineering a Safer World: Systems Thinking Applied to Safety'
  resource: 'Engineering a Safer World: Systems Thinking Applied to Safety (Nancy G. Leveson), ch. 11 (secs. 11.6-11.7)'
---

In Leveson's tank-overflow case (*Engineering a Safer World*, ch. 11), the high-level alarm had falsely tripped about once a month because of sampling errors in the feeder instrument, which had been erratic for a year and a half; its repair work order was a month old, the instrument had been "fixed" two weeks earlier, and it was clearly not working. The alarm had never before signaled a genuinely dangerous level. When it finally did, the operator acknowledged it, decided the liquid was merely "tickling" the sensor, turned the alarm off, and attended to other work. The tank then overflowed.

The official report's response was that "operator duty to respond to alarms needs to be reinforced with the work force." Leveson calls this inadequate because it ignores why the operators behaved as they did: the alarm's credibility had been degraded by its own false-trip rate, its feeder instrumentation, and the absence of any designated critical-alarm category — the report itself concedes that marking some alarms as critical might have drawn more attention. The response she documents is what a regularly noisy channel teaches: acknowledge and move on.

For a channel through which an agent alerts a human director, repeated nuisance alarms may lead the recipient to pay less attention. Check whether genuine alarms are distinguishable and acted on. If an agent receives alerts, inspect routing, suppression rules and run traces before explaining a missed response. Repetition alone does not show learning across runs.