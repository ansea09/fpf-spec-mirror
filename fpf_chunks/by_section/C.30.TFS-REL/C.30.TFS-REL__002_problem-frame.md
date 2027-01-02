---
chunk_kind: "child"
pattern_id: "C.30.TFS-REL"
pattern_title: "Use Transformation-Flow Structures and Networks in Architecture"
section_id: "C.30.TFS-REL:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.TFS-REL/C.30.TFS-REL__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.30.TFS-REL — Use Transformation-Flow Structures and Networks in Architecture"
  - "C.30.TFS-REL:1 — Problem frame"
line_start: 86610
line_end: 86695
dependencies:
  - "A.10"
  - "A.15"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.3.4"
  - "A.6.F"
  - "A.7"
  - "B.3"
  - "C.16"
  - "C.2.P"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.32"
  - "C.32.CONWAY"
  - "E.10"
  - "E.17.0"
  - "E.18"
  - "E.18.2"
  - "E.18.3"
  - "E.18.NET"
  - "E.24.PUB"
  - "F.18"
keywords:
  - "ArchitectureTransformationFlowStructureRelation"
  - "TFS"
  - "architecture use"
  - "crossing"
  - "flow valuation"
  - "functional view"
  - "path"
  - "transformation-flow structure"
  - "transformation-flow structure network"
---

### C.30.TFS-REL:1 - Problem frame

Use this pattern when an architecture discussion depends on one selected `TransformationFlowStructure`, one selected `TransformationFlowStructureNetwork`, or a current path, path slice, crossing, flow valuation, edition pin, plane pin, context pin, no-hidden-scalarization claim, or mathematical description of the selected flow structure.

Begin with what the architecture account must explain or help someone decide. If an existing flow map establishes the required path, use it even if its author is unknown. To construct a missing account, trace what a recipient needs to the work that could supply it. If only a diagram is available, pick a connection and identify what its ends stand for and what could pass between them. Check which activity could depend on that transfer. For an actual transfer, trace the particular result from the work that produced it to the recipient. Check separately what they used (§4). For a claim that the result was indispensable, test the other possible ways of doing the work (§4). Use E.18:5.1–5.2 to identify a flow structure and assess the path through it. For several such structures use E.18.NET:4.1 and :4.5 to establish how their connections matter. Show what the selected structure establishes for the architecture in question. To assess the designer's own contribution, distinguish the dependencies they identified from those already supplied. `ArchitectureTransformationFlowStructureRelation` can retain the resulting architecture-to-flow account.

The locus can be an `ArchitectureRelation` occurrence, selected architecture structure, architecture-description or structural-view episteme, or bounded architecture claim. For a network, distinguish an actual containing-holon relation, a bounded claim about one named holon, and a use spanning several named holons.

When the optional scheme field is used, supply the rule collection by value in the C.2.1:4.1.2 range `EpistemeInterpretationScheme`. It must interpret the designations and claims used by this architecture-flow record.

```text
ArchitectureTransformationFlowStructureRelation:
architectureRelationOccurrenceRefs?:
architectureClaimRefs?:
selectedArchitectureStructureRefs?:
architectureStructuralViewRefs?:
architectureDescriptionRefs?:
architectureUseConcernRefs?:
claimScope?: U.ClaimScope, byValue
effectiveReferenceScheme?: EpistemeInterpretationScheme, byValue
modelUseStructureRef?: SelectedStructureReference
empiricalGroundingRelationRefs?:

functionalStructureViewRefs?:
functionalElementClaimRefs?:
functionalBehaviorClaimRefs?:
requiredOrDesiredEffectClaimRefs?:
actualTransformations?:
transformerSideSystems?:
candidateBearerRefs?:
inputConditionRefs?:
outputConditionRefs?:
functionalPortRefs?:

transformationFlowStructureViewRefs?:
transformationFlowStructureRef?:
transformationFlowStructureNetworkRef?:
networkCrossFlowRelationRowRefs[]?: E.18.NET NetworkCrossFlowRelationRowRef
networkArchitectureUseBranch?: namedContainingHolon | singleHolonClaim | explicitInterHolon
containingHolonRef?:
containingArchitectureRelationRef?:
containingArchitectureClaimRef?:
participatingHolonRefs[]?:
participatingArchitectureRelationRefs[]?:
participatingArchitectureClaimRefs[]?:
noNetworkBearerHolonAsserted?:
transformationFlowUnfoldingStructureRef?:
selectedPathOrSliceRefs?:
crossingBundleRefs?:
flowValuationRefs?:

mathematicalDescriptionRefs?:
mathLensUseRefs?:
correspondenceClaimOrRelationRefs?:
sourcePublicationOrEditionRef?:
representationRefs?:
publicationOccurrenceRefs?:
publicationFormRefs?:
carrierRefs?:
extractionOrProbeLocusRef?:
relationObservationClassRef?:
unexploredRegionRefs?:
hiddenRelationStructureReturnCondition?:
admissibleUse:
stopOrReturnCondition:
nonAdmissibleUse?:
```

