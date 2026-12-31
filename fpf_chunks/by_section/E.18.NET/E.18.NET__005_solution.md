---
chunk_kind: "child"
pattern_id: "E.18.NET"
pattern_title: "Network of Transformation-Flow Structures"
section_id: "E.18.NET:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.18.NET/E.18.NET__005_solution.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "E.18.NET — Network of Transformation-Flow Structures"
  - "E.18.NET:4 — Solution"
line_start: 139507
line_end: 139704
dependencies:
  - "A.1.STM"
  - "A.12"
  - "A.15"
  - "A.15.6"
  - "A.22"
  - "A.22.CGUS"
  - "A.3.4"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "C.2.1"
  - "C.29"
  - "C.30.TFS-REL"
  - "C.32.CONWAY"
  - "E.11"
  - "E.11.PUA"
  - "E.17"
  - "E.18"
  - "E.18.2"
  - "E.18.3"
  - "F.18"
keywords:
---

### E.18.NET:4 - Solution

#### E.18.NET:4.1 - Select a dependent non-agentive structure

`TransformationFlowStructureNetwork@Context` is a dependent, non-agentive specialization of `U.Structure` defined by E.18.NET and selected through the A.22 identity law. It is not a root U-kind, acting system, holon, workflow, graph, record, publication, `FlowValuation`, WorkPlan, or performed Work.

The `@Context` suffix qualifies retrieval and use; it adds no identity discriminator.

For `N : TransformationFlowStructureNetwork`, recover its four identity discriminators:

```text
StructureIdentity(N) = <
  directMemberRefs[],
  selectedCrossFlowRelationOccurrenceRefs[],
  selectedNetworkConstraintRefs[],
  networkUseFrame
>
```

As in the first-use result, the four fields identify the direct members, selected obtaining cross-flow occurrence refs, applied network constraints and one concrete use frame.

`returnCondition` is not a fifth identity discriminator; it records when the current use must return and reselect. `stopOrReturnCondition` states the boundary of the action or use within `networkUseFrame`; `returnCondition` names a change that reopens selection.

`forbiddenOverread?`, also called `groundedForbiddenOverread?`, records an optional explanatory guard (F.19 §4.4). Identify what in the account or practice could suggest the competing reading to someone with the assumed preparation. Trace how that reading changes the inference or action before adding the warning. It remains outside `networkUseFrame` and structure identity. A change to that explanation alone leaves the network unchanged; if its content changes an applied constraint or a use-frame value, compare that existing discriminator.

The direct-member set contains at least two members. Each member is one independently identified `TransformationFlowStructure` or one independently identified E.18.NET-conforming `TransformationFlowStructureNetwork`. At least one selected relation occurrence must span different direct members through their admitted positions, including any nested exposures. A connection internal to one member cannot establish one at its parent.

The use frame states the concrete question or action, how this selection will be used, and its stop or return condition. “Current use”, “appropriate network”, and the title of a diagram are not use frames.

The direct-member discriminator identifies the selected members; record rows cite those independently identified values. If a later use needs a separately re-identifiable world-side membership occurrence, apply the direct relation pattern that defines its participants, predicate, applicability, and identity rule. When no such rule is available, reopen the relation question under A.6.RCD.

#### E.18.NET:4.2 - Reidentification and change locality

Replacing a direct member, selected relation occurrence, applied endpoint or exposure constraint, acyclicity constraint, or named selection-use frame identifies another selected network. Reidentifying a nested member reopens every parent network that selects that member.

Changing only a name, reference designator, record edition, graph layout, mathematical description, publication, selecting system, selection Work, evidence item, `FlowValuation`, `PathSliceId`, or local `DesignRunTag` leaves the network unchanged when the four A.22 discriminators still resolve to the same values.

#### E.18.NET:4.3 - Recurse through finite member paths

The selected direct-member nesting is acyclic. No direct or transitive member path from a network resolves back to that network, and every member path used by a reference is finite. The same network kind supports build-the-builder and supply-network recursion at any finite nesting depth.

An analyst can group selected flows into functional layers of a model to show how they contribute to the result under study. A production design can also allocate transformations to functional layers. To establish such an organization in operation, identify the participants performing those transformations and the results, handovers or uses on which the grouping depends. In a build-the-builder case, one flow produces a system that performs work in another flow; recover the production, use and participation relations that connect them.

