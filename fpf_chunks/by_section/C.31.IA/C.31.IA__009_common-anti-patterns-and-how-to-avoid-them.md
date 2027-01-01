---
chunk_kind: "child"
pattern_id: "C.31.IA"
pattern_title: "Group Changes for Independent Adoption"
section_id: "C.31.IA:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.31.IA/C.31.IA__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.31.IA — Group Changes for Independent Adoption"
  - "C.31.IA:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 87774
line_end: 87781
dependencies:
  - "C.31"
  - "C.32"
  - "C.32.CONWAY"
  - "C.32.MWA"
  - "C.36.RP"
  - "E.8.ML"
keywords:
---

### C.31.IA:8 - Common Anti-Patterns and How to Avoid Them

| Temptation | What it misses | What to try |
|---|---|---|
| Put every change involved in a failure into one group. | Several different ties may each suffice. | Ask which combinations within the proposed group must remain available (§4.4). |
| Announce one date and assume the old practice is gone. | Recipients may switch at different times. One may switch on one job and keep the earlier version on another. | Establish when each recipient can use the new provision for each job and when support for the old one can end. |
| Count all working arrangements when checking a restricted offer. | An arrangement nobody can select can hide a missing one in the count. | Filter the complete table by the actual offers first (§4.4.1). |

