---
chunk_kind: "child"
pattern_id: "F.17"
pattern_title: "Make a Settled Naming Decision Recoverable for Reuse (Unified Term Sheet)"
section_id: "F.17:12"
section_title: "Archetypal Grounding - worked cases"
source_path: "FPF-Spec.md"
output_path: "by_section/F.17/F.17__014_archetypal-grounding-worked-cases.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "F.17 — Make a Settled Naming Decision Recoverable for Reuse (Unified Term Sheet)"
  - "F.17:12 — Archetypal Grounding - worked cases"
line_start: 153975
line_end: 154750
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15.1"
  - "A.19.SPR"
  - "A.2"
  - "A.2.1"
  - "A.2.7"
  - "A.22.CGUS"
  - "A.6.5"
  - "A.6.P"
  - "B.3"
  - "C.2.1"
  - "C.2.P"
  - "E.10"
  - "E.10.D2"
  - "E.10.LRN"
  - "E.10.MOVE"
  - "E.11"
  - "E.17.0"
  - "E.24.PUB"
  - "E.24.UK"
  - "F.10"
  - "F.14"
  - "F.15"
  - "F.18"
  - "F.2"
  - "F.3"
  - "F.4"
  - "F.5"
  - "F.6"
  - "F.7"
  - "F.8"
  - "F.9"
keywords:
---

### F.17:12 - Archetypal Grounding - worked cases

**Core term entries for citation.** To look up a settled name go directly to the relevant entry. Sections 12.4d–f give the rows for bounded model use, viewpoint, view and conformance. Sections 12.4h–i give the rows for role and kind distinctions and the Architectural Reference. Section 12.6 gives model refinement, abstraction and their levels. Each entry states a naming decision for the specified use. Follow its references for the grounds of the decision and for the rule governing the value.

The cases in §§12.1–12.4c and §12.4g illustrate when to use, separate or decline a row and how to check availability.

#### F.17:12.1 - System-role-kind name becomes public across two project contexts

One project has an exact local `DesignReviewerSystemRole` kind and another has an independently governed `ExternalAuditReviewerSystemRole` kind. Both local expressions say `reviewer`, but one classifies an admitted System that may perform design-review Work and the other classifies an admitted assurance System that may produce an audit report. Any actual assignment and Work are separately identified.

For example, suppose a joint handbook needs to cite each project's choice of name, local meaning and rule for classifying reviewers. The project rules describe the kinds but omit the naming decisions. Each project has recorded its decision on a local NameCard. The handbook needs a stable entry for each name that connects that decision to the applicable project rule. Given the exact inputs in §4 and no suitable entries, create two rows, one for each independently governed local reviewer kind. When making them available (E.24.PUB), check that the handbook's readers can reach both the rule and the decision from each entry. If a project keeps its card private, arrange permitted access or leave that citation unresolved. If an existing row covers one citation, reuse it and supply only the missing one. A request to identify who performed a particular review calls for evidence about that work and its performer at the scale claimed.

The handbook can cite the two naming decisions independently. If a named use needs correspondence between their two exact sense cells, cite an obtaining F.9 Bridge and an affirmative C.2.1 claim that the Bridge suits this use in the stated direction under the label rule and tolerated loss. Each row cites the pattern that defines or constrains its local system-role kind, its `SystemRoleKindDescription` when current, and the `F.18` NameCardRef. Use A.10 for ordinary reliance on the use claim and B.3 when a named assurance claim is current; the row and card establish neither assignment nor review Work.

#### F.17:12.2 - Status label looks like a system-role-kind name

A team proposes `BlockedReviewer` as a public label. In its local UI the label combines the kind `ReviewerSystemRole` with a status that can change while the role assignment continues. A reader who needs the role-kind name can use its row. For the name of the status, recover the family and the value it defines. The sheet may cite both settled names with a note about their joint display. If another practice independently governs a status for a particular reviewer assignment, a row can name that status when reuse calls for it. To tell whether the assignment was blocked yesterday, consult the applicable status rule and evidence for that assignment and time. Use E.24.PUB when an exact row edition must be made available.

#### F.17:12.2a - *Learning* is an anti-row and split prompt

A DPF or dashboard proposes one public `Learning` row, perhaps with `LearningProgress` as its value. Apply `E.10.LRN` first. Teaching or practice Work, a holder's capability, a fitted model edition, an inference result, acquired information, a representation relation, cultural change, and a course or other product are independently governed values and claims. Performance, capability evidence, information gain, model fit, prediction error, compression, and representation change are likewise different progress coordinates; shared spelling does not make them one governed value, one `SchemeSenseCell`, or an F.9 Bridge.

F.17 therefore creates no umbrella `Learning` or `LearningProgress` row. If one recovered value later needs a durable public designation, apply F.14 and F.18 to that exact value and create at most one row for its admitted use; another recovered value receives another row only under its own gate. If the account and reference suffice for this citation or no use under §6 calls for a row, stop there. For a question about what a participant can now do, recover the participant’s work and the assistance available for the action in question. To establish a change, compare what the same holder could actually do earlier and later on comparable tasks, with the relevant assistance available and used on each occasion. The cause of the change may remain open. To attribute it to teaching, establish the contribution of that teaching against what would otherwise have happened. Naming practice Work and capability on separate rows supplies no such evidence.

#### F.17:12.3 - Relation and slot names become reusable

An architecture pattern needs names for `interfaceSlot`, `providedPort` and `requiredPort`. Recover each governed meaning: the slot in the relation signature and what makes a port provided or required in this interface. Use an existing designation when it serves the receiving work. A name used once can stay local. When a later public citation needs a separate row (§6 and F.14), give the governed value its own row with the F.18 technical designation and a plain designation when useful. Keep other aliases with their source in the NameCard or lexicon. Use A.6.5 for slot discipline, A.6.RSIR to distinguish the relation, signature and interface and F.18 §5.6 to recover what to name. Use F.18 §4 for the naming decision. A project may use `port` differently. Test any proposed cross-source Bridge under F.9 and justify its intended use separately.

#### F.17:12.4 - Misleading evidence-role row

A sheet has a row labelled `Evidence role`. Recover the governed object before choosing a name. For an episteme's evidence use, establish the direct relation under A.2.4 or its other subject rule; A.10 describes the evidence-provenance path and classifies the bounded reliance, and B.3 enters only for an actual named assurance claim.

For dated evidence-producing Work, identify the System or Systems credited with the contribution at the scale claimed under A.13, and independently admit the Work under A.15.1. To attribute a particular contribution under an assignment, apply F.6 using that performer's obtaining assignment. Use A.2 with C.3 for a separately needed local-kind claim.

The UTS may expose selected names for these distinct values; it does not admit a generic evidence-role row that fuses them.

#### F.17:12.4a - Manufacturing batch across material and planning contexts

A furnace team uses `batch` for one physically handled set of shafts that shares a heat-treatment run and traceability basis. A planning dashboard uses `batch` for a grouping of intended PlanItems. Spelling does not make these one governed value. If the comparison depends on physical identity or membership, obtain the production rule for tracing shafts through a run. Trace the actual load through production records or markings as that rule permits. If the plan specifies particular shafts, compare their identities and any replacements. A plan specifying only quantity and grade lets you check those conditions while leaving individual names open. A substitute shaft may have gone into the furnace without a change of plan. Use A.15.2 for the planning group and its relation to the intended PlanItems. If only the plan is available, leave the actual membership open.

When the row gate is met, record separate rows for the distinct governed values. A needed semantic comparison may cite an obtaining F.9 Bridge and a separate affirmative C.2.1 claim that the Bridge suits this use in the stated direction under the correspondence rule and tolerated loss, with current reliance; those facts do not combine the values into one row.

If either selected row edition must be made available, apply E.24.PUB separately. A `batch` row cannot turn a PlanItem grouping into a physical holon or make the physical batch a WorkPlan.

#### F.17:12.4b - Clinical discharge wording

A clinical publication proposes one row for `discharge` and `discharge-ready`. First separate the governed values. For the patient-state classification, use A.19.SPR with the applicable clinical rule identifying the subject, state, evidence, time window and intended use. This example supplies no clinical rule. An accountable discharge decision remains a decision relation under the pattern that defines or tests that decision. A completed discharge is dated Work under A.15.1.

If the naming use needs a row for a patient state, discharge decision or completed discharge, record that value separately. Connect rows only through relations established for the clinical use. For an audience that needs access, establish how it can obtain the selected row edition under E.24.PUB. An authorized entry in the audience’s register may supply that access upon admission. One familiar label does not make state, decision, and Work interchangeable.