For a proposed layering, trace what each receiving operation would take from another group, if anything. For work already done, establish what it actually took. Distinguish material to be transformed from a tool to be used. State which connections and directions the grouping preserves. Retain transfers in both directions wherever a single ordering would lose a return that the decision needs. A roastery can group grinding and packing by function whether a line packs whole beans directly or packs grounds from the grinder. Only the latter route requires the grinder’s output for that batch.

Nesting one selected network inside another records member grouping for the current question. The depth of that nesting does not determine the functional layers or a modular hierarchy. Use C.30.STRAT:4.2 to keep functional layers distinct from levels in a module and interface structure.

Cycles among selected cross-flow relation occurrences are compatible with acyclic member nesting when their predicates and constraints permit those connections. To claim operating feedback, recover how the returned observation was used to choose or maintain a subsequent action (C.43).

`E.18` defines the complete `FlowPositionRef` identity. Import that tuple unchanged; E.18.NET defines only the `ExposedFlowPositionRef` extension needed for a boundary position reached through one finite member path:

```text
FlowPositionRef := <
  transformationFlowStructureRef,
  localFlowPositionId
>

ExposedFlowPositionRef := <
  networkStructureRef,
  memberPath[],
  leafFlowPositionRef
>
```

Every hop in `memberPath[]` resolves through the preceding network's direct members. Its final member is the TFS named by `leafFlowPositionRef`. When the path crosses a nested network, the leaf position must be one of the boundary positions that nested network exposes for the current use by the containing network. Two different paths to the same leaf TFS position are two different exposures. That difference alone establishes no cross-member relation.

The parent network may compose the finite path and use the exposed boundary. It must preserve the nested member’s internal structure without copying or flattening it. A separate mathematical description may flatten the nesting for a declared use when it identifies which connections still resolve and which membership paths or boundary conditions the reader can no longer recover (§4.7). `FlowValuation`, `PathSliceId`, actual fillings, and `DesignRunTag` qualify use of a position; they are not part of `FlowPositionRef` or `ExposedFlowPositionRef` identity.

#### E.18.NET:4.4 - Keep valuation and design/run state leaf-local

Each `positionBindingRef` cites the relevant E.18 participant-position/use binding or a declaration-local binding whose pattern defines the needed participant meanings, value kind, and reference mode. A network introduces no universal cross-flow value kind.

Recover each leaf TFS under E.18:5.1, including its A.22 identity, beta resolution and the complete participants of its selected relations. Its valuations use E.18:5.2’s declared connection/cut domain and regime.

`DesignRunTag` belongs to one position binding inside one leaf TFS. A network has no `FlowValuation` for the network as a whole, global design/run ladder, or automatic crossing that changes the carried entity's kind.

If the same episteme fills local positions in different members—for example one position concerned with design work and another with production, verification, or later operation—record each leaf-local binding and the exact relation that obtains between them. Those ordinary member descriptions create no fixed TFS taxonomy or lifecycle phase.

When a changed basis is used across members, follow E.18:5.13 through the exact cross-member occurrences and every dependent branch and join. Cover the required leaf-local PathSlices; independent uses and each member’s local state remain separate.

#### E.18.NET:4.5 - Preserve the direct cross-flow relations

For every relation used by the network, recover the following values.

- the obtaining occurrence;
- its admitted relation kind;
- the pattern that defines or tests its predicate, applicability, and occurrence-identity rule;
- the complete participant meanings and order;
- the endpoint member and position binding for every participant; and
- direction only when the direct relation has direction.

An n-ary relation remains n-ary. Do not decompose it into invented binary arrows. A row, edge label, shared entity, temporal adjacency, operation result, plan row, or graph connection never makes the relation obtain.

E.18 resolves each internal connection(q) to its selected relation occurrence r. That position is local to one selected TFS; it supplies no universal cross-member predicate.

For any production, use, participation, evaluation, correspondence, feedback, dependency, supply, or other cross-flow relation, the relation kind must already be admitted. Use its applicable relation pattern to recover the participant meanings, predicate, applicability, and occurrence-identity rule; current case facts or constituting history must satisfy the positive predicate.

The occurrence obtains when those conditions hold. For network selection, identify an occurrence that already obtains. Use A.6.REL only when a named use must distinguish that occurrence from another.

For ordinary network selection, the PatternID and exact relation occurrence are enough; add `relationFunctionClaimRef` to the defining or constraining `ClaimGraph` only when comparison, migration, or reliance depends on that exact rule identity. The network selects only the ref to the occurrence that already obtains.

If no admitted relation kind and applicable predicate cover the intended participants and use, carry `missing-governor` from the pattern governing the relation claim. If required case facts are unavailable, carry its `missing-information` result; if the available basis is sufficient to apply the positive test but that test fails, carry `factually unsupported`.

