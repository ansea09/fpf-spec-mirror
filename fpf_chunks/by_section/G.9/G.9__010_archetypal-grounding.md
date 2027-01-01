---
chunk_kind: "child"
pattern_id: "G.9"
pattern_title: "Parity and Benchmark Harness"
section_id: "G.9:8"
section_title: "Archetypal grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/G.9/G.9__010_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.9 — Parity and Benchmark Harness"
  - "G.9:8 — Archetypal grounding"
line_start: 161882
line_end: 161945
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

**Which comparison changes when a candidate enters?** Under componentwise minimization, A=(8,3) and B=(10,2) trade cost against time. An admitted comparison can return the singleton `{A ∥ B}`. If A and B are all eligible candidates, both are nondominated. Add C=(7,2) and the frontier becomes `{C}` while the relation between A and B stays the same. Under a comparator that admits intervals, take A=(8,[3,4]) and B=(10,2). Every allowed value for A’s time still gives incomparability. With A’s time in [1,4], A may dominate B or the two may trade off.

**Compare two pump-triage method rows.** The team from the G.5 example wants a reproducible comparison of the two exact selector-row editions, not a claim that one Method is universally better. Both rows use the same scheme, units, and ReferencePlane, so no normalization or crossing branch is needed.

```text
ParityPlanRef = <PumpTriageParity, E2>
targetRefs = [<ThresholdTrendReview-local, R3>,
              <SpectralResidualReview-local, R2>]
entityOfConcernRef = absent
groundingHolonRef = PumpMaintenanceProgram-H1
referencePlaneRef = PumpVibrationTriage-RP1
claimScopeRef = PumpFleet-F7-VibrationTriageClaims-E1
EvaluationWindow = 2026-08-01T00:00Z .. 2026-08-07T23:59Z
BaselineSet = [<ThresholdTrendReview-local, R3>,
               <SpectralResidualReview-local, R2>]
BaselineBindingRef = PumpTriageBaselineBinding-E1
FreshnessWindows = { sensorSeries: at-most-24h-old-at-run,
                     evidencePath: at-most-72h-old-at-run }
CNSpecRef.edition = PumpCN-E2
CGSpecRef.edition = PumpCG-E4
ComparatorSpecRef.edition = PumpTriageComparator-E3
TaskSignatureRef = PumpVibrationTriage-T1
TaskMapRef = absent                         // this G.5 case uses no G.4 CAL gate
ParityPinSet = [PumpCN-E2, PumpCG-E4, PumpTriageComparator-E3, PumpVibrationMeasureSpec-E2]
EvidenceGraphId = PumpTriageEvidence-E5
PathId[] = [PumpReadings-P7]
PathSliceId = PumpParitySlice-S2
EvidenceRequirements = readings, comparison inputs, outcomes and paths, including stops
PortfolioMode = Archive (G.5 default for a new selection)
requested selector output = unordered Shortlist if selection is supported
```

The plan explicitly says that `BaselineSet` and `targetRefs[]` contain the same two row refs. `EvaluationWindow` bounds the observations and results included in the comparison. `FreshnessWindows` asks a different question at run or reuse time: whether each required input and evidence path is still recent enough to rely on. If the question instead concerns agreement on the fault in `Pump-P17`, compare the findings. In that plan put `Pump-P17` in `entityOfConcernRef`, leave `targetRefs[]` absent and use `BaselineBindingRef` to say how the two method rows supply results about that pump.

For the original comparison of methods the team requests an unordered shortlist. The comparison report carries `parityPlanRef=<PumpTriageParity, E2>`, `BaselineBindingRef=PumpTriageBaselineBinding-E1` and the actual harness and policies, including `Archive`, and paths for the readings and comparison (`ComparatorRun-P3`). Suppose the comparator asks only whether each method can review the specified 24-hour series within 30 minutes. If the cited results establish that both can, they tie on this test. That does not settle which runs faster. The comparison is complete. The requested shortlist still needs its inclusion basis.

