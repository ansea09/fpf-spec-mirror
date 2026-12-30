---
chunk_kind: "child"
pattern_id: "B.5.MPC.IC"
pattern_title: "Choose Indications and Commands for a Required Physical Effect"
section_id: "B.5.MPC.IC:10"
section_title: "Architectural Rationale"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC.IC/B.5.MPC.IC__011_architectural-rationale.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "B.5.MPC.IC — Choose Indications and Commands for a Required Physical Effect"
  - "B.5.MPC.IC:10 — Architectural Rationale"
line_start: 54087
line_end: 54092
dependencies:
  - "B.5.MPC"
  - "B.5.MPC.R"
  - "C.16.IR"
  - "C.16.MR"
  - "C.29.3"
  - "C.43.CT"
keywords:
---

### B.5.MPC.IC:10 - Architectural Rationale

A physical model and a measurement relation can both be adequate while no available reading tells the operator what to do. Starting with a fixed command form can hide an alternative with a different need for information. Work back from the same physical result through each operation still open. This makes it possible to change the instrument, the way of acting or the time of commitment without silently changing the job.

The same comparison works for the stage and the gallery because the admitted movements or arrivals support an addition, a target overrides an earlier value where it can actually be reached, and the timing determines which effects remain. The readings, the means of stopping at a target and the evidence of completion have to be established anew.

