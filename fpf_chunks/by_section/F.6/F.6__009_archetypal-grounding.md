---
chunk_kind: "child"
pattern_id: "F.6"
pattern_title: "SystemRoleAssignment and Performed-Work Attribution Check"
section_id: "F.6:7"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/F.6/F.6__009_archetypal-grounding.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "F.6 — SystemRoleAssignment and Performed-Work Attribution Check"
  - "F.6:7 — Archetypal Grounding"
line_start: 146854
line_end: 146910
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.13"
  - "A.15"
  - "A.15.1"
  - "A.15.4"
  - "A.2"
  - "A.2.1"
  - "A.2.2"
  - "A.2.5"
  - "A.3"
  - "A.6.9"
  - "A.6.REL"
  - "C.3.3"
  - "E.10.ROLE"
  - "E.17"
  - "F.18"
  - "F.4"
  - "F.5"
  - "F.9"
keywords:
  - "already admitted U.Work"
  - "complete post-admission A.13/A.15.1/F.6 basis"
  - "conditional profile"
  - "deprecated performedBy compatibility only"
  - "direct case fact"
  - "exact Work-assignment relation"
  - "holder equality"
  - "performedUnderAssignment"
  - "same obtaining A.13 assignment"
  - "separate evidence"
  - "temporal coverage"
---

### F.6:7 - Archetypal Grounding

#### F.6:7.1 - Robot Inspection

Use the inspection to distinguish who acted from the assignment under which that particular work was performed. Matching the robot and the shift locates candidate assignments. Suppose the record establishes a particular occurrence of Work under A.15.1, `InspectionWork-17`, performed from 10:00 to 11:00 on 13 July 2026. Suppose Robot-7 qualifies under the plant’s goal-directed inspector role and holds the assignment below throughout the inspection (A.13). The dispatch for that assignment and the actual run history identify this inspection as the work Robot-7 undertook in response. In another case, the work instruction, a record of the inspection or other evidence may establish that connection.

`MaintenanceInspectionAssignment` is a declared species under `U.SystemRoleAssignment`. It declares a `HolderSystemSlot` for a `U.System` and an `AssignedSystemRoleKindSlot` for a kind from the plant’s maintenance system-role kinds. The assignment of Robot-7 below names `InspectorSystemRole`. Its rule applies within the Plant A maintenance scheme and says that the fixed holder is assigned under that kind to supply the inspection contribution; one occurrence is the maximal uninterrupted interval for which that rule stays true for the same participants.

```text
InspectionAssignment-17 : MaintenanceInspectionAssignment
  HolderSystemSlot: Robot-7
  AssignedSystemRoleKindSlot: InspectorSystemRole
  predicateTrueInterval: [2026-07-13T09:00, 2026-07-13T17:00]

InspectionWork-17 was performed under InspectionAssignment-17.
```

The case basis directly links that Work to that assignment; the matching holder and interval only confirm necessary conditions. Robot-7 is the actor.

Separately, the inspection Work enacts `TurbineInspection@Maintenance-2026` as its Method. `InspectorSystemRole`, a sensor capability, algorithm-possession wording, the Method, and `TurbineInspectionProcedure-v3` do not perform the inspection. Use A.3.2 to decide whether that last episteme is a MethodDescription. Calibration state, Method adequacy, report quality, and acceptance remain separate.

#### F.6:7.2 - Two Review Commissions

`ProjectReviewAppointmentAssignment` is a declared species. It declares three participant positions: `HolderSystemSlot`, local assigned kind and `ReviewCommissionSlot`. `ReviewAssignment-A` and `ReviewAssignment-B` have Alice and `ReviewerSystemRole` in common but different commissions, and both cover the same interval.

Commission A’s request asks Alice to compare two pump alternatives; Commission B's request asks her to review a budget. The available correspondence identifies Alice's undertaking of A's request, and the execution and return facts show her comparison of those alternatives answering that same request. Following the required contribution through those facts establishes the link from `ReviewWork-A` to assignment A. The budget review has its own history and pairing; the shared holder and interval establish neither crossed pairing.

