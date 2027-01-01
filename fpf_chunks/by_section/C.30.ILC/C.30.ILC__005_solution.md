---
chunk_kind: "child"
pattern_id: "C.30.ILC"
pattern_title: "Cross-Scope Architecture Residual Triage"
section_id: "C.30.ILC:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.ILC/C.30.ILC__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.30.ILC — Cross-Scope Architecture Residual Triage"
  - "C.30.ILC:4 — Solution"
line_start: 85895
line_end: 86034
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

1. **Recover the use and the scope of the decision.** What would each participant be able to do, with what result and under what conditions? Establish which results are sought together, which are alternatives and which situations the answer has to cover. Follow each result into the work it serves. Work out what each outcome still lets those affected do, including differences the same acceptance check would allow. Which comparisons follow from their stated purposes and constraints? Where possible, let those affected compare the outcomes themselves. Check any representative’s authority. Seek their judgement where the choice depends on it and preserve any right to take part or decide. If you cannot obtain a needed judgement, say what remains open. Distinguish what each prefers, what an applicable rule or agreement makes a condition of acceptance and what the designer expects to work. If a proposed test misses what matters in use, reconsider it with the recipient.
2. **Find what connects the results.** For each change follow the contribution that changes, through its interactions, to every affected use relevant to the decision. Ask in the other direction what each use depends on. Where the dependencies meet, identify the choice, limit or relation they share. In a composition, explain how the parts jointly produce the result at the scale of the whole. For a shared resource establish who can use how much of it and when. If the accounts only meet in a description, check how they relate in the proposed or operating arrangement itself.
3. **Work out what the arrangement permits.** Hold the relevant conditions fixed and compare the available choices. To show a trade-off, establish what improves and what deteriorates for the change in question. To show feasibility, give a way to obtain the whole combination. To rule it out, explain what blocks every way still open within the stated boundary. Test the full combination when several contributions depend on a common limit. Each pair can fit while their total exceeds it. If the choice can be revised as conditions vary, establish what the decision maker can learn in time. The ability to choose a different arrangement in each situation helps only when that choice is available.
4. **Locate what would have to change.** Which choices can be varied locally while the same arrangement of parts, interfaces and responsibilities remains in force? If one works, give its conditions. If a shared relation prevents the needed combination throughout that range, identify that relation and what a different arrangement would have to make possible. If a loss remains acceptable, give the grounds for retaining the arrangement. When evidence is incomplete, identify what could change the choice and the best warranted action in the meantime.

**Which decision deserves investigation?** Start with the uses whose failure matters most. For each, specify what happens, in which conditions, how the system should respond and how well. Follow one response back to the part, transfer or resource it requires. Look in the design for who could change that contribution, when and by what decision. If the component or connection has yet to be designed, identify the pending decision. Which alternatives would make each response depend on the same property? Vary the decision over feasible alternatives while keeping the other conditions comparable. Which change in the response follows, through which parts and interactions? If two important responses are sensitive to the same architectural property, examine them together. In ATAM a *tradeoff point* involves sensitivity of at least two different quality attributes to that property. Two scenarios for one attribute also warrant joint examination when the same choice affects both (§5.1). A qualitative argument may suffice to direct the investigation. If the choice is still open, identify what would make it consequential. For a claim about the effect of a particular change, establish the direction and extent of each effect. The responses can even improve together.

**Can both uses succeed together?** For each use, trace how a proposed decision would affect the response. Check which effects are indispensable and which limits govern acceptance. Rule out decisions that cannot deliver those effects within those limits. Keep a less attractive response in the comparison when it is still acceptable. If you start with a limit on the response, trace it back through the calculation or operation that produces it to a limit on the setting. When a setting must be chosen once for all uses, keep only the choices that work for every use. This is the intersection of the sets of choices for the individual uses. A choice you have yet to rule out can still need a feasibility check. For finitely many nonempty bounded intervals on one scale, take the greatest lower endpoint and the least upper endpoint. Check for an available setting between them, counting a boundary value only if every interval admits it. For other sets work directly with their intersection. When differences on this scale are meaningful, subtract the lower limit from the setting and the setting from the upper limit. Compare the margins for each use before and after the change. On an ordinal scale, check which settings still serve each use. If the limits themselves depend on the design, derive them again. To find how far you can move a setting, trace where either use first loses the effect it needs or crosses a limit. Where the effects change direction, retain all the admissible ranges.

