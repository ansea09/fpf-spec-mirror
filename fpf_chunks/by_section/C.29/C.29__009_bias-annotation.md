---
chunk_kind: "child"
pattern_id: "C.29"
pattern_title: "Mathematical Lens Use"
section_id: "C.29:8"
section_title: "Bias-Annotation"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29/C.29__009_bias-annotation.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.29 — Mathematical Lens Use"
  - "C.29:8 — Bias-Annotation"
line_start: 79594
line_end: 79606
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.15.4"
  - "A.19"
  - "A.3.3"
  - "A.6.0"
  - "A.6.1"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.P"
  - "A.6.RCD"
  - "B.3"
  - "B.5.MPC"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.18.1"
  - "C.19.1"
  - "C.2.P"
  - "C.26"
  - "C.27"
  - "C.27.TA"
  - "C.28"
  - "C.29.1"
  - "C.29.2"
  - "C.29.3"
  - "C.29.BB"
  - "C.29.PO"
  - "C.31.ASAP"
  - "C.39"
  - "E.10"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.18.1"
  - "E.19"
  - "E.8"
  - "F.19"
  - "F.9"
  - "G.10"
  - "G.2"
  - "G.5"
  - "G.9"
keywords:
---

### C.29:8 - Bias-Annotation

| Bias risk | C.29 correction |
|---|---|
| **Mathematical prestige bias** | Try to obtain the promised result without the impressive name. For the mathematical contribution give the construction, the particular operation it supports and the limits of that use. Report them through `CandidateMathObject`, `LensMappingMode`, `PreservedStructure`, `LostStructure`, `LensUseBoundaryValue`, and `StopCondition`. |
| **Unsupported physical ontology transfer** | Physical source-domain ontology does not transfer without separate proof or evidence and subject pattern. |
| **Defaulting to category theory** | Use category-theoretic material only when composition, interfaces, views, transformations, or transport structure matters to the stated use; otherwise choose the local lens family that exposes the working cue. |
| **Presenting a candidate as established** | State what follows if the proposed correspondence holds. Identify what would establish it for the intended use (§4.5a). The metric/noise coupling in :13.2 is one such proposal. |
| **Over-formalization** | Apply :4.4's consequence/reliance rule; reusing or publishing a conditional explanation alone does not require a full empirical-model account. |
| **Scale blindness** | State the relevant scale window when the claim depends on it; use C.18.1, C.19.1 or C.31.ASAP for the respective scale-law or preference claim. |
| **Unsupported causal inference** | If the lens licenses causal claims, apply `C.28`; MathLensUse cannot supply causal use by itself. |
| **Unsupported assurance inference** | Mathematical elegance does not raise `R`; evidence and assurance use apply `A.10`, `B.3`, and relevant G patterns. |

