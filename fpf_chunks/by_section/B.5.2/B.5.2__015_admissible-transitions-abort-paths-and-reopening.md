---
chunk_kind: "child"
pattern_id: "B.5.2"
pattern_title: "Generate and Compare Candidate Explanations (Abductive Loop)"
section_id: "B.5.2:14"
section_title: "Admissible Transitions, Abort Paths, and Reopening"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.2/B.5.2__015_admissible-transitions-abort-paths-and-reopening.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "B.5.2 — Generate and Compare Candidate Explanations (Abductive Loop)"
  - "B.5.2:14 — Admissible Transitions, Abort Paths, and Reopening"
line_start: 56987
line_end: 57014
dependencies:
  - "A.10"
  - "A.16"
  - "A.22.CGUS"
  - "A.6.P"
  - "B.3.3"
  - "B.4.1"
  - "B.5"
  - "B.5.2.0"
  - "C.28.CM"
keywords:
---

### B.5.2:14 - Admissible Transitions, Abort Paths, and Reopening

The abductive loop keeps its outcomes distinct so the recipient can tell whether it receives a qualified conjecture, deferred rivals, or a prompt that needs reopening. None of these outcomes by itself establishes an assurance level or an evidence-acquisition commitment.

#### B.5.2:14.1 - Relation to `B.4.1` and `A.16`

`B.4.1` and `A.16` help preserve and clarify the initiating publication. Starting comparison before the question meets `B.5.2.0`'s entry conditions is premature. Once it meets them and the recipient needs rival explanations, keeping it as a cue delays the inquiry.

#### B.5.2:14.2 - Abort, defer, and split cases

Not every abductive run should end in a prime hypothesis. Three non-selection outcomes are admissible:

1. **Abort.** The prompt dissolves because its grounds were misread or its question was already answered. If two requests duplicate one another, preserve any answer still owed to either recipient.
2. **Defer.** The available candidates or grounds do not support a qualified conjecture or a warranted preference. Preserve any supported candidates and the unresolved explanatory or comparison question. A separately warranted present action may proceed under C.11.
3. **Split.** When distinct questions require separate explanatory comparisons, distinguish those questions and their entry grounds. If the original question concerns how the contributions act together, identify what evidence or reasoning can connect their answers. Keep that question open until the connection warrants an answer.


#### B.5.2:14.3 - Reopening and rival reinstatement

Recover the earlier decision and its grounds from the comparison. Which conjecture, if any, was preferred? Which rival might return or enter now? Trace the new evidence, scope or conflict to the first conclusion it affects, including a decision to stop, defer or split. Reassess the affected rivals, ranking and question. A new question needs entry grounds (B.5.2.0:4.2.1–4.2.2).

**Missing rival?** Recover what [reached comparison](https://fpf.tools/C.40:4.8.4). If a rival was proposed, trace its first exclusion where possible (C.40:4.2.1). Did it fail a filter or contradict an observation? Reconsider the grounds. To introduce a rival try §4.2. Direct the search if it missed an expressible alternative. Change the representation if it precludes one (C.40:4.11).


#### B.5.2:14.4 - Scope discipline during iteration

Compare the scope of the candidate with the explanatory question. To use an explanation of one occurrence for a recurring phenomenon, identify what makes the account apply across the occurrences that matter. One decisive case can already refute an explanation claimed for every occurrence. A new question about a different setting can be pursued under a commission to explore. For a fixed assignment, give the supported answer to the question asked and identify any change of assignment that needs agreement.

