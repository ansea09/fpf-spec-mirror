---
chunk_kind: "child"
pattern_id: "G.4"
pattern_title: "CAL Authoring for a CG-Frame: Operators, Acceptance Clauses, Evidence Wiring"
section_id: "G.4:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/G.4/G.4__002_problem-frame.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.4 — CAL Authoring for a CG-Frame: Operators, Acceptance Clauses, Evidence Wiring"
  - "G.4:1 — Problem frame"
line_start: 158885
line_end: 158900
dependencies:
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.18"
  - "A.19"
  - "A.2.1"
  - "A.2.6"
  - "A.21"
  - "A.6.1"
  - "B.3"
  - "B.3.4"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.23"
  - "E.17"
  - "E.18"
  - "E.8"
  - "F.17"
  - "F.6"
  - "F.9"
  - "G.0"
  - "G.1"
  - "G.10"
  - "G.11"
  - "G.2"
  - "G.3"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.8"
  - "G.9"
  - "G.Core"
  - "U.ClaimScope"
keywords:
  - "CAL Pack@CG-Frame"
  - "Context charter"
  - "acceptance clause"
  - "legal flow"
  - "pass \\"
  - "typed operator card"
---

### G.4:1 - Problem frame

CAL authoring starts from:

* one exact `CG‑Frame` with its `EntityOfConcern`, `ReferencePlane`, task, and assumption envelope,
* the applicable source rule or claims, including competing traditions when their differences affect this use, and
* the CHR types and guards for the measurements or classifications used.

When selection, comparison, aggregation or set formation depends on these declarations, publish an auditable **CAL Pack** that does the following.

1. defines *what operators exist* and what they are allowed to do over CHR types,
2. states what an evaluator must establish about which results before accepting them for the intended use, specifying for each test (a typed predicate) the exact `ClaimScope`, any evaluation window required by the test or the receiving use, and any separate qualification window that limits its use, and
3. binds these choices to an evidence wiring surface (lanes, provenance anchors, policy pins, and refresh triggers) so that downstream selection, logging, parity, and shipping can cite *stable ids* rather than re‑inventing semantics.

Use this kit to author and publish CAL declarations at design time. Use `G.Core` for shared Part G invariants, `CG‑Spec` for the comparison legality gate and `CN‑Spec` for governance.