This is a use/trace record, not a universal direct `U.Relation` declaration and not an obtaining-condition shortcut. Establish each positive `architectureRelationOccurrenceRef`, flow relation, cross-member relation, correspondence relation, empirical-grounding relation, publication occurrence, or project/work relation under its direct pattern before asserting it. Keep a bounded claim or description separate from an obtaining relation occurrence.

`groundedNonAdmissibleUse?` is an alias for the optional `nonAdmissibleUse?` value, used only for a supported restriction that matters to the receiving use.

For each question, pair the architecture subject with the relevant flow, network or portion of a flow (§4). Name at least one architecture-side reference (`architectureRelationOccurrenceRefs`, `selectedArchitectureStructureRefs`, `architectureStructuralViewRefs`, `architectureDescriptionRefs`, or a bounded `architectureClaimRefs` entry) and at least one flow-structure reference (`transformationFlowStructureRef`, `transformationFlowStructureNetworkRef`, `transformationFlowUnfoldingStructureRef`, `selectedPathOrSliceRefs`, `crossingBundleRefs`, or `flowValuationRefs`), the admissible use, and the condition for stopping or returning to the governing pattern. A network use also selects exactly one network architecture-use branch and supplies its required holon and relation/claim refs.

Keep another trace field only when it changes the next architecture move or receiving use; unused optional fields may be omitted. State non-use, uncertainty, or missing information when that distinction changes the operation.

Trace the connection as the account states it, using the terms and conventions available to its intended reader. Include an explanatory `nonAdmissibleUse` guard only where the wording, a familiar convention or a documented misunderstanding suggests a specific alternative and the difference changes a conclusion or action. For instance, a service can return a decision while the caller uses an earlier one (§4.5). An unused guard may be omitted without an absence entry unless a concrete receiving use needs to distinguish absence from missing information.

Use this record only when an actual architecture relation, bounded architecture claim, selected architecture-relevant structure, structural-view episteme, functional-structure view, transformation-flow-structure claim, or conditional architecture-description use depends on an E.18 TFS, an E.18.NET network, or one of the selected TFS's paths, crossings, or valuations. Stop when that architecture-to-flow-structure use and its stop or return condition are clear. If another claim is being made, apply its governing pattern and keep this record to the architecture/flow boundary.

What goes wrong if this pattern is missed: a transformation-flow diagram, graph-shaped mathematical description, path slice, flow valuation, statement of a desired or prescribed effect, or functional-view row becomes functional architecture, whole architecture ontology, actual `U.Transformation`, performed Work, work-result record, evidence, gate passage, or project decision by appearance.

For a completed transfer, trace what reached the recipient and establish what they used. Try removing the contribution in question and follow the remaining routes (§4). A design can permit a transfer without requiring it, even if that is how the work was done. Use E.18 for one TFS or E.18.NET for one network while C.30 remains the direct architecture-relation and selected-structure adequacy locus and C.30.ASV remains the architecture-structural-view locus.

Not this pattern when the question is only the TFS or network, a mathematical description, path, crossing, or flow valuation and no architecture use is being made. Use E.18 for one TFS, E.18.NET for one network, E.18.2 for its mathematical description, and C.29 when mathematical-lens use is current. Use C.30 for a direct architecture relation or architecture claim without this flow-structure use; use C.30.AD for a durable architecture description and C.30.ASV/A.6.F for a functional view without it. Apply any other claim's governing pattern and keep C.30.TFS-REL only for the architecture/flow relation.

