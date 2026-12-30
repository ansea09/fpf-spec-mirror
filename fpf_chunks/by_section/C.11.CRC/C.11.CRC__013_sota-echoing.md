---
chunk_kind: "child"
pattern_id: "C.11.CRC"
pattern_title: "Configuration-Relative Contribution Comparison"
section_id: "C.11.CRC:11"
section_title: "SoTA Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.11.CRC/C.11.CRC__013_sota-echoing.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.11.CRC — Configuration-Relative Contribution Comparison"
  - "C.11.CRC:11 — SoTA Echoing"
line_start: 64900
line_end: 64911
dependencies:
  - "A.1.CSD"
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.19"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.43"
keywords:
  - "candidate configuration S1"
  - "constraints"
  - "current configuration S0"
  - "finite change"
  - "interactions"
  - "marginal contribution"
  - "option effects"
  - "result and resource vectors"
  - "transition"
  - "uncertainty"
---

### C.11.CRC:11 - SoTA Echoing

**Does the estimate answer the question about a whole change?** We **adopt** the bounds and distinctions below for §4.2 and **adapt** the information and experiment comparisons in §4, steps 6–9. A local rate saves work if it settles the comparison on the range in question. When it cannot, compare feasible plans or bound the remaining gain. A test with little immediate effect on the decision can change the usefulness of another test (§5.1). Include that continuation if it could change which test to run. Reopen the comparison when the allowed changes, the support for a bound or the work possible after a report changes.

| Source line | Adopted move | Limit retained here |
| --- | --- | --- |
| Boyd and Vandenberghe, [*Convex Optimization*, §5.6, especially (5.57)](https://web.stanford.edu/~boyd/cvxbook/bv_cvxbook.pdf) | Under strong duality with a dual optimum, the authors bound the minimum from below. Apply their inequality to the negative of output to bound the maximum from above. | Differentiability gives local sensitivities. At a kink check the direction. Attaining a bound for a finite change requires a feasible plan. |
| Ortega and Braun, [information-processing costs in decision making](https://arxiv.org/abs/1204.6481), 2013 | Keep the resource costs of information acquisition and computation explicit in the decision. | Statistical-physics form is a model under assumptions, not proof of literal physical free-energy minimization. |
| Blei, Kucukelbir, and McAuliffe, [*Variational Inference: A Review for Statisticians*](https://www.cs.columbia.edu/~blei/papers/BleiKucukelbirMcAuliffe2017.pdf), 2017 | Keep target distribution, approximation family, optimization, speed/scale, and uncertainty trade-offs visible. | A faster fit may change a decision through its estimate of uncertainty. Check that consequence before claiming a gain (§4.2). |
| MIT OpenCourseWare, [*Matrix Calculus for Machine Learning and Beyond*](https://ocw.mit.edu/courses/18-s096-matrix-calculus-for-machine-learning-and-beyond-january-iap-2023/pages/lecture-notes-and-readings/), 2023 calculus-of-variations material | Treat a function, trajectory, or field as the varied object under admissible variation and boundary structure. | Course material supplies a mathematical distinction, not FPF ontology or physical evidence. |
| Huan, Jagalur, and Marzouk, [optimal experimental design review](https://arxiv.org/abs/2407.16212), 2024/2026 | Keep design variables, utility, model assumptions, computational cost, robustness, and myopic/non-myopic boundaries explicit. | Specialist experiment design remains outside this finite comparison pattern. |

