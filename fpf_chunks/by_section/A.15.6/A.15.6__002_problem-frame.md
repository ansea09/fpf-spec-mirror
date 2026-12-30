---
chunk_kind: "child"
pattern_id: "A.15.6"
pattern_title: "Recover What Project, Process, or Case Wording Refers To"
section_id: "A.15.6:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.6/A.15.6__002_problem-frame.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "A.15.6 — Recover What Project, Process, or Case Wording Refers To"
  - "A.15.6:1 — Problem frame"
line_start: 36167
line_end: 36204
dependencies:
  - "A.1"
  - "A.1.STM"
  - "A.12"
  - "A.13"
  - "A.15.1"
  - "A.15.2"
  - "A.15.PROD"
  - "A.2"
  - "A.2.1"
  - "A.22"
  - "A.3.1"
  - "A.3.4"
  - "A.6.1"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "C.11"
  - "C.18"
  - "C.2.1"
  - "E.17"
  - "E.18"
  - "E.18.NET"
  - "E.24.PUB"
  - "F.6"
keywords:
---

### A.15.6:1 - Problem frame

**Use this when.** Use this pattern when project, process, case, program, initiative, or situation wording is about Work and change, but the claim does not yet reveal whether it concerns one performed Work whole, a reusable way, a selected structure, or another named subject or claim being followed to a closure decision.

Use it also when a team cannot keep its problem-development, solution-development, and development-platform questions connected. This branch recovers the selected subjects without collapsing them into one project object. When a systemic account is needed, A.1.STM supplies its project system-of-interest and intended-use basis; the local subjects may still be Methods, epistemes, Work, capabilities or other results.


Use it also when **project system-of-interest** wording leaves unclear whether the claim concerns the system whose use organizes the undertaking or the current local subject, whether an actual `U.System` or only a future holder is intended, or whether designation is being inferred from a role label.

A claim of locality to one actual project requires a direct relation to its performed project Work, as section 4.5 states; an `@Project` name supplies only a label.

**First useful move.** If the project focus is unresolved, follow the work to those who use its result and to others it affects. What would each need to obtain, preserve or avoid? State who needs which effect and how the project result would be used. For each alternative, compare what those affected could gain or lose and when. Identify who can choose among them, whose preferences count and which limits a choice must respect. If the problem or options still need developing, follow §4.0a before choosing. To develop different ways of achieving the same result, try changing who supplies a necessary contribution and when (C.38 §4.1). Include any conflicting interests, evidence horizon or uncertainty that can change the choice or qualify its use. Compare candidate project subjects and materially different solution forms before designating a project system-of-interest or Method-of-interest.

Otherwise start with what someone needs to establish or decide. A request to describe how a team investigated a failure may call for the history even when nobody has to choose a response. Identify the subject: the Work that happened, the reusable way of doing, the organization of Method-side objects and relations, a TransformationFlowStructure, the referent being changed, or the System whose change or later use organizes the project.


For a process question, identify what the claim is about (§4.2). It may concern a reusable `U.Method`, a `U.Structure` selected under `A.22` or a `TransformationFlowStructure`. A question about particular performances or their measurement can stay with those subjects. Choose a representation if the question needs one.

In the system branch, distinguish the project's system-of-interest from the current subject of inquiry or local work, and an actual holder from a future description. Keep designation, the participants' working agreement, technical classification and assignment as separate claims.

**Is this a project, a process or a case?** Which claim must you establish or decision must you make? The same undertaking can raise all three.

- **Project:** for an intended upgrade to `PumpUnit-3` the WorkPlan may suffice (A.15.2). For an actual project, first establish composite Work (A.15.1). Check its temporary boundary, connection to an accepted intention, continuity, actual work parts and grounds for the other project claims (§4.1). Work alone establishes no change to the pump.
- **Process:** several inspections use `BearingInspectionMethod-4`. Use A.3.1 for that reusable `U.Method` and stop when the way-of-doing question is answered. To explain how that Method fits with a repair Method and what the arrangement allows, use A.22. Use E.18 for a question about transformation flow. One inspection Work enacts the Method.
- **Case:** a failed pressure test opens a closure question about `PumpUnit-3` or about one readiness or acceptance claim. Use A.15.5 when the question is whether an intended performance in a `U.WorkPlan` or PlanItem can enter under its work-entry conditions. For equipment condition, product readiness or acceptance, use the predicate that defines that claim. Stop when the closure answer and its basis are known. Separate any later release or pumping use from evidence required for closure.

**What goes wrong if missed.** A plan is counted as performed work, a temporary organization is identified with its project, one work occurrence is mistaken for a repeatable process, or a case record replaces the named subject or claim whose bounded closure is being managed. Parallel `@Project`, `@Process`, and `@Case` names then create apparent kinds without identity rules.

**What this buys.** Project Work receives one occurrence identity under A.15.1. Process improvement can select one reusable `U.Method`, one A.22 `U.Structure`, or one `TransformationFlowStructure` without collapsing them. Case Work stays oriented to the subject its claims concern.

Plans, organizations, Transformations, descriptions, publications, results, and evidence can then be related through the claims the decision needs. A responsibility assertion needs its own predicate and participants. Use an applicable existing rule or a sufficient local claim under A.6.RCD; return `missing-governor` only when a governing predicate, applicability condition, necessary occurrence rule or other required rule is absent.

**Not this pattern when.** Use `A.15.1` when the subject is already known to be performed work, `A.3.1` when it is already a reusable method, `A.3.4` when it is already a bounded transformation, or `E.18` when it is already a selected transformation-flow structure. This pattern recovers the subject from management wording; it does not replace those ontics or domain management methods.

**Recover the subject from management wording.** Project, process, case, program, initiative, and situation are useful Plain cues. Section 4 explains the positive recovery: an actual project may be composite `U.Work`; a process concern may select `U.Method`, an A.22-selected `U.Structure`, or `TransformationFlowStructure`; a case concern follows the named subject or claim to its closure. Plans, organizations, changes, descriptions, results, and evidence keep their own identities and relations.

A method-side structure may be called `MethodRelationStructure` locally after A.22 selects it for one question and use. Its identity comes from that selection, including its constituents, obtaining relations, constraints and use frame. For another needed claim, recover the participants and the rule that defines or tests it. A local claim can suffice without a dedicated pattern or relation kind. If its governor is absent, name the missing rule and use A.6.RCD's lightest sufficient branch.