If the available facts say only that Alice performed review Work while both appointments covered the interval, the attribution remains unresolved. This also holds when both requests ask the same question and we cannot tell which Alice undertook in this review. Both links can hold if she undertook and performed the review under both appointments. A later decision by B to reuse A’s result can satisfy B’s request without establishing the second link. The readable projection “Alice is reviewer” selects neither assignment.

#### F.6:7.3 - Reviewer and Review Report

`CommissionReviewAssignment` is a declared species. It declares three participant positions: holder, local reviewer kind, and commission. Its rule applies to admitted review commissions and says that the fixed holder is appointed under the identified commission to supply the review contribution; one occurrence is the maximal uninterrupted interval for which that rule stays true. `ReviewAssignment-82` is its occurrence for Alice and `Commission-82`, and it covers `ReviewWork-82`. The case identifies this as the assignment under which Alice performed that Work.

`ReviewReport-82` is a separate `U.Episteme`; it may state the attribution, and evidence may support reliance on that statement, but neither creates the Work–assignment fact. Use A.15.PROD only for a current report-inception claim. The report is neither the performer nor the attribution.

#### F.6:7.4 - Standard Used during Safety Work

A safety MethodDescription cites a standard, and source prose says that the standard has a “normative role”. Do not create an assignment for the standard. The standard remains an episteme in the external-rule, source-use, specification-use, or evidence relation selected by the claim.

A safety engineer or tool System can separately hold a covering safety-analysis assignment and perform dated safety Work. Attribution names the assignment occurrence and the case fact linking it to the Work; it does not use the standard as performer.

#### F.6:7.5 - Access Label and Approval Work

An access directory says Alice has `DB-Admin`. That entry describes an access or policy relation under its own scheme; the entry alone does not establish an `ApproverSystemRole` assignment.

`ApprovalCommissionAssignment` is a declared species. It declares three participant positions: holder, local approver kind, and `ApprovalScopeSlot`. Its rule applies to admitted release scopes and says that the fixed holder is commissioned to supply approval within the identified scope; one occurrence is the maximal uninterrupted interval for which that rule stays true. `ApprovalAssignment-481` is its occurrence for Alice and the current release scope. If A.15.1 admits `ApprovalWork-481`, Alice meets the A.13 conditions for this action through `ApprovalAssignment-481`, the assignment covers the Work and the case identifies it as the assignment under which Alice performed that Work, the attribution is grounded. The directory entry may support a separate authorization claim but cannot substitute for the assignment or its link to the Work.

#### F.6:7.6 - Distributed Performers and Child Work

For `JointReviewWork-9`, A.13 establishes the actual contributions of `ReviewTeam-9` and `Alice` through `TeamReviewAssignment-9` and `MemberReviewAssignment-A9` respectively. A.15.1 independently admits the joint Work. Both assignments here cover the entire joint review. The team undertook to form the joint judgement. Alice undertook to check findings in that review. The team's comparison uses her submitted check to reach its judgement. These facts link both contributions to the joint Work under their respective assignments. If her assignment covers only her check, test that child attribution separately. The team’s use of her result does not extend her appointment.

If `AliceFindingCheckWork-9` is separately admitted as child Work after its own A.13/A.15.1 basis passes, the child attribution uses its own covering assignment and F.6 link. To explain how the joint review reached its judgement, follow the finding into the team’s comparison and decision. If Alice instead sent the same finding to a different commission, the attribution to her assignment could still be sound. Evidence of what the team used distinguishes those histories. A request only for the name of the reviewer on the finding can finish with Alice.

#### F.6:7.7 - Passive Test Article

`TestArticle-7`, admitted as a `U.System`, holds `TestSubjectAssignment-7` throughout `ValidationWork-7`. `ValidationRig-2`, also admitted as a `U.System`, actually performs the Work under its own `ValidationPerformerAssignment-7`; only that Work-attribution link is established. The test article's assignment and presence during the interval do not make it a performer. If the project needs to say that the article participated passively in the validation, use the domain rule that defines that participation; while no such rule is current, return the A.6.RCD `missing-governor` result rather than treating the assignment as participation.

