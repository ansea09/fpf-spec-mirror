---
chunk_kind: "child"
pattern_id: "C.32.PAD"
pattern_title: "Project Architecture Decision After Candidate Synthesis"
section_id: "C.32.PAD:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.PAD/C.32.PAD__005_solution.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.32.PAD — Project Architecture Decision After Candidate Synthesis"
  - "C.32.PAD:4 — Solution"
line_start: 92523
line_end: 92647
dependencies:
  - "A.1.STM"
  - "A.10"
  - "A.15"
  - "A.15.6"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.2"
  - "A.2.1"
  - "A.21"
  - "B.2"
  - "B.2.P"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.ADA"
  - "C.32.ADR"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.MLAO"
  - "C.32.P2S"
  - "E.11.PUR"
  - "E.17"
  - "E.18.NET"
  - "E.24.PUB"
  - "E.8"
  - "G.5"
keywords:
  - "ArchitectureDecisionRelation@Project"
  - "accepted loss"
  - "affected selected structure"
  - "architect-developer split"
  - "architecture-characteristic trade-off"
  - "method-use instruction"
  - "project architecture decision"
  - "reopen condition"
  - "selected architecture option"
---

### C.32.PAD:4 - Solution

Identify who is entitled to decide what the project will build or change. Work back from the uses the project has agreed to support. Which relations among the parts make those uses possible? Which changes can one team make without consulting others?

**Derive the limits of independent choice.** Follow a local change through the interfaces and shared resources it affects. For an exchange, establish what one party may supply and what the other can accept. For a shared resource, work out which demands can coincide and what capacity will then be available. Two changes can each work with the current design and fail when made together.

To leave choices independent, show how the shared condition will hold across the combinations the teams are allowed to choose. At an interface, each receiving party has to handle the full range that can reach it. For a shared resource, check the combined demand against capacity, taking account of any rule that already prevents simultaneous use. If choices interfere, agree limits within which teams can still decide independently or specify who will coordinate the affected changes and before which decision.

Distinguish what is feasible from what the parties have agreed. An estimate can change when capacity changes. A design that becomes feasible may still call for a change to an agreement. Record the affected structures, the basis of the choice, the losses accepted, what stays open and which findings would reopen the decision. When the commission is to recommend, identify who will decide and which consequences depend on adoption.

Work in this order:

