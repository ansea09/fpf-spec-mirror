---
chunk_kind: "child"
pattern_id: "C.32.ACE"
pattern_title: "Architecture Characteristic Eval Programs"
section_id: "C.32.ACE:2"
section_title: "Problem"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ACE/C.32.ACE__003_problem.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.32.ACE — Architecture Characteristic Eval Programs"
  - "C.32.ACE:2 — Problem"
line_start: 90045
line_end: 90052
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.19"
  - "A.19.CPM"
  - "A.2.6"
  - "A.3.1"
  - "A.3.2"
  - "A.6.1"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.25"
  - "C.32"
  - "C.32.ACS"
  - "C.32.HCS"
  - "C.32.MLAO"
  - "C.32.PAD"
  - "E.13"
  - "E.22"
  - "E.23"
  - "G.5"
keywords:
  - "architectural fitness functions"
  - "architecture-characteristic eval program"
  - "comparison input"
  - "current-architecture evaluation"
  - "eval result"
  - "measurement boundary"
  - "missing-data policy"
  - "monitoring"
  - "parity frame"
  - "proxy risk"
---

### C.32.ACE:2 - Problem

Which arrangement is proposed or prescribed? What effects, if any, are predicted for it, and under which conditions? Even if the implementation follows the decision and the new function works, the system may perform earlier work less well.

One evaluation can answer several questions. Does this design pass? How far is it from the limit? What did we gain or lose compared with another design? A test for a violation can settle the first and leave the others open. A design can lose a comparison without violating any expectation. Which feature of it could improve the next design?

A source may call a test, a monitor, a mathematical expression or an evaluation procedure a “fitness function”. Recover which operation it supplies and what its output establishes.

