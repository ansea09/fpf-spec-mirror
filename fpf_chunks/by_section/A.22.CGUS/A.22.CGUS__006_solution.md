---
chunk_kind: "child"
pattern_id: "A.22.CGUS"
pattern_title: "Which Continuations Are Available? — Constraint-Governed Unfolding Structure (CGUS)"
section_id: "A.22.CGUS:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.22.CGUS/A.22.CGUS__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.22.CGUS — Which Continuations Are Available? — Constraint-Governed Unfolding Structure (CGUS)"
  - "A.22.CGUS:4 — Solution"
line_start: 46738
line_end: 46895
dependencies:
  - "A.10"
  - "A.15"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.3"
  - "A.6.5"
  - "A.6.P"
  - "B.3"
  - "C.29"
  - "C.30"
  - "C.32"
  - "C.32.P2S"
  - "C.33"
  - "C.35"
  - "E.11"
  - "E.17"
  - "E.18"
  - "E.18.1"
  - "E.18.3"
  - "E.18.NET"
  - "E.23"
  - "E.24.PUB"
  - "F.17"
  - "F.18"
  - "F.9"
  - "G.11"
keywords:
---

### A.22.CGUS:4 - Solution

#### A.22.CGUS:4.1 - Ordinary branch

Decide what would let this recipient act or answer. Does the recipient need to know that a continuation exists, identify one, have a way to take it or recover the complete set?

