---
chunk_kind: "child"
pattern_id: "F.18"
pattern_title: "Local-First Unification Naming Protocol"
section_id: "F.18:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/F.18/F.18__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.18 — Local-First Unification Naming Protocol"
  - "F.18:4 — Solution"
line_start: 156201
line_end: 156752
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW"
  - "A.6.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "A.6.RSIR"
  - "B.3"
  - "C.2.1"
  - "E.10"
  - "E.10.ARCH"
  - "E.24.PUB"
  - "F.0.1"
  - "F.1"
  - "F.13"
  - "F.14"
  - "F.15"
  - "F.17"
  - "F.2"
  - "F.3"
  - "F.5"
  - "F.8"
  - "F.9"
  - "G.10"
  - "G.2"
  - "G.6"
keywords:
---

### F.18:4 - Solution

Use a local-first naming protocol:

1. Start from what the recipient will do with the designation. Try a sentence the reader will use. Say what the reader must establish or do there. Use the verb where it helps. For a heading, symbol or label, try putting the rule or a possible answer into words (F.19 §4.3). Identify what the name must pick out there, for example a participant, an action or its result. Try a related item from the same work and see where that reading would change the action or conclusion. Trace the intended value to its kind and subject pattern. For a name of a relation or an organized whole, establish which relation or organization the designation must preserve.
2. Decide whether the expression should remain local or the current use needs a durable reusable name; apply `F.14` before adding a card, cell, or row.
3. For a durable name, reuse the applicable settlement or record the choice below in one `NameCard` episteme under `C.2.1`. Keep the value, its kind, the card, selected designations, exact local sense, and any basis or Bridge relation distinct.
4. Choose the Tech label and any Plain designation needed for a stated didactic use from a set covering the live head-term families and plausible neighbouring objects. When the name will carry an explanation from a principle to a case, use §4.3.1 before selecting it. Try the other terms that must work in the same sentence.
5. Record the covered alternatives, rejected candidates, selection reason, lineage, and the condition that reopens the settlement. If the name still seems right, take a reason for the choice. A standard may prescribe this name or you may have ruled out a rival. Could a change of use remove that reason? Find where a later writer could notice the change before relying on the name. A reason to compare again may leave the original choice intact.
6. Only for public, Core-facing, durable-across-context, or cross-context reuse, try the citation under `F.17:6`. If it needs a term row, check that the current `F.17` entry can accept the exact governed value and kind, NameCard episteme, by-value scheme, local sense, and any actual Bridge. Public or durable reuse alone creates no Bridge.

   When the row use relates different `<ReferenceScheme, LocalSenseClaim>` projections, F.17 must also accept the separate affirmative C.2.1 claim and current A.10 or B.3 reliance through the row rationale or notes rather than treating either as NameCard content.

   If a required row or input is missing, retain the durable name and NameCard locally and mark the row pending. Suspend the use that needs it.
7. Keep each cited subject, relation and later operation under its own rules. In particular, distinguish the Bridge, the separate claim about its named use, A.10 or B.3 reliance, and authorization. F.18 governs the naming settlement.

#### F.18:4.1 - Naming Invariants

Every durable name must satisfy these invariants.

| Invariant | Required content |
| --- | --- |
| Governed value first | Name the governed value or value family before naming the label. |
| Direct pattern visible | Cite the pattern description containing the exact defining or constraining ClaimGraph for the value: for example A.2 with C.3 for a local system-role kind, A.2.1 for one system-role assignment species, A.6.5 for relation slot discipline, F.10 or A.19.SPR for status-value use, and A.10 for evidence use. |
| Reference scheme visible | The NameCard carries its effective `EpistemeInterpretationScheme` value, with the rules needed to interpret the naming claims and local sense; a model-use structure, claim scope, project work, or other locality relation remains separate and appears only when the naming use needs it. |
| Local sense visible | Every card states one exact local-sense claim under the effective scheme. A progressive-minimum card may state it directly as `LocalSenseRef`; an expanded card uses `LocalSenseCellRef` only when it resolves to the current F.17 scheme-based coordinate. Any basis episteme and local-sense basis relation remain separate. |
| Registers serve the use | The Tech label is precise. Add a Plain designation when the stated didactic use needs it; it names the same governed value under the same local meaning. |
| Candidate comparison visible | Compare the live head families and plausible neighbouring-object readings that could change the choice. A cited external standard may fix the label; its fit to the governed value and intended use still needs examination. |
| Bridge only between different semantic-context projections | Compare the exact `<ReferenceScheme, LocalSenseClaim>` pairs. Same scheme plus same claim plus another expression is a designation question and creates no Bridge. Same scheme plus another claim opens the F.9 question and, for a named use, the separate claim-and-reliance branch. Different scheme also opens only the Bridge question. If the work needs no such correspondence, omit both the Bridge reference and the claim about its use, however many schemes are involved. An obtaining Bridge establishes only the exact sense relation; it establishes neither governed-value identity nor authorization. |
| Lineage visible | Rename, split, merge, retirement, and alias decisions are recorded. |

#### F.18:4.2 - `NameCard` Fields

A NameCard is complete when its full interpreted naming-settlement content (`ClaimGraph`) is recoverable under C.2.1. That value satisfies `NonemptyClaimContent`; membership alone does not supply the narrower naming-settlement claims required here.

A compact card states the intended naming use, governed value and subject pattern, effective scheme and local-sense claim, the selected Tech designation and any Plain designation needed for a stated didactic use, candidate set, rejections, rationale, lineage, and reopen condition. The subject pattern can make the governed kind unambiguous. These claims together constitute the complete semantic content; an omitted expanded field contributes no hidden claim.

The compact cards `NC-U-RELATION`, `NC-PROBLEM-CRITERION-APPLICABILITY-RELATION`, and `NC-PROBLEMATIC-FOR-RELATION` use this form. Section 4.2a carries four expanded bounded-model-use cards.

Use the expanded form only when the current naming use needs the additional position:

```text
NameCard:
  NameCardId:
  GovernedValueRef:
  GovernedValueKindRef: [add when the kind is not unambiguous from the value and subject pattern, or a consumer needs the exact kind reference]
  SubjectPatternLocator:
  ReferenceScheme: EpistemeInterpretationScheme, byValue
  ClaimContent: NonemptyClaimContent // complete naming settlement including what the reader will use the name for. a designated input resolves under C.2.1:4.2.6
  LocalSenseCellRef: [add when a separately recoverable F.17 scheme-based SenseCell is current; otherwise LocalSenseRef carries the direct local-sense claim]
  LocalSenseBasisRelationRef: [add only for an actual separately governed basis relation]
  TechLabel:
  PlainLabel: [add when the naming use needs a Plain designation]
  CandidateSet:
  CandidateCoverage: [add when family coverage, an open alternative, or a forced exception must be explicit]
  RejectedCandidates:
  SelectionRationale:
  BridgeRefs: [add only for actual F.9 Bridge occurrences used to align exact local senses; no use direction, rule, tolerance, polarity, or reliance lives here]
  PublicRowStatus: [report alongside the card when public-row use is current]
  UnifiedTermRowRef: [return link for a current row admitted under section 4.4]
  LineageEntries:
  RefreshCondition:
```

Field discipline:

- The card is a `C.2.1` episteme. `GovernedValueRef` resolves to its exact `EntityOfConcern`; `ClaimContent` is the complete interpreted naming-settlement content in `NonemptyClaimContent`; and `ReferenceScheme` is the effective by-value `EpistemeInterpretationScheme` under which those claims are interpreted. Changing any of those three values identifies another card episteme. Changing only a content or card designator, carrier, field order, or layout does not.
- The expanded form's `ClaimContent` names the complete semantic value expressed by its readable naming fields. The examples' `.ClaimGraph` labels are local content designators; a label or graph encoding is not the value.

  When a representation instead supplies a stored constituent designation, declare a C.2.1:4.2.6 `ClaimContentDesignation` whose exact source edition and selection resolve to that complete naming-settlement content. The source may supply its whole content or an intrinsic semantic selection; resolve it before applying the content-range and naming-completeness tests.

  Changing a selected Tech/Plain name asserted by the card, declared use, local-sense claim, coverage, rejection, rationale, lineage, or reopen claim changes the content and therefore the card episteme even if the displayed content or card designator stays the same.
