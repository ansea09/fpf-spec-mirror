---
chunk_kind: "child"
pattern_id: "E.10"
pattern_title: "Unified Lexical Rules for FPF"
section_id: "E.10:12"
section_title: "Archetypal grounding — Which claims can the wording carry? (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/E.10/E.10__014_archetypal-grounding-which-claims-can-the-wording-carry-informative.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.10 — Unified Lexical Rules for FPF"
  - "E.10:12 — Archetypal grounding — Which claims can the wording carry? (informative)"
line_start: 126804
line_end: 126847
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.2"
  - "A.15.PROD"
  - "A.19.SPR"
  - "A.2"
  - "A.2.1"
  - "A.2.8"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.3.2"
  - "A.6.0"
  - "A.6.5"
  - "A.6.6"
  - "A.6.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.7"
  - "B.1"
  - "B.3"
  - "C.2.1"
  - "C.2.P"
  - "C.29"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.D1"
  - "E.10.DEV"
  - "E.10.LRN"
  - "E.10.MOVE"
  - "E.10.ROLE"
  - "E.17"
  - "E.24"
  - "E.24.CD"
  - "E.24.PUB"
  - "E.5"
  - "F.17"
  - "F.18"
  - "F.19"
  - "F.5"
  - "F.6"
  - "F.9"
  - "U.SystemRoleAssignment"
keywords:
---

### E.10:12 - Archetypal grounding — Which claims can the wording carry? *(informative)*

Read each source sentence with the material available for that job. Before looking at the repair, work out what the evidence would let you say about the planned action, the ability to act or what happened. Keep the claims you can support even if a further conclusion remains open. Add Work, attribution, publication or naming details where the receiving use needs them.

#### E.10:12.1 - Healthcare (operating-room planning and work)

**Source sentence:** “The surgical **process** is scheduled at 08:00; the SOP approves the incision and the **service** documents recovery.” For this constructed case, the planning material identifies Patient_221, IncisionMethod, the 08:00 PlanItem and its reservations; `SOP_OR_v4` states the readiness constraint, and the applicable policy makes the gate result under the named profile and required checks a condition of permission. An approval record identifies ApprovalSpeechActWork-221 performed by QAApprovalSystem, and the service means the ward team. The ward instruction tells that team to document this patient’s recovery in `RecoveryRecord_221`.

**Repair for this reading.** “`OR_Case_221_WorkPlan` schedules `Incision_221` for 08:00 using `IncisionMethod`. `SOP_OR_v4` states the readiness constraint. The approval record identifies `QAApprovalSystem` as the performer of `ApprovalSpeechActWork-221`. Permission to proceed depends on the `GateDecisionResult` under the applicable A.21 profile and required checks. The ward instruction assigns the ward team the task of documenting `Patient_221`’s recovery in `RecoveryRecord_221`.” To say whether the team has done so, check the entry and its provenance.

**Formal plan membership.** `OR_Case_221_WorkPlan` is used as `U.WorkPlan` only after A.15.2 membership is established: its already identified present EntityOfConcern is `Patient_221`, its horizon is the bounded surgical-planning interval, and its `PlanItem`, `Incision_221`, substantively coordinates the intended surgeon classification and assignment conditions, operating-room resource reservation, planned start of 08:00, the `U.Method` `IncisionMethod`, and the incision-readiness target.

The WorkPlan cites `IncisionMethodDescription`, a separately identified claim-bearing episteme. That episteme is `U.MethodDescription` only because the method is its EntityOfConcern and its claims substantively describe how the method is carried out.

Any edition identity needed by the plan is selected through a separate `U.EpistemeRef` whose subject pattern supplies its rule; carrier version remains separate.

**Actual approval Work.** For `ApprovalSpeechActWork-221`, recover `QAApprovalSystem` as the actual performer through A.13 and let A.15.1 independently admit the dated Work. Add F.6 only when this account or its receiving use expressly consumes precise assignment-bound attribution through the same obtaining A.13 assignment; F.6 identifies neither assignment nor performer. A missing or failed attribution alone leaves independently admitted Work intact; recheck any A.13 or A.15.1 premise invalidated by the same finding under A.15.1:4.1. Add `ApproverSystemRole` only when that classification matters.

