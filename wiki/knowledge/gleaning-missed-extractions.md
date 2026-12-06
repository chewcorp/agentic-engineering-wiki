---
type: concept
title: Gleaning Missed Extractions
description: >
  When an LLM extracts entities or relations from a source chunk into a knowledge store, ask it afterwards what it missed and repeat the extraction until a yes-or-no completeness check passes or a round limit is reached, so that larger chunks do not silently lose items.
evidence: moderate
sources:
  - title: "From Local to Global: A GraphRAG Approach to Query-Focused Summarization"
    resource: "Edge et al., Appendix A.2 (self-reflection and gleaning during entity extraction; the chunk-size comparison on a HotPotQA sample; Figure 3 on self-reflection iterations)"
---

Building a knowledge graph from documents means running an extraction prompt over
each chunk of source text, and the chunk size is a trade-off. Larger chunks need
fewer calls, which is cheaper. The GraphRAG authors report that the model pulls
out fewer entity references from a larger chunk: on a sample of HotPotQA
questions, GPT-4 extracted almost twice as many entity references from 600-token
chunks as from 2400-token chunks. Cost pushes toward large chunks, and recall
pushes back.

Their remedy is gleaning, a self-reflection step after the first extraction. The
extracted items are fed back to the model with a question that asks, in a forced
yes-or-no form, whether everything was captured. If the answer is no, a
continuation prompt says that many items were missed, and the model tries again
for the ones it left out. The loop runs for a set number of rounds at most. In the
paper's Figure 3, the self-reflection rounds recovered entity counts that would
otherwise be lost at larger chunk sizes, which let those larger chunks be used
without a loss in quality. The paper reports this as a comparison on one dataset
and one model generation, so it is one study, not a general measurement.

## Applying it to an agent's memory writes

Any agent that writes structured memory from source documents, such as entities,
facts or claims, meets the same trade-off. The pattern transfers directly:

- Run the extraction on the chunk as usual, then ask the completeness question as
  a separate call, so the check is not the extraction being asked to judge itself.
- Accept the completeness answer only as "no, something was missed" or "yes".
  Forcing a binary answer makes it easy to read.
- Cap the rounds. Each round is a model call, and a model that always finds one
  more item would loop without end, so the cap is the budget.
- Use the gain to choose the chunk size. Gleaning makes a larger chunk affordable,
  and the right size is the one where the extra rounds stop paying for themselves.

The check does not confirm that the items extracted are correct, only that
nothing obvious was left out. The records written this way are the kind [structured memory updates](structured-memory-updates.md)
cover. Validation of what is written belongs to the
[validate-before-durable-memory-write](validate-before-durable-memory-write.md)
step, and the [chunking strategy](chunking-strategy.md) sets the chunk size that
gleaning then works on.
