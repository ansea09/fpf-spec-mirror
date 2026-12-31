---
chunk_kind: "child"
pattern_id: "A.15.2"
pattern_title: "U.WorkPlan: Plan Content for Coordinating Future Work"
section_id: "A.15.2:6"
section_title: "Archetypal grounding (parallel domains)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.2/A.15.2__007_archetypal-grounding-parallel-domains.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.15.2 — U.WorkPlan: Plan Content for Coordinating Future Work"
  - "A.15.2:6 — Archetypal grounding (parallel domains)"
line_start: 35268
line_end: 35325
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.15.3"
  - "A.15.4"
  - "A.15.5"
  - "A.2.1"
  - "A.2.2"
  - "A.20"
  - "A.21"
  - "A.3.1"
  - "A.3.2"
  - "A.6.1"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.1.4"
  - "B.1.6"
  - "B.3"
  - "B.5.MR"
  - "C.2.1"
  - "C.27.TA"
  - "C.32.P2S"
  - "E.17"
  - "E.24"
  - "E.24.UK"
  - "F.9"
  - "U.Method"
  - "U.MethodDescription"
  - "U.SystemRoleAssignment"
  - "U.Work"
keywords:
  - "PlanItem content"
  - "horizon"
  - "intended-work episteme"
  - "no actuality by plan"
  - "performer and capability conditions"
  - "positive or governed-negative local fulfilment assertion"
  - "possible future performance"
  - "present EntityOfConcern"
  - "reusable predicate semantics"
  - "variance"
---

### A.15.2:6 - Archetypal grounding (parallel domains)

These constructed cases stipulate their project facts. The hospital case follows one plan item through a later comparison; the other cases show different constraints and reuse limits.