- `NameCardId` designates the card episteme. It is not another identity discriminator and does not create a card kind.
- `GovernedValueRef` resolves to the exact already-governed object or value being named. `GovernedValueKindRef` is added when the kind is not already unambiguous from that value and its subject pattern, or when a receiving use needs the exact kind reference. For relation-facing wording the value reference resolves to exactly one of the objects distinguished in section 5.6; a field label, card, table row, or local phrase is not a proxy for that object.
- `subjectPatternLocator` names the pattern description containing the exact ClaimGraph that defines or constrains the value. `F.18` defines only the naming-settlement predicate recorded in the card; a pattern that merely presents or teaches the name defines neither the value nor this settlement.
- `LocalSenseRef` in a progressive-minimum card states the exact local-sense claim directly under the card's by-value scheme. `LocalSenseCellRef` in an expanded card resolves to the current F.17 coordinate `<ReferenceScheme by value, LocalExpression, LocalSenseClaim>` and does not require a context holon. `LocalSenseBasisRelationRef` is present only when a separately governed relation to a basis episteme is current; a source title, card field, or publication is not that relation.
- `CandidateSet` records the plausible labels considered by head-term family. When family coverage or an exception is not already recoverable from the set, rejections, and rationale, add `CandidateCoverage` to state which live families and neighbouring-object readings were tested and whether any plausible alternative remains open.
- `RejectedCandidates` records why tempting names were not selected. A usable alias is recorded in lineage as an alias, not left as a second selected Plain label.
- `BridgeRefs` contains only actual F.9 Bridge occurrences whose relation-semantic profiles obtain for the exact endpoint senses. It carries no naming-use direction, use-specific rule, tolerated loss, polarity, reliance, or permission. When naming across different semantic-context projections relies on a Bridge, recover the separate C.2.1 claim and its current A.10 or B.3 reliance outside the NameCard; omit `BridgeRefs` when the settlement makes no Bridge claim.
- Report `PublicRowStatus` as `localOnly`, `pending` or `current` when relevant. Only for `current` add `UnifiedTermRowRef`, resolving to the row admitted under §4.4. Keep both annotations outside the naming settlement. The row cites the card that warranted it. Adding the return link leaves that cited content intact. Omission makes no row claim.
- `RefreshCondition` names a change to the value, kind, scheme, local sense, Bridge, subject pattern or receiving use, or a repeated reader error, that requires reconsidering this settlement. A conflicting interpretation already licensed by the wording and the applicable conventions can require reopening before anyone uses the name (§4.3.1).

An eligible partial scheme can leave a naming claim or reference uninterpreted; resolve that gap before the exact settlement or public-row use. Known typography-only rules fail the scheme criterion. Content and scheme membership establish neither a supported local sense, an obtaining basis relation or Bridge, suitability for a named cross-local use, nor actual use.

Names such as "foundational principle pattern set", "FPF Core", "domain principle framework", and "local practice framework" require ordinary `NameCard` work before public stabilization under an effective reference scheme. Source aliases such as `ZPF`, `SPF`, `TPF`, or broad `xPF` labels remain intake aliases until `F.18` has settled the governed value and kind, by-value reference scheme, exact local sense, rejected candidates, and admissible short form.

#### F.18:4.2a - Current Bounded-Model-Use NameCards

The four expanded cards below record the `FPFCoreReferenceScheme` naming settlements used in F.17:12.4d-12.4e. Each resolves to one scheme-based F.17 cell and its separately governed local-sense basis relation. The cards state selected designations for already governed values. Establish the subject relations under A.1.1 and use E.24.PUB when a row edition must be made available.

```text
NameCard:
  NameCardId: NC-BOUNDED-MODEL-USE-STRUCTURE
  GovernedValueRef: BoundedModelUseStructure
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: A.1.1
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NC-BOUNDED-MODEL-USE-STRUCTURE.ClaimGraph — the NonemptyClaimContent value expressed by all identity-bearing naming-settlement claims below
  LocalSenseCellRef: SenseCell.BoundedModelUseStructure.FPFCore.2026-07-25
  LocalSenseBasisRelationRef: LocalSenseBasisRelation.BoundedModelUseStructure.FPFCore.2026-07-25
  TechLabel: BoundedModelUseStructure
  PlainLabel: bounded context
  CandidateSet: BoundedModelUseStructure; ModelApplicabilityStructure; ModelUseRelationStructure; BoundedContextStructure; U.BoundedContext
  CandidateCoverage: exact dependent-structure head; applicability-only neighbour; use-only neighbour; DDD retrieval head; false holon-kind neighbour; no plausible live head family remains untested
  RejectedCandidates: ModelApplicabilityStructure omits actual use and fixed-content expression coherence; ModelUseRelationStructure collapses the wider organization into one relation family; BoundedContextStructure hides what is bounded and invites a container reading; U.BoundedContext falsely claims another holon kind
  SelectionRationale: the Tech label names the A.1.1 dependent U.Structure specialization selected from one exact model edition, admitted model-use holons, obtaining applicability, actual-use, and fixed-content expression-coherence occurrences, exact applied constraint claims, and one named frame; the Plain label retains DDD retrieval without adding a context bearer or any crossing to that identity
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.BoundedModelUseStructure.FPFCore.2026-07-25
  LineageEntries: DDD bounded-context wording retained as the Plain retrieval label; U.BoundedContext holon, boundary-container, semantic-frame-bundle, and crossing-bearing readings retired; any crossing belongs only to a distinct A.22 structure over already identified bounded model-use structures
  RefreshCondition: reopen when the A.1.1/A.22 membership or continuity rule, one of the three direct relation kinds, the exact constituent, selected-occurrence, applied-constraint, or frame discriminator, FPFCoreReferenceScheme, the current F.17 cell or row, or repeated container or crossing overreading changes
```

```text
NameCard:
  NameCardId: NC-MODEL-APPLICABILITY-RELATION
  GovernedValueRef: ModelApplicabilityRelation
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: A.1.1
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NC-MODEL-APPLICABILITY-RELATION.ClaimGraph — the NonemptyClaimContent value expressed by all identity-bearing naming-settlement claims below
  LocalSenseCellRef: SenseCell.ModelApplicabilityRelation.FPFCore.2026-07-25
  LocalSenseBasisRelationRef: LocalSenseBasisRelation.ModelApplicabilityRelation.FPFCore.2026-07-25
  TechLabel: ModelApplicabilityRelation
  PlainLabel: this model applies to this holon within this claim scope
  CandidateSet: relation-kind heads {ModelApplicabilityRelation, ModelAppliesToRelation, ModelScopeRelation}; claim-or-predicate heads {ModelApplicabilityClaim, ModelApplicabilityPredicate}; temporal head {ModelApplicabilityInterval}
  CandidateCoverage: direct ternary relation kind; readable predicate direction; claim or predicate neighbour; scope-membership neighbour; derived temporal-extent neighbour; no plausible live head family remains untested
  RejectedCandidates: ModelAppliesToRelation suggests a binary relation and hides the participating claim scope; ModelScopeRelation mistakes A.2.6 scope membership for model applicability; ModelApplicabilityClaim and ModelApplicabilityPredicate name epistemic or semantic content; ModelApplicabilityInterval names the derived maximal continuous extent
  SelectionRationale: the Tech label names the direct relation kind over one model episteme, exact holon, and participating claim scope; the Plain sentence exposes the predicate; applicability holds only when the A.1.1 predicate is satisfied, and the A.1.1 identity rule reidentifies the maximal continuous occurrence, leaving scope membership, assertion, interval, and structure separate
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.ModelApplicabilityRelation.FPFCore.2026-07-25
  LineageEntries: retains the A.1.1 relation-kind label; earlier broad applicable-model and context-boundary wording is not an alias; ModelApplicabilityInterval remains a local derived extent
  RefreshCondition: reopen when A.1.1 changes the participant kinds, applicability predicate, scope-alignment or model-scheme interpretation rule, temporal occurrence identity, FPFCoreReferenceScheme, the current F.17 cell or row, or the public receiving use
```