1. Name the composite project `U.Work` participant and the decision subject: described holon, decision question, intended use, ClaimScope, decision window, and status. If the decision designates a project system-of-interest, recover the named extended enterprise and agreement grounds under A.1.STM:4.1; cite the existing `U.System` or the pre-inception intended-system claim. Add a local kind only when it is current, add a separate System-classification judgment only when that judgment independently obtains, and add an assignment only through its separately declared A.2.1 species and obtaining occurrence whose holder is that System. Route `SystemOfInterestRole` source wording through `E.10.ROLE`; establish every Work, change, and use fact through its own predicate and pattern. For a needed compound project-selection claim, apply A.15.6:4.1a to its sufficient local semantics and case facts. Return `missing-substrate[project-selection-conjunction]` only for unavailable required semantics; missing or failed facts retain their own outcomes.
2. Give the basis for the chosen design. If the commission permits any conforming option, identify the option and how it meets the binding conditions. If the decision turns on a preference, cite the alternatives compared. Identify the condition that fixes the design when a prior commitment settles it. For a binding choice, check whether any implementation remains feasible and what the project can still decide. When the decision calls for comparing alternatives, use `C.32` for the candidate palette, `C.32.MLAO` for residual-reducing multilevel candidate frames, `C.32.CONWAY` when an influence-source architecture and transformed-side architecture content shaped the candidate, and `C.32.FAIL` for repaired candidate errors. Cite a C.32.CONWAY synthesis frame while either side is modal or the direct influence relation is unresolved; cite an exact pair row only for its already obtaining direct occurrence and two obtaining C.30 architecture-relation participants.
3. Cite comparison or selection input only when it exists. Use `A.19.CPM` for explicit comparison, `A.19.SelectorMechanism` for set-returning selection, `G.5` for selected-set result declaration, and `C.11` for local choice. For publication, use `E.24.PUB` for the occurrence and audience availability; add `E.17` when a source-backed face and source return are needed.
4. State the selected architecture option or bounded exception. Name the affected structures and explain how they bear on the choice. A pattern reference can locate a rule. When the decision depends on the identity of that rule, resolve `relationFunctionClaimRef` to its defining or constraining ClaimGraph. A decision in force can already fix the boundary for later work. To report actual operating behavior, establish what happened in the relevant use. To attribute an improvement to the chosen design, justify the comparison with the relevant alternative.
5. Record the architecture-characteristic trade-off, or why no live trade-off is needed. Reuse adequate criteria, readings and explanations. Use `C.32.ACS`, `C.32.ACE`, `C.16`, `C.25` or `C.31` for the particular missing criterion, evaluation, measurement, quality bundle or modularity/scale claim. Recover description correspondence and relevant loss through `C.30.AD`; use `C.29` when mathematical representation choice, transfer or reliance remains unresolved. None of these inputs decides the architecture by itself.
6. Record the rationale and consequences. Identify any rejected options and the losses the project accepts. For organizational architecture, explain how the selected structure can provide the needed capability for the named products, which provision and cooperation it relies on, and who is entitled to accept a consequential change to their commitments. Keep expenditure, financing and expected product benefit distinguishable. A rejected option can remain useful as a stepping stone or archive item; do not turn it into a failure unless the receiving failure pattern is triggered.
7. Relate the decision to the architecture descriptions it uses. Work back from the intended use to the relations it requires. Could two arrangements fit the same view yet differ in what the user can do or justify (C.30.AD §4.3)? Can the user recover the difference from an accessible source in time? Use `C.30.AD` for architecture-description adequacy and `C.30.ASV` for selected-structure view adequacy. A diagram, model, file, or view can describe the decision basis; it does not become the decision relation.
8. Identify what the developers must preserve and which choices remain theirs. For a prescribed procedure, identify the rule, agreement or authorized decision that fixes it, the work it covers and what it is meant to achieve. If an implementation choice would break a shared condition, specify when to bring it back for a joint decision. Use `A.15`, `A.15.1`, `A.15.2`, `A.15.5`, `A.6.M`, `E.8`, `E.11.PUR`, and `C.24` according to the live claim.
9. State the architecture-to-refinement boundary. Name selected structures fixed by the decision, refinement scopes left open, source-return conditions, readiness exits, and patterns for any later governance question. For creator development, carry the finite local result and the evidence needed to accept its promised capability into the work boundary. Remaining product-use uncertainty does not make that local work endless; local completion does not establish every later product effect. When level or whole-change wording leaves the boundary unclear, use `C.30.STRAT` or `B.2.P` to recover its meaning. Use `B.2` for a remaining question about retaining or reidentifying the whole; keep an existing-whole answer when its supported explanation is sufficient, and preserve unresolved grounds; cite the resulting claim in `holonTransitionOrBOSCTriggerRefs?` when needed.
10. Use `C.32.ADR` when an ADR-like description is needed, and `E.24.PUB` for actual publication and audience availability. Add `E.17` when a source-backed face and source return are needed. The description must retain whether the decision is proposed, made or superseded.
11. Add the evidence, assurance, gate or governance grounds required by the claims being made. Use the subject rule for evidence support, `A.10` for a needed replayable source-to-use account, `B.3` for assurance, `A.21` for a gate and the applicable governance rule for authority.
12. Write reopen and supersession conditions. Reopen when the candidate basis changes, a protected architecture characteristic crosses its guardrail, an independently typed influence-source structure or arrangement no longer fits the transformed-side actual or modal architecture content, a stronger source changes the accepted loss, or the decision's method-use instruction proves unusable.

If one project question uses an E.18.NET network, first preserve that network's independent A.22/E.18.NET selection. A persistent project-network judgment stays in its C.2.1 result episteme under A.15.6, and architecture use docks through C.30.TFS-REL. A C.32.CONWAY exact pair row may be cited in `architectureCorrespondenceRowRefs[]` of a network record, but that citation is only a qualified reading: it adds no network member or cross-flow occurrence, and PAD repeats none of the network's member, relation, constraint, endpoint, or use-frame fields.

