---
chunk_kind: "child"
pattern_id: "B.1.5.RS"
pattern_title: "Evaluate a Method Replacement in Its Encompassing Uses"
section_id: "B.1.5.RS:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.5.RS/B.1.5.RS__012_sota-echoing.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.1.5.RS — Evaluate a Method Replacement in Its Encompassing Uses"
  - "B.1.5.RS:11 — SoTA-Echoing"
line_start: 49009
line_end: 49020
dependencies:
  - "A.3.1"
  - "B.1.5"
  - "B.1.5.EW"
  - "B.1.5.RS"
  - "C.11.DUA"
  - "C.29"
keywords:
---

### B.1.5.RS:11 - SoTA-Echoing

[Mazo, Compton, Cohen and Ames](https://arxiv.org/html/2409.14902v1) formulate compositional contracts for layered control systems. Their contribution supports checking what adjacent functions assume and supply, including their different signal and timing models. This pattern uses that conditional-composition idea beyond the paper's system class; its formal guarantees are not generalized.

Keep the change fixed and vary the receiving use. Which differences in the result could alter what the recipient can do? One allowed reversal can defeat an ordering guarantee and leave a count intact (§5.1). The same error bound can settle one comparison and leave another open (§5.2). These constructed contrasts require neither a formal contract for every constituent nor a numerical error bound for every comparison.

[D’Amour and colleagues](https://jmlr.org/papers/v23/20-1335.html) show how predictors with comparable test performance can behave differently in deployment. [El-Yaniv and Wiener, §2.3](https://jmlr.org/papers/volume13/el-yaniv12a/el-yaniv12a.pdf#page=5) describe disagreement among classifiers consistent with the observations. Section 4.3 uses that idea to choose a trial when several rules fit the record. For replacement the question is whether the actions that could follow each prediction still work for the recipient. Disagreement alone need cause no loss. The print example assumes a fixed controller with the stated inputs.

A local benchmark can reveal speed, cost and errors on tested inputs. For the scheduling and threshold uses an allowed reversal or an error bound can settle the question directly. For asynchronous search, [Harada, §3.2](https://arxiv.org/pdf/2107.12053#page=3) adjusts selection using search frequency. Section 4.3 instead asks which parents can or must be selected under a given arrival order constraint. It requires no distribution of evaluation times and predicts no frequency.

Use formal contracts where the constituent, interfaces and whole fit their assumptions. Elsewhere state the required inputs, interactions, results and permitted losses. Reopen the comparison if an overlooked interaction, shared realization, changed receiver or unsupported adaptation defeats it. Separate variants may serve where no common replacement works.

