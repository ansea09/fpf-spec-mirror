---
chunk_kind: "child"
pattern_id: "B.5.2"
pattern_title: "Generate and Compare Candidate Explanations (Abductive Loop)"
section_id: "B.5.2:14"
section_title: "Admissible Transitions, Abort Paths, and Reopening"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.2/B.5.2__015_admissible-transitions-abort-paths-and-reopening.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "B.5.2 — Generate and Compare Candidate Explanations (Abductive Loop)"
  - "B.5.2:14 — Admissible Transitions, Abort Paths, and Reopening"
line_start: 53309
line_end: 53336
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

1. **Abort.** The prompt dissolves because the initiating anomaly or opportunity was misread, duplicated, or already answered elsewhere.
2. **Defer.** The available candidates or grounds do not support a qualified conjecture or a warranted preference. Preserve any supported candidates and the unresolved explanatory or comparison question. A separately warranted present action may proceed under C.11.
3. **Split.** When distinct questions require separate explanatory comparisons, distinguish those questions and their entry grounds. If the original question concerns how the contributions act together, identify what evidence or reasoning can connect their answers. Keep that question open until the connection warrants an answer.


#### B.5.2:14.3 - Reopening and rival reinstatement

On reopening, name the prior prime hypothesis and the new evidence, changed scope or contradiction that prompted review. Which rival returns or enters? Has the ranking changed, the account of the question, or the question itself? A changed question needs its own entry grounds (`B.5.2.0:4.2.1–4.2.2`).

**What if the rival is missing?** Did a filter exclude it, or did an observation contradict it? For a known entrant, trace the first exclusion if the records allow it (C.40:4.2.1). Reconsider the grounds. If it was never proposed, try constructing it (§4.2). If you can express it but the search missed it, try a directed change. If the form itself rules it out, change the representation (C.40:4.11).


#### B.5.2:14.4 - Scope discipline during iteration

Compare the scope of the candidate with the explanatory question. To use an explanation of one occurrence for a recurring phenomenon, identify what makes the account apply across the occurrences that matter. One decisive case can already refute an explanation claimed for every occurrence. A new question about a different setting can be pursued under a commission to explore. For a fixed assignment, give the supported answer to the question asked and identify any change of assignment that needs agreement.

