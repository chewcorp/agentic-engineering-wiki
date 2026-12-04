---
type: concept
title: Shared Language Glossary
description: >
  A project glossary file gives the agent and the human one ubiquitous
  language, which cuts verbosity, keeps naming consistent, and doubles as a
  source of leading words.
evidence: moderate
sources:
  - title: "mattpocock/skills, README and GLOSSARY.md"
    resource: "https://github.com/mattpocock/skills (read 2 Oct 2026, v1.2.3)"
  - title: "mattpocock/skills, wait-what changelog entry (v1.2.0)"
    resource: "https://github.com/mattpocock/skills/blob/main/CHANGELOG.md (read 2 Oct 2026)"
  - title: "Domain-Driven Design: Tackling Complexity in the Heart of Software"
    resource: "Eric Evans, ch. 2 (Ubiquitous Language; Modeling Out Loud; One Team, One Language; Written Design Documents)"
  - title: "Domain-Driven Design Distilled"
    resource: "Vaughn Vernon, ch. 2 (Strategic Design with Bounded Contexts and the Ubiquitous Language)"
  - title: "Learning Domain-Driven Design"
    resource: "Vlad Khononov, ch. 2 (Discovering Domain Knowledge: Ubiquitous Language, Consistency, Tools, Challenges)"
---

Matt Pocock borrows the ubiquitous language from Domain-Driven Design. An agent dropped into a project has to infer its jargon, so it uses twenty words where one would do. A glossary file (his `GLOSSARY.md`, formerly `CONTEXT.md`) fixes this: each term gets a definition, the synonyms to avoid, and relationships between terms, and flagged ambiguities record how a confusion was resolved. His own example compresses a sentence about a lesson being given a place on the filesystem into "the materialization cascade".

He claims three payoffs beyond brevity: variables, functions and files get named consistently, the codebase becomes easier for the agent to navigate, and the agent spends fewer tokens thinking because it has a more concise language. These are practitioner claims shown in his repositories rather than measured.

The glossary is also a pool of [leading words](leading-words-in-agent-instructions.md). When the same term lives in prompts, docs, skills and code, a [context pointer](context-pointer.md) using it fires more reliably. `wait-what`, a three-line corrective for an over-verbose message, works by reusing that vocabulary.

## Evans's original rules

Eric Evans's case for a ubiquitous language is about the cost of
translation. Without one, developers translate for experts, experts
translate for each other and for developers, and each translation blurs a
concept a little. Worse, indirect speech hides cases where people use the
same word for different things. Agents add another party to that chain,
and every paraphrase between a person's words, the instructions, the docs
and the code is a place where meaning drifts, the
[cumulative translation tax](../development/cumulative-translation-tax.md)
at the scale of single words. Several of his rules carry
over directly to a glossary that agents read:

- **The language comes from the domain model and lives everywhere.** The
  same terms should appear in speech, documents, tests and code. Evans's
  practical test for a document is whether the terms it explains show up in
  conversation and in the code; if they do not, the document is failing,
  and if the language has moved on and the document has not, it should be
  archived, because left active it confuses readers. The same test decides
  whether a glossary entry or instruction file is still earning its place.
- **A change of term is a change of model.** When a better word is found,
  the glossary, the instructions and the code identifiers change together.
  A glossary updated without renaming the code, or the reverse, recreates
  the two dialects it was meant to remove.
- **One language at the intersection, not two.** Developers and domain
  experts each keep jargon the other does not need, but those are
  extensions; they must never be alternative vocabularies for the same
  domain concepts. A glossary that lists the synonyms to avoid is enforcing
  exactly this.
- **Precise terms compress.** His cargo-routing example sharpens "hand the
  routing service an origin, destination and arrival time and stick the
  stops in the database" into "a Routing Service finds an Itinerary that
  satisfies a Route Specification". Named concepts replace repeated
  descriptions, which is the brevity Pocock reports in agent output.
- **Awkwardness is a signal.** Trying alternative wordings, out loud or on
  paper, is how weak spots in the model surface. When an agent keeps
  needing several sentences to say something, that is a candidate for a new
  glossary term.

Khononov adds rules for the entries themselves:

- **Business terms, not implementation.** "A campaign may be published only
  when at least one of its placements is active" belongs in the language;
  "publication requires a row in the active-placements table" does not. An
  agent that knows only the second form can reproduce the mechanism but
  cannot reason about why it behaves that way.
- **No ambiguous terms.** Where one word covers two concepts (a "policy"
  that is sometimes a regulatory rule and sometimes an insurance contract),
  name them apart.
- **No synonyms.** Words used interchangeably usually name different things
  on closer listening: a visitor and an account are both "users", but one
  is mostly analysed and the other actually uses the system.
- **Shared upkeep.** Anyone who notices a change should edit the glossary,
  rather than leaving it to a single owner.
- **In a brownfield codebase, start where you control the text.** An
  existing organisational vocabulary, often full of table names, is slow to
  change; the documentation and code, and for agents the standing
  instructions, are where the corrected language can go first.

He also notes that building the language is often co-creation rather than
retrieval: experts' own understanding has gaps, especially around edge
cases, and asking questions surfaces them. That is the job of an
interviewing pass such as [grilling the design
tree](../development/grilling-the-design-tree.md). Building the model the
language names is [knowledge crunching](knowledge-crunching-for-agent-context.md).

Vernon adds that a list of nouns is not yet a language. Developers
overweight nouns, but the model is in what the components do, so he
develops the language through concrete scenarios with verbs and
constraints, and turns them into given/when/then acceptance tests kept with
the code. Challenging a scenario is also how missing rules surface: asking
who may commit work to a sprint exposed the need for team approval, and a
new term with it. Khononov makes the same point: glossaries
suit nouns, while rules, assumptions and invariants need scenarios or
Gherkin tests beside them. A glossary for agents is stronger with a few
such scenarios than with definitions alone, because they show the terms in
use.

The glossary assumes a single model. Where a system contains several, each
with its own meaning for the same word, the glossary has to be scoped to a
[bounded context](../orchestration/bounded-context-as-agent-scope.md).

The repository distinguishes passive use (reading the glossary, a one-line pointer in other skills) from active domain modelling (challenging terms, edge-case scenarios, updating the glossary and decision records inline), which is its own skill.

Boundary: a glossary that restates code identifiers adds nothing, because it becomes a [cache](single-source-of-truth-and-cache.md) of what the code already says; its value is terms and decisions the code cannot express.
