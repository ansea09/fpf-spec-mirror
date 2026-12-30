---
chunk_kind: "child"
pattern_id: "C.39.RQ"
pattern_title: "Derive Criteria for a Method in Use"
section_id: "C.39.RQ:5"
section_title: "Archetypal Grounding — EC-417 Situational Criteria"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.RQ/C.39.RQ__007_archetypal-grounding-ec-417-situational-criteria.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.39.RQ — Derive Criteria for a Method in Use"
  - "C.39.RQ:5 — Archetypal Grounding — EC-417 Situational Criteria"
line_start: 102105
line_end: 102196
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

Compare A and B2 in [the timing and capacity comparison in C.32.MWA.PP §5.3](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwapp53---possible-future-alternatives-a-b-and-b2). A waits for signed evidence before integration. B2 starts from a versioned provisional edition. B2 needs both a later comparison and a response to missing evidence. After early integration, missing signed evidence at the agreed `D-8` checkpoint requires withholding release and starting recovery R. Unfinished verification alone prevents release but does not trigger R. End R and AI support by `D0`. Apply `SC-STOP-01` below and FPF.Reference §16.9.8.

The project reserves these decisions for people. Before each decision check its covering assignment and the right, its basis and a matching current entry in `DecisionRightsRegister-17`. Link the subsequent decision record to its exercise. A new use of the same AI suggestion requires a new dated review, including in R.

| Admitted human System | Performed decision Work and result | Covering Work assignment | Independently obtaining permission or decision-authority relation |
| --- | --- | --- | --- |
| `TraceReviewer-17` | named `W-TraceAcceptReject-17` occurrences issue one accept/reject result for each use of an AI trace suggestion | `ASG-TraceReview-17` covers that Work for EC-417 from `D-21` through `D0` | `PERM-TraceAcceptReject-17` permits subject `TraceReviewer-17` to accept or reject EC-417 AI trace suggestions in that window, on the basis of `TraceReviewCharter-17` |
| `SafetyReviewer-17` | `W-SafetyEvidenceDecision-17` issues accept/reject of the evidence conditions for B2 entry, safety closure, or recovery | `ASG-SafetyReview-17` covers that Work from `D-21` through the next authorized slot | `AUTH-SafetyEvidence-17` is the decision-authority relation for subject `SafetyReviewer-17`, that evidence-decision scope, and that window, on the basis of `SafetyDecisionCharter-17` |
| `ReleaseDecider-17` | `W-ReleaseDecision-17` issues the branch-entry and release, withhold, or next-slot decision results | `ASG-ReleaseDecision-17` covers that Work from the `D-21` checkpoint through the next authorized slot | `AUTH-ReleaseDecision-17` is the decision-authority relation for subject `ReleaseDecider-17`, selection of `A` or authorization of at most three `B2` trials and the named release disposition, and that window, on the basis of `ReleaseDecisionCharter-17` |

Assignments, permission relations, and authority relations each need their basis. Each asserted Work occurrence has an A.13 assignment basis and independent A.15.1 admission; its occurrence and decision result need evidence beyond an assignment, permission or authority relation.

F.6 tests precise assignment-bound attribution when that claim is needed; a failed attribution alone leaves independently admitted Work intact. If the same finding invalidates a premise used by A.13 or A.15.1 admission, recheck that premise and its dependent conclusions.

Responsibility, access, capability, assignment, permission, authority, performed Work, and decision result therefore remain separately testable. An inaccessible decision log can leave authority unknown and hold up release. It does not establish an unauthorized decision. The AI provider holds none of these assignments or decision rights.