**How to read the hospital plan ([§4.3](https://fpf.tools/A.15.2:4.3)).** A day’s schedule coordinates the planned cases. The workflow for an appendectomy says how to perform it. If the planner adds “DrK will operate”, this names the intended performer. To establish who actually worked under which assignment, follow the roster and the case history below. “The operation was under way at 10:00” needs evidence of the occurrence. For a shift budget, establish consumption separately.

#### A.15.2:6.1 - Hospital OR day plan (shift rota + cases)

* **WorkPlan:** `OR_DayPlan_2025-08-12-E3 : U.WorkPlan` is one C.2.1 episteme. Its present `EntityOfConcern` is existing system `OR-Service-System-12 : U.System`; its effective reference scheme is `HospitalORPlanningScheme-E4`; its horizon is `2025-08-12T00:00:00+03:00/2025-08-13T00:00:00+03:00`. Proposed case performances remain ClaimGraph designators and are not dated Work occurrences.
* **One `PlanItem`:** `Case_1_Appendectomy` coordinates proposed performance `PlannedAppendectomy-Case1` through the following content.

| PlanItem concern | Filled value |
|---|---|
| target method | `LaparoscopicAppendectomyMethod-E2 : U.Method` |
| planned window | `2025-08-12T09:00:00+03:00/2025-08-12T10:30:00+03:00` |
| intended performer and system-role-kind conditions | one performer System satisfying `SurgeonSystemRole` and `AppendectomyLeadCapability-v3`; one performer System satisfying `AnesthetistSystemRole` and `ORAnesthesiaCapability-v2`; these are intended conditions, not system-role assignments |
| budget and reservations | 90 minutes of `OR-3`, one `SterileKit-A17`, and consumables budget `ORCase1-Consumables-B3` |
| dependency | positive `PreOpClearance-Case1-E2` claim must be current before the planned window starts |
| acceptance target | `procedureCompleteBy10:30`, compared under C.27.TA against the exact Work extent after Work occurs |
| baseline | C.2.1 episteme `OR-DayBaseline-2025-08-05-E1` |

* **Later Work:** The case independently admits DrK and DrM as Systems. Under the local A.13 criteria, DrK regulates the operative action to the procedure target and DrM maintains the declared anesthesia conditions under relevant perturbations; the stipulated observations support these classifications for the surgery scope and window. Under the directly declared assignment species, the stipulated case facts establish obtaining `RA-Surgeon-DrK-2025-08-12` and `RA-Anesthetist-DrM-2025-08-12` occurrences with those Systems as holders and the intended local kinds, covering that window. The observed performance history and the local containing-System predicate place the complete occurrence within `OR-Service-System-12`. For this constructed case, also assume that all six common construction components under A.1:4.2 have been independently established for `AppendectomyWork-2025-08-12-Case1`.

  These premises and the enactment and extent below independently admit `AppendectomyWork-2025-08-12-Case1 : U.Work` under A.15.1, with `workContinuityPolicyRef = SingleProcedureFromAnesthesiaStartToHandover-E1`, temporal extent `2025-08-12T09:04:00+03:00/2025-08-12T10:21:00+03:00`, and `enactsMethod` to `LaparoscopicAppendectomyMethod-E2`.

The theatre roster assigns Case 1 to DrK as surgeon and DrM as anesthetist. The completed case record identifies this joint procedure as their execution of that rostered case in those respective capacities. Those links support the two F.6 relations `performedUnderAssignment` for `RA-Surgeon-DrK-2025-08-12` and `RA-Anesthetist-DrM-2025-08-12` through those same assignments. The named policy tests the within-window claim qualified under C.27.TA. Either failed F.6 relation alone would prevent this attribution-dependent fulfilment conclusion while preserving independent Work admission. If the same finding questions an actual admission premise, recheck that premise and its dependents under A.15.1.
* **Named one-case policy:** `ORCase1FulfilmentPolicy-E2` is one C.2.1 episteme about plan episteme `OR_DayPlan_2025-08-12-E3`, interpreted under `HospitalORPlanningScheme-E4`. Its ClaimGraph is limited to item `Case_1_Appendectomy` and states positive polarity exactly when the identified Work enacts the target Method, both required `performedUnderAssignment` relations obtain, and its extent lies inside the planned window. It uses only those four facts for this local conclusion, does not travel to another plan episteme, and admits no fulfilment relation kind.
* **Visible result:** C.2.1 assertion episteme `OR-DayPlan-Case1-Fulfilment-Assertion-E1` has `OR_DayPlan_2025-08-12-E3` as its `EntityOfConcern`; its ClaimGraph names `AppendectomyWork-2025-08-12-Case1`, item `Case_1_Appendectomy`, policy `ORCase1FulfilmentPolicy-E2`, the four supporting facts, and positive polarity. The result says that this Work satisfies this plan item under that policy. It does not rewrite the plan and does not assert a universal relation.
* **Nearest false shortcut:** a theatre log row carrying key `Case_1_Appendectomy` and start time `09:04` establishes neither `performedUnderAssignment` nor `enactsMethod`. Without those independently obtaining facts the local conclusion returns `missing-information`; matching labels and times produce neither negative polarity nor fulfilment.
* **Edition boundary:** this is the first plan episteme selected for the day. Changing its ClaimGraph identifies another episteme; edition continuity with the earlier plan requires its own C.2.1 basis. If that relation is unestablished, continuity remains unresolved rather than becoming negative. A reused label or `Rev-4` note supplies no such basis. A later fulfilment policy must identify whichever plan it judges.

#### A.15.2:6.2 - Fab maintenance weekend (asset reservations)

* **WorkPlan:** `Fab_Maintenance_W36` is interpreted under `FabMaintenancePlanningScheme-E3`, has horizon `[2025-09-06T00:00Z, 2025-09-08T00:00Z)`, and concerns already identified `Fab-Production-System-4 : U.System`. `Tool_42` and `Tool_13` remain assets named by the PlanItems; they are not an unproved joint EntityOfConcern.
* **`PlanItem` content:** `Tool_42 chamber clean` under `ChamberCleanMethod-E2`; `Tool_13 calibration` under `ToolCalibrationMethod-E1`; the ClaimGraph carries an exclusivity constraint with production windows. The scheduling policy, per-item windows and reserved quantities remain case inputs for this abbreviated illustration.
* **Reservations and decision:** nitrogen, DI water and a metrology window. Suppose each task takes one uninterrupted hour with the sole metrology technician, either order is allowed and both tasks must finish in the same maintenance window. When the technician and both tools are free for three hours clear of production, with all other inputs ready, reserve consecutive hours for the two tasks. If the only available hour is the same for both, the separate reservations cannot be honoured together. Changing the window or providing another qualified technician is a new planning choice.
* **Later local assertion:** The chamber-cleaning Work occurrence is identified independently as an individual admitted under `U.Work`. `FabChamberCleanPlanUsePolicy-E1` counts this item as fulfilled exactly when that Work enacted `ChamberCleanMethod-E2`, stayed inside the planned window, and kept nitrogen use within the reserved amount. A.15.1 supplies the Work and enactment facts; C.27.TA qualifies the within-window claim; B.1.6 supplies the resource aggregate used in the budget comparison. For this illustration, assume that the three policy conditions all obtain; a separate C.2.1 assertion about the plan then states positive fulfilment. Early completion and nitrogen underrun additionally require the corresponding strict comparisons. A shared item label or reservation row supplies none of those facts.
* **What can a [temperature curve](https://fpf.tools/A.15.2:4.3) tell us?** A thermodynamic trajectory predicted for the chamber can help choose the window. For evidence of the actual cycle, trace the plotted points back to time-stamped sensor readings for this chamber and run. Check which points came from interpolation or prediction. From each reading, work out how far the true temperature could be from it before the next one. Add a bound on the measurement error to a bound on the change in that interval and compare the sum with the margin to the limit. Cover both ends of the cycle too. To claim compliance throughout the chamber, also allow for differences between the sensor location and the rest of the chamber. Check that these bounds suffice under the stated limits. Even that would leave the nitrogen budget to check.

#### A.15.2:6.3 - Data-center rollout (multi-context plan)

* **WorkPlan:** `DC_Rollout_Phase-2` is interpreted under `DCOperationsPlanningScheme-E5`, has horizon `[2025-09-01T00:00Z, 2025-09-15T00:00Z)`, and concerns already identified `Service-A-Operations-System : U.System`. The Security Audit scheme remains a separate interpretation source used only through the branch below.
* **Interpretation boundary:** Operations uses `DCOperationsPlanningScheme-E5`; Security Audit uses `SecurityAuditScheme-E4`. Their acceptance criteria remain separate; apply the branch in §5, item 7 before proposing any cross-context reuse.
* **Bridge premise:** F.17 cells `OperationsReadyCell-E3` and `SecurityAuditPassedCell-E2` participate in F.9 Bridge `OpsAuditReadinessOverlapBridge-E1` under `OpsAuditPartialOverlapProfile-E1`. Apply both readings to the same proposed deployments. Both exclude a known blocking security defect. For this comparison assume that one deployment qualifies under both, one passes audit but lacks the rollback rehearsal required by Operations, and one meets all Operations conditions, including rehearsal and live monitoring, but fails an additional audit criterion. Together these premises establish `Partial-overlap` ([F.9 §6.1](https://fpf.tools/F.9:6.1)).
* **Rejected verdict transfer:** C.2.1 claim `AuditPassAsOperationsReadyUse-E1` proposes copying `GateDecision=pass` from A.21 gate `SecurityAuditGate-E2` into an A.15.5 work-entry readiness result, from the audit cell to the Operations cell, by identity transfer and with zero tolerance for omitted readiness conditions. The deployment that passes audit without a rehearsal rules out this transfer even on its own. A.10 evidence-provenance path `OpsAuditTransferEvidencePath-E1` has `RelianceDisposition=pass` for that negative claim, so the team retains the A.21 audit decision and evaluates Operations readiness separately under A.15.5. The obtaining Bridge remains true. A narrower plan use may cite the audit decision as one readiness input; it still cannot transfer the verdict.
* **`PlanItem` content:** `Deploy Service A` calls for the staged deployment Method family by the Operations team. `Pen-test A` calls for a penetration test by a qualified Security Audit team. The plan ClaimGraph specifies the windows, dependency predicates and their conditions.
* **Later local assertions:** Deployment and audit Work occurrences are identified independently as individuals admitted under `U.Work`. Separate operations and audit evaluations apply their own targets and produce separately governed verdicts; plan-use assertions state local fulfilment and per-context comparison without adding those actual facts to the plan content or creating one cross-context fulfilment relation.

#### A.15.2:6.4 - The inspection moved. Is the machine free?

For the inspection of `Lathe-7`, the maintenance team uses `FabMaintenanceScheme-E2`. The plan concerns the existing lathe. It gives horizon `2026-07-27`, item `inspect-spindle`, method `SpindleInspectionMethod-E2`, window `08:00–09:00`, intended performer System `MaintenanceTech-4` with local kind `MaintenanceTechnicianSystemRole`, a one-hour machine reservation, dependency `lockout complete`, and baseline `normal vibration`. The inspection needs the full uninterrupted hour. The team can coordinate the rota and reservation for that day from this content and stop before selecting a later fulfilment or variance comparison. Add a lockout item. The [dependency between the two items](https://fpf.tools/A.15.2:4.4) requires the clearance for that lockout to be current when inspection begins. If lockout will not be complete by 08:00, the planners defer the inspection or revise its window and reservation.

Suppose lockout is late. The planner and the technician agree to move the inspection to 10:00–11:00. The team must release unused bookings. A second message repeats the confirmation of the 08:00 booking. Has a cancellation since taken effect? The planner checks with the reservation service. It reports that the old booking is still active and the new hour remains unbooked. To [carry out the revision](https://fpf.tools/A.15.2:4.1), the planner still needs to secure the new hour and obtain confirmation that the old booking has been cancelled. Releasing the old slot may still leave the lathe unavailable for production if the maintenance crew has already taken it out of service.

**Which plan did we follow?** Return to the original plan. Suppose lockout was complete on time and the inspection went ahead. The record of a request to move it arrived afterwards. Was the change already in force? Establish what the governing agreement required and when it occurred. If an effective change required prior agreement and that never occurred, compare the inspection with the original plan. The date on a later edit alone cannot establish a missed appointment.

**What did the booking messages settle (§4.3)?** An authenticated confirmation from the service can settle which slot was booked. Two copies still concern that same booking. They do not establish that the reservation still holds or that anyone inspected the spindle. For [§4.5](https://fpf.tools/A.15.2:4.5), suppose fulfilment requires the named method in the agreed window. Even a new vibration reading in that window leaves the method open if a different procedure could have produced it.