```text
NameCard:
  NameCardId: NC-MODEL-USE-RELATION
  GovernedValueRef: ModelUseRelation
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: A.1.1
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NC-MODEL-USE-RELATION.ClaimGraph — the NonemptyClaimContent value expressed by all identity-bearing naming-settlement claims below
  LocalSenseCellRef: SenseCell.ModelUseRelation.FPFCore.2026-07-25
  LocalSenseBasisRelationRef: LocalSenseBasisRelation.ModelUseRelation.FPFCore.2026-07-25
  TechLabel: ModelUseRelation
  PlainLabel: this assignment's holder uses this model during this work concerning this holon
  CandidateSet: relation-kind heads {ModelUseRelation, ModelUsageRelation, ModelApplicationRelation}; work-or-assignment heads {ModelUseWork, ModelUserRoleAssignment}; claim-or-record heads {ModelUseClaim, ModelUseRecord}
  CandidateCoverage: direct actual-use relation; availability-or-usage neighbour; applicability neighbour; Work neighbour; assignment neighbour; claim or record neighbour; no plausible live head family remains untested
  RejectedCandidates: ModelUsageRelation invites availability, access-count, or generic usage readings; ModelApplicationRelation collides with applicability and can suggest applying a method; ModelUseWork and ModelUserRoleAssignment name participants; ModelUseClaim and ModelUseRecord name epistemes about use
  SelectionRationale: the Tech label names the direct relation kind over one system-role-assignment occurrence, model episteme, performed Work occurrence, and use-locus holon; the Plain sentence exposes actual use by the derived assignment holder without adding that system as a fifth participant, while A.1.1 keeps applicability, assignment, Work, method application, claim, and record distinct
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.ModelUseRelation.FPFCore.2026-07-25
  LineageEntries: retains the A.1.1 relation-kind label; availability, mention, method application, performed Work, system-role assignment, and use-claim readings remain separate and are not aliases
  RefreshCondition: reopen when A.1.1 changes the participant kinds, an expressly consumed F.6 performed-under-assignment attribution condition, actual-use predicate, actor derivation, maximal-continuous-use identity, FPFCoreReferenceScheme, the current F.17 cell or row, or the public receiving use
```

```text
NameCard:
  NameCardId: NC-MODEL-EXPRESSION-COHERENCE-RELATION
  GovernedValueRef: ModelExpressionCoherenceRelation
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: A.1.1
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NC-MODEL-EXPRESSION-COHERENCE-RELATION.ClaimGraph — the NonemptyClaimContent value expressed by all identity-bearing naming-settlement claims below
  LocalSenseCellRef: SenseCell.ModelExpressionCoherenceRelation.FPFCore.2026-07-25
  LocalSenseBasisRelationRef: LocalSenseBasisRelation.ModelExpressionCoherenceRelation.FPFCore.2026-07-25
  TechLabel: ModelExpressionCoherenceRelation
  PlainLabel: this model content and this expression content satisfy this declared coherence criterion under this comparison scheme
  CandidateSet: relation-kind heads {ModelExpressionCoherenceRelation, ModelConformanceRelation, ModelImplementationRelation, ModelExpressionAlignmentRelation}; predicate-or-assessment heads {ModelExpressionCoherencePredicate, ModelExpressionCoherenceAssessment}
  CandidateCoverage: direct fixed-content relation; conformance neighbour; implementation or realization neighbour; weaker alignment neighbour; local predicate-value neighbour; evaluation or result neighbour; no plausible live head family remains untested
  RejectedCandidates: ModelConformanceRelation invites compliance or status readings and hides the declared criterion and permitted loss; ModelImplementationRelation suggests realization, production, or causation; ModelExpressionAlignmentRelation is weaker than the declared Boolean condition; ModelExpressionCoherencePredicate names the five-part criterion participant; ModelExpressionCoherenceAssessment names evaluation Work or a result episteme
  SelectionRationale: the Tech label names the participant-determined direct relation over one model episteme, expression episteme, admitted five-part predicate value, and comparison scheme; the Plain sentence exposes the truth test after either the same-scheme branch or the predicate-declared bridged branch is established, while maintenance, transformation, evaluation, result, evidence, and assertion remain separate
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.ModelExpressionCoherenceRelation.FPFCore.2026-07-25
  LineageEntries: retains the A.1.1 relation-kind label; earlier maintenance-alignment and implementation wording is narrowed to separate Work, transformation, evaluation, result, evidence, and assertion objects
  RefreshCondition: reopen when A.1.1 changes the participant kinds, five-part predicate-value membership, same-scheme or bridged-comparison branch, permitted-loss rule, participant-determined identity, FPFCoreReferenceScheme, the current F.17 cell or row, or the public receiving use
```

These four naming settlements require no correspondence between different `<ReferenceScheme, LocalSenseClaim>` projections, so they add no Bridge or use claim.

If a named current use relates different `<ReferenceScheme, LocalSenseClaim>` projections, apply the F.9 predicate to the possible Bridge, identify the affirmative bounded-use claim separately under C.2.1, and apply A.10 or B.3 to the relied-on evidence or assurance claim; without that use, add no Bridge or use claim.

For `ModelExpressionCoherenceRelation`, an A.1.1 predicate may require an obtaining Bridge in its bridged interpretation branch; a receiving assertion or structure selection that relies on that occurrence still needs its own bounded-use claim and reliance path. The NameCard records the naming settlement; a row may cite the separate Bridge, bounded-use claim and reliance when its use needs them.

#### F.18:4.2b - Current Role-Precision NameCards

The eight cards below record Core-facing designations for values defined or constrained by their subject patterns. They share `FPFCoreReferenceScheme` and need no Bridge for these naming uses. Each card cites the E.10 token-class, allowed-use and collision rules on which its designations depend.

