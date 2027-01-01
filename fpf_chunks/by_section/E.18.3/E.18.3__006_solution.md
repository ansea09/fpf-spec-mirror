---
chunk_kind: "child"
pattern_id: "E.18.3"
pattern_title: "Constraint-Governed Transformation-Flow Unfolding Structure"
section_id: "E.18.3:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.18.3/E.18.3__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.18.3 — Constraint-Governed Transformation-Flow Unfolding Structure"
  - "E.18.3:4 — Solution"
line_start: 139795
line_end: 140041
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.PROD"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.22.CGUS"
  - "A.3.4"
  - "A.6.3.NAR"
  - "B.3"
  - "C.18"
  - "C.19"
  - "C.30.TFS-REL"
  - "C.32.CONWAY"
  - "C.32.P2S"
  - "E.17"
  - "E.18"
  - "E.18.1"
  - "E.18.3"
  - "E.18.NET"
  - "E.23"
  - "G.11"
  - "G.5"
keywords:
---

### E.18.3:4 - Solution

E.18.3 is a membership-and-use profile for one selected A.22.CGUS `U.Structure`. The selected structure keeps the four A.22 identity discriminators.

Its applicable E.18 substrate is independently identified as one TFS, one parent-relative internal `SubflowRef`, or one E.18.NET network. E.18.3 asks whether the selected CGUS uses positions, bindings, and already-obtaining occurrences from that substrate, together with its current constraints and use frame, to satisfy the transformation-flow unfolding conditions below.

| Coordinate | Required transformation-flow recovery | What you can conclude when recovery is incomplete |
| --- | --- | --- |
| A.22 identity | One `selectedCGUSRef` resolves independently identified constituents, selected already-obtaining relation occurrences, applied constraints and one named selection-use frame. | Keep the current record, graph, table or explanation and return the missing A.22 discriminator. |
| Flow case | Classify the independently identified E.18 substrate used by the selected CGUS as one TFS (which may have several valuations), one parent-relative internal `SubflowRef`, or one E.18.NET network over independently identified TFS or nested-network members and exact cross-boundary occurrences. The substrate ref never resolves to `selectedCGUSRef`. | Keep the flow cue; do not mint another TFS, network member, reciprocal CGUS, or giant flattened flow. |
| Transformation subjects | Name each subject used by this unfolding question and the kind under which the question uses it. When replay of kind membership needs its basis, cite the definition or test supplying the criterion and the current facts or evidence showing that the subject meets it. An ordinary case may have one transformed entity. A multi-object flow may need several independently identified subjects. | Keep the subject wording as a cue and stop before structure qualification. |
| Position mappings | Each transformation-flow position maps one established `CGUSLocusBinding` through an E.18 `FlowPositionRef` and beta resolution to the same selected constituent; the current use binding retains its independently established CtxState. | Keep the candidate places in an ordinary explanation and name the missing locus or flow binding. |
| Relation occurrences | Every selected internal relation, dependency relation, cross-member relation, or independently defined guard-relation occurrence cites its already-obtaining occurrence, predicate-definition source, participant meanings, and current basis. A relation-reference episteme may classify that occurrence but creates neither kind nor occurrence. E.18.3 defines no generic guard relation. | Keep a proposed edge or question and use the A.6.RCD blocker selection stated in `4.1`; otherwise name the missing predicate definition, facts, occurrence, or binding. |
| Applied constraint or condition claim | A continuation condition that is a claim stays in `appliedConstraintClaimRefs[]` with its predicate or test, applicability, case inputs, and current facts or evidence. Its label and current edition do not establish satisfaction. | Name the missing test, applicability result, input, fact, or evidence. Return `unknown` when that gap prevents determination under the applicable condition logic; retain an independently established `disabled` result and distinguish an evaluation `error`. |
| Current continuation result | Each candidate evaluated has a `ContinuationJudgementResult`; the current set distinguishes enabled, disabled, unknown, and error outcomes for one case and window. Zero or one enabled candidate does not revoke CGUS or E.18.3 membership. | Return the incomplete judgement or current-set result; do not infer a continuation from an applied-claim ref, event label, or relation name. |
| E.18 guard event | A `GuardFail` emitted by `USM.CompareGuard` or `USM.LaunchGuard` stays an E.18 event; the guard's `GuardOwnerGateId` aggregation assignment and current gate-assignment facts remain under E.18/A.21. The event is not a GateCheck or `U.Relation` occurrence. | Recover the event and aggregation-assignment facts, or omit the event claim. |
| Constraint and topology | Applied conditions, E.18 guard events, independently defined guard relations, branches, joins, cycles, partial orders, or many-to-many dependencies change admissible continuations for the named use without collapsing into one object kind. | Keep the linear display provisional or narrow the use. |
| Description and use boundary | A description or slice states the structure it preserves and omits for its declared use; C.33 is added only when carrier loss affects a declared architecture use. Ordinary stop and reconsideration remain use boundaries. | Narrow or repair that description or use. Missing loss, publication, or assurance material does not deny an independently established E.18.3 structure. |

