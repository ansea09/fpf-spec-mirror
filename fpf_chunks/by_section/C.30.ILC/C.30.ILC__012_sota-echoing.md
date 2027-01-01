---
chunk_kind: "child"
pattern_id: "C.30.ILC"
pattern_title: "Cross-Scope Architecture Residual Triage"
section_id: "C.30.ILC:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.ILC/C.30.ILC__012_sota-echoing.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.30.ILC — Cross-Scope Architecture Residual Triage"
  - "C.30.ILC:11 — SoTA-Echoing"
line_start: 86136
line_end: 86144
dependencies:
  - "A.10"
  - "A.22"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.MLAO"
  - "C.32.PAD"
  - "D.3"
  - "D.4"
  - "G.5"
  - "G.6"
keywords:
  - "conflict across holon scales"
  - "cross-scope residual"
  - "declared scope"
  - "first architecture move"
  - "frustration"
  - "interlevel conflict"
  - "local repair"
  - "residual-bearing locus"
  - "structure kind"
---

### C.30.ILC:11 - SoTA-Echoing

| SoTA and practice source | What it contributes | FPF adoption stance | Practitioner implication |
|---|---|---|---|
| Which shared decision deserves analysis? [Kazman, Klein and Clements, *ATAM: Method for Architecture Evaluation*, 2000](https://sei.cmu.edu/documents/629/2000_005_001_13706.pdf), [§§7.2–7.4, pp. 22–24](https://archive.org/download/DTIC_ADA382629/DTIC_ADA382629.pdf#page=32) and [§8.6, p. 33](https://archive.org/download/DTIC_ADA382629/DTIC_ADA382629.pdf#page=43). | Identify the architectural property to which each response is sensitive. A tradeoff point involves different quality attributes. | **Adopt** this way to focus an investigation. **Adapt** it in §4 to trace one decision across uses and scopes, even for one attribute. For incompatibility, derive the choices each demand admits and test the complete choices together. | A shared sensitivity can direct a low-cost inquiry. Opposing changes in performance can still leave both responses within their limits (§5.1). Reopen the comparison if new uses, joint limits or later information change the available choices. |
| Can a constraint at one scale still matter at another after it ends? [Vanchurin, Wolf, Katsnelson and Koonin, 2022, E2](https://pmc.ncbi.nlm.nih.gov/articles/PMC8833143/), and [Akhtyrchenko, Katsnelson and Ustyuzhanin, 2026, C5 and §5.1](https://arxiv.org/html/2606.17091v1#S5). | The first relates competing optima across scales to frustration. The second compares how dynamics develop with and without an early spatial constraint against ordinary variation between runs in the models studied. | **Adapt** the question and the comparison in §4 and §5.1. Looking only at the present limits can miss a continuing effect of earlier decisions. Repeated comparisons cost more and require a defensible correspondence between the scales. | A measured difference or a Multi-Scale Path Divergence score alone cannot establish architectural impossibility. Reconsider the diagnosis if the effect disappears on repetition or a permitted intervention recovers the result. For the mathematical model and the limits of transfer use C.29. |
| Control and cyber-physical systems practice. | Local autonomy, feedback, supervisor relations, and rate separation can create cross-scope conflict. | Reuse through `C.30.LCA`, `B.2.5`, `C.27`, and `A.3.3`; do not let ILC carry control proof. | A control conflict is governed by control-structure or dynamics patterns only when those claims are being made. |
| FPF source-return and semantic-coarsening discipline. | Compressed views and reusable records can hide distinctions that matter in a wider scope. | Adopt: add `sourceReturnCondition?` when hidden distinctions carry the residual. | A bounded exception or source-return trigger may be the correct first move. |

