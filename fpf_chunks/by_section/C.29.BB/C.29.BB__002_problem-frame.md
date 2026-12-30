---
chunk_kind: "child"
pattern_id: "C.29.BB"
pattern_title: "Construct a Balance across a Boundary"
section_id: "C.29.BB:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.BB/C.29.BB__002_problem-frame.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.29.BB — Construct a Balance across a Boundary"
  - "C.29.BB:1 — Problem frame"
line_start: 81214
line_end: 81225
dependencies:
  - "A.3.3.TR"
  - "C.11.DUA"
  - "C.29.1"
  - "C.29.2"
  - "E.18.2"
keywords:
---

### C.29.BB:1 - Problem frame

Use this pattern when you need to relate a total's change over an interval to transfers across a boundary and creation or removal within it. The difficulty may be choosing what belongs inside, combining accounts for parts, or understanding why a balance changes after the boundary is redrawn.

A change in a total can leave open where the amount is held, when it was available and whether the separate records agree. Which of those distinctions does the recipient need?

The Method constructs a balance for an additive quantity over an interval and collection of parts. Its first result can be a predicted total, a bound, a missing-transfer question, or an update whose effect on the total agrees with the transfers, creation and removal specified by the model. The construction may describe a physical region, a defined population or a mathematical partition; identify which one answers the working question.

The reader needs the quantity's meaning and enough arithmetic to combine amounts with signs. A physical application also needs storage and transfer laws. A rate or field calculation needs the calculus used by that model.

If a balance already answers the question, use it. This pattern is useful when the balance itself must be built or revised. Detailed transport laws, reaction models and numerical solvers remain contributions of their respective subject Methods.

