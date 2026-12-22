---
chunk_kind: "child"
pattern_id: "A.11.OP"
pattern_title: "Decision-Relevant Least Action and Operational Parsimony: When to Make a Step Mandatory"
section_id: "A.11.OP:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/A.11.OP/A.11.OP__002_problem-frame.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "A.11.OP — Decision-Relevant Least Action and Operational Parsimony: When to Make a Step Mandatory"
  - "A.11.OP:1 — Problem frame"
line_start: 30146
line_end: 30183
dependencies:
  - "A.10"
  - "A.11"
  - "A.11.OP"
  - "A.15.1"
  - "A.15.7"
  - "A.19"
  - "A.3.1"
  - "A.3.2"
  - "B.3"
  - "C.11"
  - "C.11.DUA"
  - "C.19.2"
  - "C.42"
  - "E.11.PUA"
  - "E.11.PUR"
  - "E.13"
  - "E.23"
  - "E.5"
keywords:
---

### A.11.OP:1 - Problem frame

**Use this when.** Someone proposes making a new or existing step compulsory. Who would lose which result, basis for a decision or means of recovery if the step were omitted? Would they lose it on every occasion or only in circumstances the performer can recognize in time?

The `EntityOfConcern` is the proposal to make the step mandatory in a particular use. Start with the work the rule would affect. Identify the nearest decision, result, assurance or recovery that depends on the step. This sets the horizon for judging its contribution. A rule about repeating work also calls for a look at what is already available.

**First useful result.** Say where the step contributes and what that contribution warrants.

- Propose a rule for the cases in which leaving the choice open would put a needed contribution at risk and the proposed step is feasible and worth its cost. Identify who can adopt the rule.
- Where leaving it optional is safe, allow omission within the discretion available. Preserve what other uses need. Before relaxing several rules, check what would happen if performers exercised those freedoms together (§4.2).

Apply a rule already in force on its own terms, including any exceptions (§4.4).

For a proposed inquiry whose worth is still open, use `C.11.DUA` to compare what can be gained with feasible effort, delay, opportunity cost and downside; use `C.11` when a current chooser and options need a local choice. Finish with the supported answer and feasible continuation, which may retain the current action, narrow a claim or decline an unsupported use.

For ordinary use, a short explanation of the decision and what depends on it suffices. Keep a record when another participant needs one.

**Examples of contributions to check before adopting a rule.**

- A team has added a second status update before a repair decision. Every possible status leaves the same repair action, and no later user relies on the duplicate update.
- A laboratory considers a bounded probe that leaves today's setup unchanged but can determine which of two methods will be used next week.
- A release route contains both a deterministic build step that creates the selected publication and an assurance check whose evidence is consumed by the release decision.

For each proposal, identify which work depends on the step and how. That tells you where to look for the consequence of leaving it out, even if today’s decision stays the same.

**What goes wrong if missed.** Steps accumulate because each sounds prudent. They take time from the work they were meant to support. The opposite error removes exploration, deterministic realization, safety evidence, recovery support or a discriminating cue because the next administrative action stays the same.

**What this buys.** A team can cut redundant work while preserving a needed result, a later choice, the evidence for a decision or a way to recover.

**Not this pattern when.**

- When the question is the force or applicability of an instituted obligation, use its direct authority. Apply A.11.OP only to discretionary apparatus inside the space it leaves. If the present question concerns the obligation's merits, use `C.11.DUA` to examine its protective contribution, burden and feasible amendment; that appraisal does not cancel its current force.
- When several already qualifying alternatives need comparison, use their direct choice, apparatus, architecture, or Method Engineering pattern.
- When the question is whether a new durable ontology value should exist, use `A.11`.
- When the question is how to use an already selected pattern, use `E.11.PUA` or `E.11.PUR`.
- When ongoing Work needs one next action chosen from current facts, use `A.15.7`.
- When an available direct-kind apparatus is already being configured for a declared use, use `C.19.2` for that application question.

