---
chunk_kind: "child"
pattern_id: "C.30.LCA"
pattern_title: "Control Structure View Adequacy (LCA)"
section_id: "C.30.LCA:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.LCA/C.30.LCA__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.30.LCA — Control Structure View Adequacy (LCA)"
  - "C.30.LCA:4 — Solution"
line_start: 85508
line_end: 85701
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

Start with what must be controlled and what the recipient wants to decide or establish. If the controlled holon is unclear, take a command or a reading. Trace what the command can affect or what the instrument observes. Follow the use of the reading (§4.1) before calling that quantity the one the controller regulates. For design work, recover the observation, command, reference or supervision relations that the proposed structure specifies, including the meaning of each participant. For a claim about a running loop, establish which of those relations obtained in the named configuration and period. A full structural view also requires the selected control structure, its described-holon trace and the E.17.0 viewpoint conformance. Include an architecture relation only on its C.30 basis. For B.2.5 feedback, retain the compound assertion alongside its base relations.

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

For a control arrangement organized into functional layers, identify the response under study and the operating modes it concerns. To propose a target, follow a change in the controlled system to what it enables or prevents in use. Vary the response and its timing to see where the intended effect would be lost. Check any separately specified limits. Work back to what each layer must supply and when. Trace the same inputs through the proposed split or replacement. Check the response of the whole over the range claimed or prescribed, including the delays and disturbances possible in each mode. A qualified assumption–guarantee contract, a common constraint on the reachable joint states, or evidence that covers the combined behavior can supply the ground. Use `interLayerControlRelationRefs?` for an identified control relation on which the design or assurance claim relies.

