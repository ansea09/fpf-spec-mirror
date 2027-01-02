---
chunk_kind: "child"
pattern_id: "A.22"
pattern_title: "Structure and Structural Views"
section_id: "A.22:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.22/A.22__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.22 — Structure and Structural Views"
  - "A.22:4 — Solution"
line_start: 46441
line_end: 46782
dependencies:
  - "A.1"
  - "A.1.1"
  - "A.10"
  - "A.14"
  - "A.15"
  - "A.15.1"
  - "A.2.6"
  - "A.20"
  - "A.21"
  - "A.22.CGUS"
  - "A.3.1"
  - "A.6.0"
  - "A.6.1"
  - "A.6.2"
  - "A.6.3"
  - "A.6.5"
  - "A.6.F"
  - "A.6.P"
  - "A.6.REL"
  - "A.7"
  - "B.3"
  - "C.11"
  - "C.13"
  - "C.16"
  - "C.2.1"
  - "C.2.P"
  - "C.25"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.P"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.33"
  - "C.34"
  - "C.35"
  - "E.10"
  - "E.10.D2"
  - "E.17.0"
  - "E.17.1"
  - "E.18"
  - "E.18.3"
  - "E.18.NET"
  - "E.24"
  - "E.24.PUB"
  - "F.18"
  - "G.5"
  - "G.6"
keywords:
---

### A.22:4 - Solution

Select `U.Structure` as the A.22 ontic head: a dependent, non-agentive organization selected from independently identified constituents and obtaining relation occurrences under applied constraints for one named use frame.

The constituents keep their identities and kinds. Every selected relation occurrence must already satisfy its defining predicate and retain identity under that predicate's occurrence rule. A system or practitioner selects their organization; A.22 supplies the identity and boundary rule for that selected organization.

The applied constraints are the constraint claims used in the selection judgment, not the identity of the document, table, rule card, or constraint episteme that carries them. A usable frame states the question, admissible conclusion or action, and stop or return condition. A generic phrase such as “current use” or “appropriate structure” is not a use frame. Any optional explanatory overread follows F.19:4's plausible-reader test and remains outside structure identity.

For identity, use the four discriminators below. For the work of selecting, establish its own grounds (§4.1). A durable result episteme, operation binding, direct participation relation or decision keeps its own identity.

If you start with a diagram, graph, table, model or publication, take something the question asks you to establish. Follow a participant, condition or result it mentions back to a connection the answer depends on (§1). Use the legend and any applicable construction rule or source description to identify the participants and what would make the connection true. Trace it back to the design, installation or work concerned. For a supply arrow, for example, check what leaves one participant and what reaches the other. Could the same arrow under these conventions represent a plan even if nothing arrived? If both readings fit, ask the author which was intended when that matters. Make the distinction available to anyone who needs it to read the diagram. To establish actual delivery, seek a receipt or an observation at the receiving end. Leave each question open where its own evidence runs out. Use C.2.1 for a description, E.17.0 for view membership, the relevant publication or source-use pattern for those claims, and C.29 for unresolved mathematical representation, transfer or reliance. Test the relations themselves under their own predicates.

#### A.22:4.1 - Base `U.Structure` Identity and Selection

First determine which organization would answer the question in §1. For example, a venue must offer one room for a rehearsal of 70 people who need to work together. Its two rooms have 120 usable places in total. A division of 80 and 40 places and a division of 60 and 60 give the same total but different answers even when both rooms are free. Trace which places belong to which room. The usable capacity of an identified available room can settle the offer without a seat-by-seat drawing. For an order for the total number of usable places across both rooms, the certified total alone can suffice. The change in what the model must distinguish comes from the use of the answer.

For the organization selected for that use, recover four identity discriminators:

```text
StructureIdentity(S) = <
  independently identified constituents,
  selected obtaining relation occurrences,
  constraints as applied,
  one named selection-use frame
>
```

Base `U.Structure` identity has no ambient context field. A bounded-context label, `U.ContextSlice`, `U.ClaimScope`, project record, description, view, graph, table, or publication is not automatically an additional discriminator. If a scope is referenced by an applied constraint, that constraint contributes through the third discriminator. If a model-use structure is independently selected as a constituent of another structure, it contributes through the first discriminator.

The first discriminator is a plurality, not a graph node set created by notation. A separately useful C.13 collection may designate the same constituents, but collection membership neither proves parthood nor replaces their identities. The second discriminator contains the relation occurrences chosen for this organization; a relation name, edge label, tuple position, or adjacency row is insufficient. The third contains the semantic constraints applied; changing only the rationale, formatting, or publication of an unchanged constraint claim does not change this discriminator. The fourth names the use question, admissible conclusion or action, and stop or return condition.