#### F.17:12.4c - Demonstrative walkthrough and bounded mantra

A.22.CGUS:4.4 permits a separate C.2.1 episteme that shows one traversal through an already qualified CGUS for a declared teaching or comparison use. It does not define a demonstrative-slice `U.Kind`, and the token `DemonstrativeUnfoldingSlice@Context` does not identify one exact slice. A proposed seminar reference-scheme name must also resolve to an effective by-value scheme. These labels alone therefore supply no basis for a demonstrative-slice row, seminar SenseCell, Bridge or bounded-use claim.

Use *demonstrative walkthrough* as ordinary readable wording for a shown traversal when the sentence makes the exact slice clear. Keep *mantra* as bounded seminar or pattern-local recall wording when repetition and attention are the point. Neither expression creates a kind, episteme, scheme, cell, Bridge, row, or publication occurrence. `mantra move` remains E.10.MOVE Plain wording for an E.11.PUA practice-continuation description when such a description is shown; ordinary long and local mantras receive no F.17 row.

If a later use needs a durable public name, first recover one exact slice episteme under C.2.1 from its claim content, the qualified CGUS it concerns, and its effective scheme. F.18 may then record one naming settlement and F.17 may record one row after the ordinary gate. A second expression can require another cell under the same scheme and sense. Test for an F.9 Bridge when a use depends on a correspondence between different scheme-and-sense projections. For a claim of availability, identify the E.24.PUB expression, carrier and audience access for the selected row edition. Admission through an authorized public register may already supply them. Follow any further issue requirements of the actual publication arrangement.

#### F.17:12.4d - Bounded model-use structure public row

This row records the selected A.1.1/F.18 names for the dependent `U.Structure` specialization. A.1.1 separately governs the identity and membership of structure individuals and the obtaining of their relations; E.24.PUB governs availability of the row edition.

```text
UTSRowId: UTS.BoundedModelUseStructure.FPFCore.2026-07-25
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: R1.2-BoundedModelUse-Naming
Block: Architecture and model use
GovernedValueRef: BoundedModelUseStructure
GovernedValueKindRef: U.Kind
SubjectPatternLocator: A.1.1
UnifiedTechName: BoundedModelUseStructure
UnifiedPlainName: bounded context
NameCardRef: NC-BOUNDED-MODEL-USE-STRUCTURE
SenseCellRefs: SenseCell.BoundedModelUseStructure.FPFCore.2026-07-25
BridgeRefs: none; this row makes no semantic-correspondence or substitution claim
RowRationale: the governed value is the A.1.1 kind token; its admitted members are exactly the U.Structure individuals that satisfy the A.1.1/A.22 membership condition, and the selected names designate that organization of one model edition's governed applicability, actual use, and fixed-content expression coherence over exact admitted model-use holons, exact applied constraint claims, and the named frame; a claim scope or membership outcome is not an applied constraint by itself
AdmissibleUse: Core-facing designation of the A.1.1 dependent structure specialization and retrieval of the DDD plain term
BlockedUse: no generic context holon, no identity for a subsystem, team, claim scope, model episteme, description, or view, no relation occurrence, and no positive crossing-structure membership
RowEditionId: 2026-07-25
CurrentnessCondition: reopen when the A.1.1/A.22 membership or continuity rule, one of the three direct relation kinds, FPFCoreReferenceScheme, the NameCard, an exact applied constraint proposition or its use in selection, or the named bounded-model-use frame changes

SenseCell.BoundedModelUseStructure.FPFCore.2026-07-25:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: BoundedModelUseStructure-core
  LocalExpression: BoundedModelUseStructure
  LocalSenseClaim: the dependent U.Structure specialization selected over one exact model episteme, exact admitted model-use holons, obtaining applicability, actual-use, and fixed-content expression-coherence relations, exact applied constraint claims used by the selection judgment, and the named bounded-model-use frame; a claim scope participates only in its applicability relation unless a distinct constraint proposition refers to that scope or its membership predicate, and crossings belong only to a distinct A.22 structure over already identified bounded model-use structures
  senseFamily: BoundedModelUse
  NameCardRef: NC-BOUNDED-MODEL-USE-STRUCTURE
  LocalSenseBasisRelationRefs: LocalSenseBasisRelation.BoundedModelUseStructure.FPFCore.2026-07-25

LocalSenseBasisRelation.BoundedModelUseStructure.FPFCore.2026-07-25:
  localSenseCellRef: SenseCell(FPFCoreReferenceScheme, BoundedModelUseStructure-core)
  basisEpistemeRef: A.1.1

LocalSenseBasisRelationDescription.BoundedModelUseStructure.FPFCore.2026-07-25:
  entityOfConcernRef: LocalSenseBasisRelation.BoundedModelUseStructure.FPFCore.2026-07-25
  entityOfConcernKindRef: LocalSenseBasisRelation
  viewpointRef: FPFCoreReaderViewpoint
  claimGraph:
    supportedSenseClaim: BoundedModelUseStructure names the exact A.1.1/A.22 dependent structure specialization, with bounded context retained only as its Plain retrieval name
    admittedUseClaim: Core-facing designation and citation of that governed specialization
    nonAdmittedUseClaim: the name or row creates no structure, holon, context bearer, direct relation occurrence, crossing occurrence, view, representation, or publication event
  referenceScheme: FPFCoreReferenceScheme
  editionId: 2026-07-25
```

This row records `BoundedModelUseStructure` for public reuse; availability of its selected edition requires the separate E.24.PUB publication relations. A.22 retains `CrossContextRelationStructure` as a provisional local designator and governs when a positive structure member may be claimed. Any later naming settlement or public row must be established for its exact governed value under F.18 and the row gate.

#### F.17:12.4e - Three bounded-model-use direct relation-kind rows

These rows record the three A.1.1 relation-kind names used by E.24.UK. Each row makes one naming decision recoverable. A.1.1 separately defines the obtaining and reidentification tests for relation occurrences, and E.24.PUB governs availability of a selected row edition.

```text
UTSRowId: UTS.ModelApplicabilityRelation.FPFCore.2026-07-25
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: R1.2-BoundedModelUse-Naming
Block: Architecture and model use
GovernedValueRef: ModelApplicabilityRelation
GovernedValueKindRef: U.Kind
SubjectPatternLocator: A.1.1
UnifiedTechName: ModelApplicabilityRelation
UnifiedPlainName: this model applies to this holon within this claim scope
NameCardRef: NC-MODEL-APPLICABILITY-RELATION
SenseCellRefs: SenseCell.ModelApplicabilityRelation.FPFCore.2026-07-25
BridgeRefs: none; this row makes no semantic-correspondence or substitution claim
RowRationale: the governed value is the A.1.1 relation-kind token; its admitted instances are exactly the obtaining U.Relation occurrences that satisfy the A.1.1 applicability predicate and identity rule, and the selected names expose that relation while keeping A.2.6 scope membership, the derived interval, assertions, and the selected structure separate
AdmissibleUse: Core-facing designation of the A.1.1 relation kind, including A.2.6 claim-scope coordination and the E.24.UK bounded-model-use membership test
BlockedUse: no applicability occurrence from a name, model mention, shared label, scope row, assertion, interval, publication, or structure membership
RowEditionId: 2026-07-25
CurrentnessCondition: reopen when A.1.1 changes the participant kinds, predicate, scope alignment, model-scheme interpretation, temporal identity, NameCard, or named Core use

SenseCell.ModelApplicabilityRelation.FPFCore.2026-07-25:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: ModelApplicabilityRelation-core
  LocalExpression: ModelApplicabilityRelation
  LocalSenseClaim: the direct relation kind over one model episteme, one exact holon, and one participating claim scope; one exact relation occurrence obtains only when the A.1.1 applicability predicate is true and all other governing conditions hold
  senseFamily: ModelApplicability
  NameCardRef: NC-MODEL-APPLICABILITY-RELATION
  LocalSenseBasisRelationRefs: LocalSenseBasisRelation.ModelApplicabilityRelation.FPFCore.2026-07-25

LocalSenseBasisRelation.ModelApplicabilityRelation.FPFCore.2026-07-25:
  localSenseCellRef: SenseCell(FPFCoreReferenceScheme, ModelApplicabilityRelation-core)
  basisEpistemeRef: A.1.1

LocalSenseBasisRelationDescription.ModelApplicabilityRelation.FPFCore.2026-07-25:
  entityOfConcernRef: LocalSenseBasisRelation.ModelApplicabilityRelation.FPFCore.2026-07-25
  entityOfConcernKindRef: LocalSenseBasisRelation
  basisPublicationUnitRef: A.1.1:4.2 ModelApplicabilityRelation
  viewpointRef: FPFCoreReaderViewpoint
  claimGraph:
    supportedSenseClaim: ModelApplicabilityRelation names the exact A.1.1 relation kind rather than a scope-membership predicate, claim, record, or interval
    admittedUseClaim: Core-facing designation and citation of that governed relation kind
    nonAdmittedUseClaim: the name or row makes no applicability occurrence obtain and grants no selected-structure membership
  referenceScheme: FPFCoreReferenceScheme
  editionId: 2026-07-25
```

