---
chunk_kind: "child"
pattern_id: "C.30.LCA"
pattern_title: "Control Structure View Adequacy (LCA)"
section_id: "C.30.LCA:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.LCA/C.30.LCA__005_solution.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "C.30.LCA — Control Structure View Adequacy (LCA)"
  - "C.30.LCA:4 — Solution"
line_start: 79500
line_end: 79693
dependencies:
  - "A.10"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.3.3"
  - "B.2.5"
  - "B.3"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.LCA"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.32.LCA"
  - "E.17.0"
  - "E.18"
  - "E.18.2"
  - "G.6"
keywords:
  - "control-structure view"
  - "controller"
  - "feedback closure"
  - "layered control architecture"
  - "observer"
  - "plant"
  - "rate band"
  - "supervisor"
---

### C.30.LCA:4 - Solution

Start with the controlled holon and the decision at hand. For design work, recover the observation, command, reference or supervision relations that the proposed structure specifies, including the meaning of each participant. For a claim about a running loop, establish which of those relations obtained in the named configuration and period. A full structural view also requires the selected control structure, its described-holon trace and the E.17.0 viewpoint conformance. Include an architecture relation only on its C.30 basis. For B.2.5 feedback, retain the compound assertion alongside its base relations.

Add participating Systems, local kinds, separate System-classification judgments, assignment species and obtaining occurrences, Methods, and Work only when the corresponding fact is independently established. Use A.22 to identify the selected structure from its constituents, selected obtaining relation occurrences, applied constraint claims, and receiving-use frame; a note, diagram, list, description, kind, or assignment creates none of them. If a source label is not yet control-specific, apply `C.30.STRAT` first. Then state the supported conclusion and any further pattern needed by the question.

Retain any needed boundary, admissible-use or handoff detail in the existing account. This expanded `ControlStructureViewNote` can organize it:

```text
ControlStructureViewNote:
  architectureRelationOccurrenceRef?: ArchitectureRelationRef
  architectureClaimRef?: U.EpistemeRef constrained to ArchitectureClaim
  describedHolonRef?: U.HolonRef
  selectedControlStructureRef?:
  structureGap?:
  controlledHolonRef:
  selectedControlRelationRef:
  controlRelationParticipantRefs:
  feedbackClosureState: closed | oneWay | unclear
  controlLayerRelationRef?:
  rateBandRef?:
  observationBoundaryRef?:
  actuationBoundaryRef?:
  feedbackBoundaryRef?:
  externalityBoundaryRef?:
  stratificationRepairRef?:
  nextPatternUseRef?:
  admissibleUse:
  nonAdmissibleUse?:
  stopCondition:
```

Use `rateBandRef?`, `controlLayerRelationRef?`, and `externalityBoundaryRef?` only when that object or relation changes the control-structure use. Read the feedback-closure state for the selected return path, operating configuration and interval. One control relation and its feedback-closure state can answer a bounded question; name a further pattern only if its contribution is needed. Generic stratification labels stay with `C.30.STRAT` until a control-specific relation is recovered.

For a control arrangement organized into functional layers, identify the behavior their cooperation must provide and establish how a proposed decomposition or replacement preserves it. A qualified assumption–guarantee contract, a common constraint on the reachable joint states, or evidence that covers the combined behavior can supply the ground. Use `interLayerControlRelationRefs?` for an identified control relation on which the design or assurance claim relies.

**Can the layers rely on each other?** Check that the commands, rates and disturbances admitted by the upper layer and environment stay within the lower layer’s assumptions. Does the response then meet the upper layer’s needs, including timing? If each guarantee assumes the other, establish how the loop starts and why the coupled evolution keeps both assumptions true. Two conditional promises alone can leave start-up impossible.

```text
InterLayerControlRelationNote:
  upperLayerAssumptionRefs:
  lowerLayerGuaranteeRefs:
  lowerLayerAssumptionRefs?:
  upperLayerGuaranteeRefs?:
  observationConditionRefs:
  actuationAuthorityRefs:
  latencyBoundRefs?:
  rateEnvelopeRefs?:
  violationFallbackRefs:
  admissibleUse:
  nonAdmissibleUse?:
```

Retain the note where comparison or reuse calls for it. Establish the relation and the grounds for reliance separately. A single control relation may be clear in ordinary wording. For an unresolved layer label start with `C.30.STRAT`.

A full `ControlStructureView` carries the common `ArchitectureStructuralView` content from `C.30.ASV:4.1` plus the control-specific fields below. Here `selectedControlStructureRef` names the same structure as the common `selectedStructureRef`; the full view retains `hiddenOrLostStructure` and includes `viewConstruction?` when the receiving use needs that provenance even though this form does not repeat them.

