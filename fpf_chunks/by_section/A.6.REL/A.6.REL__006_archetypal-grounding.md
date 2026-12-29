---
chunk_kind: "child"
pattern_id: "A.6.REL"
pattern_title: "Relation Obtaining and Individuation: Distinguish Occurrences When Needed"
section_id: "A.6.REL:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.REL/A.6.REL__006_archetypal-grounding.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "A.6.REL — Relation Obtaining and Individuation: Distinguish Occurrences When Needed"
  - "A.6.REL:5 — Archetypal Grounding"
line_start: 19447
line_end: 19509
dependencies:
  - "A.6.0"
  - "A.6.5"
  - "C.2.1"
  - "C.29"
  - "E.24"
  - "E.24.UK"
  - "F.18"
keywords:
---

### A.6.REL:5 - Archetypal Grounding

#### A.6.REL:5.1 - Repeated occurrence of one direct system-role-assignment species

Suppose a maintenance practice has declared a species of `U.SystemRoleAssignment`. The question is whether matching the complete participant set identifies one assignment across two observations.

1. **World-side participants and occurrence.** `Robot-7` remains an admitted `U.System`; `InspectorSystemRole` remains one local C.3 kind. `InspectionAssignment-17` is an occurrence of directly declared `MaintenanceInspectionAssignment <: U.SystemRoleAssignment`. `Robot-7` participates as the holder system and `InspectorSystemRole` as the assigned local system-role kind. Those two values are the complete participant set of this direct species.
2. **Direct settlement.** The maintenance domain declares the participant meanings, predicate and applicability of `MaintenanceInspectionAssignment`. This example assumes that the shift facts satisfy that predicate for the two entities. Under `A.2.1:4.3`, the occurrence continues while the predicate holds without interruption for the same complete participant set. The assignment ends when the predicate ceases to hold. If it holds again later, a new assignment begins. A gap in the observations leaves open what happened in between.
3. **Reusable declaration.** For typed reuse, the `MaintenanceInspectionAssignment` `RelationSignature` contains `HolderSystemSlot : U.System / U.EntityRef` and the declaration-local `AssignedSystemRoleKindSlot` with `MaintenanceSystemRoleKindDomain` as ValueKind and `ByValue` as refMode. In `InspectionAssignment-17`, `InspectorSystemRole` is the assigned-kind participant value. A stronger direct species adds only its identity-bearing participants. `assignmentInterval` remains assertion or occurrence-description content, not another participant SlotSpec.
4. **Assertion and participant designations.** An `InspectionAssignmentAssertion` carries designations corresponding to the species' declared SlotSpecs and states the currently known `assignmentInterval` separately. For a staffing report, the assertion can simply state who is assigned as inspector during the shift. A receiver who needs to cite the particular assignment can use `InspectionAssignment-17` for the occurrence identified in this example.
5. **Occurrence identity, designator, and reference.** Suppose two episodes of the same direct species have the same complete participant values but occur in inspection shifts separated by a demonstrated predicate-false period. To prepare a history or Work-attribution claim that must distinguish the episodes, a practitioner applies the A.2.1 continuity rule, distinguishes the second occurrence, and assigns a designator only if stable reference is needed. A roster-row identifier, copied field set, taxonomy edition, reference scheme, or reused source key cannot collapse or split the two episodes.
6. **Representation.** A roster row or diagram edge may represent the assignment assertion or an occurrence-description episteme. A roster row's fields and key retain their representation-side meanings; the source elements of a diagram edge retain their representation-side meanings.

   An explicit declaration or representation correspondence relates a source field to the SlotKind and the carried value or reference to the participant designation; using the same spelling for field and SlotKind is optional and establishes no identity. Representation identity does not replace the A.2.1 occurrence rule.

The practical payoff is visible at each stop. In a current staffing report, keep the readable direct sentence. For typed reuse, consult the existing declaration. When history or Work attribution must distinguish a repeated episode, apply the A.2.1 continuity rule and distinguish that episode; assign a designator only if stable reference is needed.

##### A.6.REL:5.1.1 - Example of proving a minimum without identifying the episodes

A maintenance planner checks the roster once per shift for three days. How many distinct assignments of Robot-7 as inspector were in force at those three checks? The plant’s records establish that Robot-7 held no inspection assignment during either break between shifts. Three reliable roster extracts each confirm that the robot was assigned at one check, but the exact dates have been lost. Several extracts may describe the same check. The dates can vary independently within the limits shown below.

| Extract | Possible shifts |
|---|---|
| A | Monday or Tuesday |
| B | Tuesday or Wednesday |
| C | Monday or Wednesday |

**Were there at least two assignments?** Try one. A and B could both concern Tuesday, B and C Wednesday, A and C Monday. No shift fits all three. The breaks rule out an assignment spanning two checks. So the extracts establish at least two distinct assignments. For instance, A and B can describe Tuesday and C Monday. Three assignments also fit, with A on Monday, B on Tuesday and C on Wednesday. If the planner now needs proof of three, a complete roster for the three checks would settle it. With both breaks established, it suffices to find out whether the robot held that role at every check. The dates of the extracts can remain unknown.