```text
UTSRowId: UTS.ModelUseRelation.FPFCore.2026-07-25
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: R1.2-BoundedModelUse-Naming
Block: Architecture and model use
GovernedValueRef: ModelUseRelation
GovernedValueKindRef: U.Kind
SubjectPatternLocator: A.1.1
UnifiedTechName: ModelUseRelation
UnifiedPlainName: this assignment's holder uses this model during this work concerning this holon
NameCardRef: NC-MODEL-USE-RELATION
SenseCellRefs: SenseCell.ModelUseRelation.FPFCore.2026-07-25
BridgeRefs: none; this row makes no semantic-correspondence or substitution claim
RowRationale: the governed value is the A.1.1 relation-kind token; its admitted instances are exactly the obtaining U.Relation occurrences that satisfy the A.1.1 actual-use predicate and identity rule, and the selected names expose that relation while keeping applicability, system-role assignment, performed Work, Method application, claims, and records separate
AdmissibleUse: Core-facing designation of the A.1.1 relation kind and its use in the E.24.UK bounded-model-use membership test
BlockedUse: no use occurrence from availability, access, mention, assignment alone, Work alone, method application, assertion, publication, or structure membership
RowEditionId: 2026-07-25
CurrentnessCondition: reopen when A.1.1 changes the participant kinds, the F.6 attribution condition for a row that expressly consumes it, actual-use predicate, actor derivation, maximal-continuous-use identity, NameCard, or named Core use

SenseCell.ModelUseRelation.FPFCore.2026-07-25:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: ModelUseRelation-core
  LocalExpression: ModelUseRelation
  LocalSenseClaim: the direct relation kind over one exact system-role-assignment occurrence, model episteme, performed Work occurrence, and use-locus holon; one exact relation occurrence obtains only when the A.1.1 actual-use predicate is true and all other governing conditions hold
  senseFamily: ModelUse
  NameCardRef: NC-MODEL-USE-RELATION
  LocalSenseBasisRelationRefs: LocalSenseBasisRelation.ModelUseRelation.FPFCore.2026-07-25

LocalSenseBasisRelation.ModelUseRelation.FPFCore.2026-07-25:
  localSenseCellRef: SenseCell(FPFCoreReferenceScheme, ModelUseRelation-core)
  basisEpistemeRef: A.1.1

LocalSenseBasisRelationDescription.ModelUseRelation.FPFCore.2026-07-25:
  entityOfConcernRef: LocalSenseBasisRelation.ModelUseRelation.FPFCore.2026-07-25
  entityOfConcernKindRef: LocalSenseBasisRelation
  basisPublicationUnitRef: A.1.1:4.2 ModelUseRelation
  viewpointRef: FPFCoreReaderViewpoint
  claimGraph:
    supportedSenseClaim: ModelUseRelation names the exact A.1.1 actual-use relation kind rather than applicability, availability, Work, assignment, method application, claim, or record
    admittedUseClaim: Core-facing designation and citation of that governed relation kind
    nonAdmittedUseClaim: the name or row makes no model-use occurrence obtain and grants no selected-structure membership
  referenceScheme: FPFCoreReferenceScheme
  editionId: 2026-07-25
```

```text
UTSRowId: UTS.ModelExpressionCoherenceRelation.FPFCore.2026-07-25
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: R1.2-BoundedModelUse-Naming
Block: Architecture and model use
GovernedValueRef: ModelExpressionCoherenceRelation
GovernedValueKindRef: U.Kind
SubjectPatternLocator: A.1.1
UnifiedTechName: ModelExpressionCoherenceRelation
UnifiedPlainName: this model content and this expression content satisfy this declared coherence criterion under this comparison scheme
NameCardRef: NC-MODEL-EXPRESSION-COHERENCE-RELATION
SenseCellRefs: SenseCell.ModelExpressionCoherenceRelation.FPFCore.2026-07-25
BridgeRefs: none; this designation makes no semantic-correspondence claim, and any Bridge needed for a particular coherence occurrence is a separately obtaining prerequisite named by that occurrence's predicate declaration
RowRationale: the governed value is the A.1.1 relation-kind token; its admitted instances are exactly the obtaining U.Relation occurrences that satisfy the A.1.1 coherence predicate and participant-determined identity rule, and the selected names expose fixed-content semantic coherence while keeping the local predicate value, maintenance, transformation, evaluation, result, evidence, and assertion separate
AdmissibleUse: Core-facing designation of the A.1.1 relation kind and its use in the E.24.UK bounded-model-use membership test
BlockedUse: no coherence occurrence from a label, predicate label, equal spelling, maintenance or evaluation Work, changed carrier, result episteme, evidence, assertion, publication, or structure membership
RowEditionId: 2026-07-25
CurrentnessCondition: reopen when A.1.1 changes the participant kinds, five-part predicate-value rule, interpretation branch, permitted loss, participant-determined identity, NameCard, or named Core use

SenseCell.ModelExpressionCoherenceRelation.FPFCore.2026-07-25:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: ModelExpressionCoherenceRelation-core
  LocalExpression: ModelExpressionCoherenceRelation
  LocalSenseClaim: the participant-determined direct relation kind over one model episteme, expression episteme, admitted five-part predicate value, and comparison scheme when an admissible interpretation branch exists and that predicate is true
  senseFamily: ModelExpressionCoherence
  NameCardRef: NC-MODEL-EXPRESSION-COHERENCE-RELATION
  LocalSenseBasisRelationRefs: LocalSenseBasisRelation.ModelExpressionCoherenceRelation.FPFCore.2026-07-25

LocalSenseBasisRelation.ModelExpressionCoherenceRelation.FPFCore.2026-07-25:
  localSenseCellRef: SenseCell(FPFCoreReferenceScheme, ModelExpressionCoherenceRelation-core)
  basisEpistemeRef: A.1.1

LocalSenseBasisRelationDescription.ModelExpressionCoherenceRelation.FPFCore.2026-07-25:
  entityOfConcernRef: LocalSenseBasisRelation.ModelExpressionCoherenceRelation.FPFCore.2026-07-25
  entityOfConcernKindRef: LocalSenseBasisRelation
  basisPublicationUnitRef: A.1.1:4.2 ModelExpressionCoherenceRelation
  viewpointRef: FPFCoreReaderViewpoint
  claimGraph:
    supportedSenseClaim: ModelExpressionCoherenceRelation names the exact A.1.1 relation kind rather than its predicate value, maintenance, transformation, evaluation, result, evidence, or assertion
    admittedUseClaim: Core-facing designation and citation of that governed relation kind
    nonAdmittedUseClaim: the name or row makes no coherence occurrence obtain, makes no predicate-value name available, and grants no selected-structure membership
  referenceScheme: FPFCoreReferenceScheme
  editionId: 2026-07-25
```

Do not create a public F.17 row for `ModelExpressionCoherencePredicate`: that label remains local to A.1.1 and names the five-part criterion ValueKind rather than any of the three relation kinds.

#### F.17:12.4f - Viewpoint, view, and conformance-relation public rows

The term sheet serves three different lookups. For the rules a description must follow, look up the name for the viewpoint. For the kind of description that meets those rules, look up the name for a view. To cite what has to hold between a particular description and a particular viewpoint, a reader needs the name of the conformance relation. The three rows identify the corresponding kinds. A judgement that a particular description qualifies also requires applying the rules to it. E.24.UK admits `U.Viewpoint` and `U.View` as same-individual dependent kinds under `U.Episteme`; E.17.0 defines their positive membership predicates and `EpistemeViewpointConformanceRelation`.