Two references resolve to the same `U.Structure` when all four discriminators resolve to the same values. A changed designator, selecting system, method, work occurrence, result episteme, description, graph, representation language, view, or publication leaves the structure unchanged when the four discriminators remain unchanged. Replacing a constituent, a selected relation occurrence, an applied constraint, or the named use frame can identify another structure.

If a relation occurrence may have been reidentified, apply its relation pattern before reapplying A.22. A change to an explanatory guard alone does not change identity. If its content changes an applied constraint or a frame value, compare that existing discriminator.

If no current predicate definition, applicability condition, or occurrence rule can identify the required constituent or test the obtaining-relation claim for this use, stop at the description or representation and return `missing-governor`. If the governor exists and the available case basis is sufficient to apply its positive test but that test fails, return `factually unsupported`; if a fact needed to decide the test is unavailable, return `missing-information`.

State a negative only when an applicable non-obtaining criterion or complete closure basis and satisfying facts establish it. If the constraints or named use frame are absent, name that gap: the material may show an arrangement, but it does not yet support the claimed selected `U.Structure`.

For asserted dated selection Work, first establish the A.13 core: the performing System, local agential-role kind and membership criterion, and an obtaining assignment of its declared direct species for the relevant scope and time. A.15.1 independently admits the performance with its enacted Method and extent; F.6 applies afterward only for assignment-bound attribution. Establish any direct participation or A.6.1 operation binding needed by the receiving claim separately.

The following two records are recovery aids, not new ontic kinds. In `SelectedStructureBasis`, the selected structure, constituents, selected obtaining relations, applied constraints, and use frame state identity; the preserved/lost and action/stop rows state the use-return boundary rather than adding identity fields. For `preservedStructure` and the corresponding loss field, identify the parts, relations or constraints you need and show how to recover them, or where recovery fails. If the question concerns a grouping, check which members belong together. For a decision to use them together, also check the conditions for joint use at the required time. Where a form asks for the admissible action, state what the recipient can conclude if that is the entire use. When action is also at issue, specify what that conclusion permits the recipient to do.

```text
SelectedStructureBasis:
  selectedStructureRef:
  constituentRefs:
  selectedObtainingRelationOccurrenceRefs:
  appliedConstraintClaimRefs:
  namedSelectionUseFrame:
  preservedStructure:
  lostHiddenOrExcludedStructure:
  admissibleAction:
  stopOrNonAdmissibleUse: stop or return condition
  groundedNonAdmissibleUse?:

StructureSelectionUse:
  selectingSystemRef:
  selectionMethodRef:
  selectionWorkRef:
  directParticipationOrOperationBindingRefs?, when the receiving claim needs them:
  selectedStructureRef:
  selectionResultEpistemeRef?, when the judgment must persist:
  selectionDecisionRef?, when an accountable choice is current:
```

`StructureSelectionUse` records how the system performed the selection and reached the judgment. Enter the system, work, method, result episteme or decision in `SelectedStructureBasis` only if it independently figures in one of the four discriminators. For example, a team choosing which supply relations to study might itself be a supplier in one of them.

A `U.ClaimScope`, effective reference scheme, or model-use structure that merely qualifies a claim about either record does not enter base identity. A scope referenced by an applied constraint or a model-use structure selected as a constituent enters only through that already declared discriminator. `stopOrReturnCondition` is another name for `stopOrNonAdmissibleUse`, not an independently filled value.

A.22 structure-aspect names such as functional, mereological, modular, transformation-flow, control, semantic, causal, dynamical, algebraic, topological, geometric, or coarse-grained remain cues for which relations and constraints to recover. They do not identify a structure without the four discriminators. C.30.ASV `ArchitectureStructureKindRef` values remain architecture-local classifiers; a matching label does not imply identity.

#### A.22:4.1a - Auxiliary boundary

Use description, publication, source-use, evidence, work, gate, decision, release, architecture-description, and mathematical-lens patterns when those claims are being made. The A.22 application contains the selected-structure portion and any structure-use return condition required by §4.5; use each neighboring pattern only for the definition or test it contributes. A publication, diagram, graph, table, dashboard, file, model card, generated representation, or lens output may make a structural description or view available; it does not become the selected structure or supply neighboring claim authority by appearance.

#### A.22:4.1b - Constraint-governed unfolding structure

Use `A.22.CGUS` when the question is whether a particular continuation is available, whether any can work, or what the complete set is. Use the conditions and extent required by that question. Use its formal branch when the named use depends on the identity or CGUS membership of the selected organization. Then identify one A.22 structure with several locally declared loci whose bindings identify the independently selected constituents for the unfolding question; its selected obtaining relation occurrences and applied constraint claims must define at least two potential continuations across allowed cases. The loci are not free-standing A.6.5 slots. A separate case- and time-indexed result may enable zero, one, or several candidates. This specialization remains `U.Structure`; a Method, plan, Work or present-case continuation result is a separate object.

