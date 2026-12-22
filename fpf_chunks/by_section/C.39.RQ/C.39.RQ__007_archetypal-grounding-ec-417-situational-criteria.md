---
chunk_kind: "child"
pattern_id: "C.39.RQ"
pattern_title: "Derive Criteria for a Method in Use"
section_id: "C.39.RQ:5"
section_title: "Archetypal Grounding — EC-417 Situational Criteria"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.RQ/C.39.RQ__007_archetypal-grounding-ec-417-situational-criteria.md"
commit_sha: "50938fb9bf4983689185df854daf4c2a14510a82"
heading_path:
  - "C.39.RQ — Derive Criteria for a Method in Use"
  - "C.39.RQ:5 — Archetypal Grounding — EC-417 Situational Criteria"
line_start: 92888
line_end: 92953
dependencies:
  - "A.3.1"
  - "C.11"
  - "C.11.DUA"
  - "C.32.MWA.PP"
  - "C.39.MF"
keywords:
---

### C.39.RQ:5 - Archetypal Grounding — EC-417 Situational Criteria

**Deriving a criterion without prescribing a design.** In project EC-417 the team plans to release revised controller firmware together with a revised wiring harness from a supplier. To decide whether the change can be released, a reviewer needs to know which configuration was verified. The project’s release rules call for traceable links from each affected safety clause to the implementation and verification results, and reserve the release decision for a named human decision maker. Some changes have signed supplier evidence before integration. For others only a versioned provisional file is available then. The supplier agreement excludes confidential geometry from the AI service, which may suggest trace links. The release calendar is fixed.

To derive criteria for a new release, work back from the decision that someone can actually take. What must already be true to authorize release? Which of those conditions must hold earlier, when the team can still choose how to integrate? Here signed evidence is due at safety closure. That establishes a release criterion. It leaves the choice of when to integrate open unless an earlier condition rules out an alternative. Look for dates, allocations and authority in the project plan, dependencies among the contributions in the process account, and the editions actually available for this change in the case record.

The safety reviewer checks whether the verification results cover the configuration proposed for release. If integration starts from a provisional file, determine what changed before supplier approval and which verification results still apply. Recheck the affected conclusions. Waiting for the signed file can avoid this reconciliation. The trace clause fixes which links the reviewer needs in either case. Consult the schedule and any other applicable rules to settle timing and format. The reviewer needs signed supplier evidence to close the safety review.

The alternative labels refer to [the timing and capacity comparison in C.32.MWA.PP §5.3](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwapp53---possible-future-alternatives-a-b-and-b2). In A, the team waits for signed supplier evidence before integrating the software. In B2, it integrates from a versioned provisional edition and reconciles it with signed evidence before safety closure. Most preparation of the changes between those editions goes to the supplier-configuration role. Compare the safety engineer’s remaining work, including further verification or rework, with the time available on the peak day. In B2, if signed evidence is missing at `D-8`, the release decision maker withholds release and the team starts recovery R (FPF.Reference §16.9.8). The evidence may still arrive in time to complete the checks by `D0`. If closure remains open at `D0`, the decision maker withholds release and moves it to the next slot. Any recovery R ends then. AI support for the trial ends at `D0` regardless of the decision.

The case admits three human Systems and keeps their decision Work, assignments, permissions, authority, and results explicit:

| Admitted human System | Performed decision Work and result | Covering Work assignment | Independently obtaining permission or decision-authority relation |
| --- | --- | --- | --- |
| `TraceReviewer-17` | named `W-TraceAcceptReject-17` occurrences issue one accept/reject result for each AI trace suggestion used by the release branch | `ASG-TraceReview-17` covers that Work for EC-417 from `D-21` through `D0` | `PERM-TraceAcceptReject-17` permits subject `TraceReviewer-17` to accept or reject EC-417 AI trace suggestions in that window, on the basis of `TraceReviewCharter-17`; reliance requires a current matching entry in `DecisionRightsRegister-17` and the linked human-decision record |
| `SafetyReviewer-17` | `W-SafetyEvidenceDecision-17` issues accept/reject of the evidence conditions for B2 entry, safety closure, or recovery | `ASG-SafetyReview-17` covers that Work from `D-21` through the next authorized slot | `AUTH-SafetyEvidence-17` is the decision-authority relation for subject `SafetyReviewer-17`, that evidence-decision scope, and that window, on the basis of `SafetyDecisionCharter-17`; reliance requires a current matching `DecisionRightsRegister-17` entry and linked safety-decision record |
| `ReleaseDecider-17` | `W-ReleaseDecision-17` issues the branch-entry and release, withhold, or next-slot decision results | `ASG-ReleaseDecision-17` covers that Work from the `D-21` checkpoint through the next authorized slot | `AUTH-ReleaseDecision-17` is the decision-authority relation for subject `ReleaseDecider-17`, selection of `A` or authorization of at most three `B2` trials and the named release disposition, and that window, on the basis of `ReleaseDecisionCharter-17`; reliance requires a current matching `DecisionRightsRegister-17` entry and linked release-decision record |