Stable Core citation and typed-reference use justify the rows. Retain the existing Tech designations under F.14 rather than creating a synonym family; establish membership, relation obtaining and publication through their separate governing rules.

The two existing dependent-kind designations use the following F.18 naming-settlement epistemes. They remain distinct from the E.24.UK admission results, the governed kinds, their members, every reference or designator, and the F.17 rows that cite them.

```text
NameCard:
  NameCardId: NameCard.U.Viewpoint.FPFPublic.2026-10-30
  GovernedValueRef: U.Viewpoint
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: E.17.0
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NameCard.U.Viewpoint.FPFPublic.2026-10-30.ClaimGraph — complete naming-settlement graph constituted by the claims designated below
  LocalSenseCellRef: SenseCell.U.Viewpoint.FPFCore.2026-10-30
  LocalSenseBasisRelationRef: LocalSenseBasisRelation.U.Viewpoint.FPFCore.2026-10-30
  TechLabel: U.Viewpoint
  PlainLabel: viewpoint
  CandidateSet: U.Viewpoint; ViewpointEpisteme; ViewpointConvention; ViewpointRecord; ViewpointStructure
  CandidateCoverage: dependent-kind, episteme, convention, record, and structure readings tested
  RejectedCandidates: ViewpointEpisteme hides the stable public kind name; ViewpointConvention can denote fixed claim content rather than P; ViewpointRecord adds a wrapper; ViewpointStructure names S rather than P; none is an alias
  SelectionRationale: retain the admitted Core Tech name and ordinary Plain retrieval word while the exact local-sense claim keeps P, S, references, and designators distinct
  DeclaredUse: Core-facing designation of the E.17.0 same-individual dependent kind and typed reference resolution to exact P
  NonAdmissibleUse: no P, S, kind membership, selection, Work, conformance, view membership, or publication follows from the card or labels
  BridgeRefs: none; this settlement makes no cross-local correspondence claim
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.U.Viewpoint.FPFCore.2026-08-02
  LineageEntries: ViewpointId remains only a designator of exact P; viewpointRef remains U.ViewpointRef and resolution grants no membership
  RefreshCondition: reopen when E.17.0 changes P's same-individual membership predicate, E.24.UK admission, exact reference typing, FPFCoreReferenceScheme, reader meaning, or public use
```

```text
NameCard:
  NameCardId: NameCard.U.View.FPFPublic.2026-08-02
  GovernedValueRef: U.View
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: E.17.0
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NameCard.U.View.FPFPublic.2026-08-02.ClaimGraph — complete naming-settlement graph constituted by the claims designated below
  LocalSenseCellRef: SenseCell.U.View.FPFCore.2026-08-02
  LocalSenseBasisRelationRef: LocalSenseBasisRelation.U.View.FPFCore.2026-08-02
  TechLabel: U.View
  PlainLabel: episteme conforming to an exact viewpoint
  CandidateSet: U.View; ViewEpisteme; ConformingEpisteme; ViewArtifact; PublishedView
  CandidateCoverage: dependent-kind, episteme, conformance, artifact, and publication readings tested
  RejectedCandidates: ViewEpisteme can look like a second individual; ConformingEpisteme drops the exact viewpoint relation; ViewArtifact collapses episteme with form or carrier; PublishedView makes availability look constitutive; none is an alias
  SelectionRationale: retain the admitted Core Tech name while the Plain label exposes that the same E gains membership only through exact E/P conformance
  DeclaredUse: Core-facing designation of the E.17.0 same-individual dependent kind and typed reference to an already conforming episteme
  NonAdmissibleUse: no membership from direct authoring, construction, query execution, transformation, selection, rendering, bundle, form, carrier, or publication
  BridgeRefs: none; this settlement makes no cross-local correspondence claim
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.U.View.FPFCore.2026-08-02
  LineageEntries: viewRef resolves exact E only after membership is independently current; view, diagram, face, form, and carrier readings remain separated
  RefreshCondition: reopen when E.17.0 changes E/P conformance, same-individual membership, E.24.UK admission, FPFCoreReferenceScheme, reader meaning, or public use
```

##### F.17:12.4f.1 - `U.Viewpoint`

```text
UTSRowId: UTS.U.Viewpoint.FPFCore.2026-08-02
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: R1.2-MultiView-Naming
Block: Multi-view describing
GovernedValueRef: U.Viewpoint
GovernedValueKindRef: U.Kind
SubjectPatternLocator: E.17.0
UnifiedTechName: U.Viewpoint
UnifiedPlainName: viewpoint
NameCardRef: NameCard.U.Viewpoint.FPFPublic.2026-10-30
SenseCellRefs: SenseCell.U.Viewpoint.FPFCore.2026-10-30
BridgeRefs: none; this row makes no semantic-correspondence or substitution claim
RowRationale: the governed value is the E.17.0/E.24.UK same-individual dependent kind. Each admitted member is an independently identified C.2.1 episteme P whose fixed ClaimGraph and effective ReferenceScheme satisfy the complete E.17.0 predicate. Its EntityOfConcern is the independently admitted target kind in the ordinary branch, or independently selected viewpoint-convention Structure S_viewpoint when that organization itself must be maintained. Admission result E24UK-AR-UVIEWPOINT-RG-01 remains a separate decision projection.
AdmissibleUse: Core-facing designation of the dependent kind and exact typing of a reference whose resolution yields an already admitted viewpoint episteme P
BlockedUse: no viewpoint membership, episteme identity, Structure selection, method, Work, conformance, View membership, authority, or publication from the row, name, ViewpointId, viewpointRef, NameCard, bundle position, selected S, form, or carrier
RowEditionId: 2026-10-30
CurrentnessCondition: reopen when E.17.0 changes P's C.2.1 discriminators, target-kind or conditional S EntityOfConcern, fixed target/concern/admitted-kind/conformance claims, effective ReferenceScheme, same-individual predicate, E.24.UK admission, NameCard, or typed-reference use
Notes: retain the exact field viewpointRef : U.ViewpointRef; under the effective scheme its resolution yields P, while ViewpointId only designates P and neither operation grants membership

SenseCell.U.Viewpoint.FPFCore.2026-10-30:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: U.Viewpoint-core-2026-10-30
  LocalExpression: U.Viewpoint
  LocalSenseClaim: the same-individual dependent kind of exact C.2.1 epistemes P whose exact EntityOfConcern is the independently admitted target kind, or independently selected viewpoint-convention Structure S_viewpoint when that organization itself must be maintained, and whose fixed claims identify the selected subject and state the exact target-kind criterion, stakeholder or audience referents when current, concerns, admitted episteme kinds, coverage, semantic-form, completeness, consistency, omission and conformance rules without circular View premises, and the describing-use frame and fixed applicability qualifiers
  senseFamily: MultiViewRecognition
  NameCardRef: NameCard.U.Viewpoint.FPFPublic.2026-10-30
  LocalSenseBasisRelationRefs: LocalSenseBasisRelation.U.Viewpoint.FPFCore.2026-10-30

LocalSenseBasisRelation.U.Viewpoint.FPFCore.2026-10-30:
  localSenseCellRef: SenseCell(FPFCoreReferenceScheme, U.Viewpoint-core-2026-10-30)
  basisEpistemeRef: E.17.0

LocalSenseBasisRelationDescription.U.Viewpoint.FPFCore.2026-10-30:
  entityOfConcernRef: LocalSenseBasisRelation.U.Viewpoint.FPFCore.2026-10-30
  entityOfConcernKindRef: LocalSenseBasisRelation
  basisPublicationUnitRef: E.17.0:4.2,4.6.1-4.6.4
  viewpointRef: FPFCoreReaderViewpoint
  claimGraph:
    supportedSenseClaim: U.Viewpoint names the kind whose members are the same epistemes P identified under C.2.1 when the target-kind or conditional S EntityOfConcern and fixed convention claims satisfy E.17.0
    admittedUseClaim: Core-facing designation, exact U.ViewpointRef typing, and retrieval of the direct membership rule
    nonAdmittedUseClaim: the basis relation, cell, NameCard, row, identifier, reference, Structure, bundle, or publication grants no membership
  referenceScheme: FPFCoreReferenceScheme
  editionId: 2026-10-30
```

##### F.17:12.4f.2 - `U.View`

