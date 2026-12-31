---
chunk_kind: "child"
pattern_id: "C.19"
pattern_title: "Explore-Exploit Live-Pool Governor"
section_id: "C.19:0"
section_title: "Use this when"
source_path: "FPF-Spec.md"
output_path: "by_section/C.19/C.19__002_use-this-when.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.19 — Explore-Exploit Live-Pool Governor"
  - "C.19:0 — Use this when"
line_start: 69738
line_end: 69774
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
- exploration continues without identifying which lines to retain, on what grounds and at what cost
- local option choice, pool policy, enactment planning, selector-result declaration, and publication availability collapse into one blurred result

#### C.19:0.2 - What this buys

- a treatment for each affected part together with grounds for adopting them jointly
- a way to decide when to revisit each treatment
- one repeatable way to preserve heterogeneity and frontier discipline without forcing inadmissible totalization

#### C.19:0.3 - First-minute questions

- Which live pool, frontier segment, or family region is under governance?
- Which lens or policy state is governing it?
- What could the next effort on each line make possible, and what would it displace (§4.0)? On those grounds, should we widen exploration, keep the frontier, narrow to a subset or sunset a line?
- If the question concerns none of those treatments, which subject pattern applies, and why is it no longer pool policy?
- What justifies active exploration or cheaper retention now, and what change would end that justification? Readiness for exploitation is a separate question.

#### C.19:0.4 - First output

For loop-engineering practice, use this first output only when the question is pool policy over live candidates such as loops, harnesses, workflows, method families, or framework seeds. A `C.19` record may say that the pool should widen, keep its frontier, narrow to an internal subset, or sunset a line under a declared lens. If the question leaves pool policy, retain the established result or qualified open question and use the handoff in `C.19:4.4`.

Which lines would you start, keep active, retain for later use or retire? State what changes under the governing policy, why the commitments fit together and what could prompt reconsideration. Ordinary prose can suffice. A reusable `PoolPolicyResult` records one treatment for the identified part (§4.1). Use `nextQuestionPatternLocator` under §4.4 when the question changes.

A claim-bearing account of the pool treatment is an episteme under `C.2.1`; identify its EntityOfConcern and claim content when that identity matters. An existing adequate account can supply it.

If the account cannot identify the pool, policy, treatment and relevant change trigger, state the missing basis; that pool-policy question remains open.

