---
chunk_kind: "child"
pattern_id: "C.28.MR"
pattern_title: "Derive an Intervention Consequence by Mechanism Replacement"
section_id: "C.28.MR:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.28.MR/C.28.MR__002_problem-frame.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.28.MR — Derive an Intervention Consequence by Mechanism Replacement"
  - "C.28.MR:1 — Problem frame"
line_start: 78335
line_end: 78342
dependencies:
  - "A.3.3.TR"
  - "B.5.MPC"
  - "B.5.RR"
  - "C.28"
  - "C.29.1"
keywords:
---

### C.28.MR:1 - Problem frame

Use this pattern with a causal model to derive what would follow from replacing a mechanism. For example, a controller changes rules, a quantity is held fixed or an action occurs at a specified event. Recover what the variables mean, change the model and derive the requested value, distribution, contrast or bound under its assumptions. Use computational help if needed. A hand calculation may suffice.

**First useful move.** Locate where the instruction, replacement or direct intervention would act. Which rules for producing an output would it change there? Replace those rules. Keep the others and recompute their outputs where the inputs have changed. Would changing the recorded value alone have the same effect (§5.2)?

Reuse an adequate derivation. Observation alone needs no replacement. To infer the effect from an observed distribution recover causal assumptions or an identification result through C.28.

