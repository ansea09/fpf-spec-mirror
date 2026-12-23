---
chunk_kind: "child"
pattern_id: "G.9"
pattern_title: "Parity and Benchmark Harness"
section_id: "G.9:8"
section_title: "Archetypal grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/G.9/G.9__010_archetypal-grounding.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "G.9 — Parity and Benchmark Harness"
  - "G.9:8 — Archetypal grounding"
line_start: 147379
line_end: 147396
dependencies:
  - "A.19"
  - "A.2.6"
  - "A.21"
  - "C.18"
  - "C.19"
  - "C.21"
  - "C.22.1"
  - "C.23"
  - "C.27"
  - "C.28"
  - "E.10"
  - "E.17"
  - "E.18"
  - "E.5.2"
  - "F.15"
  - "F.17"
  - "F.9"
  - "G.0"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.Core"
  - "U.ClaimScope"
keywords:
  - "adaptation parity"
  - "benchmark plan"
  - "comparator pins"
  - "freshness windows"
  - "pairwise relations"
  - "parity harness"
  - "selection when commissioned"
---

### G.9:8 — Archetypal grounding

**Show-A — Multi-tradition parity for decision systems.**
Decide whether two reported methods were compared on the same decision problem. Suppose one report measures the error in predicting tomorrow’s failure; another measures the downtime after choosing whether to intervene. A common week of observations does not turn prediction error into downtime. To compare interventions, specify the two decision rules, common outcome and exposure conditions, then establish or calculate that outcome for both. The two original reports can still answer their own questions. ParityPlan pins the evidence window and comparator references. ParityReport publishes what the comparison established and the supporting evidence. A commissioned selection adds its declared outcome. Preference-learning comparators, causal decision pipelines, offline-RL evaluation pipelines and robust BO-style selectors remain illustrative families until a G.2 SoTA pack or named current source identifies the family actually compared.

**Show-B — QD parity (for example, CMA-MAE `arXiv:2205.10752` and DQD `arXiv:2106.03894`).**
For a quality-diversity comparison, suppose a music group keeps generated phrases in two tempo bands. Both archives use the same band boundaries, listening panel, ten-point rating and rule of keeping the highest-rated phrase in each band. Archive A has a slow phrase rated 8 and a fast phrase rated 6. Archive B has a slow phrase rated 9 and no fast phrase. Which archive supplies a choice in both bands? A does. Which supplies the higher-rated slow phrase? B does. If one archive merged the bands, use tempo tags on the retained phrases to determine which bands those phrases cover. The ParityPlan identifies the descriptors, distances and insertion rules used. The ParityReport names the archive states and reports those comparisons separately.

**Show-C — Open-ended parity (POET `arXiv:1901.01753` as an environment–method co-evolution lineage).**
In an open-ended puzzle search, distinguish finding a new puzzle from transferring a solver to it. Two solvers trained on the old maze are frozen before the new maze is generated. Both clear the old maze in the agreed move budget. On the newly generated maze, only the second solver clears it without further training under that same budget and success rule. Use the second trace to show a recorded success. For a live demonstration check that the setup can reproduce it. To assess a double-budget trace under the old limit, first establish the same starting state, solver behavior and transitions through that limit. Check whether the prefix reaches the goal. The ParityPlan identifies the environment, transfer test and exploration policy editions. The ParityReport connects the reported result to those test traces. A changed policy reopens its dependent comparisons under G.11.

**Show-D — Causal method rung parity.**
A team compares an observational predictor, an intervention optimizer, and a counterfactual policy strategy under one "best causal method" headline. The team first applies `CausalRungParityScreen`. If differences in rungs, support components, estimands, endpoints or outcome windows make the proposed comparison untenable, it stops at the screen. Report only an independently supported narrower comparison within the permitted branch or abstain.

When full parity remains plausible, `G.9` requires `CausalMethodRungParityRecord`. For each method, the record states `targetCausalUseClaimKind`, target `CausalityLadderRung`, `causalEstimandRef`, interventional-action basis, the support components consumed, relevant C.28 support result, follow-up window, outcome measure, changed transport endpoints, and estimate-result basis.

When fields differ, the report names the applicable `declaredCausalityLadderBridgeOrLossRef` and any available transportability or estimation references. For degraded parity state the common claim that remains, its conditions and grounds. Without one, abstain. The admissible output may be a selected set by comparable rung, not one scalar winner.

