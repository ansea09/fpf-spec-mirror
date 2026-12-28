---
chunk_kind: "child"
pattern_id: "B.5.MPC"
pattern_title: "Connect Physical, Mathematical and Computational Reasoning"
section_id: "B.5.MPC:2"
section_title: "Problem"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC/B.5.MPC__003_problem.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "B.5.MPC — Connect Physical, Mathematical and Computational Reasoning"
  - "B.5.MPC:2 — Problem"
line_start: 52995
line_end: 53002
dependencies:
  - "A.15.9"
  - "A.3.3"
  - "A.6.1"
  - "A.6.3.RT"
  - "B.3"
  - "B.3.3"
  - "B.5"
  - "B.5.4"
  - "B.5.MPC.IC"
  - "C.11.DUA"
  - "C.16"
  - "C.29"
  - "C.29.1"
  - "C.29.2"
  - "C.29.3"
  - "C.39"
  - "C.39.INV"
  - "C.40"
  - "U.Dynamics"
keywords:
---

### B.5.MPC:2 - Problem

Individually correct contributions can fail to support a joint result. A mathematical variable can lose a distinction the physical explanation depends on. A program can keep the distinction but use an operation with a different physical meaning. Agreement on a number and even on its unit need not resolve either difficulty.

An exact proof about every input to a procedure still leaves two questions. Which physical arrangements can give those inputs? Does every permitted execution of the procedure preserve the relation on which the physical conclusion depends?

A division into “physics first, mathematics second, implementation last” also fails when a later contribution exposes an earlier omission. The interface may require initial state that the first model discarded. A measurement may distinguish fewer cases than the calculation assumes. A mathematical obstruction may make further computation unnecessary. The practitioner needs a way to construct the dependencies, use an available contribution at its point of need, and return a failure to the contribution that can change it.