```text
NameCard:
  NameCardId: NC-U-SYSTEM-ROLE-ASSIGNMENT
  GovernedValueRef: U.SystemRoleAssignment
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: A.2.1
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NC-U-SYSTEM-ROLE-ASSIGNMENT.ClaimGraph
  LocalSenseCellRef: SenseCell.U.SystemRoleAssignment.FPFCore.2026-08-09
  TechLabel: U.SystemRoleAssignment
  PlainLabel: assignment to a system role
  CandidateSet: U.SystemRoleAssignment; U.RoleAssignment; U.SystemAssignment; U.SystemRoleHoldingRelation
  RejectedCandidates: U.RoleAssignment leaves role ambiguous; U.SystemAssignment loses the assigned kind; U.SystemRoleHoldingRelation suggests possession
  SelectionRationale: Assignment names the relation family and SystemRole identifies the assigned local-kind family
  DeclaredUse: Core-facing citation of the retained direct assignment family and its directly declared species
  NonAdmissibleUse: no system-role kind, assignment record, field, occurrence, authority, responsibility, or Work follows from the name or card
  LexicalPrerequisiteRefs: E.10:7.5b KernelToken classification and allowed-use rule for U.SystemRoleAssignment; E.10:7.5a reserved-name collision rule
  BridgeRefs: none
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.U.SystemRoleAssignment.FPFCore.2026-08-09
  LineageEntries: U.RoleAssignment is retired as a positive Tech designation and remains only in marked lineage, rejection, or historical evidence
  RefreshCondition: reopen when A.2.1 changes the family, direct-species grammar, or participant rule; when FPFCoreReferenceScheme, the E.10 token classification or allowed-use rule, or the current F.17 cell or row changes; when a new collision appears under E.10:7.5a; or when repeated reader interpretation changes

NameCard:
  NameCardId: NC-KIND-USE-ADAPTATION-DECLARATION
  GovernedValueRef: KindUseAdaptationDeclaration
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: C.3.4
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NC-KIND-USE-ADAPTATION-DECLARATION.ClaimGraph
  LocalSenseCellRef: SenseCell.KindUseAdaptationDeclaration.FPFCore.2026-08-09
  TechLabel: KindUseAdaptationDeclaration
  PlainLabel: declaration of a local use of a kind
  CandidateSet: RoleMask; KindUseMask; KindUseProfile; KindUseAdaptationDeclaration
  RejectedCandidates: RoleMask suggests a system-role object; Mask hides the declaration episteme; Profile suggests a container or another governed kind
  SelectionRationale: the selected head exposes a declaration that adapts one named use of one exact base kind
  DeclaredUse: Core-facing citation of the C.3.4 declaration episteme family
  NonAdmissibleUse: no kind, assignment, scope, profile, system role, guard decision, or candidate judgment follows from the name or card
  LexicalPrerequisiteRefs: E.10:7.5b KernelToken classification and allowed-use rule for KindUseAdaptationDeclaration; E.10:7.5a reserved-name collision rule
  BridgeRefs: none
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.KindUseAdaptationDeclaration.FPFCore.2026-08-09
  LineageEntries: RoleMask is retired as a positive designation and remains only in marked lineage, rejection, or historical evidence
  RefreshCondition: reopen when C.3.4 changes the declaration identity, pinned inputs, or guard use; when FPFCoreReferenceScheme, the E.10 token classification or allowed-use rule, or the current F.17 cell or row changes; when a new collision appears under E.10:7.5a; or when reader interpretation changes

NameCard:
  NameCardId: NC-KIND-USE-ADAPTATION-CORRESPONDENCE-DECLARATION
  GovernedValueRef: KindUseAdaptationCorrespondenceDeclaration
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: C.3.4
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NC-KIND-USE-ADAPTATION-CORRESPONDENCE-DECLARATION.ClaimGraph
  LocalSenseCellRef: SenseCell.KindUseAdaptationCorrespondenceDeclaration.FPFCore.2026-08-09
  TechLabel: KindUseAdaptationCorrespondenceDeclaration
  PlainLabel: declaration of how two local ways of using kinds correspond and what is lost
  CandidateSet: MaskAdapter; KindUseAdaptationAdapterDeclaration; KindUseAdaptationMappingDeclaration; KindUseCorrespondenceDeclaration; KindUseAdaptationCorrespondenceDeclaration
  RejectedCandidates: Adapter suggests execution; Mapping can name a Method or representation; KindUseCorrespondenceDeclaration loses the endpoint family
  SelectionRationale: Correspondence names the declared rule and loss while Declaration keeps the object epistemic
  DeclaredUse: Core-facing citation of the C.3.4 cross-context declaration episteme family
  NonAdmissibleUse: no obtaining F.9 Bridge, executable adapter, mapping Method, representation correspondence, assignment, or target truth follows from the name or card
  LexicalPrerequisiteRefs: E.10:7.5b KernelToken classification and allowed-use rule for KindUseAdaptationCorrespondenceDeclaration; E.10:7.5a reserved-name collision rule
  BridgeRefs: none
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.KindUseAdaptationCorrespondenceDeclaration.FPFCore.2026-08-09
  LineageEntries: MaskAdapter is retired as a positive designation and remains only in marked lineage, rejection, or historical evidence
  RefreshCondition: reopen when C.3.4 changes the endpoint families, correspondence or loss content, or non-Bridge boundary; when FPFCoreReferenceScheme, the E.10 token classification or allowed-use rule, or the current F.17 cell or row changes; when a new collision appears under E.10:7.5a; or when reader interpretation changes

NameCard:
  NameCardId: NC-KIND-USE-ADAPTATION-JUDGMENT
  GovernedValueRef: KindUseAdaptationJudgment
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: C.3.4
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NC-KIND-USE-ADAPTATION-JUDGMENT.ClaimGraph
  LocalSenseCellRef: SenseCell.KindUseAdaptationJudgment.FPFCore.2026-08-09
  TechLabel: KindUseAdaptationJudgment
  PlainLabel: judgment of whether a candidate fits a local use of a kind
  CandidateSet: masked judgment; J_mask; KindUseJudgment; KindUseAdaptationJudgment
  RejectedCandidates: masked judgment and J_mask retain the old metaphor; KindUseJudgment loses the adaptation-declaration reading
  SelectionRationale: the selected name identifies the exact three-valued judgment family; J_kindUse remains local notation
  DeclaredUse: Core-facing citation of the C.3.4 three-valued result family
  NonAdmissibleUse: no declaration, candidate, guard disposition, evidence result, or kind-membership relation follows from the name or card
  LexicalPrerequisiteRefs: E.10:7.5b KernelToken classification and allowed-use rule for KindUseAdaptationJudgment; E.10:7.5a reserved-name collision rule
  BridgeRefs: none
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.KindUseAdaptationJudgment.FPFCore.2026-08-09
  LineageEntries: masked judgment and J_mask are retired positive designations; J_kindUse is declaration-local notation and receives no row
  RefreshCondition: reopen when C.3.4 changes the pinned inputs, truth-value set, or judgment identity; when FPFCoreReferenceScheme, the E.10 token classification or allowed-use rule, or the current F.17 cell or row changes; when a new collision appears under E.10:7.5a; or when reader interpretation changes

NameCard:
  NameCardId: NC-SYSTEM-ROLE-KIND-DESCRIPTION
  GovernedValueRef: SystemRoleKindDescription
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: F.4
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NC-SYSTEM-ROLE-KIND-DESCRIPTION.ClaimGraph
  LocalSenseCellRef: SenseCell.SystemRoleKindDescription.FPFCore.2026-08-09
  TechLabel: SystemRoleKindDescription
  PlainLabel: description of a system-role kind
  CandidateSet: RoleDescription; SystemRoleDescription; SystemRoleKindDescription; SystemRoleKindDescriptionEpisteme
  RejectedCandidates: RoleDescription is trigger-ambiguous; SystemRoleDescription leaves kind and assignment readings open; the Episteme suffix repeats the Description head
  SelectionRationale: Kind identifies the exact EntityOfConcern and Description identifies the episteme
  DeclaredUse: Core-facing citation of the F.4 description-episteme construction
  NonAdmissibleUse: no described kind, assignment, NameCard, row, publication form, or carrier follows from the name or card
  LexicalPrerequisiteRefs: E.10:7.5b KernelToken classification and allowed-use rule for SystemRoleKindDescription; E.10:7.5a reserved-name collision rule
  BridgeRefs: none
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.SystemRoleKindDescription.FPFCore.2026-08-09
  LineageEntries: RoleDescription is retired as a positive Tech designation and remains only in marked lineage, rejection, or historical evidence
  RefreshCondition: reopen when F.4 changes the described EntityOfConcern or description identity; when FPFCoreReferenceScheme, the E.10 token classification or allowed-use rule, or the current F.17 cell or row changes; when a new collision appears under E.10:7.5a; or when reader interpretation changes

NameCard:
  NameCardId: NC-SYSTEM-ROLE-ASSIGNMENT-STATE-RELATION
  GovernedValueRef: SystemRoleAssignmentStateRelation
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: A.2.5
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NC-SYSTEM-ROLE-ASSIGNMENT-STATE-RELATION.ClaimGraph
  LocalSenseCellRef: SenseCell.SystemRoleAssignmentStateRelation.FPFCore.2026-08-09
  TechLabel: SystemRoleAssignmentStateRelation
  PlainLabel: this assignment to a system role satisfies this state condition
  CandidateSet: RoleStateRelation; SystemRoleStateRelation; AssignmentStateRelation; SystemRoleAssignmentStateRelation
  RejectedCandidates: RoleStateRelation and SystemRoleStateRelation lose the assignment occurrence; AssignmentStateRelation is too broad
  SelectionRationale: the name identifies the direct relation kind over one exact assignment occurrence and one predicate value
  DeclaredUse: Core-facing citation of the A.2.5 direct relation kind and its exact occurrences
  NonAdmissibleUse: no state assertion, displayed status, predicate value, assignment, or obtaining occurrence follows from the name or card
  LexicalPrerequisiteRefs: E.10:7.5b KernelToken classification and allowed-use rule for SystemRoleAssignmentStateRelation; E.10:7.5a reserved-name collision rule
  BridgeRefs: none
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.SystemRoleAssignmentStateRelation.FPFCore.2026-08-09
  LineageEntries: RoleStateRelation is retired as a positive Tech designation and remains only in marked lineage, rejection, or historical evidence
  RefreshCondition: reopen when A.2.5 changes the relation participants, predicate, or identity; when FPFCoreReferenceScheme, the E.10 token classification or allowed-use rule, or the current F.17 cell or row changes; when a new collision appears under E.10:7.5a; or when reader interpretation changes

NameCard:
  NameCardId: NC-SYSTEM-ROLE-ASSIGNMENT-STATE-PREDICATE
  GovernedValueRef: SystemRoleAssignmentStatePredicate
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: A.2.5
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NC-SYSTEM-ROLE-ASSIGNMENT-STATE-PREDICATE.ClaimGraph
  LocalSenseCellRef: SenseCell.SystemRoleAssignmentStatePredicate.FPFCore.2026-08-09
  TechLabel: SystemRoleAssignmentStatePredicate
  PlainLabel: state condition for an assignment to a system role
  CandidateSet: RoleStatePredicate; SystemRoleStatePredicate; AssignmentStatePredicate; SystemRoleAssignmentStatePredicate
  RejectedCandidates: RoleStatePredicate and SystemRoleStatePredicate name the wrong subject; AssignmentStatePredicate is too broad
  SelectionRationale: the name identifies the truth-condition family over exact system-role assignments
  DeclaredUse: Core-facing citation of the A.2.5 predicate-value family
  NonAdmissibleUse: no relation occurrence, assertion, displayed result, state label, or assignment follows from the name or card
  LexicalPrerequisiteRefs: E.10:7.5b KernelToken classification and allowed-use rule for SystemRoleAssignmentStatePredicate; E.10:7.5a reserved-name collision rule
  BridgeRefs: none
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.SystemRoleAssignmentStatePredicate.FPFCore.2026-08-09
  LineageEntries: RoleStatePredicate is retired as a positive Tech designation and remains only in marked lineage, rejection, or historical evidence
  RefreshCondition: reopen when A.2.5 changes the truth condition, value family, or relation use; when FPFCoreReferenceScheme, the E.10 token classification or allowed-use rule, or the current F.17 cell or row changes; when a new collision appears under E.10:7.5a; or when reader interpretation changes

NameCard:
  NameCardId: NC-SYSTEM-ROLE-KIND-RELATION-STRUCTURE
  GovernedValueRef: SystemRoleKindRelationStructure
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: A.2.7
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NC-SYSTEM-ROLE-KIND-RELATION-STRUCTURE.ClaimGraph
  LocalSenseCellRef: SenseCell.SystemRoleKindRelationStructure.FPFCore.2026-08-09
  TechLabel: SystemRoleKindRelationStructure
  PlainLabel: structure of relations among system-role kinds
  CandidateSet: RoleRelationStructure; SystemRoleRelationStructure; SystemRoleKindRelationStructure; SystemRoleAssignmentRelationStructure
  RejectedCandidates: RoleRelationStructure is ambiguous; SystemRoleRelationStructure loses the kind substrate; SystemRoleAssignmentRelationStructure names the wrong substrate
  SelectionRationale: the designation names A.2.7's relation-defined structure kind; Kind in the compound identifies its system-role-kind constituents, not one selected instance
  DeclaredUse: Core-facing designation of the relation-defined kind specified by A.2.7; citing one member still requires its exact constituents, selected obtaining relation occurrences, applied constraints, and named selection-use frame
  NonAdmissibleUse: no new root kind, selected structure instance, assignment configuration, taxonomy episteme, graph, table, or system collection follows from the name or card
  LexicalPrerequisiteRefs: E.10:7.5b KernelToken classification and allowed-use rule for SystemRoleKindRelationStructure; E.10:7.5a reserved-name collision rule
  BridgeRefs: none
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.SystemRoleKindRelationStructure.FPFCore.2026-08-09
  LineageEntries: RoleRelationStructure is retired as a positive Tech designation and remains only in marked lineage, rejection, or historical evidence
  RefreshCondition: reopen when A.2.7 changes the substrate or selected-relation identity; when FPFCoreReferenceScheme, the E.10 token classification or allowed-use rule, or the current F.17 cell or row changes; when a new collision appears under E.10:7.5a; or when reader interpretation changes
```

