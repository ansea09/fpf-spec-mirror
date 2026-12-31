---
chunk_kind: "child"
pattern_id: "A.19.UINDM"
pattern_title: "Indicatorization: Select Indicators Under a Declared Policy"
section_id: "A.19.UINDM:10"
section_title: "Rationale"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.UINDM/A.19.UINDM__012_rationale.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.19.UINDM — Indicatorization: Select Indicators Under a Declared Policy"
  - "A.19.UINDM:10 — Rationale"
line_start: 43968
line_end: 43976
dependencies:
keywords:
  - "CHR suite stage indicatorize"
  - "CN-Spec.indicator_policy"
  - "IndicatorChoicePolicy"
  - "indicator set"
  - "indicatorization"
  - "tri-state admissibility (pass\\"
---

### A.19.UINDM:10 - Rationale

Indicatorization is separated because it answers a different question from scoring or comparison:

* Indicatorization determines **which coordinates may be used** under the indicator-selection policy.
* Scoring, aggregation, and comparison determine **how** those coordinates are transformed, combined, or ordered under their admissibility conditions.

By making indicatorization selection‑only, UINDM avoids “semantic alchemy” (changing meanings while claiming to merely “pick indicators”) and supports the CHR suite’s broader discipline: explicit specification references, any used crossing relations, and explicit handling of uncertainty via tri‑state guards.

