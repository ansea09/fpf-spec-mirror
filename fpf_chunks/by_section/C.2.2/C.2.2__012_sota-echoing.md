---
chunk_kind: "child"
pattern_id: "C.2.2"
pattern_title: "Reliability R in the F–G–R triad"
section_id: "C.2.2:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.2/C.2.2__012_sota-echoing.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "C.2.2 — Reliability R in the F–G–R triad"
  - "C.2.2:11 — SoTA-Echoing"
line_start: 56463
line_end: 56481
dependencies:
  - "A.2.6"
  - "A.21"
  - "B.1.3"
  - "B.3"
  - "C.16"
  - "C.2"
  - "C.2.3"
  - "C.21"
  - "C.3"
  - "C.3.3"
  - "C.3.A"
  - "E.14"
  - "E.17"
  - "E.18"
  - "F.17"
  - "F.9"
  - "G.2"
  - "G.6"
  - "G.7"
keywords:
  - "ClaimScope (G)"
  - "Congruence Level (CL / CL^k / CL^plane)"
  - "F–G–R"
  - "Reliability (R)"
  - "TA/VA/LA lanes"
  - "direct relation"
  - "evidence-bound"
  - "pathwise justification (PathId)"
  - "qualitative synthesis"
  - "support dependencies"
  - "warrant"
  - "weakest-link limits"
---

### C.2.2:11 - SoTA-Echoing

Normative.

**SoTA pack use.** When the current warrant relies on a result from a G.2 SoTA Synthesis Pack, cite the relevant ClaimSheet IDs and CorpusLedger entries. Cite a `BridgeMatrix` row only when the current path uses an F.9 cross-local semantic Bridge represented by that row. Directly identified sources and support can suffice where no pack result is used.

| Practice claim                                                                                                      | Source anchor                                                                   | Alignment to this pattern                                                                                                                                                           | Adoption status                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Verification and validation should be distinguished and tied to evidence quality, not rhetoric. | ASME V&V 40-2018 (model credibility assessment; historical anchor). | Keep VA and LA separate and attach warrant to evidence, claim, and use. | **Adapt** this distinction; this source is not a justification for a universal KD-CAL minimum. |
| Trustworthiness depends on intended use, affected risks, operating conditions, and explicit limits.              | NIST AI Risk Management Framework 1.0 (2023).                                             | This pattern makes claim limits explicit through `G` and applies CL penalties only through the relation used by a reuse path.                                               | **Adapt**, because FPF treats declared relation loss as an epistemic penalty, not only as an organisational risk statement. |
| Safety arguments should make claims, evidence, and assumptions explicit and reviewable. | UL 4600 (2020) and related assurance-case practice in autonomous systems. | This pattern treats `R` as an auditable warrant signal whose inputs are explicit evidence items; any reuse names the exact relation traversed and its declared loss. | **Adopt** the claim–evidence–assumption discipline. |
| Empirical results should be accompanied by structured provenance and usage conditions to enable reuse and critique. | “Datasheets for Datasets” (Gebru et al., 2018) and “Model Cards” (Mitchell et al., 2019). | Scope discipline and lane reporting make empirical warrant reusable only when the exact evidence, claim, use, conditions, and any evidence-reuse or dataset relation are explicit; that relation's declared loss routes to `R_eff` only. | **Adopt**, with relation-specific congruence penalties as the reuse control mechanism. |
| Artifact availability, artifact functionality and independent reproduction of computational results are distinct findings. | [ACM SIGSIM PADS 2022 artifact evaluation](https://sigsim.acm.org/conf/pads/2022/blog/artifact-evaluation/); [The Turing Way, Definitions](https://book.the-turing-way.org/reproducible-research/overview/overview-definitions/). | Keep the artifacts, methods and conditions needed for the claimed inspection recoverable. Reconsider warrant when changed access, repeatability or currentness can alter the receiving use; numerical decay needs its applicable model. | **Adapt** independent checking and reuse conditions while keeping availability, repeatability and currentness distinct. |
| Strong inference needs evidence that discriminates against live rival explanations. | Mayo (2018) on severity in statistical inference (historical anchor). | Keep the limitation or rival explanation that a test addresses visible. | **Adapt** the methodological concern, not an asserted derivation of minimum or any universal R formula. |
| What survives loss of pairing? | [Dobra et al., Eq. 2.1](https://www.stat.cmu.edu/~arinaldo/papers/IMA_final.pdf#page=8), [Tabri (2026), §1](https://arxiv.org/pdf/2611.03075v2#page=1). | §4.3 gives the range for a lot. Check for restrictions in partial records before claiming sharpness. | **Adopt** the fixed-margin bounds. §5.2 applies them to [binary F1](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.f1_score.html). |
| How many units met a threshold across several tests? | [Rüger’s bound in Ramachandra (2021), Theorem 9](https://www.arjunramachandra.com/_files/ugd/fca0b4_83f077f73bcb4773a187b76459bc4cac.pdf#page=82). | The bound concerns event probabilities given their marginals. | **Adapt** to integer counts. §4.3.1 constructs the arrangements and separately derives the cost of naming a qualifying unit. |

The current methodological comparison is [Gutierrez, Glymour and Davey Smith, *Evidence triangulation in health research* (2025)](https://link.springer.com/article/10.1007/s10654-024-01194-6): compare target questions, design assumptions and possible shared biases; use qualitative synthesis where quantitative combination is unwarranted. **Adapt** those distinctions for heterogeneous support. The paper supplies neither a universal R scale nor a requirement to commission another study for every useful conclusion.

