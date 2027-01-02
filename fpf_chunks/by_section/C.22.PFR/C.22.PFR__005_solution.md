---
chunk_kind: "child"
pattern_id: "C.22.PFR"
pattern_title: "Problematic-For Relation"
section_id: "C.22.PFR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.22.PFR/C.22.PFR__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.22.PFR — Problematic-For Relation"
  - "C.22.PFR:4 — Solution"
line_start: 72909
line_end: 73136
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.19"
  - "A.3.4"
  - "A.6.5"
  - "A.6.REL"
  - "B.3"
  - "C.22"
  - "C.22.2"
  - "E.18.1"
  - "E.23"
  - "G.11"
keywords:
---

### C.22.PFR:4 - Solution

Model an actual Problem as one obtaining `ProblematicForRelation`, a dependent evaluative `U.Relation` between exactly two relation occurrences: the actual condition and the applicability of a characteristic-space predicate.

#### C.22.PFR:4.1 - Use one criterion-applicability relation

`CharacteristicSpacePredicate` is a by-value predicate used by an A.19 comparison, acceptance, state, gate, or other direct consumer. It is not a new U-kind, publication record, description edition, or comparison result. Its meaning is recoverable from the declared characteristic-space coordinates, scales, normalization or bridge values, operator, cut or band, polarity, and the selected direct consumer's governed comparator, admissibility, and predicate-use semantics.

A performed evaluation remains `U.Work`; its result episteme and evidential-support relations remain separately governed, and none of these constitutes predicate meaning.

Before testing adversity, identify the characteristic the predicate compares, how the actual condition supplies its value and why it bears on this entity and use. The predicate carries one `ConditionToPredicateInputRule` as part of its semantics:

- **Direct input:** the actual-condition participant is already a governed characteristic-assignment or state relation whose subject pattern exposes the exact characteristic-space coordinate, scale, and value used by the predicate.
- **Projected input:** when that relation does not itself expose the needed point, the rule cites one exact governed projection or bridge, its source relation kind and participant positions, target characteristic space, coordinate and scale, and the direct relation or predicate connecting that input to the problem-for entity and receiving use.

Establish which input the rule takes from the actual condition and how it relates to the affected entity. A reference to the condition alone leaves that connection open. The evidence may bound the input closely enough to decide the comparison (§4.3). When two projections are plausible, the rule names the selected one; identify the nearest inadmissible alternative only when one fails the declared input or problem-for-link conditions. `ConditionToPredicateInputRule` is a pattern-local by-value rule inside `CharacteristicSpacePredicate`; it is not a U-kind, relation occurrence, evaluation result, or copied PFR field.

The F.18 NameCard identifies the applicability relation kind.

```text
NameCard:
  NameCardId: NC-PROBLEM-CRITERION-APPLICABILITY-RELATION
  GovernedValueRef: ProblemCriterionApplicabilityRelation under C.22.PFR
  SubjectPatternLocator: C.22.PFR
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseRef: obtaining relation saying that one characteristic-space predicate currently governs one exact problem-for entity and claim scope under one declared criterion-applicability window, independently of whether an actual condition presently satisfies the adverse predicate; repeated occurrences with the same four participants are distinguished by maximal continuous actual applicability
  TechLabel: ProblemCriterionApplicabilityRelation
  PlainLabel: problem-criterion applicability
  CandidateSet: ProblemCriterionApplicabilityRelation; CriterionApplicabilityRelation; ProblemCriterionUseRelation; ApplicableProblemCriterion
  RejectedCandidates: CriterionApplicabilityRelation overclaims a universal criterion ontology; ProblemCriterionUseRelation hides obtaining applicability behind use wording; ApplicableProblemCriterion turns a relation into an adjective-headed value
  SelectionRationale: preserve distinct applicability occurrences for different exact entities, scopes, or declared windows and after actual loss and restoration of applicability, without making a predicate-description edition identity-bearing
  PublicRowStatus: pending
  LineageEntries: replaces description-edition and generic criterion-use identity proposals
  RefreshCondition: reopen if the four fixed participants plus maximal continuous actual applicability cannot distinguish applicability occurrences, or if the direct rule no longer separates criterion governance from adverse-condition satisfaction
```

Use one individuable dependent `U.Relation` for applicability:

