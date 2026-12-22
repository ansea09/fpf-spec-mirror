---
chunk_kind: "child"
pattern_id: "C.19"
pattern_title: "Explore-Exploit Live-Pool Governor"
section_id: "C.19:0"
section_title: "Use this when"
source_path: "FPF-Spec.md"
output_path: "by_section/C.19/C.19__002_use-this-when.md"
commit_sha: "50938fb9bf4983689185df854daf4c2a14510a82"
heading_path:
  - "C.19 — Explore-Exploit Live-Pool Governor"
  - "C.19:0 — Use this when"
line_start: 65521
line_end: 65557
dependencies:
  - "A.10"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "B.3"
  - "C.11"
  - "C.11.CRC"
  - "C.16"
  - "C.17"
  - "C.18"
  - "C.24"
  - "C.40"
  - "E.10.LRN"
  - "E.17"
  - "E.24.PUB"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
  - "already-live candidate pool"
  - "audience availability"
  - "change trigger"
  - "explore-exploit"
  - "governing lens"
  - "keep frontier"
  - "narrow to subset"
  - "pool-policy result"
  - "publication face"
  - "publication occurrence"
  - "selector-facing declaration"
  - "sunset line"
  - "widen"
---

### C.19:0 - Use this when

Use C.19 when several candidate lines, family regions or frontier segments remain live and the question is how to treat that pool: widen exploration, keep the frontier, narrow to a subset or sunset a line. Name the governing policy and what would justify changing the treatment. Use C.11 when the remaining question is a local choice among fixed options.


If a proposed pool policy depends on *learning progress*, information gain, novelty or a result first suggested by a cue, identify what was obtained. Use `E.10.LRN` when the meaning of *learning* is unclear and `A.10` when you need to retrace the evidence. Use `C.17` for characterization and `C.18` for the generation history, archive, front or a change in the space of possibilities. If you still need to establish what a proposed finite change contributes, compare it with continuing without that change (`C.11.CRC`). Use `C.11` to choose an option or probe. Continue here only for a policy over a live pool.

#### C.19:0.1 - What goes wrong if missed

- scalarized top-1 picks are mislabeled as "the frontier", so it becomes unclear whether the result names one lens-ranked winner or the admissible live set
- exploration continues without one named pool, one named governing lens, or one explicit next treatment
- local option choice, pool policy, enactment planning, selector-result declaration, and publication availability collapse into one blurred result

#### C.19:0.2 - What this buys

- one explicit pool-governance result for exploration, graduation, narrowing, and sunset treatment
- one explicit link from lens or policy state to the next pool-side treatment
- one repeatable way to preserve heterogeneity and frontier discipline without forcing inadmissible totalization

#### C.19:0.3 - First-minute questions

- Which live pool, frontier segment, or family region is under governance?
- Which lens or policy state is governing it?
- Is the next admissible pool treatment to widen, keep the frontier, narrow to a subset, or sunset a line?
- If the question concerns none of those treatments, which subject pattern applies, and why is it no longer pool policy?
- What justifies active exploration or cheaper retention now, and what change would end that justification? Readiness for exploitation is a separate question.

#### C.19:0.4 - First output

For loop-engineering practice, use this first output only when the question is pool policy over live candidates such as loops, harnesses, workflows, method families, or framework seeds. A `C.19` record may say that the pool should widen, keep its frontier, narrow to an internal subset, or sunset a line under a declared lens. If the question leaves pool policy, retain the established result or qualified open question and use the handoff in `C.19:4.4`.

When a treatment is supported, state the live pool, governing policy, treatment and the event that would justify changing it. A sufficient ordinary explanation can complete that result. To record it for reuse, use `governingLens` and one `currentTreatment` token from the closed set `widen | keep_frontier | narrow_to_subset | sunset_line`. When a missing fact or commitment can change the treatment, report what is established and identify what would settle the choice. Use `nextQuestionPatternLocator` from `C.19:4.4` when another question has become current.

A claim-bearing account of the pool treatment is an episteme under `C.2.1`; identify its EntityOfConcern and claim content when that identity matters. An existing adequate account can supply it.

If the account cannot identify the pool, policy, treatment and relevant change trigger, state the missing basis; that pool-policy question remains open.