Use the display to recover the selected values. It introduces no record kind and supplies no structure identity.

```text
selectedCGUSRef
flowCase: oneTFS | internalSubflow | network        # Plain choice for this use
transformationSubjectRows[]:
  subjectRef
  subjectKindRef
transformationPositionMappingRows[]:
  admittedCGUSLocusBindingRef
  flowPositionRef
  exactPositionBindingRef
continuationJudgementResultRefs[]              # one result per assessed candidate, case, and window
currentContinuationSetResultRef?               # when the question calls for the current set
appliedConstraintClaimRefs[]?                  # each condition basis retains its test, applicability, case inputs, and facts
e18GuardEventRefs[]?                           # GuardFail events emitted by E.18 guards, never relation occurrences
guardGateAssignmentFactRefs[]?                 # required with cited E.18 guard events under E.18/A.21
relationReferenceEpistemeRefs[]              # EntityOfConcern is an exact already-obtaining relation occurrence only
neighboringValueUseRows[]
transformationFlowStructureRef?             # independently identified one-TFS substrate; never selectedCGUSRef
subflowRef?                                  # parent-relative internal substrate in one TFS; never selectedCGUSRef
transformationFlowStructureNetworkRef?      # independently identified E.18.NET substrate; never selectedCGUSRef
pathIds[]?
pathSliceIds[]?
flowValuationRef?
preservedTransformationStructureRefs[]
structureInformationAdequacyNoteRefs[]?
stopCondition
reconsiderationConditions[]:
  conditionClaimRef
  affectedStructureRef
  nextQuestion
  relevantPatternRef?: cite only when it locates a needed definition, constraint, predicate, test, evidence or assurance rule, or a Method's way of doing and applicability
```

The four A.22 discriminators identify the selected CGUS. Filling in the display does not establish that identity. The mutually exclusive substrate fields identify independently current E.18 objects used by that CGUS; none is another identity field and none resolves to `selectedCGUSRef`. `flowCase` and the remaining rows show why that one CGUS qualifies and let the current use replay its substrate, subject kinds, relation predicate definitions, position bindings, and reconsideration boundaries.

No ambient context, transformed-subject label, path, valuation, tag, record edition, demonstration, or profile field becomes another identity discriminator.

Use the two bases in `A.22.CGUS:4.2`. An applied condition claim keeps its test, applicability, inputs and facts. An E.18 `GuardFail` and its gate assignment can supply facts. Establish what the rule makes that event mean for this candidate. A relation reference requires an independently obtaining occurrence. The `ContinuationJudgementResult` cites the bases used and records `enabled`, `disabled`, `unknown` or `error`. Aggregating these results leaves structure membership unchanged.

Distinguish a path in one TFS from a demonstration. `PathId`, `PathSliceId`, `FlowValuation`, and `FlowPositionRef` stay with one E.18 TFS. A post-qualification demonstrative slice is a separate C.2.1 episteme about the CGUS. Before qualification, a card or explanation remains about the actual subject, question, or proposed continuation set and need not be materialized as an episteme unless persistence or replay requires it.

