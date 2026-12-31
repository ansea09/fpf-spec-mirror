---
chunk_kind: "child"
pattern_id: "B.5.MPC.IC"
pattern_title: "Choose Indications and Commands for a Required Physical Effect"
section_id: "B.5.MPC.IC:6"
section_title: "Bias-Annotation"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC.IC/B.5.MPC.IC__007_bias-annotation.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.5.MPC.IC — Choose Indications and Commands for a Required Physical Effect"
  - "B.5.MPC.IC:6 — Bias-Annotation"
line_start: 54387
line_end: 54390
dependencies:
  - "B.5.MPC"
  - "B.5.MPC.R"
  - "C.16.IR"
  - "C.16.MR"
  - "C.29.3"
  - "C.43.CT"
keywords:
---

### B.5.MPC.IC:6 - Bias-Annotation

The instrument designer can see both the test setup and the raw reading. The operator may know the job and see only a lamp. For each indication and job known to the operator, derive the commands that work in every situation still possible. Can the instrument select a signal on what it senses alone? Each signal must leave the promised choices open across the readings compatible with that signal and what else the operator knows (§§4.2–4.3). A reconstruction after the run can silently give both parties the benefit of hindsight.