| Criterion | Subject of the criterion and decision it affects | Condition, variation and bound | Evidence needed and stop |
| --- | --- | --- | --- |
| `SC-TRACE-01` | Correspondence between the safety clauses, implementation and verification for EC-417 | Each affected safety clause links to one or more current implementation revisions and their verification results. The reviewer can establish which results apply to the configuration proposed for release. The format may vary. | Inspect the versioned links and the basis for carrying a result across revisions. A missing link or unresolved change stops closure for the affected configuration. |
| `SC-CONF-01` | supplier-geometry information and AI-provider access relation | confidential supplier geometry stays outside the AI provider; using no AI is allowable | access configuration and handling record; any provider exposure is `failed` and stops the B2 trial |
| `SC-ASSIGN-01` | the three admitted human Systems, their decision Work, and `ASG-TraceReview-17`, `ASG-SafetyReview-17`, and `ASG-ReleaseDecision-17` | every performed decision-Work occurrence has a named System that matches the holder, Work scope, and window of its covering assignment | assignment and Work records; a missing assignment, holder mismatch, uncovered Work, or out-of-window occurrence is `failed`; retain independently grounded occurrence facts and apply the premise-recheck rule above if the finding defeats an A.13 or A.15.1 admission premise |
| `SC-AUTH-01` | `PERM-TraceAcceptReject-17`, `AUTH-SafetyEvidence-17`, `AUTH-ReleaseDecision-17` | `TraceReviewer-17` accepts or rejects on each use. No decision rights pass to the AI provider. | Apply the register and evidence tests above. An established lack of rights, an out-of-scope decision, delegation of authority to the provider or an unnamed required result is `failed`. |
| `SC-EVID-01` | provisional and signed hardware-evidence inputs, their relation, and the safety-closure guard | provisional evidence may be used before closure only with edition and uncertainty; signed evidence supersedes it for safety-closure reliance, while the provisional edition, uncertainty, earlier Work use, and relation to the later signed evidence remain traceable | version/uncertainty fields, earlier-use record, signed supplier evidence, and inspectable provisional-to-signed relation; missing signed evidence at closure stops release |
| `SC-REV-01` | integration Work and the implementation state | for early integration the project plan reserves the option to roll back within one hour until `D-1`; the project may choose a signed-first or provisional-first branch before entry | replayable rollback demonstration for the current toolchain. For each covered configuration and occasion, establish when the hour starts and what counts as restored. Bound the elapsed time for a feasible rollback plan across the covered cases, including waits for access and other possible delays. The plan must use information available in time (§4). An upper bound above one hour alone is inconclusive. Check whether the plan can actually take more than an hour. If so, look for another permitted plan that guarantees restoration in time. Mark the early route `failed` when every permitted plan can miss the hour. If the evidence cannot settle feasibility, keep it `unknown` |
| `SC-CAP-01` | hardware-verification and safety-evidence capabilities of the named performers | hardware verification and safety evidence judgment require current capability for the named controller, rig, and safety scope; capability grants neither assignment, permission, nor release authority | current capability evidence for each named performer; the separate assignment, permission, and decision-authority conditions must also hold, and missing capability stops the contribution that needs it |
| `SC-TECH-01` | PLM/CI support, pinout schema, test-rig access, and their relations to Work | the evidence version used by integration remains recoverable; required verification has a named rig/access route; equivalent tools are allowed when they preserve the same result and evidence conditions | configuration, schema-edition, and access records; an unidentified material edition leaves its dependent conclusion open. A route known to be unavailable rules out that route. Check whether another permitted route supplies the required verification |
| `SC-BURDEN-01` | safety-engineer allocation on the peak safety day | the approved allocation limits the safety engineer’s work to `0.40` of an eight-hour day (`3.20 h`); burden shifted to another performer remains visible rather than disappearing | check every affected day, including work already done and remaining recovery work; demand above `0.40` is `failed` for the proposed structure, not proof that any one Method is unfit |
| `SC-BOARD-01` | each joint-board Work occurrence | under the agreed timetable each board lasts at most 45 minutes; one or two boards are allowable when the evidence and burden criteria remain satisfied | planned duration, with an actual-duration record for a performed board; over 45 minutes fails this criterion. After two boards, another requires an authorized change of timetable |
| `SC-STOP-01` | `W-ReleaseDecision-17`, its covering assignment, `AUTH-ReleaseDecision-17`, and the receiving result | no release occurs without signed evidence, required verification, a covering assignment, and the release-decision authority relation; a later authorised slot is possible | release record citing evidence, assignment, authority relation, and decision result; if a condition is missing, do not release. In B2, unresolved closure at `D0` requires the authorised decision maker to withhold release and move it to the next slot. If that authority is missing, apply any standing decision within its terms and refer any further choice to someone authorized to make it |