```text
UTSRowId: UTS.U.View.FPFCore.2026-08-02
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: R1.2-MultiView-Naming
Block: Multi-view describing
GovernedValueRef: U.View
GovernedValueKindRef: U.Kind
SubjectPatternLocator: E.17.0
UnifiedTechName: U.View
UnifiedPlainName: episteme conforming to an exact viewpoint
NameCardRef: NameCard.U.View.FPFPublic.2026-08-02
SenseCellRefs: SenseCell.U.View.FPFCore.2026-08-02
BridgeRefs: none; this row makes no semantic-correspondence or substitution claim
RowRationale: the governed value is the E.17.0/E.24.UK same-individual dependent-kind token, not candidate episteme E, viewpoint P, conformance occurrence, reference, form, or carrier; an admitted member is the same exact C.2.1 episteme E only when EpistemeViewpointConformanceRelation(E,P) obtains for at least one exact admitted P; one unchanged E may conform to several viewpoint editions through distinct pair-determined occurrences while remaining one episteme; admission result E24UK-AR-UVIEW-RG-01 remains a separate decision projection
AdmissibleUse: Core-facing designation of the dependent kind and exact typing of U.ViewRef values that resolve already conforming epistemes
BlockedUse: no View membership, episteme identity, conformance occurrence, adequacy, authority, or publication from the row, name, viewRef, NameCard, direct authoring, A.6.3 construction, query execution, transformation, evaluation, selection, bundling, rendering, audience, form, carrier, or publication
RowEditionId: 2026-10-30
CurrentnessCondition: reopen when E.17.0 changes candidate-episteme identity, the exact conformance predicate or pair-determined occurrence rule, same-individual membership, E.24.UK admission, NameCard, FPFCoreReferenceScheme, or typed-reference use
Notes: construction history and publication availability remain separately governed; neither creates membership, and no second View individual wraps E

SenseCell.U.View.FPFCore.2026-08-02:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: U.View-core
  LocalExpression: U.View
  LocalSenseClaim: the same-individual dependent kind of exact C.2.1 epistemes E for which at least one direct EpistemeViewpointConformanceRelation(E,P) occurrence obtains to an exact admitted viewpoint episteme P; E remains the same individual and construction, selection, use, representation, and publication remain non-constitutive
  senseFamily: MultiViewRecognition
  NameCardRef: NameCard.U.View.FPFPublic.2026-08-02
  LocalSenseBasisRelationRefs: LocalSenseBasisRelation.U.View.FPFCore.2026-08-02

LocalSenseBasisRelation.U.View.FPFCore.2026-08-02:
  localSenseCellRef: SenseCell(FPFCoreReferenceScheme, U.View-core)
  basisEpistemeRef: E.17.0

LocalSenseBasisRelationDescription.U.View.FPFCore.2026-08-02:
  entityOfConcernRef: LocalSenseBasisRelation.U.View.FPFCore.2026-08-02
  entityOfConcernKindRef: LocalSenseBasisRelation
  basisPublicationUnitRef: E.17.0:4.4-4.5
  viewpointRef: FPFCoreReaderViewpoint
  claimGraph:
    supportedSenseClaim: U.View names the kind whose members are the same epistemes E when exact E/P conformance obtains; membership introduces no generated or published wrapper
    admittedUseClaim: Core-facing designation, exact U.ViewRef typing, and retrieval of the direct membership rule
    nonAdmittedUseClaim: the basis relation, cell, NameCard, row, reference, construction, evaluation, form, carrier, or publication grants no membership
  referenceScheme: FPFCoreReferenceScheme
  editionId: 2026-10-30
```


##### F.17:12.4f.3 - `EpistemeViewpointConformanceRelation`

```text
UTSRowId: UTS.EpistemeViewpointConformanceRelation.FPFCore.2026-08-02
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: R1.2-MultiView-Naming
Block: Multi-view describing
GovernedValueRef: EpistemeViewpointConformanceRelation
GovernedValueKindRef: U.Kind
SubjectPatternLocator: E.17.0
UnifiedTechName: EpistemeViewpointConformanceRelation
UnifiedPlainName: the episteme conforms to this exact viewpoint
NameCardRef: NameCard.EpistemeViewpointConformanceRelation.FPFPublic
SenseCellRefs: SenseCell.EpistemeViewpointConformanceRelation.FPFCore.2026-08-02
BridgeRefs: none; this row makes no semantic-correspondence or substitution claim
RowRationale: the governed value is E.17.0's direct relation-kind token, not its RelationSignature, either participant, a reference, occurrence, assertion, evaluation result, NameCard, or row; each positive occurrence has exactly candidate episteme E and admitted viewpoint episteme P as participants and is pair-determined by <E,P>; it obtains only when E's C.2.1 EntityOfConcern satisfies P's exact target-kind criterion, E has an independently admitted episteme kind allowed by P without circular U.View use, and E's fixed content under its effective scheme satisfies P's fixed concern-coverage, semantic-form, completeness, consistency, omission, and loss rules
AdmissibleUse: Core-facing designation of the direct relation kind, exact RelationSignature lookup, and readable E/P conformance claims under E.17.0
BlockedUse: no conformance occurrence, U.View membership, adequacy, truth, authority, or publication from the row, name, NameCard, signature, SlotSpecs, viewpointRef, ViewpointId, participant fillers, assertion, evidence, evaluation Work, result, construction, query, rendering, form, carrier, or publication
RowEditionId: 2026-08-02
CurrentnessCondition: reopen when E.17.0 changes either participant kind, the target/admitted-kind/content predicate, pair-determined positive occurrence identity, RelationSignature, complete NameCard, FPFCoreReferenceScheme, or named Core use
Notes: `EpistemeViewpointConformanceRelationSignature` is the E.17.0 declaration episteme whose exact EntityOfConcern is `EpistemeViewpointConformanceRelation`; A.6.0 independently gives that same individual `U.Signature` membership and relation-facing `RelationSignature` use, with `CandidateEpistemeSlot : U.EpistemeRef` and `ViewpointEpistemeSlot : U.ViewpointRef`; retain the exact consumer field `viewpointRef : U.ViewpointRef`, whose resolution yields P but proves no conformance

SenseCell.EpistemeViewpointConformanceRelation.FPFCore.2026-08-02:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: EpistemeViewpointConformanceRelation-core
  LocalExpression: EpistemeViewpointConformanceRelation
  LocalSenseClaim: the direct two-participant relation kind whose exact positive occurrence is pair-determined by one independently identified candidate episteme E and one independently admitted viewpoint episteme P and whose E.17.0 predicate tests E's exact EntityOfConcern kind, independently admitted episteme kind, fixed claim content, effective scheme, and satisfaction of P's fixed coverage, semantic-form, completeness, consistency, omission, and loss rules
  senseFamily: MultiViewConformance
  NameCardRef: NameCard.EpistemeViewpointConformanceRelation.FPFPublic
  LocalSenseBasisRelationRefs: LocalSenseBasisRelation.EpistemeViewpointConformanceRelation.FPFCore.2026-08-02

LocalSenseBasisRelation.EpistemeViewpointConformanceRelation.FPFCore.2026-08-02:
  localSenseCellRef: SenseCell(FPFCoreReferenceScheme, EpistemeViewpointConformanceRelation-core)
  basisEpistemeRef: E.17.0

LocalSenseBasisRelationDescription.EpistemeViewpointConformanceRelation.FPFCore.2026-08-02:
  entityOfConcernRef: LocalSenseBasisRelation.EpistemeViewpointConformanceRelation.FPFCore.2026-08-02
  entityOfConcernKindRef: LocalSenseBasisRelation
  basisPublicationUnitRef: E.17.0:4.4-4.4.1
  viewpointRef: FPFCoreReaderViewpoint
  claimGraph:
    supportedSenseClaim: EpistemeViewpointConformanceRelation names the exact E.17.0 direct kind rather than its signature, participant references, assertion, evaluation, result, or dependent View membership
    admittedUseClaim: Core-facing designation, exact signature lookup, and readable reference to the direct relation kind
    nonAdmittedUseClaim: the basis relation, cell, NameCard, row, signature, references, evaluation, construction, or publication makes no occurrence obtain and grants no U.View membership
  referenceScheme: FPFCoreReferenceScheme
  editionId: 2026-08-02
```

Each row retains its C.2.1 episteme identity and refers separately to the governed value, naming decision and local sense. The displayed fields preserve the distinct designators, references and relation occurrences. When readers need access to a selected row edition, recover the E.24.PUB expression, bearing and publication occurrences outside the row; displaying this block alone does not establish them.

