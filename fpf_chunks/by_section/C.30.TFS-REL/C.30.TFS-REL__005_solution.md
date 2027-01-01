---
chunk_kind: "child"
pattern_id: "C.30.TFS-REL"
pattern_title: "Use Transformation-Flow Structures and Networks in Architecture"
section_id: "C.30.TFS-REL:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.TFS-REL/C.30.TFS-REL__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.30.TFS-REL — Use Transformation-Flow Structures and Networks in Architecture"
  - "C.30.TFS-REL:4 — Solution"
line_start: 86282
line_end: 86535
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

### C.30.TFS-REL:4 - Solution

C.30.TFS-REL is the C.30 entry record to E.18 and E.18.NET when an actual architecture relation, bounded architecture claim, selected architecture-relevant structure, architecture structural view, or conditional architecture description uses one selected `TransformationFlowStructure`, one selected `TransformationFlowStructureNetwork`, or a current path, crossing, or flow valuation.

**Which part of a flow matters to this design?** Start where the intended effect would become apparent. Work back from what each participant does there to what must be available at that point. Try delaying one contribution or leaving it out. Follow what else could compensate for it. Where several contributions are needed together, identify who can supply each and when, and check that they can do so together. For a transfer, trace the production, passage and use of the result. Which alternative sources and paths remain available under the proposed change? Follow the surviving connections forward to check the combined effect. A feasible path can establish possibility. For a guarantee, check all choices and failures the design must tolerate. At each decision, consider together the cases the performer cannot yet tell apart. Try one move for all of them and trace the remaining work in each. At the next choice, group cases again by what the next performer can know in time. Include the possibility of no reply where the delivery terms allow it. Show that the resulting procedure achieves the promised result in time.

