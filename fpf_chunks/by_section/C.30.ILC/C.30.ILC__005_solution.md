---
chunk_kind: "child"
pattern_id: "C.30.ILC"
pattern_title: "Cross-Scope Architecture Residual Triage"
section_id: "C.30.ILC:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.ILC/C.30.ILC__005_solution.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "C.30.ILC — Cross-Scope Architecture Residual Triage"
  - "C.30.ILC:4 — Solution"
line_start: 79753
line_end: 79886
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

**Why start at that connection?** A particular choice can cause a loss even when the architecture permits a better choice. Suppose several results depend on one decision. Work back from each result. Which options would make that result impossible under the conditions of use? If this rules out every available option, identify what in the arrangement makes the decision common to all those uses or limits the options. If an option remains, work forward again. Can the contributors actually obtain all the results together with that choice and the means they share? Removing a single obstruction may only expose another one. Follow the proposed change back through the dependent uses before treating it as sufficient. If the obstruction was an assumption about use, resolve that question with the affected participants before redesigning the parts. If the connection is fixed and the result is negotiable, take the incompatibility to whoever can revise the agreement.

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

**Layer, level, tier, stack, and declared-scope labels.** Use `declaredHolonScaleRefs` for the named parts and wholes. State the kind of holon and what each constituent belongs to. Use `declaredScopeRefs` to say where each condition applies, as with the two uses of the log. A practitioner’s “system level” may refer to the cell as a whole or to a decision entrusted to the cell operator. Which fact matters to the proposed change? For control functions, ranges of operation and other scopes see C.30.STRAT:4.2.

For Work, check which actions actually formed part of the occurrence. An inspection may belong to a delivery even when it finished before packing began. An inspection for another order can compete for the same inspector during packing.

**An application to method design.** The evidence available to a method depends on what its evidence selection submethod admits. Take a method for reconstructing how a community chose among variants of a practice. One of its submethods selects the evidence. Suppose it admits only the inventor’s account. In a community that chose by comparing results after the inventor left, only the groups’ records preserve the reasons for the choice. Improving the transcription of the inventor’s account leaves the decisive evidence out. Change the selection rule to admit records of the comparison and check which variants the groups actually considered. Revising the rule in a handbook changes the description. The investigation gains access to the evidence when the investigator applies the rule and obtains the records.

**Reading existing architecture records.** Read the previous field `declaredCompositionScaleRefs` as `declaredHolonScaleRefs`. The individual reference and type `declaredCompositionScaleRef` and `DeclaredCompositionScaleRef` correspond to `declaredHolonScaleRef` and `DeclaredHolonScaleRef`. The System-specific forms `declaredSystemCompositionScaleRef` and `DeclaredSystemCompositionScaleRef` correspond to `declaredSystemHolonScaleRef` and `DeclaredSystemHolonScaleRef`. The old actions `splitDeclaredCompositionScale` / `mergeDeclaredCompositionScale` and `splitDeclaredSystemCompositionScale` / `mergeDeclaredSystemCompositionScale` have the same meanings as `splitDeclaredHolonScale` / `mergeDeclaredHolonScale` and `splitDeclaredSystemHolonScale` / `mergeDeclaredSystemHolonScale`, respectively. A saved record with these fields keeps its references to the same parts or wholes. In a saved record, check the scope and source behind an earlier `AssuranceRequirementRef` before using it as an `AssuranceConditionRef`. For an older `acceptBoundedException` entry, consult the decision or standing rule to learn whether the exception took effect. Keep its status open if that basis is missing.

For a source label such as layer, level, tier or stack, identify the scopes involved and where their conditions conflict. A control-layer reference can name the decisions sharing a responsibility. A holon-scale reference locates a constituent or a whole. Grinding and packing may compete for the same power supply even when neither controls the other. Use the applicable declared scopes, including `OtherDeclaredScopeRef` for a functional grouping when needed. If hiding a drawing layer concealed an annotation needed to read the design, restore its visibility for that use. To change the equipment itself, identify what that change would make possible in use, maintenance or another affected activity.

A move such as `splitDeclaredHolonScale`, `splitDeclaredScope`, or, when System composition is at issue, `splitDeclaredSystemHolonScale` is admissible only when the affected composition scale, scope, selected structure, System constituent or encompassing System, aggregation scope, control layer, organization scope, work scope, evidence scope, system scope, environment scope, rate band, scale window, publication section, or source-return condition is named.

Recover which structure, System composition or rate band the source refers to and what separates its members.

**When does the remaining loss call for an architectural change?** A conflict is architecture-shaping only when the account identifies the declared composition scales or declared scopes, the selected structure or structure kind that carries them, and the conflict carrier: constraint, objective, admissibility condition, tempo, resource allocation, information-transfer relation, or condition for relying on the result. A failed repair can locate a loss worth investigating. To show that meeting the requirement demands a change to the arrangement, identify what blocks every eligible local choice (§4). A change may still be preferable on cost or other grounds when a local repair works. Complexity-growth pressure is only a candidate reason to add, split, mediate, or stabilize structure when that change is expected to reduce the residual enough to justify the new cost and its own residue.