The criteria leave serious alternatives open. A signed-first alternative may wait for supplier evidence; a provisional-first alternative may integrate earlier and reconcile later; preparation may sit with the safety engineer or with the supplier-configuration role. C.39.RQ does not choose among them.

A later individual qualification may apply contribution, capability, access, and evidence criteria to each identified Method or candidate account.

A later architecture comparison must inspect combined peak demand, timing, covering assignments, permission and decision-authority relations, provider access, and burden transfer. Passing one row or staying below `0.40` does not establish fit of the whole proposed structure.

Try to defeat the proposed criteria. Integration and verification might each have a signed record and refer to different configurations. That is why `SC-TRACE-01` asks which results apply to the configuration proposed for release. It allows the reviewer to carry over a result when a change leaves its grounds intact.

In B2, a breach of an applicable confidentiality, assignment, permission or authority condition stops the trial immediately. Missing signed evidence stops release. Capability and verification gaps stop the contributions that require them. Before early integration, establish how the team can ensure rollback within one hour. Obtain the demonstration specified in `SC-REV-01`. Until then, keep the early route on hold even if restoration is technically possible. Keep the one-hour rollback available until `D-1`. Losing that ability in the covered period rules out continuing on that basis. For a later action that needs rollback, check availability then. Excess peak demand or board duration excludes the proposed arrangement.

Preserve independently supported alternatives. Reopen when the change class, supplier information boundary, evidence timing, toolchain, performer assignment, release authority, capacity window, or receiving-result acceptance rule changes.

#### C.39.RQ:5.1 - Retain Approval and Question a Duplicate Trace Record

Consider two disputed conditions in the same release situation. The supplier's signed approval establishes which pinout the supplier endorses. The provisional file alone leaves a material possibility of implementing an unendorsed connection. Even if the project could change its rule on signatures, the reviewer would still need to establish which pinout the supplier endorses. A cheaper procedure for recording trace links would supply no evidence of that decision. Retain signed approval for this release. Under the present rule, the release decision maker withholds release when the approval is missing.

In this variation, under both A and B2, the project team makes a second, manual copy of every trace link. `SC-TRACE-01` allows different formats. How many copies are needed? First ask what the reviewer would lose if the team stopped copying. What can the reviewer retrieve while inspecting a revised clause and later when tracing the release decision? Suppose the reviewer retains access to the authoritative record for both uses. It preserves the links and failed correspondences for each revision. Here copying adds no check, information or access. It takes time away from inspecting the revised safety clause.

If the team copied the links only out of habit, the reviewer could ask for the trace and leave the means open. Here the project’s trace-record rule expressly calls for a second copy. Keep supplying it while the rule applies. Recommend dropping the copying provision while preserving the trace and review. The rule on approval would still apply.

**What would change that recommendation?** Suppose the person making the copy also compares each clause with the implementation and detects omissions that copying the existing links alone would miss. Test whether the comparison can still be made and acted on in time without copying. If so, retain the check when proposing to drop the copy.

Return to the case where nobody uses copying as a check. Change only the reviewer's access to the original. Suppose that access ends before the later review and the second copy will then be the only source of the links. Before proposing to dispense with it, find another way for the reviewer to recover the links in time. Check separately that the reviewer can still establish which verification results apply to the release (`SC-TRACE-01`).

**Would either export do?** Suppose both exports copy every link. One names the configuration on each result. The other gives a key that identifies it uniquely in the relevant edition of the supplier’s index. While the reviewer has authorised access to that index and time to consult it, either can identify the configuration. Now let access to the index expire before the later review. The supplier can reuse a key in a later edition for a different configuration. Nothing else the reviewer has kept identifies which configuration the key denoted. Ask the reviewer whether identifying the configuration at the first review alone suffices. Here it must remain identifiable later. Require that ability (§4.1, step 3). The first export still provides it. The second could also qualify if the project can retain the corresponding entries and the reviewer can use them in time. The copy rule still applies.

