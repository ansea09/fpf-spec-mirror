---
chunk_kind: "child"
pattern_id: "C.30"
pattern_title: "Architecture and Selected-Structure Adequacy"
section_id: "C.30:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30/C.30__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.30 — Architecture and Selected-Structure Adequacy"
  - "C.30:4 — Solution"
line_start: 83020
line_end: 83480
dependencies:
  - "A.1"
  - "A.10"
  - "A.15"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.6.3"
  - "A.6.F"
  - "A.6.P"
  - "A.7"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.2.P"
  - "C.25"
  - "C.28"
  - "C.29"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.P"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.32"
  - "C.32.ADA"
  - "C.32.ADR"
  - "C.32.CONWAY"
  - "C.32.MLAO"
  - "C.32.P2S"
  - "C.32.PAD"
  - "C.33"
  - "C.34"
  - "C.35"
  - "E.10"
  - "E.10.D2"
  - "E.17"
  - "E.17.0"
  - "E.17.1"
  - "E.17.2"
  - "E.18"
  - "E.24.PUB"
  - "F.18"
  - "G.5"
  - "G.6"
keywords:
  - "ArchitectureClaim"
  - "ArchitectureOf@Context"
  - "ArchitectureRelation"
  - "actual and candidate architecture"
  - "architecture question"
  - "grounded architecture"
  - "next architecture move"
  - "selected structure"
---

### C.30:4 - Solution

