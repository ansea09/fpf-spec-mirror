---
chunk_kind: "child"
pattern_id: "C.32.P2S"
pattern_title: "Problem-to-Structure Architecturing Unfolding"
section_id: "C.32.P2S:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.P2S/C.32.P2S__002_problem-frame.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.32.P2S — Problem-to-Structure Architecturing Unfolding"
  - "C.32.P2S:1 — Problem frame"
line_start: 88928
line_end: 89079
dependencies:
  - "A.1"
  - "A.1.SCR"
  - "A.1.STM"
  - "A.15.6"
  - "A.22"
  - "C.22.2"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.31"
  - "C.32"
  - "C.33"
  - "C.35"
  - "E.17"
  - "E.24.PUB"
keywords:
---

### C.32.P2S:1 - Problem frame

Use this pattern to work out what the intended use of a product or another whole calls for in its design. You can also start with a complaint or a new means. Try the work as it stands or trace an effect the new means could have to a use worth pursuing (§4, step 1). Follow the need through proposals, a project decision and the work of putting it into effect. Use what you learn from the way the parts actually work together to decide what to do next. Start and stop at the contributions your assignment calls for (§4).

In a systemic product undertaking, recover the product SoI, the extended enterprise organized for it and the intended use or withdrawal from use that justifies the architecture. In work on its creator, keep the organization as the architectural subject and connect its needed capability to that product use. An independently warranted non-system result retains its own receiving question. When a needed use, boundary or functioning hypothesis remains unclear, recover that basis before relying on the dependent architecture choice.

Common starting situations include:

- A required function has no recoverable bearer.
- An architecture characteristic is failing.
- A cross-scope residual survives local repair.
- A modularity, reuse, interface, scale, or description-loss problem blocks action.
- Every proposal keeps the same interface. Could anyone propose another? Or have the designers found a change that the present arrangements for production, testing, delivery or use would rule out?
- Operation shows that expected structures and actual structures diverge.

Start with what has to happen in use or what the recipient wants to establish. Trace what that takes. For withdrawal, find who could still rely on the product and what must remain possible when it goes. A part that cannot be reached for replacement, for example, can make the service deadline impossible. Explain which connections the difficulty concerns, which may still have to be discovered or designed and what the user or designer needs next. An ordinary account can be sufficient. Use `ProblemToStructureArchitecturingFlowCard@Project` when a reusable record helps keep those connections recoverable. The card is a working `U.Episteme` about one project-local P2S architecturing transformation flow; the flow, Method, descriptions, decisions and Work remain independently identified objects.

For the first pass, make the following content recoverable, using the card only when needed:

- problem claim or pressure;
- described holon;
- architecture question and intended use;
- ClaimScope or qualification window when material;
- first pattern to use;
- one unknown or selected structure;
- selected transformation-flow structure when one is relied on;
- pattern for the next claim.

Add decision, work, eval, publication, and feedback refs only when the corresponding question becomes current.

