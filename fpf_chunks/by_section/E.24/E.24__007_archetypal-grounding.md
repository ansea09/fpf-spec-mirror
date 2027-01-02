---
chunk_kind: "child"
pattern_id: "E.24"
pattern_title: "U.Ontic and Ontic Introduction Discipline"
section_id: "E.24:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.24/E.24__007_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.24 — U.Ontic and Ontic Introduction Discipline"
  - "E.24:5 — Archetypal Grounding"
line_start: 146348
line_end: 146445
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

Use §4.3a to recover the common identity and what each relation contributes. Here the maintenance specification can stay the same while its availability changes.

The coordination uses independently recoverable content and interpretation rules. C.2.1:4.1.2 supplies bounded ranges for their typed substitution; :4.2.1 and A.6.5 govern the receiving declaration. The ontology unit contributes the shared connection among these uses. It grants no missing participant identity, range membership or obtaining relation. A proposed general public U-kind still needs E.24.UK.

**Which judgements use the same maintenance specification?**

Use this replay only after the first-use thresholds select a durable ontic. Its pre-judgment subject is `EpistemeOnticProposal_v1`, identified under C.2.1 by `EpistemeOnticProposalClaims_v1` about source construct `E24-Episteme-Ontic-Candidate-v1` under `FPF-Ontic-Proposal-Scheme-2026`. It exists before and is not identical to the selected `EpistemeOntic`.

The replay applies the object map to a pump-maintenance specification. C.2.1 selects an identity-bearing constitution relation for the Episteme ontic. Suppose the content, the station and the rules of interpretation satisfy the constitution test below. The triple then identifies one constitution occurrence. Other ontics use their own identity rule and need not imitate this relation shape.