```text
ProblemCriterionApplicabilityRelation:
  ProblemCriterionPredicateSlot: CharacteristicSpacePredicate, byValue
  ProblemForEntitySlot: U.Entity, byRef with an exact local ValueKind
  PredicateClaimScopeSlot: U.ClaimScope, byValue
  DeclaredCriterionApplicabilityWindowSlot: DeclaredCriterionApplicabilityWindow, byValue; use an explicit unbounded value when no finite bound is intended
```

This relation states that one exact predicate currently governs one exact entity and claim scope under one declared criterion-applicability window. Its direct applicability predicate is satisfied while that criterion remains selected and governing for that entity, scope, and window; it does not ask whether any actual condition is presently on the adverse side. The applicability occurrence can therefore continue across adverse, non-adverse, and later adverse condition intervals.

It ceases when the criterion is withdrawn or replaced for that use, the entity or claim scope changes, the declared window no longer covers the use, or another direct applicability condition fails. One occurrence is identified by the four fixed participants plus the maximal continuous period of actual applicability. Changing a participant yields another occurrence; actual loss and later restoration of applicability yields distinct occurrences even when all four participants stay fixed.

A new description or medium leaves the occurrence intact if the same predicate still applies. Two predicates may agree on all current assignments and differ on a permitted reassignment. Assessment windows, evidence-relevance intervals, description editions, claim-currentness windows, and adverse-truth intervals remain with their own claims and relations.

A semantic predicate change selects a different predicate participant; it is not an edition-only repair. If the new predicate replaces the old predicate for the same use and the old applicability therefore ceases, the old applicability occurrence ends and a new occurrence begins only if the new predicate applies. Any PFR still obtaining under the old criterion ends when its applicability ceases, and another PFR can begin under the new occurrence when adverse truth obtains.

If both predicates remain applicable, two applicability occurrences may coexist; a new criterion description alone does not prove replacement or cessation.

#### C.22.PFR:4.2 - Keep the PFR signature reduced to two participants

The F.18 NameCard identifies the dependent evaluative relation kind.

```text
NameCard:
  NameCardId: NC-PROBLEMATIC-FOR-RELATION
  GovernedValueRef: ProblematicForRelation under C.22.PFR
  SubjectPatternLocator: C.22.PFR
  ReferenceScheme: FPFCoreReferenceScheme
  LocalSenseRef: actual dependent evaluative relation with one actual-condition relation occurrence and one problem-criterion-applicability relation occurrence as its only non-derived participants, individuated by those participants plus the actual inception of each maximal continuous adverse episode
  TechLabel: ProblematicForRelation
  PlainLabel: actual problem
  CandidateSet: ProblematicForRelation; AdverseCriterionAssessmentRelation; ProblemUseRelation; ProblemRelation; ProblemSituationRelation
  RejectedCandidates: AdverseCriterionAssessmentRelation omits the problem-for relation; ProblemUseRelation hides the actual adverse condition; ProblemRelation hides criterion applicability; ProblemSituationRelation falsely requires situation
  SelectionRationale: make ordinary Problem recoverable without copying applicability participants and distinguish repeated adverse episodes without requiring a universal adverse-evaluation relation occurrence
  PublicRowStatus: pending
  LineageEntries: situation-first, card-as-world, bearer-duplicating, and description-edition identity proposals retired
  RefreshCondition: reopen if participant references plus actual adverse inception cannot keep one stable occurrence reference through closure or distinguish later adverse episodes, or if the predicate's condition-to-input rule no longer yields one unambiguous characteristic point and problem-for link
```

The obtaining `ProblematicForRelation` occurrence is the actual Problem. A `ProblemCard`, criterion description, assessment claim or local Plain label may describe or designate it without supplying a second world-side problem identity.

The complete non-derived participant set is:

```text
ProblematicForRelation:
  ActualConditionRelationSlot: U.Relation, byRef
  ProblemCriterionApplicabilityRelationSlot: U.Relation, byRef
```

The first reference resolves to the exact obtaining relation that constitutes the actual condition under its direct pattern. The second resolves to the exact obtaining applicability relation from C.22.PFR:4.1.

PFR has no separately writable condition-bearer, predicate, problem-for-entity, claim-scope, applicability-window, assessment-window, or description-edition slot. The actual-condition relation fixes its condition participants, and the applicability relation fixes the predicate, problem-for entity, claim scope, and declared applicability window. Assessment windows and description editions remain with their own claims. A readable claim projects the applicability values from that participant:

```text
PFR.problemCriterionPredicate
  := PFR.problemCriterionApplicabilityRelation.problemCriterionPredicate
PFR.problemForEntity
  := PFR.problemCriterionApplicabilityRelation.problemForEntity
PFR.predicateClaimScope
  := PFR.problemCriterionApplicabilityRelation.predicateClaimScope
PFR.declaredCriterionApplicabilityWindow
  := PFR.problemCriterionApplicabilityRelation.declaredCriterionApplicabilityWindow
PFR.problemCriterionApplicabilityExtent
  := maximal continuous obtaining extent of PFR.problemCriterionApplicabilityRelation
```

This is a derivation from one participant, not a consistency check between copies.

#### C.22.PFR:4.3 - Use predicate truth as the obtaining condition

`ProblematicForRelation` obtains exactly when all three conditions hold:

1. The exact `ActualConditionRelation` obtains under its direct pattern.
2. The exact `ProblemCriterionApplicabilityRelation` obtains because its criterion remains governing for the exact entity and claim scope under the declared criterion-applicability window, independently of whether the actual condition is adverse.
3. For the actual-condition participant, the predicate's exact `ConditionToPredicateInputRule` must yield the declared characteristic-space point or value and the direct link to the problem-for entity and use; that point falls on the adverse side under the selected scale, comparator, cut or band, polarity, and admissibility semantics.

The selected direct consumer identifies the input through the declared assignment or projection and supplies the comparator and admissibility rules. The actual value determines which side of the criterion obtains. An evaluation supplies grounds for a claim about that value or about the comparison.

To establish the side of the criterion from incomplete evidence, first establish the condition, the applicability of the criterion to this entity and use at the time in question, and at least one input value compatible with the evidence. If all compatible values fall on the adverse side, the evidence establishes adversity at that time. If all fall outside it, the evidence rules it out there. One feasible value on each side leaves the comparison open. A bound wholly on one side can settle the question. A bound extending to both sides may include unattainable values. When no value fits the evidence, revisit the observations and their interpretation (C.16.IR:4.4). The time at which adversity is established can lie inside an episode whose start or end is still unknown. The two obtaining relations in §4.2 remain the PFR participants. Measurements and evaluation outcomes can support assertions about them and about adversity.

A Problem can therefore obtain unnoticed. Later detection can involve work, evidence, and claims about the already obtaining relation; it does not create retroactive actuality.

When an account asserts a particular dated evaluation `U.Work`, recover its actual performer `U.System` through A.13, independently admit the Work under A.15.1, and name the `U.Method` actually followed. Name any declared A.6.1 operation application separately when its returned-value binding is claimed.

Add F.6 only when the evaluation account or a receiving use expressly consumes precise assignment-bound attribution through the same obtaining A.13 assignment; missing or failed F.6 attribution alone leaves the evaluation Work intact while its independent A.13/A.15.1 grounds still hold. A short PFR explanation may omit an assignment identifier that no later claim uses.

That Work may return the separate evaluation result `true`, `false`, or `unknown` defined by the selected evaluation pattern; a C.2.1 assertion may state the result.

Establish support for reliance under the assertion's direct subject rule; use A.10 when the evidence, provenance or bounded reliance needs a replayable account. B.3 governs any named assurance claim, and G.11 may qualify the assertion's current edition. The practitioner may rely on the assertion for the receiving Work, decline or defer that reliance, or reopen its basis. `unknown` is an evaluation result, never a world-side PFR value; test PFR obtaining through the three conditions in §4.3.


#### C.22.PFR:4.4 - Identify repeated adverse episodes from world-side continuity

The direct occurrence rule is ontic. With the two participant occurrences fixed, one PFR occurrence is the maximal continuous episode during which both participants obtain and the selected condition point is actually on the adverse side. Actual cessation of either participant or actual movement to the non-adverse side ends that occurrence. Later renewed adverse truth starts a later PFR occurrence. Discovering an episode or reporting an assessment does not itself set its boundaries. Did the check change the condition or its governing terms? For example, opening the reference file for a test may grant a team the very access being checked. Count any such grant or subsequent loss in §4.5.1. Establish the state before and after the change separately.

Use this world-side identity basis:

```text
<actualConditionRelationRef,
 problemCriterionApplicabilityRelationRef,
 adverseEpisodeStart>
```

`adverseEpisodeStart` identifies the actual onset under the declared temporal reference. Observation may come later. The bounds here name the limits of an episode. Determine membership at either limit from the occurrence and applicability conditions and the adverse predicate. A strict inequality excludes equality.