#### F.17:12.4g - Make a settled row available only through a separate publication operation?

In a shared register, one authorized entry may both admit a term row under the naming rule and make it available to the group. If the register is private or a separate release is required, establish the additional access or issuance the audience needs.

For the settled row, establish the governed value, its lexical classification, the reference scheme's selected name and permitted scope, and the intended use under F.18 and the F.17 row gate. An unresolved input leaves naming work to do. For availability, establish under E.24.PUB how the selected edition reaches its audience through an expression and carrier. Identify conformance to a reusable form when the use relies on it.

A NameCard, scheme-sense cell, basis relation, row reference, or E.24.PUB occurrence substitutes for none of those decisions. Keep predicate definition, actual use, basis analysis, naming settlement, row admission, and downstream availability separate.

#### F.17:12.4h - Role-Precision Core Rows

These eight rows expose the F.18 designation pairs for Core citation. Each names one value defined or constrained by its subject pattern and uses one `FPFCoreReferenceScheme` sense cell. Its currentness depends on that value and subject-pattern rule, the E.10 token classification and allowed-use rule it consumes, its exact NameCard, sense cell and cited use.

```text
UTSRowId: UTS.U.SystemRoleAssignment.FPFCore.2026-08-09
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: RoleOntologyAndWordingPrecision.2026-08-09
Block: System-role assignments and kind-use precision
GovernedValueRef: U.SystemRoleAssignment
GovernedValueKindRef: U.Kind
SubjectPatternLocator: A.2.1
UnifiedTechName: U.SystemRoleAssignment
UnifiedPlainName: assignment to a system role
NameCardRef: NC-U-SYSTEM-ROLE-ASSIGNMENT
SenseCellRefs: SenseCell.U.SystemRoleAssignment.FPFCore.2026-08-09
BridgeRefs: none
RowRationale: both designations name the direct assignment family whose species relate an independently admitted system to one exact local system-role kind
AdmissibleUse: Core-facing citation of the family and exact directly declared species
BlockedUse: no kind, record, field, occurrence, authority, responsibility, or Work follows from this row
RowEditionId: 2026-08-09
CurrentnessCondition: reopen when A.2.1, the exact NameCard, FPFCoreReferenceScheme or sense cell, E.10:7.5b classification or allowed-use rule for U.SystemRoleAssignment, or the cited use changes

UTSRowId: UTS.KindUseAdaptationDeclaration.FPFCore.2026-08-09
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: RoleOntologyAndWordingPrecision.2026-08-09
Block: System-role assignments and kind-use precision
GovernedValueRef: KindUseAdaptationDeclaration
GovernedValueKindRef: U.Kind
SubjectPatternLocator: C.3.4
UnifiedTechName: KindUseAdaptationDeclaration
UnifiedPlainName: declaration of a local use of a kind
NameCardRef: NC-KIND-USE-ADAPTATION-DECLARATION
SenseCellRefs: SenseCell.KindUseAdaptationDeclaration.FPFCore.2026-08-09
BridgeRefs: none
RowRationale: both designations name the C.3.4 declaration-episteme family; each member pins one exact base kind and signature edition, one receiving use, its constraints or vocabulary bindings, definedness, and intended guard use
AdmissibleUse: Core-facing citation of the C.3.4 declaration family
BlockedUse: no kind, assignment, scope, profile, system role, guard decision, or judgment follows from this row
RowEditionId: 2026-08-09
CurrentnessCondition: reopen when C.3.4, the exact NameCard, FPFCoreReferenceScheme or sense cell, E.10:7.5b classification or allowed-use rule for KindUseAdaptationDeclaration, or the cited use changes

UTSRowId: UTS.KindUseAdaptationCorrespondenceDeclaration.FPFCore.2026-08-09
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: RoleOntologyAndWordingPrecision.2026-08-09
Block: System-role assignments and kind-use precision
GovernedValueRef: KindUseAdaptationCorrespondenceDeclaration
GovernedValueKindRef: U.Kind
SubjectPatternLocator: C.3.4
UnifiedTechName: KindUseAdaptationCorrespondenceDeclaration
UnifiedPlainName: declaration of how two local ways of using kinds correspond and what is lost
NameCardRef: NC-KIND-USE-ADAPTATION-CORRESPONDENCE-DECLARATION
SenseCellRefs: SenseCell.KindUseAdaptationCorrespondenceDeclaration.FPFCore.2026-08-09
BridgeRefs: none
RowRationale: both designations name the C.3.4 correspondence-declaration family; each member states deterministic correspondence and loss between two exact adaptation declarations
AdmissibleUse: Core-facing citation of the C.3.4 correspondence-declaration family
BlockedUse: no F.9 Bridge, executable adapter, mapping Method, representation correspondence, assignment, or target truth follows from this row
RowEditionId: 2026-08-09
CurrentnessCondition: reopen when C.3.4, the exact NameCard, FPFCoreReferenceScheme or sense cell, E.10:7.5b classification or allowed-use rule for KindUseAdaptationCorrespondenceDeclaration, or the cited use changes

UTSRowId: UTS.KindUseAdaptationJudgment.FPFCore.2026-08-09
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: RoleOntologyAndWordingPrecision.2026-08-09
Block: System-role assignments and kind-use precision
GovernedValueRef: KindUseAdaptationJudgment
GovernedValueKindRef: U.Kind
SubjectPatternLocator: C.3.4
UnifiedTechName: KindUseAdaptationJudgment
UnifiedPlainName: judgment of whether a candidate fits a local use of a kind
NameCardRef: NC-KIND-USE-ADAPTATION-JUDGMENT
SenseCellRefs: SenseCell.KindUseAdaptationJudgment.FPFCore.2026-08-09
BridgeRefs: none
RowRationale: both designations name the C.3.4 judgment family; each member is the true, false, or unknown result for one candidate under pinned base-kind, signature, declaration-edition, and slice inputs
AdmissibleUse: Core-facing citation of the C.3.4 judgment family
BlockedUse: no declaration, candidate, guard disposition, evidence result, or kind membership follows from this row
RowEditionId: 2026-08-09
CurrentnessCondition: reopen when C.3.4, the exact NameCard, FPFCoreReferenceScheme or sense cell, E.10:7.5b classification or allowed-use rule for KindUseAdaptationJudgment, or the cited use changes
Notes: J_kindUse remains declaration-local notation and receives no row

UTSRowId: UTS.SystemRoleKindDescription.FPFCore.2026-08-09
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: RoleOntologyAndWordingPrecision.2026-08-09
Block: System-role assignments and kind-use precision
GovernedValueRef: SystemRoleKindDescription
GovernedValueKindRef: U.Kind
SubjectPatternLocator: F.4
UnifiedTechName: SystemRoleKindDescription
UnifiedPlainName: description of a system-role kind
NameCardRef: NC-SYSTEM-ROLE-KIND-DESCRIPTION
SenseCellRefs: SenseCell.SystemRoleKindDescription.FPFCore.2026-08-09
BridgeRefs: none
RowRationale: both designations name the F.4 description-episteme construction; each member has one exact local system-role kind as its EntityOfConcern
AdmissibleUse: Core-facing citation of the F.4 description-episteme construction
BlockedUse: no described kind, assignment, NameCard, row, publication form, or carrier follows from this row
RowEditionId: 2026-08-09
CurrentnessCondition: reopen when F.4, the exact NameCard, FPFCoreReferenceScheme or sense cell, E.10:7.5b classification or allowed-use rule for SystemRoleKindDescription, or the cited use changes

UTSRowId: UTS.SystemRoleAssignmentStateRelation.FPFCore.2026-08-09
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: RoleOntologyAndWordingPrecision.2026-08-09
Block: System-role assignments and kind-use precision
GovernedValueRef: SystemRoleAssignmentStateRelation
GovernedValueKindRef: U.Kind
SubjectPatternLocator: A.2.5
UnifiedTechName: SystemRoleAssignmentStateRelation
UnifiedPlainName: this assignment to a system role satisfies this state condition
NameCardRef: NC-SYSTEM-ROLE-ASSIGNMENT-STATE-RELATION
SenseCellRefs: SenseCell.SystemRoleAssignmentStateRelation.FPFCore.2026-08-09
BridgeRefs: none
RowRationale: both designations name the A.2.5 direct relation kind; each obtaining occurrence relates one exact U.SystemRoleAssignment occurrence and one by-value SystemRoleAssignmentStatePredicate
AdmissibleUse: Core-facing citation of the A.2.5 direct relation kind
BlockedUse: no state assertion, displayed status, predicate value, assignment, or obtaining occurrence follows from this row
RowEditionId: 2026-08-09
CurrentnessCondition: reopen when A.2.5, the exact NameCard, FPFCoreReferenceScheme or sense cell, E.10:7.5b classification or allowed-use rule for SystemRoleAssignmentStateRelation, or the cited use changes

UTSRowId: UTS.SystemRoleAssignmentStatePredicate.FPFCore.2026-08-09
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: RoleOntologyAndWordingPrecision.2026-08-09
Block: System-role assignments and kind-use precision
GovernedValueRef: SystemRoleAssignmentStatePredicate
GovernedValueKindRef: U.Kind
SubjectPatternLocator: A.2.5
UnifiedTechName: SystemRoleAssignmentStatePredicate
UnifiedPlainName: state condition for an assignment to a system role
NameCardRef: NC-SYSTEM-ROLE-ASSIGNMENT-STATE-PREDICATE
SenseCellRefs: SenseCell.SystemRoleAssignmentStatePredicate.FPFCore.2026-08-09
BridgeRefs: none
RowRationale: both designations name the predicate-value family whose members state truth conditions over exact system-role assignments
AdmissibleUse: Core-facing citation of the A.2.5 predicate-value family
BlockedUse: no relation occurrence, assertion, displayed result, state label, or assignment follows from this row
RowEditionId: 2026-08-09
CurrentnessCondition: reopen when A.2.5, the exact NameCard, FPFCoreReferenceScheme or sense cell, E.10:7.5b classification or allowed-use rule for SystemRoleAssignmentStatePredicate, or the cited use changes

UTSRowId: UTS.SystemRoleKindRelationStructure.FPFCore.2026-08-09
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: RoleOntologyAndWordingPrecision.2026-08-09
Block: System-role assignments and kind-use precision
GovernedValueRef: SystemRoleKindRelationStructure
GovernedValueKindRef: U.Kind
SubjectPatternLocator: A.2.7
UnifiedTechName: SystemRoleKindRelationStructure
UnifiedPlainName: structure of relations among system-role kinds
NameCardRef: NC-SYSTEM-ROLE-KIND-RELATION-STRUCTURE
SenseCellRefs: SenseCell.SystemRoleKindRelationStructure.FPFCore.2026-08-09
BridgeRefs: none
RowRationale: both designations name the relation-defined kind specified by A.2.7; each member is a selected U.Structure, not the kind itself
AdmissibleUse: Core-facing designation of that A.2.7 kind; one selected member must instead be identified by its exact kind constituents, selected obtaining relation occurrences, applied constraints, and named selection-use frame
BlockedUse: no new root kind, selected structure instance, assignment configuration, taxonomy episteme, graph, table, or system collection follows from this row
RowEditionId: 2026-08-09
CurrentnessCondition: reopen when A.2.7, the exact NameCard, FPFCoreReferenceScheme or sense cell, E.10:7.5b classification or allowed-use rule for SystemRoleKindRelationStructure, or the cited use changes
```