A route card, table, graph, README entry, narrative, slide, or happy-path example may describe or demonstrate the unfolding structure, but it is not the structure itself.

#### A.22:4.1c - Bounded And Cross-Context Model-Use Structure Specializations

`BoundedModelUseStructure` is a `U.Structure` selected over one model episteme, admitted model-use holons, the obtaining model-applicability, actual model-use, and model-expression-coherence occurrences defined and tested by A.1.1, applied constraint claims used by the selection judgment, and one named bounded-model-use frame. Its A.22 identity uses exactly those constituents, selected occurrences, constraint claims, and frame.

A claim scope, membership outcome, boundary display, or carrier is not an applied constraint by itself; a constraint claim may instead state a proposition about that scope or its A.2.6 membership predicate. No boundary crossing participates in that identity.

Continuity across model editions additionally requires the C.2.1 episteme-edition relation and declared A.1.1 continuity rule. `BoundedModelUseStructure` is not a holon, description, view, or endpoint manufactured by a later crossing.

`CrossContextRelationStructure` is a conditional specialization of a different already identified `U.Structure`. Membership requires obtaining crossing occurrences that satisfy independently defined predicates, selected among several bounded model-use structures, applied constraints, and one named crossing-analysis use, with all four A.22 base discriminators established.

Until a compatible crossing predicate and current facts establish those occurrences, a Context Map can describe only a proposed crossing organization and no positive `CrossContextRelationStructure` member is asserted. The selecting system and its work remain separate. Sharing a participant does not merge structures, and overlap does not prove parthood.

`CrossContextRelationStructure` is a provisional A.22-local designator for this conditional membership rule.

DDD `Context Mapping` names a repeatable way of constructing a Context Map; a `U.Method` claim uses A.3.1. When a mapping plan is needed, use A.15.2. An asserted dated mapping Work uses the complete admission grounds in §4.1; assignment-bound attribution additionally uses F.6.

C.2.1 identifies the resulting Context Map episteme independently. While crossing occurrences or the four structure discriminators are missing, its EntityOfConcern is the proposed or described organization. Once both are established, an episteme may designate the selected structure. It is additionally a `U.View` only when E.17.0 establishes `EpistemeViewpointConformanceRelation(E, P)`. Use C.29 for an unresolved mathematical correspondence or transfer question, and E.17/E.24.PUB for rendering or publication. These conditions preserve the source terms without merging the mapping, its product and the described organization.

#### A.22:4.1d - Transformation-flow structure network profile

Use `E.18.NET` when one engineering use selects two or more independently identified transformation-flow structures, or nested networks of them, together with obtaining relations across their boundaries. Apply the four A.22 discriminators: the TFS or nested-network members are the constituents; the cross-member relation occurrences satisfy their defining predicates and identity rules; the applied endpoint, boundary-exposure, and acyclic direct-member constraints are selected under E.18.NET; and the named network-use frame states the practical question, admissible conclusion or action, and stop or return condition.

Any optional explanatory overread follows F.19:4 and remains outside structure identity. The return condition reopens selection when a member, relation, constraint, or use-frame value changes and is not a fifth identity discriminator. The result is one dependent, non-agentive `U.Structure` specialization. E.18.NET defines the network's detailed identity, reference, recursion, local-state, and conformance rules; A.22 does not copy those fields.

Use the first discriminator to record structure constituents. Introduce a separately re-identifiable world-side membership relation only when a receiving use needs it and can supply its participants, obtaining predicate, and identity rule.

#### A.22:4.9 - Resolve a reference to one selected structure

Use `SelectedStructureReference` when a description, view, transformation account, or architecture claim must refer to the same selected structure. It is a bounded C.3 kind of reference values and an A.6.5 `RefKind` for this use, not another durable public U-kind. Its target range is the `U.Structure` individuals identified in :4.1.

A candidate reference value is interpreted as `<R, d>`: one effective reference scheme and one designation value identified under that scheme. R supplies designation equality and the resolution Method. Designation d includes every registry snapshot/version, temporal qualifier or other input that selects its target under R. A time of inspection or freshness observation that does not select the target remains an evaluation condition. Successful resolutions of one fixed <R,d> must identify the same S; using a lookup basis that selects another target requires an explicit change to d or R.

The reference value remains the same when both components remain the same under those rules. Different reference values can resolve to the same structure; identical printed tokens under different schemes need not. A carrier, description episteme, diagram, or the structure itself is outside this reference-value domain.

The membership criterion requires R to resolve d to exactly one independently identified structure S with all four :4.1 discriminators. The receiving use fixes the declaration edition and C.3.2 judgment slice with explicit versions and a temporal selector. It evaluates resolution using the target-selecting pins already fixed in d under R; a time-independent resolution states that condition. A new assessment can leave the same reference unresolved when its fixed resolution grounds are unavailable, without selecting another target.

