---
chunk_kind: "child"
pattern_id: "F.15"
pattern_title: "Static and Regression Conformance Harness for Naming and Semantic Unification"
section_id: "F.15:13"
section_title: "Archetypal Grounding - worked cases"
source_path: "FPF-Spec.md"
output_path: "by_section/F.15/F.15__015_archetypal-grounding-worked-cases.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "F.15 — Static and Regression Conformance Harness for Naming and Semantic Unification"
  - "F.15:13 — Archetypal Grounding - worked cases"
line_start: 153206
line_end: 153271
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.2"
  - "A.2.1"
  - "A.2.5"
  - "A.2.6"
  - "A.2.7"
  - "A.22"
  - "A.6.1"
  - "A.6.5"
  - "B.3"
  - "B.3.4"
  - "C.2.1"
  - "E.10.D2"
  - "E.17"
  - "E.24.PUB"
  - "F.10"
  - "F.13"
  - "F.14"
  - "F.17"
  - "F.18"
  - "F.19"
  - "F.4"
  - "F.6"
  - "F.8"
  - "F.9"
  - "G.11"
keywords:
  - "Bridge"
  - "NameCard"
  - "RSCR"
  - "SCR"
  - "SchemeSenseCell"
  - "UnifiedTermRow"
  - "exact versions"
  - "finite naming slice"
  - "regression"
  - "result reuse"
  - "static conformance"
---

### F.15:13 - Archetypal Grounding - worked cases

#### F.15:13.1 - Activity and task under two run schemes

A reporting team wants to describe selected task executions as activities and tell its readers which timing information the description retains. It has resolved the local meanings of `activity` under `PROVORunScheme-2026` and `task` under `IEC61131RunScheme-2026` as two exact F.17 SchemeSenseCells. The proposed use makes the direction of the comparison and any loss of timing information material.

F.15 result:

* SCR-F15-S3 checks each exact triple; shared run-language does not merge them.
* SCR-F15-S12 requires an obtaining F.9 occurrence before the comparison uses a semantic relation. Its Card is optional and its bounded-use claim is separate. When the claim concerns use of the whole chain, check the combined rule and tolerance and establish current reliance on the composite claim before using it. A commission confined to the local checks can finish there.
* Retaining exact start and finish on one time basis preserves elapsed time. Runs released with different periods can yield identical times for this execution. Recover the release period separately if it matters.
* Any F.17 row must pass its own gate. It may contain the exact cells needed by the row use; table shape does not create the row.
* An `ExecutionSystemRoleKindDescription` remains an F.4 episteme about one exact local `ExecutionSystemRole` under one scheme; it does not describe both cells, assign a system, or prove work.
* If a later `task` sense becomes cyclic while the `activity` sense remains non-periodic, RSCR-F15-E4 and E9 compare exact later cells and Bridge candidates; evidence may change the use claim or reliance without silently rewriting the prior Bridge.

Suppose `CheckRun-17` is dated assessment `U.Work`, `CheckMethod-17` is its semantic `U.Method`, `CheckInterval-17` is the Work interval, and `HarnessSystem-17` is the containing System. `Evaluator-17` is the admitted `U.System` that performs the Work using that Method during `CheckInterval-17`.

First recover Evaluator-17's A.13 core for this action, including declared assignment species `EvaluatorAssignmentSpecies-17` and one obtaining occurrence `EvaluatorAssignment-17` with every required participant value, Evaluator-17 as holder, and interval coverage.

A.15.1 then independently admits `CheckRun-17` from its performance history, enacted Method, interval, and containing-System relation. To test performance under `EvaluatorAssignment-17`, trace that assignment’s request to the check actually undertaken. Suppose the request and run history establish that `CheckRun-17` carried it out. Those facts support the further link to that same assignment under F.6 §4.2.

`ApplySCR-S12-17` is the exact A.6.1 rule application and bindings. `BridgeRuleResult-17` is a separate C.2.1 result claim; `WitnessTrace-17` and its A.10 path are separate again. The record `UnificationConformanceRecord-17` cites these independently admitted items. Publishing the record requires an E.24.PUB publication occurrence with a particular expression borne by a carrier. If a reusable publication form is selected, check that expression’s conformance to it.

