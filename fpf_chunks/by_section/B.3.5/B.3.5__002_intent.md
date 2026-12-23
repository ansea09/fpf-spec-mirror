---
chunk_kind: "child"
pattern_id: "B.3.5"
pattern_title: "Assurance Grounding for Working-Model Relation Claims (CT2R-LOG)"
section_id: "B.3.5:1"
section_title: "Intent"
source_path: "FPF-Spec.md"
output_path: "by_section/B.3.5/B.3.5__002_intent.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "B.3.5 — Assurance Grounding for Working-Model Relation Claims (CT2R-LOG)"
  - "B.3.5:1 — Intent"
line_start: 48478
line_end: 48483
dependencies:
  - "B.3"
  - "C.13"
  - "E.14"
keywords:
---

### B.3.5:1 - Intent

*Keep **Working-Model** relations readable and, when this profile is elected, connect each covered assertion to inspectable grounding and a declared validation posture.*

Engineers can keep using the same relation names, such as **ComponentOf**. For each covered assertion the reviewer can inspect the grounds through `tv:groundedBy` and see which kind of justification the author declares through `tv:validationMode`. The pattern that defines the relation decides when it obtains. An optional `tv:AliasOf` declaration resolves a local designation to its accepted Tech designation (§5).