**Let the supplier choose between two editions of the index.** The reviewer can now consult both, but the export gives just the key. The same key denotes different configurations in the two editions. Nothing else tells the reviewer which edition the supplier used. Retaining both tables and every row of the export still loses the distinction. If the supplier can choose the edition and the reviewer can independently choose a table, choosing the wrong table defeats the guarantee. Agreeing on one table would take away the supplier’s choice. If that choice must remain open, include the edition with the key and require the reviewer to consult the matching table. This works when the reviewer can follow that instruction in time. It requires changing any rule that gives the reviewer an independent choice of table (§4.1, step 3).

In the recommendation, name the rule and identify who can amend it. The release decider can change the rule only if the decider also holds that authority.

If the change cannot take effect in time, the team needs a way to comply within the available time or a later release slot. The recommendation can stand. Conduct any required investigation. Choose an additional one only if the findings could change the judgement or its required grounds enough to justify its full cost.

#### C.39.RQ:5.2 - Can two examiners check an assessment plan?

In a [Gherkin](https://cucumber.io/docs/gherkin/reference/) acceptance scenario, *Given* sets the context, *When* the event and *Then* the expected outcome. Who will read those words before acting? If the outcome names the omission a learner must notice, showing the scenario can give away part of the answer. To assess [checklist](https://fpf.tools/C.41:4.2) use, include the intended help.

Suppose the user will accept either of two assessment plans. One asks whether the learner notices an omission unaided and withholds the checklist until after the choice. The other asks whether the learner can use the checklist and supplies it before the choice. In each plan the stated aim, the timing in the instructions and the proposed conclusion must agree. Assume these are the only alternatives and all other conditions hold.

Read each of the three items alone. Every item in a mismatched plan could come from an acceptable one. Instead ask one examiner to compare the aim with the instructions and another to compare the instructions with the conclusion. If both see the **same definite timing**, agreement on both comparisons carries through all three. If each can see a different revision, one might approve instructions that withhold the checklist and the other a claim based on giving it early. Establish which instructions govern this trial. To judge what the learner actually did, recover [what they had seen before choosing](https://fpf.tools/A.3.1.WT:4.1.2).

When both examiners have the governing version, the timing determines the only acceptable aim and the only acceptable conclusion. That is why the overlapping checks then suffice under §4.1.1. The reasoning for choosing the timing is in [C.39.QR §5.4](https://fpf.tools/C.39.QR:5.4).

**Can the tutor carry out both plans?** If one tutor must be ready to carry out either plan, what tells the tutor when to show the checklist? In a trial the tutor sees the aim. At work the organiser might remove it from the invitation. If nothing else tells the tutor which plan to follow in time, showing the checklist early spoils one assessment and withholding it spoils the other. The organiser could send the timing instruction alone. That restores the lesson but leaves the tutor no need to derive the timing from the aim (§4.1.1).

**Can we choose the next check in time?** Suppose the aim and conclusion now agree by construction. The two plans use different delivery systems. For unaided recognition the platform must keep the checklist closed until the learner submits a first attempt. For assisted use the tutor must supply the checklist before the attempt. The two providers each run a rehearsal. The user requires evidence only for the plan selected. The examiner can inspect one of two independent records before deciding. The platform log settles whether access was withheld. The tutor’s register settles whether the checklist was supplied in time. Either provision can succeed or fail independently of the other and of which plan is selected.

If the examiner knows the aim before requesting a record, request the platform log for the first plan and the register for the second. With correct records available in time, this settles the delivery question in both cases. If the choice of record must be made before the aim is known, either choice can miss the relevant failure. Even knowing the aim later cannot recover the missing entry. What if one person sees the aim and another requests the record? Pass on which record to request before the choice closes (§4.1.1).

These records settle delivery during rehearsal. The learner could still have seen the checklist elsewhere. Showing it now to find out whether the learner recognises the omission can teach the very comparison at issue. What evidence of the first attempt is still available ([A.3.1.WT §4.1.2](https://fpf.tools/A.3.1.WT:4.1.2))?

#### C.39.RQ:5.3 - When is evidence of a missing condition useful?

**Choosing a reporting deadline.** A board needs a supplier's signature to close a case. An adviser can report today that it is missing. Securing it is a different assignment. Set the adviser’s deadline by when the board can still obtain the signature and act, if that is the intended use of the report.