#### F.15:13.2 - Service availability across service and observation schemes

A service owner can ask what status a service-management scheme assigned for July, or whether uptime in July met the service promise. The status and the observation are available under different interpretation rules. Identify which question the report must answer before selecting its checks. Use exact cells when the report also relies on the local meanings of the names.

F.15 result:

* SCR-F15-S14 requires F.10 for the status family/value, bearer, target, scope, window, source condition, and intended use, or the exact defining or testing rule for the current status claim.
* If the comparison uses a semantic correspondence, check it under SCR-F15-S12 and S13. To use the uptime measurement to judge service fulfilment, check the applicable measurement and acceptance rules. A shared label or row establishes neither claim.
* Observation evidence and A.10 reliance are not the status value, comparison result, assurance claim, or F.15 result.
* Use B.3 only when an actual named assurance claim is current. If a direct rule requires that claim for this use, recover it first; materiality or slice membership alone establishes no assurance claim.

#### F.15:13.3 - Rename a SystemRoleKindDescription without changing the described kind

`IncidentReviewerSystemRoleKindDescription@t0` and `ServiceIncidentReviewerSystemRoleKindDescription@t1` describe the same exact `IncidentReviewerSystemRole` only if F.4's candidate domain, operative membership condition, intended member/non-member boundary, continuity rule, current `KindSignature`, effective scheme, and description claims support that continuity. A changed source, practice, or name alone decides neither sameness nor difference.

F.15 result:

* RSCR-F15-E7 compares the two exact description epistemes and the described local system-role kind.
* RSCR-F15-E8 permits F.13/F.18 alias or rename treatment only for expression change with value, scheme, sense, and use preserved.
* F.18 updates the NameCard; F.17 updates a public row only if that row use is current and its gate passes.
* If the described system-role kind or description claim changed, F.4 and C.2.1 identify the affected value or episteme; F.18 rechecks naming when the change affects its value, interpretation or use. F.15 does not infer continuity from the label.

#### F.15:13.4 - Partial Bridge later claimed as equivalence

An exact `Partial-overlap` Bridge once obtained between an OWL subclass sense and the sense of order on formal concepts in a specified context (F.7 §11.4). A later formal result claims equivalence inside one constrained fragment.

F.15 result:

* RSCR-F15-E9 keeps the prior occurrence fixed and identifies the exact later endpoint/profile candidate.
* RSCR-F15-E10 requires the Equivalence predicate and dependencies to be true for a separately identified occurrence; new witnesses or `CL` do not suffice.
* The constrained-fragment substitution is a separate bounded-use claim with its own rule, tolerance, polarity, and reliance.
* For the C.29 comparison, identify which OWL classes correspond to which formal concepts. In the chosen formal context compare the sets of objects under each concept, or compare their attributes in reverse inclusion order (F.7 §11.4). For OWL entailment, class inclusion must hold in every model of the ontology. Check that the ontology has a model. For a claim that the subclass can have members, also find a model with such a member. A class empty in every model is included in every class. What warrants carrying an inclusion from one account to the other? Test both directions inside the stated fragment. If the proposed correspondence concerns adjacency itself, test that predicate separately. In a finite diagram of immediate neighbours, find how the drawing indicates which concept has the larger extent. Follow paths in that direction to recover strict order, including cases with no direct edge. Account for equality separately. C.29 governs the mathematical-lens claim; F.15 checks that no description, Card, or result label silently strengthens the relation.

#### F.15:13.5 - Peak-hours status proposal

A team proposes `PeakHoursAvailabilityStatus` as a new family because one existing status is used in another time window.

F.15 result:

* SCR-F15-S14 fails if F.10 or the applicable status rule shows only a changed window or use.
* RSCR-F15-E11 compares the exact family/value, bearer, target, scope, window, source condition, and use rather than the suffix.
* Use F.10 or the applicable rule to decide whether a distinct family exists. If only the window changed, keep the family. Establish the applicable value from results for the new window and state that window with it. A proposal to rename that same family needs its own grounds under F.14, F.8 and F.18.