When admitted time grain cannot distinguish co-inceptions, or when a receiving history must keep one reference while a claim about inception remains revisable, individuate the occurrence under A.6.REL and assign a stable `pfrOccurrenceId` that designates it. The resolution record may carry the current boundary claim, but neither its asserted start nor its asserted end becomes a mutable identifier field.

The PFR's `actualAdverseExtent` is derived from the world-side episode: its end becomes fixed when the episode actually ceases, and a later claim may recover or correct that boundary. The recovered end and completed extent describe the occurrence; they do not replace it or change its assigned reference. This applies A.6.REL's participant-plus-episode rule without making a currently known boundary constitutive.

Participant references alone remain insufficient because the same participants can enter adverse, non-adverse, and later adverse episodes. A universal evaluation reference is also insufficient because an unnoticed PFR can obtain and several assessments can support one occurrence.

#### C.22.PFR:4.5 - Keep world-side occurrence and current boundary claim separate

Use `[adverseEpisodeStart, open]` only in a current claim whose evidence supports that this same PFR occurrence still obtains at the claim's stated reference time. `open` is a claim-side endpoint sentinel, not the clock time, an identity field, or a substitute for missing evidence. The stable occurrence reference remains unchanged when a later claim records the recovered actual end.

A report can settle current adversity and still leave continuity open. Distinguish these questions.

- **Current adversity.** Report adversity at the reference time when the observations and criterion establish it. Publish `[adverseEpisodeStart, open]` when the start and continuity of this occurrence through the reference time are also supported.
- **Established cessation.** Report cessation and whatever bounds the evidence establishes for its time. If the condition was adverse at 09:00 and non-adverse at 11:00 while the criterion continued to apply, the 09:00 episode had ended by 11:00. Publish `[adverseEpisodeStart, adverseEpisodeEnd]` when both endpoints are established for that occurrence and specify which bounds it includes (§4.4).
- **Unresolved continuity.** If continuity and cessation both remain possible, retain the known reference and supported segments. If adversity is observed again, check whether it could have ceased and restarted.

Later evidence may revise the assertion, including its claimed start, end, or continuity, without creating or changing the world-side episode. If it supports an earlier actual cessation, complete the extent of the earlier occurrence at that boundary. If it also supports later renewed adverse truth, identify the later occurrence from its own actual inception. Until that distinction is supported, do not attach the later adverse segment to either the old or a new occurrence by default.

With the same two participants throughout, a non-adverse interval B between adverse intervals A and C separates their Problems. If these three intervals cover the history in question and A and C are complete episodes, there are exactly two. The first starts at `A.start` and ends at `A.end`. The second starts at `C.start` with its own reference. Establish B or rule it out. A missing or stale assessment, or adjacent or overlapping assessment windows, settle neither alternative by themselves. Return `continuity unresolved` if both remain possible.

##### C.22.PFR:4.5.1 - Could the problem have ended between checks?

First check whether the same condition and applicability occurrences continued (§4.4). While they do, take the criterion for adversity and ask which intermediate states would make it false. From the earlier observation, could one reach such a state and still reach the later observation with the time, changes and resources left? Check both parts of the same history. Also try to keep the difficulty present throughout. A change of holder or a lapse of the criterion can separate episodes even with the same adverse readings. For a finite model small enough to explore, start with all supported initial states. Follow every permitted sequence through each gap, retaining only histories compatible with the observations. Keep track of whether the episode ended, even if adversity returned. If the surviving histories disagree, report the boundary as unresolved. If none survive, check the model and evidence. How did the inspections come about? If preparing for one restored what users normally lack, include that change. The access calculation below gives a shorter test under independent changes.

