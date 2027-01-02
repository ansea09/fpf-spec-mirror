---
chunk_kind: "child"
pattern_id: "A.19.CN"
pattern_title: "CN-frame: Specify and Maintain Comparability and Normalization"
section_id: "A.19.CN:13"
section_title: "Minimal CN‑Spec template (copy/paste, informational)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.CN/A.19.CN__014_minimal-cn-spec-template-copy-paste-informational.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.19.CN — CN-frame: Specify and Maintain Comparability and Normalization"
  - "A.19.CN:13 — Minimal CN‑Spec template (copy/paste, informational)"
line_start: 43082
line_end: 43089
dependencies:
  - "A.10"
  - "A.19"
  - "A.6.1"
  - "C.16"
  - "F.9"
  - "G.0"
keywords:
  - "CN-Spec"
  - "CN-frame"
  - "RSG admission hooks"
  - "SCR/RSCR harness"
  - "WLNK discipline"
  - "chart"
  - "comparability modes"
  - "conformance checklist"
  - "indicator policy refs"
  - "loss evidence"
  - "maintained editions"
  - "normalization refs"
  - "optional CL"
  - "semantic relations"
  - "separate use claims"
  - "Γ-fold governance"
---

### A.19.CN:13 - Minimal CN‑Spec template (copy/paste, informational)

Copy the CN‑Spec block in §4.1. Start with the comparison you need and trace its inputs to their subjects, scales and grounds. Identify the space. Add its defining description when the use requires it, including for normalization or indicator choice (§4.1). For each normalization, recover the configured instance and its validity window. When choosing indicators, keep the policy in the specification and the positions actually selected with the result of applying it (A.19.UINDM). A.19.CHR:4.8.1 shows how both choices enter a comparison of two offers.

To check a shorter account, hold what survives fixed. Vary the omitted facts together over combinations the work permits. Could another calibration reverse the latency ordering (§8.2)? Could another comparison you must still support require a distinction the chart has lost? If so, trace back to what would distinguish those cases and keep enough to recover that difference in time (§4.1).

When producing a `StateAssertion`, an implementation should be able to cite the CN-Spec edition and evidence anchors used, along with any normalization instance and Bridge on which the assertion depends.

