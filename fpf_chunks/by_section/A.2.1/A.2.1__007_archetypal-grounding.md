---
chunk_kind: "child"
pattern_id: "A.2.1"
pattern_title: "U.SystemRoleAssignment - Contextual System-Role Assignment"
section_id: "A.2.1:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.1/A.2.1__007_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.2.1 — U.SystemRoleAssignment - Contextual System-Role Assignment"
  - "A.2.1:5 — Archetypal Grounding"
line_start: 6295
line_end: 6382
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.2"
  - "A.2.2"
  - "A.2.5"
  - "A.2.7"
  - "A.3"
  - "A.6.5"
  - "A.6.REL"
  - "C.2.1"
  - "F.6"
keywords:
  - "assignment predicate"
  - "direct assignment species"
  - "holder System"
  - "identity"
  - "maximal interval"
  - "performedUnderAssignment"
  - "system-role kind"
---

### A.2.1:5 - Archetypal Grounding

#### A.2.1:5.1 - Robot Assigned for One Inspection Shift

For this shift, selection by the duty controller assigns a robot to supply the inspection function while the selection is in force. The controller selected `Robot-7` for the whole shift and left that selection in force. With the simple species in [§4.1](https://fpf.tools/A.2.1:4.1) the supervisor can say (§4.6)

```text
During Shift-17, Robot-7 is assigned as inspector under
MaintenanceInspectionAssignment.
```

To cite this occurrence later, give the declaration and the description separately.

```text
MaintenanceInspectionAssignment <: U.SystemRoleAssignment
  HolderSystemSlot: U.System, U.EntityRef
  AssignedSystemRoleKindSlot: MaintenanceSystemRoleKindDomain, ByValue

InspectionAssignment-17 : MaintenanceInspectionAssignment
  HolderSystemSlot: Robot-7
  AssignedSystemRoleKindSlot: InspectorSystemRole
  assignmentInterval: [2026-07-13T09:00, 2026-07-13T17:00]
```

The two fields designate the species participants. The interval is assertion content about the occurrence extent. `MaintenanceSystemRoleVocabulary-2026`, its effective scheme, and the relevant `KindSignature` can be cited to interpret the claim without becoming participants. Sensor capability, assignment state, inspection Method, and any performed inspection Work remain separate. By the same reasoning, `RoboticsAssignment-1` alone establishes neither `RoboticsEngineerSystemRole` nor `EngineerSystemRole` membership ([§4.5](https://fpf.tools/A.2.1:4.5)). Check the classification rule separately.

#### A.2.1:5.2 - Repeated Assignment Episodes

Suppose the controller’s selection of Robot-7 expires at the end of the shift. Next day the controller selects the same robot for the same role under the same rule. No assignment was in force overnight, so this is a second `U.SystemRoleAssignment` occurrence. Reusing one staffing-row identifier cannot collapse the episodes. Now suppose the log is missing overnight. A binding end to the first appointment and a new appointment next day still establish two episodes. Without evidence of either interruption or continuation, the two entries alone leave their number open ([§4.3](https://fpf.tools/A.2.1:4.3)).

#### A.2.1:5.3 - Motor Assigned as Drive

For a current equipment assignment, declare the species and identify its occurrence: `Motor-M1` is the holder and `DriveMotorSystemRole` is the assigned-kind value. `PumpAssembly-A` remains the actual assembly System and Work locus rather than a generic context participant. If installation in that exact assembly distinguishes assignment identity, the domain species must declare a real installation-locus participant and predicate, and the occurrence must supply its actual value.

The separate claim “Motor-M1 drives PumpAssembly-A during PumpRun-17” is not established by assignment. Until a domain predicate supplies its participants, applicability, and identity, return `missing-governor` for the motor-drive-functioning relation. Torque capability, installation Work, pumping Work, and the assignment remain usable independently.

#### A.2.1:5.4 - DDD Model-Use Structure Changes a Receiving Interpretation

Orders uses `ApproverSystemRole` for accepting an order. Fulfilment uses that label for releasing a shipment. Suppose `ApprovalService-2` holds `ShipmentApproval-8` under the `ShipmentReleaseAssignment` species. This can settle who is assigned to release the shipment. It leaves open who was assigned to accept the order or who did either job. If the question turns on the model and translation in use along the route from Orders to Fulfilment, cite the independently established `Orders-Fulfilment-ModelUseStructure` with the occurrence in the receiving claim ([§4.9](https://fpf.tools/A.2.1:4.9)).

The structure qualifies this interpretation. An assignment species that depends on it must declare that participant and state the stronger predicate and identity law.

#### A.2.1:5.5 - Two Review Commissions

**What identifies a journal appointment?** If selection of the holder for the review contribution fully determines the assignment, the two participants in §4.1 suffice.

```text
JournalReviewAssignmentRelation <: U.SystemRoleAssignment

RelationSignature:
  HolderSystemSlot: U.System, U.EntityRef
  AssignedSystemRoleKindSlot: JournalReviewSystemRoleKindDomain, ByValue

predicate:
  the admitted holder is selected to supply the contribution denoted by
  the assigned system-role kind under JournalReview assignment conditions

applicability:
  JournalReview-2026 assignment episodes
```

`JournalReviewSystemRoleKindDomain` is the local C.3 domain defined by A.2. Check the contribution too. A circulation role can have a stable membership rule and still fail the journal’s requirement for a review function.

**What if one appointment can end while another continues?** Here the domain admits `ProjectReviewCommission` and appoints reviewers by commission ([§4.2](https://fpf.tools/A.2.1:4.2)).

```text
ProjectReviewAppointmentAssignment <: U.SystemRoleAssignment

RelationSignature:
  HolderSystemSlot: U.System, U.EntityRef
  AssignedSystemRoleKindSlot: ProjectReviewSystemRoleKindDomain, ByValue
  ReviewCommissionSlot: ProjectReviewCommission, U.EntityRef

predicate:
  the holder is appointed under the identified commission to supply the
  contribution denoted by the assigned system-role kind
```

Alice is independently admitted as `U.System`. `Commission-A` and `Commission-B` satisfy the admitted `ProjectReviewCommission` kind. Two overlapping `ProjectReviewAppointmentAssignment` occurrences have the same holder and `ReviewerSystemRole` but different commission participants. The same predicate holds for the two commissions. We have two assignments. The shorter statement about the reviewer adds no third occurrence (§4.4).

Suppose each commission requires a separate review. Start with both requests, even if only one reply arrived. Follow the work that answered each request (F.6 §7.2). In this example the two histories establish `ReviewWork-A` under `ReviewAssignment-A` and `ReviewWork-B` under `ReviewAssignment-B`. “Alice is the reviewer” can remain a recognition sentence. The shared name neither merges the appointments nor tells you which review fulfilled each request. If Alice instead sends the same report twice, the second delivery supplies no second review. A request for the earlier finding alone can be met by supplying it without reviewing again ([§4.8](https://fpf.tools/A.2.1:4.8)).

#### A.2.1:5.6 - Reviewer and Review Report

In a separate example, a commission appoints `ReviewService-4` to review a submission. Suppose the service carried out the review. Establish its A.13 performer basis, including its appointment throughout the review. Use the performance history to admit `ServiceReview-4` under A.15.1. The service undertook and returned this review in fulfilment of that commission. Those facts support attribution through the same assignment under F.6. If only the delivery of an earlier report were known, the new review would still be in question.

`ServiceReport-4` is a separately identified `U.Episteme`. When the Work first constitutes that episteme and the inception claim matters, A.15.PROD recovers one local entity-inception claim from the exact Work, change, and identity bases. The report can later participate in an evidence relation.

