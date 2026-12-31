---
chunk_kind: "child"
pattern_id: "B.5.QD"
pattern_title: "Develop a Question from a Result or Construction"
section_id: "B.5.QD:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.QD/B.5.QD__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "B.5.QD — Develop a Question from a Result or Construction"
  - "B.5.QD:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 56424
line_end: 56434
dependencies:
  - "B.5.MPC"
  - "B.5.RA"
  - "B.5.RR"
  - "C.11.DUA"
  - "C.39"
  - "C.40"
  - "E.10.INT"
keywords:
---

### B.5.QD:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
|---|---|
| Appending exceptions until a refuted claim survives, while losing the original use. | Locate the step the counterexample defeats. Try the original use on a case the extra premise would exclude. If the case still matters, find another argument or state what prevents the result there. |
| Treating a failed lemma as a refutation of the main conjecture. | Recover which argument used the lemma and what remains undecided; investigate an alternative step where useful. |
| Generating many syntactic variants and counting them as progress. | Work a variation that changes an available construction, an answer or a useful distinction. |
| Asking for a unique prediction from information shared by physically different continuations. | Exhibit the differing cases; obtain sufficient state information or return a useful bound. |
| Discarding a useful operation once it has given the requested answer. | Inspect the intermediate results. What else could you obtain by combining them or applying the operation after a change (§§4.2.2, 5.3)? |
| Making proof of eventual usefulness a prerequisite for exploration. | Identify the nearer inquiry or construction the question can enable and compare that contribution with its cost. |