```text
ControlStructureView ::= ArchitectureStructuralView & {
  viewEpistemeRef: U.EpistemeRef,
  claimGraph: NonemptyClaimContent, byValue, // complete claim content of viewEpistemeRef
  entityOfConcernRef: selectedControlStructureRef,
  effectiveReferenceScheme: EpistemeInterpretationScheme, byValue,
  selectedControlStructureRef: SelectedStructureReference,
  structureKindRef = ControlStructure,

  viewpointRef: U.ViewpointRef,
  viewpointConformanceRelationRef: EpistemeViewpointConformanceRelationRef,
  concernRefs?: FinSet(U.EntityRef),

  describedHolonRef?: U.HolonRef,
  architectureRelationOccurrenceRefs?: FinSet(ArchitectureRelationRef),
  architectureClaimRefs?: FinSet(U.EpistemeRef constrained to ArchitectureClaim),
  claimScope?: U.ClaimScope, byValue,
  modelUseStructureRef?: SelectedStructureReference,
  empiricalGroundingRelationRefs?: FinSet(EpistemeEmpiricalGroundingRelationRef),
  controlledHolonRef: U.HolonRef,

  selectedControlRelationRefs: FinSet(U.RelationRef),
  controlRelationParticipantRefs: FinSet(U.EntityRef),
  observationRelationRefs?: FinSet(U.RelationRef),
  actuationRelationRefs?: FinSet(U.RelationRef),
  referenceProvisionRelationRefs?: FinSet(U.RelationRef),
  feedbackRelationRefs?: FinSet(U.RelationRef), // obtaining base relations, or separately admitted feedback occurrences
  feedbackClaimRefs?: FinSet(U.EpistemeRef), // B.2.5 compound assertions
  controlLayerRelationRefs?: FinSet(U.RelationRef),
  rateBandRefs?: FinSet(RateBandRef),
  interLayerControlRelationRefs?: FinSet(U.RelationRef),
  supervisorSubholonRelationRefs?: FinSet(U.RelationRef), // only independently obtaining relations

  participatingSystemRefs?: FinSet(U.EntityRef constrained to U.System),
  localSystemRoleKindRefs?: FinSet(U.KindRef),
  systemRoleClassificationJudgmentRefs?: FinSet(U.RelationRef),
  assignmentRows?: FinSet({
    assignmentSpeciesRef: U.RelationKindRef constrained under U.SystemRoleAssignment,
    assignmentOccurrenceRef: U.RelationRef constrained to an obtaining occurrence of assignmentSpeciesRef
  }),
  actualControlWorkRefs?: FinSet(U.EntityRef constrained to U.Work),
  actualControlWorkAttributionRefs?: FinSet(U.RelationRef constrained to obtaining performedUnderAssignment relations),

  observationBoundaryRefs?: FinSet(BoundaryRef),
  actuationBoundaryRefs?: FinSet(BoundaryRef),
  feedbackBoundaryRefs?: FinSet(BoundaryRef),
  externalityBoundaryRefs?: FinSet(BoundaryRef),
  transformationFlowPathSliceRefs?: FinSet(PathSliceId),

  stratificationRepairRefs?: FinSet(C30STRATRepairRef),
  sourceToUsePathRefs?: FinSet(PathCitationRecordRef),
  downstreamPatternUseRefs?,
  representationRefs?: FinSet(U.EntityRef),
  publicationOccurrenceRefs?: FinSet(EpistemePublicationRelationRef),
  publicationFormRefs?: FinSet(U.EntityRef),
  carrierRefs?: FinSet(U.EntityRef),
  admissibleUse,
  nonAdmissibleUse?,
  sourceReturnCondition?
}
```

The full view is the same C.2.1 episteme identified by its exact claim graph, selected-control-structure EntityOfConcern, and effective scheme. Its E.17.0 conformance occurrence has exactly that candidate episteme and one viewpoint episteme as participants. It obtains only when the fixed five-part predicate is true, and those participants determine its identity.

Authoring, A.6.3 construction, a `viewpointRef`, query, selection, bundle membership, diagramming, rendering, publication, or current use does not make it obtain.

`controlledHolonRef` names the holon whose state is observed or changed by independently obtaining control relations and may be the described holon or one of its parts. Architecture claims, `ClaimScope`, model-use structure, concern, and empirical grounding remain optional neighboring objects or relations. `modelUseStructureRef` appears only when an independently selected DDD-style bounded-model-use structure changes interpretation or selection.

For publication use, each carrier reference resolves to an independently identified physical or digital entity whose actual state or realization yields the relevant expression. The carrier's domain supplies its identity rule. When the bearing claim needs inspection, recover its `PublicationExpressionBearingRelation` and exact expression under E.24.PUB. A reusable form has its separate conformance relation. A file object, immutable snapshot value and individual copy retain their different identity rules.