A pattern-selection flow, selected-pattern-application flow and downstream-subject-work flow keep different EntitiesOfConcern, changes, Work occurrences, results, applicable definitions and tests, constraints and reconsideration conditions.

If all relevant participant positions and selected internal relation occurrences resolve to one TFS with their complete incidences, use the positions needed by the question and, when current, one complete top-level demonstration locator `<transformationFlowStructureRef, pathSliceId, DesignRunTag>`. A detailed internal portion remains one parent-relative `SubflowRef`.

If independently identified TFS or nested-network members cross, use E.18.NET to recover the network membership and exact cross-member occurrence requirements, including the applicable predicates and current facts showing that the membership and occurrences obtain; the mutually exclusive A.22 network locator applies and the top-level one-TFS triple is absent.

A result, tool, context, constraint, shared label or displayed arrow neither merges network members nor supplies their relation. Each member keeps its own boundary. Work, actual transformations, valuations and position state stay with their respective leaf TFSs. Nested pattern-selection content is present only while its exact source or selection-provenance relation is current for the declared demonstration use. When present, it contributes its own candidate, fit finding or recommendation rather than borrowing a later application result.

Identify the transformation flow by its `U.Structure` references. Show which participants, connections and constraints the description keeps, citing the corresponding `U.Structure` references. Trace what each proposed continuation requires in the flow itself and then in the description. For example, a line to the next operation can hide a second input required at the same time. State which dependencies or alternatives the reader can recover, which were expected but never recorded, which disappeared in making the extract and which remain in the record but hidden from that reader. Use exact C.33 epistemes for this account when carrier loss affects a declared architecture use.

A stop or reconsideration condition is an ordinary use boundary unless a relation occurrence is independently defined and shown to obtain by its applicability conditions and current facts. G.11 supplies the source-currentness and decay tests; E.18 supplies one-TFS slice-local refresh.

There is no generic method-to-work linkage here. When one named use relies on a Method-to-Work claim, cite the already-obtaining relation or result and the concrete definition, test or rule that supports it; keep Method, qualifying MethodDescription, WorkPlan, readiness and dated Work separate.

A pattern ref, intended realization, selected continuation, imperative sentence or displayed sequence does not admit any episteme as `U.MethodDescription`. A.3.2 supplies the membership test: one already identified C.2.1 episteme whose EntityOfConcern is one admitted `U.Method` and whose ClaimContent makes at least one substantive way-of-doing claim.

Each Method, qualifying MethodDescription, WorkPlan, work-entry result, dated Work, actual Transformation, production/inception/completion, evidence, evaluation, or source-use object must first be independently identified; any membership, occurrence, evidence, evaluation, or source-use claim obtains only when current facts or evidence satisfy the applicable definition, test, predicate, or rule. Only current objects and already-obtaining relations may enter the structure.

#### E.18.3:4.0 - Ordinary start and conditional formal recovery

Begin with the alternatives the recipient is considering. If the recipient needs to find a way forward, work back from the required result. Try changing who supplies a missing contribution or when it becomes available (A.22.CGUS §4.1). For each candidate, follow the operation to the inputs it needs and the restrictions the larger undertaking imposes. Trace the necessary conditions to where they hold, and ask which differences among possible cases change the answer. For two stages that must join, both may be individually enabled yet their outputs may belong to incompatible configurations. Check the configuration when the recipient needs the joint continuation. When one established condition already excludes that continuation, that fact can settle the question. An ordinary explanation can also identify what remains unknown. Use it directly when sufficient.