For an admissible reference candidate, established unique resolution to S satisfies the criterion; a completed resolution to no target, several targets, or an object outside the target range fails it. If missing resolution data or an uncertain target still leave the criterion unsettled, the judgement is unknown. An uninterpretable candidate or an inapplicable slice is not-applicable under C.3.2.

If unique resolution is unestablished, you cannot rely on this reference to identify the structure. No negative claim about a purported structure follows. For an answer that can stand without that identification, check the alternatives under §1 on their own grounds. The kind continues while this candidate interpretation and membership distinction remain unchanged.

A returned document can help recover S, but the reader must recover the structure it describes rather than use the document as S. Resolve the four discriminators before testing any additional receiving condition, such as model-use or transformation-flow specialization. Reference membership establishes neither that specialization nor a description, viewpoint, architecture, or reliance relation. A proposal lacking established structure identity remains proposal content under C.2.1.

Retargeting explicitly selects a new <R,d> by changing R or a target-selecting component of d, then repeats resolution and the affected receiving tests. A path whose current content describes a different organization cannot replace S. Preserve the earlier target and dependent conclusions; reopen only uses whose target or required basis changed. A changed carrier or notation can preserve both reference and target when R retains their meanings.

For example, two drawings can designate one pump-flow structure with the same constituents, obtaining connections, applied constraints and use frame. They may use different reference values while resolving to that same S. A new drawing that proposes a replacement connection is proposal content until its required structure basis is established; retaining the old file path does not retarget the earlier reference or make the proposed connection obtain. For a registry reference with d=(CoolingFlow, registry@v1, t1), choosing the same printed path under registry@v2 and t2 changes d and requires explicit selection of that new reference. If the v1 snapshot becomes unavailable, the earlier reference remains the same and its resolution judgment becomes unknown; v2 does not supply a replacement target for it.

#### A.22:4.2 - Structure claim reliance relation selection


When a structure claim relies on something beyond the selected structure, identify the reliance relation and apply the definition or test that supplies its participants and conditions. Use that definition for the relation's required fields and use limits.

| Reliance relation kind | What is named | Definition or test to apply |
| --- | --- | --- |
| Source-description relation | source episteme, source view, publication form or rendering where relevant, described structure or structure claim, source-basis pins or structure-use return condition, admissible use, and any grounded non-admissible use | `A.7` when nearby objects need distinguishing; `C.2.1` and `E.10.D2` for the episteme and describing use; `E.17.0` for claimed view membership; `A.6.3` for a source-to-receiving construction; `E.17` for a source-backed reader face; `E.24.PUB` and local rules for publication |
| Base-dependence or basedness | dependent and base, named direct predicate, and an optional C.2.1 assertion episteme; scope, time and evidence only when the relation or receiving use needs them; admissible use and any needed return condition | `A.6.6` for direct-relation recovery and optional assertion content; the subject-specific relation pattern supplies participant meanings, applicability, obtaining predicate and any needed occurrence identity |
| EntityOfConcern or empirical grounding | claim-bearing episteme, its EntityOfConcern, and effective ReferenceScheme; when empirical grounding is claimed, the grounding holon, covered claim subgraph, and obtaining C.2.1 `EpistemeEmpiricalGroundingRelation`; claim scope, optional model-use structure, describing-use viewpoint, reference plane, and observation or witness condition only when current | `C.2.1`, `A.2.6`, `A.1.1`, `E.17.0`, `A.6.4`, `A.6.3.RT`, and `A.6.6` only for a separate base-dependence claim |
| Evidence or witness reliance | the evidence-use relation and target claim; provenance, witness publication or observation record, time and currentness when the receiving use needs them; if an evidence graph is current, its graph path remains a mathematical or provenance expression rather than an action route | `A.2.4` for evidence-use classification; `A.10` when provenance or bounded reliance must remain recoverable; `G.6` when a citable evidence-provenance path is needed |
| Mathematical-lens reliance | the mathematical object and its correspondence to the named subject, how the relevant constituents, relations and operations are represented, what you can infer or do in the subject from the result and what the representation loses, and the use and stop conditions needed by the receiving claim; when C.29 is applied, retain its result and any output reference required by the receiving use | `C.29` when mathematical representation choice, transfer, or reliance remains unresolved; `C.26` only when a residual contextual-model obstruction calls for its quantum-like lens; `F.9` only for separately needed cross-context semantic correspondence; the named mathematical-lens pattern for its claims |
| Simulation, generated representation, model, or extracted trace | source episteme and publication when source availability matters, representation or extraction method, validation boundary, which participants, connections and constraints you can recover from the result and which distinctions it omits or obscures, and any structure-use return condition required by §4.5 | `C.29` when a mathematical representation-choice, transfer, or reliance question remains unresolved; `E.10.D2` and `E.17.0` for description and view claims; `E.17` and `E.24.PUB` for publication; `C.2.1` only for episteme identity or a claimed empirical-grounding relation; `A.10` for evidence; or the pattern that defines or tests the simulation, extraction, or validation claim |