Use the complete choice in this comparison. Two uses may admit the same setting only with incompatible decisions elsewhere. Keep those decisions with the setting until you know which can be made separately. Where a choice can wait, group the situations the decision maker will still be unable to distinguish then. Keep a choice that works throughout each group and check that the decision maker can recognise the group and carry out that choice in time. For a sequence of choices, work back to which earlier actions leave such a continuation after every outcome the guarantee covers. A common feasible choice supplies a way to meet the demands. An empty intersection rules out the alternatives covered by the argument. To rule out acting on further observations, look for cases that can [remain indistinguishable while action is still possible](https://fpf.tools/C.32.LCA:4.3) yet admit no common action. How could the decision maker recognise an opportunity in time? Could another permitted observation or earlier choice prevent that difficulty? What else could the participants change ([§5.1](https://fpf.tools/C.30.ILC:5.1))?

**Why start at that connection?** A particular choice can cause a loss even when the architecture permits a better choice. Suppose several results depend on one decision. Work back from each result. Which options would make that result impossible under the conditions of use? If this rules out every available option, identify what in the arrangement makes the decision common to all those uses or limits the options. If an option remains, work forward again. Can the contributors actually obtain all the results together with that choice and the means they share? Removing a single obstruction may only expose another one. Follow the proposed change back through the dependent uses before treating it as sufficient. If the obstruction was an assumption about use, resolve that question with the affected participants before redesigning the parts. If the connection is fixed but an intended result can change, show the conflict to those affected and find out which alternatives would still serve their purposes. For a binding limit, establish who, if anyone, can authorise a change and take the conflict to them if a revision is possible.

**Which conditions would have to change?** From the uses above, identify which conditions to test together and what each is meant to secure. They can specify which actions are allowed, which effects to obtain or which limits to respect. If you try treating a preference or a design assumption as a fixed limit, check whether any conflict you find persists without that assumption. For a finite list, establish that at least one course of action fits the background alone. Include shared resources and the need for one choice across cases participants cannot distinguish in time. Keep that background fixed. If nothing works with all these conditions in force, set one aside in the calculation. If the rest still rule out every course of action, leave it out. Otherwise put it back. Repeat for each condition. Dropping a condition leaves every previously feasible option available, so each condition you restored remains essential to this conflict. You now have a set in which the conditions cannot all be met, but dropping any one lets you meet the rest. This calculation leaves agreements in force.

Every repair that keeps the background must relax at least one condition in that set. It may have to resolve other conflicts too. If all the conditions must stand, which relation in the background could give the participants a choice they lack? After any proposed change, test the whole combination again. Restore the conditions you set aside to locate the conflict, allowing for any changes the parties have authorised. If you know only that one attempt failed, find what would show whether another is possible before relying on that argument ([§5.1](https://fpf.tools/C.30.ILC:5.1), [§5.3](https://fpf.tools/C.30.ILC:5.3)).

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

To interpret a proposed split, identify what the source would separate, such as parts, operations, records or rates. Find the rule that would place each on one side or the other. Try it on a case near the boundary or one that could be assigned either way. Check what the split would let the participants do differently.

**When does the remaining loss call for an architectural change?** A conflict is architecture-shaping only when the account identifies the declared composition scales or declared scopes, the selected structure or structure kind that carries them, and the conflict carrier: constraint, objective, admissibility condition, tempo, resource allocation, information-transfer relation, or condition for relying on the result. A failed repair can locate a loss worth investigating. To show that the recipient cannot achieve the intended result without changing the arrangement, identify what blocks every eligible local choice (§4). A change may still be preferable on cost or other grounds when a local repair works. Complexity-growth pressure is only a candidate reason to add, split, mediate, or stabilize structure when that change is expected to reduce the residual enough to justify the new cost and its own residue.

Identify the constraints whose combination matters, their connections and what their sources establish. When different models group the arrangements differently, check whether the apparently conflicting conditions can occur together in the use under inquiry. For separate summaries, look for common jobs, dates or configurations in the underlying records. Check that each match refers to the same occasion. If you cannot recover the pairs, try other pairings consistent with the totals and what is known about the work. Check that at least one pairing is possible. If none fits, resolve the discrepancy in the records or assumptions first. Infer incompatibility from the summaries only if every admissible pairing rules out the required combination. The loss of that relation can itself answer a question about the descriptions.

For a necessary exchange, work forward from when the sender could start and back from when the recipient could still use the result. Use the same event for both comparisons, such as the moment the recipient can act on the message. Find a time before which delivery in usable form is impossible and a time after which it would be too late. If the first limit is later than the second, the exchange cannot work. Where the limits coincide, is there one course of events on which delivery in usable form is possible at that instant and still leaves the recipient time to act? Check whether each condition includes the boundary. Even when the bounds leave room, look for one realizable course meeting both conditions. To explain an actual failure, establish which events occurred and how they prevented the required result. To attribute a change in frequency to the proposed cause, compare the outcomes under the relevant conditions ([C.28](https://fpf.tools/C.28:4), [§5.1](https://fpf.tools/C.30.ILC:5.1)).

**Multilevel optimization boundary.** Identify what improves for one part or use and what could get worse for another or for the whole. Compare the effects under the same operating conditions. You can discover a conflict before you know which design to prefer or whether one objective will serve all the participants. Trace how the model relates the scales or uses (§2). Check what you can establish for one from results for the other and what remains open. If you group detailed states in a model, compare states in the same group. Vary what the grouping leaves open, keeping to possible combinations. Could the parts still meet their limits together? If the answer differs, look for the missing fact in the arrangement itself. For a shared limit at each instant, recover which contributions could coincide (§5.3). If the answer is the same throughout each group, explain why and show how to obtain it from the grouped data (C.29.1 §4.4). Retain an adequate domain treatment directly. Use C.29 when formulation, transfer or reliance remains unresolved; its `MLU.Description@MultilevelLearningFrustration` form is optional unless the receiving interface requires it.

**Does an earlier constraint still matter?** A choice at one scale can affect which arrangements another part of the system can reach later. Identify what was constrained, when and where the effect could persist. Compare courses with and without that early constraint, starting from comparable conditions. When the restriction ends, keep every difference that could still affect the work, even one that matters only on a later failure or revision. Include retained settings, who can change them and what each participant can tell in time. If the same settings are reachable either way, can the team still [obtain the right one for each request](https://fpf.tools/C.32.LCA:4.4.2) without knowing the request in advance? Apply the same subsequent rules and external opportunities to each resulting state. Follow the permitted continuations to the outcome in question. If all later possibilities depend only on this state and the subsequent rules and opportunities, equal states give the same possibilities. Different states may still allow the same outcome. To establish an effect on the work, compare with what would have happened without that constraint under the relevant conditions ([C.28 §4.4](https://fpf.tools/C.28:4.4)). For repeated work, compare the later differences with the variation in records of repetitions under the same treatment where that variation matters. If the paths still differ, find what carries the effect forward and whether the participants can change it. Distinguish a difference that lasts over the observed period from loss of every route to the required result. The latter calls for the argument in [§4](https://fpf.tools/C.30.ILC:4) over all the permitted continuations ([§5.1](https://fpf.tools/C.30.ILC:5.1)).

To represent a conflict in a multilevel model, locate each structure in the work. Specify which part or whole, scope of use, range of scales or step in grouping it concerns. Show how the interaction there enters the terms that connect levels of the mathematical model. Use `C.31.ASAP` when arguing from this analysis that one architecture is preferable at a given scale or over a range of scales. The argument might hinge on the range of scales, an RG or coarse-graining relation, what you can still infer after grouping or what the grouping hides, or the rate at which a loss changes with scale. Use C.29 for any remaining mathematical formulation, transfer or reliance question.

If the practitioner needs to generate residual-reducing candidate architecture moves, apply `C.32.MLAO` for ways to reduce the loss across the affected scopes and `C.32` for the candidate palette. Use `A.19.CPM` for comparison under a declared comparator, `G.5` only when selected-set result declaration is current, and `C.11` when final local choice is current. For audience publication, use `E.17` for a source-backed face and return to source and `E.24.PUB` for the publication occurrence and audience availability. Use `C.32.PAD` when a project architecture decision is current.

Stop the C.30.ILC use at the residual and first admissible move. If the case is only a conflict between two selected structures with no recoverable assignment to different declared composition scales or scopes, keep it in `C.30`, `C.30.ASV`, `D.3`, `D.4`, `C.28`, evidence, assurance, or decision patterns as applicable.

**Stop condition.** Stop when the account names the residual and the first warranted move, including a supported conclusion that no architecture move is needed. The triage does not measure scale preference, generate candidate architectures, mediate ethical conflict, or select a decision. Apply a subject pattern only when making a claim of its kind:

| Claim kind being made | Subject pattern to apply |
|---|---|
| measurement or characteristic claim | `C.16` or the characteristic pattern that defines or constrains the characteristic under evaluation |
| range of scales, RG or coarse-graining relation, what can still be determined after grouping, what remains open, or slope of the remaining loss against scale | `C.31.ASAP` for an architecture scale-preference claim; `C.29` for a remaining mathematical formulation, transfer or reliance question. |
| multilevel learning or frustration mathematical treatment with recoverable level or scale mapping | Retain an adequate domain result; use `C.29` for an unresolved formulation, transfer or reliance question, with its MLU form when needed. |
| candidate generation or residual-reducing candidate architecture moves | `C.32.MLAO` for alternatives that reduce the loss across the affected scopes; `C.32` for the candidate palette; `G.5` when selected-set result declaration is current; `E.17` for a source-backed publication face and source return and `E.24.PUB` for the publication occurrence and audience availability when publication is current; `C.11` when final local choice is current; `C.32.PAD` when a project architecture decision is current |
| final local choice | `C.11` |
| causal outcome claim | `C.28` |
| evidence or assurance | `A.10` for source recovery and bounded reliance; `G.6` for addressable provenance paths; `B.3` when a named assurance claim is current |
| ethical conflict description, mediation, or decision use | `D.3` for the ethical conflict description; `D.4` for mediation and decision use of that description |

**D.3 and D.4 boundary.** D.3 connects each ethical claim to the affected entity, relevant part–whole relation or other declared scope, value premise and any frame edition used, expected consequence, horizon, and evidence use or uncertainty when current, then states the tension among the sides. Identify the conflict-description episteme when the receiving use needs to cite or revise it. A D.4 use takes that description into mediation, refusal, evidence demand, causal return, assurance return, architecture return, accepted residual, or bounded decision use.

`C.30.ILC` handles architecture-specific recognition: whether the conflict or residual is borne by declared composition scales or declared scopes within a selected structure. Such a residual may concern allocation, interfaces, control rates, work reuse, evidence reuse, scale windows, or coarse-graining loss. Structural views may help describe the selected structure and locate the residual. `C.30.ILC` is a triage and architecture-move pattern, not an ethical mediation pattern.

**Which change does the conflict suggest?** Trace each result back to the choices that could still secure it (§4). If a local choice meets all the demands together, consider it first. Otherwise check what the shared connection rules out before proposing to change it ([§5.3](https://fpf.tools/C.30.ILC:5.3)).

| Cue | Admissible architecture move | Non-admissible overread |
|---|---|---|
| Component optimization breaks integration | expose hidden coupling; add interface grammar; change allocation | Treat local performance as whole-holon adequacy. |
| Modularity reduces local work and increases exceptions | Use a covered exception, seek a decision about a proposed one, or revise the module boundary, work scope or evidence scope. | Treat a proposal as permission, or hide exceptions in an average with no declared scope, comparator and measurement basis. |
| Local autonomy conflicts with control scope | Check what the local agent can observe and affect before it must act. Consider changing control or allocation if the required coordination is missing (`C.30.LCA`). | Treat autonomy label as causal or safety proof. |
| Evidence reuse hides source loss | Recover what the new use needs or narrow reliance. For a subsequent use state when to return to the source. Use `A.10` for source recovery and bounded reliance, and `G.6` when the provenance path must remain addressable | Treat reused evidence as automatically valid in the wider scope. |
| A scale window changes the residual | Use `C.31.ASAP` to compare architectures over that range. Use `C.29` for a remaining formulation, transfer or reliance question. | Treat two observations as a universal scale law. |
| A frustration lens with recoverable level mapping or scale mapping makes candidate moves comparable | Resolve a remaining question of lens adequacy through `C.29`. Use `C.32.MLAO` and `C.32` when a residual-reducing candidate palette is current; use `G.5` only when selected-set result declaration is current | Treat an unassigned or same-scope structure conflict as RG mathematics or frustration mathematics, or treat a conflict across scales or scopes without a recoverable mapping as a global optimizer, proof, or selected architecture. |

For a multilevel-learning or frustration model, specify how each variable and interaction corresponds to the parts, their uses and the ranges of scales at issue. At each transfer between scales or uses, including any change of grouping, establish what the recipient can still decide or infer and which differences could escape observation. Use C.29 for a remaining formulation, transfer or reliance question; an adequate domain result can finish without its record form.