**Could the result have arrived another way?** To [identify an actual transfer](https://fpf.tools/E.18.NET:4.7), start with what reached the recipient. Look separately for what they used. Trace the particular copy, batch or decision through the work that produced it and the inputs to that work. If several sources could have supplied the same result, look for evidence of which source the recipient or a preceding supplier drew on. The result alone can leave that open. Contact with another source can occur without any use of its answer. Does delivery require a fresh contribution from that source? Allow earlier results that remain usable and see whether delivery can proceed without a new contribution. Does it depend on that source at all? Exclude its earlier contributions and anything that relies on them as well. In each test keep the independent conditions fixed and follow what else changes as a result. Look beyond the diagram. For each missing input, work back through the available records and procedures to what the recipient could retrieve, derive or request in time. Work forward from those starting points to see whether the route supplies that input by the deadline. Check the sources, permissions and dependencies of each proposed route, including independent ways to produce the result. Test the required inputs together. Ask the recipient about a missing fact if they can supply it and the answer still matters. One feasible completion without the contribution shows that delivery is possible without it. Could the design still guarantee delivery? Repeat the preceding test for a procedure without that contribution, including any checks available before each choice. An alternative that depends on guessing where to look can preserve the possibility while losing the guarantee. To establish necessity for either purpose, establish that the original design can achieve it and show why all the alternatives without that contribution fail for the same purpose. For a claim about every completed use, look for a completed use in scope that lacks the claimed contact or reliance. If relying on a trace identifier, establish what it distinguishes and where it is taken from (§4.5).

C.30.TFS-REL supplies only the architecture-to-transformation-flow use boundary. The field set in section 1 names the contributions that a use may need. An existing account can carry these contributions if it is sufficient and qualified and has accessible exact returns. No separate form or entries for unused optional fields are required, and no populated field makes a direct relation obtain.

```text
ArchitectureTransformationFlowStructureRelation minimum:
  architectureLocusRef: one principal architecture subject for this use, an actual ArchitectureRelation,
    selected architecture U.Structure, description/view episteme,
    or bounded ArchitectureClaim used by this question
  flowLocusRef: one principal flow subject for this use, an E.18 TFS, E.18.NET network,
    unfolding, member-local path/slice/crossing, or valuation
  requiredOrDesiredEffectClaimRefs?: claim content only
  actualTransformations?: only with complete A.3.4 basis
  networkArchitectureUseBranch?: one complete branch from section 4.4a
  admissibleUse:
  stopOrReturnCondition:
  nonAdmissibleUse?:
```

Name both subjects by value. Keep all supporting references for the pairing, including the relations and participants of an inter-holon use. Make a separate pairing for another question that needs a different branch. Network branch fields obey `C.30.TFS-REL:4.4a`; other optional trace fields follow the ordinary minimum in section 1. The explanatory `nonAdmissibleUse` guard follows the ordinary minimum in section 1 and needs no absence entry unless a concrete receiving use requires that distinction.

#### C.30.TFS-REL:4.1 - Use trigger

Use this pattern only when an `ArchitectureRelation` occurrence, bounded architecture claim, selected architecture-relevant structure, architecture structural view, functional-structure view, transformation-flow-structure claim, or conditional `ArchitectureDescription` use depends on one or more of the following:

- `TransformationFlowStructureRef`;
- `TransformationFlowStructureNetworkRef`, when architecture use selects an E.18.NET-conforming network;
- `PathId` or `PathSliceId`;
- `CrossingBundleRef`;
- a flow valuation on the E.18:5.2 connection/cut domain, with its channels and regime and its resolution to the same selected structure;
- edition, plane, or context pin;
- no-hidden-scalarization or set-return discipline;
- a correspondence claim or independently governed relation between functional structure and transformation-flow structure;
- a generated or extracted relation graph used as candidate input for the architecture-to-transformation-flow use.

For a dated Work claim, recover its A.13 basis and independent A.15.1 admission; use F.6 only for precise assignment-bound attribution. Ordinary practitioner action wording needs no invented occurrence or assignment. If it says that a referent changed, use A.3.4 before citing a `U.Transformation`. If it only says that one selected TFS exists, use E.18; if it only says that one independently identified E.18.NET-conforming TFS network is selected, use E.18.NET. If the sentence uses a graph-shaped expression as mathematical description, use E.18.2. If it relies on a mathematical lens, use C.29.

Use `transformationFlowUnfoldingStructureRef?` only when the architecture use depends on one A.22-selected CGUS qualified under `E.18.3`. The ref names that selected CGUS; its E.18.3 account separately names one independently identified E.18 substrate branch and the positions, bindings, and already-obtaining occurrences the CGUS uses.

Architecture, decision, work, feedback, narrative, or refresh values connect only through already-obtaining supporting relations, with predicate-definition content and current facts when the claim needs them; the pattern reference adds no connection relation.

Generic architecture use of a constraint-governed unfolding structure belongs in `C.32.P2S` or the direct C.30 architecture governing pattern; this pattern keeps only the architecture-to-transformation-flow trace.

#### C.30.TFS-REL:4.2 - Relation to functional structure

A `FunctionalStructureView` under C.30.ASV may cite `ArchitectureTransformationFlowStructureRelation` when a transformation-flow use is current. That record does not make the selected E.18 structure a functional element or actual transformation, and does not make a functional-element claim identical with the system, module, method, bearer, or flow. It states a bounded claim or trace that functional-view content corresponds to, or is declared relative to, one E.18 selected structure, member-local path, crossing, or valuation. Positive co-reference states that the functional-structure and flow-structure designations refer to the same selected `U.Structure`.

`actualTransformations`, `transformerSideSystems`, and the single `transformerSideSystem` in the note below use the direct-value designation and external-address resolution rules in C.30.ASV:4.6.

Keep the same three branches used by C.30.ASV:

- `functionalBehaviorClaimRefs` and `requiredOrDesiredEffectClaimRefs` remain C.2.1 claim content about the proposed effect, binding limit, architecture, capability, method, functional view or other subject. Identify the source of any binding limit and use the pattern that governs the claim;
- `actualTransformations` cite only independently identified A.3.4 occurrences with changed referent, boundary or extent, boundary conditions, before/during/after facts, and continuity or reidentification basis;
- `selectedTransformationFlowStructureRefs` cite E.18 structures, which may organize several independently identified transformations and transfers but are not themselves required effects or actual transformations.

A `FunctionalElementClaim` is a bounded C.2.1 claim about one selected functional structure. Its bearer or candidate-bearer locus, capability, port, allocation, transformation, and correspondence refs retain their direct owners. A graph-shaped expression, path, valuation, required-effect statement, or flow packet is therefore not the functional element by default.

Group functions by what each transforms. Follow material, signals and descriptions separately. Establish what each recipient receives, how they interpret or transform it and which operation uses it. For a measurement, establish how the reading relates to the quantity of interest (C.16). For control, find the rule that uses the signal and trace the command to its effect (C.43). Where order matters, recover when each operation can use what arrives (§5).

**Can an operation move across a junction?** Write out what each branch sends and what the recipient needs. To combine first, hold the combined input and everything else the recipient can use fixed. Could the required answer change as the individual contributions vary? If so, try carrying the missing distinction or doing more work on the branches. Otherwise show how to obtain the answer in time.

To move work in the other direction, ask what each branch could produce from its own input. A common linear map applied to a sum gives the sum of its separate applications in exact arithmetic. What if we do not know the local operations yet?

Suppose two branches must return real numbers or vectors of one fixed size whose sum alone gives the required result. Allow any local values of that kind and use exact arithmetic. For a finite table of allowed input pairs, draw one point for each distinct input the first branch can recognise and, separately, one for each distinct input the second can recognise. If two cases give both branches the same respective inputs but need different sums, no such calculation can work. Otherwise connect the two points for each allowed pair and write the required sum on the link ([C.29.1 §4.4.1.1](https://fpf.tools/C.29.1:4.4.1.1)). In each connected group set one point to zero. Follow the links, subtracting the known value from the required sum to get the other value. Check every link. A disagreement rules out this division of work. In any solution we could shift one side by a constant and the other by its opposite to make the chosen point zero. From there the links force every value we found. If all agree, give each branch its own table. Check whether it can look up and deliver its contribution in time.

Suppose each branch sees only its own real input, each input can take at least two values and every pairing is possible. Can the two local answers add up to the square of the sum? Change the first input from x to a different value u. The change in the sum of local answers must be independent of the second input y. But the square changes by (u − x)(u + x + 2y), different for the two values of y. A further operation after addition would allow a different design. Compare communication, storage and accuracy for the proposed change.

```text
FunctionTransformationFlowRelationNote:
functionalStructureViewRef:
functionalElementClaimRef?:
functionalBehaviorClaimRefs?:
requiredOrDesiredEffectClaimRefs?:
actualTransformations?:
selectedTransformationFlowStructureRefs?:
transformerSideSystem?:
candidateBearerRef?:
inputConditionRefs?:
outputConditionRefs?:
functionalPortRefs?:
transformationFlowStructureViewRef?:
architectureTransformationFlowStructureRelationRef:
pathOrSliceRef?:
crossingBundleRef?:
correspondenceClaimOrRelationRefs?:
preservedStructure:
lostOrHiddenStructure:
sourcePublicationOrEditionRef?:
extractionOrProbeLocusRef?:
relationObservationClassRef?:
unexploredRegionRefs?:
hiddenRelationStructureReturnCondition?:
admissibleUse:
stopOrReturnCondition:
nonAdmissibleUse?:
```

**Read `preservedStructure` and `lostOrHiddenStructure` for the intended use.** Start with a connection that matters to the function. From the flow account alone, try to establish which contribution can reach which operation and what that enables. Vary the connections the account leaves open. Name the dependence you can still establish, what remains undecided and where to find out. If a distinction could change the operation, check the input and rule actually used. The source itself may lack that information (§5).

**What can we say before and after cooling?** In C.30.ASV §5.2 the team proposes bringing Rack 7 below 30 °C. `RequiredCoolingEffect-1` states that target. The team can relate that proposal to a selected cooling-flow structure before any change occurs. In that first use, fill `requiredOrDesiredEffectClaimRefs` and the selected TFS fields. Leave `actualTransformations` empty.

A later `Rack7CoolingTransformation-42` is actual only when A.3.4 fixes Rack 7 as the changed referent, its thermal boundary and operating/ambient conditions, 38 °C before facts, heat-removal during facts, 27 °C after facts, and continuity or reidentification of Rack 7.

Identify the rack, the temperature being judged and the time or period in the claim. If the interval is undecided, trace the work that depends on the rack. Find out when the temperature needs to be below the limit and whether it must stay there for a whole period (C.30.ASV §4.6). A reading of 27 °C can establish “below 30 °C at the specified instant” if it refers to the specified part or measure of that rack at that instant and the evidence rules out all temperatures at or above 30 °C. For “below 30 °C throughout the shift”, a single reading of 38 °C during the shift establishes a violation when it concerns the same quantity and rules out every temperature below 30 °C (A.4 §4.2). A reading before the shift alone leaves the claim about the shift open. Temperature and net heat removal can agree under two different cooling routes. Observed transfer through the named route can establish its participation. To decide whether that route was necessary for bringing the rack below 30 °C, consider the same operating conditions without that transfer. Recalculate the other heat exchanges that could change in response. Check whether any alternative allowed by the question could still meet the target (§4).

Use this note when the practitioner needs to see whether the function-to-transformation-flow relation changes inspection, split, relation-making, downgrade, selection of the governing pattern for the claim named by value, candidate generation, or stop.

Use C.30.ASV for the functional structure view, A.6.F for function-like wording recovery, A.3.4 for an actual transformation, A.6.M for module-claim repair and the direct allocation/interface owner, and E.18 for selected transformation-flow structure.

`FunctionTransformationFlowRelationNote` is the one-TFS form. When architecture use selects a network, use the top-level `ArchitectureTransformationFlowStructureRelation` and the branch in `C.30.TFS-REL:4.4a`. Name a member TFS in this note only when the function correspondence is to that member; membership in the selected network alone does not create a function correspondence.

When several transformation-flow variants are kept or compared as candidate architecture inputs, keep each selected transformation-flow structure, path, crossing, valuation, graph-shaped expression, or mathematical description under `E.18`, `E.18.2`, and this record. Apply `C.32` only to the architecture candidate palette that uses those selected structures. The graph, path, and flow description do not become architecture adequacy, evidence, assurance, gate passage, selected-set result declaration, publication occurrence, or decision by serving as a candidate input.

#### C.30.TFS-REL:4.3 - Claim-kind applications named by value

| Claim kind being made | Governing pattern to apply |
| --- | --- |
| Work occurrence or work result | Use `A.15.1` for the occurrence, `A.15` for Method/Work alignment and the applicable result relation for what the work produced. Use `E.18.1` to show how an accepted problem claim affects the question. |
| Gate decision | `A.21` |
| Evidence claim | `A.10` for source recovery and bounded reliance; `G.6` for an addressable provenance path; the applicable subject rule to judge how far the evidence supports the named claim or whether it meets a specified standard of evidence for that use |
| Assurance claim | `B.3` |
| Causal flow or intervention claim | `C.28` |
| Mathematical-lens use | `C.29` |
| Architecture adequacy, description use, or structural-view adequacy | `C.30` for architecture adequacy, `C.30.AD` for architecture-description use, or `C.30.ASV` for structural-view adequacy |
| Function-like wording | `A.6.F` |
| Interface, signature, or module compatibility | `A.6.M` for module-claim repair and the direct pattern for the interface claim; `A.6.5` only when reusable relation-participant typing is needed, and `A.6.0` when a signature declaration is being made |
| Architecture decision | the project-side architecture decision pattern when the corresponding claim is being made |

Apply a row when its claim is made; a sufficient architecture-to-flow account can finish without those further inquiries. For another claim kind, use the rule that governs it.

#### C.30.TFS-REL:4.4 - E.18 selected-structure boundary statement

For an E.18-governed selected `TransformationFlowStructure` used by an `ArchitectureRelation` occurrence, selected architecture structure, `ArchitectureStructuralView` episteme, or conditional `ArchitectureDescription` episteme, the architecture-use record may cite that E.18 structure plus MVPK faces and correspondence claims or independently governed relations.

Grounded architecture adequacy and bounded architecture claims are governed by C.30; description identity by C.30.AD; view conformance by E.17.0 and C.30.ASV. E.18 supplies selected transformation-flow structures and relations; it does not define all architecture structure kinds, create an architecture relation, or turn required flow content into actual change.

#### C.30.TFS-REL:4.4a - Architecture use of a transformation-flow structure network

First recover the independently selected E.18.NET network and the architecture question. For one named holon, distinguish an obtaining architecture relation whose selected structure is that network from a bounded claim that does not assert such an occurrence. Use the inter-holon branch when the claim concerns a connection among participants. Use the containing-holon branch when the question depends on the network actually organizing that whole. A connection between two participants can be the subject of inquiry even when a containing holon is known. Select the branch for the particular claim.

1. **Named containing-holon use.** Set `networkArchitectureUseBranch=namedContainingHolon`. Name exactly one `containingHolonRef` and one actual `containingArchitectureRelationRef` whose selected structure is the same network. `containingArchitectureClaimRef` is optional claim/trace content. Keep all participating arrays and `noNetworkBearerHolonAsserted` absent. Member TFS values and their Work, valuations, boundaries, actual transformations, and direct relations remain independently governed.
2. **Explicit inter-holon use.** Set `networkArchitectureUseBranch=explicitInterHolon`. Put at least two distinct holons in `participatingHolonRefs[]`. Add exactly the actual `participatingArchitectureRelationRefs[]` and bounded `participatingArchitectureClaimRefs[]` on which this question relies; a network member whose architecture is not used by the question stays outside those arrays. Keep all containing fields absent and set `noNetworkBearerHolonAsserted=true`. This states one architecture-use question spanning named holons; it does not invent a containing holon, architecture relation, or characteristic bearer whose identity is the network.
3. **Single-holon claim use.** Set `networkArchitectureUseBranch=singleHolonClaim`. Name one C.30 `ArchitectureClaim` Q in `architectureClaimRefs`; its content names the described holon H and the same selected network N. Preserve Q's `doesNotObtain`, `unresolved`, or `candidateOrExpectedOnly` disposition and its scope, reference scheme, and supporting or missing basis. Keep the containing fields and participating arrays absent; set `noNetworkBearerHolonAsserted=true`.

   Use N's admitted positions and relations to inspect the bounded architecture question. Keep the resulting claim or question with its basis. Use `admissibleUse` and `stopOrReturnCondition` to state what may be done with it and what must be recovered before stronger reliance. An unavailable fact remains unknown; a negative claim needs its own C.30 basis.

   An architecture use that relies on an actual R(H,N) belongs in the containing-holon branch; retaining Q does not supply that occurrence.

Every other populated architecture-side reference must agree with the selected branch.

- In `namedContainingHolon`, each value in `selectedArchitectureStructureRefs` belongs to the containing architecture relation's selected structure route, and each structural view, architecture description, functional structure view, or architecture claim used by this record traces to the same containing holon and relation.
- In `singleHolonClaim`, each reference traces to H or Q and retains its own actual or modal status; an independently grounded current relation R(H,S) used for comparison does not establish R(H,N).
- In `explicitInterHolon`, each such reference traces to one named participating holon and, when actual, its architecture relation; a singular reference names only that participant and does not imply a containing architecture.

If a reference depends on another holon or architecture relation, add it only when the current question relies on it, or use a separate record.

The branches are mutually exclusive. When `transformationFlowStructureNetworkRef` is absent, `networkCrossFlowRelationRowRefs[]` and all network branch fields are absent. A network ref without one complete branch is not ready for architecture use.

When the record also names a member’s path, slice, crossing, valuation, required effect or actual transformation, bind it to the member TFS that owns the value and to the local positions, participants, or bindings that identify that value. When it names a network-aware unfolding, the E.18.3 substrate branch must name the same network. For each position it uses, follow the member path down to the position in its own flow. Check the path and the corresponding binding under E.18.3. Use `selectedCGUSRef` for the separate A.22-selected CGUS. The network ref does not lift member-local values into network-global state.

Use `networkCrossFlowRelationRowRefs[]` only for E.18.NET-owned composite locators. Each locator's current containing record must describe the same selected network, and the direct occurrence plus complete ordered endpoint-binding identity must resolve exactly one nested row. Zero matches, several matches, or a record for a different network stop this architecture use. The locator identifies the row; it neither creates the relation occurrence nor changes its direct governor.

For every maintainability, capability, responsibility, production, safety, or other architecture-characteristic claim made or used by this record, name the holon, actual architecture relation, selected structure, description/view episteme, bounded claim, or other bearer governed by C.30 or the characteristic's direct owner. A network may have selected structural facts—members, relations, recursion, or exposed positions—but those facts do not make an unnamed network the bearer of holon characteristics, agency, Work, production, required effects, or actual transformations.

For an effect sought from a whole, identify the whole and trace the contributions it needs from its member flows (§4). For a transfer recover what passes, who produces it and how it is used. Establish what must hold jointly and why. If a release rule calls for production on qualified equipment, identify the batch and the equipment proposed or used for it. Check whether the qualification covers that work at the relevant time. For any such relation, name the participants and their positions. Check whether all can meet the condition together (E.18.NET §4). A member’s output can meet its own specification and arrive too late to contribute.

A network diagram, member graph, mathematical description, publication, or `TransformationFlowStructureNetworkRecord` may supply facts or claims used in the account. Its form alone establishes neither an architecture relation nor the applicable branch. Keep its identity distinct from the network and any architecture relation, and qualify its representation, description or publication use under the applicable pattern.

**Named containing-holon case.** The holon `ManufacturingPlatform-7` has one obtaining architecture relation whose selected structure is the product-development/production-system-change network. C.30.TFS-REL may use that network to localize an architecture change while each member TFS, production relation, Work occurrence, and actual transformation keeps its own owner.

**Explicit inter-holon case.** A supplier holon and a plant holon use one selected E.18.NET-conforming supply-linked TFS network to inspect a cross-company dependency. Both appear in `participatingHolonRefs[]`, with only the actual architecture relations and claims the question uses in their corresponding arrays. No containing supply-chain holon has been grounded, so `noNetworkBearerHolonAsserted=true`. The network is not called the architecture of an unnamed enterprise.

**Single-holon claim case.** N is an independently selected development/production network. Q asks whether N organizes `ManufacturingPlatform-7`; the available account leaves one constituent's inclusion in that holon unknown. Keep Q `unresolved` and inspect N's admitted cross-member dependency to identify which allocation or boundary fact must be recovered. A proposal to use N instead keeps `candidateOrExpectedOnly` and may support a bounded comparison. If a sufficient C.30 basis establishes that N does not organize this holon, retain `doesNotObtain`; missing facts alone do not support that result. These uses retain a useful architecture question without an actual R(H,N).

If N's own cross-member relation or endpoint binding is missing, stop at E.18.NET's proposed description or selection blocker instead of naming a selected N.

A detached account carries Q's disposition, H, N, basis and usable return; the bare phrase “N is the platform architecture” would lose the distinction on which this use depends.

#### C.30.TFS-REL:4.5 - Worked slices

**Functional architecture and a flow diagram.** To check whether the required effect *authorize payment* depends on the path drawn, recover the functional structure view. Start from what the checkout may do after authorization. Check the rules in force for that order, including when a decision expires. Follow each eligible source of a decision through the flow to the step that uses it. Compare the permitted routes with those the diagram shows (§4). Compare the views and state the warranted correspondence. To find which branch actually supplied an authorization, follow the issued decision back to its source below.

For the filled record below, suppose the current checkout configuration and its verified connections independently establish the cited CheckoutService architecture relation. With only the proposed diagram, retain the bounded architecture claim and omit the occurrence. For the designer, identify what the checkout has to establish before it can proceed and which decision would suffice under the applicable rules. Find out whether the drawing distinguishes receiving a stored authorization from obtaining a new one for this request. If the answer matters and both fit, inspect the branch that selects the response. An operator asking how a particular request was authorized needs evidence of the decision actually returned. The route matters to that question to the extent that it distinguishes the answer.

```text
ArchitectureTransformationFlowStructureRelation:
architectureRelationOccurrenceRefs: obtaining CheckoutService architecture relation
architectureClaimRefs: bounded CheckoutService architecture claim when current
selectedArchitectureStructureRefs: selected request-handling and payment-authorization structure
architectureStructuralViewRefs: CheckoutRuntimeFlow view episteme
functionalStructureViewRefs: CheckoutRequiredEffects view episteme
functionalBehaviorClaimRefs: required-effect claim `authorize payment`
requiredOrDesiredEffectClaimRefs: required-effect claim `authorize payment`
  // The functional view’s selectedTransformationFlowStructureRefs includes the TFS identified below.
transformationFlowStructureViewRefs: PaymentAuthorizationPath description/view episteme
transformationFlowStructureRef: TransformationFlowStructure@Checkout-v3
selectedPathOrSliceRefs: PathSlice@request-to-payment-authorization
correspondenceClaimOrRelationRefs: claim that required effect `authorize payment` corresponds to the E.18 path slice; this is correspondence, not identity or actual change
sourcePublicationOrEditionRef: model or generated-graph edition when the flow relation was extracted from one
extractionOrProbeLocusRef: path-slice extraction or code-agent probe locus when current
relationObservationClassRef: observed, inferred, or unknown relation class when current
hiddenRelationStructureReturnCondition: reopen if mathematical-description edition, path slice, relation observation class, or required-effect declaration changes
admissibleUse: inspect whether the functional structure view depends on the E.18 path slice and whether an architecture split or correspondence claim is needed
stopOrReturnCondition: stop at the bounded architecture-to-flow correspondence and reopen when its source, path, observation class, or required-effect declaration changes
```

For the Rack 7 case in §4.2, the flow design supplies a candidate route to the proposed cooling target. A reading at the specified time can settle whether the rack was below the limit then if its uncertainty leaves only one answer. That reading alone cannot show that the rack stayed below the limit throughout the shift. Before, during and after facts about Rack 7 can establish the cooling occurrence. Identified heat transfer through the selected route establishes participation. A second route might already have been sufficient to reach the target. To assess the effect of the transfer through the first route, compare the arrangement with one in which the transfer is absent, if that alternative is meaningful and the comparison is justified. Recompute the heat exchanges that could respond to its loss and check the target under the same independent operating conditions (§4). These uses can be decided separately.

Near miss: if the selected transformation-flow structure has no C.30-side architecture reference named by value, the case stays in `E.18`. If the same sentence is a mathematical description, use `E.18.2`; if it is a math-lens-use claim, use `C.29`. If it is a Work log, evidence claim, gate decision, or benchmark result, apply the governing pattern to that non-flow claim and keep this record only for the architecture-to-transformation-flow use.

**Pump-station flow relation.** A plant team says, "the safety architecture is the bypass flow." C.30.TFS-REL applies only if the plant holon, its actual architecture relation or bounded architecture claim as current, selected control or material-flow structure, and E.18 selected bypass-flow structure are named.

The bypass path may be architecture-relevant, but it is not an actual cooling/pumping transformation, safety proof, performed maintenance Work, gate passage, or release permission.

The account names the plant architecture locus, selected E.18 path or crossing, any hidden relation that matters to the conclusion or action, the condition for returning to its source, and what the bypass relation lets the team conclude or change. An adequate conclusion need not propose an architecture change.

**Supply-chain transformation-flow relation.** A logistics architecture view may use an E.18 selected flow structure for supplier handoff, transport crossing, freshness window, and valuation. The subject holons, actual architecture relations when claimed, and selected supply-chain structures remain named; Work occurrences, contractual commitments, evidence, and gate decisions stay with their governing patterns.

**Neural-network dataflow change.** Source labels such as attention block, SSM block, convolution block, memory mechanism, cache mechanism, and MoE expert-selection go through `C.30.STRAT` unless the changed value is already recovered. C.30.TFS-REL applies only when the changed structure kind and transformation-flow relation are named. A benchmark, ablation, or pruning result may bear on a non-architecture claim named by value, but it does not make the flow relation an architecture decision, actual transformation, or evidence sufficiency by itself.

**Which branch supplied the authorization?** In a generated graph distinguish an import present in a source edition, a call permitted in a configuration and a call actually observed. An allowed path with jointly compatible conditions establishes a possible route in the model. A response marked `authorized` could have come from a cached decision or an invoked payment service. Matching send and receive records can establish contact with the handler. Trace the issued response to the step that selected a decision. For example, match the decision identifier in the response to the entries for this request and the cached entry. Check that the identifier distinguishes the decisions and that the responding branch reports the identifier of the decision it uses. If the records only say `authorized`, look for the branch taken or the rule in force and the inputs it actually used. A background refresh can contact the service while the caller receives the cached decision. One response shown to have relied only on a decision made before the request refutes the claim that every response used a service decision made for that request. To refute the claim that every request contacted the service, establish a completed request with no such contact. A feasible path that completes without contacting the service can refute a claim that the architecture requires contact, while leaving the history of particular requests open. To conclude that no bypass exists, account for the permitted alternatives, including any paths outside the extraction. Retain the edition, extraction locus and relation semantics needed to repeat that judgement. If a generator supplied both branches and an analyst traced the issued decision for Q to one of them, the analyst established which branch supplied Q’s response. Any other calls made while handling Q remain a separate question. To credit the analyst with discovering the bypass, recover how they identified it and what the generator had already supplied.

#### C.30.TFS-REL:4.6 - Lowering and currentness conditions

Start at the changed premise, such as a flow relation or the edition of the source from which the flow was generated. Follow its effect through every dependent branch and join, including connections across members (E.18 §5.13 and E.18.NET). Reopen the uses whose grounds could change. Return when any of the following changes affects that use.

- E.18 one-TFS structure, path, crossing, or flow-valuation semantics change;
- E.18.NET network identity, direct membership, exposed positions, cross-member relations, or nested-row locator resolution changes;
- the selected network architecture branch or any architecture claim used by that branch changes;
- edition, plane, context pin, set-return, or no-hidden-scalarization discipline changes;
- source publication or graph edition, path slice, relation observation class, edition or context pin, unexplored region, or hidden relation-structure return condition changes;
- the C.30 architecture locus, selected architecture-relevant structure, architecture structural view, conditional architecture description, or C.30.ASV relation changes;
- functional-to-transformation-flow correspondence changes;
- a non-flow claim is being made and requires the direct governing pattern identified in `C.30.TFS-REL:4.3` rather than this architecture-to-flow record;
- C.29, C.16, C.28, A.10, G.6, B.3, A.20, A.21, A.15.1, A.15, C.30, C.30.AD, C.30.ASV, A.6.F, C.30.STRAT, E.18, or E.18.NET changes the governing boundary used by the relation.

Where such a change matters, choose the repair that restores the intended use or limits it to what still holds.

- update the affected TFS or network reference, network branch, or row locator;
- add or change correspondence or the hidden relation-structure return condition;
- narrow admissible use;
- keep the one-TFS claim inside E.18 and the network claim inside E.18.NET;
- keep the mathematical-description claim inside E.18.2;
- keep the math-lens-use claim inside C.29;
- apply the governing pattern to a non-flow claim;
- lower to quote-only or reduced-use cue;
- block the architecture-to-transformation-flow use.