For every positive control-relation reference, identify the occurrence and use the relevant pattern to recover what its participants mean. Identify any participating System, local classification, assignment, Method, Work, or F.6 attribution independently on its own admitted basis. A classification or assignment establishes neither control nor action.

The description, control note, view record, and diagram create none of these occurrences. Representation, publication occurrence, form, and carrier likewise remain separate from the selected structure and view episteme.

#### C.30.LCA:4.0a - Safety-loss control-structure note

Start with the loss to prevent. Which missing, late or inappropriate control action could lead to it? Trace the required control constraint back to the feedback and authority available in the relevant operating modes, including foreseeable misuse. Check when the controller could detect the condition and when its command would take effect (§4.1).

Use the `SafetyLossControlStructureNote` in [C.30.ASV §4.5](https://fpf.tools/C.30.ASV:4.5) if its fields help. Its `claimPatternRefs` carry the references sometimes called `claimPatternUseRefs` here. Establish the control structure and any safety, assurance or acceptance claim under their respective rules.

#### C.30.LCA:4.1 - Interpret control relations and the claims they support

**Control-participant interpretation.**

| Source label | FPF recovery |
|---|---|
| Plant or controlled holon | `U.Holon` whose state evolves; reusable state-evolution claims use `A.3.3`. |
| Regulator or controller | Identify the regulation or control relation and what each participant contributes. For actual control Work establish the performer and assignment under A.13 and the Work and Method under A.15.1. Use F.6 to attribute a particular contribution to an assignment. An assignment alone cannot establish the System's qualification for the role. |
| Planner | Recover the reference-provision, planning, or other direct relation. A planning System and planning Work are separate; for a plan, authority, or allowed-region result, use its own pattern. |
| Observer or estimator | Identify the observation or estimation relation and what each participant contributes. For actual observation or estimation Work establish the performer and assignment under A.13 and the dated Work and Method under A.15.1. Use F.6 for precise attribution to the assignment. A recorded reading can also have come from an earlier observation. |
| Supervisor | Recover the supervision or `B.2.5` supervisor-subholon relation. Use separate patterns for any constraining Work, policy change, authority, responsibility, gate, or control-mode change. |

**Control-specific stratification gate.** `Layer`, `level`, `tier`, and `stack` enter C.30.LCA only after `C.30.STRAT` or the local sentence recovers a direct control relation, inter-layer control relation, rate band, or `B.2.5` supervisor-subholon relation. An assignment alone is insufficient, and the label by itself establishes neither control structure nor separation.

**B.2.5 boundary.** Use `B.2.5` for the compound supervisor-subholon feedback assertion. The description cites its observation and returned-influence base relations in `feedbackRelationRefs` and the assertion in `feedbackClaimRefs`; it does not coerce an episteme into U.Relation. Keep the coupling rule and facts recoverable from the assertion. Use the relevant patterns for stability, safety, causality, evidence, gate and assurance claims.

For dated Work involving an episteme, such as applying a rule from a description, identify the System and the assignment that held under A.13. Establish the occurrence and the Method under A.15.1. Use F.6 for precise attribution to that assignment. Distinguish publication, supply of the description and actual reliance on it (A.15 §4).

**Transformation-flow boundary.** An `E.18` transformation-flow path slice may supply flow-structure, path, crossing, or transformation-flow-structure input to the control view when that relation is being used. The transformation-flow description may use a mathematical graph expression under `E.18.2`; the description is a `U.View` only when E.17.0 conformance obtains. The expression describes the selected organization. It can also participate in control when, for example, a running interpreter reads a function-block diagram to choose its output. Identify the loaded revision, its execution and the connection to the actuator for that second claim. A drawing prepared for review can retain the same appearance while a different revision controls the plant.

**Use of a mathematical model.** A proof can settle the response of the modeled loop for all disturbances and operating conditions covered by its assumptions. To apply that proof to the installed loop, identify the operating mode and check the feedback path, plant response and timing on which the conclusion depends. A successful trial can establish the response in that trial. C.29 handles the transfer, A.3.3 the dynamics, C.27.TA and C.27 the temporal claims, and C.28 a claim about the effect of changing the controller.

**Is the response in time?** Identify what must be detected and when the response must take effect. Trace the observation that can trigger it through the controller to the actuator. Bound waiting for detection, processing, communication and physical response over the allowed disturbances, relative phases and missed updates. Where a response is required, establish that the trigger will occur and the response will follow in time, even if another update intervenes. Where a limit must hold throughout, bound the worst excursion up to that effect.

**Nesting and scale.** Identify the property at issue and which control relations could produce it. A regulator can use feedback while a supervisor supplies a fixed reference. For a claim of supervisory control, show how the reference, limit or operating mode set by the supervisor governs the regulator’s action. For supervisory feedback, also trace the observation returned to the supervisor and how it can affect that setting. Several regulators can produce a joint response through their interactions and shared limits. Trace these when they account for the behavior of the whole. Recover the bounds needed to judge latency, stability, observability, accountability or assurance, and keep a scale-audit reference when the receiving rule calls for it.

In a view of control at pump and station scales, identify the pump quantity and the station quantity, which observation and intervention serve each, and how the pump participates in station delivery. One controller may regulate both. In a view of the functional layers regulating one pump, identify the functions grouped for observation, planning or regulation and the estimates, targets or commands they exchange. Name an inter-layer control relation where a decision in one layer can actually constrain or redirect a decision in another. C.43:4.1.1 follows both accounts through to the operating equipment.

**Worked slice A — a diagram used as proof.** A safety note claims that a plant is safe because the supervisor monitors the lower controller. A display can show measurements even while commands run on a timer. For feedback between the supervisor and the lower controller in one episode, establish what the supervisor observed about the lower controller, how the rule or judgement in use depended on that observation, and which resulting influence reached the lower controller. A timestamp can fit both a fixed schedule and an observation-dependent rule. Records of the input and decision can distinguish them even when both would issue the same command. A claim about the physical effect of that command needs evidence of the plant response. To extend the feedback claim to another operating mode, check the signals available in time, the rule enabled in that mode and the return to the controller. To assess safety, identify the hazard and establish how the response addresses it under the conditions at issue.

Use the applicable safety pattern for the safety claim, `B.3` only for a named assurance claim, `A.10` for bounded source-to-use reliance, `G.6` for citable provenance paths, `C.27.TA` for temporal aspects and rate bands, `C.27` for authored temporal-claim adequacy, and `A.3.3` or the applicable dynamics pattern for dynamics or stability.

**Worked slice B - multi-rate controller.** A source calls the arrangement a control stack. For a timing view, record the pressure sensor’s sampling interval, the regulator’s command-update period and the planner’s target-update period when those quantities are periodic. For an event-triggered command, name its trigger and the required delay from detection to application at the drive. Follow a pressure change just after sampling. Which sample could first cause the regulator to act, and at which update could the drive use that command? Can a later update replace the request before the drive acts? A target change can alter both timing and response. Check the remaining phases or establish a bound covering them before promising a response time.

Systems, classifications, assignments, Methods, and Work are added only where independently current. A C.30.LCA description establishes no rate adequacy. If the rate relation matters for oscillation, latency, stability, or safety, next use `C.27.TA` for temporal aspect or rate-band structure, `C.27` when an authored temporal-claim adequacy question is under repair, and the dynamics or assurance pattern named by value when that claim kind is being made.

**Worked slice C - supervisor-subholon loop.** A subsystem is supervised by an external controller System. The C.30.LCA note cites the observation and returned-influence relations together with B.2.5's compound assertion and its coupling basis.

If that System performs mode-change Work, establish its qualification and the assignment that held under A.13. Establish the Work and the Method under A.15.1. Use F.6 to attribute the change to a particular assignment. A missing attribution leaves independently established Work intact. A missing entry in this view alone tells you neither whether the assignment held nor whether the mode changed.

Authority, responsibility, gate passage, safety, stability, and policy-constraint results remain separate claims under their own patterns; the supervisor relation establishes none of them.

**Currentness and smallest reopen.** When a decisive input changes, reopen only the control-structure locus and the use conclusions that depend on it.

- A changed selected control structure or controlled holon reopens the affected `ControlStructureViewNote` or full description and view.
- A changed direct control relation or participant meaning reopens that occurrence and its dependent structure selection.
- A changed classification, assignment, Method, Work, or F.6 attribution reopens only that neighboring fact and any view use that relied on it.
- A changed B.2.5 coupling rule, supervised set or report/return fact reopens the affected pair and interval assertion, its cited base relations where changed, and dependent structure uses.
- For changed rates or control-layer relations, revisit the affected assumptions, response bounds and uses of them.
- For changed view conformance, revisit E.17.0 admission and uses that require it.
- A changed source edition reopens its source-to-use and source-return conditions and any conclusions that used what changed.
- Recheck a changed authority, responsibility, safety, proof, evidence, assurance or gate claim and its dependent conclusions. Revisit the structure where an input to it changed.

A communication break need not end an assignment; reconnection requires new supporting facts.

Update the affected locus, demote full view use to a note or orientation, narrow use, or reopen the control-structure question; unrelated structures and claims stay closed.

