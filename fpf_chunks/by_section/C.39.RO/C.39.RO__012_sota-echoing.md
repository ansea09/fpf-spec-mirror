---
chunk_kind: "child"
pattern_id: "C.39.RO"
pattern_title: "Turn a Construction into a Reusable Operation"
section_id: "C.39.RO:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.RO/C.39.RO__012_sota-echoing.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.39.RO — Turn a Construction into a Reusable Operation"
  - "C.39.RO:11 — SoTA-Echoing"
line_start: 101550
line_end: 101561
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

[Mayer, Kunčak and Chugh, *Bidirectional Evaluation with Direct Manipulation*, §§1–2 and §3.1.5](https://lara.epfl.ch/~kuncak/papers/MayerETAL18BidirectionalEvaluation.pdf#page=2) find candidate program repairs from output edits. Recalculation saves storing a trace at the cost of time. Their Theorem 3.6 concerns conservative updates. The optimistic merge can return a proposal even when two revisions conflict. We adapt the backward search in §4.3 and require a forward check of the proposed change on every affected use. If the original conditions cannot be reproduced, keep the evidence needed to revisit that performance.

For a reusable correction we derive the choice and its limit from the same conditions (§4.4). If all you need in §5.1 is a timing correction within tolerance, you can reuse the old setting when it is still available and keeps the error within tolerance at every marker. Finding the extremes does extra work that can settle optimality or show that no constant setting will do (§5.1).

For a limit on the number of changes, §§4.5.1 and 5.1 adapt the one-dimensional interval algorithm described by [Agarwal et al., *Fast Approximation Algorithms for Piercing Boxes by Points*, before Lemma 3.5](https://arxiv.org/pdf/2311.02050#page=17). After joining positions that must stay together, each incompatible stretch of blocks requires a switch in the interval of gaps it spans. Choose the last allowed gap of the first interval to end. With unrestricted shifts the two extreme offsets detect a conflict without listing all pairs. The proof uses the order of gaps and equal cost per change. In §4.5.1 we extend the argument to opportunities shared by several runs. The earlier choice must remain available and the information used to choose it must still be known. Free grouping in §5.2 has no such order.

Section 4.6 applies the bipartite cover theorem of Harary, Hsu and Miller, [*The biparticity of a graph*](https://doi.org/10.1002/jgt.3190010208) (1977). Each extra procedure separates the pairs across one cut. The colours distinguish what must be kept apart as in C.29.1:4.4. Here reading a bit position down the table prescribes a construction. The theorem gives the minimum for separately identified pairs when we can implement and approve the cuts freely. We use the implications of C.40 §4.11.1 to derive the different minimum for a chain. Even with each pair identified, a cut that reverses an implication is unavailable (§5.2). With a restricted catalogue, check whether the permitted columns can attain the bound (§4.6). We add the test for several possible pairs behind one report. An odd cycle can make the order impossible for any catalogue of binary variants.

[Grand et al., LILO (2024), §§3–4 and Figure 5](https://arxiv.org/html/2310.19791v2) show how documentation can aid program reuse and how generated names or accounts of behaviour can mislead. We take the errors as a reason to check what the operation actually does (§§4.2–4.3). [Ahmed et al., TheoryCoder-2 (2026 preprint), §§2.2–3 and discussion](https://arxiv.org/html/2602.00929v1) connect operators to observations and executable actions in games. Changing the state description affected which conditions their system could recognise correctly. We adapt this distinction in §§4.5–4.6. Check recognition on the new inputs, then the means to obtain the promised effect (§5.3). Results in those settings give no assurance about the next application. Revisit reuse if another method costs less, the account hinders use or the new variation lacks support.

