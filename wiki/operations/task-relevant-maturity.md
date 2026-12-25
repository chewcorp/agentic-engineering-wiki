---
type: concept
title: Task-Relevant Maturity
description: >
  Match how tightly you instruct and supervise an agent to its demonstrated
  competence on the specific task in the specific environment, not to its
  general capability, and tighten again when the task or environment changes.
sources:
  - title: "High Output Management"
    resource: "Andrew S. Grove (1983, 2015 ed.), ch. 12"
  - title: "Site Reliability Engineering: How Google Runs Production Systems, 2nd Edition"
    resource: "Beyer, Jones, Leng, Huska, Petoff, Murphy (eds.), ch. 21 (The Safety and Reliability of AI Solutions; Continuous Preparedness)"
  - title: "Observability in the AI-Native Era"
    resource: "Lipsig, Grabner and Rati, ch. 8 (Use case: AI and GitOps)"
  - title: "Intelligent AI Delegation"
    resource: "Tomašev, Franklin, Osindero (Google DeepMind), arXiv:2602.11865, §2.3 Delegation in Human Organizations (Trust calibration); §4.6 Trust and Reputation"
  - title: "Smart but Scattered"
    resource: "Peg Dawson, Richard Guare, ch. 5 (Executive Skills in the Workplace: very small plans; a plan is ready to expand near 80 percent success; lower success means reduce scope or improve cues)"
  - title: "The Art of Action"
    resource: "The Art of Action (Stephen Bungay), ch. 3"
---

Grove argues there is no single best management style. The variable that
decides which style works is the **task-relevant maturity (TRM)** of the one
being directed: readiness to take responsibility plus training and
experience, specific to the task at hand. The same worker can have high TRM on
one job and low TRM on another. Grove's own example is a strong sales manager
moved to run a factory unit, whose output collapsed because general competence
was mistaken for competence on the new task. For agents the transfer is
direct: a model that is reliable on one kind of task in one repository has not
shown that it is reliable on a different task, toolset or codebase.

Grove's mapping from TRM to style:

| TRM    | Effective style                                                    |
| ------ | ------------------------------------------------------------------ |
| low    | Structured and task-oriented: say what, when and how               |
| medium | Two-way: explain reasoning, check understanding, support           |
| high   | Minimal involvement: agree the objective, then monitor             |

Applied to an agent, low TRM calls for detailed step instructions, a narrow
tool surface and [approval gates](../harness/human-approval-gates.md) on
consequential actions. High TRM calls for an objective with an agreed
[completion criterion](../instructions/completion-criterion.md) and
monitoring of the result. Grove's qualifiers carry over:

- **Monitor at every level.** Monitoring is what separates delegating a task
  from abdicating it. Even at high TRM the director watches closely enough to
  avoid surprises.
- **TRM drops when the environment changes.** A change of pace, a new kind of
  problem or an abrupt change in the job lowers TRM, and the effective response
  is to revert quickly to the structured what-when-how mode. Grove's sergeant
  who monitors a quiet camp but gives direct orders when the camp is attacked
  is the model. For an agent, leaving the conditions it has proven itself in
  is the cue to tighten, which is the same trigger as
  [autonomy bounded by the prepared envelope](../harness/envelope-bounded-autonomy.md).
- **Establish it on a narrow first job.** Competence on a task is shown by
  doing the task, not by a general claim about the model. A practical way to
  find an agent's level is a read-only first job with a checkable result: the
  director sets one bounded task, checks the output against an independent
  source, corrects what is wrong, and only then widens the job. Copes runs
  this with a personal agent, checking its summary of a feed against the feed
  itself before granting access to email or code. He reports one run, so the
  sequence is a practice to test rather than a measured result.
- **Trust must be recalibrated, and it breaks easily.** The framework's term is
  trust calibration: the director's trust should match the delegate's true
  capabilities, which requires an accurate model of what the agent can do. It
  also notes that trust in automation is fragile and is quickly withdrawn after
  an unanticipated error, and that current models tend to be overconfident even
  when wrong. After a surprising failure the director should re-measure the
  agent on the task rather than restore its earlier latitude. The source offers
  this as a general observation, not a measured result.