```text
OnticIntroductionDecisionReplay:
  primaryGovernedSubjectKind: `U.Episteme`.
  receivingUse: FPF authors compare and maintain dependent episteme patterns against one shared identity and relation set; maintenance engineers then apply those rules to the PumpStation37 specification while its grounding, views, evidence, editions, and publications change.
  decisionEpistemeIdentity:
    claimGraph: `PumpMaintenanceOnticDecisionClaims_v1`.
    entityOfConcern: `EpistemeOnticProposal_v1`; this fixed proposal episteme is not the selected ontic.
    effectiveReferenceScheme: `FPF-Ontic-Decision-Scheme-2026`.
  ontologyDispositionResult:
    disposition: durable-ontic.
    durableOnticResult: `E24-OS-EPISTEME-ONTIC-02`, selecting `EpistemeOntic` under E.24.
  e24FamilySettlement:
    decisionMode: ontic-only.
    existingUKindAdmissionResultRef: `E24UK-AR-UEPISTEME-RG-01`.
    onticSettlementResultRef: `E24-OS-EPISTEME-ONTIC-02`.
    atomicCoDecisionRef: none; no new public U-kind is proposed in this replay.
  onticRootIfSelected: `EpistemeOntic`, one designated ontology-unit individual of kind `U.Ontic`. Its identity includes the primary subject kind `U.Episteme`, the exact C.2.1 constitution rule and the minimal relation set below, including each relation's participant meanings, obtaining predicate and occurrence-identity rule. `EpistemeConstitutionRelation` is the selected identity-bearing direct relation. The ontology unit, the kind and each PumpStation37 episteme have their respective identities.
  identityBearingDirectRelationIfSelected: `EpistemeConstitutionRelation`, governed by C.2.1. Its participants are the complete semantic claim content, one independently identified EntityOfConcern, and the effective designation and interpretation rules. C.2.1:4.1.1 recovers and compares the two epistemic constituents; the subject pattern identifies the entity. The relation obtains when the scheme makes that content interpretable and evaluable as claims about the entity and the three participants form one claim-bearing whole; their triple identifies the occurrence. The PumpStation37 witness uses the exact content `MaintenanceClaims_v7`, entity `PumpStation37`, and effective rules `StationMaintenanceReferenceScheme_2026`. Those labels require the corresponding content, entity identity, and rules; they are not a classification test for all claim contents or schemes. That project occurrence neither is nor identifies `EpistemeOntic`.
  reusableDeclarationsIfNeeded: C.2.1:4.2.1 supplies the constitution declaration for reusable EntityOfConcern designation with `EntityOfConcernSlot`, `U.Entity` and `U.EntityRef`; :4.3 and :4.5 supply grounding and edition declarations. For typed replacement of constituents, :4.1.2 supplies `NonemptyClaimContent` and `EpistemeInterpretationScheme`, with complete A.6.5 SlotSpecs supplied by the receiving declaration. Those bounded ranges establish neither general `U.ClaimGraph` nor `U.ReferenceScheme` admission. E.24.PUB supplies exact publication and supporting declarations when that typed interface is needed.
  minimalGovernedRelationSet:
    instanceLayer: `EpistemeConstitutionRelation` relates actual claim content G, EntityOfConcern T and effective interpretation R and is identity-bearing; `EpistemeEmpiricalGroundingRelation` connects designated empirical claims with mappings involving the grounding holon; `EpistemeEditionRelation` supplies source-based continuity between distinct epistemes; `EpistemeViewpointConformanceRelation` supplies exact E/P conformance; `EpistemePublicationRelation` supplies exact E/A/U/X/C availability through expression and bearing. C.2.1, E.17.0 and E.24.PUB govern those predicates and identities. E.24.PUB also supplies conditional form conformance, form-mediated claims and broader availability. A.6.3 construction and A.10 evidence use join under their own current governors.
    ontologyDeclarationLayer: this decision episteme says that `EpistemeOntic` coordinates the `U.Episteme` identity rule and those exact relation rules and declarations for the named dependent patterns. It asserts no world-side relation whose participants are `EpistemeOntic`, `U.Episteme`, a relation kind, a signature, or a pattern.
  claimBearingEpistemesIfNeeded: the independently identified `EpistemeOnticProposal_v1` remains the decision's EntityOfConcern. The PumpStation37 episteme and its constitution occurrence are separate consuming witnesses; a separate assertion about that occurrence is added only when that claim is current.
  viewIfNeeded: exact maintenance episteme E is the same individual as a `U.View` only when E.17.0 conformance to exact maintenance viewpoint P obtains; any source episteme and A.6.3 construction remain separate.
  representationIfNeeded: identify the diagram’s revision and follow a line between terminal marks. Check the legend and design records to recover the intended connection. To infer the installed connection, match the terminal identifiers to the equipment and check the installation or an applicable test record; use A.6.3.RT/A.6.3.RT.OE for expression construction and C.29 when mathematical inference or transfer is required.
  publicationOccurrenceIfNeeded: if the specification is available to the maintenance team for scheduled repair work, identify E, audience declaration A, bounded-use declaration U, particular expression X and carrier C under E.24.PUB. The five participants and maximal continuous interval identify the exact publication; a broader availability claim retains its permitted alternative expressions and carriers.
  publicationFormIfNeeded: name reusable form F and establish `PublicationFormConformanceRelation(X,F)` when the use depends on its rules. For form-mediated availability, the same X must express the required E content, conform to F and be recoverable from C.
  presentationCarrierIfNeeded: independently identify the actual physical or digital entity C as a `U.Entity`, state its file-object, snapshot-value or copy-token identity as appropriate, and establish `PublicationExpressionBearingRelation(C,X)` through its relevant state or realization.
  dependentPatterns: Which question about this same E would the remaining rules leave open? Constitution identifies E. Grounding connects its empirical claims to observations. Edition connects E to its source. Viewpoint conformance tests E against P. Publication establishes access to E for A and U through X and C. Even with the same expression on the same carrier, access can cease. Each connection needs its own grounds.
  blockedLocalOverread: grounding holon, viewpoint, view, evidence, edition work, publication occurrence, form, carrier, and representation are not extra participants of `EpistemeConstitutionRelation`.
```


#### E.24:5.2 - Multi-Pattern Subject Matter as an Ontic-Candidate Archetype

A project phrase such as "algorithm", "process", "solver", "workflow", "system", "quality", "time", "source", or "architecture" can point to one recognizable subject that is spread across several FPF values and patterns. A shared phrase does not establish one kind for all these subjects. The E.24 decision settles the status of the cross-pattern subject before patterns rely on it.