1. State the question, the relevant case and time, and the range of results and circumstances it covers. For a decision someone must make, establish who can decide and by when. A question about whether a continuation exists can already have an answer even if no chooser has been designated.
2. For a specified move, take it as the candidate. When finding a way forward is your task, work back from the result each move must make possible. Take a contribution the result requires. Compare that need with what the available performers can supply in time with the methods and equipment they can use. Where none suffices, try combining what they provide or changing a step that falls short. To find another way, vary the source, timing, actor or arrangement. Check which choices or effects differ under the constraints and follow the change into the rest of the work. If the final choice depends on information still to come, try a first move that keeps a usable continuation open in each case. Find when a switch would still leave time to finish, including whether the boundary counts. Check what remains possible if the information never arrives. Where the route leaves a choice, establish who can choose and which information will be available in time. A continuation can also be fixed by its conditions or a schedule.
3. State what must hold for each continuation on which the answer relies. Retain the distinctions that change availability or the grounds the recipient must explain, including dependencies between constituent actions under §4.1.1.
4. Apply the conditions to the facts for this case and window. For a guaranteed choice, group the cases by what the chooser can tell in time. Within each group rule out actions that fail in even one case. Try one surviving action per group. At later choices regroup the cases using what the next chooser can tell then, even if no new information arrives. If the resulting choices fail, revisit the earlier ones. Check that the choices work together (§4.1.1, C.39 §4.3.4.9). To test a proposed rule, look for a reachable case where its prescribed continuation is blocked. For a promise to finish, also exclude reachable courses under the rule that never deliver or deliver too late. To build such a rule in a finite setting, try working back from acceptable finishes. Start with an empty list. When the full situation is known and determines all possible moves and outcomes, add situations from which an available move has at least one possible outcome and every outcome finishes acceptably or reaches a situation already on the list. Repeat until nothing can be added. Count stalls and failures among the outcomes. Keep the move that earned each addition. Every unfinished step then leads to an earlier addition. For the conditions on progress, including choices you owe others and readiness to start again, see [C.39 §4.3.4.17](https://fpf.tools/C.39:4.3.4.17). A common bound may settle a whole range. Check that the chooser can compute the response from what is available then (A.3.1.QM:4.1.1).
5. Return the conclusion requested. For an identified candidate, give `available`, `blocked` or `unknown` with its grounds. One enabled candidate suffices to establish existence. A rule may also establish existence without identifying the same available action in every case. For a complete set, justify that the candidates or the generating rule cover every admissible continuation and determine which satisfy the conditions. Report a partial set or the outstanding distinction where the grounds fall short. An evaluation error retains its own status.

See §5 for a comparison where a known obstacle rules out one alternative and a missing relation leaves another open.

In a comparison, keep each alternative in scope and its result recoverable. If you send a comparison card separately, include the applicable rules or provide access to them. For reconsideration or later comparison, keep the rules, facts and result together or retrievable. Use §4.2 for claims about CGUS identity or membership.

##### A.22.CGUS:4.1.1 - Conditions through constituent and encompassing work

When a continuation is a way of performing work, recover the constituent–whole relations in the relevant Method and Work structures that can change availability. For a design, work back from what the encompassing undertaking must supply to the constituent actions and their conditions. For an occurrence, recover what encompassing work was actually performed through those actions. B.1.5.EW supplies that recovery; knowing a Method's description does not supply the capability or resources to perform it.

Check conditions at entry, during combined performance and at the point of use. Can the performers coordinate individually possible actions with the resources they share? For a guarantee when they decide separately, group cases for **each** participant by what that participant can tell in time. Try choosing one contribution per group. Together the choices have to work in every possible case (C.32.LCA §4.4). A reviewer with all the reports may find a solution in each case even when no such local rules work.

Failure of a necessary condition blocks that continuation. A missing fact leaves it unknown if the answer turns on that fact. Identify whose capability under which conditions is needed (A.2.2). Obtaining help or changing the arrangement may itself be a continuation. Can the performer secure that support in time?

In the formal branch, express these dependencies with the existing constituents, selected relations, applied constraints and continuation judgements. A temporal edge alone cannot express that one action constitutes part of another ongoing work. Nor does a nested flow position establish Method or Work parthood. A diagram may show the relations together when their meanings remain recoverable. See §5.1 for a constituent performance during another action.

A constituent's postcondition supports the encompassing conclusion only through the relevant composition and result-use conditions. An expected postcondition is not an observed result. If the displayed account omits conditions needed to perform the whole, state the narrower question it answers. A constituent hierarchy without potential alternatives does not require CGUS qualification.

#### A.22.CGUS:4.2 - Formal qualification branch

Use the four A.22 discriminators to identify one `U.Structure`:

- its constituent references;
- the obtaining relation occurrences it selects;
- the applied constraint claims;
- the named selection-use frame: the question, admissible conclusion or action, and stop or return condition. Any optional explanatory overread follows F.19:4 and remains outside the identity basis.

CGUS membership adds locally declared loci and bindings that expose how those constituents matter to the unfolding question. The selected relations and constraints must define at least two potential continuation candidates across allowed cases. The current continuation result, a description, or a publication field adds no structure-identity discriminator.

```text
selectedCGUSRef: one A.22 U.Structure
A22IdentityBasis:
  selectedConstituentRefs[]
  selectedObtainingRelationOccurrenceRefs[]
  appliedConstraintClaimRefs[]
  namedSelectionUseFrame:
    questionOrAction: selection question
    admissibleAction
    stopOrReturnCondition
forbiddenOverread?: optional explanation outside A22IdentityBasis
constraintGovernedProfileBasis:
  locusBindingRows[]:
    locusRef: <selectedCGUSRef, locusId>
    locusMeaning: why this constituent matters to this question
    selectedConstituentRef
  potentialContinuationRows[2..*]:
    continuationCandidateRef
    constrainingRelationOccurrenceRefs[]
    appliedConstraintClaimRefs[]
```

`forbiddenOverread?` and `groundedForbiddenOverread?` name the same optional explanation. Use F.19:4's plausible-reader test to decide whether it is useful here.

A CGUS locus belongs to this structure, not to a reusable relation declaration:

```text
CGUSLocusRef := <selectedCGUSRef, locusId>
CGUSLocusBinding := <selectedCGUSRef, locusId, locusMeaning, selectedConstituentRef>
```

The constituent must already belong to the A.22 identity basis. A locus binding neither changes that constituent's kind nor creates a relation. Do not use an A.6.5 `SlotSpec` as a free-standing structure position.

When replay must identify one participant in a relation occurrence, retain the relation definition, the occurrence, the participant order, and the participant binding:

```text
RelationParticipantLocator := <relationDefinitionRef, relationOccurrenceRef, participantOrder, participantRef, relationSignatureRef?, slotSpecRef?>
```

Add a `RelationSignature` and its declaration-local `SlotSpec` together only when an existing reusable declaration is needed for replay. Neither declaration value substitutes for the obtaining occurrence. The CGUS has no ambient context field.

For a finding about one candidate, evaluate its condition. For a current-set result, establish the range of candidate continuations and which of them satisfy their conditions in this case. An immediate local use may keep the following values in the explanation; persistence or replay may place them in an ordinary C.2.1 result episteme.
```text
ContinuationJudgementResult:
  selectedCGUSRef
  continuationCandidateRef
  basisRows[]:
    basisKind: conditionEvaluation | obtainingRelation
    conditionEvaluation?:
      conditionPredicateOrTestRef
      applicabilityResult
      caseInputRefs[]
      currentFactOrEvidenceRefs[]
      requiredPolarity
      observedOutcome: satisfied | notSatisfied | unknown | error
    obtainingRelation?:
      relationDefinitionRef
      relationOccurrenceRef
      participantRefsInPredicateOrder[]
      currentFactOrEvidenceRefs[]
    dependentSelectedRelationOccurrenceRefs[]
  qualificationWindow
  result: enabled | disabled | unknown | error
  reason

CurrentContinuationSetResult:
  selectedCGUSRef
  caseInputRefs[]
  qualificationWindow
  judgementResultRefs[]
  enabledContinuationCandidateRefs[]
  disabledContinuationCandidateRefs[]
  unknownContinuationCandidateRefs[]
  errorContinuationCandidateRefs[]
  stopOrNextAction
  recheckConditions[]
```

A claim reference identifies the claim being applied; it does not show that the test applies or that its condition is satisfied. An obtaining relation is not a condition claim. Keep these two basis branches distinct and derive the case result only from completed judgements. Apply the candidate’s condition logic: for example, one false required conjunct can establish `disabled` despite another unknown conjunct. Retain that unknown basis value; it is not thereby satisfied. An evaluation failure yields `error` under the applicable test, not an invented fact about the candidate.

An empty list of known enabled candidates need not settle existence. A rule can ensure at least one continuation in every case without identifying any single continuation available in them all (§4.1). Keep the covering rule or evidence with the existence finding. To report that no continuation is available, rule out the entire range.

#### A.22.CGUS:4.3 - Four separate decisions

| Question | What would establish the result? | What to do if the grounds fall short |
| --- | --- | --- |
| A.22 identity and CGUS membership | The four A.22 discriminators identify one structure; its local loci, relations, and constraints define at least two potential continuations across allowed cases. | Name the missing discriminator, binding, relation, constraint, or candidate. Keep the artifact as an explanation. |
| Continuation result for this case | Each candidate retains its condition-evaluation and obtaining-relation basis rows as applicable. A condition-evaluation row keeps the test, applicability, inputs, required polarity, and observed outcome; an obtaining-relation row keeps the definition, occurrence, and ordered participants. Keep the relevant facts or evidence, time window, and an `enabled`, `disabled`, `unknown`, or `error` result. | Mark the affected candidate unknown when the gap prevents deciding its condition; retain an independently established disabled result. Do not revoke an independently established structure. |
| Description or demonstrative-slice adequacy | The description says what it shows and omits for its declared use. Use C.33 only when a carrier's loss affects a declared architecture use within C.33's scope. | Narrow or correct the description. Missing publication or loss material does not deny the structure. |
| A stronger neighboring claim | The method, Work, evidence, assurance, gate, architecture, publication, currentness, or mathematical claim passes its own definition or test. | Stop only that stronger use and name its missing rule or basis. |

Potential branches and joins remain part of the structure even when the present case enables one or none. A linear teaching slice neither removes the other topology nor fixes the order of performed Work.

#### A.22.CGUS:4.4 - Explanations, descriptions, and the non-workflow boundary

An ordinary explanation keeps the subject designated by its claims. When its episteme identity matters, recover that independently identified `EntityOfConcern` under C.2.1. It may already be an A.22 structure whose CGUS membership is unresolved. An assertion of CGUS membership still requires its qualification basis.

After qualification, a whole-structure description may describe loci, bindings, relations, constraints, potential branches, case results, and relevant omissions. A separate demonstrative slice may show one traversal for a declared teaching or comparison use. That slice is a C.2.1 episteme: its claim content, the qualified CGUS as `EntityOfConcern`, and its effective reference scheme jointly recover its identity. `DemonstrativeUnfoldingSlice@Context` is readable lineage for this possibility, not a `U.Kind` or a slice by itself. The slice neither creates nor reidentifies the structure. Use C.33 only when hidden or lost structure in its carrier matters to a declared architecture use within C.33's scope.

Where a slice shows one selected pattern use, it may recall the difficulty through the pattern's `Problem frame` or `Problem`, or recall the way of addressing it through the `Solution`. To show that same use in either form, preserve the selected pattern, working subject and question or proposed use, current conditions, expected result, stop or continuation, and relevant locus bindings. Changing between those formulations changes only the description when the selected pattern use and the qualified structure remain the same. A.22 structure identity still depends on its constituents, selected obtaining relations, applied constraints and named selection-use frame; CGUS membership additionally depends on its locus bindings and at least two potential continuations. Question or action labels establish neither. When teaching how to find a continuation, show how to work back from what is needed and forward from what is available (§4.1). A reminder can point back to a method already taught. To check what the explanation supplies, derive a way to propose a continuation from the task, the explanation and the learner’s starting knowledge (§4.1). To judge whether the learner proposed one independently, look for their work before a hint. If that ability is still in question and matters to the next decision, give the task and available facts first. Obtain the learner’s attempt before naming a promising contribution or showing the derivation.

Displayed words such as *move*, *next*, and *path* remain ordinary language unless a stronger claim requires another kind. A proposed action, a plan item, a `U.WorkPlan`, dated `U.Work`, and an actual `U.Transformation` are different values. Use `E.10.MOVE`, A.15, and A.3 only when that distinction changes the claim; a display performs and authorizes nothing.

For a transformation-flow use, apply `E.18.3`. It owns the choice among one TFS, one parent-relative `SubflowRef`, or an E.18.NET network and the corresponding position and demonstration locators. CGUS keeps only its local locus bindings and potential topology; it does not copy the network's members, positions, valuations, Work, transformations, or tags.

Cite another pattern only when its content supplies a needed definition, constraint, test, method, evidence rule, or assurance rule. For example, use C.30 for an architecture claim and C.32 for architecture-candidate synthesis, E.23 for repeated quality improvement under a declared evaluation, G.11 for source currentness, C.29 for a mathematical-lens claim, A.10 when the source-to-use account is implicit or must remain replayable, or B.3 for a named assurance claim.

If a durable name or a relation between local senses is the question, use F.17, F.18, or F.9 after the value has been recovered. Do not copy their naming or Bridge procedures into this pattern. Entry cards and publication faces remain under E.11 and E.17.

#### A.22.CGUS:4.5 - Replay and change localization

**What changed?** Recheck identity if a constituent, selected relation occurrence, applied constraint or use frame changed. Recheck membership if a locus binding or potential continuation changed. For a new fact, test result, evidence item or time window, replay the affected judgements and current set from their basis rows (CC-CGUS-4). For a changed omission, reconsider the use of the description. Check a changed neighboring claim under its own pattern.

**What will lifting a restriction make possible?** Follow the restriction back through tests, instructions and the means of producing proposals. Locate the earliest choice it could affect, including whether anyone would start. Recover what the proposer had to work with then. Vary what the restriction used to exclude. Check what could now be proposed or admitted and follow it through the remaining constraints. For a prediction under current conditions, update the inputs as well. A newly feasible proposal may never have been submitted. A complete list of submissions can omit proposals withheld during generation. For successive decisions to pass a proposal unchanged or stop it, [C.40 §4.2.1](https://fpf.tools/C.40:4.2.1) shows which answers can be inferred and which to obtain before losing access. For a change in restrictions on the proposed action see [A.21 §4.6](https://fpf.tools/A.21:4.6).

If the only change is to relax a necessary condition, each previously available continuation still meets it and all its other conditions. If the step itself will go, set aside its outputs too. Did it supply a finding, a reservation or the occasion for someone to act? Follow each lost contribution to the first decision or performance that used it. Could another source supply what is needed in time? If only the refusal needs to change, try retaining the operation that supplied the contribution.

Work back from when the successor must act. For each contribution still needed, allow time to obtain or produce it and put it to use. If trials are needed, include arranging and running them and interpreting their findings. Compare what each step requires with what the successor can do, unaided or with support they can still obtain. Check access, permission and shared resources when needed. A prediction may settle which proposal to pursue. If the agreement calls for every trial, establish each performance even when the first failure settles the verdict.

