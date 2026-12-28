---
chunk_kind: "child"
pattern_id: "C.30.ILC"
pattern_title: "Cross-Scope Architecture Residual Triage"
section_id: "C.30.ILC:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.ILC/C.30.ILC__005_solution.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "C.30.ILC — Cross-Scope Architecture Residual Triage"
  - "C.30.ILC:4 — Solution"
line_start: 84791
line_end: 84930
dependencies:
  - "A.10"
  - "A.22"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.MLAO"
  - "C.32.PAD"
  - "D.3"
  - "D.4"
  - "G.5"
  - "G.6"
keywords:
  - "conflict across holon scales"
  - "cross-scope residual"
  - "declared scope"
  - "first architecture move"
  - "frustration"
  - "interlevel conflict"
  - "local repair"
  - "residual-bearing locus"
  - "structure kind"
---

### C.30.ILC:4 - Solution

**Locate the remaining loss and choose the first move.**

1. **Recover the use and the scope of the decision.** What would each participant be able to do, with what result and under what conditions? Establish which results are sought together, which are alternatives and which situations the answer has to cover. Distinguish a preference, a condition of acceptance and a conjecture about how to achieve the result. If the proposed test misses what matters in use, reconsider that test with the recipient.
2. **Find what connects the results.** For each change follow the contribution that changes, through its interactions, to every affected use relevant to the decision. Ask in the other direction what each use depends on. Where the dependencies meet, identify the choice, limit or relation they share. In a composition, explain how the parts jointly produce the result at the scale of the whole. For a shared resource establish who can use how much of it and when. If the accounts only meet in a description, check how they relate in the proposed or operating arrangement itself.
3. **Work out what the arrangement permits.** Hold the relevant conditions fixed and compare the available choices. To show a trade-off, establish what improves and what deteriorates for the change in question. To show feasibility, give a way to obtain the whole combination. To rule it out, explain what blocks every way still open within the stated boundary. Test the full combination when several contributions depend on a common limit. Each pair can fit while their total exceeds it. If the choice can be revised as conditions vary, establish what the decision maker can learn in time. The ability to choose a different arrangement in each situation helps only when that choice is available.
4. **Locate what would have to change.** Which choices can be varied locally while the same arrangement of parts, interfaces and responsibilities remains in force? If one works, give its conditions. If a shared relation prevents the needed combination throughout that range, identify that relation and what a different arrangement would have to make possible. If a loss remains acceptable, give the grounds for retaining the arrangement. When evidence is incomplete, identify what could change the choice and the best warranted action in the meantime.

**Which decision deserves investigation?** Start with the uses whose failure matters most. For each, specify what happens, in which conditions, how the system should respond and how well. Find a design decision that could affect that response. Vary it over feasible alternatives while keeping the other conditions comparable. Which change in the response follows, through which parts and interactions? If two important responses are sensitive to the same architectural property, examine them together. In ATAM a *tradeoff point* involves sensitivity of at least two different quality attributes to that property. Two scenarios for one attribute also warrant joint examination when the same choice affects both (§5.1). A qualitative argument may suffice to direct the investigation. If the choice is still open, identify what would make it consequential. For a claim about the effect of a particular change, establish the direction and extent of each effect. The responses can even improve together.

**Can we meet both demands?** For each required response, derive the choices that would achieve it. Take their intersection for decisions that must be made in common. If the choices are settings on one scale and each demand admits an interval, take the largest lower endpoint and the smallest upper endpoint. Check that the resulting range contains an available setting and respect every exclusion at its ends. When differences on this scale are meaningful, subtract the lower limit from the setting and the setting from the upper limit. Compare the margins for each demand before and after the change. On an ordinal scale, check which settings still meet each demand. If the limits themselves depend on the design, derive them again. How far can we go before either requirement fails? Moving back from an unacceptable setting may suffice. Where the effects change direction, retain all the admissible ranges.

