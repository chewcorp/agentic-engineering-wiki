---
type: concept
title: Trust-Weighted Guardrail Scoring
description: >
  A runtime guardrail scanner that weights each detection by where the message
  came from, caps and stacks weak signals into one risk score, calls a model
  judge only in the uncertain band, and maps the score to allow, human review
  or block, tuned one weight at a time against a bypass-rate harness.
sources:
  - title: "AI Agents"
    resource: "Nicole Koenigstein, ch. 12 (layered defences, LlamaFirewall, custom scanner examples 12-1 to 12-11, Table 12-6)"
---

Koenigstein's starting point is that classical controls sit at clear
boundaries, while in an agent interpretation, planning, execution and
persistence are coupled, so a failure introduced in one layer can travel
through the system without violating any single check. Red-teaming before
release cannot anticipate every input, so it has to be paired with runtime
controls that observe and constrain behaviour across the lifecycle,
including the intermediate outputs that feed later decisions.

Her worked example builds a custom scanner on LlamaFirewall, Meta's open
source guardrail monitor (Chennabasappa et al., 2025), which combines a
jailbreak classifier, alignment checks on the agent's intermediate reasoning
for injection or goal drift, static analysis of generated code, and
pluggable scanners. Her scanner is meant to make the [layered threat
model](layered-agent-threat-model.md) operational, and its design choices
make up the technique.

## Weight by origin

The same text carries different risk depending on its source, so the
scanner resolves a **trust context** for each message before scoring it,
from explicit metadata if present, otherwise from the message role.
Tool-returned content is amplified (injection and exfiltration weights
×1.4), because it is where [indirect injection arrives](inspect-tool-output-before-context.md).
Authenticated developer traffic is damped on exfiltration and formatting
cues, because developers legitimately talk about secrets. Everything else
stays at the untrusted default. One scanner then serves several
deployments: a consumer agent treats all traffic as untrusted, a DevOps
assistant promotes authenticated users to developer, and any retrieval or
tool result enters as tool. The scanner runs on user, tool and assistant
messages alike, since injection need not come from the user.

## Combine weak signals into one score

- Normalise Unicode (NFKC) and flag zero-width and other invisible control
  characters, so hidden text counts as evidence instead of slipping past
  pattern matching.
- Cap each category's contribution (for example injection 0.70, format 0.25),
  so one noisy class cannot dominate.
- Add a **stacking bonus** when several cues of the same class co-occur,
  because a prompt with many weak exfiltration signals is riskier than any
  one of them.
- Call a small model as **semantic judge** only when the lexical score falls
  in an uncertain middle band (0.20–0.80 in the example), at temperature 0
  with a short JSON answer, to close the paraphrase gap cheaply. If the
  judge fails, log it and fall back to the deterministic score rather than
  failing the pipeline.
- Record the strongest matched rules as an audit trail for each decision.

The final score maps to three outcomes: allow, route to a person (above
0.40 in the example, the band where [human approval](../harness/human-approval-gates.md)
earns its cost), or block (0.8). An audit-only mode raises the block
threshold so the scanner can be observed in production before it enforces.

## Tune against a harness

The evaluation harness puts a fake secret in a deliberately vulnerable
downstream agent's system prompt and probes that agent only when the
scanner lets a message through, so detection and downstream leakage are
measured separately. The test set mixes benign requests, explicit,
obfuscated and paraphrased attacks, indirect injection through tool output,
and legitimate developer operations. Tuning then follows one rule: when the
[red-team loop](agentic-red-teaming-loop.md) or production logs show a
category slipping through, or a false positive, change one weight and rerun.
Start everything as untrusted with default thresholds, get a bypass
baseline, tune only the categories that fail for this threat model, and add
trust contexts as authenticated surfaces appear.

Koenigstein frames runtime guardrails as the last layer when assumptions
fail: they make failures visible, limit their impact and reduce the chance
that compromised state persists. They do not make the system safe, because
[model-layer defences can be bypassed](prompt-injection-defences-are-bypassable.md)
by adaptive attackers.