```text
ProblemToStructureArchitecturingFlowCard@Project:
  projectWorkOccurrenceRef?: U.EntityRef constrained to an individual admitted under U.Work
  architecturingFlowCardProjectUseRelationRef?: U.RelationRef whose predicate is stated in the cited architecturing-use or work-use pattern
  flowId:
  describedHolonRef:
  architectureQuestion:
  intendedArchitectureUse:
  claimScopeRef?: U.ClaimScope
  qualificationWindowRef?:
  transformationFlowStructureRef?: independently selected E.18 structure used by this flow
  architectingSystemRef?: U.EntityRef constrained to U.System
  architectingAssignmentSpeciesRef?: U.RelationKindRef constrained under U.SystemRoleAssignment
  architectingSystemRoleAssignmentRef?: U.RelationRef constrained to U.SystemRoleAssignment, naming the obtaining occurrence when an assignment claim is current

  firstPatternLocator:
  problemPressure:
    acceptedProblemCardRef?: U.EpistemeRef resolving to one C.22.2 ProblemCard
    actualProblematicForRelationRef?: U.RelationRef resolving to one C.22.PFR occurrence, only when an actual Problem is independently current

    pressureKind:
    problemPressureSignalRefs?:
    sourceUseRecordRefs?:
    architectureConcernRefs?:
    currentStopOrReturnReason?:
  architectureContent:
    architectureQuestionCardRef?: U.EpistemeRef resolving to one C.30 ArchitectureQuestionCard@Project
    architectureClaimRefs[]?: C.30 ArchitectureClaimRefs
    currentArchitectureRelationRefs[]?: obtaining C.30 ArchitectureRelation refs

    candidateStructureKindRefs?:
    selectedStructureRefs?:
    expectedStructureRefs?:
    actualStructureRefs?:
    architectureCharacteristicRefs?:
    architectureCharacteristicCriteriaSetRef?:
    qBundleRefs?:
    candidateSynthesisRef?:
  structuralInformation:
    unknownStructure?:
    selectedStructure?:
    expectedStructure?:
    actualStructure?:
    capturedInDescriptionsOrDecisions?:
    handedToMethodsOrWork?:
    latentOrHiddenStructure?:
    lostStructure?:
    strongerStructureInspectionReturnCondition?:
  decisionAndWorkDocking:
    candidateSetOrPaletteRef?:
    selectedSetRef?:
    architectureDecisionRef?:
    adrProjectionRef?:
    methodDescriptionRefs?:
    workPlanRefs?:
    readinessRefs?:
    performedWorkRefs?: refs to independently identified U.Work occurrences when performance is current
    performedWorkAttributionRefs?: refs to obtaining F.6 performedUnderAssignment relations only when the flow or receiving use expressly represents attribution

    actualTransformationRefs?:
    workToChangeRelationRefs?: Work-to-change relations that obtain
    workToChangeRuleRefs?: refs to applicable rules in the cited patterns, or to local claims selected under A.6.RCD disposition 2
    productionWorkClaimRefs?:
    entityIdentityInceptionClaimRefs?:
    productionCompletionClaimRefs?:
  architectureInfluenceCorrespondence?:
    changedReferentRef:
    actualTransformationRef?: U.EntityRef constrained to U.Transformation, only when independently grounded under A.3.4
    influenceSourceRows[]?: asserted influence facts only
      influenceSourceRef:
      influenceSourceKindRef:
      exactInfluenceRelationRef: U.RelationRef to a relation that obtains and has a declared predicate
      influencePatternLocator:
    influenceSourceArchitectureMaps[]?:
      influenceSourceHolonRef:
      influenceSourceArchitectureRelationRef?: obtaining C.30 ArchitectureRelation ref
      influenceSourceArchitectureClaimRef?: C.30 ArchitectureClaimRef for modal content
      influenceSourceSelectedStructureRefs:
    transformedHolonRef:
    transformedArchitectureRelationRef?: obtaining C.30 ArchitectureRelation ref
    transformedArchitectureClaimRef?: C.30 ArchitectureClaimRef for modal content
    transformedSelectedStructureRefs:
    correspondenceFrameOrPairRowRef: C.32.CONWAY synthesis-local frame or pair-row ref
  feedback:
    evalProgramRefs?:
    evalResultRefs?:
    actualStructureDescriptionRefs?:
    measurementRefs?:
    operationOrUseObservationRefs?:
    functionalCharacteristicImplications?:
    freshnessOrDecaySignalRefs?:
    returnOrRepairForNextQuestion:
      c32NextSynthesisExit?
      c32PadOrAdaDecisionRepairOrSupersessionExit?
      e23ImprovementCycleRef?
      g11CurrentnessRefreshRef?
      e18TransformationFlowRefreshRef?
      c18C19ArchiveFrontPoolUpdateRef?
      c30DescriptionOrViewLossRepairRef?
  patternForNextClaim:
```

For `ProblemToStructureArchitecturingFlowCard@Project`, `flowId` designates the project-local P2S architecturing transformation flow that is the card's C.2.1 EntityOfConcern. The claims carried by the filled card and the effective reference scheme for its designations remain recoverable; changed claim content, changed flow EntityOfConcern, or changed effective reference scheme identifies another card episteme.

`@Project` is a compatibility and retrieval cue only. It establishes no project entity, composite-work identity, context, authority, viewpoint, or parthood.

When the card is used in one project, `projectWorkOccurrenceRef` identifies the composite Work occurrence admitted under `U.Work` and `architecturingFlowCardProjectUseRelationRef` identifies the direct relation by which architecturing work uses the card. The card, the architecturing work it helps coordinate, and the larger project work remain distinct.

The problem, architecting-side, realization, and architecture refs point to independently established objects; they are not P2S relation kinds. `acceptedProblemCardRef` resolves to one C.22.2 C.2.1 episteme; the nested signal and pressure fields neither constitute that card nor make an actual Problem obtain.

An assignment claim uses `architectingAssignmentSpeciesRef` and `architectingSystemRoleAssignmentRef` for its separately declared species and obtaining occurrence; it supplies neither classification nor performance.

When performance is current, each performer first has its A.13 core and each `performedWorkRef` names Work independently admitted through A.15.1. `performedWorkAttributionRefs` are optional and appear only when the flow or receiving use expressly represents precise assignment-bound attribution through the same obtaining A.13 assignment; missing or failed F.6 attribution alone leaves the Work refs intact while the independent A.13/A.15.1 grounds for each referenced Work still hold. Authority, responsibility, capability, Work, assignment, attribution, and result remain separate.

`actualTransformationRefs` name independently identified actual changes under `A.3.4`. The Work-to-change fields pair each relation that obtains with the cited pattern or local claim used to check it. The three production refs resolve to separate local `A.15.PROD` claims and remain absent when their question is not current.

`actualStructureRefs` name subject-side `U.Structure` values whose declared substrate and selected relation organization are recovered under `A.22` from direct facts that obtain; they introduce neither an `ActualStructure` kind nor an actualization relation.

Use C.30 to keep the described holon, obtaining `ArchitectureRelation` occurrences, selected structures, and any affirmative, negative, unresolved, candidate, required, desired, or expected `ArchitectureClaim` content separate. `actualStructureDescriptionRefs` name later descriptions of those structures and do not make them actual.

For work limited to a problem card, a grounded architecture claim, a structural view, a candidate palette, a project architecture decision, an ADR-like publication, work planning, performed work, measurement, a mathematical lens, or `G.11` currentness, freshness, telemetry, edition, or decay orchestration, use the pattern named in `Relations` for that narrower claim.