Each card has one exact governed value and one selected Tech/Plain pair. No card is created for the `SystemRole` morphology, `J_kindUse`, a declaration-local slot, or a context field.

#### F.18:4.2c - Demonstrative wording without a fabricated value or scheme


A.22.CGUS:4.4 permits one exact C.2.1 episteme to show a traversal through an already qualified CGUS. It does not define a demonstrative-slice `U.Kind`, and `DemonstrativeUnfoldingSlice@Context` does not identify an exact slice by itself. Before using a label such as `FPFSeminarTeachingReferenceScheme-2026-07-11` for another scheme, recover that scheme by value and identify any interpretation that differs from `FPFCoreReferenceScheme`.

Keep *demonstrative walkthrough* as ordinary readable wording when a sentence already makes the exact shown slice clear. Keep *mantra* as bounded seminar or pattern-local recall wording when repetition and attention are the point. These local recall uses need no durable naming settlement or public row.

If a later use needs stable citation of one exact slice, first recover that C.2.1 episteme from its claim content, the qualified CGUS it concerns, and its effective scheme. Then make one NameCard only if durable naming is useful. When a second exact scheme-and-sense projection changes the interpretation, reuse its naming settlement or make a card if it needs a durable name. If a named use depends on correspondence between the projections, test that relation under F.9 and follow §4.4.1.

Check availability under E.24.PUB, even when the same act also admits the row (F.17 §12.4g). `mantra move` stays E.10.MOVE Plain wording for a shown E.11.PUA continuation description; it is not a durable value or a second scheme.

#### F.18:4.2d - Rule-content names with unresolved lexical prerequisites
Consider the following R7 naming candidates under the by-value `FPFCoreReferenceScheme`. Keep each governed `U.NameToken` separate from the predicate or designation value it names.

Suppose the E.10 TokenClass, reserved-name and allowed-scope prerequisites have not yet been established for these candidates. They remain naming candidates. There is no current NameCard or public row to cite until the lexical prerequisites and naming decisions for that row are settled. These naming uses require no semantic correspondence and make no Bridge claim.

| Candidate expression | Exact local sense and governed value | Covered head families and rejected overread | Illustrative uses of the proposed sense | Reopen/close condition |
| --- | --- | --- | --- | --- |
| `SelectedRuleContentSubgraphDesignation` | use-relative designation resolving the exact nonempty base subgraph selected in one identified derivation or criterion-selection claim; governed node `SelectedRuleContentSubgraphDesignation@RuleContentBasisFindingDefinition-R7` | selected subgraph/designation, selected basis/reference, and rule-bearing classifier families were compared; reject intrinsic `RuleBearing...`, generic `Base`, and reference-only heads because the value is selection-relative and by-value | Point to the part of a deployment policy selected for the inference. | close only when exact `LEX.TokenClass`, `LEX.Reserved-Names`, and `LEX.AllowedScopes` values and assertions pass under `FPFCoreReferenceScheme`; reopen on R7 semantic or scheme change |
| `derivedUsingRuleContent` | predicate true only when an identified derivation claim used exact base content as a formal premise under a declared inference rule/application to produce exact dependent content; governed node `derivedUsingRuleContent@RuleContentBasisFindingDefinition-R7` | derived-using, derived-from, supported-by, and based-on families were compared; reject `derivedFrom` because source/provenance and semantic derivation are broader, and reject `supportedBy`/`basedOn` because they hide actual formal-premise use | Derive a configuration using that part as a premise. | same lexical prerequisites as above, plus exact R7 predicate identity |
| `evaluatedAgainstRuleContent` | predicate true only when an identified criterion-selection claim selected exact base content for one bounded evaluation claim concerning exact dependent content; governed node `evaluatedAgainstRuleContent@RuleContentBasisFindingDefinition-R7` | evaluated-against, assessed-under, governed-by, and checked-with families were compared; reject `governedBy` and generic `checkedWith` because they hide criterion selection and can imply authority, Work, or tool use | Test an independently supplied configuration against the same part of the rule used here as a criterion. Only the preceding use attributes derivation. | same lexical prerequisites as above, plus exact R7 predicate identity |

The examples show how to read each candidate expression under its stated rule. To justify an expression for a wider vocabulary, establish which defining relation its uses share and where that reading fails. For a proposed universal Kernel **kind**, use the independent projections required by A.8. For the name of an already qualified predicate or designation, justify that lexical choice for its intended uses. A current NameCard or public row also requires the lexical prerequisites and naming settlement.

#### F.18:4.2e - Architectural Reference NameCard

This card names the architectural-reference form governed by E.4:4.1, E.11.PFP:4.7 and E.11.DSG: a public account of a named method language's architecture, reasons and shared explanation. The governed value is this functional publication-unit form, not one framework, Suite, Library, product series, edition, answer, lookup activity or publication occurrence. The form can be embedded or separately carried.