**Change one premise.** Suppose instead that the log goes silent between Monday and Tuesday and there is no other evidence of release. A and B could concern Tuesday and C Monday, all during one uninterrupted assignment. The break before Wednesday would still be established. A record establishing the first release would restore the guarantee of two.

**Change what counts.** If the planner needs evidence of two completed inspections, look for the work performed on each occasion (A.15.1). Two assignments alone leave that question open.

**How many by Tuesday?** Suppose only B and C survive, with both breaks confirmed. For this count use the time of the roster check for each reported assignment. A new finding establishes that the extracts concern different roster checks. Each could concern Wednesday. At most one can do so. Of the two assignments described, at least one was in force by Tuesday’s check. B on Wednesday and C on Monday show why we cannot promise two. A manager deciding on Tuesday had no information about the assignments then. Receiving both extracts and the new finding on Thursday establishes the earlier minimum. It cannot establish that the manager could rely on it on Tuesday. With both extracts but without the new finding, both could still refer to Wednesday (§4.2.1).

**For other relations.** Keep the rule that separates occurrences and the evidence that ruled out a smaller number. When the decision calls for a different count, check which of those grounds still apply before arranging new work.

#### A.6.REL:5.2 - Hypothetical installed-part boundary

A maintenance engineer asks whether bearing B is a component of pump P now. Inspection finds B seated in the pump housing and supporting its shaft. Under A.14 these connections establish the present `ComponentOf(B,P)` claim. A matching bearing in stores can replace B later.

A different question is whether removing B and then installing it again counts as one installation episode or two. Use the plant’s rule for its maintenance history. If removal closes an episode, a recorded removal followed by a fresh installation gives two episodes with the same bearing and pump. A.14's present component claim and the names of the two parts leave that historical rule to the plant.

#### A.6.REL:5.3 - Formal reduced case

The expression `3 < 5` is assertion content written in a mathematical notation. Under the referenced arithmetic structure, the values three and five satisfy the less-than predicate. The expression is not thereby a relation occurrence. No receiving use in this case needs the obtaining less-than relation occurrence explicitly individuated under `U.Relation`, so the engineer stops at the assertion. A graph edge or RDF reifier introduced by tooling remains a representation of the proposition or assertion and is not an occurrence-identity rule in the formal subject domain.

#### A.6.REL:5.4 - Relation occurrence as a participant

`C.22.PFR` has one actual-condition relation occurrence and one problem-criterion-applicability relation occurrence as world-side participants. Each is individuated under its own direct identity rule. The PFR direct pattern states those two participant meanings, its obtaining condition, and its identity rule; the PFR `RelationSignature` episteme declares the corresponding SlotSpecs. A PFR assertion designates the two occurrences according to those SlotSpecs. PFR is a direct relation, not an episteme whose content merely groups two assertions.

#### A.6.REL:5.5 - Description and publication recursion through the relation-object architecture

Let `R1` be the already individuated second `MaintenanceInspectionAssignment` occurrence from 5.1.

1. An assignment-occurrence description episteme `E1` has `R1` as its EntityOfConcern. In the reusable C.2.1 `EpistemeConstitutionRelationSignature`, the declaration-local SlotKind `EntityOfConcernSlot` names the entity-of-concern participant meaning. In a card representation of `E1`, the source field `entityOfConcernRef` corresponds to that SlotKind only through a declared representation correspondence; its `U.EntityRef` value is the participant designation that resolves to `R1`. Neither spelling nor containment identifies the field, SlotKind, designation, or occurrence.
2. A second episteme `E2` contains the result of evaluation work concerning the adequacy of `E1`. Its EntityOfConcern is `E1`, not `R1`. A field in a reusable card or other representation may carry a `U.EntityRef` designating `E1`; it corresponds to `EntityOfConcernSlot` only through a declared representation correspondence. The two epistemes therefore have different EntitiesOfConcern and retain separate C.2.1 identities: `E1` describes `R1`, while `E2` evaluates the adequacy of `E1`.
3. Under a publication-relation occurrence, the current edition of `E1` is available to a declared audience and use. The selected episteme edition is an actual participant of that publication relation under the publication pattern's participant meaning. The publication form and its representation elements retain their own kinds and correspond to the published episteme only through the declared publication and representation relations.

A system performing revision work can establish another edition of `E1` or `E2`; a system performing publication work can establish another publication-relation occurrence for a selected edition.

`R1` continues or ceases as the facts of the assignment satisfy or cease to satisfy the species' predicate under the continuity rule of `A.2.1`. The description episteme can itself participate in another relation or be the EntityOfConcern of another episteme while the assignment retains its own identity.

