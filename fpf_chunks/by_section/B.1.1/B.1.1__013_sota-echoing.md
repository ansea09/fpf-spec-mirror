---
chunk_kind: "child"
pattern_id: "B.1.1"
pattern_title: "Dependency Structure and Relation Grounding"
section_id: "B.1.1:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.1/B.1.1__013_sota-echoing.md"
commit_sha: "2518c6d3d0081f00da7bdc01c1570fdb1a088792"
heading_path:
  - "B.1.1 — Dependency Structure and Relation Grounding"
  - "B.1.1:11 — SoTA-Echoing"
line_start: 44281
line_end: 44286
dependencies:
  - "A.1"
  - "A.10"
  - "A.14"
  - "A.15.1"
  - "A.22"
  - "B.1"
  - "B.1.4"
  - "B.3.5"
  - "C.13"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.AD.BA"
keywords:
---

### B.1.1:11 - SoTA-Echoing

A graph can settle reachability along its edges. To infer supply or parthood in §5.1, recover the relation itself. A.14 §4 and C.13 §4.1 supply the part and collection criteria. A.22 §4.1 identifies the selected organization. Recheck the correspondence if the relation or use changes.

For §4.4 adapt the implication test in [Maier, *The Theory of Relational Databases*, §5.1, Lemma 5.1 and Algorithm 5.1](https://www.inf.fu-berlin.de/lehre/SS10/DBS-Intro/Reader/MAIER/C05.pdf#page=2). One direction of the comparison suffices to preserve results. Knowing that some attributes determine another leaves open how to obtain its value. Establish the executable operation separately.