Neither missing information nor a failed positive test suffices to establish a negative. Carry an inapplicable or negative result only when the governing pattern defines that outcome and its current basis establishes it. Only a positive obtaining occurrence may fill `selectedCrossFlowRelationOccurrenceRefs[]`.

After a positive occurrence is established, test the E.18.NET endpoint and position bindings separately. A missing binding blocks network selection but does not change the relation result. Missing members, applied constraints, and use-frame values are likewise separate network-selection blockers.

A row, graph edge, or episteme neither admits a relation kind nor creates an occurrence. In none of these branches substitute `creates`, `produces`, `uses`, `input`, `output`, `result`, `handoff`, or `transfer` as a generic edge.

#### E.18.NET:4.6 - Record the network without replacing it

If the selected answer must remain available, use an accessible C.2.1 description that preserves the needed network, content and return conditions. Produce a separate record when the existing description is insufficient for that use or a new one is commissioned. Its effective scheme has the C.2.1:4.1.2 range `EpistemeInterpretationScheme`; recover the rules that interpret the record's network, member, relation and endpoint-binding designations and its claims:

```text
TransformationFlowStructureNetworkRecord@Context <: U.Episteme:
  entityOfConcernRef: one exact TransformationFlowStructureNetwork ref
  entityOfConcernKindRef: TransformationFlowStructureNetwork
  claimScope?: U.ClaimScope
  effectiveReferenceScheme: EpistemeInterpretationScheme
  directMemberRows[]:
    memberRef: TransformationFlowStructureRef | TransformationFlowStructureNetworkRef
  exposedFlowPositionRows[]:
    exposedFlowPositionRef: ExposedFlowPositionRef
    memberPath[]
    leafTransformationFlowStructureRef
    leafFlowPositionRef
  crossFlowRelationRows[]:
    exactRelationOccurrenceRef: U.RelationRef
    exactRelationKindRef: U.KindRef
    subjectPatternLocator: U.EntityRef, locating the pattern that defines or tests this relation
    relationFunctionClaimRef?: U.EntityRef, referencing the exact defining or constraining ClaimGraph when the recorded use depends on that rule identity
    endpointRows[]:
      relationParticipantPositionRef
      memberRef
      flowPositionRef: FlowPositionRef | ExposedFlowPositionRef
      positionBindingRef
  architectureCorrespondenceRowRefs[]?: C.32.CONWAY episteme refs
  selectedNetworkConstraintRefs[]
  networkUseFrame
  preservedNetworkStructure
  lostOrHiddenNetworkStructure
  returnCondition
```

The C.2.1 record describes the selected network. The network and record have different identities. The record’s member and relation rows cite objects that already exist and occurrences that already obtain. For `preservedNetworkStructure` trace a connection the recipient needs through those rows. For `lostOrHiddenNetworkStructure` compare that reading with the selected network. Show where the recipient would have to return to the member’s account, for example to tell which build supplied a released file.

An architecture-correspondence row is a qualified reading only. It contributes no member or selected cross-flow relation unless a separately grounded relation occurrence and endpoint bindings also satisfy the network identity.

E.18.NET defines this composite locator for one nested cross-flow row:

```text
NetworkCrossFlowRelationRowRef := <
  transformationFlowStructureNetworkRecordRef: U.EpistemeRef, referencing one exact current TransformationFlowStructureNetworkRecord@Context edition,
  exactRelationOccurrenceRef: U.RelationRef,
  orderedEndpointBindingIdentity[]: <
    relationParticipantPositionRef,
    memberRef,
    flowPositionRef: FlowPositionRef | ExposedFlowPositionRef,
    positionBindingRef
  >
>
```

Resolve the record ref first, then match `crossFlowRelationRows[]` by the occurrence ref and the complete ordered endpoint-binding identity. Exactly one row must match. Zero matches or several matches leave the locator unresolved and stop that consumer; never fall back to the containing record, the occurrence alone, or a prose pointer.

`NetworkCrossFlowRelationRowRef` is a reference shape, not a U-kind, episteme, or relation occurrence. Its `U.EpistemeRef` targets the containing record, never the nested row.

#### E.18.NET:4.7 - Keep descriptions, demonstrations, architecture, and Work outside identity

**Which systems do the work, and how do they do it?** For a handover, evaluation or shared constraint, establish its own participants and test (§4.5). For production and use across flows, locate the result that connects them. Identify the work that produced it and the work in which it was used. At each end, recover the performer and the method it applied (A.3, A.15). The same connection can matter in two different accounts.