Assignments, permission relations, and authority relations each need their basis. Each asserted Work occurrence has an A.13 assignment basis and independent A.15.1 admission; its occurrence and decision result need evidence beyond an assignment, permission or authority relation.

F.6 tests precise assignment-bound attribution when that claim is needed; a failed attribution alone leaves independently admitted Work intact. If the same finding invalidates a premise used by A.13 or A.15.1 admission, recheck that premise and its dependent conclusions.

Responsibility, access, capability, assignment, permission, authority, performed Work, and decision result therefore remain separately testable. The AI provider is a separate System and is holder or subject of none of these assignments or relations.

| Criterion | Subject of the criterion and decision it affects | Condition, variation and bound | Evidence needed and stop |
| --- | --- | --- | --- |
| `SC-TRACE-01` | Correspondence between the safety clauses, implementation and verification for EC-417 | Each affected safety clause links to one or more current implementation revisions and their verification results. The reviewer can establish which results apply to the configuration proposed for release. The format may vary. | Inspect the versioned links and the basis for carrying a result across revisions. A missing link or unresolved change stops closure for the affected configuration. |
| `SC-CONF-01` | supplier-geometry information and AI-provider access relation | confidential supplier geometry stays outside the AI provider; using no AI is allowable | access configuration and handling record; any provider exposure is `failed` and stops the B2 trial |
| `SC-ASSIGN-01` | the three admitted human Systems, their decision Work, and `ASG-TraceReview-17`, `ASG-SafetyReview-17`, and `ASG-ReleaseDecision-17` | every performed decision-Work occurrence has a named System that matches the holder, Work scope, and window of its covering assignment | assignment and Work records; a missing assignment, holder mismatch, uncovered Work, or out-of-window occurrence is `failed`; retain independently grounded occurrence facts and apply the premise-recheck rule above if the finding defeats an A.13 or A.15.1 admission premise |
| `SC-AUTH-01` | `PERM-TraceAcceptReject-17`, `AUTH-SafetyEvidence-17`, `AUTH-ReleaseDecision-17`, and the governed decision results | each AI trace suggestion used by the release branch receives `TraceReviewer-17` accept/reject within the permission scope; safety and release decisions remain within their named subjects, scopes, windows, and bases; the AI provider has no release authority | current matching `DecisionRightsRegister-17` entries plus linked human, safety, and release decision records; missing permission or authority, an unnamed result, an out-of-scope decision, or authority delegated to the AI provider is `failed` |
| `SC-EVID-01` | provisional and signed hardware-evidence inputs, their relation, and the safety-closure guard | provisional evidence may be used before closure only with edition and uncertainty; signed evidence supersedes it for safety-closure reliance, while the provisional edition, uncertainty, earlier Work use, and relation to the later signed evidence remain traceable | version/uncertainty fields, earlier-use record, signed supplier evidence, and inspectable provisional-to-signed relation; missing signed evidence at closure stops release |
| `SC-REV-01` | integration Work and the implementation state | for early integration the project plan reserves the option to roll back within one hour until `D-1`; the project may choose a signed-first or provisional-first branch before entry | replayable rollback demonstration for the current toolchain; inability to restore within one hour is `failed` for an early-integration route |
| `SC-CAP-01` | hardware-verification and safety-evidence capabilities of the named performers | hardware verification and safety evidence judgment require current capability for the named controller, rig, and safety scope; capability grants neither assignment, permission, nor release authority | current capability evidence for each named performer; the separate assignment, permission, and decision-authority conditions must also hold, and missing capability stops the contribution that needs it |
| `SC-TECH-01` | PLM/CI support, pinout schema, test-rig access, and their relations to Work | the evidence version used by integration remains recoverable; required verification has a named rig/access route; equivalent tools are allowed when they preserve the same result and evidence conditions | configuration, schema-edition, and access records; an unidentified material edition leaves its dependent conclusion open. A route known to be unavailable rules out that route. Check whether another permitted route supplies the required verification |
| `SC-BURDEN-01` | safety-engineer allocation on the peak safety day | the approved allocation limits the safety engineer’s work to `0.40` of an eight-hour day (`3.20 h`); burden shifted to another performer remains visible rather than disappearing | allocation and time estimate for the selected day; demand above `0.40` is `failed` for the proposed structure, not proof that any one Method is unfit |
| `SC-BOARD-01` | each joint-board Work occurrence | under the agreed timetable each board lasts at most 45 minutes; one or two boards are allowable when the evidence and burden criteria remain satisfied | planned duration, with an actual-duration record for a performed board; a proposed or performed board above 45 minutes fails the coordination-burden criterion |
| `SC-STOP-01` | `W-ReleaseDecision-17`, its covering assignment, `AUTH-ReleaseDecision-17`, and the receiving result | no release occurs without signed evidence, required verification, a covering assignment, and the release-decision authority relation; a later authorised slot is possible | release record citing evidence, assignment, authority relation, and decision result; if a condition is missing, do not release. In B2, unresolved closure at `D0` requires the authorised decision maker to withhold release and move it to the next slot. If that authority is missing, apply any standing decision within its terms and refer any further choice to someone authorized to make it |

