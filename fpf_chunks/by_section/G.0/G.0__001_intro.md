---
chunk_kind: "child"
pattern_id: "G.0"
pattern_title: "Define Admissible Comparison and Aggregation for a Frame (CG-Spec)"
section_id: "G.0:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/G.0/G.0__001_intro.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.0 — Define Admissible Comparison and Aggregation for a Frame (CG-Spec)"
  - "G.0:intro — Intro"
line_start: 156988
line_end: 156997
dependencies:
  - "A.10"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.CN"
  - "B.3"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.23"
  - "E.10"
  - "E.5"
  - "E.5.2"
  - "F.9"
  - "G.1"
  - "G.2"
  - "G.3"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.Core"
keywords:
  - "CG-Frame"
  - "CG-Spec"
  - "CL-routing"
  - "ComparatorSet"
  - "MinimalEvidence"
  - "RSCRTriggerKindId"
  - "ReferencePlane"
  - "ScaleComplianceProfile (SCP)"
  - "admissible comparison and aggregation"
  - "edition pins"
  - "evidence requirements"
  - "Γ-fold"
  - "Φ(CL)"
  - "Φ_plane"
---

## G.0 - Define Admissible Comparison and Aggregation for a Frame (CG-Spec)

> **Status:** Stable

**Tag.** Architectural pattern (foundational Standard; constrains G.1–G.5)
**Stage.** *Design time.* Start with the question the recipient needs to answer. Work back to the findings you would need to compare or combine. If someone has proposed an operation, try justifying it with the material available. Locate any missing observation, rule or ground for treating these results as comparable. Use §4.5.1 to derive the basis if it is open. To use an established one, check the subjects, conditions and permitted operations in §§4.2–4.3.
**Primary output.** `CG‑Spec` specifies which comparisons and aggregations a `CG‑Frame` permits, independently of notation. Publish the specification and its edition pins in UTS for downstream reproducibility and RSCR.
**Primary hooks.** `U.ClaimScope` (G), admitted task and object kinds, `entityOfConcern`, `SCP`, `MinimalEvidence`, `CNSpecRef`, `Γ‑fold`, `Φ(CL)` / `Φ_plane` policy pins, `UTS` publication (Name Cards + edition pins).