[Find when the conditions must hold together](https://fpf.tools/A.22.CGUS:4.1.1). For a choice depending on a test, determine what the decision maker can know by then. A test that returns an inconclusive result can activate a specified alternative. When no message arrives, establish what the rule permits in silence. For a guaranteed choice, take all the cases the decision maker still cannot distinguish. Rule out each action that would be unauthorised or block completion in any of them. At each later choice, group the possible courses again by what that participant can tell at that point. Courses the first participant could distinguish may now require one instruction. Work out the instructions together. After changing an earlier choice, check which courses and messages are now possible and whether the instructions still ensure completion in time (A.22.CGUS §4.1). If every available response fails in some case still possible at that choice, the earlier instructions that can lead there cannot guarantee completion. Try changing them. Rule out the guarantee for the arrangement only when every permitted set of instructions can fail. If the evidence leaves a choice open, state what remains to be established. To find a remedy, try making the difference visible earlier or changing the preparation so that one response works across the cases (§4.0). Take any proposed change of commitment to those entitled to decide.

Use the numbered recovery branch below only when a named use depends on the identity and qualification of the unfolding organization as an E.18.3 structure. Comparison, publication and stronger reliance retain their own requirements for the claims made. That recovery preserves the membership and current-result distinctions; it is not a prerequisite for understanding or correcting an ordinary route-like card.

1. Recover one selected A.22.CGUS and its four identity discriminators; do not create a reciprocal E.18.3 structure.
2. Name the current transformation subject or subjects, their kinds and the E.18 positions and bindings used by the question.
3. Classify the independently identified E.18 substrate used by `selectedCGUSRef` as one TFS with its valuations, one parent-relative internal `SubflowRef`, or one E.18.NET network of independent members and exact crossings; do not resolve the substrate ref to the selected CGUS.
4. Discriminate every continuation basis before judging a candidate. Keep an applied condition claim with its test, applicability, case inputs, and facts; keep a `GuardFail` as an E.18 event with its E.18/A.21 assignment facts; and use a relation-reference episteme only for an independently defined obtaining relation occurrence. For each candidate evaluated, record the dependent selected occurrences, window, outcome, and reason in a `ContinuationJudgementResult`, then derive the current set when requested and coverage established. Carry a relation signature only when declaration-level replay needs it.
5. For each `neighboringValueUseRows[]` entry, recover the independently identified neighboring value through its exact kind and ref and one already-obtaining supporting relation. If the row makes a stronger claim, state in ordinary language what the neighboring content contributes; a bare label such as `test` or `method` is not enough. A definition, constraint, predicate, test, evidence rule, or assurance rule may supply the applicable criterion, with current facts or evidence showing that the claim obtains. A Method contributes a reusable way of doing and its applicability or bounds, and a MethodDescription may state that content; any claim that its use produces, supports, evaluates, evidences, or assures a result still needs a separate applicable rule and current basis. Require an exact claim-bearing episteme, ClaimGraph, edition, or other content identity only when that identity changes the selected stronger use. Reuse an existing exact ref when available. Cite a relevant pattern only when it locates that content. A result label, return arrow, or comparison layout is not the relation.
6. Name the ordinary stop and reconsideration conditions. For a post-qualification description or demonstration, state preserved or omitted structure and add C.33 only when carrier loss affects a declared architecture use. Choose exactly one complete locator family for a one-TFS or network demonstration, or neither for a generic slice.
7. If an A.22 discriminator, CGUS locus binding or potential-continuation row, E.18 flow binding, or direct relation is missing, do not claim E.18.3 membership.

   If only a fact or test result for the current case is missing, retain the structure and apply the candidate's condition logic. If the rule responds to a test outcome, distinguish a reported `unknown` from a gap in what you know about the test (A.20 §4.1). Establish separately what the rule allows in the absence of a report. Return `unknown` for the continuation when the gap prevents determination; retain an independently established disabled result and distinguish evaluation error. If P ∧ Q is required, P=false disables the continuation even with Q unknown. With P=true and Q still undetermined the conjunction remains unresolved. Check whether another restriction already disables the continuation. Preserve the unresolved Q in the basis in either case.

   If only a description-loss or stronger-use value is missing, narrow that use rather than demoting the structure.

#### E.18.3:4.0a - Exact relation references

When a recipient or a later use needs to recover how one selected relation occurrence participates in the selected transformation-flow structure or supports a separately current subject use, materialize one ordinary C.2.1 episteme. Its EntityOfConcern is the already-obtaining relation occurrence, its ClaimContent contains only the current reference use below, and its effective ReferenceScheme governs every designation.

*Transformation-flow relation reference* is Plain wording for this use, not a local U-kind. The episteme’s edition and currentness remain ordinary C.2.1 and G.11 concerns; they do not add an identity field or ambient context.

```text
transformationFlowRelationReferenceClaimContent:
  selectedCGUSRef
  exactRelationOccurrenceRef
  exactRelationKindRef
  predicateDefinitionRef: exact source that defines the obtaining predicate and participant meanings
  exactParticipantRefsInPredicateOrder[]
  currentFactOrEvidenceRefs[]
  relationSignatureRef?: exact declaration ref only when the replay needs it
  exactSupportingUseClaimOrRelationRef?: exact separately current claim or relation that uses this occurrence
  supportingUseKindOrPredicateRef?: exact kind or predicate for that claim or relation
  receivingUseRef?: only when it distinguishes the selected use
  networkEndpointBindingSets[]?:
    networkCrossFlowRelationRowRef: exact E.18.NET NetworkCrossFlowRelationRowRef
    endpointRows[]:
      relationParticipantPositionRef
      endpointMemberRef
      endpointLeafTFSRef
      endpointFlowPositionRef
```

The relation kind, predicate definition, ordered participants, current basis, and any network endpoint bindings carry the transformation-flow meaning; E.18.3 adds no separate structural-function classifier.

An internal relation occurrence is cited through its E.18 connection q and rho(q), retaining the direct predicate and every participant incidence inside its selected TFS. A dependency is recoverable only when the predicate truth conditions make one admitted continuation, state, or value depend on another and the participant order preserves that direction. A cross-member connection is recoverable only from an obtaining relation whose ordered endpoints bind admitted positions in different selected E.18.NET members. Use these tests to distinguish the three cases. Each occurrence retains its own relation kind and predicate.

An E.18 `GateCrossing` is a structure-local transition, not a `U.Relation` occurrence, and never enters this relation-reference field. A domain condition informally called a guard enters a relation reference only when an independently defined relation kind and an obtaining occurrence exist.

An applied constraint or condition claim is not the EntityOfConcern of this relation-reference episteme; keep it in `appliedConstraintClaimRefs[]` with its test and current facts. A `GuardFail` emitted by `USM.CompareGuard` or `USM.LaunchGuard` is an E.18 event, not a relation occurrence; recover the event and `GuardOwnerGateId` aggregation-assignment facts under E.18/A.21 instead. Use these facts with the applicable rule. The word guard alone admits neither branch.

The optional supporting-use fields appear only when an independently current claim or relation says how the cited occurrence is used. That claim or relation keeps its own kind or predicate, current basis, and receiving use when the receiving use distinguishes it. No broad evidence, assurance, architecture, narrative, publication, gate, decision, comparison, currentness, or other use label makes the stronger use obtain.

One selected relation occurrence may support several separately established uses without becoming several occurrences; cite each claim or relation that matters rather than extending a classifier.

For a selected network mapping, resolve `NetworkCrossFlowRelationRowRef` to exactly one row in its named current record edition. The row, the relation-reference episteme and the direct occurrence must agree on occurrence identity, kind, predicate-definition source, optional signature, participant order, endpoint members, positions and bindings. The endpoint set adds no relation and makes none obtain; it preserves how the already-obtaining occurrence reaches admitted transformation positions.

A pattern identifier or reference is not a `U.MethodDescription`. A relation signature is carried only when that declaration exists and the replay needs it; citation does not make every use signature-dependent.

#### E.18.3:4.1 - Connections to independently identified neighboring values

E.18.3 defines no universal neighboring-value relation. A neighboring Method, plan, Work, evidence, assurance, gate, decision, architecture, narrative, publication, evaluation, or currentness value must be independently identified. A claim about its kind, current status, or use obtains only when current facts or evidence satisfy the criterion supplied by the applicable definition, constraint, predicate, test, evidence rule, or assurance rule.

A Method contributes its reusable way of doing and applicability or bounds; a MethodDescription may state that content, but any truth, result, evidence, assurance, or Work claim about using it still needs its separate applicable rule and current basis.

A positive connection exists only through an already-obtaining relation. A stronger neighboring claim states its concrete contribution in ordinary content-bearing language; an exact content identity is added only when that identity changes the selected use.

Use this display row when a reader must recover the connection:

```text
neighboringValueUseRow:
  admittedCGUSLocusBindingRef: CGUSLocusBinding already mapped by this E.18.3-qualified structure
  neighboringValueKindRef
  neighboringValueRef
  connectionQuestion: exact stated question
  exactSupportingRelationOccurrenceRef
  supportingRelationReferenceEpistemeRef?: ordinary C.2.1 episteme from 4.0a
  connectionRationaleClaimRef
  exactStrongerUseClaimOrRelationRef?: only when a separately governed stronger use is current
  concreteContribution?: ordinary content-bearing statement of what the neighboring content contributes; never a bare category label
  relevantPatternRef?: only when it locates that content
```

`connectionQuestion` is one free-text question, not a code, kind, relation, or closed question-type set. For example, a question may concern basis dependency, a result, a governing constraint, or a comparison.

A basis-dependency question creates no obligation. A result question is positive only after the exact result entity or relation and what it is a result of or for are recovered. A governing-constraint question needs the exact current constraint claim or occurrence. A comparison question needs its comparator, participants, scope and exact comparison definition or test; juxtaposition supplies none.

A positive answer connecting the neighboring values requires an obtaining supporting relation. Direction, participant order, applicability, occurrence identity, dependence and currentness come from its predicate definition, exact declaration when replay needs it, and current facts, not from the question wording.

When a stronger neighboring use is current, `exactStrongerUseClaimOrRelationRef` points to the independently governed claim or relation that establishes it; no broad use category substitutes for that ref. `concreteContribution` then says what the neighboring content does—for example, defines a term, constrains a claim, supplies a predicate or test, describes a Method's way of doing, or supplies an evidence or assurance rule.

These are examples of actions, not field values; `definition`, `test`, or `method` alone cannot fill the field. `relevantPatternRef` is only a locator. An exact claim-bearing episteme, ClaimGraph, edition, or other content ref is required only when that identity changes the selected stronger use. None of these fields creates a relation.

An ordinary stop uses `stopCondition`; reconsideration uses `reconsiderationConditions[]` to name the condition claim, affected structure and next question, with `relevantPatternRef` only when cited content supplies a needed contribution. Neither creates a receiver or connection relation.

If the supporting relation is missing, keep the neighboring values separate and record the attempted question. Use the A.6.RCD `missing-governor` result only when no applicable rule can state or test the claim for the stated participants and question; otherwise distinguish missing facts or bindings (`missing-information`) from a positive test that fails on a sufficient case basis (`factually unsupported`).

A failed positive test alone does not establish the negative. A recommendation, intended realization, rationale, common EntityOfConcern or adjacent box cannot supply the missing supporting relation.

#### E.18.3:4.2 - Ordinary provisional explanation and admitted slice

Before the selected A.22 structure passes admission and the E.18.3 membership condition, a path fragment, flow card, worked example, or first-use account may remain an ordinary provisional explanation. It can name the concrete subject, recognizable places or states, proposed relations, possible continuations, and the missing fact or constraint without asserting a structure, position, or relation occurrence.

When replay, comparison, publication, or another current use needs that narrower account to persist as a claim, constitute one ordinary C.2.1 provisional episteme. Its EntityOfConcern is the independently identified subject designated by its claims; this may be the transformation subject, current question, proposed continuation set, or an A.22 structure whose CGUS or E.18.3 membership remains unresolved.

The provisional episteme’s ClaimContent may name the visible candidate places, proposed relations, presentation form, unresolved coordinates, and the exact condition that would resolve each one. Use the explanation or episteme to guide discovery; any claim that the proposed structure, position, or relation occurrence exists still needs its own identity basis and applicable test.

After qualification, a separate ordinary C.2.1 demonstrative-slice episteme may teach one enabled traversal. Its EntityOfConcern is the same selected CGUS recognized by E.18.3. Its ClaimContent cites established `CGUSLocusBinding` values, the relevant current continuation judgements, relation-reference epistemes or obtaining occurrence refs, any omissions that matter to this carrier (under C.33 for a declared architecture use), alternatives, presentation claims, admissible and forbidden uses, and the return condition. The slice creates none of those values.

For two actual Work occurrences identified under A.15.1, establish the order of the events in question (B.1.4, C.27.TA). On a reliable common clock, completion of A at 09:10 and start of B at 09:15 establish that A finished before B began. Relative order can also follow from an enforced start condition. If this B actually started through an interlock that could release it only after this A completed, the dependency establishes their order even without timestamps. The elapsed time remains open. A planned interlock, an unused permission or the arrival order of reports alone leaves that finish-to-start claim open. A.15.2 supplies the test for planned order. Use A.3.1 and A.3.2 when the claim concerns the reusable Method or its description. A demonstrated sequence can finish its explanatory use at the enabled path.

Do not infer that a demonstrated path is the whole topology. When the selected structure branches, joins, cycles, keeps alternatives live or is partially ordered, record what the slice omits or compresses before relying on it for comparison, architecture, evidence or planning.

A pre-qualification card can still help discover candidate CGUS loci and proposed E.18 positions. Name the subject-domain object or question, the proposed flow position and binding, and the missing A.22, CGUS, or E.18.3 membership value. Once those values are established, qualify the structure first and constitute a separate slice only if that presentation must persist. If a current fact is missing, report the candidate as unknown only when its condition cannot otherwise be decided. Missing description-loss material narrows only the description.

#### E.18.3:4.2a - Admit network-aware demonstration mappings

A demonstrative slice can carry a network mapping only after its network and E.18.3 structure qualify. First select and verify one E.18.NET-conforming network. Then recover the one selected A.22.CGUS, its E.18.3 transformation-position mapping rows, and every required relation-reference episteme. Only then may the E.18.3 slice add its network demonstration mapping rows; those rows supply no missing member, position, relation, constraint, or admission.

For each `selectedNetworkPositionMappingRows[]` entry, resolve the finite member path to its leaf TFS. A `FlowPositionRef` names that TFS; an `ExposedFlowPositionRef` also repeats this network and the complete path. `includedLocusBindingRef` must be the same `CGUSLocusBinding` already present in the E.18.3 mapping and the slice's `includedLocusBindingRefs[]`. The network ref maps that binding to a flow position; it creates no copied position or constituent binding.

For each `selectedCrossFlowRelationReferenceRows[]` entry, require its `NetworkCrossFlowRelationRowRef` to name a current record edition whose EntityOfConcern is this slice’s selected network, then resolve exactly one row by occurrence and complete ordered endpoint-binding identity. Pair that row with one relation-reference episteme already cited by this E.18.3-qualified structure and with its matching `networkEndpointBindingSets[]` entry.

Verify occurrence, kind, predicate-definition source, optional signature, participant order, endpoint members, flow positions and bindings by value.

If the record describes another network, zero or several rows resolve, any field differs, or the relation reference is not already current, omit the mapping and name the missing or ambiguous network, row, position, occurrence, predicate definition or binding.

The complete top-level one-TFS locator is absent from a network slice. `FlowValuation`, `PathSliceId` and `DesignRunTag` remain member- or leaf-local; Work, actual transformations, boundaries and currentness also remain with their exact member and applicable definitions or tests. Member paths are finite and membership is acyclic, while exact cross-flow feedback occurrences may cycle when their predicates and constraints admit them.

Every selected cross-flow relation remains the occurrence whose predicate-definition source fixes its kind and participant meanings and whose applicability conditions and current facts show that it obtains. Do not substitute universal `creates`, `produces`, `uses`, `input`, `output`, `result`, `handoff` or `transfer` edges. One C.32.CONWAY result may contribute one exact architecture-influence and transformed-architecture correspondence row after its direct occurrence and endpoint bindings are recovered; it never constitutes the network.

A source phrase or graph enters only through an exact source-to-use claim or relation. A separately identified `BoundedModelUseStructure` participates only when the current assertion or use selects it and its organization changes interpretation of that claim; shared wording, adjacency, or a crossing display is evidence of neither model-use qualification nor crossing.

**Positive case.** In the build-the-builder example in E.18.NET:5.2, follow four direct membership links from `DeliveryOperationNetwork` through `ReleaseAssuranceNetwork`, `ApplicationCompilerUseNetwork` and `CompilerRealizationNetwork` to `BootstrapCompilerBuildTFS`. Use the exposed `ExecutableCompilerResult` to locate a position in the leaf. Map it to the corresponding CGUS locus binding. Keep any slice and tag there. For an outer crossing use the row for `ReleasedApplicationUsedByDeployment-1` in `DeliveryOperationNetwork` and its matching relation reference. To check the compiler’s use in the application build, follow the record of `ApplicationCompilerUseNetwork` to `BootstrapCompilerUsedByApplicationBuild-1` and verify its endpoints. That crossing is internal to one member of the outer network. To map it in a demonstration, apply this section to a slice qualified for `ApplicationCompilerUseNetwork` itself. Neither claim follows from locating the compiler.

**Near miss.** A graph supplies raw positions or an edge label, mixes locator families, duplicates bindings, assigns one tag to the network, or cites a row without endpoint bindings; keep that demonstration provisional or return the missing member, relation, position, or binding.

#### E.18.3:4.3 - Boundary

E.18.3 recognizes one selected A.22.CGUS `U.Structure`; it is not a second transformation ontology or reciprocal narrower structure. That selected CGUS uses one independently identified E.18 substrate branch and its positions, bindings, and already-obtaining occurrences; the substrate is not the selected CGUS.

The selected structure is not a workflow, Method, MethodDescription, WorkPlan, performed Work, actual Transformation, mathematical graph, publication, evidence relation, gate decision, architecture decision, or architecture description. It organizes independently identified constituents, already-obtaining relations, and constraints for one transformation-flow unfolding use.

A graph, record, table, or demonstration may carry claims relevant to A.22 identity or E.18.3 qualification. Its form alone supplies neither those grounds nor MethodDescription or Work admission. A.3.2, A.15.1, A.3.4 and A.15.PROD supply the applicable membership or occurrence tests; every relation claim still needs its predicate definition, applicability conditions and current facts.

When a continuation is intended to perform work, apply A.22.CGUS:4.1.1 to its constituent and encompassing conditions, including shared capability and capacity in the required window. B.1.5 and B.1.5.CM identify which Methods the whole construction requires or admits as alternatives. B.1.5.EW asks which actual constituent actions enact the encompassing Work. Nested flow positions and temporal arcs can describe either case once its subject relations are established.

Local completion supports the whole result only under the required coordination and result-use conditions. A description that omits those conditions answers a narrower question than whether the whole can be performed.

#### E.18.3:4.4 - Replay and change localization

Replay A.22 identity, CGUS membership, and E.18.3 membership separately. The first uses the four A.22 discriminators; the second uses local locus bindings and potential continuation topology; the third maps those bindings to one E.18 substrate case and its positions, bindings, and obtaining occurrences.

Replay the current set from each candidate's basis rows, retaining the values required by each applicable condition-evaluation or obtaining-relation branch in `A.22.CGUS:4.2`, the relevant case inputs and facts or evidence, dependent occurrences, window, continuation result, and reason. Description loss and every stronger neighboring claim remain separate uses.

Localize changes by the value they affect. A changed A.22 discriminator can reidentify the structure. A changed CGUS locus binding or potential row reopens CGUS membership. A changed E.18 substrate, flow position, binding, or selected occurrence reopens E.18.3 membership.

A changed test, fact, evidence item, guard event, assignment fact, or window reopens dependent continuation judgements, any affected set and its uses, including what a reader is shown. Revisit membership when one of its bases changes.

A changed carrier omission reopens the affected description and, for a declared architecture use, its C.33 episteme; a changed neighboring use reopens its own claim.

A changed demonstration, valuation, path slice, local tag, continuation outcome, or enabled-set cardinality does not by itself create another structure. Reidentify the selected `U.Structure` only when one of its four A.22 discriminators changes.

