---
chunk_kind: "child"
pattern_id: "B.1.1"
pattern_title: "Dependency Structure and Relation Grounding"
section_id: "B.1.1:2"
section_title: "Problem"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.1/B.1.1__004_problem.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "B.1.1 — Dependency Structure and Relation Grounding"
  - "B.1.1:2 — Problem"
line_start: 44133
line_end: 44140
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

### B.1.1:2 - Problem

1. **Ambiguous edges.** A single “depends on” obscures `ComponentOf`, collection membership, `PhaseOf`, `SerialStepOf`, `RepresentationOf`, source use, evidence or control.
2. **External suppliers counted as parts.** Supplying power, instruction or measurements can affect a holon from outside.
3. **Plans taken for performances.** Design, description, work and telemetry can share labels.
4. **Graph properties transferred without grounds.** For example, what does acyclicity tell us about the plant?
5. **Mappings treated as parts.** A display can both represent the system and be installed in it. Establish each relation separately.

