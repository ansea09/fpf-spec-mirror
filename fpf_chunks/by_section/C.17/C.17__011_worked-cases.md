---
chunk_kind: "child"
pattern_id: "C.17"
pattern_title: "Characterising Generative Novelty and Value"
section_id: "C.17:9"
section_title: "Worked cases"
source_path: "FPF-Spec.md"
output_path: "by_section/C.17/C.17__011_worked-cases.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.17 — Characterising Generative Novelty and Value"
  - "C.17:9 — Worked cases"
line_start: 68527
line_end: 68568
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15.1"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.ECS"
  - "A.3.1"
  - "A.3.2"
  - "B.3"
  - "B.4"
  - "C.11"
  - "C.11.CRC"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.40"
  - "E.10.LRN"
  - "F.18"
  - "F.6"
  - "F.9"
  - "G.11"
  - "G.5"
keywords:
  - "ConstraintFit"
  - "Novelty"
  - "Use-Value"
  - "bounded quantitative result"
  - "evidence"
  - "incomparability"
  - "named comparison basis"
  - "qualitative-first evaluation"
  - "uncertainty"
---

### C.17:9 - Worked cases

Before choosing a score, ask what would distinguish the answers the recipient needs. A comparison with a design corpus may establish that an arrangement differs from earlier ones. A comparison of two assemblies under the same shop conditions may establish a gain for the shop. Admission for production can also depend on a tooling restriction. Look for the comparison and evidence each of these questions calls for. One design can have a result on one of them while another remains open.

#### C.17:9.1 - Pump design: stop early or open the measurement branch

Identify `P-22` as the exact design episteme. Compared with the admitted five-year pump-design set, its inspected split-clamp arrangement is a supported difference. Assembly evidence supports shorter assembly than the current shop design P-11, and the candidate must not require new tooling. The cited comparison uses the same assembly task and conditions. State what was inspected and the limit of that support. A second shop asking the same question can use the supported conclusion when its assembly conditions and comparison basis match.

To use Novelty value `0.42`, cite `P22-NoveltyResult-4`, an already constituted C.16 measurement-result episteme. Its chain identifies P-22 as the measurement subject, the Novelty Characteristic and Scale, exact similarity Method, the calibrated `[0,1]` CAD-graph similarity result used by the declared Novelty construction, encoder and model edition, uncertainty, dated measurement Work, actual bindings, time, and evidence. The Method compares `P22-CADGraph-7`, produced from and representing P-22 under `CADGraphProjection-2`, with graphs produced by the same projection for every corpus design; the result states that this projection omits surface finish and manufacturing tolerances. If the current action measures novelty, constitute that chain first. To check eligibility for this shop, follow each proposed assembly operation and check whether the shop can carry it out with the tooling it has. Check that the same tools can serve the complete sequence. Record the result. Knowing that the shop rules out new tooling leaves that question open.

A `CreativityEvaluationResult` can now report the supported difference and the assembly comparison with P-11. To establish eligibility, check each applicable must-condition. To place P-22 on a non-dominated front, use the declared comparison over eligible rivals (§7). The two results about P-22 alone leave its front membership open.

If an audit asks who produced `PumpCreativityAssessment-17`, establish the work by which the participating evaluator or evaluators applied `PumpCreativityAssessmentMethod-2`. A supplier of one coordinate need not have made the overall assessment. State any required assignment or independent approval, and the grounds for it. The MethodDescription explains the Method, the result states claims, and an assertion of an exact operation application or binding requires its own A.6.1 grounds.

#### C.17:9.2 - Software and algorithmic design

**Software design.** In this worked example, `ETL-Parallel-12` is compared with 40 admitted internal pipeline designs through `ASTGraphSimilarity-3`, whose declared Novelty construction uses calibrated `[0,1]` similarities. The Method compares AST-graph representations produced by the same declared parser and projection for the evaluated design and every corpus design; the result states that runtime configuration and deployment topology are not preserved by that projection. Its Novelty result is `0.36`.

A fixed-workload benchmark reports an 18% lower p95 latency than the serial baseline, but the segregation-of-duties test fails. The benchmark run, corpus edition, nearest-neighbour report, and policy test are the evidence.

The result therefore supports a latency gain but leaves the design ineligible for the stated use; if the candidate is revised for that use, repair the isolation boundary and repeat the affected tests before claiming that the revised design meets this constraint.

**Algorithmic search Work.** In six hours the team tagged nine dated attempts in `SpikeSet-7` by approach. The three declared classes represented in the Work records give `DiversityOfSearch = 3 classes`. The first runnable output appeared after 2 h 10 m. No one ran the held-out viability test during the search. Running it now can date a successful check. To date the first viable output, establish which dated version would have passed under the original conditions and rule out every earlier attempt. Testing just the survivor can leave that time unknown.

#### C.17:9.3 - Health analytics

The development group asks whether `Cardio-Readmit-H4` improved on its baseline in the original evaluation. On the same frozen test set, the held-out AUROC is `0.79` against `0.75`, clearing the declared uplift threshold of `0.03`. The model card, held-out plot and evaluation Work support that local Use-Value result. Hospital B asks a further question about performance there. Identify the population, definition of the outcome and conditions on which the original comparison depends, then establish what connects them to Hospital B. The case supplies the original test and no receiving-use pilot or other grounds for that transfer. Report the local result now. A justified correspondence or a suitable local test could support the receiving claim. Use an F.9 Bridge when the hospitals' reference schemes require one.

#### C.17:9.4 - Product reframing

`OnboardingFrame-v1` ends at job setup. `OnboardingFrame-v2` takes responsibility through the first usable result. The governing explanation stands. Adding that outcome to the frame gives `BoundaryShift` under §5.2. Suppose a four-week A/B trial assigns users at random to the existing one-task procedure or to one covering setup and support through first use. The revised group’s median time-to-value was 22% lower on the same outcome definition, clearing the 20% objective for this trial. The frame comparison establishes what changed in the model. The trial evaluates the procedures the groups used. Exploratory Work used 9 of the 12 allowed staff-days, so the realized risk-budget ratio is `0.75` with no overrun. The frame diff, A/B report, WorkPlan, and Work records support the result. This evidence can inform the later choice; it does not make the choice.

#### C.17:9.5 - Scientific and policy proposals

**Scientific proposal.** `ScalingRelation-S4` has Novelty `0.61` from the declared calibrated `[0,1]` similarity construction relative to the admitted literature corpus. The Novelty Method compares one text embedding that describes the proposal with embeddings produced by the same encoder for every corpus paper; the result names that projection and states that notation and experimental detail may be lost. To ask whether the scaling relation itself is new, compare the quantities, conditions and predictions in the papers after translating their notation. An earlier derivation under another name could settle that question even if the encoder put it far away.

Its Surprise is `4.1 bits per token` under `PriorModel-2`, using the same versioned tokenizer and abstract-text sample unit for the proposal and model basis; the per-token normalization handles text length but does not support a claim about equations or full papers.

The corpus, neighbour report, model calibration and derivation evidence support those bounded coordinates. Independent replication is missing; any later empirical-use claim that requires it remains unsupported. Report the available coordinates now and obtain the required replication before making that dependent reliance claim.

**Policy proposal.** In a municipal permit-triage pilot, median processing time under `Policy-P8` is 12% below the prior-procedure baseline. Attributing the difference to the policy requires a comparison under §4.2. The policy passes the declared legal-form test. Subgroup error evidence required by the equity must-criterion is missing, so the pilot leaves eligibility open. Retain the conditional comparison. Do not treat the time gain as sufficient for approval.