**Can the layers rely on each other?** Find which function sets a target or limits for another. Call it the upper layer for this interaction. Take the commands and update rates it can issue together with the disturbances the environment can impose. Check that the lower layer can accept those combinations and supply the required response in time. If each guarantee assumes the other, start before the first response. Identify the initial target, the observation or other input available then and how each layer can start. Follow every allowed joint update, including what can happen between updates. Show why the assumptions of both layers hold throughout every such course ([C.43 §4.1.5](https://fpf.tools/C.43:4.1.5)). Two conditional guarantees can each hold even if neither layer can start.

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

For a proposal trace what the design specifies each participant would send or use. For a claim that a control relation obtains in a particular configuration, check the direction and use against the interface and the rule in force. Establish the relation and each participant’s contribution under the relevant pattern (§4.1). Identify any participating System, local classification, assignment, Method, Work, or F.6 attribution independently on its own admitted basis. A classification or assignment establishes neither control nor action.

The description, control note, view record, and diagram create none of these occurrences. Representation, publication occurrence, form, and carrier likewise remain separate from the selected structure and view episteme.

#### C.30.LCA:4.0a - Safety-loss control-structure note

Start with the loss to prevent. In what state and surroundings could the controlled system contribute to that loss? Trace how it could enter or remain in that state. Which commands can affect those transitions, and where is a means of control missing? What could happen if a command were issued, withheld, given at a different time or out of order, or ended too early or too late? What must the controller ensure to prevent that path to the loss? Trace the required control constraint back to the feedback and authority available in the relevant operating modes, including foreseeable misuse. Check when the controller could detect the condition and when its command would take effect (§4.1).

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

For dated Work involving an episteme, identify the System and the assignment that held under A.13. Establish the occurrence and the Method under A.15.1. Use F.6 for precise attribution to that assignment. Distinguish publication, supply of the description and actual reliance on it (A.15 §4).

**Transformation-flow boundary.** An `E.18` transformation-flow path slice may supply flow-structure, path, crossing, or transformation-flow-structure input to the control view when that relation is being used. The transformation-flow description may use a mathematical graph expression under `E.18.2`; the description is a `U.View` only when E.17.0 conformance obtains. The expression describes the selected organization. When the controller uses an expression to select a command, find which revision was loaded, which part ran, what it issued and whether the command reached the actuator. Compare with the published revision if there is one. To identify the branch, compare the rule for selecting it with evidence from that run, such as the controller’s execution record. A record of the output can leave the branch open. The publication and the execution can involve different revisions (§5).

**Use of a mathematical model.** A proof can settle the response of the modeled loop for all disturbances and operating conditions covered by its assumptions. To apply that proof to the installed loop, identify the operating mode and check the feedback path, plant response and timing on which the conclusion depends. A successful trial can establish the response in that trial. C.29 handles the transfer, A.3.3 the dynamics, C.27.TA and C.27 the temporal claims, and C.28 a claim about the effect of changing the controller.

**Is the response in time?** Identify what must be detected and when the response must take effect. Trace the observation that can trigger it through the controller to the actuator. Bound waiting for detection, processing, communication and physical response over the allowed disturbances, relative phases and missed updates. Where a response is required, establish that the trigger will occur and the response will follow in time, even if another update intervenes. Where a limit must hold throughout, bound the worst excursion up to that effect.

**Nesting and scale.** Identify the property at issue and which control relations could produce it. A regulator can use feedback while a supervisor supplies a fixed reference. For a claim of supervisory control, show how the reference, limit or operating mode set by the supervisor governs the regulator’s action. For supervisory feedback, also trace the observation returned to the supervisor and how it can affect that setting. Several regulators can produce a joint response through their interactions and shared limits. Trace these when they account for the behavior of the whole. Recover the bounds needed to judge latency, stability, observability, accountability or assurance, and keep a scale-audit reference when the receiving rule calls for it.

**Are these scales or layers?** For each controlled quantity identify the system it describes. If one system is part of another, trace how changing the part could affect the quantity of interest in the whole. Independently group the functions of observing, planning and regulating. What estimate, target or command passes between those groups? Attribute control by one layer over another only where a decision in the first can constrain or redirect a decision in the second. [C.43 §4.1.1](https://fpf.tools/C.43:4.1.1) connects both accounts to the work actually done.

**What does the diagram establish?** For a claim about an episode, recover what the supervisor observed, the dependence of the decision on that observation under the active rule or judgement, and the influence that reached the supervised system. Could the same command have followed from a schedule alone? Seek evidence of which rule actually operated, even if the commands agree. Then trace the response of the controlled system. To extend the claim to another mode check the observations available in time, the rule then in force and the return path. A safety claim also requires identifying the hazard and establishing what the resulting behaviour does about it (§5).

Use the applicable safety pattern for the safety claim, `B.3` only for a named assurance claim, `A.10` for bounded source-to-use reliance, `G.6` for citable provenance paths, `C.27.TA` for temporal aspects and rate bands, `C.27` for authored temporal-claim adequacy, and `A.3.3` or the applicable dynamics pattern for dynamics or stability.

**When do the layers interact?** For each periodic contribution recover its period and its timing relative to the others. For an event-triggered contribution identify the trigger and what happens between detection and effect. Which observations could reach which decisions? For each possible onset, when would a command take effect? Could a later command replace it before it acts? Follow what the system actually applies. How long could the process run without an effective intervention? Include the possibility that none arrives. Recompute under any change of reference that can affect the timing or response. Use [C.43 §4.5](https://fpf.tools/C.43:4.5) for the bound.

Systems, classifications, assignments, Methods, and Work are added only where independently current. A C.30.LCA description establishes no rate adequacy. If the rate relation matters for oscillation, latency, stability, or safety, next use `C.27.TA` for temporal aspect or rate-band structure, `C.27` when an authored temporal-claim adequacy question is under repair, and the dynamics or assurance pattern named by value when that claim kind is being made.

**Who supplied a supervisory intervention?** Locate the participating system on the appropriate side of each observation and returned influence. When the claim requires supervisor–subholon feedback, recover the coupling basis for the compound assertion in B.2.5.

To attribute a change of mode to a particular assignment, establish the performer’s qualification and the assignment that held under A.13. Establish the Work and the Method under A.15.1. Then use F.6 for the attribution. A missing attribution leaves independently established Work intact. A missing entry in this view alone tells you neither whether the assignment held nor whether the mode changed.

Reach separate conclusions on authority, responsibility, gate passage, safety, stability and policy constraints when the receiving decision needs them. For each conclusion ask what the supervisor relation supplies and what other evidence is needed.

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

