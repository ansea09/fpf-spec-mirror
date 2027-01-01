---
chunk_kind: "child"
pattern_id: "A.2.5"
pattern_title: "SystemRoleAssignmentStateRelation - Assignment-State Recognition for Work Admission"
section_id: "A.2.5:6"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.5/A.2.5__009_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.2.5 — SystemRoleAssignmentStateRelation - Assignment-State Recognition for Work Admission"
  - "A.2.5:6 — Archetypal Grounding"
line_start: 7949
line_end: 8013
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.2"
  - "A.2.1"
  - "A.2.2"
  - "A.2.7"
  - "A.21"
  - "A.6.5"
  - "A.6.REL"
  - "C.3"
keywords:
  - "Work admission"
  - "assignment-state predicate"
  - "assignment-state relation"
  - "evidence boundary"
  - "state condition"
  - "time window"
---

### A.2.5:6 - Archetypal Grounding

#### A.2.5:6.1 - Robot Inspection After Recalibration

The robot can keep its inspection assignment while its readiness to inspect a bearing changes. Follow `Robot-7` across recalibration to see which of those claims the shift schedule settles.

On 10 August the shift controller has assigned `Robot-7` to inspect bearings until 17:00. This is a separate shift from [A.2.1 §5.1](https://fpf.tools/A.2.1:5.1). The domain declares the species. The following description gives the two participants of the occurrence and its interval.

```text
InspectionShiftAssignment <: U.SystemRoleAssignment

Robot7InspectionShiftAssignment-17 : InspectionShiftAssignment
  HolderSystemSlot: Robot-7
  AssignedSystemRoleKindSlot: InspectorSystemRole
  assignmentInterval: [2026-08-10T09:00, 2026-08-10T17:00]
```

The bearing-inspection method requires `InspectionReady` throughout the declared inspection interval. The robot must have current calibration, stay within clock tolerance and its operating envelope, and be free of quarantine. Test the conjunction at each instant under `InspectionReadyAt`. The `InspectionReady` test for the full interval uses that coverage. The temporal readings distinguish these two predicates (§4.2). All but synchronization hold at 09:00. The clock first meets tolerance at 09:20. All four hold together from then until calibration expires at noon. This supports an affirmative assertion about the first episode of `InspectionReadyAt`.

```text
SystemRoleAssignmentStateAssertion:
  directClaimFamilyRef: A.2.5 SystemRoleAssignmentStateRelation
  SystemRoleAssignmentSlot: U.RelationRef(Robot7InspectionShiftAssignment-17)
  StatePredicateSlot:
    systemRoleKindRef: U.KindRef(InspectorSystemRole)
    NormalizedTruthConditionClaimGraph:
      CalibrationCurrent(Robot-7)
      and ClockSynchronizationWithinTolerance(Robot-7)
      and InspectionOperatingEnvelopeFit(Robot-7)
      and no ActiveQuarantineRelation(Robot-7)
    TemporalReading: conjunction at the instant tested
    Applicability: bearing inspection Work under InspectionShiftAssignment
    SemanticBasisRefs: omitted; these clauses use the direct subject predicates without another meaning-bearing edition
  assertionPolarity: affirmative
  systemRoleAssignmentStateExtent: [2026-08-10T09:20, 2026-08-10T12:00)
```

A calibration report can support this assertion through A.2.4. It cannot supply all four grounds. Consider the claim that the assignment satisfies `InspectionReady` **throughout** an inspection window from 09:20 to noon inclusive. The first episode covers all 160 minutes by duration but misses noon. The claim fails. The continuous test passes on `[09:20,12:00)`. At 12:30 recalibration can start a second episode under the same assignment and predicate if all the other conditions still hold ([§4.3](https://fpf.tools/A.2.5:4.3)).

**Both inspectors were ready. Was the inspection covered?** Both assignments remain in force and ready for all 600 minutes. Coverage requires one inspector in charge. The first must open the inspection and the second must close it. The handover must begin at minute 300. The first relinquishes responsibility then. If the second takes charge immediately, the inspection is covered throughout. If the second takes charge at 310, only 590 minutes are covered, below the 594 required for 99%. The two readiness histories are identical in both cases ([§4.5](https://fpf.tools/A.2.5:4.5)).

**An incomplete log.** We know the required state held for exactly one half of a shift, either the first or the second, with the midpoint belonging only to the second half. These histories share no covered instant. Both histories satisfy a half-shift minimum ([§4.5](https://fpf.tools/A.2.5:4.5)).

#### A.2.5:6.2 - Drive Motor in a Pump Assembly

Take the equipment assignment in A.2.1 §5.3. `Motor-M1` is assigned as the drive for `PumpAssembly-A` under `DriveMotorSystemRole`. The current Work claim needs `DriveReady`, whose predicate names the exact supply relation, torque capability-fit relation, thermal band, and installed-connection relation.

The pump assembly grounds those direct claims; it is not a mandatory context slot. No scheme or `BoundedModelUseStructure` is required because the direct predicate clauses determine the state. Torque capability can remain while a missing supply relation makes `DriveReady` false. An affirmative `DriveReady` assertion states the assignment's condition; use A.15.1 for any claim that pumping Work occurred.

#### A.2.5:6.3 - Socially Constituted Credential State

A clinician holds one assignment whose local kind is `ProcedureOperatorSystemRole`. Predicate `CredentialCurrentForProcedure-X` depends on an accepted credential decision, its validity interval, and absence of a suspending decision.

The accepted decision relation helps constitute the predicate because the credential ontology says so. A certificate publication may evidence that decision but does not substitute for it. The state occurrence still has the assignment and predicate as participants; evidence and publication remain neighboring relations.

#### A.2.5:6.4 - Two Approval Predicates

`ApprovalService-2` holds an assignment to `ApproverSystemRole`. `FulfilmentApprovalReady` concerns fulfilment-state change; `PaymentApprovalReady` concerns payment authorization. Their truth clauses and applicability differ, so they are different `SystemRoleAssignmentStatePredicate` values even if one interface displays both as `Ready`. Both can hold at once. If the service is assigned again after a break, test the predicate on that new occurrence. The earlier finding alone is insufficient (§§4.2–4.3).

If an independently selected model-use structure changes the meaning of one predicate's clauses, its edition belongs in that predicate's semantic basis. If it only selects which already identified predicate a view presents, it remains a receiving-use qualification. Return to [§4.8](https://fpf.tools/A.2.5:4.8).

#### A.2.5:6.5 - Approved Standard or Evidence Dataset Is a Different Relation

For an approved standard, use [the status-use relation](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a2442---status-use-relation-slots). For a dataset supporting a claim, use [the evidence-use relation](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a2441---evidence-use-relation-slots).