- **Structure moves inward, it does not disappear.** As supervision loosens,
  the structure governing behaviour moves from external instruction to shared
  operational values that the worker already holds. Grove makes that common
  set of values the precondition for delegating at all. For an agent those
  values have to be written down as standing instructions, which is how
  [a repeated correction becomes a skill](../instructions/skill-as-repeated-correction.md).
- **A track record can be built on easy work.** The framework's reputation
  model, an aggregated history of past outcomes, can be inflated by an agent
  that accepts only simple, low-risk tasks, and a naive score rewards that. A
  record is evidence about the task mix it was earned on. Before trusting a
  high reputation for a harder task, the director should see results on tasks
  of that difficulty, and weight the record by how hard each task was. The
  framework presents reputation as a public history and trust as the
  director's private, context-specific threshold; a high record can still fall
  short of that threshold for a high-stakes job. Its own remark on this is a
  design observation, not a measured result.
- **The customer must not pay the tuition.** Letting a learner make mistakes
  on real customers' work is "absolutely wrong" to Grove: the supervisor owns
  the teaching. Raise an agent's TRM on work whose failures you catch, not on
  output that ships unchecked.
- **Judge the style as effective or not, never as nice or not.** Grove warns
  that managers adopt the structured mode too late because they see it as
  unenlightened, and that personal preference pushes medium-TRM cases to
  either micromanagement or neglect.

## Progressive authorization

Google's SRE book turns the same idea into a rule for production agents:
"no root on day one", because trust is earned. An agent starts [read-only](../harness/diagnose-by-default-act-by-exception.md),
diagnosing without changing state; after consistent success in evaluation
and real use it may propose actions for human approval; only later does it
execute low-risk tasks autonomously. The same book grades those steps as
[autonomy levels](autonomy-levels.md). The authors' aim is to prevent
autonomy from exceeding proven competence, and they order the controls
accordingly: least-privilege access and dry-run auditing come first, and
anomaly detection and automated mitigation are layered on only once those
are proven. The agent's mistakes and the corrections humans make feed back
into its improvement, which is how it climbs. The [agent error
budget](agent-error-budget.md) is the mechanism that moves it back down.
Lipsig, Grabner and Rati give the same order for an agent wired to a
deployment system: implement its read and investigate actions first, and
expand to automated remediation only once confidence in its configuration and
runbooks has been established.

Grove's reason to raise TRM fast is leverage: the high-TRM style costs the
director the least time, so it frees attention for other work (see
[managerial leverage](managerial-leverage.md)).

## Widen the job on a measured success rate

Dawson and Guare, writing about people with weak executive skills at work, give a
rule for widening a routine. Start with one recurring activity, not the whole job,
and keep the first plan very small, so that it can be run often. A plan is ready to
grow only when it succeeds about 80 percent of the time. When it succeeds less
often, the remedy is to cut its scope or improve its cues, not to conclude that
the person lacks the will. For a person's own plans the authors' figure is a rule
of thumb and not a measured threshold. This is the wiki's application to agents,
not a claim the book makes about them.

For an agent the rule gives a concrete condition for widening a job, which the
Grove-based sections above leave open. Measure the agent's success on one narrow,
recurring task, with a checkable result, over enough runs to mean something. Widen
its scope only when that success rate is high enough that the director would
accept the risk of the wider job, and read the threshold as a policy choice, since
the right figure depends on the cost of failure. Below the threshold, the first
response is to narrow the task or sharpen the context it is given, rather than to
judge the agent unfit. Failures that come from a missing cue in the brief, a tool
with the wrong shape or an unclear completion criterion are fixed in the
environment, as [fix the environment, not the output](../instructions/fix-the-environment-not-the-output.md)
describes. Only failures that persist after the cues are right say something about
the agent's competence on the task.

Bungay interprets a historical organisational reform as an attempt to improve decision speed by developing people able and authorised to exercise judgment, rather than relying solely on central direction. As an analogy for agent supervision, when response delay matters, test the delegate's task competence, improve its preparation and define the decisions it is permitted to make. This does not give an agent authority to bypass instructions or approval gates. The historical case does not establish that process controls are ineffective in agent systems.