The rows use these exact scheme-based sense cells; the cells name no additional value and require no Bridge merely because both Tech and Plain designations exist.

```text
SenseCell.U.SystemRoleAssignment.FPFCore.2026-08-09:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: U.SystemRoleAssignment-core
  LocalExpression: U.SystemRoleAssignment
  LocalSenseClaim: the family of assignments in which each occurrence belongs to a declared species, relates an admitted System to one local system-role kind, and includes only the other participants required by that species
  NameCardRef: NC-U-SYSTEM-ROLE-ASSIGNMENT

SenseCell.KindUseAdaptationDeclaration.FPFCore.2026-08-09:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: KindUseAdaptationDeclaration-core
  LocalExpression: KindUseAdaptationDeclaration
  LocalSenseClaim: a C.2.1 declaration episteme that pins the base kind and signature edition, receiving use, constraints or vocabulary bindings, definedness, and intended guard use
  NameCardRef: NC-KIND-USE-ADAPTATION-DECLARATION

SenseCell.KindUseAdaptationCorrespondenceDeclaration.FPFCore.2026-08-09:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: KindUseAdaptationCorrespondenceDeclaration-core
  LocalExpression: KindUseAdaptationCorrespondenceDeclaration
  LocalSenseClaim: a C.2.1 declaration episteme stating deterministic correspondence and loss between two exact KindUseAdaptationDeclaration values; it creates no Bridge, execution, representation correspondence, or target truth
  NameCardRef: NC-KIND-USE-ADAPTATION-CORRESPONDENCE-DECLARATION

SenseCell.KindUseAdaptationJudgment.FPFCore.2026-08-09:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: KindUseAdaptationJudgment-core
  LocalExpression: KindUseAdaptationJudgment
  LocalSenseClaim: the true, false, or unknown result for one candidate under a pinned base kind, signature edition, adaptation-declaration edition, and slice; it is not the declaration, guard disposition, or evidence
  NameCardRef: NC-KIND-USE-ADAPTATION-JUDGMENT

SenseCell.SystemRoleKindDescription.FPFCore.2026-08-09:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: SystemRoleKindDescription-core
  LocalExpression: SystemRoleKindDescription
  LocalSenseClaim: an F.4 description episteme whose exact EntityOfConcern is one local system-role kind
  NameCardRef: NC-SYSTEM-ROLE-KIND-DESCRIPTION

SenseCell.SystemRoleAssignmentStateRelation.FPFCore.2026-08-09:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: SystemRoleAssignmentStateRelation-core
  LocalExpression: SystemRoleAssignmentStateRelation
  LocalSenseClaim: the direct relation kind whose obtaining occurrences relate one exact U.SystemRoleAssignment occurrence to one by-value SystemRoleAssignmentStatePredicate
  NameCardRef: NC-SYSTEM-ROLE-ASSIGNMENT-STATE-RELATION

SenseCell.SystemRoleAssignmentStatePredicate.FPFCore.2026-08-09:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: SystemRoleAssignmentStatePredicate-core
  LocalExpression: SystemRoleAssignmentStatePredicate
  LocalSenseClaim: the predicate-value family whose members state truth conditions over exact system-role assignments; it is not an assertion, displayed result, or obtaining relation
  NameCardRef: NC-SYSTEM-ROLE-ASSIGNMENT-STATE-PREDICATE

SenseCell.SystemRoleKindRelationStructure.FPFCore.2026-08-09:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: SystemRoleKindRelationStructure-core
  LocalExpression: SystemRoleKindRelationStructure
  LocalSenseClaim: the A.2.7 relation-defined kind of selected structures; each member is a U.Structure with exact system-role-kind constituents, selected obtaining relation occurrences, applied constraints, and one named selection-use frame; this cell names the kind, not one member, assignment configuration, taxonomy episteme, or system collection
  NameCardRef: NC-SYSTEM-ROLE-KIND-RELATION-STRUCTURE
```

#### F.17:12.4i - Architectural Reference term row

This row makes the F.18:4.2e settlement reusable for the architectural-reference form already governed by E.4, E.11.PFP and E.11.DSG. The governed value is the functional publication-unit form, not a newly minted root kind.

A single row is useful because the same function is cited across these rules and applied at framework, Suite and Library levels. The row identifies that function without identifying all its instances as one publication.