The criteria leave serious alternatives open. A signed-first alternative may wait for supplier evidence; a provisional-first alternative may integrate earlier and reconcile later; preparation may sit with the safety engineer or with the supplier-configuration role. C.39.RQ does not choose among them.

A later individual qualification may apply contribution, capability, access, and evidence criteria to each identified Method or candidate account.

A later architecture comparison must inspect combined peak demand, timing, covering assignments, permission and decision-authority relations, provider access, and burden transfer. Passing one row or staying below `0.40` does not establish fit of the whole proposed structure.

Try to defeat the proposed criteria. Integration and verification might each have a signed record and refer to different configurations. That is why `SC-TRACE-01` asks which results apply to the configuration proposed for release. It allows the reviewer to carry over a result when a change leaves its grounds intact.

In B2, a breach of an applicable confidentiality, assignment, permission or authority condition stops the trial immediately. Missing signed evidence stops release. Capability and verification gaps stop the contributions that require them. Rollback beyond one hour excludes early integration. Excess peak demand or board duration excludes the proposed arrangement.

Preserve independently supported alternatives. Reopen when the change class, supplier information boundary, evidence timing, toolchain, performer assignment, release authority, capacity window, or receiving-result acceptance rule changes.

#### C.39.RQ:5.1 - Retain Approval and Question a Duplicate Trace Record

Consider two disputed conditions in the same release situation. The supplier's signed approval establishes which pinout the supplier endorses. The provisional file alone leaves a material possibility of implementing an unendorsed connection. Even if the project could change its rule on signatures, the reviewer would still need to establish which pinout the supplier endorses. A cheaper procedure for recording trace links would supply no evidence of that decision. Retain signed approval for this release. Under the present rule, the release decision maker withholds release when the approval is missing.

In this variation, under both A and B2, the project team makes a second, manual copy of every trace link. `SC-TRACE-01` allows different formats. How many copies are needed? First ask what the reviewer would lose if the team stopped copying. What can the reviewer retrieve while inspecting a revised clause and later when tracing the release decision? Suppose the reviewer retains access to the authoritative record for both uses. It preserves the links and failed correspondences for each revision. Here copying adds no check, information or access. It takes time away from inspecting the revised safety clause.

If the team copied the links only out of habit, the reviewer could ask for the trace and leave the means open. Here the project’s trace-record rule expressly calls for a second copy. Keep supplying it while the rule applies. Recommend dropping the copying provision while preserving the trace and review. The rule on approval would still apply.

**What would change that recommendation?** Suppose the person making the copy also compares each clause with the implementation and detects omissions that copying the existing links alone would miss. Test whether the comparison can still be made and acted on in time without copying. If so, retain the check when proposing to drop the copy.

Return to the case where nobody uses copying as a check. Change only the reviewer's access to the original. Suppose that access ends before the later review and the second copy will then be the only source of the links. Before proposing to dispense with it, find another way for the reviewer to recover the links in time. Check separately that the reviewer can still establish which verification results apply to the release (`SC-TRACE-01`).

In the recommendation, name the rule and identify who can amend it. The release decider can change the rule only if the decider also holds that authority.

If the change cannot take effect in time, the team needs a way to comply within the available time or a later release slot. The recommendation can stand. Choose a further investigation only if what it could reveal would change the judgement enough to justify its full cost.