Identify the constraints whose combination matters, their connections and what their sources establish. When different models group the arrangements differently, check whether the apparently conflicting conditions can occur together in the use under inquiry. If separate summaries lost their pairing, restore the joint constraint before attributing a conflict to the architecture. The loss of that relation can itself answer a question about the descriptions. If an exchange can return an acknowledgement no earlier than 10 seconds after a request and the receiver accepts it only within 5 seconds of that same request, the design cannot complete that exchange as specified. The two bounds already settle the design decision. To attribute a particular cell stop to this conflict, establish which request was outstanding at the deadline, whether a reply had arrived by then and which rule actually stopped the cell. A competing explanation matters when it changes the causal account or the action the recipient needs. Apply C.28 when attributing a change in the rate of stops across jobs to the retuning.

**Multilevel optimization boundary.** First establish whether local optimization at one composition scale or scope degrades another declared composition scale or scope. This triage neither optimizes the architecture nor proves that one global function exists. A mathematical treatment needs a recoverable mapping between declared levels, scopes, scale windows or coarse-graining steps, with the distinctions preserved and lost for its use. Retain an adequate domain treatment directly. Use C.29 when formulation, transfer or reliance remains unresolved; its `MLU.Description@MultilevelLearningFrustration` form is optional unless the receiving interface requires it.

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

**Architecture-move examples.**

| Cue | Admissible architecture move | Non-admissible overread |
|---|---|---|
| Component optimization breaks integration | expose hidden coupling; add interface grammar; change allocation | Treat local performance as whole-holon adequacy. |
| Modularity reduces local work and increases exceptions | Use a covered exception, seek a decision about a proposed one, or revise the module boundary, work scope or evidence scope. | Treat a proposal as permission, or hide exceptions in an average with no declared scope, comparator and measurement basis. |
| Local autonomy conflicts with control scope | Check what the local agent can observe and affect before it must act. Consider changing control or allocation if the required coordination is missing (`C.30.LCA`). | Treat autonomy label as causal or safety proof. |
| Evidence reuse hides source loss | Recover what the new use needs or narrow reliance. For a subsequent use state when to return to the source. Use `A.10` for source recovery and bounded reliance, and `G.6` when the provenance path must remain addressable | Treat reused evidence as automatically valid in the wider scope. |
| A scale window changes the residual | Use `C.31.ASAP` for a preference over scale. Use `C.29` for a remaining formulation, transfer or reliance question. | Treat two observations as a universal scale law. |
| A frustration lens with recoverable level mapping or scale mapping makes candidate moves comparable | Resolve a remaining question of lens adequacy through `C.29`. Use `C.32.MLAO` and `C.32` when a residual-reducing candidate palette is current; use `G.5` only when selected-set result declaration is current | Treat an unassigned or same-scope structure conflict as RG mathematics or frustration mathematics, or treat a conflict across scales or scopes without a recoverable mapping as a global optimizer, proof, or selected architecture. |

**Worked slice A — clean module layout, bad flow.** A team redraws its module boundaries and reports more order-to-cash exceptions. For the proposed layout, trace one eligible order through the required handoffs and identify any new transfer the design imposes. For the current workflow, compare the handoffs actually used for comparable orders before and after the change. The redrawn boundaries may simply expose transfers that already occurred. A new transfer can justify inspecting its interface. Attributing the rise in exceptions to that transfer requires comparing its effects under the relevant conditions. Use C.30.TFS-REL for the flow and C.16 for the exception measure. Suppose an order specification permits an alternate handoff for returns under a stated amount. A qualifying return can use it under that rule. If another order requires the customer’s agreement to the change, the team can explain the delay and request the exception. The original handoff stays due until the agreement takes effect.

**Worked slice B - AI agent control conflict.** An agent pursuing a local objective enters a mode the supervisor has prohibited. Could a local rule have prevented the violation? Use the information available to the agent before it acts. If it can exclude that mode and still do the required work, check that repair. If two situations still indistinguishable by the time it must act, even with the local checks available, require incompatible actions, even perfect local optimization cannot meet both demands. Investigate an earlier signal, a change to who chooses or a revision of the requirements (§4, `C.30.LCA`). Establish safety, causality and gate decisions separately.

**Worked slice C - evidence scope residue.** A reusable certification evidence set removes repeated evidence work for several product variants, but one variant has a hidden environment difference. `C.30.ILC` names the work scope or evidence scope and source-return condition. The practitioner uses `A.10` for source recovery and bounded reliance, and `G.6` when the provenance path must remain addressable. Check what the applicable certification rule accepts as evidence for that variant.

**Worked slice D - frustration residual before synthesis.** Several decompositions reduce local module work but each creates a different integration, control-rate, or evidence-reuse residual in another declared scope. `C.30.ILC` records the residuals and first architecture moves. If the team needs a residual-reducing candidate palette, stop the C.30.ILC use and apply `C.32.MLAO` for the residual-reducing frame and `C.32` for the candidate palette. Use `G.5` only when the palette or retained set must be declared as a selected-set result for downstream use.

A multilevel-learning or frustration treatment retains the relevant level, scope, scale-window or coarse-graining mapping and the distinctions it preserves or loses. Use C.29 for a remaining formulation, transfer or reliance question; an adequate domain result can finish without its record form.