```text
UTSRowId: UTS.ArchitecturalReference.FPFCore.2026-10-12
ReferenceScheme: FPFCoreReferenceScheme
UnificationThreadId: ArchitecturalReferenceNaming.2026-10-12
Block: Public account of a method language
GovernedValueRef: E.4:4.1 architectural-reference publication-unit form
GovernedValueKindRef: U.Kind
SubjectPatternLocator: E.4:4.1; E.11.PFP:4.7; E.11.DSG
UnifiedTechName: ArchitecturalReference
UnifiedPlainName: architectural reference
NameCardRef: NC-ARCHITECTURAL-REFERENCE
SenseCellRefs: SenseCell.ArchitecturalReference.FPFCore.2026-10-12
BridgeRefs: none
RowRationale: both designations name the public account of a named method language's architecture, connections, reasons and shared explanation; embedded and separate carriage are alternatives for the same function, and useful question-led entries return to the full Methods without limiting the whole account to short answers
AdmissibleUse: Core-facing designation of this functional form and full public titles of the form <name of the explained whole> Architectural Reference; a shorter mention is sufficient when the whole is unambiguous
BlockedUse: the row establishes no disciplinary composition, composite Method, independent product series, edition admission, publication occurrence, availability, maintenance or source authority; it neither supplies an unwritten Method nor turns an account into another framework or teaching Guide
Notes: DPFSuiteReference and its earlier sense cell designate the narrower cross-DPF answer-publication sense, not this broader governed value; no EpistemeEditionRelation or F.9 Bridge is asserted from shared wording, section placement or carrier
RowEditionId: 2026-10-12
CurrentnessCondition: reopen when E.4, E.11.PFP or E.11.DSG changes the function, public content, assembly-level or product boundary, or title rule; when the exact NameCard, FPFCoreReferenceScheme, sense cell or selected use changes; or when readers repeatedly recover a different function

SenseCell.ArchitecturalReference.FPFCore.2026-10-12:
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseId: ArchitecturalReference-core
  LocalExpression: ArchitecturalReference
  LocalSenseClaim: the E.4/E.11.PFP/E.11.DSG functional form of a public account explaining a named method language's architecture, connections, rationale and shared conditions, embedded or separately carried with the language it explains, with useful entries and returns to full constituent explanations; naming the form establishes no disciplinary parthood, composite Method, independent product series, publication, availability or maintenance
  NameCardRef: NC-ARCHITECTURAL-REFERENCE
```

For example, *FPF Library Architectural Reference* and *Engineering Suite Architectural Reference* identify different explained wholes. An embedded *Method Engineering Principle Framework Architectural Reference* performs the same function for that framework. Whether the account is independently managed depends on its use and change boundary. Its title alone does not decide this. The row makes the designation recoverable, while E.24.PUB separately governs any publication of this row or a particular architectural reference.

#### F.17:12.6 - Model-comparison direction and level rows

Use these three rows to cite model refinement, its converse and the levels established by comparing models. B.5.MR gives the tests for the two model relations. The level row gives both directional readings of one order used in project documents and teaching.

In the shared ReferenceScheme a model's completions satisfy its assertions. The inquiry and its interpretation determine the answer read from each completion, including probability claims when relevant. When language or detail differs, show how to read any admissible completion of C in the terms of A while preserving its answer to the inquiry. C refines A when at least one completion of C exists and every completion of C so read satisfies A under that interpretation. A is then an abstraction of C. Strictness requires an answer that A admits and C excludes. Within a chain established by this test, models with the same answers share a level for that inquiry. Models on different branches can give the same answer while imposing incompatible constraints.

For each row, `UnificationThreadId` is `ModelComparisonDirections`, `GovernedValueKindRef` is `U.Kind` and `ReferenceScheme` has the value given above. The stable row designators are retained. `RowEditionId` for this edition is `2026-11-18`. Each sense cell gives its expression and local sense under the shared scheme.

```text
UTSRowId: UTS.ModelRefinement.2026-11-16
GovernedValueRef: B.5.MR:4.2 refinement relation kind
SubjectPatternLocator: B.5.MR:4.1–4.2
UnifiedTechName: model refinement
NameCardRef: NC-MODEL-REFINEMENT
SenseCellRefs: SenseCell.ModelRefinement.2026-11-18
RowRationale: retain the specification-theory designation while making feasibility, interpretation and the converse recoverable
AdmissibleUse: cite C's feasible preservation of A for the named inquiry, including equality; use more concrete only with strictness
BlockedUse: the name alone establishes neither higher empirical accuracy nor a strict difference
CurrentnessCondition: reopen on changed predicate, interpretation, NameCard, cell or repeated confusion between refinement and accuracy

SenseCell.ModelRefinement.2026-11-18:
  LocalExpression: model refinement
  LocalSenseClaim: C refines A for inquiry Q under interpretation I exactly when at least one completion of C exists and every completion of C satisfies A under I; strictness additionally excludes an answer of A distinguishable for Q

UTSRowId: UTS.ModelAbstraction.2026-11-16
GovernedValueRef: B.5.MR:4.2 abstraction relation kind
SubjectPatternLocator: B.5.MR:4.2; B.5.MR:4.2.2
UnifiedTechName: model abstraction
NameCardRef: NC-MODEL-ABSTRACTION
SenseCellRefs: SenseCell.ModelAbstraction.2026-11-18
RowRationale: give the converse comparison a durable name while keeping model construction separate
AdmissibleUse: cite A as an abstraction of C under the same inquiry and interpretation by establishing that C refines A
BlockedUse: the name supplies no unique inverse construction and does not validate a wider empirical claim
CurrentnessCondition: reopen on changed predicate, interpretation, NameCard, cell or confusion between the relation and omitted visible detail

SenseCell.ModelAbstraction.2026-11-18:
  LocalExpression: model abstraction
  LocalSenseClaim: A is an abstraction of C for inquiry Q under interpretation I exactly when C refines A for Q under I. Calling A more abstract than C requires strictness for Q.

UTSRowId: UTS.ModelAbstractionLevel.2026-11-16
GovernedValueRef: B.5.MR:4.3 inquiry-relative level of model abstraction
SubjectPatternLocator: B.5.MR:4.2–4.3
UnifiedTechName: level of model abstraction
NameCardRef: NC-MODEL-ABSTRACTION-LEVEL
SenseCellRefs: SenseCell.ModelAbstractionLevel.2026-11-18, SenseCell.ModelRefinementLevel.2026-11-18
RowRationale: name the ordered levels in both directions so the reader can identify which models are compared and what follows from the comparison
AdmissibleUse: read L0 towards L4 as levels of model abstraction and L4 towards L0 as levels of model refinement in an established application chain. Use intermediate levels where the comparison warrants them.
BlockedUse: a level name alone establishes neither preservation nor a strict difference for the inquiry
CurrentnessCondition: reopen on changed comparison, NameCard, cell or repeated use as a global rank

SenseCell.ModelAbstractionLevel.2026-11-18:
  LocalExpression: level of model abstraction
  LocalSenseClaim: level in an established refinement chain read towards a model that allows an answer the other model excludes for Q under I. Successive models with the same answers share a level for Q.

SenseCell.ModelRefinementLevel.2026-11-18:
  LocalExpression: level of model refinement
  LocalSenseClaim: the same order read towards a model that excludes a previously admissible answer for Q under I. Successive models with the same answers share a level for Q.
```

For a source that says “level”, “scale” or “layer”, use these model rows when it compares models for one inquiry. Library.Reference:6.2.2 gives the companion F.17 rows for the composition of each kind of holon, functional layers, measurement scales and the scope kinds of USM. A diagram of a method can group operations by function and also show which submethods the method includes. Record each relation on its own grounds. To recover the range of a speaker's “all” before choosing a row, use C.39.QR:4.1.1.

Start with the term sheet when tracing a name to its meaning. The rows cite no F.9 Bridge between distinct local meanings. Where a proposed name sends the reader to a different drawing, task or model, compare the candidates in complete instructions under F.18. Bring the selected name and its meaning back to the sheet. A citation to the same meaning can survive a change of ordinary wording. When another writer needs to distinguish the whole scheme from one position in it, give the two meanings separate rows. For example, a causal ladder and its interventional rung support different references. A particular question is an occupant of that rung. Library.Reference:6.2.2 records the qualified protocol, deployment, causal, rank and degree senses. Use C.29.PO:4.3.1 to compose a passage across them. For an expression such as “at the scale of a submethod”, cite the position and the Method relation separately when both matter. In the sentence itself give both participants their kinds and state the relation. C.39.SA:4.3 shows how an L2 assertion can retain the L3 typing. For a refinement claim compare models for the same inquiry under B.5.MR. For an architectural claim about coverage, use C.39.SA:4.2 to establish the cases the promise covers.

The adjective *scaleless* has several uses in Library.Reference:6.2.2. Cite the row for cross-scale reasoning when the argument explains how a constraint or effect at one scale matters at another (C.39.SA:4.1). Cite scale invariance when a relation keeps its form under a specified physical transformation in a stated regime (C.29.PO:4.4).

When citing a change within one order or between structures, identify what the practitioner follows. [Library.Reference:7.3.2](https://fpf.tools/Library.Reference:7.3.2) distinguishes reasoning across structures, reasoning with several structural coordinates and the method of tracking what changes. For the first, cite the step that uses the organisation of more than one structure. For the second, identify the scales and the values needed together. Cite the position in the reasoning, the coordinate on a named scale, the operation that changes what is in view or the marker that makes the change apparent. Identify the objects and relation of the inquiry.

