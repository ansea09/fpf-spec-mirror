---
chunk_kind: "child"
pattern_id: "C.39.RO"
pattern_title: "Turn a Construction into a Reusable Operation"
section_id: "C.39.RO:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.RO/C.39.RO__012_sota-echoing.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "C.39.RO — Turn a Construction into a Reusable Operation"
  - "C.39.RO:11 — SoTA-Echoing"
line_start: 92522
line_end: 92533
dependencies:
  - "A.3.1"
  - "A.3.2"
  - "B.5.QD"
  - "B.5.RC"
  - "B.5.RR"
  - "B.5.TU"
  - "C.39"
  - "C.40"
keywords:
---

### C.39.RO:11 - SoTA-Echoing

[Mayer, Kunčak and Chugh, *Bidirectional Evaluation with Direct Manipulation*, §§1–2](https://lara.epfl.ch/~kuncak/papers/MayerETAL18BidirectionalEvaluation.pdf#page=2) find candidate program repairs from output edits. Recalculation saves storing a trace at the cost of time. Section 4.3 brings back requirements from other uses of a shared choice. Check the resulting operation on its intended range.

In §5.1 copying 42.5 ms suffices on the original data. Adding the 48 ms marker leaves 5.5 ms at worst with that correction. Scanning the same markers for the extremes earns its cost when we need the new optimum (4 ms worst residual) or grounds to rule out 3 ms.

For a limit on the number of changes, §§4.5.1 and 5.1 adapt the one-dimensional interval algorithm described by [Agarwal et al., *Fast Approximation Algorithms for Piercing Boxes by Points*, before Lemma 3.5](https://arxiv.org/pdf/2311.02050#page=17). After joining positions that must stay together, each incompatible stretch of blocks requires a switch in the interval of gaps it spans. Choose the last allowed gap of the first interval to end. With unrestricted shifts the two extreme offsets detect a conflict without listing all pairs. The proof uses the order of gaps and equal cost per change. The unconstrained grouping in §5.2 has no such order.

Section 4.6 applies the bipartite cover theorem of Harary, Hsu and Miller, [*The biparticity of a graph*](https://doi.org/10.1002/jgt.3190010208) (1977). Each extra procedure separates the pairs across one cut. The colours distinguish what must be kept apart as in C.29.1:4.4. Here reading a bit position down the table prescribes a construction. With a restricted catalogue, check whether the permitted columns can attain the bound (§4.6).

[Grand et al., LILO (2024), §§3–4](https://arxiv.org/html/2310.19791v2) reuse program components. Across three programming benchmarks with earlier language models, names can obscure the operation and generated explanations can err. [Ahmed et al., TheoryCoder-2 (2026 preprint), §§2.2–3](https://arxiv.org/html/2602.00929v1) connect operators, predicates, a world model and executable actions across related games. In §§4.3–4.6 recover both meaning and means of performance. Outside those settings check what supports them. An individual operation can be reused without adopting the whole learning system. Revisit reuse if another method costs less, the account hinders use or the new variation lacks support.