In this archetype, "process" and "workflow" begin as source expressions. Identify the objects the question needs under `E.24:4.3a`, choose the disposition for the subject of the inquiry, and retain source-use status independently. Section 5.2a follows the same phrase into four questions. The questions determine which existing claims suffice and when a shared ontology unit would need grounds of its own.

A source-driven use closes only after the exact expression remains linked to what was carried forward. For example, `workflow` may remain `quote-only` while one receiving question is answered directly by a claim about a recovered `U.MethodDescription` under `A.3.2`, and another by a claim about a selected `TransformationFlowStructure` under `E.18`. Connect both assertions where the use calls for them. Apply the bounded-episteme threshold if the account itself must be identified. The source expression neither becomes their common kind nor disappears from the provenance of that use. If a later claim needs the source's stronger ordering, execution, or evidence meaning, reopen the named source episteme and state the exact stronger assertion under its defining or constraining `ClaimGraph`.

#### E.24:5.2a - One Workflow Expression Across the Boundary

The Line 7 manual uses the expression `Line 7 pump-service workflow`. The editor and the scheduler ask different questions about it. What does each need to establish? The wording comes from source episteme `Line7MaintenanceManual_v4`. For a question about availability, `Line7ManualRelease_2026-04` identifies its publication occurrence.

Keep its source-use status `quote-only` in every case below. The fixed EntityOfConcern of each decision card is `Line7WorkflowInquiry_v1`, an independently identified source-construct entity for this inquiry; it asserts neither a workflow ontic nor any branch payload.

The recovered objects are already governed: `Pump37ServiceMethodDescription_v2` under A.3.2, `Pump37WeeklyMaintenancePlan_2026Q3` under A.15.2, dated Work occurrence `Pump37ServiceWork_2026-07-18` under A.15.1, and selected `Pump37MaintenanceFlowStructure` under E.18. The expression and provenance do not choose the ontology disposition; the receiving use and recovered evidence do.

1. **Direct-use result.** A manual editor needs to check the cross-reference to `Pump37ServiceMethodDescription_v2`. Follow the manual's reference and identify the method the description concerns. Suppose the references identify the same method and the description gives its inspection and adjustment operations. The editor can confirm that this description covers the service method named in the manual under A.3.2. The decision's EntityOfConcern remains `Line7WorkflowInquiry_v1`; its `DirectUseResult` points to the exact assertion, the identified method-description episteme, and A.3.2. Do not add a coordination episteme or a workflow ontic.
2. **Bounded-episteme result.** The scheduler must give the next shift a revisable account of whether to repeat the inspection of Pump #37. First decide whether to reserve time for an inspection before the adjustment in this week's plan. Which earlier result, if any, can the crew use? Suppose the method permits reuse of a completed inspection of the same assembly in the same configuration. The plan identifies the assembly and configuration for the adjustment. The work record identifies what the team inspected on 18 July. Follow the selected flow structure from that inspection through the handover of its result. In this case the crew can retrieve the report of that inspection before the adjustment. By the booking deadline, can the scheduler establish that the assembly and configuration match, the report meets the method’s condition, the crew can use it in time and no other rule or commitment calls for a fresh inspection? If so, the scheduler can omit a repeat inspection from this plan. If a needed fact will reach only the crew later, check what reservation or other arrangement can still cover both outcomes. Give the crew the grounds for the decision and what to reconsider if the configuration changes. If the work was done on another assembly, that result leaves the need for inspection open. The decision's EntityOfConcern remains `Line7WorkflowInquiry_v1`; its `BoundedEpistemeResult` points to `Pump37WorkflowScheduling_v1`, a bounded episteme under C.2.1 whose EntityOfConcern is Pump #37. A.1 identifies the pump. For this scheduling decision the equipment, plan and work claims each retain their own governor. The known dependent uses give no reason to settle their package as a durable unit. The scheduling inference alone could use the underlying claims directly.
3. **Would these uses justify a durable ontology unit?** The decision's EntityOfConcern remains `Line7WorkflowInquiry_v1`. A positive `DurableOnticResult` would have to point to an independently identified ontology-unit individual such as `MaintenanceWorkflowOntic_v1`, its stable identity or constitution rule, and the exact reliance of multiple A.3.2, A.15.2, A.15.1, and E.18 consumers on that one unit. For the named tasks the existing claims and scheduling account suffice. No additional unit is needed. If other dependencies could require one and are unknown, return `UnresolvedResult` for that wider question and identify the missing grounds. The source expression and recurring four-object list do not identify a durable ontic.
4. **Unresolved stop.** The same manual may ask only to “align the workflow” while leaving open whether the concern is the method description, plan, dated Work, flow structure, Pump #37, or an admitted whole or selected structure. The decision's EntityOfConcern remains `Line7WorkflowInquiry_v1`; its `UnresolvedResult` records that no exact governed payload has been recovered and names the missing identity evidence. Keep the quote and provenance, and split any direct claims that are already valid; do not turn the phrase or list into a subject.

