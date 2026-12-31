---
chunk_kind: "child"
pattern_id: "G.4"
pattern_title: "CAL Authoring for a CG-Frame: Operators, Acceptance Clauses, Evidence Wiring"
section_id: "G.4:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/G.4/G.4__006_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "G.4 — CAL Authoring for a CG-Frame: Operators, Acceptance Clauses, Evidence Wiring"
  - "G.4:5 — Archetypal Grounding"
line_start: 157391
line_end: 157429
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
  Identify from the research task what the team needs to establish. Check which nonempty sets of methods can supply the observations and inferences needed together. Among those sets passing both gates, return the non-dominated ones under the declared rule. An unaffordable set may consist entirely of safe, individually non-dominated methods.
* `CAL.EvidenceProfile: EP_SafetyEvidence`
  This profile and `EP_SetCost` give the evidence anchors and currentness pins for the two tests.

`TaskMapRef=<SafetySelectionMap, E4>` cites the task, `CALCharterRef=<SafetyCALCharter, E2>`, `TaskSignatureRef=SafetyPortfolioTaskSignature-E4`, `AC_SafetyGate-E2`, `AC_Budget-E1`, `Flow_ParetoPortfolio-E2`, `DominatesPareto-E3`, `EP_SafetyEvidence-E4` and `EP_SetCost-E1`. G.5 resolves the declarations and verifies the signature. Keep edition E3 of the task map available for replay. Its omission of the budget clause prevents using that map to establish affordability.

**When a result uses a different meaning or reference plane.**
A `SafetyClass` result uses an expression with a different F.17 source-local meaning or comes from another ReferencePlane. To use a class in one scheme as evidence for a class in the other, cite the exact F.17 cells and the F.9 relation relied on. Establish that the inference holds in the required direction under the stated conditions. A clause testing the two classes independently can use each in its own scheme. Cite the applicable plane or edition crossing records. The clause keeps its declared `ClaimScope` and window; the import does not silently widen either.

**What establishes that a particular evaluation was carried out?**

A reusable acceptance clause declares what to test. Suppose the evaluation log shows which system received the input, applied `AC_SafetyGate` and returned the verdict. Check its boundary, runtime and decision trace. Does the system regulate evaluation under the rule, binding inputs, rejecting incompatible results and returning `unknown` when required, or does it only relay the verdict? Establish its qualification under A.2 independently of its appointment. For A.13 establish what kept its assignment for candidate `C-17` in force throughout this evaluation (A.2.1 §4.3). Release and reappointment would break continuity. A gap in the record can leave it open.

With that performer established, recover the Work independently from its history, enacted Method, time and containing System (A.15.1). To attribute it to this assignment, follow the instruction for `C-17` to the evaluation it initiated and check which appointment the evaluator acted under (F.6). Two appointments can cover the same period. Dates alone cannot choose between them.

The A.6.1 application binds `C-17` as the candidate. It binds the current C.16 result for its safety class separately to `SafetyResultArgument-D1`. Raw output or a cost measurement fails the result input check. With admissible evidence allowing classes on both sides of the threshold, this rule returns `unknown`. A new admissible measurement result can support another application of the same clause. Check the separate account of the verdict against that application (§4.4a), its provenance under A.10 and G.6 where applicable, and its currentness under B.3.4 and G.11. If postponement is an available option and the chooser selects it now, the disposition is `choose now` (C.11). To say the verdict informed that choice, establish the actual decision and its use of the verdict. A record stating only that choice leaves the measurement Work and the evaluation unestablished.

**Does the available evidence settle the acceptance threshold?**

For the pump-triage use in G.5 §0.5, consider a separately declared gated variant. `AC_InputConditionGate-E1` accepts a declared probability of at least 0.85 that both the measurement series is valid (event A) and its time alignment is valid (event B) for the same 24-hour input. Its scope, evaluation window, result-input declaration, and `unknown` behavior belong to this G.4 clause, not to the default composition rule. `PumpInputEvidence-E1` supplies the receiving model and provenance for those event meanings and probabilities. An applicable `TaskMapRef` binds that clause, profile, and the matching C.22 task signature.

Suppose the application inputs establish P(A)=0.9 and P(B)=0.9 and the profile's model establishes independence. The model gives P(A ∩ B)=0.81, so the clause returns `fail`. Minimum 0.9 would incorrectly pass. With only these marginals, the intersection is at most 0.9 (it lies in each event) and at least 0.8 (the union cannot exceed 1). Coincident failures give 0.9 and disjoint failures give 0.8. At the 0.85 threshold, both a pass and a fail are consistent with the marginals. The clause returns `unknown` and its declared downstream degrade/abstain behavior applies. A formal lane tag supplies no further information about the dependence. For a criterion of at least 0.8, the lower bound already suffices.

For a different receiving question that asks only for a qualified comparison on existing heterogeneous support, the profile retains the proof, empirical contributions, shared-bias limitations, and contrary evidence under B.1.3/C.2.2. It does not invent a probability or apply `AC_InputConditionGate-E1` to that different question. The ordinary G.5 shortlist remains available without an additional assurance calculation.