```text
NameCard:
  NameCardId: NC-ARCHITECTURAL-REFERENCE
  GovernedValueRef: E.4:4.1 architectural-reference publication-unit form
  GovernedValueKindRef: U.Kind
  SubjectPatternLocator: E.4:4.1; E.11.PFP:4.7; E.11.DSG
  ReferenceScheme: FPFCoreReferenceScheme
  ClaimContent: NC-ARCHITECTURAL-REFERENCE.ClaimGraph
  LocalSenseCellRef: SenseCell.ArchitecturalReference.FPFCore.2026-10-12
  TechLabel: ArchitecturalReference
  PlainLabel: architectural reference
  CandidateSet: Reference; Architectural Reference; Architecture Reference; Framework Reference; Overview; Preface; Handbook; Companion; Manual; Guide; architecture decision record; index; catalogue
  CandidateCoverage: functional account, introductory location, question-led reference, instructional publication, decision history and finding-aid readings were compared for embedded and separately carried accounts at framework, Suite and Library levels
  RejectedCandidates: bare Reference leaves the explained whole and architectural function unclear; Framework Reference alone does not cover Suite and Library names; Preface names a placement without specifying the function; Overview can understate the developed rationale and shared explanation; Handbook, Manual and Guide invite a broad instructional reading; Companion does not say what is explained; architecture decision record implies decision history; index and catalogue omit the account; Architecture Reference is possible ordinary wording but does not improve the selected qualified title
  SelectionRationale: architectural reference names a consultable public account of the structure, connections and reasons of an already identified method language; Architectural states the function while the whole's name states its subject, regardless of carrier
  DeclaredUse: use <name of the explained whole> Architectural Reference as the full public title; use a shorter mention only while the whole is unambiguous; cite the generic form across E.4, E.11.PFP and E.11.DSG without creating a name family for each carrier or enclosing language
  NonAdmissibleUse: the name establishes no disciplinary parthood, composite Method, independent product series, edition admission, availability or maintenance; a reference entry cannot substitute for a missing E.8 Method, and an architectural reference is not a separate teaching Guide or decision-history record
  BridgeRefs: none
  PublicRowStatus: current
  UnifiedTermRowRef: UTS.ArchitecturalReference.FPFCore.2026-10-12
  LineageEntries: DPFSuiteReference names the narrower cross-DPF answer-publication sense and is not an alias for this broader function; a shared host or section number establishes no identity or historical edition relation between the naming objects
  RefreshCondition: reopen when the explained-language function, required public rationale, carrier independence, product boundary or title use changes; when readers confuse the account with a Method, Guide, decision record or new discipline; or when the governing scheme, exact sense cell or row changes
```

This naming use requires no correspondence between different local senses, so the settlement adds no F.9 Bridge or correspondence-use claim. *FPF Library Architectural Reference*, *Engineering Suite Architectural Reference* and *Method Engineering Principle Framework Architectural Reference* qualify the same functional designation by the explained whole. They do not name new kinds or independently maintained series.

The full title, filename, declared publication-unit key and stable `SectionRef` are separate; changing a title does not by itself preserve an old Markdown fragment.


#### F.18:4.3 - Candidate Selection

Find a sentence in which this reader will have to use the name. Start with the candidates the commission or applicable standard supplies. To devise a name, describe the intended object in the practitioner’s words. Try the ordinary name of its kind and add the words that distinguish it from the nearest alternative. Another candidate can name the same thing by what it does or by what someone does with it. Try each in the sentence (§4.3.1). Change a participant, a condition or the organization of the parts within the allowed use. Does the word still pick out the intended value where it should, and does it distinguish a neighbouring value where the reader needs to tell them apart? Try another head term or qualifier where that answer changes. When the set is yours to develop, keep enough alternatives to cover the distinctions that change the choice. A cited external standard may fix the label under §4.1. If the commission credits someone with choosing, establish who selected the designation and what the standard, another participant or a tool had already fixed or supplied. Choosing from a supplied pair can be an independent decision. A participant may instead develop a pair of candidates and entrust the choice to a committee. One supported candidate is enough when examination leaves no live alternative that could change the choice. Stop when the relevant comparison is sufficient. If a deadline forces closure while a plausible alternative remains untested, record that exception in `CandidateCoverage` and make it part of `RefreshCondition`.

Judge candidates on:

- semantic fidelity: does the label preserve the governed value without adding or losing required conditions?
- reader ergonomics: follow the route from the proposed name to its referent and use with the conventions and resources available here. Which extra lookups or distinctions does each candidate require? For claims about how readers actually pronounce or recall a name or how fast they use it, use evidence of their performance (§4.3.2).
- morphology fit: does the word shape fit the kind being named?
- alias risk: substitute a sense from a nearby pattern or practice. Which words or rules available here exclude it where it would change the work?

Exclude names that misidentify the subject or violate an applicable rule. Compare the remainder on how readily readers can make the needed distinction at acceptable effort. Keep the ordinal comparisons separate. For Pareto or quality-diversity selection show the dimensions and dominance rule on the card.

Explain the gain and any remaining risk in `SelectionRationale`. Why does the comparison suffice for this use? If time ran out before a live alternative could be tested, keep it open and qualify the choice accordingly.

##### F.18:4.3.1 - Try the names in the reasoning they must carry

**Naming mantra.** What must the reader establish, explain or decide? What does the name suggest, and which relation actually matters? Choose the noun and verb together. Make the inference using the terms practitioners use in their work. Say it aloud when the name must work in speech. What is each thing **in this claim**, what holds between these very things, and why does that warrant the conclusion here? Use *as a …* where it identifies the relevant type or role. Where a relation does the work, name its participants and the field rule that makes it hold. Could the facts just stated still be true if the conclusion were false? Supply the missing ground, narrow the conclusion or leave the question open. Try the short form the intended users will reuse. If the work changed, or only its description changed, what would they inspect or alter? Which part of the inference travels to another case, and what must be established there? Keep the wording that preserves the distinction in use.

Try the relation words with their local subjects as well as the nouns. “B is a subsystem of A” identifies B as a system that forms part of A. It leaves open how B affects A. An actual connection, a proposal or rule about it and a record that it held can warrant different conclusions. Use A.6.P:4.2 to identify the predicate, its participants and the conditions under which it holds. If you call something a *composition law*, a colleague should be able to say which rule in this field the name denotes and use it in the inference. For example, “With a common command, our composition law uses the same command setting in the response function of each heater. Different heaters may give different powers at that setting.” Retain the general name when teaching a peer to see the relationship. E.7:4.1 shows how to test all the correspondences that carry the inference.

Start with the question the recipient has to answer. Use the proposed name in a sentence about a familiar subject, in the short form that will recur in the work. What would that wording prompt the recipient to inspect, compare or change? Try the nearest plausible reading that would send them to a different object or lead to a different decision. If the short name leaves the scope open, try two readings. Take it to cover every case it suggests and look for any extra work or promise. Then try reading it as permission to choose one convenient case. See what that could leave out. Use the work or the applicable rule to settle which cases count and who may choose (E.10 §7.4, MG-DA-T2). For a family of names, try the names together. A dictionary can give each word a distinct definition while the instruction “go up a level” still leaves the engineer guessing what to do.

Choose the noun and verb together so that the reader can tell whether a sentence describes a constituent of a whole, an operation a method includes, an action that occurred or a condition that now holds. Vary which act took place and what followed. A direction to perform it, a report of its performance and a description of the resulting state call for different wording (§7).

Try the name in the more general claim and in the field inference that uses it. Identify the participants and what establishes the relation in that field. Vary the field conditions. Does the wording still direct the reader to the evidence needed to use the claim? A change from a part to its whole can occur within one model. To compare abstractions, check how what the models leave open affects the permitted answers to the same inquiry (B.5.MR:4.3 and §4.5). See §7 for the pump and the motor.

The test is economical. In a shop-floor instruction, “fit the bushing” may say everything the fitter needs. In a guide for peers, show how the general type applies to the actual bushing, method or work and what follows from that relation. Use ordinary terms at the disciplinary level where they work. In a general pattern, a reader in a different field should already know what to look for when they enter the example. Return to the relation they can use in their own situation and the local facts they would need to establish. MG-DA under E.10:7 determines how general the designation needs to be. C.39.SA:4.3 shows how to use it in a mixed explanation. If a live ambiguity survives the normal shortening, restore the smallest qualifier or choose a different word and try the passage again.

##### F.18:4.3.2 - When to change the name, the view or the ontology

**What would a practitioner follow, and what would they do next?** A name can suggest an operation before anyone consults its definition. A metaphor brings other inferences with it. Pick the judgement the practitioner needs to make. Work it out in the terms of the practice that supplied it. Which things did you have to identify again, what did you compare or change, and what entitled you to draw the conclusion? Try to make the same judgement in the proposed terms.

1. **Try another expression for the same relation.** State what the familiar image helps someone notice. Look for a case where following that image further would give a wrong answer. If none is available, return to the relation that matters and check how far the image preserves it. Hold the facts and the question fixed. Change the noun and verb, then try the short form colleagues will actually use. If they can now pick out the participants and use the right grounds for the judgement, keep the simpler expression.
2. **Try following a different participant or relation through the same work.** Start with what practitioners can readily identify. For a supply, follow what the participant receives back to its source and forward to its use. For another relation, take a participant from one account and trace how the other identifies it and what it says about it. Work back from the second account to the first as well. Check the connections each view leaves implicit. Try an admissible change in a connection the judgement depends on and depict both arrangements in each view. If one view collapses a difference the other needs, show how to recover it or give both views with a way to move between them.
3. **Test the account of the subject.** Can you express both arrangements and explain why the choice differs? Use F.0.2 to relate the source accounts. In a synthesis try deriving each school’s operation from the common account and its own premises. Restore a missing distinction in the common account where several derivations need it (C.39.SMS:4.2). If the distinction is clear but the operation missing, explain how and when to perform it.