Use the complete choice in this comparison. Two uses may admit the same setting only with incompatible decisions elsewhere. Keep those decisions with the setting until you know which can be made separately. Where a permitted later choice depends on what will be known, retain a rule that can make it. A common feasible choice supplies a way to meet the demands. An empty intersection rules out the alternatives covered by the argument. To rule out even an adaptive choice, look for cases that can still [look alike at the last opportunity to act](https://fpf.tools/C.32.LCA:4.3) yet admit no common action. Could another permitted observation or earlier choice prevent that difficulty? What else could the participants change ([§5.1](https://fpf.tools/C.30.ILC:5.1))?

**Why start at that connection?** A particular choice can cause a loss even when the architecture permits a better choice. Suppose several results depend on one decision. Work back from each result. Which options would make that result impossible under the conditions of use? If this rules out every available option, identify what in the arrangement makes the decision common to all those uses or limits the options. If an option remains, work forward again. Can the contributors actually obtain all the results together with that choice and the means they share? Removing a single obstruction may only expose another one. Follow the proposed change back through the dependent uses before treating it as sufficient. If the obstruction was an assumption about use, resolve that question with the affected participants before redesigning the parts. If the connection is fixed and the result is negotiable, take the incompatibility to whoever can revise the agreement.

**Which conditions would have to change?** For a finite set of requirements, start with an arrangement that admits at least one course of action before imposing the disputed requirements. Include the shared limits and the choice of a single rule where the participants must act before they can tell the situations apart. With that background fixed, if no course meets the requirements together, set one requirement aside. If the rest still cannot be met, leave it out. Otherwise put it back. Repeat for each requirement. Removing further requirements can only enlarge the possibilities, so every requirement you put back remains necessary to this conflict. You have found an incompatible set in which dropping any one member would let you satisfy the others.

Every repair that keeps the background must relax at least one condition in that set. It may have to resolve other conflicts too. If all the conditions must stand, which relation in the background could give the participants a choice they lack? Test the full requirement again. If you know only that one attempt failed, find what would show whether another is possible before relying on that argument ([§5.1](https://fpf.tools/C.30.ILC:5.1), [§5.3](https://fpf.tools/C.30.ILC:5.3)).

The result can be an explanation, a local correction, a justified decision to leave the architecture alone or a specific question for redesign. Use `CrossScopeArchitectureResidualTriageRecord@Context` when the receiving work calls for a comparable record. A standing rule may already cover a local exception. If the decision is reserved, the architect can propose the exception and explain its scope. Giving it effect calls for the person, service or joint body entrusted with the decision. Where no exception is permitted, seek a design within the constraint.

```text
CrossScopeArchitectureResidualTriageRecord@Context ::= {
  describedHolonRef,
  architectureConcernCue,
  intendedArchitectureUse,
  claimScopeRef?: U.ClaimScope,
  qualificationWindowRef?,
  boundedModelUseStructureRef?,

  declaredHolonScaleRefs?: FinSet(DeclaredHolonScaleRef),
  declaredScopeRefs: FinSet(AggregationScopeRef | DeclaredSystemHolonScaleRef |
                            ControlLayerRef | WorkEvidenceScopeRef |
                            OrganizationScopeRef | SystemEnvironmentScopeRef |
                            RateBandRef | ScaleWindowRef |
                            PublicationSectionRef | OtherDeclaredScopeRef),
  structureKindRefs: FinSet(ArchitectureStructureKindRef),

  crossScopeConflictDescription?,
  conflictCarrierRefs?:
    FinSet(ConstraintRef | ObjectiveRef | AdmissibilityConditionRef |
           TempoRef | ResourceAllocationRef | InformationTransferRelationRef |
           AssuranceConditionRef | OtherDeclaredConflictCarrierRef),
  localScopeOptimizationClaim?,
  widerScopeOptimizationClaim?,
  conflictingConstraintRefs?,
  conflictingCharacteristicRefs?,
  conflictingQBundleRefs?,

  symptom,
  crossScopeResidualDescription,
  crossScopeResidualLocusKind:
    hiddenCoupling | interfaceException | controlRateConflict |
    scaleWindowLoss | evidenceReuseFailure | regulatoryBespokeResidue |
    workMethodException | dataSemanticDrift |
    placementJurisdictionConflict | securityTrustBoundaryBreak |
    otherDeclared,
  frustrationResidualBefore?,
  complexityGrowthPressure?,
  localRepairAttempted?,
  whyLocalRepairInsufficient?,

  firstAdmissibleArchitectureMove:
    splitDeclaredHolonScale | mergeDeclaredHolonScale |
    splitDeclaredScope | mergeDeclaredScope |
    splitDeclaredSystemHolonScale | mergeDeclaredSystemHolonScale |
    addMediator | addInterfaceGrammar | addControlLayer |
    addEvidenceScope | addWorkMethodScope | changeAllocation |
    exposeHiddenCoupling | proposeBoundedException | applyBoundedException |
    applyD3D4 | applyC28 | otherDeclared | noArchitectureMove,

  triggeredPatternLocators?,
  admissibleNextMove,
  stopCondition,
  sourceReturnCondition?
}
```

**Layer, level, tier, stack, and declared-scope labels.** Use `declaredHolonScaleRefs` for the named parts and wholes. State the kind of holon and what each constituent belongs to. Use `declaredScopeRefs` to say where each condition applies. Which relation matters here, the composition of the whole or the assignment of a decision? Establish both where the choice turns on their interaction. For control functions, ranges of operation and other scopes see C.30.STRAT:4.2.

For Work, check which actions actually contributed as constituents of that occurrence ([B.1.5.EW](https://fpf.tools/B.1.5.EW:4)). Establish separately whether the actions compete for resources. Work outside the occurrence can constrain it.

**Does the Method itself preclude the result?** Follow the required inputs back through the rules that select or produce them. Can any permitted execution supply the contribution? If the rules exclude every way to obtain it, improving the execution within them cannot help. Find which rule would have to admit a different contribution, then check whether the performer can obtain and use it. Distinguish a change to the Method, a revision of its description and what the performer actually did ([§5.2](https://fpf.tools/C.30.ILC:5.2)).

**Reading existing architecture records.** Read the previous field `declaredCompositionScaleRefs` as `declaredHolonScaleRefs`. The individual reference and type `declaredCompositionScaleRef` and `DeclaredCompositionScaleRef` correspond to `declaredHolonScaleRef` and `DeclaredHolonScaleRef`. The System-specific forms `declaredSystemCompositionScaleRef` and `DeclaredSystemCompositionScaleRef` correspond to `declaredSystemHolonScaleRef` and `DeclaredSystemHolonScaleRef`. The old actions `splitDeclaredCompositionScale` / `mergeDeclaredCompositionScale` and `splitDeclaredSystemCompositionScale` / `mergeDeclaredSystemCompositionScale` have the same meanings as `splitDeclaredHolonScale` / `mergeDeclaredHolonScale` and `splitDeclaredSystemHolonScale` / `mergeDeclaredSystemHolonScale`, respectively. A saved record with these fields keeps its references to the same parts or wholes. In a saved record, check the scope and source behind an earlier `AssuranceRequirementRef` before using it as an `AssuranceConditionRef`. For an older `acceptBoundedException` entry, consult the decision or standing rule to learn whether the exception took effect. Keep its status open if that basis is missing.

For a source label such as layer, level, tier or stack, identify the scopes involved and where their conditions conflict. A control-layer reference can name the decisions sharing a responsibility. A holon-scale reference locates a constituent or a whole. Use the applicable declared scopes, including `OtherDeclaredScopeRef` for a functional grouping when needed. If the loss concerns access to a description, check whether the missing content is available in another view. A change to the thing described needs its own grounds in the uses it could affect ([§5.2](https://fpf.tools/C.30.ILC:5.2)).

A move such as `splitDeclaredHolonScale`, `splitDeclaredScope`, or, when System composition is at issue, `splitDeclaredSystemHolonScale` is admissible only when the affected composition scale, scope, selected structure, System constituent or encompassing System, aggregation scope, control layer, organization scope, work scope, evidence scope, system scope, environment scope, rate band, scale window, publication section, or source-return condition is named.

Recover which structure, System composition or rate band the source refers to and what separates its members.

**When does the remaining loss call for an architectural change?** A conflict is architecture-shaping only when the account identifies the declared composition scales or declared scopes, the selected structure or structure kind that carries them, and the conflict carrier: constraint, objective, admissibility condition, tempo, resource allocation, information-transfer relation, or condition for relying on the result. A failed repair can locate a loss worth investigating. To show that meeting the requirement demands a change to the arrangement, identify what blocks every eligible local choice (§4). A change may still be preferable on cost or other grounds when a local repair works. Complexity-growth pressure is only a candidate reason to add, split, mediate, or stabilize structure when that change is expected to reduce the residual enough to justify the new cost and its own residue.

Identify the constraints whose combination matters, their connections and what their sources establish. When different models group the arrangements differently, check whether the apparently conflicting conditions can occur together in the use under inquiry. If separate summaries lost their pairing, restore the joint constraint before attributing a conflict to the architecture. The loss of that relation can itself answer a question about the descriptions.

For a necessary exchange, compare the earliest possible completion with the latest acceptable completion under the same conditions. If even a lower bound on the first exceeds an upper bound on the second, the exchange cannot meet the requirement. At equality check whether the endpoint is attainable and accepted. When the bounds leave room, look for one realizable course meeting both conditions. To explain an actual failure, establish which events occurred and how they prevented the required result. To attribute a change in frequency to the proposed cause, compare the outcomes under the relevant conditions ([C.28](https://fpf.tools/C.28:4), [§5.1](https://fpf.tools/C.30.ILC:5.1)).

**Multilevel optimization boundary.** First establish whether local optimization at one composition scale or scope degrades another declared composition scale or scope. This triage neither optimizes the architecture nor proves that one global function exists. A mathematical treatment needs a recoverable mapping between declared levels, scopes, scale windows or coarse-graining steps, with the distinctions preserved and lost for its use. Retain an adequate domain treatment directly. Use C.29 when formulation, transfer or reliance remains unresolved; its `MLU.Description@MultilevelLearningFrustration` form is optional unless the receiving interface requires it.

**Does an earlier constraint still matter?** A choice at one scale can affect which arrangements another part of the system can reach later. Identify what was constrained, when and where the effect could persist. Compare courses with and without that early constraint, starting from comparable conditions. After lifting it, give both the same subsequent opportunities. Compare the later differences with the variation seen when repeating the same treatment. If the paths still differ, find what carries the effect forward and whether the participants can change it. Distinguish a difference that lasts over the observed period from loss of every route to the required result. The latter calls for the argument in [§4](https://fpf.tools/C.30.ILC:4) over all the permitted continuations ([§5.1](https://fpf.tools/C.30.ILC:5.1)).

Conflicting structures can enter this lens only when each structure is assigned to a declared composition scale, scope, scale window, or coarse-graining step and the mapping identifies the interacting levels in the mathematical model. If scale window, RG relation, coarse-graining relation, preserved structure, lost structure, or conflict residual slope becomes an architecture scale-preference claim, use `C.31.ASAP` and use C.29 for any remaining mathematical formulation, transfer or reliance question.

If the practitioner needs to generate residual-reducing candidate architecture moves, apply `C.32.MLAO` for ways to reduce the loss across the affected scopes and `C.32` for the candidate palette. Use `A.19.CPM` for comparison under a declared comparator, `G.5` only when selected-set result declaration is current, and `C.11` when final local choice is current. For audience publication, use `E.17` for a source-backed face and return to source and `E.24.PUB` for the publication occurrence and audience availability. Use `C.32.PAD` when a project architecture decision is current.

Stop the C.30.ILC use at the residual and first admissible move. If the case is only a conflict between two selected structures with no recoverable assignment to different declared composition scales or scopes, keep it in `C.30`, `C.30.ASV`, `D.3`, `D.4`, `C.28`, evidence, assurance, or decision patterns as applicable.

**Stop condition.** Stop when the account names the residual and the first warranted move, including a supported conclusion that no architecture move is needed. The triage does not measure scale preference, generate candidate architectures, mediate ethical conflict, or select a decision. Apply a subject pattern only when making a claim of its kind:

| Claim kind being made | Subject pattern to apply |
|---|---|
| measurement or characteristic claim | `C.16` or the characteristic pattern that defines or constrains the characteristic under evaluation |
| scale window, RG relation, coarse-graining relation, preserved structure, lost structure, or conflict residual slope | `C.31.ASAP` for an architecture scale-preference claim; `C.29` for a remaining mathematical formulation, transfer or reliance question. |
| multilevel learning or frustration mathematical treatment with recoverable level or scale mapping | Retain an adequate domain result; use `C.29` for an unresolved formulation, transfer or reliance question, with its MLU form when needed. |
| candidate generation or residual-reducing candidate architecture moves | `C.32.MLAO` for alternatives that reduce the loss across the affected scopes; `C.32` for the candidate palette; `G.5` when selected-set result declaration is current; `E.17` for a source-backed publication face and source return and `E.24.PUB` for the publication occurrence and audience availability when publication is current; `C.11` when final local choice is current; `C.32.PAD` when a project architecture decision is current |
| final local choice | `C.11` |
| causal outcome claim | `C.28` |
| evidence or assurance | `A.10` for source recovery and bounded reliance; `G.6` for addressable provenance paths; `B.3` when a named assurance claim is current |
| ethical conflict description, mediation, or decision use | `D.3` for the ethical conflict description; `D.4` for mediation and decision use of that description |

**D.3 and D.4 boundary.** D.3 connects each ethical claim to the affected entity, relevant part–whole relation or other declared scope, value premise and any frame edition used, expected consequence, horizon, and evidence use or uncertainty when current, then states the tension among the sides. Identify the conflict-description episteme when the receiving use needs to cite or revise it. A D.4 use takes that description into mediation, refusal, evidence demand, causal return, assurance return, architecture return, accepted residual, or bounded decision use.

`C.30.ILC` handles architecture-specific recognition: whether the conflict or residual is borne by declared composition scales or declared scopes within a selected structure. Such a residual may concern allocation, interfaces, control rates, work reuse, evidence reuse, scale windows, or coarse-graining loss. Structural views may help describe the selected structure and locate the residual. `C.30.ILC` is a triage and architecture-move pattern, not an ethical mediation pattern.

**Which change does the conflict suggest?** Match the connection that limits the result to the first intervention worth investigating ([§5.3](https://fpf.tools/C.30.ILC:5.3)).

| Cue | Admissible architecture move | Non-admissible overread |
|---|---|---|
| Component optimization breaks integration | expose hidden coupling; add interface grammar; change allocation | Treat local performance as whole-holon adequacy. |
| Modularity reduces local work and increases exceptions | Use a covered exception, seek a decision about a proposed one, or revise the module boundary, work scope or evidence scope. | Treat a proposal as permission, or hide exceptions in an average with no declared scope, comparator and measurement basis. |
| Local autonomy conflicts with control scope | Check what the local agent can observe and affect before it must act. Consider changing control or allocation if the required coordination is missing (`C.30.LCA`). | Treat autonomy label as causal or safety proof. |
| Evidence reuse hides source loss | Recover what the new use needs or narrow reliance. For a subsequent use state when to return to the source. Use `A.10` for source recovery and bounded reliance, and `G.6` when the provenance path must remain addressable | Treat reused evidence as automatically valid in the wider scope. |
| A scale window changes the residual | Use `C.31.ASAP` for a preference over scale. Use `C.29` for a remaining formulation, transfer or reliance question. | Treat two observations as a universal scale law. |
| A frustration lens with recoverable level mapping or scale mapping makes candidate moves comparable | Resolve a remaining question of lens adequacy through `C.29`. Use `C.32.MLAO` and `C.32` when a residual-reducing candidate palette is current; use `G.5` only when selected-set result declaration is current | Treat an unassigned or same-scope structure conflict as RG mathematics or frustration mathematics, or treat a conflict across scales or scopes without a recoverable mapping as a global optimizer, proof, or selected architecture. |

A multilevel-learning or frustration treatment retains the relevant level, scope, scale-window or coarse-graining mapping and the distinctions it preserves or loses. Use C.29 for a remaining formulation, transfer or reliance question; an adequate domain result can finish without its record form.

