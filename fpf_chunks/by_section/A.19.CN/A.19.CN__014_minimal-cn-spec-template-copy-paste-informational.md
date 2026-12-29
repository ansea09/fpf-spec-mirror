---
chunk_kind: "child"
pattern_id: "A.19.CN"
pattern_title: "CN-frame: Specify and Maintain Comparability and Normalization"
section_id: "A.19.CN:13"
section_title: "Minimal CN‑Spec template (copy/paste, informational)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.CN/A.19.CN__014_minimal-cn-spec-template-copy-paste-informational.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "A.19.CN — CN-frame: Specify and Maintain Comparability and Normalization"
  - "A.19.CN:13 — Minimal CN‑Spec template (copy/paste, informational)"
line_start: 42327
line_end: 42334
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

Copy the CN‑Spec block in §4.1. Keep the entries your use requires. For example, to compare the two offers in A.19.CHR:4.8.1, identify the characteristic space **and** the description that supplies its basis. For each normalization, recover the configured instance and the time for which it applies. Keep the indicator policy in the specification. Keep the positions actually selected with the result of applying that policy (A.19.UINDM).

To check a shorter account, try changing an omitted fact. Could another calibration reverse the latency ordering (§8.2)? Could a change of the intended comparison require a distinction the chart has lost? If so, keep the fact or a way to recover it.

When producing a `StateAssertion`, an implementation should be able to cite the CN-Spec edition and evidence anchors used, along with any normalization instance and Bridge on which the assertion depends.