**Separate source claims.** If the source also specifies a monitoring promise or an access method, recover those additional claims separately: `PostOpMonitoringPromiseContent` states the promised monitoring and its vitals acceptance envelope. `WardAccessMethod : U.Method` names the exact access method; `WardProtocol` is `U.MethodDescription` only if it is a separately identified claim-bearing episteme about that method and passes A.3.2, while its publication form and carrier remain separate. These are additional claims, not replacements for recording recovery.

#### E.10:12.2 - Does a capability assessment settle acceptance of the work? (Manufacturing)

**Source sentence:** “The welding **function** provides air-tight seams; the **process** costs 3 min.” In this constructed case, the available capability assessment identifies Robot_SN789 and the operating range E for which it was qualified to run Weld_MIG_v3, with the corresponding measures M. The run observations identify this robot performing WeldWork-SN789-4711, its three-minute duration and the affected joint.

**Repair:** “`Robot_SN789` can perform `Weld_MIG_v3` within operating range E at the levels reported for measures M. The run `WeldWork-SN789-4711` lasts three minutes and changes the workpiece joint. The run observation establishes the duration. To accept this seam as air-tight, obtain an applicable test result or other grounds allowed by its acceptance terms. Carry out a fresh or specified operator’s test when those terms require it.”

For one run, recover `Robot_SN789` as the actual performer through A.13 and let A.15.1 independently admit `WeldWork-SN789-4711` from its performer, time, Method, and containing-System facts. Add F.6 only when this account or its receiving use expressly consumes precise assignment-bound attribution through the same obtaining A.13 assignment; F.6 identifies neither assignment nor performer. A missing or failed attribution alone leaves independently admitted Work intact; recheck any A.13 or A.15.1 premise invalidated by the same finding under A.15.1:4.1. Add `WelderSystemRole` only when that classification matters.

Each bounded change of the workpiece joint is identified under A.3.4 before stating a work-to-change fact. If the Work first constitutes a distinct seam entity, `A.15.PROD` supplies its identity specification and inception boundary. Measurement-result epistemes remain separate evidence for acceptance and duration claims.

Treat source string `WeldingCellContext` as a quoted recovery cue. If it changes the claim, recover the exact source edition, plant practice, effective scheme, scope, or working situation that it denotes. When an assignment is being recovered, identify its participant meanings and values from its declared A.2.1 species and recover its uninterrupted obtaining interval.

#### E.10:12.3 - Which events can the records establish? (Cloud and SRE)

**Source sentence:** “The storage **service** wrote logs and the deployment **process** failed after 2 min.” In this constructed case, the event records identify sCGSpecCIBot's deployment attempt and LogWriterSystem's logging occurrence, including the deployment's failure after 120 seconds.

**Repair:** “`sCGSpecCIBot` performed `DeployWork-r4711`, which failed after 120 seconds. `LogWriterSystem` performed `LogWritingWork-r4711`.”

Admit each Work occurrence through A.13 and A.15.1; add F.6 only for a current assignment-bound attribution. Treat `sCG-Spec_ci_bot#DeployerRole:CD_v7` as a source expression and recover `CD_v7` separately. Use `DeployerSystemRole` or `TransformerSystemRole` only when the classification changes the claim.

**Separate source claims.** If the source also specifies durability and availability targets as a storage promise, recover them in `ObjectStoragePromiseContent`. If it supplies an access-method description, identify that episteme and the method it describes. Use `S3_API_Spec_vX` only if the description qualifies under E.10.D2.

If the source supplies only an intended cycle time, preserve that intended bound rather than assert a measured run duration. If it does not identify a performer, approval basis or particular occurrence, retain the supported statement and leave that dependent claim unresolved.