What changes the result is whether current assertions suffice, the recipient needs the account as a unit, patterns rely on a shared ontic, or the grounds for choosing remain open.

The E.24 move is:
1. name the working expression and identify the pre-judgment candidate entity, proposal episteme, or source-construct entity under its direct rule; keep that fixed object as the decision episteme's EntityOfConcern. If none is identifiable, retain inquiry material; a missing governed payload instead permits an unresolved result about the identified decision subject;
2. list the direct entities and relations that currently carry the subject; for every reused declaration, separately list its RelationSignature and SlotSpecs;
3. run the existing-rule-content, exact-identity, relation-or-constitution, dependent-use, and non-duplication tests, then select one ontology disposition for the recovered payload—direct subject-assertion use, bounded local episteme under C.2.1, durable ontic, or unresolved stop—and record source-use status separately;
4. if a durable ontic is selected, write or cite its exact defining or constraining `ClaimGraph` before dependent uses rely on it.

In another project, start with the work or question. Look for existing assertions that could settle it. Match their subjects and conditions at the point where one result is to be used with another. In the scheduling case, trace the grounds for reuse to the planned configuration, the record of what was inspected, the crew’s timely access to the result and any duty to repeat the inspection. Check what the scheduler can establish before booking and what the crew can recheck before acting. A direct question about the manual could end at its applicable instruction. Use `E.24:4.3a` when the referring expression leaves its subject in doubt.

For another broad head such as `system`, `relation`, or `architecture`, recover its exact subject assertion and defining or constraining `ClaimGraph` first and apply the same thresholds; the head alone admits no ontic.

Dependent pattern descriptions may keep a thin cue: when one recognizable concern spans several direct entities and relations, name the exact relation assertion and cite the pattern locator for its defining or constraining `ClaimGraph`. That cue does not license treating a local set of references as a durable ontic before the E.24 decision, assigning one entity to two kinds without direct admission, or treating a SlotKind label as alternate ontology.

#### E.24:5.3 - Draft ToC Row or Planned Pattern Label as False Authority

A draft ToC row or older source label may name a calculus, family, or object before current FPF has an exact defining or constraining `ClaimGraph` for it. Such a label can guide investigation, but it cannot establish current FPF use.

Example: older source wording may name a method calculus before current pattern text contains exact rule content for it. If no current defining or constraining `ClaimGraph` states it, the label is not current FPF rule content. Use the exact `ClaimGraph` sources located at `A.3.1` for method semantics, `A.3.2` for method description, `A.15.2` for work planning, `A.15.1` for dated work, and `B.1.5` for method composition when ordering is current. To rely on the calculus as a durable ontology unit, first establish its own E.24-style ontic decision, stable identity, named direct relation kinds with obtaining and occurrence-identity rules, and dependent-use declaration.

The same test applies to any draft ToC row or planned pattern label. If no current defining or constraining `ClaimGraph` states the label's meaning, do not cite it as ontology. Either cite current exact subject assertions and their pattern-description locators, keep the label as investigation context, or open an E.24 ontic-introduction decision.

#### E.24:5.4 - Broad Terms That Hide Several Governed Objects

A broad head such as `system`, `architecture`, or `change` is a working expression, not current ontology. Recover the relevant assertions about the subject and their defining or constraining `ClaimGraph` content, run the three branch thresholds, and classify only current neighboring objects through `E.24:4.3a`. If the subject or dependent use is still missing, retain the inquiry and name that missing value before ontic admission.