To find the subject of an architecture question, trace the result at issue to the work or arrangement that could supply it. Where a handover matters, identify who supplies what to whom. If several operations need the same resource, check how they share it, even where nothing passes between them. To distinguish a constituent from an outside supplier, look for the connection required for inclusion under the construction rule for that whole ([A.1 §4.2.1](https://fpf.tools/A.1:4.2.1)). For a new design, work back from the required result to what each operation would need and try assigning it to a participant able to supply it. [A.22 §4.1](https://fpf.tools/A.22:4.1) explains how to select a structure once the relations are known. For a claim about actual organization use §4.1 to determine what is known about whether the relation obtains. A candidate or expected arrangement can support a conditional explanation or a design. When the open question is what a description represents, use :4.2 or C.30.AD. For a question about what happened, use what is established about the operation and its actual configuration. Which arrangements fit the evidence? Establish that at least one fits and that the possibilities cover the actual configuration. A conclusion common to all follows even if the configuration itself remains open. Where they disagree, work back to the connection on which the answers depend. What could it have changed in the work or the records? If no accessible difference survives, leave the disputed fact open. To act while the fact remains open, look for a move that works across the arrangements the decision maker cannot distinguish in time ([C.29 §4.1.2](https://fpf.tools/C.29:4.1.2)). Using the restrictions of a design to narrow that search requires grounds that the actual operation respected them ([§5.1](https://fpf.tools/C.30:5.1)). For an explanation, follow the relations that account for the required property. When the recipient needs a design, take the intended use, what it depends on and any binding limits to C.32.P2S. Use them to propose and test how the parts could work together. The account can end when it supplies the finding, explanation, design contribution or next action that the recipient asked for.

In C.30, the EntityOfConcern is one identified subject of the current claim: the described holon, an `ArchitectureRelation` occurrence, a selected structure, or another subject object. A claim episteme, description, diagram, or publication is not a proxy EntityOfConcern for a world-side relation or structure. Description hygiene supports this boundary but is not the center of C.30.

C.30 provides a bridge from the holon, architecture relation, or selected structure to a separately constituted architecture-description episteme only when durable description use changes the architecture move. `C.30.AD` carries the full general architecture-description EntityOfConcern: multi-view description sets, viewpoint-based views, correspondences, source return, freshness, specification use, and publication boundary. `C.30.AD.BA` carries built-asset architecture-description, asset-information, digital-twin, and reference-designation specialization. Generic episteme, view, viewpoint, publication, form, representation, and carrier machinery remains with C.2.1, E.17.0, E.17.1, E.17.2, E.17, E.24.PUB, and C.29. C.30.ASV carries the selected-structure-to-view branch; C.30.TFS-REL, C.30.LCA, and other named subpatterns carry their direct structure relations and claims.

C.30 does not mint `U.Architecture` and does not redefine `U.Viewpoint`. It defines `ArchitectureRelation` and the architecture claim form. It also supplies the question card and rules for using selected architecture-relevant A.22 structures in one architecture question, recovering structure kind, concern, admissible use, and inspected-material use, choosing the first move, routing characteristic claims, using small boundary notes, and opening the thin description bridge. It does not make descriptions or views conform merely by form and does not test every structure-specific view. Generic rules about publication, deontic permission, promise, evidence sufficiency, assurance, decision, gate passage, Work authorization, or release authorization remain in the patterns that define or test those claims.

#### C.30:4.1 - Direct architecture relation and architecture claim

C.30 keeps one subject-side relation and one claim-bearing episteme distinct.

**Direct relation kind.** `ArchitectureRelation` is the direct dependent `U.Relation` defined here between exactly two actual participants:

1. `architectureBearingHolonRef` — the `U.Holon` whose realized organization is at issue; and
2. `selectedArchitectureStructureRef` — one `U.Structure` selected under A.22 from declared constituents, obtaining subject-relation occurrences, applied constraints and invariants, and an admissible-use frame.

The relation is applicable only when the structure's constituents and selected subject-relation occurrences are recoverable for that holon or its admitted constituents and the structure is being used as architecture-relevant organization of that holon. Within that scope the relation obtains exactly when the selected structure is constituted under A.22, every selected subject relation required by that structure passes the obtaining test defined for it, and those constituents and relations organize that holon in the declared way. A design or a diagram can identify the structure to examine. So can a stated constraint on the arrangement or its use. An affirmative claim about the holon needs grounds that this structure actually organizes it.

Count one occurrence for as long as the same structure continuously organizes the same holon in that way. A different holon, a differently identified A.22 structure, or cessation followed by later renewed obtaining yields another occurrence. A changed concern, claim scope, effective reference scheme, description, viewpoint, view, representation, publication, or carrier does not by itself reidentify or create the relation. For a statement that the structure organized this holon, the relation and its grounds can suffice. For a count or a reference to a particular occurrence use [A.6.REL §4.2](https://fpf.tools/A.6.REL:4.2). A gap in the observations alone leaves continuity open.

**Architecture claim episteme.** `ArchitectureClaim` is an ordinary C.2.1 `U.Episteme`, not the direct relation and not a new architecture kind:

```text
ArchitectureClaim ::= {
  claimEpistemeRef: U.EpistemeRef,
  entityOfConcernRef:
    describedHolonRef | architectureRelationRef | selectedStructureRef,
  effectiveReferenceScheme: EpistemeInterpretationScheme, byValue,
  claimScope?: U.ClaimScope, byValue,
  content: {
    describedHolonRef: U.HolonRef,
    architectureRelationAssertion:
      obtains | doesNotObtain | unresolved | candidateOrExpectedOnly,
    architectureRelationRefs?: FinSet(U.RelationRef),
    selectedStructureRefs?: FinSet(SelectedStructureReference),
    candidateOrExpectedStructureClaimRefs?: FinSet(U.EpistemeRef),
    structureKindRefs: FinSet(ArchitectureStructureKindRef),
    architectureConcernClaimRefs?: FinSet(U.EpistemeRef),
    architectureConcernCue?: Plain recognition wording,
    admissibleUse,
    nonAdmissibleUse?
  },
  modelUseStructureRef?: SelectedStructureReference,
  empiricalGroundingRelationRef?: U.RelationRef
}
```

The C.2.1 identity basis is the exact content, one `entityOfConcernRef`, and effective reference scheme. Each by-value scheme in this pattern uses the C.2.1:4.1.2 range `EpistemeInterpretationScheme` and must supply the rules for reading the episteme or claim content named by that form, including its designations, predicate meanings and polarity. `claimScope` qualifies what the claim covers. `modelUseStructureRef` appears only when one independently selected bounded-model-use structure changes structure interpretation or selection for this receiving use. `empiricalGroundingRelationRef` names a separately obtaining grounding relation; neither grounding nor the optional model-use structure is an `ArchitectureRelation` participant.

For an affirmative actual claim, every `architectureRelationRef` resolves to an obtaining occurrence whose participants and predicate satisfy the settlement above, and every `selectedStructureRef` is the structure participant of one of those occurrences. A negative, unresolved, candidate, required, desired, or expected claim can remain truthful claim content without an obtaining occurrence; it uses no invented positive reference. A description, diagram or decision record can carry that claim. A decision can itself establish a relation if a rule gives the act that effect. Identify the act, the operative rule and when the relation takes effect. Where the rule requires further action, establish its completion and what then holds ([§5.1](https://fpf.tools/C.30:5.1)).

Earlier consumers may still say “open the `ArchitectureOf@Context` form in the current C.30 edition.” In this edition that legacy retrieval instruction resolves to the `ArchitectureClaim` form plus the separate `ArchitectureRelation` settlement above. The suffix supplies no field, participant, scope, scheme, grounding, project identity, or relation fact, and new records use the current names.

**EntityOfConcern bridge.** C.30 may make the described holon, one `ArchitectureRelation` occurrence, or one selected structure the EntityOfConcern of a claim. A later architecture description independently chooses the holon, relation occurrence, or structure it describes under C.2.1; it does not use a claim record as a world-side proxy. Publication occurrences, forms, representations, and carriers remain separate.

#### C.30:4.1a - Holonic architecture modes

Recover the holonic architecture mode before applying MHT, structure, description, or mathematical-lens language:

| Mode | EntityOfConcern | Admissible C.30 use | Boundary |
| --- | --- | --- | --- |
| Direct holonic architecture mode | One `ArchitectureRelation` between a described holon and an actual selected structure, plus any C.2.1 claim about it. | Recover the actual subject relations, selected structure, architecture relation, structure kind, concern, admissible-use frame, and first move. | Do not apply MHT merely because the architecture has levels, scopes, parts, modules, or views. |
| Architecture-bound holon mode | An architecture residual raises a whole-reidentification question for a candidate result holon. | Use C.30 only for the actual-relation or modal-claim architecture residual; use `B.2` or `B.2.P` when whole reidentification is current. | `MHTTriggerProfile` is not a general architecture heuristic. |
| Description, record, or mathematical-use question | A description, view, diagram, dashboard, model, source relation, publication form, or mathematical result is under examination. | Use `C.30.AD`, `C.30.AD.BA`, `C.30.ASV`, `E.17`, `A.10`, or `C.29` for the question, under that pattern's entry conditions. A claim-bearing description or view may itself be an episteme holon. To study its own architecture, identify which claims belong to it and how their relations organise its content. In an argument, distinguish a stated premise from an outside source it draws on. Apply the holon and structure tests to that content (A.1 §4.3, A.22, C.2.1). | Its identity and adequacy do not establish the described subject's architecture or an MHT. |

#### C.30:4.1b - Evolutionary-engineering architecture candidate bridge

Use this bridge when an open-ended search, quality-diversity archive, current pool, front, or selected set contains possible architecture moves. The archive or front is not an actual architecture relation. It becomes C.30 material only when the claim names the described holon, the existing or candidate structure and structure kind, the affected architecture characteristic, and the next architecture move.

```text
ArchitectureCandidateMove:
  candidateMoveClaimEpistemeRef: U.EpistemeRef
  architectureClaimRef?: ArchitectureClaimRef
  describedHolonRef:
  currentArchitectureRelationRefs?: FinSet(U.RelationRef)
  currentSelectedStructureRefs?: FinSet(SelectedStructureReference)
  candidateStructureRefs?: FinSet(SelectedStructureReference), for independently identified structures
  candidateStructureProposalRefs?: FinSet(U.EpistemeRef), when separate proposal epistemes are used
  candidateStructureKindRefs:
  affectedArchitectureCharacteristicRef:
  candidateMoveClaim:
  candidateSetOrArchiveRef:
  selectedSetResultRef?:
  localChoiceRef?:
  patternUseRecommendationRef?:
  workPlanRef?:
  workEntryReadinessRef?:
  gateDecisionRef?:
  performedWorkRef?:
  stopCondition:
```

`ArchitectureCandidateMove` is a claim note about a possible structural change. It records why a generated, retained, front-member, or selected-set variant can be considered as architecture material; it is not an obtaining `ArchitectureRelation`, work plan, local choice result, declared selected-set result, publication occurrence, decision, performed Work, or new kind. Candidate structure content remains modal until the structure is constituted and the architecture predicate obtains. Recover the proposed organization from `candidateMoveClaim` or a named proposal episteme even when no selected structure can yet be identified. References to identified structures can supply comparison targets without establishing the proposed architecture.

To develop another architecture candidate, follow one dependency from the current proposal to something a participant needs. Try supplying it elsewhere, removing the need for it or changing when it becomes available. Compare the effect on the characteristic the recipient cares about under the same operating conditions (`C.40` §4.1). Use `C.18` for an account of the candidates produced, the archive or the current front. Use `C.19` to decide how to treat the live pool, `G.5` to declare a selected set and `C.11` for a local choice. If you make an architecture result available to an audience, use `E.17` for a source-backed publication face and return to source, and `E.24.PUB` for the publication occurrence, particular expression, carrier, audience, bounded use, and availability. Identify a reusable form separately when its rules are needed. Cite `E.11.PUR` for a recommended FPF pattern use. Use `A.15.2`, `A.15.5`, `A.21`, or `A.15.1` when the move enters planning, work-entry readiness, a gate decision, or performed Work. For the architecture claim, establish which holon and current relation are at issue, which candidate structure matters, which characteristic may change and which next use is admissible.

Architecture-move wording creates no root `U.Move`, structure, relation, WorkPlan, readiness relation, gate decision, performed work, decision, or source-use claim by itself. When source wording uses “move” outside this architecture-candidate use, restore the concern through `E.10.MOVE` and name the pattern that defines or tests the recovered claim.

When the useful next work is synthesizing candidate architecture variants rather than judging or repairing one actual relation, stop the C.30 question card after naming the described holon, the distinction between current and candidate structure, the structure kind, the concern, the admissible-use frame, and the next admissible use. Use `C.32` only to build the candidate architecture palette. When another claim becomes current, use the pattern that defines and tests it. Use `A.19.CPM` for comparison, `A.19.SelectorMechanism` for selector-policy use, `G.5` for selected-set result declaration, `C.11` for final local choice, `C.32.PAD` for a project architecture decision, `A.10` for evidence, `B.3` for assurance, `A.20` for an internal-constraint result, `A.21` for a named gate decision, the direct domain pattern for the release claim, and `A.15` for Work. For audience publication, use `E.17` for the source-backed face and source return and `E.24.PUB` for the publication occurrence and audience availability.

#### C.30:4.2 - Conditional architecture-description bridge

C.30 does not define a second local `ArchitectureDescription` record shape. `C.30.AD:4.1` defines the architecture-use specialization of the canonical C.2.1 episteme. C.30 admits only a bridge when durable description use changes the first architecture move.

The minimum bridge recoverable in C.30 is:

```text
C30ArchitectureDescriptionBridge minimum:
  architectureDescriptionRef: U.EpistemeRef
  entityOfConcernRef: exactly one described holon,
    obtaining ArchitectureRelation occurrence, or selected U.Structure
  effectiveReferenceScheme: EpistemeInterpretationScheme, byValue
  architectureClaimRefs?: bounded claim content or trace
  selectedStructureRefs or structureKindRefs:
  architectureStructuralViewRefs?: only for description epistemes
    with independently obtaining E.17.0 viewpoint conformance
  viewpointConformanceRelationRefs?:
  admissibleUse:
  nonAdmissibleUse?:
  correspondenceClaimOrRelationRefs or sourceReturnCondition?:
    only when reuse, cross-view use, or source return is needed
  freshnessClaimRefs?: only when currentness bounds admissible use
```

This bridge does not mint another description definition, local view-membership relation, subject-side architecture relation, selected structure, or truth fact. It lets the C.30 reader say why a description episteme matters for the next architecture move. Apply `C.30.AD` whenever the description itself becomes the EntityOfConcern under repair or the full mechanism is needed: multi-view description-set use, viewpoint conformance, correspondence, source return, freshness, specification-use boundary, representation and publication boundaries, or reusable architecture-description use.

An architecture-description freshness claim is canonical in `C.30.AD:4.4`. C.30 may point to it only to bound admissible use of the first architecture move; it is not empirical grounding, publication currentness, evidence sufficiency, or assurance.

#### C.30:4.3 - Publication-use boundary

An architecture description or its publication does not by itself establish deontic permission, promise, prescription, evidence sufficiency, assurance, decision, gate passage, work authorization, release authorization, source authority, or publication-use authority. Use `C.30.AD` for the description boundary and the pattern that defines or tests each separate claim.

```text
ArchitectureDescriptionPublication@Project ::= {
  sourceEpistemeRef | sourceViewRef,
  publicationViewpointRef?,
  publicationScopeId,
  claimScope?,
  effectiveReferenceScheme?,
  modelUseStructureRef?,
  mvpkFaceRef,
  publicationFormRef?,
  sourcePinSetRef,
  audience,
  admissiblePublicationUse,
  nonAdmissiblePublicationUse?
}
```

`ArchitectureDescriptionPublication@Project` is subordinate to E.17 and MVPK machinery. It records the publication of one source episteme or episteme-lane view. `publicationViewpointRef?` names the publication-side viewpoint only when MVPK needs one; it is not an architecture viewpoint and not a TEVB viewpoint. `mvpkFaceRef` is a publication-lane face reference, not an alternative source episteme, source view, or source relation.

Model cards, system cards, and evaluation harness reports enter C.30 through the same publication boundary or source-relation boundary. They may describe a model, deployed AI system, architecture claim, evaluation harness, or policy, but the architecture move needs the actual or candidate structure distinction, an obtaining `ArchitectureRelation` only when its predicate is satisfied, a bounded `ArchitectureClaim` when claim content is needed, and the pattern for any proof, release, or gate claim.

```text
ModelCardOrSystemCardBoundaryNote@Project ::= {
  sourcePublicationRef,
  entityOfConcernRef,
  entityOfConcernKind:
    model | deployedAISystem | architectureClaim |
    evaluationHarness | policy | otherDeclared,
  architectureStructureKindRefs?,
  intendedUseScope,
  evaluationScopeAndKnownLoss?,
  deploymentInterpretationOrUseMismatch?,
  evidenceOrAssurancePatternLocator?,
  nonAdmissibleUse?:
    notArchitectureAdequacy | notSafetyProof |
    notReleaseAuthorityByPublicationAlone
}
```

For an architecture use of the card or harness, recover the structure kind at issue. For a separate evidence, measurement, causal, assurance or decision claim, use its governing pattern; that question may need no architecture claim.

#### C.30:4.4 - Architecture name formation

The word `architecture` is shorthand only after the described holon, selected structures or the structure content under examination, structure kind, architecture concern and admissible-use frame, and use of inspected material as source, description, view, representation, or publication form are recoverable. Without those qualifiers, it is a recovery trigger, not a stable FPF term.

```text
ArchitectureNameFormationRule:

If a text says "<X> architecture", the phrase is precise only when the following are recoverable:
  describedHolonRef,
  actual subject relations or the basis for a negative, unresolved, candidate or expected claim,
  architectureRelationRefs only when those relations obtain,
  claimScope? when claim coverage changes use,
  effectiveReferenceScheme for any claim episteme,
  modelUseStructureRef? only when that structure changes interpretation or selection,
  structureKindRef = <X>StructureKind or a declared local classifier,
  selectedStructureRefs for an actual affirmative claim or the supported content for the stated alternative,
  architectureStructuralViewRefs only when a conforming view episteme is being used,
  admissibleUse,
  nonAdmissibleUse?.
If <X> is not a declared structure kind, the phrase is plain recognition wording only.
```

| Phrase | Required recovery |
| --- | --- |
| functional architecture | `structureKindRef = FunctionalStructure`; functions, effects, capabilities, and functional dependencies named as structure content; transformation-flow structures, paths, and flow valuations are assigned to `TransformationFlowStructure` or `C.30.TFS-REL`. |
| modular architecture | `structureKindRef = ModuleInterfaceStructure`; A.6.M `ModuleInterfaceClaim` content, selected dependency structure, independently identified interface specifications, substitutability rule, and change policy. Cite a direct module relation only after its predicate is defined and current facts make it obtain; the claim record is not that relation. |
| logical architecture | `structureKindRef = DeclaredLogicalStructure`; local definition says whether `logical` means information relation, functional relation, runtime relation, responsibility relation, allocation relation, or another relation class. |
| physical architecture | `structureKindRef` in `{MaterialSpatialStructure, PlacementDeploymentStructure}` or a locally declared physical structure kind. |
| control architecture | `structureKindRef = ControlStructure`; an LCA record may describe the control structure, but use the dynamics, temporal, causal, evidence, safety, or assurance patterns for any separate proof claim. |
| information architecture | `structureKindRef = InformationDataStructure`; recover the information-bearing entities and selected relations. Include residence, schema, meaning, persistence, provenance, custody or source-return conditions where they determine that structure or its receiving use. |
| security architecture | `structureKindRef = SecurityTrustBoundaryStructure`; recover protected asset or effect, trust boundary, adversarial path, authority or privilege relation, secure-default or hardening boundary, and the pattern for any evidence, assurance, or gate claim. |

#### C.30:4.5 - Architecture characteristic assignment

C.30 identifies the bearer before any `quality`, `fitness`, `measure`, `metric`, `score`, `modularity`, or `ility` wording carries an architecture-adequacy claim. Those words cue recovery of the bearer and the characteristic being claimed.

```text
ArchitectureCharacteristicAssignment:

A. SystemQualityAffectedByArchitecture
   Bearer: described U.Holon, named product holon, or named system holon
   Applicable pattern: C.25 Q-Bundle or C.16
   Trace the effect of the arrangement on what this whole can do or sustain.

B. ArchitectureStructuralCharacteristic
   Bearer: one selected U.Structure, obtaining ArchitectureRelation,
           actual subject relation or constraint, or separately admitted
           module or interface relation
   Applicable pattern: C.16, A.17-A.19, C.25, or the direct
                      characteristic-space or Q-bundle pattern
   State which connections or constraints have the property in question.

C. ArchitectureDescriptionOrViewAdequacy
   Bearer: one architecture-description episteme, one view episteme,
           one correspondence model, or one publication-use object
   Applicable pattern: C.30.AD, C.30.ASV, E.17.0, E.17, C.16.Q, or C.16
   Ask which uses that account supports and which distinctions it loses.
```

An `ArchitectureClaim` may state a characteristic claim, but the claim episteme is not automatically the characteristic bearer when its content names the holon, direct architecture relation, or selected structure. Select the bearer using the pattern that defines or tests that characteristic claim. Likewise, a diagram or publication cannot inherit the subject's quality by describing it.

C.30 keeps only a bridge from structural characteristics to Q-Bundle relevance. If the claim says architecture causes an outcome improvement, assign causal use to `C.28`. If a structural characteristic is used as a mechanism, constraint, predictor, proxy, evidence relation or causal hypothesis for a Q-Bundle slot, state that connection and its basis. An ordinary sentence may suffice; `ArchitectureStructuralCharacteristicQBundleClaimLine` organizes the needed distinctions.

**How do I find the connection?** Start with an action the intended use requires. Who supplies each input, draws on a shared resource or must agree before that action can succeed? Can one participant do several of these jobs? Trace any limit to what the work depends on, an applicable rule or commitment, or an assumption made for the comparison. Vary the relation while holding the intended use, binding limits and independent operating circumstances fixed. Follow what changes for the recipient and anyone else affected, including any alternative way to obtain the same contribution. For [independent design choices](https://fpf.tools/C.31:4.1.1), ask which changes force another choice to be reopened. When several characteristics matter, follow the same proposed change into all of them. Combine estimates for the same arrangement under conditions that can occur together. For example, check that reducing delay by adding a server would still fit the power budget. Use [C.32](https://fpf.tools/C.32:4) to construct alternatives and trace the consequences of each under the same conditions. For a preference between them, establish whose criteria apply and [how to compare the results](https://fpf.tools/A.19.CPM:4).

`ArchitectureStructuralCharacteristicQBundleClaimLine` is claim content for first contact, not a `U.Relation` occurrence or reusable relation declaration:

```text
ArchitectureStructuralCharacteristicQBundleClaimLine ::= {
  architectureClaimRef?: ArchitectureClaimRef,
  entityOfConcernRef:
    architectureBearingHolonRef | architectureRelationRef |
    selectedStructureRef | directStructuralRelationRef |
    structuralCharacteristicRef,
  effectiveReferenceScheme: EpistemeInterpretationScheme, byValue,
  claimScope?: U.ClaimScope, byValue,
  structuralCharacteristicCueOrRef,
  affectedQBundleSlotRef,
  relationClaimKind:
    structuralCharacteristicRelevantToQBundleSlot |
    structuralCharacteristicConstrainsQBundleSlot |
    structuralCharacteristicPredictsQBundleSlot |
    structuralCharacteristicProxiesQBundleSlot |
    structuralCharacteristicCausalHypothesisForQBundleSlot |
    structuralCharacteristicEvidenceRelationForQBundleSlot,
  relationGroundingKind:
    modelBased | empirical | causalModelBased | expertJudgement |
    sourceLineageOnly | SoTAActionLineage | reportOnly,
  directRelationDisposition:
    noDirectRelationClaimed | admittedRelationAndOccurrence |
    missingGovernor,
  admittedRelationKindOrDeclarationRef?,
  obtainingRelationOccurrenceRefs?: FinSet(U.RelationRef),
  missingRelationParticipantRefs?,
  proposedPredicate?,
  affectedUse?,
  futureDefinitionNeed?,
  evidenceOrCausalPatternLocator?,
  nonAdmissibleUse?
}
```

The line supports an inspectable next question without claiming measurement, modularity score, evidence sufficiency, assurance, or causal proof. `admittedRelationAndOccurrence` is available only when the direct characteristic, evidence, or causal rule defines the relation kind or declaration, participant meanings, obtaining predicate, applicability, and occurrence identity and the referenced occurrences obtain. `missingGovernor` instead names the actual participants, proposed predicate, affected use, and missing definition need. If no defining rule exists for a needed reusable relation, use A.6.RCD; neither a local token, PatternID locator, nor this line admits one.

**Which way does the inference run?** A structural constraint can rule out every arrangement that would achieve the target. To use it that way, show why all such arrangements need the missing condition. If it constrains only one way to achieve the target, look for another. To support a positive claim, establish what else must hold for the arrangement to supply the result. Check which contributions must come from the same participant, use the same resource or be available in the same period. Establish that one arrangement can meet those limits together ([§5.2](https://fpf.tools/C.30:5.2)).

`ArchitectureCharacteristicQBundleClaim` is the triggered full claim episteme. Use it only when publication, comparison, causal use, evidence reliance, assurance, gate, decision, or reusable cross-case reliance needs a durable bounded claim and the thin line cannot keep the content inspectable.

```text
ArchitectureCharacteristicQBundleClaim ::= {
  claimEpistemeRef: U.EpistemeRef,
  entityOfConcernRef:
    architectureBearingHolonRef | architectureRelationRef |
    selectedStructureRef | directStructuralRelationRef |
    structuralCharacteristicRef,
  effectiveReferenceScheme: EpistemeInterpretationScheme, byValue,
  claimScope?: U.ClaimScope, byValue,
  architectureClaimRef?: ArchitectureClaimRef,
  architectureStructuralViewRef?,
  architectureDescriptionRef?,
  structuralCHRRefs,
  affectedQBundleRefs,
  assertedParticipantRefs: {
    structuralCharacteristicRef,
    qBundleSlotRef
  },
  relationClaimPolarity:
    positive | negative | unresolved | candidateOnly,
  relationClaimKind:
    structuralCharacteristicRelevantToQBundleSlot |
    structuralCharacteristicConstrainsQBundleSlot |
    structuralCharacteristicPredictsQBundleSlot |
    structuralCharacteristicProxiesQBundleSlot |
    structuralCharacteristicCausalHypothesisForQBundleSlot |
    structuralCharacteristicEvidenceRelationForQBundleSlot,
  relationGroundingKind:
    modelBased | empirical | expertJudgement |
    sourceLineageOnly | SoTAActionLineage | causalModelBased | reportOnly,
  directRelationDisposition:
    noDirectRelationClaimed | admittedRelationAndOccurrence |
    missingGovernor,
  admittedRelationKindOrDeclarationRef?,
  obtainingRelationOccurrenceRefs?: FinSet(U.RelationRef),
  missingRelationParticipantRefs?,
  proposedPredicate?,
  affectedUse?,
  futureDefinitionNeed?,
  scopeOrScaleWindow?,
  viewpointRef?,
  qualifiers?,
  witnessExpectations?,
  admissibleSemanticChangeClasses?,
  bridgeOrLossBoundary?,
  admissibleUse,
  nonAdmissibleUse?,
  evidenceOrCausalPatternLocator?
}
```

The full claim keeps the proposal inspectable through assertion polarity, the structural-characteristic and Q-Bundle-slot referents, scope or scale window, viewpoint when it changes interpretation, qualifiers, witness expectations, admissible semantic change classes, and bridge or loss boundary. These are claim-content fields. They neither declare a reusable relation kind nor make an occurrence obtain; a direct relation needs an admitted kind, participants, a defining predicate and applicability rule, and occurrence identity.

Reusable product-quality vocabularies may supply candidate characteristic names. Claim content may connect bearers and Q-Bundle slots. A direct relation obtains only when its participants and predicate pass the test defined for it. Use the applicable patterns for measurement, modularity scoring, reusable-structure accounting, bespoke-residue accounting, evidence, assurance, gate, causal, and scale-audit claims.

#### C.30:4.6 - Relation to structural views

Use `C.30.ASV` to test structural-view adequacy for an architecture-description episteme about one selected structure. E.17.0 separately admits that same episteme as `U.View` through independently obtaining conformance to a viewpoint. C.30 defines `ArchitectureRelation` occurrences, bounded `ArchitectureClaim` content, and, only for durable description use, how its `ArchitectureDescription` bridge cites structural views. Hidden or lost structure, correspondence, source or reliance relations, and source-return boundaries stay explicit when a conclusion, its grounds or an action depends on them. `C.30.AD` defines the full description mechanism.

A diagram, model, table, selected transformation-flow diagram, mathematical graph description, LCA diagram, C.29 lens output, ADR, dashboard, generated explanation, or other publication face may carry an architecture description or an architecture structural view. It does not become the architecture, and it does not become a conforming view only because it looks like a view.

To find out what a view may hide, start from a fact the recipient needs to establish or an operation to plan or explain. For a fact, try changing it while keeping the view unchanged. For an operation, trace its inputs, control and timing as in §4.5. Compare those dependencies with what the view shows. Report any missing connection or difference that would affect the work. An ordinary account can suffice; this note organizes that content when needed:

```text
AffectedArchitectureStructureNote:
  architectureClaimRef:
  affectedStructureKindRefs:
  affectedStructureRefs?:
  affectedArchitectureStructuralViewRefs?:
  acceptedOrSuspectedViewLoss?:
  sourceReturnCondition?:
  nextAdmissibleUse:
```

This note only names affected architecture structure for the next architecture use. For a separate decision, ADR-publication, gate-passage, evidence-sufficiency, or release-authorization question, use the pattern that defines or tests that object or claim.

#### C.30:4.7 - Minimal boundary notes

Use these notes when a common architecture phrase is close to a claim defined or tested by another pattern but full use of that pattern is not yet needed.

Explain enough for the recipient to identify, justify and take the next step in the architecture work. Use a fuller claim or relation record only when its content or independently admitted relation cannot otherwise be inspected, compared, refreshed or bounded. These notes can carry a mathematical-use limit, affected structure or characteristic connection. They are not mandatory preliminary records before using the pattern for a separate decision, measurement or causal question.

```text
InterfaceSignatureBoundaryNote ::= {
  phraseOrArtifactRef,
  apparentClaim:
    interface | signature | port | endpoint | connector | link |
    API | protocol | E.18 transformation-flow relation | E.18 transformation-flow path | mechanism reference,
  recoveredKind,
  claimPatternRefs,
  admissibleUse,
  nonAdmissibleUse?
}

ModuleRelationBoundaryNote ::= {
  phraseOrArtifactRef,
  apparentClaim:
    module | component | package | platform | open architecture |
    recoveredModuleInterfaceSourceLabel |
    typed control-structure relation,
  moduleInterfaceRepairClaimCurrent?: yes | no,
  openOrPlatformClaimCurrent?: yes | no,
  selectedModuleInterfaceRelationRefs?,
  variationPointRef?,
  substitutabilityPolicyRef?,
  interfaceConformanceEvidencePatternRef?,
  changePolicyOrRelationRef?,
  consumerMigrationBoundary?,
  versionOrUpdateChannelRef?,
  secureDefaultOrHardeningBoundary?,
  claimPatternRefs,
  admissibleUse,
  nonAdmissibleUse?
}
```

These notes are not substitutes for the module-and-interface repair pattern named by value, interface specifications, signature records, conformance evidence, or module-and-interface repair. An open or platform label is not substitutability proof, security proof, or assurance. A source label such as `layer`, `stack`, `block`, `expert`, `cache`, `router`, or `gate` enters this note only after `C.30.STRAT` recovers a module-interface or adjacent architecture-relevant item. It becomes architecture-relevant only through local structure, interface, variation, substitution, migration, update, and hardening boundaries. Relation-heavy wording inside these notes remains a Plain cue until the module or interface relation is identified, the relation establishing the asserted use is identified, or the pattern that defines or tests the non-architecture claim is named.

#### C.30:4.8 - Architecture mathematical-lens boundary

Start with what someone needs to find out about the organization, whether or not they have a decision to make. Try the dependency from §4.5 in the proposed representation. Trace how the participants, their interaction and any limits on it enter the calculation. Check how its answer bears on the original question. A proof that every behavior of a feasible candidate satisfies a criterion can settle that part of a design choice. To rely on that proof for an installed system, establish that the relevant behaviors of the identified configuration, under the intended operating conditions, are covered by the proof. A behavior permitted by a simplified model may be unreachable in the installation. Check its realizability before using it to reject the installed design. C.29.1 supplies the transfer test.

```text
ArchitectureMathLensUseBoundary:
  noMLUNeeded?: yes | no
  lensOneLine?:
    lensRef,
    structureClaimRef,
    preservedStructure,
    lostStructure,
    lensRelationKind,
    stopCondition,
    claimPatternRefs?
```

For `preservedStructure`, say which relation in the work you can still use in the model, how the model expresses it and why the inference applies. For `lostStructure`, look for a difference the model hides or an operation that no longer works in the model. Specify what you can still establish about the work and what you would have to check another way. The table gives possibilities to check in each design. An ordinary sentence or the brief note above can suffice. Apply C.29 when a representation or transfer question remains unresolved. Its :4.4 reliance rule selects the sufficient account; a changed architecture action alone does not require a Mini or Full card.

**From a question about the work to a mathematical representation**

| Architecture problem | Mathematical representation to try | What the representation can tell you about the work | Where you may need more |
| --- | --- | --- | --- |
| Hidden dependency or modularity. | Draw a graph, a design structure matrix (DSM) or a hypergraph. Specify how you mark dependence. | For a proposed change, trace which other parts may need revision. A hyperedge can record a dependency involving several parts together. | Check what the marks mean against the interface agreements and actual use. Grouping parts by the marks alone can miss work needed for substitution. |
| Flow bottleneck. | Follow the work from one transformation to the next and represent the flow as a network or a queueing model. | Match arrivals and departures to the work passing each point. Calculate the load on a shared resource and compare it with the capacity available over the same period. | A total within capacity can hide arrivals too close together to meet a deadline. Check timing, the value assigned to the flow and the purpose of the work. Claims about causes or safety need their own grounds. |
| Control-rate mismatch. | Feedback equations, hybrid systems or assumption-guarantee reasoning. | Which measurements drive which commands and how the modeled response evolves at the stated rates. | A stability proof applies to the behaviors its assumptions admit. Compare the installed feedback path, response and timing with those assumptions before relying on it for that loop. |
| A choice at one scale can change a result at another. | Model the coupling or common constraint (C.39.SA:4.1). A coarse-graining or renormalization-group description can apply where a transformation between models is specified (C.29:4.2d). | For instance, trace how individual uses of a resource contribute to the demand on the whole supply. Compare the limit or long-distance prediction obtained at each scale under the same conditions. | If the coarser model merges arrangements requiring different choices, recover the distinction or bound its effect. Scale invariance needs a separate physical argument in the claimed regime. |
| Extracted structure from traces. | Epiplexity or MDL-style bounded-observer lens. | Name the dependency you want to recover. From the traces, prior knowledge and allowed operations, derive how to identify it within the available resources, or show how different dependencies could produce the same available data. When using a coding model, check what its model term measures (C.2.8 §4.6). Keep the cost of finding the model separate from the cost of running it. Check what generated the traces before attributing a regularity to the work. | Task relevance, assurance, and causal proof remain non-architecture claims. |
| Physical separation or spatial arrangement. | Topology, geometry, or spatial graph lens. | Find which spaces adjoin or contain others and how far apart the parts are where the geometry gives distances. Trace routes for access and paths along which material or energy can pass where the model describes those transfers. | Safety proof, accessibility, regulatory acceptance, and causal-use claims remain outside unless separately grounded. |
| Composition relation. | Try a model of open systems or a category with a specified composition rule. | Match the output of one part to what the next can accept. Use the rule to derive what the connected parts can do. Where groupings must agree, establish the required agreement. | Check how the parts connect in the design or installation. Matching the types in a model can leave timing and physical fit open. |

**What would test the transfer?** Trace the calculation to an assumption the known connections leave open, such as which way a controller acts. Try a different setting the connections allow. Work out both responses under the same input. If they agree, vary the input within the intended range to look for a difference that matters to the question. Compare any predicted difference with what the measurement can resolve. If every allowed behavior provably gives the same answer, that proof can settle the question. For a test that depends on a difference, specify how to produce it and observe it. Check that those conditions and observations are attainable. An observation they predict in common leaves the difference open. To establish a guarantee, combine the result with other grounds to exclude every remaining way it could fail. To refute it, one failure that can occur within its promised conditions suffices ([§5.3](https://fpf.tools/C.30:5.3)).

An epiplexity estimate uses the size of a model of the traces. The resource limit in C.2.8 §4.6 applies to running a model. Finding it can take much longer. To use a regularity in an architecture decision, follow it back to the work. Establish separately what it tells you about the property the decision depends on, what caused it if that matters, what assurance the decision calls for and who may choose.

#### C.30:4.9 - Boundary and repair table

| Tempting collapse | C.30 repair |
| --- | --- |
| Bare architecture as free-floating selected claim | Name the holon, structure kind, concern, intended use and contribution of the inspected material. For an actual architecture claim, recover its subject relations and selected A.22 structure before testing `ArchitectureRelation`. Otherwise retain the supported candidate, expected, negative or unresolved claim. |
| Architecture description as architecture | Keep `ArchitectureDescription` as a C.2.1 episteme about one holon, obtaining `ArchitectureRelation`, or selected structure; keep specification use, representation, and publication separate. |
| Diagram, model, table, dashboard, or generated relation graph as architecture | Treat it as publication form, description, view, source relation, or source-finding aid only when that relation is explicit. |
| Module diagram as all architecture | Use `C.30.ASV` to recover structure kind; module structure and interface relation are only one structure family. |
| Transformation-flow structure or graph description as architecture | Use E.18 for selected transformation-flow structure, path, and crossing records; use E.18.2 and C.29 for mathematical graph descriptions; use C.30.TFS-REL for the architecture-to-transformation-flow relation. |
| LCA diagram or control diagram as proof | Use `C.30.LCA` for the control-structure view; use the dynamics, temporal, causal, evidence, gate, safety, or assurance pattern for each separate claim. |
| Mathematical lens as architecture ontology | Trace a connection the calculation assumes to the parts, operations or commitments it concerns. Check where that assumption holds (§4.8). Cite an adequate C.29 result when available; use :4.8 only for the architecture question that still needs its contribution. |
| ADR as architecture decision | Use the project-side architecture decision pattern when a decision claim is being made; ADR is a publication form, not the decision. |
| Quality, score, or measurement term as architecture adequacy | Recover the bearer through `ArchitectureCharacteristicAssignment`; then use C.25, C.16, A.17-A.19, or the characteristic or Q-Bundle pattern that defines or tests the claim. Use C.30 only for architecture, selected-structure, or conditional description-use scope. |
| Architecture record as evidence, assurance, gate, work, or release | Assign evidence, assurance, gate, work, or release claims to A.10, G.6, B.3, A.20, A.21, A.15, or the release locus named by value when a release claim is being made. |
| Architecture as agent, worker, controller, gate, or proof | Split the claim. If a performed Work occurrence is meant, establish who performed it at the scale the architecture account claims. Use A.13 for each System credited with performance and A.15.1 for admission of the dated Work, including the Method actually followed. The A.13 basis includes an assignment of a declared species. If the architecture account or its user needs precise attribution, identify that occurrence and apply F.6. F.6 establishes neither the assignment nor the performer. Failure to establish attribution alone leaves the Work intact while its independent A.13 and A.15.1 grounds hold. Recover mechanism or control relations, permission, authority, responsibility, gate results, evidence, assurance, proof, and guarantees only through their own predicates or results. Keep any neighboring local system-role-kind or assignment fact distinct from those claims. |

**After a change.** Trace the amended part of a claim back to its grounds and forward to the uses that depend on it. If the whole or one of its actual connections changes, establish the affected structure again and repeat the `ArchitectureRelation` test where you used it. A change to the structure or the test result calls for checking the claim and each use of the previous finding. Include choices based on a negative or inconclusive finding. If the claim scheme or `ClaimScope` changes, check what you can now assert and which earlier conclusions still follow. For a revised description, view, source edition, limit on use or definition of a relation you used, check what the reference now supports and how that affects the answer you relied on, including any `ArchitectureQuestionCard@Project` you used. Update the reference or the kind of claim you can make, restrict its use or repeat the test as needed. Return to the original architecture question if the next step now lacks grounds. Leave conclusions with unaffected grounds in place.

#### C.30:4.10 - Which finding can the next decision use?

Trace each use the recipient needs to the work or connection it depends on (§4.5). For a finding about the arrangement itself, start with the relation in question. For an actual arrangement, establish the participants and recover the links that hold at the time of use ([§5.1](https://fpf.tools/C.30:5.1)). For a proposed change, follow it through each selected structure. Which old links and conditions would survive? Which would need establishing anew? Return to [§4.5](https://fpf.tools/C.30:4.5) to compare the consequences on the same basis. For any remaining uncertainty, vary what the evidence leaves open. Look for a difference that would change the finding, the grounds needed or a decision that relies on it. Compare what each remaining arrangement predicts you could observe and what you can actually distinguish (§4.8, illustrated in [§5.3](https://fpf.tools/C.30:5.3)).

A change to an account can repair a misunderstanding while leaving the arrangement unchanged. If adopting a description could change what anyone must do or refrain from doing, look up the rule for adoption. Establish who could adopt it, whether they followed that rule and which provisions took effect for whom and when. To check implementation, identify the work still needed at adoption and look for its effects in the installation or service. When constraints on the work of making the change also restrict which designs are available, [follow the dependency in both directions](https://fpf.tools/C.32.CONWAY:4.1.1).