If the required reliance relation remains unestablished, retain the usable source description or recognition cue with that limit. Do not create a generic reliance record to make the claim look resolved.

`U.Structure` does not carry description, representation, extraction, mathematical-lens, simulation, or generic reliance state as an internal structure field. Those are source-description, source-use, base-dependence, evidence, lens, extraction, simulation, or publication relations about a structure. `PublicationRef` is not an admissible substitute for the source episteme, source view, evidence relation, direct-relation assertion, or lens output.

#### A.22:4.3 - Structural descriptions and views

Structural descriptions use C.2.1 episteme identity; claimed view membership uses E.17.0. Every record whose name ends in `Description@Context` here designates an existing `U.Episteme`: C.2.1 supplies its identity and E.10.D2 constrains its describing use. Every record whose name ends in `View@Context` remains that same episteme and has `U.View` membership only when the E.17.0 conformance test to a viewpoint episteme passes. A.6.3 supplies only an optional source-to-receiving construction. The `@Context` suffix is a local retrieval convention; it does not add a context object or identity field.

In the description and view forms below, `admissibleUse` states the use and its limits. `nonAdmissibleUse?`, also named `groundedNonAdmissibleUse?`, carries one optional explanatory guard under F.19:4's plausible-reader test; the two names do not introduce separate fields.

```text
StructuralDescription@Context ::= {
  descriptionId,
  entityOfConcernRef,
  effectiveReferenceScheme,
  selectedViewpointRef?,
  selectedModelUseStructureRef?,
  structureRefs: FinSet(SelectedStructureReference),
  structureClaimRelianceRefs?: FinSet(EvidenceRelationRef | EvidenceProvenanceRelationRef | MathLensUseOutputRef | StructureUseReturnConditionRef | U.EpistemeRef),
  describingEpistemeRef,
  admissibleUse,
  nonAdmissibleUse?
}

StructuralView@Context ::= {
  viewId,
  entityOfConcernRef,
  effectiveReferenceScheme,
  selectedViewpointRef?,
  selectedModelUseStructureRef?,
  structureRefs: FinSet(SelectedStructureReference),
  structuralAspectDescriptionRefs?,
  selectedRelationsOrOperations,
  hiddenOrLostStructure,
  admissibleUse,
  nonAdmissibleUse?
}
```

The EntityOfConcern and effective scheme identify the episteme with its claim content under C.2.1. `selectedViewpointRef`, when present, records that this named describing use selects viewpoint P; it does not establish conformance or `U.View` membership.

`selectedModelUseStructureRef`, when present, resolves one independently selected `BoundedModelUseStructure` used by the receiving assertion or calculation; it is neither episteme identity nor another viewpoint field.

When reliance is on a named claim, `U.EpistemeRef` resolves the C.2.1 claim-bearing episteme; a PatternID normally locates the definition, constraint, or test it uses, and a ClaimGraph is added only when that identity changes the use.

#### A.22:4.3a - Orientation belongs to a representation of a named structure

Use *vertical*, *horizontal*, *above*, *below*, or *at the same level* as structural shorthand only when the reader can recover **which object's structure is represented, which relation is shown, and how the drawing or ordering convention represents it**. These words can make an explanation easier to follow. Their useful content comes from the named structure and convention.

For example, a diagram of a Method's composition may place encompassing Methods above their constituents and draw each established `methodPartOf` connection upward. A diagram of result use may point from a supplying Method on the left to a receiving Method on the right. State which result the receiving Method uses and under what conditions. For an actual run, trace who produced that result and who used it. The horizontal arrow establishes no parthood. Rotating either diagram changes its orientation, not those relations. Conversely, two boxes at the same height need not denote peers, independent participants, objects of one kind, or simultaneous work.

Recover the relation before choosing an axis:

| Represented subject and question | What gives the orientation meaning |
| --- | --- |
| A System or Method and its constituents | The whole–part relation and its independently established participants; nesting or height alone supplies neither. |
| Kinds, concepts, or Methods ordered by generality | The declared classification, inclusion, subsumption, or refinement relation and its direction. This is a different structure from composition. |
| Actions, result uses, or possible continuations | The named order, dependency, guard, overlap, or return relation. Several relation kinds may require different arrow labels in one picture. |
| Systems, resources, or performed work in space | Their placement, adjacency, or spatial relation in the stated reference frame. Literal vertical and horizontal directions remain spatial claims about these participants. |

