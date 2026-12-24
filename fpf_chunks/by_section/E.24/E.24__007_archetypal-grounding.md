---
chunk_kind: "child"
pattern_id: "E.24"
pattern_title: "U.Ontic and Ontic Introduction Discipline"
section_id: "E.24:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.24/E.24__007_archetypal-grounding.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "E.24 — U.Ontic and Ontic Introduction Discipline"
  - "E.24:5 — Archetypal Grounding"
line_start: 131627
line_end: 131686
dependencies:
  - "A.19.ECS"
  - "A.6.0"
  - "A.6.3"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.3.5"
  - "C.13"
  - "C.2.1"
  - "C.29"
  - "E.10"
  - "E.10.ARCH"
  - "E.14"
  - "E.17.0"
  - "E.21"
  - "E.24"
  - "E.24.CD"
  - "E.24.PUB"
  - "E.24.UK"
  - "E.8"
  - "E.9"
  - "E.9.DA"
  - "F.18"
  - "U.View"
keywords:
---

### E.24:5 - Archetypal Grounding

These examples illustrate different ontic-introduction decisions. Their order does not prescribe a progression. Each slice shows the exact governed payload, its ontology disposition, any independent source-use status, and the tempting overread that is blocked.

#### E.24:5.1 - Episteme Ontology Unit as Durable Ontic

The ontology-unit individual `EpistemeOntic` coordinates the shared episteme constitution and the minimal relation rules used across current patterns. E.24.UK retains `U.Episteme` as the primary kind; C.2.1 identifies each episteme. The ontology unit is identified under :4 by that kind, the exact constitution rule and the included relation meanings. The PumpStation37 specification is one consuming example. Changing the example's publication or view leaves the ontology unit unchanged; changing a governing relation in its minimal set reopens the ontology unit's identity.

The coordination is needed because these uses must agree on which episteme they concern. Empirical grounding selects claims of that episteme; edition continuity compares distinct episteme identities; viewpoint conformance tests an identified episteme against an identified viewpoint; publication makes a selected edition available. C.2.1's constitution rule provides their common subject identity, while each direct pattern retains its own predicate. A content or interpretation change therefore reopens the dependent conclusions that use it, whereas a carrier change alone leaves that identity fixed. Without this shared rule, those patterns could silently evaluate, continue, or publish different knowledge objects under one name.

The coordination uses independently recoverable content and interpretation rules. C.2.1:4.1.2 supplies bounded ranges for their typed substitution; :4.2.1 and A.6.5 govern the receiving declaration. The ontology unit contributes the shared connection among these uses. It grants no missing participant identity, range membership or obtaining relation. A proposed general public U-kind still needs E.24.UK.


#### E.24:5.2 - Multi-Pattern Subject Matter as an Ontic-Candidate Archetype

A project phrase such as "algorithm", "process", "solver", "workflow", "system", "quality", "time", "source", or "architecture" can point to one recognizable subject that is spread across several FPF values and patterns. A shared phrase does not establish one kind for all these subjects. The E.24 decision settles the status of the cross-pattern subject before patterns rely on it.

In this archetype, "process" and "workflow" begin as source expressions. Identify the objects the question needs under `E.24:4.3a`, choose the disposition for the subject of the inquiry, and retain source-use status independently. Section 5.2a follows the same phrase into four questions. The questions determine which existing claims suffice and when a shared ontology unit would need grounds of its own.

A source-driven use closes only after the exact expression remains linked to what was carried forward. For example, `workflow` may remain `quote-only` while one receiving question is answered directly by a claim about a recovered `U.MethodDescription` under `A.3.2`, and another by a claim about a selected `TransformationFlowStructure` under `E.18`. Connect both assertions where the use calls for them. Apply the bounded-episteme threshold if the account itself must be identified. The source expression neither becomes their common kind nor disappears from the provenance of that use. If a later claim needs the source's stronger ordering, execution, or evidence meaning, reopen the named source episteme and state the exact stronger assertion under its defining or constraining `ClaimGraph`.

#### E.24:5.2a - One Workflow Expression Across the Boundary

The Line 7 manual uses the expression `Line 7 pump-service workflow`. The editor and the scheduler ask different questions about it. What does each need to establish? The wording comes from source episteme `Line7MaintenanceManual_v4`. For a question about availability, `Line7ManualRelease_2026-04` identifies its publication occurrence.

Keep its source-use status `quote-only` in every case below. The fixed EntityOfConcern of each decision card is `Line7WorkflowInquiry_v1`, an independently identified source-construct entity for this inquiry; it asserts neither a workflow ontic nor any branch payload.

The recovered objects are already governed: `Pump37ServiceMethodDescription_v2` under A.3.2, `Pump37WeeklyMaintenancePlan_2026Q3` under A.15.2, dated Work occurrence `Pump37ServiceWork_2026-07-18` under A.15.1, and selected `Pump37MaintenanceFlowStructure` under E.18. The expression and provenance do not choose the ontology disposition; the receiving use and recovered evidence do.