#### C.32.PAD:4.1 - Decision readiness

A C.32.PAD decision is ready to draft when the current decision relation identifies the composite project `U.Work` participant and can identify the candidate basis or the binding condition that settles the design, one affected selected structure, one architecture-characteristic trade-off or declared reason for no live trade-off, one expected work consequence, one reopen condition, and any triggered `holonTransitionOrBOSCTriggerRefs?` or `structuralInformationLensUseRefs?` needed to preserve source return. When system-of-interest local-kind, separate System-classification, assignment, architecture-influence, or network fields are present, the applicable A.15.6, A.2 and A.2.1, C.32.CONWAY, E.18.NET, and C.30.TFS-REL preconditions must already be satisfied or the reference remains absent.

If a contract already fixes the interface, establish which interface it requires, whether the design can satisfy it and which choices remain with the project. If the requirement rules out every feasible implementation, return it to whoever can change it. Retain the requirement until a change takes effect. One admissible option can settle feasibility. Before calling it the only option or the best, define the range covered by that claim. Could a different division of the system have escaped review because [the designers had no way to develop it together](https://fpf.tools/C.32.CONWAY:4.1.1)? Check whether the comparison or its supporting argument covers the omitted alternatives. For uniqueness, show why each other design fails a binding condition. For a claim of superiority or equality to every admissible rival, establish that comparison under the agreed rule. An option that none outranks can still be incomparable with some. If the grounds fall short, narrow the claim or reopen the search. Use C.32 to construct alternatives when the decision can still turn on their differences. If the decision lacks adequate architecture criteria, use `C.32.ACS` or `C.25`; a separate new row is unnecessary when the needed criterion is already recoverable. If the decision only says "the metric is best", recover the affected structure, criterion, loss and comparison basis through the applicable `C.32.ACE`, `C.16` or `A.19.CPM` contribution. If a required work Method is unclear, use its subject pattern and `A.15` for the relevant work claim. If an existing system, role assignment, project-network judgment, network selection, architecture use, or influence pair is unresolved, require its subject pattern and keep only the designation, modal claim, candidate frame, or explicit stop in PAD.

A creator-architecture decision uses the product-use, capability and local-result connection from A.1.STM:4.1.1. If the needed resources, cooperation or authority are unresolved, keep the dependent capability or implementation commitment conditional. The decision can select bounded research with its own epistemic acceptance or another supported local result. For shared creators, an accepted loss must identify the affected product commitments and the decision basis that permits changing them; one product's improved metric supplies neither.

#### C.32.PAD:4.2 - Constructive architecture decision path

Some architecture decisions prescribe a way of working to produce or preserve a structure. Check which procedures were already binding and which the project has adopted in this decision. When a proposed procedure would work, ask what would go wrong if a team chose another way to preserve the structure. If the project chooses a common procedure to coordinate work, explain what depends on that coordination and who made the choice. The authority to prescribe a procedure can differ from the authority to change the agreement it serves.

A plan can name a prospective performer or leave the choice open. To report a current assignment, a permission or a commitment, find the act or rule and the facts that establish it. For the prescribed work identify the following:

- the obtaining architecture relation and selected structure to be preserved, or the exact modal `ArchitectureClaim` stating the intended production or preservation effect;
- the method description, architectural style, pattern use, or work practice to be used;
- the intended System when known; an optional local kind and an independently optional System-classification judgment; any current assignment through separate species and obtaining-occurrence refs whose holder is that System; and any merely intended assignment as plan, policy, or decision content rather than an occurrence;
- any responsibility or authority claim under its direct predicate, with the required participants, applicability and identity. An obtaining claim needs satisfying case facts; a prospective allocation states its intended participants and conditions without asserting a current occurrence. Use A.6.RCD for a missing predicate, and distinguish that from unknown facts or a failed applicable test;
- the expected structure effect on the described or transformed-side holon, kept modal until its direct C.30 architecture predicate obtains;
- the work-planning boundary and readiness or gate exit;
- the source-return condition and reopen trigger.

After the work, check which structures actually changed. A team can follow the prescribed procedure and still miss the intended effect. A team free to choose its procedure can achieve the effect by another route.

#### C.32.PAD:4.3 - Minimum sufficient relation and slot-change impact

**Example of a decision that fixes both an interface and a procedure.** In this project the platform team has authority under the Q3 project charter to decide how services exchange orders and how teams change the shared schema. The seller’s agreement with customers governs when it can accept an order. Changing the seller’s agreement falls outside the platform team’s authority. Here is a compact account of its decision.

```text
ArchitectureDecisionRelation@OrderFlow:
  decisionId: OrderFlowArchitectureDecision-2026Q3
  projectWorkOccurrenceRef: ProductFamilyQ3OrderArchitectureWork, exact admitted composite U.Work
  decisionSubjectRef: order-integration architecture for product-family Q3
  describedHolonRef: product-family order-flow system
  decisionQuestion: which candidate architecture should guide Q3 order-flow implementation?
  intendedDecisionUse: direct the Q3 implementation work while preserving the stated refinement boundary
  claimScopeRef: order-flow architecture for ProductFamilyQ3OrderArchitectureWork
  decisionWindowRef: accepted for Q3 implementation; reopen on a listed trigger or superseding decision
  candidateBasisRefs: [C32CandidatePalette:order-flow-2026-06]
  selectedArchitectureOptionRefs: [event-carried integration with payment exception]
  selectedStructureEffects:
    - structureKindRef: module structure
      selectedStructureRef: order events between service modules
      decisionEffect: choose the event boundary to support service replacement under the agreed event meanings and delivery conditions, and accept the cost of coordinating schema changes
  architectureCharacteristicTradeoffs:
    - architectureCharacteristicRef: substitutability
      criteriaRowRef: C.32.ACS order-flow substitutability criterion
      expectedGain: service replacement without order-flow rewrite
      acceptedLoss: additional schema-version coordination
      guardrailRef: version-skew eval band
  rationaleRefs: Q3 charter and platform team decision to coordinate schema changes across independently deployed services
  consequenceRows: retain the payment check before order acceptance and review schema changes across supported versions
  methodUseInstructions:
    - methodDescriptionRefOrPatternRef: Q3 joint review of schema changes before deployment
      expectedStructureEffect: compatible event schemas across service modules
      intendedPerformerSystemRef: Orders team, proposed in the Q3 plan
      intendedPerformerKindRef: ServiceTeamDeveloperSystemRole
      intendedPerformerClassificationRef: existing classification of the Orders team under ServiceTeamDeveloperSystemRole
      plannedAssignmentRef: plan to assign the Orders team to the review before implementation starts
      workBoundaryRef: schema refinement left open inside the event boundary fixed by the decision
  architectDeveloperSplit:
    decisionFixedStructureRefs: [event boundary, payment exception]
    openRefinementScopeRefs: [schema fields inside approved event boundary]
    sourceReturnCondition: return to PAD when a field change would break an accepted order, the payment exception, the event boundary or the version-skew band
  holonTransitionOrBOSCTriggerRefs?: [B.2.P: no new operational whole claimed for team-local schema refinement]
  architectureDescriptionRefs: [C.30.AD: event-flow view omits deployment and rollout structure; source-return keeps the model refs recoverable]
  publicationProjectionRef?: C.32.ADR:order-flow-adr
  reopenConditions: [payment volume outside the assessed range, payment latency guardrail crossed, schema-version coordination cost guardrail crossed]
  status: acceptedForDeveloperWork
```

The decision fixes the joint review. A team may propose another way to check compatibility, but the platform team would have to amend its decision before the team could dispense with that review. The Q3 plan names a team for the review. Check the assignment in force before relying on that team to do the review.

**Example of deriving a limit on local changes.** A developer may add optional detail while preserving every order form the approved contract accepts. A newly required field can exclude a previously valid order even if the service name and version label stay the same. Check that ordinary and exception orders still have a route through the new schema.

Suppose the contract leaves the size of an internal note open. Today the sender emits at most 40 bytes and the receiver accepts up to 120. The sender proposes raising its limit to 100. The receiver proposes lowering its limit to 60. Each change works with the other service as it stands. Together they would let the sender issue an order with an 80-byte note that the receiver rejects.

For independent deployment, agree how large a note every supported receiver will accept and keep every sender within that bound. A project that controls which versions can run together can instead check each permitted pairing. If the project will use only one agreed pair, checking that pair suffices for this compatibility question. Return any change to a fixed commitment to the party authorized to amend it.

The decision determines what teams may change. Inspect the deployment to find which schema is in use. To judge whether adoption made service replacement easier, identify the replacement work and a supported comparison with the previous arrangement. The deployed schema could already have been present before adoption.

When a filled field changes, repair the smallest declaration or claim record that carries the changed content:

| Changed filled field | Immediate repair locus |
|---|---|
| `candidateBasisRefs` or `selectedArchitectureOptionRefs` | Use `C.32`, `C.32.MLAO`, comparison or selection inputs, then update PAD before ADR projection. |
| `bindingConditionRefs`, `bindingConstraintRefs` or `feasibilityBasisRefs` | Check what the current rule or agreement still fixes and which choices it leaves open. Reassess feasibility when resources or operating conditions change and revisit the choices that relied on it. A change in acceptable cost can reopen the choice even with the same estimates. Where the best available option calls for an amendment, take it to those who can change the agreement. Use the terms in force until an amendment takes effect. |
| `projectSystemOfInterestRef?`, `intendedProjectSystemClaimRef?`, `systemOfInterestKindRef?`, `systemOfInterestClassificationRef?`, `systemOfInterestAssignmentSpeciesRef?`, or `systemOfInterestAssignmentOccurrenceRef?` | Use A.15.6 for actual-versus-intended designation and the compound-selection stop, C.3/A.2 for the exact local kind and its separate classification judgment, and A.2.1 for the declared assignment species and its separately obtaining occurrence. Route unresolved role wording through `E.10.ROLE`. Keep every independently obtaining Work, change, and use fact; remove any reference the decision alone was being used to prove. |
| `architectureInfluenceCorrespondenceRef?` | Use C.32.CONWAY. Keep a frame for modal or unresolved sides and cite an exact pair row only for the already obtaining direct occurrence and its exact C.30 architecture-relation participants. |
| `transformationFlowStructureNetworkRef?`, `projectNetworkSelectionResultRef?`, or `architectureTransformationFlowStructureRelationRef?` | Use E.18.NET for exact network identity, A.15.6/C.2.1 for the project-question judgment, and C.30.TFS-REL for architecture use. Update or remove only the affected refs; do not copy or repair network members, relations, constraints, endpoints, or use frame inside PAD. |
| `selectedStructureEffects` | Repair the architecture claim or selected-structure view in `C.30`, `C.30.AD`, or `C.30.ASV`; then update PAD consequences. |
| `architectureCharacteristicTradeoffs` | Reconsider the choice under the current terms. Repair any affected criterion, reading or comparison (§4). |
| `methodUseInstructions`, `plannedAssignmentRef` or `architectDeveloperSplit` | Identify who can revise the prescription and what stays fixed by other agreements. Repair Method, plan, intended-System, local-kind, separate System-classification, assignment, actual-Work, readiness, and work-boundary claims through their subject patterns. Route unresolved role wording through `E.10.ROLE`; use `A.15`, `E.8`, `E.11.PUR`, or `C.24` only for the claim that pattern defines, constrains, or tests. |
| `holonTransitionOrBOSCTriggerRefs?` | Use `B.2.P` for wording and claim-kind recovery; use `B.2` only when the decision depends on whole reidentification. |
| `structuralInformationLensUseRefs?` | Recheck the mathematical assumptions and relevant preservation or loss. Use C.29 when representation choice, transfer or reliance remains unresolved; return to source when a consequential loss changes. |
| `publicationProjectionRef?` | Repair the projection through `C.32.ADR`, any source-backed face through `E.17`, and actual publication/availability through `E.24.PUB` as applicable; do not rewrite the decision by template pressure. |
| `reopenConditions` or `supersedesDecisionRefs?` | Update PAD and the active ADR-like projection; old decisions remain historical unless a governed archival policy says otherwise. |