**Which rows can the planner retain?** Suppose `PumpTriageEligibility-E1` in [G.5 §0.5](https://fpf.tools/G.5:0.5) still covers this use. Both Methods can review the specified 24-hour series within 30 minutes. The decision keeps both and gives no preference. Apply `DeclareSetResult` to return the unordered shortlist of ThresholdTrendReview-local R3 and SpectralResidualReview-local R2 with those conditions and that decision as its basis. The request in the plan alone would not justify this result.

For a new selection, use G.5 S3 with the current task and evidence. If the additional calibration rule of [G.5 §0.6](https://fpf.tools/G.5:0.6) applies and calibration evidence is missing, that rule requires abstention. The plan above imposes no such rule by itself.

**Conditional specialization case.** Loop-engineering parity may add further pins after the ordinary comparison boundary above is complete. An evaluation program, benchmark script, or dashboard is part of the evaluation or comparison procedure; it is not the Characteristic being improved.

- Two agentic search setups both claim bounded specialization on the same declared task family.
- Hold the target, checking schedule, budget, available assistance, relevant exposure and entry conditions fixed. Setup A passes at the first check. B passes only at a later check. This establishes the order of observed passes. At the retention check only B passes, and only B succeeds on the specified unpractised tasks. Establish any attribution of transfer to training separately. Suppose the new task names the method to use. To credit B with applying that method, look for the steps it used. A different method might also succeed. For independent selection, look for a record of B choosing before anyone named the method or gave feedback. Check the clues in earlier tasks and in the choice of materials (C.2.8 §§4.3, 4.5). If earlier help could settle the choice, look for an occasion within scope where it leaves the choice open. Where possible, keep the earlier clues and vary a fact of the task that calls for a different method. If a new observation matters, allow for prior exposure and withhold any prompt that would supply the choice. The attempt can show what B selects then. If the assignment prescribed the only permitted method, B had no choice of method to make under that assignment. Where there is no evidence of an independent opportunity, success with the given method leaves B’s ability to choose independently open. [NIST’s January 2026 draft on benchmark evaluations](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.800-2.ipd.pdf#page=21) discusses how instructions can change which ability an evaluation measures.
- Their `ParityReport` names the controls, evidence and telemetry. With A and B the only eligible alternatives, a Pareto frontier on earlier observed success and better later performance retains both. The comparison still needs its subject, scope, windows, baseline binding and comparator editions.

**Show-A — Multi-tradition parity for decision systems.**
Decide whether two reported methods were compared on the same decision problem. Suppose one report measures the error in predicting tomorrow’s failure; another measures the downtime after choosing whether to intervene. A common week of observations does not turn prediction error into downtime. To compare interventions, specify the two decision rules, common outcome and exposure conditions, then establish or calculate that outcome for both. The two original reports can still answer their own questions. ParityPlan pins the evidence window and comparator references. ParityReport publishes what the comparison established and the supporting evidence. A commissioned selection adds its declared outcome. Identify each actual family from a G.2 SoTA pack or a current source. For a comparison of causal methods or a causal-use claim, apply the screen in §4.3b. With only those two reported measures, neither report gives the missing intervention comparison. If both methods also support a common prediction task, compare them on that task with its own evidence and limits.

**Show-B — QD parity (for example, CMA-MAE `arXiv:2205.10752` and DQD `arXiv:2106.03894`).**
For a quality-diversity comparison, suppose a music group keeps generated phrases in two tempo bands. Both archives use the same band boundaries, listening panel, ten-point rating and rule of keeping the highest-rated phrase in each band. Archive A has a slow phrase rated 8 and a fast phrase rated 6. Archive B has a slow phrase rated 9 and no fast phrase. Which archive supplies a choice in both bands? A does. Which supplies the higher-rated slow phrase? B does. If one archive merged the bands, use tempo tags on the retained phrases to determine which bands those phrases cover. The ParityPlan identifies the descriptors, distances and insertion rules used. The ParityReport names the archive states and reports those comparisons separately.

**Show-C — Open-ended parity (POET `arXiv:1901.01753` as an environment–method co-evolution lineage).**
In an open-ended puzzle search, distinguish finding a new puzzle from transferring a solver to it. Two solvers trained on the old maze are frozen before the new maze is generated. Both clear the old maze in the agreed move budget. On the newly generated maze, only the second solver clears it without further training under that same budget and success rule. Use the second trace to show a recorded success. For a live demonstration check that the setup can reproduce it. To assess a double-budget trace under the old limit, first establish the same starting state and show why the solver would behave and the maze respond the same way up to the earlier of termination and that limit. Check whether the prefix reaches the goal. The ParityPlan identifies the environment, transfer test and exploration policy editions. The ParityReport connects the reported result to those test traces. A changed policy reopens its dependent comparisons under G.11.

**Show-D — Causal method rung parity.**
A team compares an observational predictor, an intervention optimizer, and a counterfactual policy strategy under one "best causal method" headline. The team first applies `CausalRungParityScreen`. If differences in rungs, support components, estimands, endpoints or outcome windows make the proposed comparison untenable, it stops at the screen. Report only an independently supported narrower comparison within the permitted branch or abstain.

When full parity remains plausible, `G.9` requires `CausalMethodRungParityRecord`. For each method, the record states `targetCausalUseClaimKind`, target `CausalityLadderRung`, `causalEstimandRef`, interventional-action basis, the support components consumed, relevant C.28 support result, follow-up window, outcome measure, changed transport endpoints, and estimate-result basis.

For different rungs identify the applicable `declaredCausalityLadderBridgeOrLossRef`. Retain any transportability and estimation results required by the comparison. For degraded parity state the common claim that remains, its conditions and grounds. Without one, abstain. If a selection is also required, G.5 can report the selected members for each supported comparison.

