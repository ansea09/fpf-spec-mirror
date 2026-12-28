---
chunk_kind: "child"
pattern_id: "G.4"
pattern_title: "CAL Authoring for a CG-Frame: Operators, Acceptance Clauses, Evidence Wiring"
section_id: "G.4:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/G.4/G.4__006_archetypal-grounding.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "G.4 — CAL Authoring for a CG-Frame: Operators, Acceptance Clauses, Evidence Wiring"
  - "G.4:5 — Archetypal Grounding"
line_start: 156185
line_end: 156229
dependencies:
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.18"
  - "A.19"
  - "A.2.1"
  - "A.2.6"
  - "A.21"
  - "A.6.1"
  - "B.3"
  - "B.3.4"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.23"
  - "E.17"
  - "E.18"
  - "E.8"
  - "F.17"
  - "F.6"
  - "F.9"
  - "G.0"
  - "G.1"
  - "G.10"
  - "G.11"
  - "G.2"
  - "G.3"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.8"
  - "G.9"
  - "G.Core"
  - "U.ClaimScope"
keywords:
  - "CAL Pack@CG-Frame"
  - "Context charter"
  - "acceptance clause"
  - "legal flow"
  - "pass \\"
  - "typed operator card"
---

### G.4:5 - Archetypal Grounding

A team working within a CG‑Frame must choose and justify a set of candidate methods (possibly a selected set or a set retained in an archive) under explicit legality, evidence, and scope constraints. CHR provides the typed measurement basis; CAL declares auditable predicates and flows that separately grounded runtime work may apply.

**Declarations for choosing a set of research methods.**
Each chosen method must be safe. Together the methods must fit the research budget. The charter fixes the CG frame, EntityOfConcern and ReferencePlane. Use a separate `ClaimScope` for each test with its evaluation window. CHR defines `SafetyClass(ord↑)`, `CostUSD_2026(ratio↓)` and `Readiness(nominal)`.

* `CAL.Operator: DominatesPareto`
  Each feasible nonempty set here has a least safety class on the common scale. The team prefers lower total cost and a higher minimum class. Require a strict improvement on at least one and no loss on either. Check the CHR guards first. `Readiness` supplies no order here.
* `CAL.AcceptanceClause: AC_SafetyGate`
  Apply the safety threshold to each method. `SafetyResultArgument-D1` admits C.16 results for `SafetyClass` under A.6.1.
* `CAL.AcceptanceClause: AC_Budget`
  Compare `CostUSD_2026` for the proposed set (`SetCostArgument-D1`) with the budget. Include joint costs and count shared expenses once. Both clauses specify thresholds, scope, window and tri-state policy. Bind actual results on application.
* `CAL.Flow: Flow_ParetoPortfolio`
  Among nonempty sets meeting the research requirements and passing both gates, return the non-dominated ones under the declared rule. An unaffordable set may consist entirely of safe, individually non-dominated methods.
* `CAL.EvidenceProfile: EP_SafetyEvidence`
  This profile and `EP_SetCost` give the evidence anchors and currentness pins for the two tests.

`TaskMapRef=<SafetySelectionMap, E4>` cites the task, `CALCharterRef=<SafetyCALCharter, E2>`, `TaskSignatureRef=SafetyPortfolioTaskSignature-E4`, `AC_SafetyGate-E2`, `AC_Budget-E1`, `Flow_ParetoPortfolio-E2`, `DominatesPareto-E3`, `EP_SafetyEvidence-E4` and `EP_SetCost-E1`. G.5 resolves the declarations and verifies the signature. Keep edition E3 available for replay. Its omission of the budget clause prevents using that map to establish affordability.

**When a result uses a different meaning or reference plane.**
A `SafetyClass` result uses an expression with a different F.17 source-local meaning or comes from another ReferencePlane. To use a class in one scheme as evidence for a class in the other, cite the exact F.17 cells and the F.9 relation relied on. Establish that the inference holds in the required direction under the stated conditions. A clause testing the two classes independently can use each in its own scheme. Cite the applicable plane or edition crossing records. The clause keeps its declared `ClaimScope` and window; the import does not silently widen either.

**What establishes that a particular evaluation was carried out?**

A reusable acceptance clause declares what to test. To report that an evaluation took place, establish the evaluator, the work performed and the application of that clause to the inputs in question. To report its verdict, recover the result of that application. In this example, before the candidate action is admitted as Work, A.13 recovers `SafetyEvaluatorSystem-17 : U.System` for exact action `SafetyAcceptanceEvaluationAction-17`. Its admitted `SafetyEvaluatorBoundary-17` contains the evaluation controller, its active decision state, and the input/output channels through which it applies the clause; it excludes the CAL declarations, measurement-result episteme, candidate, assignment, and containing team System. The action's scope is `SafetyAcceptanceClaimScope-17`, its working situation is `SafetyGateEvaluationSituation-17`, and its window is `2026-07-30T09:00:00Z` through `2026-07-30T09:20:00Z`. It is directed by `SafetyAcceptanceDecisionNorm-17`: apply the current clause to admissible current inputs, return `unknown` when supported possibilities fall on both sides of the acceptance test, and reject an input whose declared result shape is incompatible. The relevant conditions are clause edition, result-shape admissibility, measurement currentness, and uncertainty relative to the threshold.

