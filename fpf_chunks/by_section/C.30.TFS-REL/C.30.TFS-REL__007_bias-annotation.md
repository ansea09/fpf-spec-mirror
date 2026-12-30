---
chunk_kind: "child"
pattern_id: "C.30.TFS-REL"
pattern_title: "Use Transformation-Flow Structures and Networks in Architecture"
section_id: "C.30.TFS-REL:6"
section_title: "Bias-Annotation"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.TFS-REL/C.30.TFS-REL__007_bias-annotation.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.30.TFS-REL — Use Transformation-Flow Structures and Networks in Architecture"
  - "C.30.TFS-REL:6 — Bias-Annotation"
line_start: 85734
line_end: 85744
dependencies:
  - "A.10"
  - "A.15"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.3.4"
  - "A.6.F"
  - "A.7"
  - "B.3"
  - "C.16"
  - "C.2.P"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.32"
  - "C.32.CONWAY"
  - "E.10"
  - "E.17.0"
  - "E.18"
  - "E.18.2"
  - "E.18.3"
  - "E.18.NET"
  - "E.24.PUB"
  - "F.18"
keywords:
  - "ArchitectureTransformationFlowStructureRelation"
  - "TFS"
  - "architecture use"
  - "crossing"
  - "flow valuation"
  - "functional view"
  - "path"
  - "transformation-flow structure"
  - "transformation-flow structure network"
---

### C.30.TFS-REL:6 - Bias-Annotation

| Bias risk | Mitigation |
| --- | --- |
| Structure-or-description-as-architecture bias | Direct architecture relations and bounded claims stay with C.30, descriptions with C.30.AD, mathematical representations with C.29, mathematical descriptions with E.18.2, math-lens uses with C.29, and structural views with C.30.ASV/E.17.0. |
| Function-flow/change collapse | Required functional content, selected transformation-flow structure, and actual A.3.4 transformation remain separate. Functional and flow structures are related, not identical by default. |
| Non-flow claim overread | The relation table assigns non-flow claim kinds to their governing patterns. |
| Mathematical overread | For a path in a graph, test that its transfers can occur together, with the same versions and inputs where required (§4). Use C.29 for the mathematical use of a graph or valuation. |

This checklist verifies the preceding guidance after the practitioner has chosen the repair action; it is not a required project control form and not a substitute for the card, note, use record, direct relations, or repair guidance above.

