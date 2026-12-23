---
chunk_kind: "child"
pattern_id: "C.34"
pattern_title: "Assess Structural Correspondence for Architecture Use (Equivalence and Morphisms)"
section_id: "C.34:6"
section_title: "Bias-Annotation"
source_path: "FPF-Spec.md"
output_path: "by_section/C.34/C.34__007_bias-annotation.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "C.34 — Assess Structural Correspondence for Architecture Use (Equivalence and Morphisms)"
  - "C.34:6 — Bias-Annotation"
line_start: 87251
line_end: 87260
dependencies:
  - "A.22"
  - "A.6.3.NAR"
  - "A.6.M"
  - "C.16"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ADR"
  - "C.32.PAD"
  - "E.18"
  - "F.15"
  - "F.9"
keywords:
  - "directionality"
  - "equivalence"
  - "lost structure"
  - "mapping mode"
  - "morphism"
  - "preserved structure"
  - "scope"
  - "structural correspondence"
---

### C.34:6 - Bias-Annotation

| Bias | How C.34 counters it |
| --- | --- |
| Shape-equivalence bias | Which properties are determined by the nodes and links alone? Check direction and meaning where they affect the answer. |
| Formal vocabulary mistaken for adequacy | Keep graph isomorphism, morphism, functor, entropy, or simulation wording as lens or mapping support until the architecture use, preserved structure, and loss are declared. |
| Symmetric-equivalence overclaim | Require directionality and scope. A projection, abstraction, simulation relation, or coarsening often licenses one direction only. |
| Semantic-loss hiding | Make lost control authority, allocation, bearer semantics, placement, timing, confidence, or source-tradition meaning explicit before the mapping is reused. |
| Bridge-bypass bias | When the transferred result depends on a correspondence between different local senses, establish it under `F.9`. Apply `F.15` where the receiving use requires a conformance test. |

