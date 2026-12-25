---
type: concept
title: Error Is a Symptom, Not a Cause
description: Treat an agent error as a clue to possible mismatches among task, model and harness. Test the alternatives before assigning a cause.
sources:
- title: The Field Guide to Understanding 'Human Error'
  resource: The Field Guide to Understanding 'Human Error' (Sidney Dekker), ch. 1
---

Sidney Dekker's *The Field Guide to Understanding 'Human Error'* (ch. 1) contrasts two views of failure. The comparison below proposes a diagnostic analogy for agent runs.

The view to avoid — what Dekker calls the old view or bad apple theory — assumes the underlying system is basically safe: failures are unexpected disruptions introduced by unreliable, erratic individual performers. The familiar finding that human error contributes to most accidents becomes a statement about people. Read for agents, this view says the model is fine, the harness is fine, the instructions are fine, and this particular agent — or this generation of model — is the problem. Its standard countermeasures follow from that reading and fail in recognisable ways:

- **Reprimand or termination.** Dekker argues that punishment can discourage people from reporting mistakes while leaving error traps intact. Protect human reporting. An agent’s reporting behaviour needs separate investigation of the model, its instructions and the available channel.
- **Imposing more rules and procedures.** More written rules collide with the gap between work as written and work as done, and drive the real adaptations underground. The wiki's imagined-versus-actual-work and compliance-ratchet notes carry the same mechanism.
- **Demanding vigilance ("try harder").** Slogans and exhortations treat attitude as the cause while displaying ignorance of the operational constraints the performer actually faced. The wiki's fix-the-environment-not-the-output note transfers this: change the environment rather than telling the agent to be more careful.
- **Swapping in automation.** Automation does not remove the work; it changes it, adding new cognitive burdens and novel paths to breakdown. Replacing a failing agent with a different checker, tool or pipeline reorganises the failure modes rather than eliminating them.

James Reason's formulation (quoted in Dekker) is the anchor: rather than being the main instigators of an accident, operators tend to be the inheritors of system defects created by poor design, faulty installation, poor maintenance and bad management decisions — their part is usually "adding the final garnish to a lethal brew whose ingredients have already been long in the cooking." For an agent, the defect sources sit upstream in the harness: context as delivered, tool contracts, instruction structure, and the constraints the task imposed.

The chapter dismantles the accident-proneness tradition: early twentieth-century studies claimed a small fraction of workers produced most accidents and recommended screening or dismissal, but the statistics failed to control for exposure to risk (drivers assigned dense urban routes face more hazard than rural ones), and by the 1940s–50s such claims had lost predictive validity. As technology's complexity grew, error came to be seen as a function of the interface, the task design and the environment — a shift from asking *who is responsible* to asking *what is responsible*. A practitioner who repeatedly struggles signals a mismatch between the performer, the task and the system, and the chapter treats resolving that mismatch — through recruitment, selection and continuous retraining — as an organisational responsibility rather than an individual moral failure.

For a failed run, test whether the task exceeded the model’s capabilities, instructions conflicted, or the harness withheld necessary information or tools. Compare runs under controlled changes before deciding whether to change the task, model or harness.