**A calculation for access.** Suppose a team needs to keep the means of repeating a check independently. Could access have changed between matching verdicts? Check availability separately from knowing when and how to use those means. For these counts, fix a finite set of items and the same rule throughout for which combinations suffice. Identifying a particular Problem also requires the two occurrences in §4.2. Which [kits of items](https://fpf.tools/B.1.1:4.4) would enable the check? Access suffices exactly when all items of at least one accepted kit are accessible. Account for substitutes. Use the rule defining the kits directly when listing them would be too costly. For an exact count threshold use the shortcut below. With no acceptable kit, access cannot suffice. Otherwise take two inspections with exact sets of accessible items. Neither set sufficed. Could access have sufficed in between?

Count a grant or loss of access to one item as one change. Suppose each item can change independently in either direction, one at a time. Every intermediate state counts. The only restriction on those sequences is an upper limit on the number of changes. Idle time is allowed.

* Count the items that differ between the two sets. Call that number `d`. Fewer than `d` changes cannot even connect the observations.
* Starting with the union of the two sets, how many items must we add at minimum to complete one kit? Call this minimum `q`. Given a complete, usable list of kits, count how many items each lacks in the union and take the smallest count. Reaching a complete kit on the way to the observed final set takes at least **`d + 2q`** changes.

Each difference costs one change or more. Each required item absent at both ends must appear and disappear. Add everything due to appear in the final set, then the `q` extras for a kit attaining the minimum. That kit is complete. Remove the extras and everything due to disappear. This attains the bound. Given explicit lists and direct membership tests, the calculation takes one comparison of the sets and one scan of the lists.

**Access at both inspections. Could it have lapsed?** Keep the same conditions on changes. Take the items common to both sets. How few of these would we have to lose to leave no complete kit among them? Call that number `h`. It is zero if the common items already lack a complete kit. If an empty kit suffices, access cannot lapse.

A lapse takes at least **`d + 2h`** changes. Without a usable kit, at least one item must be missing from each kit made entirely of common items. Each of those missing items has to go and come back. One loss can break several kits. To attain the bound, remove the departing items first, then the chosen `h` common items. At this point no kit works. Restore the `h` items and add the arrivals. Access could also have lasted throughout. Add the arrivals before removing the departures. Thus, for observations that can be connected, a limit below the bound rules out a lapse. At or above it, look for evidence of **when** the changes occurred.

To find `h` for a finite list, take one complete kit among the common items. Try removing each of its members in turn, starting afresh for each choice. Set aside all kits broken by that removal. Repeat on the intact kits until none remain. Use the shortest completed sequence. Every way of breaking all the kits must make at least one of the choices offered at each step ([B.5.RR §4.3.1](https://fpf.tools/B.5.RR:4.3.1)). If many choices remain, count any collection of disjoint complete kits among the common items. Each needs a separate loss. Even this lower bound on `h` can rule out a lapse.

**Shortcut without listing kits.** Use it when access suffices **if and only if** at least `k` of the `n` items are accessible (`1 ≤ k ≤ n`). Take `q` to be the shortfall from `k` in the union of the sets, or zero if there is none. Conversely, suppose access sufficed at both checks. Could it have lapsed? Count **unavailable** items instead with threshold `n − k + 1`. For example, suppose A alone or B and C together suffice. Any two suffice, yet A also suffices alone. Use the two alternative kits here.

**For example,** repeating a test requires the input A, program B and reference result C together. Only A was accessible at first, only B at the end. If at most three changes could occur, access stayed insufficient. Allow up to four and both histories fit. Add B and C, then lose A and C. Or lose A first, add and lose C, then add B. The same four changes can leave different histories of access. If those four changes are known, compare the later grant with the earlier loss. Access was complete only if both grants came first. Whether anyone ran the test is a separate question.

**Back to the episode with neither inspection showing access.** If the limit is at least `d` but below `d + 2q`, access stayed insufficient throughout **every** compatible history. With a limit of `d + 2q` or more, recovery is possible. Continued insufficiency is possible too. Remove the departing items before adding the arriving ones. Every intermediate set is then a subset of an insufficient endpoint. If the order is constrained, one change can enable several items, or some items cannot coexist, check the joint history again. One log entry can cover several changes. Count individual effects and check that the intermediate states can occur. For a finite model small enough to use, [carry the possibilities forward](https://fpf.tools/C.39:4.3.5) with the information needed for the next change and whether there has been a break. Test what can happen **within** each gap. If finding `q` is too costly, even a lower bound on it can rule out recovery. For example, if every kit needs at least six distinct items and the union contains four, at least two more must come and go. To show ambiguity, exhibit two permitted histories that disagree. Keep both answers if both survive. When no history fits, recheck the model and observations.

#### C.22.PFR:4.6 - Keep assertions, reliance, anticipated conditions, solvability, and cards separate

An assertion about the PFR obtaining predicate has affirmative or negative claim polarity. An affirmative assertion may designate an independently established occurrence; a negative assertion denies predicate satisfaction for the named participants and qualification but does not erase or reidentify an earlier occurrence. Judge support for that assertion under the PFR obtaining predicate and the applicable subject rule.

Use A.2.4 for a question about an episteme's evidence-use or status-use relation, and A.10 when evidence, provenance or bounded reliance needs a replayable account; B.3 applies only when a named assurance claim is current. Assertion polarity, support, and reliance therefore answer different questions.

A possible or anticipated problem remains a forecast, scenario, counterfactual, or anticipated-condition claim in `ProblemCard` or another episteme until an actual-condition relation, an applicability relation, and adverse predicate truth all obtain. `C.2.1` governs its assertion identity and polarity. Use `C.27` when a rate, rhythm, recovery, or regime claim matters to an explanation or a choice and `C.28` when causal support is at issue. The direct claim pattern defines or constrains assumptions, horizon, and non-actual semantics. None of those claim-side facts establishes a current PFR.

A `ProblemCard` is one C.2.1 episteme with one exact ClaimGraph, one independently identified `EntityOfConcern`, and one effective reference scheme. It may carry claims designating several PFR occurrences only when those claims are jointly about that one EntityOfConcern under the direct pattern that identifies it. When two PFR references lack such a joint concern, split the ClaimGraph and card.

Conversely, several cards may designate the same PFR through different ClaimGraphs, schemes, viewpoints, or receiving uses. Card count, merge or split, currentness, assessment window, publication, carrier, and edition change neither PFR actuality nor identity.

C.22.2:20.1b illustrates all three branches:

- Several adverse episodes can be described together when the claims concern one independently identified entity under one scheme, as with the two episodes for `Robot-7`.
- Split the accounts when no such joint subject can be established, as for Robot-7 and Robot-8 in that comparison.
- Different accounts can designate the same episode, here `PFR-InspectionAssignment-17`.

**What can already be wrong at planning time?** Find what the work or an undertaking calls for, who depends on it and when. Distinguish an outcome sought later from the ability to act that may be needed now. For a future outcome, bring the forecast back to the choice while it can still change ([C.43 §4.1.1](https://fpf.tools/C.43:4.1.1)). To assess a present obligation to guarantee a response, ask what the holder could do with the information, means and authority available at each decision. Work back from the required outcome through the allowed contingencies. Where the holder could not yet distinguish them, one available move must leave a way to finish in each ([C.43 §4.3](https://fpf.tools/C.43:4.3)). If no permitted first move, including waiting, preserves a workable response throughout, the promised capability is already missing even before a request fails. An unresolved search leaves that claim open.

Apply the same criterion after a proposed repair. Finding a method can itself restore readiness if the holder can now use it as required. To establish a change in the delivered result, follow the work through to its effect. To attribute cessation to it, establish what the work changed and why that made the difference ([C.28](https://fpf.tools/C.28)). Check also whether the criterion ceased to apply to that entity or use (§4.4). The episode can end that way even when the underlying state persists.

Repeated problematization, method search, work, evaluation, and continuation occur in work and transformation flows governed by `E.18.1` and `E.23`. A claim or plan may carry a reference to the same PFR while work and transformation occurrences participate in a selected transformation-flow structure. Neither that reference use nor any flow-structure relation enters PFR identity. A later PFR is a later occurrence because a participant changes or because actual adverse truth begins again after actual cessation, not because another card, assessment, or flow visit exists.

#### C.22.PFR:4.7 - Preserve the lightweight path

For a first use, name only what decides the case:

1. the actual condition, when it is established, and what the evidence shows about the input from that condition;
2. the criterion that makes that point adverse, including the selected input path and cut or band;
3. the entity for which it is a Problem, the use or claim scope, and the applicability window.

When the evidence establishes adversity (§4.3), a short statement can suffice. If the evidence rules it out, say so. If it leaves both answers possible, state what is still unknown. For an established Problem write, for instance:

> At `<time or supported interval>`, `<condition>` falls on the adverse side of `<criterion>` for `<entity and use>`. This criterion applies during `<applicability window>`.

Stop there when the next work only needs to recognize the Problem. Cite the direct condition and criterion patterns, but do not fill a PFR record, repeat either relation signature, or assign a PFR identifier. The NameCards and signatures above define reusable semantics; they are not a mandatory user form.

Add explicit identity only when another claim must compare, qualify, change, nest, plan from, or refer back to this particular Problem occurrence. That receiving claim then names the exact actual-condition occurrence, exact applicability occurrence, actual adverse inception or stable PFR identifier when needed, claimed extent, and any evidence or assessment claim on which its reliance depends. The evidence remains separate from the world-side Problem.

