---
chunk_kind: "child"
pattern_id: "C.22.PFR"
pattern_title: "Problematic-For Relation"
section_id: "C.22.PFR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.22.PFR/C.22.PFR__006_archetypal-grounding.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "C.22.PFR — Problematic-For Relation"
  - "C.22.PFR:5 — Archetypal Grounding"
line_start: 67929
line_end: 67968
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.19"
  - "A.3.4"
  - "A.6.5"
  - "A.6.REL"
  - "B.3"
  - "C.22"
  - "C.22.2"
  - "E.18.1"
  - "E.23"
  - "G.11"
keywords:
---

### C.22.PFR:5 - Archetypal Grounding

**Worked first use — an assignment that violates a release criterion.** `InspectionReleaseAssignment` is a declared `U.SystemRoleAssignment` species defined under A.2.1. It defines the holder and assigned-kind participant meanings, assignment predicate, applicability, and occurrence identity. Occurrence `InspectionAssignment-17` has admitted System `Robot-7` as holder and local kind `InspectorSystemRole` as assigned-kind value. It obtains without interruption during `[2026-07-13T09:00, 2026-07-13T17:00]`.

`MaintenanceRoles-2026`, `Maintenance-Scheme-A`, and the interval description may interpret or describe the assertion; they are not extra world-side participants. A roster row and `InspectionAssignmentAssertion-17` may describe the assignment and interval; neither makes the relation obtain.

A.2.1 identifies `InspectionAssignment-17` through the complete real participant set and the maximal uninterrupted period in which the direct species predicate obtains. Demonstrated non-assignment after the stated 17:00 boundary ends it. If the same participant set again satisfies the predicate on the next day after that actual gap, `InspectionAssignment-18` is a later occurrence; an evidence gap by itself neither ends nor splits the first occurrence. The subject pattern therefore supplies the participant meanings, obtaining rule, temporal extent, recurrence, and same-versus-new-occurrence rule required of `ActualConditionRelationSlot`.

The by-value predicate `NoInspectorSystemRoleBeforeValidation-v2` uses one direct `ConditionToPredicateInputRule`: from `InspectionAssignment-17` it reads the assigned-kind participant as coordinate `assignedSystemRoleKind = InspectorSystemRole` on a nominal system-role-kind scale and the holder participant as the direct link to problem-for entity `Robot-7`. Its adverse region is the declared set of system-role kinds prohibited for that System's autonomous-inspection release before validation, which contains `InspectorSystemRole`. The same kind assigned to another System is the nearest inadmissible input because its holder participant does not link the condition to `Robot-7`; a roster row is inadmissible because it is not the obtaining assignment occurrence.

`Robot7ReleaseCriterionApplicability-4` is the separate applicability occurrence. Its four participants are that predicate, `Robot-7`, `autonomous inspection release before validation` as the exact `U.ClaimScope`, and declared window `[2026-07-13T08:30, 2026-07-15T18:00]`. Robot-7 remains unvalidated throughout the assignment. The prohibition applies for that whole time. Thus `PFR-InspectionAssignment-17` obtains on `[2026-07-13T09:00, 2026-07-13T17:00]`. The ordinary first-use sentence is:

> Robot-7 is assigned as inspector through `InspectionAssignment-17`, while `InspectorSystemRole` is prohibited for this System's autonomous-inspection release before validation during the declared 13–15 July window. This assignment is an actual Problem for Robot-7's release during its 13 July 09:00–17:00 assignment episode.

**Evaluation and reliance remain separate.** Admitted `SafetyReviewSystem-2 : U.System` performs independently admitted, dated `InspectionReleaseCheckWork-21` under independently obtaining `SafetyReviewAssignment-9 : SafetyReviewWorkAssignment <: U.SystemRoleAssignment`; F.6 uses the assignment's holder projection, and the Work enacts `InspectionReleaseCheckMethod-3`. The evaluation result is `true` for the adverse predicate. `InspectionReleaseCheckAssertion-21` states that result; its evidence path and assurance tuple can warrant one release decision, G.11 can qualify the assertion edition, and the release decision-maker can rely on the assertion or decline that reliance. None is a third PFR participant.

A `ProblemCard` may later designate `PFR-InspectionAssignment-17`; creating, revising, splitting, or publishing that card changes neither PFR participant nor actuality.

If evaluation never occurs, the PFR still obtains. If the assertion is stale, the basis for that reliance may become unresolved, but the world-side relation is not thereby created, ended, or split.

**Actuality and recurrence.** Selecting another staffing Method and writing a Work order do not end the PFR. Only actual cessation of the A.2.1 assignment predicate at the stated 17:00 boundary ends it. When the same direct species predicate resumes on the next day as `InspectionAssignment-18` before validation and under the same continuing prohibition, A.2.1 identifies that later system-role-assignment occurrence and its later adverse inception grounds `PFR-InspectionAssignment-18`. An evidence gap alone establishes neither continuous assignment nor withdrawal and reassignment.

**Where identification stops.** In each case below, a decision may be possible while identifying an actual Problem remains unsupported. For the condition, require a direct pattern defining the participants, when the relation obtains, its extent, recurrence and same-versus-new occurrence rule (A.6.REL:5.2). Check criterion applicability to the affected entity separately. None of the records below can fill `ActualConditionRelationSlot`.

* **Installed component.** A parts list may name `Fuse-R17` and `Panel-7` as Systems. A.14, inspection notes and removal or reinstallation reports do not define the installed-part relation here. Do not assert `ComponentOf-FuseR17-Panel7` as an occurrence.
* **Battery voltage.** A.18 and C.16 cover the characteristic, scale, measurement work, result, uncertainty and assertion. The release decision in §1 can stand. Neither `MeterReport-88`, an alarm nor a maintenance card establishes the identity or inception of `TerminalVoltageState-12`. A.6.RCD must settle which pattern governs that state.
* **Proof gap.** Distinguish proof epistemes, obligations, evidence and relying decisions. Both the relation for an unresolved consequence and the exact proof use or acceptance object with its applicability rule remain to be settled. Neither `UnresolvedConsequence-17` nor `ProofUseEntity` follows from the label.
* **Clinical condition.** A diagnosis, assessment, measurement report or patient label supplies neither occurrence nor patient identity by itself. For a work classification recover the System and local system-role kind. For an assignment recover its holder, assigned kind, occurrence and `U.SystemRoleAssignment` species. The clinical condition still needs its own rule.
* **Missed transfer.** Separate transfer Work, delivery, commitment or acceptance and the package or record episteme. An E.18 connection position refers to a selected relation. What constitutes a missed transfer? Does “receiving work” mean an intended `U.WorkPlan`, dated `U.Work` or another entity? Both questions remain open.
* **Hot surface.** A temperature reading leaves the condition relation unidentified. Suppose one such occurrence were established. Different affected entities (for example a `U.Work` and a `U.System`), scopes, declared windows or breaks in applicability require distinct applicability occurrences. If adverse in both uses, the two PFRs would share only the condition reference.

**Repair outcomes.** Keep four outcomes distinct:

1. A repair method is selected;
2. Repair work is planned;
3. Dated repair work occurs without a demonstrated condition change; or
4. Dated repair work is connected through its direct change/result governors to actual cessation or non-adversity of the condition.

While the criterion continues to apply, this PFR ends when the actual condition ceases or becomes non-adverse. It may end before anyone observes the change. To credit the repair with that outcome, establish the change and how the performed work brought it about. A record can support the particular claim its content and provenance warrant.