A holon can participate in several structures, each with its relevant relations and constraints. A family of holons drawn as a hierarchy need not be one tree. Calling a representation a *lattice* requires the mathematical claim used: a specified order, the requisite meets and joins, and a justified correspondence to the represented subject. Use C.29 when a mathematical representation-choice, transfer, or reliance question remains unresolved. A branching picture or the presence of several encompassing wholes establishes none of these properties.

For a first explanation, a sentence such as “in this diagram of Method composition, upward arrows connect a constituent to its encompassing Method” is sufficient when the relations are already clear. Add a separate structure, view, or mathematical account only when the intended use needs it. C.30.ASV:4.5a develops the selection of structures for Methods; C.30.STRAT recovers an unresolved architecture label.

#### A.22:4.4 - Extracted and transformed structural views

Recover the extraction or transformation basis when a view of structure is obtained from a corpus, trace, model, simulation, or generated representation, through a mathematical lens or coarsening pass, or within an observer or budget boundary, and may hide distinctions. To fill the preservation and loss fields, follow one relation from its participants in the source through each grouping or omission. Try working back from the result. For example, combining two stages into one box can leave both incoming connections visible while hiding which stage receives each input. Try exchanging the two destinations and check whether both arrangements are possible under the source constraints. To rely on the shorter account, show why every permitted arrangement it represents supports the intended inference. To check coverage, start independently of the extracted view. Trace the contributions the question covers back to their possible sources (§1). Establish which relations there would reach the source record and which the extraction would retain. If a relevant relation could escape either step, test whether its presence would change the conclusion. Limit the claim where the answer remains open (see the code analysis in §4.8).

```text
ExtractedStructuralView@Context ::= {
  extractedViewId,
  entityOfConcernRef,
  effectiveReferenceScheme,
  selectedViewpointRef?,
  selectedModelUseStructureRef?,
  sourceCorpusOrTraceRefs,
  structureRefs: FinSet(SelectedStructureReference),
  extractionDescriptionRef,
  preservedStructure,
  lostStructure,
  validationBoundary,
  structureUseReturnCondition?,
  admissibleUse,
  nonAdmissibleUse?
}

StructureExtractionDescription@Context ::= {
  extractionDescriptionId,
  entityOfConcernRef,
  effectiveReferenceScheme,
  selectedViewpointRef?,
  selectedModelUseStructureRef?,
  sourceInputKind,
  lensOrMethodRef,
  budgetOrObserverBoundary?,
  preservedStructureKinds,
  lostStructureKinds,
  validationBoundary,
  structureUseReturnCondition?,
  admissibleUse,
  nonAdmissibleUse?
}

StructuralAspectDescription@Context ::= {
  aspectDescriptionId,
  entityOfConcernRef,
  effectiveReferenceScheme,
  selectedViewpointRef?,
  selectedModelUseStructureRef?,
  aspectKindRef,
  structureRefs: FinSet(SelectedStructureReference),
  structureClaimRelianceRefs?: FinSet(EvidenceRelationRef | EvidenceProvenanceRelationRef | MathLensUseOutputRef | StructureUseReturnConditionRef | U.EpistemeRef),
  admissibleUse,
  nonAdmissibleUse?
}

StructuralCoarseningDescription@Context ::= {
  coarseningDescriptionId,
  entityOfConcernRef,
  effectiveReferenceScheme,
  selectedViewpointRef?,
  selectedModelUseStructureRef?,
  sourceStructureRefs: FinSet(SelectedStructureReference),
  resultStructureRefs: FinSet(SelectedStructureReference),
  preservedUnder,
  brokenBy,
  lostStructure,
  structureUseReturnCondition?,
  admissibleUse,
  nonAdmissibleUse?
}
```

#### A.22:4.5 - Structure-use return

Can two arrangements that the shorter account shows alike require different conclusions? For one suitable action, take all arrangements the recipient still cannot distinguish at the choice (§1). Which action, if any, works throughout? If each action fails somewhere, trace one such failure for each option. If an arrangement permits no suitable action, more detail can reveal that obstacle but cannot supply the missing action. If each arrangement does permit one, look for information that can separate some of the conflicting arrangements in time and repeat the test on the groups it leaves (A.21 §4.6). A `StructureUseReturnCondition` names the hidden distinction, the use that needs it and when to recover it. Stop with the shorter account if it suffices. Otherwise trace the difference back through the steps that produced the account (§4.4). Recover the last source that still distinguishes the arrangements, or look for independent evidence of the connection in question (§4).