The local kind `SafetyAcceptanceEvaluatorSystemRole` is declared under A.2. Its membership criterion requires the stable work-facing contribution of safety-acceptance evaluation and goal-directed, condition-sensitive regulation under `SafetyAcceptanceDecisionNorm-17`: the holder must bind admissible inputs, choose the clause-defined verdict, and abstain or return `unknown` when the declared conditions require it. `SafetyEvaluatorDecisionTrace-17` shows `SafetyEvaluatorSystem-17` rejecting an incompatible result shape and returning `unknown` when admissible results include both an accepted and a rejected class; the system-boundary and runtime records show that those actions occurred within `SafetyEvaluatorBoundary-17`. The cited decision-trace, system-boundary and runtime records support the criterion facts under A.2's membership rule; A.10 makes that source-to-use account recoverable. The case independently classifies `SafetyEvaluatorSystem-17` under `SafetyAcceptanceEvaluatorSystemRole`. Neither the candidate Work nor the assignment supplies that classification. No Grade, autonomy result, characteristic profile, or stronger assurance claim is consumed here.

The same A.13 core uses `SafetyAcceptanceEvaluationAssignment`, a directly declared `U.SystemRoleAssignment` species under A.2.1. The species defines holder, assigned-kind, and evaluation-candidate participant meanings; its predicate appoints the holder to evaluate that candidate under the applicable clause for the stated scope, situation, and window. `SafetyAcceptanceEvaluationAssignment-17` obtains with `SafetyEvaluatorSystem-17` as holder, `SafetyAcceptanceEvaluatorSystemRole` as assigned-kind value, and `C-17` as evaluation candidate. Its maximal uninterrupted predicate-true interval covers the full stated window.

Only after that A.13 core is established does A.15.1 independently admit `EvalWork-2026-07-30-17 : U.Work` from its exact performance history, enacted `SafetyAcceptanceMethod`, temporal extent, and obtaining containing-System relation to independently admitted `SafetyEvaluationTeamSystem-17`. The actual A.6.1 application `SafetyAcceptanceApplication-17` binds candidate `C-17` separately from its binding of current C.16 measurement-result episteme `SafetyMeasureResult-E17` to `SafetyResultArgument-D1` while using unchanged reusable clause `AC_SafetyGate`. The assignment is part of the A.13 basis for admitting this Work. Admission does not depend on the F.6 attribution.

Because this worked case states that the Work was performed under an assignment, F.6 afterward establishes `performedUnderAssignment(EvalWork-2026-07-30-17, SafetyAcceptanceEvaluationAssignment-17)` through the same obtaining A.13 assignment. The direct case fact links the named Work and assignment, the holder is the performer, and the assignment interval covers the Work. A different overlapping assignment held by the same performer would not establish this attribution.

`SafetyMeasureResult-E17` states the measured safety characteristic, scale, attributed value, uncertainty, model, calibration, and measurement Work. Distinguish this result from the raw detector output and the acceptance verdict. The clause application obtains `unknown` because both a class meeting the threshold and one below it remain possible under the evidence and the stated rule. A later `SafetyMeasureResult-E18` can bind through separately identified `SafetyAcceptanceApplication-18` while `AC_SafetyGate` remains unchanged. A C.16 result for `CostUSD_2026`, a result with an incompatible declared shape, or raw detector output fails `SafetyResultArgument-D1` before the predicate runs. That failure does not cause a new reusable clause edition. A separate C.2.1 episteme asserts the `unknown` verdict of `SafetyAcceptanceApplication-17` and cites its provenance under A.10 and, when the EvidenceGraph extension is present, G.6. Check currentness under B.3.4 and use G.11 for refresh. For a comparison alone, report what the evidence settles and what remains open. If a later chooser uses this verdict and the C.11 rule warrants selecting postponement from the available options, the disposition is `choose now` and the selected option is to postpone. Link the choice claim to the verdict episteme by the actual premise or decision-use relation. Establish any decision-making Work separately. The clause card, proof-ledger row, evidence edge, and decision record do not retroactively establish the measurement Work or the evaluation occurrence.

**Does the available evidence settle the acceptance threshold?**

For the pump-triage use in G.5 §0.5, consider a separately declared gated variant. `AC_InputConditionGate-E1` accepts a declared probability of at least 0.85 that both the measurement series is valid (event A) and its time alignment is valid (event B) for the same 24-hour input. Its scope, evaluation window, result-input declaration, and `unknown` behavior belong to this G.4 clause, not to the default composition rule. `PumpInputEvidence-E1` supplies the receiving model and provenance for those event meanings and probabilities. An applicable `TaskMapRef` binds that clause, profile, and the matching C.22 task signature.

Suppose the application inputs establish P(A)=0.9 and P(B)=0.9 and the profile's model establishes independence. The model gives P(A ∩ B)=0.81, so the clause returns `fail`. Minimum 0.9 would incorrectly pass. With only these marginals, the intersection is at most 0.9 (it lies in each event) and at least 0.8 (the union cannot exceed 1). Coincident failures give 0.9 and disjoint failures give 0.8. At the 0.85 threshold, both a pass and a fail are consistent with the marginals. The clause returns `unknown` and its declared downstream degrade/abstain behavior applies. A formal lane tag supplies no further information about the dependence. For a criterion of at least 0.8, the lower bound already suffices.

For a different receiving question that asks only for a qualified comparison on existing heterogeneous support, the profile retains the proof, empirical contributions, shared-bias limitations, and contrary evidence under B.1.3/C.2.2. It does not invent a probability or apply `AC_InputConditionGate-E1` to that different question. The ordinary G.5 shortlist remains available without an additional assurance calculation.