* **A view of the performers** shows which system made or changed what, and which system used it. When one system builds another, trace the built system from the work that produced it to its part in the next transformation. Trace any inputs and actions of the built system. Check separately whether another performer used the system, its action or its result. An operator can use a fixed support without that support performing a job. For an automated check, compare the recorded run with what reached the reviewer and with the grounds for the reviewer’s decision. Both contributions are possible (A.15 §4). For example, a system that carries out a test may also serve the reviewer who uses the warning to stop a release.
* **A view of the methods** shows how the result obtained by one method contributes to work by another. Identify the operation in which the next performer uses a value, works with a tool or learns how to proceed from a description. Where one method was used to devise another, name the method used and the one devised. To claim that one is a constituent of the other, identify the operation it supplies within that method (B.1.5).

Try replacing the performer while keeping the method, then changing the method while keeping the performer. Can you identify which work supplied the result and what the recipient did with it from the view alone? Return to the work and its participants for any missing link. Several systems can use one method, and one system can use several. A method description can reach a team that never uses the method. To change views, keep the producing occurrence fixed while going from its performer to its method. Do the same at the receiving end. The two occurrences can be years apart. Follow the particular result from one to its use in the other. If the question is who chose the method, identify who still had alternatives, then trace the actual selection to the method used. If more than one participant could have made the choice and the evidence does not settle who did, leave that attribution open. The choice can precede construction of the system that carries it out.

**Can you put the two accounts back together?** Try changing which work used which method, or which output reached which user, while keeping both accounts true (C.39:4.3.5). Would you still reach the same conclusion about the work? If the answer changes, find evidence that distinguishes the possible connections. You may need to identify the particular output used, even when you already know who made it and by which method.

**Which part of the network?** In ordinary discussion name the flows and the relation of interest. For a position within a flow or a portion of that flow, use `FlowPositionRef` or `SubflowRef`, respectively (E.18:5.2b). For a connection across flows, name the occurrence with all its participants and the positions they occupy (§4.5). Call a group of flows a *member network* when it has been identified as a network in its own right and selected as a member (§4.3). To locate a position exposed through nested members, follow the finite `memberPath[]` in its `ExposedFlowPositionRef` to the flow and its local position. A path in a drawing can help you find any of these. State what the path represents before drawing a conclusion about the work.

For the same use, these can be two views of one network (§4.2). If you say “network of performers” or “network of methods”, say what connects them. A network of performers who can replace one another and a network of methods taught together would express different relations. If you now want to know which systems can substitute for one another, or which methods can be combined in a proposed design, establish the relevant relations for that question. Apply §4.1 again when the selection changes.

Use E.18.2 for a graph, hypergraph, network expression, wiring diagram, category-theory object, tuple, fold, or other mathematical description of the selected network. State what that description preserves and loses. Use E.17 when publishing a rendered graph or another face. Use C.29 when the adequacy of the mathematical lens for its declared use is at issue.

Use A.22.CGUS and E.18.3 for an admitted network-aware `DemonstrativeUnfoldingSlice@Context`. Its finite paths must map to already admitted included positions, its cross-flow relations must cite admitted relation-reference epistemes identifying those occurrences, and its tags remain in leaf-local bindings. The slice demonstrates one traversal; it is neither the network nor an actual trajectory, WorkPlan, or Work occurrence.

Use C.30.TFS-REL when architecture uses the independently selected network. Distinguish one named containing holon with an obtaining architecture relation whose selected structure is that network, a bounded C.30 claim about one named holon, and an explicit inter-holon use with its participating architecture claims.

For the single-holon claim, retain its negative, unresolved or candidate/expected disposition, supporting or missing basis, and return before stronger reliance; the architecture claim does not relax network selection.

Use C.32.CONWAY only for its one-pair architecture-influence reading; the pair does not become the network.

Only admitted Systems perform Work. Selecting a network, writing its record, or drawing its graph may be Work when A.15.1 independently admits the occurrence after each precise performer has an A.13 core; none is performance by the network, and no Work claim is needed merely to select or discuss the network.

When selection Work is material, cite those already established A.13 and A.15.1 results. Cite F.6 only when the current network account also needs precise assignment-bound attribution, and leave its proof with F.6.

Keep the Method, performer, dated Work, result episteme, selection or decision relation, and any C.11 choice result separate. A result episteme is not a decision or accountability relation by form; state accountability, duty, responsibility, or authority only through the direct relation that obtains.