**Which choice did you make by giving things the same name?** Try a substitution you would accept on the strength of a name. Could two offers serve one request while only one serves another? Establish each answer from the work. If so, try giving each offer and each request one label. Suppose you accept an offer exactly when the two labels are identical (B.5.QD:4.2). The shared request forces both offers to have its label. For the second request you would then have to accept both or neither. Renaming alone cannot make this rule admit just one.

**When would matching names work?** For a finite list with every pairing settled and freedom to assign distinct labels as needed, collect the requests each offer can meet. Check every pair of offers. If their collections are always identical or disjoint, give each distinct collection its own label. Give each offer the label of its collection. A request that can be met belongs to just one distinct collection, so give it that label. Reserve a separate label for requests that none of the offers can meet. You can now match by label within that list. If some labels are fixed, check them against the construction. Each nonempty collection needs one shared label for its offers and requests, distinct from every other such label. Offers that serve nobody and requests that nobody serves must never match anything on the opposite side. On the same side, these isolated entries may use different labels. Check a new pairing on its merits. Where this shortcut fails, keep a useful name for finding candidates and compare what each supplies with what the work requires.

**What if a service has already filtered the offers?** Compare its list with the original catalogue where available. Check suitability independently for offers it showed and those it hid. A single independently verified mismatch can refute an exact filter. Leave untested pairs open unless the available grounds already settle them. To compare two installed filters, apply their actual labels and rating thresholds to the same offers and requests. To decide whether either way of filtering could work after you revise the labels or ratings and thresholds, use B.5.QD:4.2.1. It shows how to choose a test when you know the suitability of only some pairs.

See §7 for a change of model with the same system and for two offers that meet a shared request but differ on a second one.

**What does the name let a practitioner do?** With the terms and operations available before the choice, derive the judgement under each reading that fits the shortened instruction. Account for every option the practitioner must retain. The argument about matching labels above settles what that rule can express. A correct choice by a colleague cannot remove a conflicting reading or repair an inexpressible rule.

**What did someone actually do?** Use existing evidence from comparable work first. Seek a new observation only when independently required or when it could resolve a consequential question about performance that the evidence leaves open. To investigate your own choices, keep your first sketch before trying another name. Which replacements did you consider or dismiss, and why? Try the competing expressions on separate sketches of the same situation. What do you find yourself tracing on each? On a new task, did the wording help you recall a familiar check, or did you start constructing and justifying alternatives differently? Compare the proposals and grounds, even when you made the same final choice (C.39:4.3.4). To investigate a colleague’s first use on unfamiliar work, give them that work and the proposed wording. Let them make an attempt before prompting. To check what they looked for first, use the work they produced or ask them to retrace the attempt, allowing for what the record or recollection may omit. If the effect of a cue matters, ask directly for the operation after a miss. Success with that prompt gives you a reason to investigate the cue. Difficulty even with the prompt calls for a closer look at the operation, the information available and the practitioner's preparation. When comparing wordings, keep the view fixed. When comparing views, give access to the same facts. For claims across languages, account for each language covered. For first encounters with the wording, use comparably prepared readers who have seen neither version. Give each reader one version. If the test concerns recalling a familiar operation, check their earlier preparation. To test discovery without a prior demonstration, use readers who have also had no preview of the intended move. A later attempt can show what someone does after that help.

Record the decisive comparison with the naming decision (§4.3) and make the settled use retrievable through F.17 where needed.

#### F.18:4.4 - Public Term Rows

A durable local name needs no row. For public, Core-facing, durable-across-context or cross-context reuse, try the citation in F.17:6. If an existing designation and its reference suffice, use them. When the citation needs a term row, test the current F.17 entry with the exact objects already recovered here. Public or durable reuse alone creates no Bridge.

The F.17 entry must be able to recover:

- the governed value and its kind;
- the locator for the pattern containing its defining or testing rule;
- the NameCard episteme, selected Tech designation and any Plain designation needed for the naming use;
- the effective by-value reference scheme, exact F.17 scheme-based SenseCell, and any separate local-sense basis relation;
- each obtaining F.9 Bridge the intended use relies on.

If the row use relies on a correspondence between different `<ReferenceScheme, LocalSenseClaim>` projections, its rationale or notes must cite the separate affirmative C.2.1 claim for the exact action, direction, rule, and tolerance, plus that claim's current A.10 or B.3 reliance.

The F.17 result must contain one row for one naming decision and state its supported citation use. Add a blocked-use claim only when an independently grounded overreading changes understanding or action, as F.19 explains.

If the entry cannot do this, keep the durable name and NameCard local and mark the public row pending. Do not repair or emulate the missing row inside F.18.

##### F.18:4.4.1 - Cross-Projection Use and Reliance

Open this branch only when one named reuse must relate different `<ReferenceScheme, LocalSenseClaim>` projections. Compare the exact F.17 cells. Another expression under the same projection is a designation question and gets no Bridge. Different projections open the F.9 question; a different scheme is only one way projections can differ and proves no relation.

Test the F.9 predicate and cite a Bridge only when it obtains. With no current correspondence use, create no Bridge or use claim regardless of scheme count.

For a proposed direct use, test whether the Bridge suits this action in this direction under this correspondence rule and tolerated loss (F.9 §4.2). State a supported judgement as a separate current C.2.1 claim whose EntityOfConcern is that Bridge. If the evidence leaves suitability open, identify the missing ground instead. For a use through several Bridges, cite each and check what survives the complete chain (F.9 §14.7). Establish reliance on the combined result for the proposed use.

For an affirmative named-use claim, recover the independently established direct evidence relations and their descriptive A.10 evidence-provenance account. `RelianceDisposition=pass` supports only this bounded use and requires the evidence demanded by the claim and its direct rule.

Use B.3 only when an actual named assurance claim is current. If a direct rule requires such a claim and it is missing, return `assurance-needed` and recover that claim before opening B.3; materiality alone creates neither a claim nor a positive result.

A failed or non-passing claim or reliance stops or narrows the use. Neither the A.10 nor the B.3 route authorizes the use or proves that it occurred.

If the reuse did occur, recover the claimed result under its own rule: actual Work through section 5.3, an assertion episteme under C.2.1, publication under E.24.PUB, a direct relation under its predicate, or an operation application under A.6.1. Name a `BoundedModelUseStructure` only when that selected structure changes the sense or naming use.

Until the Bridge, separate claim, and required reliance are current, keep the names local or record the unresolved alignment. A reference-scheme or model-use-structure difference alone supplies neither a premise nor governed-value identity.

#### F.18:4.5 - Model refinement, abstraction and relative levels

Use these NameCards when project or teaching texts need a shared name for a model comparison. B.5.MR defines two relation kinds and one kind of inquiry-relative level, each a local `U.Kind`. A pair of models can stand in one of the relations. Constructing or selecting a model is Work.

For the shared ReferenceScheme fix an inquiry and an interpretation. Each admissible completion satisfies its model's assertions and yields an answer to that inquiry. Include the probability claims when they matter. When the models differ in language or detail, show how to read every admissible completion of C in the terms of A with the same answer to the inquiry. Refinement requires at least one completion of C, with every completion of C satisfying A under that interpretation. A is then an abstraction of C. For strictness A must allow an answer C excludes. Within a chain established this way, models admitting the same answers share a level. Equal answers across branches can coexist with incompatible constraints.