1. **Direct-use result.** A manual editor needs to check the cross-reference to `Pump37ServiceMethodDescription_v2`. Follow the manual's reference and identify the method the description concerns. Suppose the references identify the same method and the description gives its inspection and adjustment operations. The editor can confirm that this description covers the service method named in the manual under A.3.2. The decision's EntityOfConcern remains `Line7WorkflowInquiry_v1`; its `DirectUseResult` points to the exact assertion, the identified method-description episteme, and A.3.2. Do not add a coordination episteme or a workflow ontic.
2. **Bounded-episteme result.** The scheduler must give the next shift a revisable account of whether to repeat the inspection of Pump #37. First decide whether to reserve time for an inspection before the adjustment in this week's plan. Which earlier result, if any, can the crew use? Suppose the method permits reuse of a completed inspection of the same assembly in the same configuration. The plan identifies the assembly and configuration for the adjustment. The work record identifies what the team inspected on 18 July. Follow the selected flow structure from that inspection through the handover of its result. In this case the crew can retrieve the report produced by the recorded work. If the assembly and configuration match and the report satisfies the method's condition, the scheduler can omit a repeat inspection from this plan. If the work was done on another assembly, that result leaves the need for inspection open. The decision's EntityOfConcern remains `Line7WorkflowInquiry_v1`; its `BoundedEpistemeResult` points to `Pump37WorkflowScheduling_v1`, a bounded episteme under C.2.1 whose EntityOfConcern is Pump #37. A.1 identifies the pump. For this scheduling decision the equipment, plan and work claims each retain their own governor. The known dependent uses give no reason to settle their package as a durable unit. The scheduling inference alone could use the underlying claims directly.
3. **Would these uses justify a durable ontology unit?** The decision's EntityOfConcern remains `Line7WorkflowInquiry_v1`. A positive `DurableOnticResult` would have to point to an independently identified ontology-unit individual such as `MaintenanceWorkflowOntic_v1`, its stable identity or constitution rule, and the exact reliance of multiple A.3.2, A.15.2, A.15.1, and E.18 consumers on that one unit. For the named tasks the existing claims and scheduling account suffice. No additional unit is needed. If other dependencies could require one and are unknown, return `UnresolvedResult` for that wider question and identify the missing grounds. The source expression and recurring four-object list do not identify a durable ontic.
4. **Unresolved stop.** The same manual may ask only to “align the workflow” while leaving open whether the concern is the method description, plan, dated Work, flow structure, Pump #37, or an admitted whole or selected structure. The decision's EntityOfConcern remains `Line7WorkflowInquiry_v1`; its `UnresolvedResult` records that no exact governed payload has been recovered and names the missing identity evidence. Keep the quote and provenance, and split any direct claims that are already valid; do not turn the phrase or list into a subject.

What changes the result is whether current assertions suffice, the recipient needs the account as a unit, patterns rely on a shared ontic, or the grounds for choosing remain open.

The E.24 move is:
1. name the working expression and identify the pre-judgment candidate entity, proposal episteme, or source-construct entity under its direct rule; keep that fixed object as the decision episteme's EntityOfConcern. If none is identifiable, retain inquiry material; a missing governed payload instead permits an unresolved result about the identified decision subject;
2. list the direct entities and relations that currently carry the subject; for every reused declaration, separately list its RelationSignature and SlotSpecs;
3. run the existing-rule-content, exact-identity, relation-or-constitution, dependent-use, and non-duplication tests, then select one ontology disposition for the recovered payload—direct subject-assertion use, bounded local episteme under C.2.1, durable ontic, or unresolved stop—and record source-use status separately;
4. if a durable ontic is selected, write or cite its exact defining or constraining `ClaimGraph` before dependent uses rely on it.

In another project, start with the decision. Look for the existing assertions that could settle it and ask what would make them usable together. The scheduler needed the condition for reuse, the planned configuration, the work that identified what was inspected and the route by which its result reached the crew. A direct question about the manual could end at its applicable instruction. Use `E.24:4.3a` when the referring expression leaves its subject in doubt.

For another broad head such as `system`, `relation`, or `architecture`, recover its exact subject assertion and defining or constraining `ClaimGraph` first and apply the same thresholds; the head alone admits no ontic.

Dependent pattern descriptions may keep a thin cue: when one recognizable concern spans several direct entities and relations, name the exact relation assertion and cite the pattern locator for its defining or constraining `ClaimGraph`. That cue does not license treating a local set of references as a durable ontic before the E.24 decision, assigning one entity to two kinds without direct admission, or treating a SlotKind label as alternate ontology.

#### E.24:5.3 - Draft ToC Row or Planned Pattern Label as False Authority

A draft ToC row or older source label may name a calculus, family, or object before current FPF has an exact defining or constraining `ClaimGraph` for it. Such a label can guide investigation, but it cannot establish current FPF use.

Example: older source wording may name a method calculus before current pattern text contains exact rule content for it. If no current defining or constraining `ClaimGraph` states it, the label is not current FPF rule content. Use the exact `ClaimGraph` sources located at `A.3.1` for method semantics, `A.3.2` for method description, `A.15.2` for work planning, `A.15.1` for dated work, and `B.1.5` for method composition when ordering is current. To rely on the calculus as a durable ontology unit, first establish its own E.24-style ontic decision, stable identity, named direct relation kinds with obtaining and occurrence-identity rules, and dependent-use declaration.

The same test applies to any draft ToC row or planned pattern label. If no current defining or constraining `ClaimGraph` states the label's meaning, do not cite it as ontology. Either cite current exact subject assertions and their pattern-description locators, keep the label as investigation context, or open an E.24 ontic-introduction decision.

#### E.24:5.4 - Broad Terms That Hide Several Governed Objects

A broad head such as `system`, `architecture`, or `change` is a working expression, not current ontology. Recover the relevant assertions about the subject and their defining or constraining `ClaimGraph` content, run the three branch thresholds, and classify only current neighboring objects through `E.24:4.3a`. If the subject or dependent use is still missing, retain the inquiry and name that missing value before ontic admission.