**Who can change the way the work is judged?** Follow the result into the recipient’s work to find what would let them proceed. Read any acceptance clause separately. Trace the rule for judging the work to its grounds and check how the test applies it. Try a result that would pass, close to a limit if there is one. Establish what that would settle about acceptance and what the recipient could still be unable to do. Before counting on such a result, check whether the work can produce it. If no attainable result passes, trace the conflict to the rule or the means of meeting it. Trace the expected answer back to its source. If it is a prediction, establish what agreement with it would show. Follow the work to the observation used in that test. Where the two paths share a source, could one mistake change the expected and observed answers together and leave them in agreement? Return to the [applicable constraint and the actual result](https://fpf.tools/A.20:4.3). If the difference is in the original material, who could read it without relying on that source? If it never reached the material, who could still observe the effect in use? A shared influence can also be exposed by [changing how it affects one of the observations](https://fpf.tools/RMP.12:4.2).

**To change views**, keep the work and the particular result fixed as you go from performers to methods and back (E.18.NET §4.7). Trace the judgement to the result received, the result to the test run, and the test to the rule and the means built to apply it. Use instructions and records to identify who chose the rule, built the means, ran the test, received the result and judged it. At each step distinguish performing the work from choosing how it was to be done. Follow the judgement forward to see who acted on it. At which point could a different choice have been made (A.3.1.MR §4.2.1)? Establish separately who has the means and authority to change it now.

For example, the same report can come from a service that builds tests from a description of the expected behaviour or one that runs tests supplied ready-made. If the program under test supplied its own expected answer, agreement can hide the fault. To revise the test, a developer may need access to the builder even when the service can repeat every run.

#### A.22:4.6 - Relation to architecture
`StructuralAspectDescription@Context` describes one selected structural aspect under A.22. It is not an `ArchitectureStructureKindRef` by itself. `ArchitectureStructuralView@Context` is a C.30.ASV view over the architecture claim or selected architecture-relevant structures. An asserted architecture relation is an independently obtaining C.30 `ArchitectureRelation` between a holon and a selected structure.

A.22 identifies the selected organization. C.30 tests the `ArchitectureRelation` between it and one holon. C.30.ASV tests an architecture structural view. Apply the relevant C.30 subpattern for description and adequacy. A reference in an architecture description establishes neither the relation nor view conformance.

#### A.22:4.7 - Boundary and repair table

| Tempting collapse | A.22 repair |
| --- | --- |
| A reliance relation is taken for the structure. | Identify the structure by §4.1. Establish any claim about source description, source use, base dependence, grounding, evidence, lens use, simulation, extraction or representation separately under its own test. |
| A diagram, graph, table, dashboard or publication is taken for the structure. | Use the legend or construction rule to identify the connection being claimed. Check it in the subject concerned (§4). Recover the description or view and, where relevant, its publication occurrence, form or carrier. Test reliance as above. |
| A transformation-flow graph expression is the structure in every sense. | Use `E.18` for one selected TFS and its internal paths, crossings, and valuations; use `E.18.NET` for a selected network of independently identified TFS members and cross-member relations; use `E.18.2` for the graph expression and `C.29` only when a mathematical representation-choice, transfer, or reliance question remains unresolved. A.22 supplies only the selected-structure identity, and `C.30.TFS-REL` defines and tests the architecture-to-transformation-flow relation claim. |
| A mathematical lens output is the structure. | Use `C.29` for lens-use result and admissibility, and cite `MathLensUseOutputRef` when the receiving use needs that reference. Show how to read the needed relation back from that result, what it leaves open and where to stop (§4.4). |
| A structure is cited as sufficient basis for evidence reliance, assurance, safety, causality, or gate passage. | Use `A.10` for claim-bound evidence reliance, `G.6` when a citable evidence-provenance path is needed, `B.3` for a named assurance claim, the safety pattern for safety, `C.28` for causal use, `A.20` for internal-constraint validity, and `A.21` for a gate decision. |
| A structure is a decision or work record. | Use `C.11` or the project-side decision pattern for the decision, `A.15` for the work-family object, and `C.2.1` for an episteme describing it. `A.20` or `A.21` applies only when an internal-constraint result or gate decision is at issue. |
| Architecture is treated as identical to a selected structure. | Use `C.30` to test the `ArchitectureRelation` between the holon and selected structure. Recover the architecture claim and any description or view separately. |
| Function, module, interface, platform, layer, stack, block, expert, cache, router, or gate becomes a root kind by appearing in structure prose. | Use `C.30.STRAT` for an ambiguous source label, then the definition or test required by the recovered claim: `A.6.F` for function, `A.6.M` for a module-interface relation, `A.6.0` for a signature, `A.6.5` for relation slots, `A.6.B` for boundary norms, `A.6.C` for contract unpacking, `A.6.P:4.11a` for service or access wording, `E.18` for transformation-flow structure, or `C.30.ASV` for an architecture structural view. Apply any other pattern only for the claim it defines or tests. |

#### A.22:4.8 - Worked slices

**Maintenance-isolation structure selection.** In this constructed case, a planner chooses which relations matter for planning pump-skid isolation. Under the project’s independently tested installation predicates, Motor_12 drives Pump_37, Bus_7 supplies Motor_12, and Valve_In_4 and Valve_Out_4 lie on the inlet and outlet material paths of Pump_37. Assume these are the complete live energy and material paths for this illustration.

```text
named selection use: choose isolation points before Pump_37 maintenance
constituents: independently identified Pump_37, Motor_12, Valve_In_4, Valve_Out_4, and Bus_7
selected obtaining relations: the established drive, supply, inlet-path, and outlet-path occurrences with the participants named above
applied constraints: isolate every live energy and material path to Pump_37; retain only relations relevant to this isolation use
selecting system: MaintenancePlanner_A
selection method: IsolationStructureSelectionMethod
selected structure: Pump37_MaintenanceIsolationStructure
admissible action: prepare the isolation sequence from the selected paths
stop: reopen selection when a constituent, selected occurrence, or isolation constraint changes
```

`Pump37_MaintenanceIsolationStructure` is identified by the constituents, selected obtaining occurrences, applied isolation constraints, and maintenance-isolation use frame. The selection method and any C.2.1 episteme describing the judgment remain separate.

The selected organization directs planning to Bus_7 and both material-path valves; it establishes no completed isolation. If the completeness assumption fails, return to path identification before planning from this selection.

A C.29 graph may represent the same organization, while the predicates of the selected relation occurrences remain its obtaining basis. A visually identical graph with an unestablished connection remains a representation candidate.

**Which connection does the graph show?** A team wants to identify the next stage on the refrigerant path. Use the refrigerator scheme of E.18.2:4.5. Suppose the selected design edition specifies that the compressor discharge feeds the condenser directly. Its graph maps the two design positions to labelled vertices and direct flow to a directed edge. The edge runs from the compressor to the condenser. Here the graph describes the selected transformation-flow structure. It answers which stage follows compression on that path in this design.

In a record of reliance, `relationKind` can therefore be *source-description*. The `relationContribution` is the represented direction and adjacency of these two positions. The identified circuit description supplies the correspondence. A reversal of the arrow with the same legend would misdescribe this connection. A change of circuit or legend requires checking the correspondence again. The graph can retain this answer while the installed device stands idle. To report actual flow on that connection, look for observations or other evidence that establishes its direction and timing on the installed device. A claim about circulation through the whole circuit also needs grounds for the rest of the path. A sample during startup can establish flow then and leave later circulation open.

Other uses of the same drawing can require a different relation. E.18 defines the selected flow structure or crossing, A.6.6 tests base dependence, A.10 traces the grounds of an independently supported evidence claim, and C.29 tests the adequacy of a mathematical representation for the proposed inference. Choose the one the receiving question relies on. Use C.30.TFS-REL for a claim relating an architecture to this flow structure. A work, gate or decision claim draws on its own grounds under A.22:4.7.

**Extracted code structure slice.** A code-agent relation graph or probe JSON reports imports, calls, registry wiring and data-flow links. Trace a reported link to the code edition and the extraction rule. For a declared import, check which name the module imports as written. To establish the target file, resolve the name under the applicable loading rules. For a stage loaded by a registry, check the configuration against the code that loads it. For each reported link the claim relies on, check its type and what it connects. To find omissions, start independently from the sources the question covers. For explicit imports, read the declarations in each module in scope and match them back to the graph. For a claim about runtime calls, check which calls the observation method would capture. To establish a call on one run, look for the caller, target and call event in a trace of that run. A trace covering only part of the run can miss the call. State the coverage of the check and when to return to the code or trace. Limit the extraction claim to the relations and scope checked. For an A.6.3 epistemic-viewing claim, identify source episteme `X` and receiving episteme `Y`, their same EntityOfConcern, and the projected or re-expressed ClaimGraph and ReferenceScheme. Qualify `Y` as a `U.View` only when the applicable E.17.0 viewpoint conformance independently obtains. A claim about the codebase architecture, internal agent belief, assurance or release readiness still needs its evidence and governing predicate.

```text
ExtractedStructuralView@Context:
  sourceCorpusOrTraceRefs: repo snapshot, probe outputs, traces
  preservedStructure: for each explicit import checked here, the graph identifies the declaring module and the name as written. No target file is inferred from that name alone
  lostStructure: unexamined modules and generated code outside the snapshot, unresolved link types, dynamic calls the extraction misses
  validationBoundary: probe coverage and source codebase or publication edition
  structureUseReturnCondition: when an architecture decision, assurance use, or repair depends on a relation not observed by the extraction
```