| NameCard and governed value | Exact local sense and selected Tech designation | Candidate comparison and selection | Lineage and reopening |
| --- | --- | --- | --- |
| `NC-MODEL-REFINEMENT`; B.5.MR:4.2 refinement relation kind | **model refinement**: C refines A exactly when the feasible-preservation test above holds. Strictness adds exclusion. | Refinement retains the specification-theory comparison. Stronger model can suggest quality; specialization can mean type restriction; detailing can change expression alone. Concretization has a separately defined mathematical use in abstract interpretation and is not an unqualified English alias here. | Retains the established English designation and states its converse. Reopen when the predicate, inquiry interpretation or supported construction changes, or repeated use confuses preservation with accuracy. |
| `NC-MODEL-ABSTRACTION`; B.5.MR:4.2 converse relation kind | **model abstraction**: A is an abstraction of C exactly when C refines A under the same comparison. | Abstraction names the converse without promising a unique inverse construction. Generalization can mean a wider empirical claim; weakening can suggest lower quality; lifting has source-dependent direction and may construct a fine-scale state. | Makes the converse of the existing comparison explicit. Reopen when the predicate changes or readers repeatedly recover omission of visible detail without comparing assertions. |
| `NC-MODEL-ABSTRACTION-LEVEL`, B.5.MR:4.3 inquiry-relative level of model abstraction | **Level of model abstraction** when reading towards more abstract models. **Level of model refinement** when reading the same order towards more concrete models. In an established chain, a strict step changes the answers the models admit for the inquiry. | These names identify what is ordered and the direction of reading. A level of detail concerns a representation, a composition scale identifies the constituent or encompassing whole under a stated part–whole relation, and a metamodel can govern construction of a model. Each has its own comparison. | F.17:12.6 records both expressions for one governed value. Reopen the choice if the comparison changes or readers apply it as a global rank of disciplines, publications or languages. |

When choosing names across several structures, run the candidates through a connected paragraph. Can a reader refer to the architecture, one group, a function in the group, and the device that implements it? A name for a position and a name for its occupant can both be ordinary words. Two explicit verbs may resolve the ambiguity more cheaply than a new term. At an entry that can be read alone, restore whatever qualifier the next action depends on. [Name positions and follow their occupants through other structures](https://fpf.tools/C.29.PO:4.3.1)

For each meaning the instruction and local rules allow, work out what a colleague would be directed to inspect or change. If the work differs, find what settles the meaning before that action. A claim about an actual unprompted choice needs evidence from before any hint (§4.3.2). *Level* can suggest height without suggesting any component relationship. *Scale* can suggest extent, which helps ask what holds for the instrument and for the assembly it serves. It can equally suggest a length, a drawing ratio or the amount of work. For a claim, name the relation that would make it true. For an instruction, say what the reader is to do with that relation, for instance check whether a part belongs to an assembly or install it there. A service tier, a place in a procedure, and a position in the product breakdown can each be called a level in familiar speech. Reserve the shorter form for a passage where the intended use is recoverable. [Ordinary English uses of level](https://dictionary.cambridge.org/dictionary/english/level) · [Ordinary English uses of scale](https://dictionary.cambridge.org/dictionary/english/scale)

A technical name must work in a sentence about any member of the kind. For a System write *at the scale of the subsystem* and *at the scale of the system it forms part of*. To ask where a part belongs, use “Which assembly, if any, incorporates this part? Does a larger system incorporate that assembly?” In a station the pump is a component of the pump unit and the unit is a component of the station. The drawing can omit the unit where its identity makes no difference. In a view, count the links that it actually shows. If the claim is about direct membership in the installation, follow the installed connections and check each component against the assembly rule (A.1 §4.2.1). A drawing that omits the unit may link two systems one step apart on paper and two steps apart in the plant. Where a project uses *system level* with a defined decomposition, retain that local term. For the general position of a part or whole under a specified kind of parthood, use *holon scale*.

Try two kinds of sentence. A practitioner speaking to a peer can say “I am considering three systems at different scales: the pump, the engine it forms part of, and the aircraft that incorporates the engine.” A designer can say “In our maintenance model I distinguish the aircraft as a whole, the engine as a subsystem of that aircraft, and the pump as a subsystem of that engine.” In the first, the pump, engine and aircraft are the systems being related. In the second, the analyst chooses the reach of the account. The pump’s size, its flow rate and the drawing ratio each require a different comparison. In a terse handover “at three scales” alone leaves those readings open.

For a general Method pattern use *at different scales within a method*, specifying *from the whole method to its submethods* on first use. For actual Work use *at different scales within a single piece of work*, specifying *from the whole job to its constituent actions*. In a formal discussion, *scales of method composition* and *scales of work composition* are explicit about the relation. When the relation is already clear, a pattern can refer to *the scale of a submethod* or *the scale of a constituent action*. Use these expressions in complete claims: “A method can admit two alternative submethods”; “a constituent action of this job can finish before the whole job does”. To ask about enactment, change the predicate: “Which method did this action enact?” C.39.SA:4.3 shows how to retain such types in an explanation written in disciplinary language.

One method may be used around a table or across an enterprise. “Methods on different scales” can suggest that difference in deployment. For composition say *the acceptance method and its submethods*. For grouping by contribution say *the planning and tracking layers of the control architecture*, and identify what crosses the boundary. When planning supplies a target and tracking corrects deviations from it, the two functions can be implemented by one controller. The overall method may incorporate a planning method and a tracking method. To establish that further claim, identify the ways of working and the arrangement that calls for them. C.43 and C.32.LCA relate these decisions to what is to be controlled.

In conversation, *reduce the scale of the work* can ask someone to reduce the assignment. *Layers of a method* can identify different contributions to the same activity, including ones performed together. Ask which supports which when the inference requires that relation. For a model of the same subject, keep *the model’s level of abstraction*. [Library.Reference:6.2.2](https://fpf.tools/Library.Reference:6.2.2) gives the terms and their stable citations.

For models of the same pump, ask “At what *level of abstraction* does this model describe the design?” A design that requires one seal material can be more concrete about material than a design that permits either of two. Check inclusion of permitted designs, the feasibility of a retained design and a previously feasible choice of seal material the restriction excludes. *Level of model refinement* follows the same order towards more concrete models. *Degree of abstraction* is a familiar way to ask how much the model leaves open. To report a numerical degree or an ordinal grade, give the rule that assigns it. C.29.PO:4.3 distinguishes the uses of *level*, *degree*, *tier*, *rank* and *ladder*, including Pearl’s *ladder of causation*. C.30.STRAT:4.3 helps interpret a source using those words in another sense.

For the systems-thinking use of *scaleless*, the decisive question is what the author is naming. Is it the scope of a method, a method calling itself again, or a single inference in which one scale constrains a conclusion at another? Physics also distinguishes the flow of effective descriptions from scale invariance in a specified regime. The six NameCards and their F.17 citation rows are in Library.Reference:6.2.2. Use the explicit designation where the short adjective would change the reader's inference.

In ordinary speech a team can say “the local model is more concrete about where the check may take place” and name the choice it has fixed. *Refining a model* and *abstracting a model* name the work of constructing or selecting one. The comparative adjectives describe the models once a strict difference has been established.

F.17:12.6 gives the three citable rows and the exact sense cells for this comparison. Source-specific uses of concretization, idealization and lifting retain their own definitions.

Try the proposed name in a contrast the user must be able to make. For example, “At the same composition scale, refine the model. In the refined model, turn from the whole to its parts.” *Move to another level* erases which operation comes first. *Change the model* fits only the first instruction when the parts were already represented. *Change the composition scale* fits the second. The second can leave the model unchanged.

For a second example, ask “Which result must one activity receive from the other before it can start?” Then ask “What would both activities need at the same time?” For the first, trace what each activity needs to start back to its possible sources. Establish that a start is possible. For each result in question, could work start without receiving that result from the other activity? Include other contributions it can still supply and any permitted alternatives. If timing matters, check whether the start would still be possible in time. If either of two results will do, the start may depend on the other activity without requiring either particular result. The second question changes the relation under study. Compare what each activity needs and when. For common resources, compare the simultaneous demand with what is available then, allowing for a single contribution that can serve both. Independent starts can still lead to competing claims on one machine. *Change of grade* would send the practitioner looking for a scale. Name the change in terms that preserve what to do next. [Tracking structural coordinates in reasoning](https://fpf.tools/Library.Reference:7.3.2) gives the names and their competing readings together.

**Try the names with different agents.** For example, “The engineer reasons with several structural coordinates. The editor tracks those coordinates to show where the engineer has changed the comparison.” The engineer can draw a sound conclusion without explicitly tracing the changes. The editor can track a single difficult change. Substituting *tracking* for the first activity would attribute a further operation to the engineer. Keep distinct names where the two activities can vary separately. Test *several structural coordinates* by asking which values on which scales are needed together. Following a component to the machine it belongs to involves a change of composition scale. Tracing which supply powers the machine can add a relation without adding another scale. “The engineer reasons across structures” fits when the result depends on connecting the parts of the machine to the network of supplies. Ask where the engineer uses that connection. Two drawings of the same arrangement alone would give no grounds for that attribution. To identify who supplied the machine and who maintains it, we may need just two relations. Name the relations and any positions the argument uses. When several partial orders matter, *multilevel* could send the practitioner looking for one hierarchy, and *multistructural* leaves open how the comparisons affect one another.

