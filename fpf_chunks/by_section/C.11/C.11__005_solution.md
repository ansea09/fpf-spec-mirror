---
chunk_kind: "child"
pattern_id: "C.11"
pattern_title: "Decision Theory (Decsn-CAL)"
section_id: "C.11:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.11/C.11__005_solution.md"
commit_sha: "ec1bd0cc4847a8e611ef8a69feb65b2bb674d0ec"
heading_path:
  - "C.11 — Decision Theory (Decsn-CAL)"
  - "C.11:4 — Solution"
line_start: 60581
line_end: 60975
dependencies:
  - "A.10"
  - "A.13"
  - "A.18"
  - "A.19"
  - "A.6.5"
  - "A.6.P"
  - "C.11.CRC"
  - "C.11.DUA"
  - "C.17"
  - "C.18"
  - "C.19"
  - "C.24"
  - "C.26"
  - "C.38"
  - "C.39"
  - "C.40"
  - "C.9"
  - "E.10.LRN"
  - "G.5"
keywords:
  - "ChoiceResult"
  - "ChoiceRule"
  - "DecisionSubject"
  - "OptionSet"
  - "ValueOfComputation"
  - "ValueOfInformation"
  - "choose now"
  - "comparison basis"
  - "decision theory"
  - "non-shared comparison frame"
  - "probe again"
  - "probe-worthiness"
  - "question order"
  - "reject current set"
  - "reroute"
---

### C.11:4 - Solution
#### C.11:4.1a - Causal-use hook for choice records

When a choice depends on an effect, intervention, counterfactual, causal-policy, or off-policy claim, the `ChoiceResult` keeps the decision question local and cites the C.28 support result as one basis.

```text
ChoiceResult.causalUseSpec?:
  causalUseQuestionRef?: CausalUseQuestionRef
  targetCausalityLadderRung: CausalityLadderRung
  causalUseClaimKind: CausalUseClaimKind
  causalActionPolicyClass?: CausalActionPolicyClass
  causalSupportComponentRefs?: CausalSupportComponentRefs
  causalUseEvidenceDesignRef?
  causalUseSupportResultRef?: CausalUseSupportResultRef
  supportedUse
  unsupportedUse
```

Omit the tail when causal support changes neither the comparison nor the chosen result. If causal wording changes the result, include the tail or downgrade the wording. A C.28 result does not choose, permit, or deploy an option; C.11 uses it with the other decision premises and may still select, defer, or abstain.

#### C.11:4.1 - Primary EntityOfConcern and admissible choice result

`C.11` governs theory-side choice among already-available options. Its selected decision result states what should be chosen from the current `OptionSet`, including whether further probing, information gathering, or computation is rational before the choice is fixed.

The OptionSet choice question begins only after an option set already exists. It does not form complete ways of obtaining one result, govern open-ended generation of options, or govern the execution order of a plan after a choice has already been made.

#### C.11:4.2 - Decision discipline over a live option set

Apply the `ChoiceRule` to the available `OptionSet`. A completed comparison yields one explicit `ChoiceResult` under that rule. If the basis still leaves the requested single choice open, §4.2.4 explains what to return to the holder now.

1. **Identify the chooser.**
   Name the `DecisionSubject`. Use `DecisionSubjectGranularity` to identify the unit to which the choice is attributed in this arrangement, for example a controller, a committee or an organization acting through a delegate. If attribution to a component or its containing system changes the result, establish their actual relation and which decision each makes. If a concert requires two independently managed orchestras to agree, identify each orchestra’s decision and the condition that requires both. An agreement can be established without treating the orchestras as one chooser. A witnessed vote can establish a board’s decision when its rule gives that vote effect. A rule requiring a signed record adds that condition.
   Distinguish the chooser from participants who provide evidence, advice or execution. Use `A.13` for a disputed claim about agency and the applicable assignment or mandate for a claim about who can decide.

2. **Freeze the current option set.**
   Establish which alternatives the commission allows and which it asks you to compare. Use the available alternatives in the current comparison as one `OptionSet`. A choice among the offers received can close on those offers. For a claim about the whole permitted domain, establish what an omitted option could change. One offer shown to meet the requirements can settle a request for a workable option. To claim a greatest option under the governing preference, establish that it is at least as preferred as every eligible alternative. Under a partial order an eligible option is nondominated when no eligible alternative strictly dominates it. To name all options attaining a best value, account for other alternatives that could tie.
   If the rows are only labels or fragments and the question is several complete ways to obtain the same result, stop here and apply `C.38`. Use `C.39` when a way to obtain the result still needs explanation, or `C.40` when usable material needs feasible variation and examination. Use `C.18` when generation-account or archive/front claims are needed.

3. **Make the comparison basis explicit.**
   State the preference or measure, current facts and uncertainty, and the `OutcomeModel` used to estimate each option’s consequences. Identify the use for which the options must qualify and any condition that excludes an option regardless of its score. Apply the same interpretation, horizon and material assumptions across options.
   The comparison is not usable if some options are being judged under one belief state and other options under one later, unmarked update.
   If rival outcome models give different rankings, compare all relevant options under each credible model. Show which conclusions hold across them and which depend on an unresolved assumption. A new measurement may update a parameter or the model. A disputed preference or mandate requires its own decision.

4. **Choose the dependence layer that governs the case.**
   Start from the evidential baseline when the choice is being compared through likely outcomes under the current `BeliefState`.
   Add one `InterventionModel` when taking one option changes the world through intervention rather than mere observation.
   Add one `CounterfactualModel` plus one `SubjunctiveDependenceRelation` when the case depends on one predictor, one structurally linked chooser, or one decision-procedure coupling that intervention talk alone does not capture.
   Use the least-committing dependence layer that still covers the live case, and do not switch layers across options without saying so explicitly.

5. **Compare a live inquiry alternative before commitment.**
   Could a plausible finding change the choice, the claim supporting it or its permitted use? If so, compare the best attainable next inquiry with deciding now (§4.2.2). Identify whose resources it consumes. A mandatory check governs eligibility or use on its own terms. If a prerequisite remains unmet, keep the affected choice or use open, narrow it where permitted or select an eligible alternative.
   After a probe, update the comparison with what actually happened. If the choice is fixed and only execution order, budget or checkpoints remain, use `C.24`.

6. **Apply the `ChoiceRule` and report what it supports.**
   Give the grounds, conditions and result (§§4.2.3–4.2.4). For a retained set, which choice, if any, remains before acting? When another party must decide, send the supported comparison even if the choice remains open.

##### C.11:4.2a - Receive heterogeneous premises without relabeling them as signals

An interesting observation, information-gain estimate, capability result, objective or reward, articulated former cue, or `C.17` characterization enters this pattern only under its exact source/result identity. Use `E.10.LRN` first when *learning* wording still hides that identity. Preserve the source and support needed for the bounded premise use. Reuse an adequate existing account; use `A.10` when the source-to-use account remains implicit or must be replayable. An applicable `RelianceDisposition` qualifies only that premise use.

An objective, reward, preference, or loss enters as the `EvaluativeMeasure`, `PreferenceOrder`, or `ChoiceRule` input it actually supplies and is not evidence by numerical form. When an `A.16.1` cue pack remains current as a source or provenance episteme, preserve that source identity and route the separately articulated endpoint result through its direct claim owner. A `C.17` novelty, surprise, use, or creativity characterization remains a characterization and does not license a move by itself.

No separate premise-qualification result sits between those owners and `C.11`. Use the qualified inputs in the live option/probe comparison and return only the existing `ChoiceResult`. When the missing comparison basis is specifically what a finite candidate contributes relative to the current configuration, use `C.11.CRC` to construct that ordinary comparison claim and return here. If every premise and the finite comparison are already explicit, proceed directly.

When a later outcome must first be compared with an earlier decision's actual relied-on basis, use `C.11.DBR` to localize the material difference and preserve unaffected uses. Return here when the current chooser, finite `OptionSet` and comparison basis are available. This prepares a particular reconsideration; it adds no qualification layer for otherwise ready premises.

##### C.11:4.2.1 - Well-formed comparison state


Well-formedness constraint: a live `C.11` comparison state is usable only when the decision record states the following, subject to the stated condition on inquiry:

- one `DecisionSubject` at one `DecisionSubjectGranularity` for the choice being represented. When the receiving outcome requires several independent choices, use the respective subjects and establish how their decisions combine.
- one current `OptionSet`;
- one current comparison basis through `PreferenceOrder` or `EvaluativeMeasure`, plus one `BeliefState` and one `OutcomeModel`;
- one active dependence layer for the current comparison, unless the record explicitly says that comparison is still being reopened;
- when an inquiry alternative is live, an account of its feasibility, cost and possible contribution to the choice; when a decision or later use needs a retained inquiry limitation or reason, that minimum content in the same decision result.

An inactive inquiry item requires no empty value, no no-probe statement and no waiver. The chooser, option set, shared comparison basis and applicable dependence layer remain necessary.

The comparison is still unfinished, not yet wrong but not yet closeable, when any of the following remains true:

- the comparison moves between a participant’s preference and the collective decision without establishing whose rule applies;
- the option set is still changing while the record also claims to rank the options;
- one option is being judged under one belief state and another under one later update that is not itself declared as the next probe result;
- one heavier dependence layer is invoked for rhetorical force, but the record never states what defect of the lighter comparison it repairs;
- the record asks for more information without identifying a feasible inquiry and a plausible result that would change which option qualifies, the preference between options, or the claim on which the recipient could rely.

##### C.11:4.2.1a - Minimal admissible decision semantics

This minimal choice doctrine does not settle every decision-theory dispute, but it already supports some semantic distinctions by value and rules out others.

The comparison can use the following when their basis is explicit:

- an incomplete or partially ordered `PreferenceOrder`, with unresolved alternatives retained explicitly, a worthwhile further probe, or an unfinished comparison; incomparability alone does not justify `reject current set`, which requires the current rule to exclude every option;
- one `EvaluativeMeasure` for magnitude, threshold, or trade-off-sensitive cases, so long as the measure being used now is explicit enough to explain why the current result follows under it;
- one temporary unresolved criterion conflict, so long as the record says whether the present comparison is using one priority order, one threshold, one explicit trade-off measure, or one unfinished state that still blocks closure;
- one explicit `BeliefState` revision, so long as it enters the comparison as one named probe result or one named model repair rather than as one silent basis shift;
- a collective `DecisionSubject` when the decision is attributed to that body under its actual decision arrangement. If members disagree, establish the aggregation or delegation rule needed for the collective result.

The following are not admissible in this `C.11` body:

- silently totalizing one partial preference relation just to force `choose now`;
- silently switching from one criterion mix or one belief state to another across options;
- treating unresolved cross-scale or cross-collectivity conflict as a settled local ranking before the aggregation question has been resolved;
- using a record's form as a substitute for a stated comparison doctrine.

**What does keeping several options mean?** Ask what the recipient needs to decide. The rule may treat two options as equally good. It may also leave them incomparable, even with complete information. When some facts are missing, check whether learning them could change either conclusion. Report any uncertainty that matters to the requested result.

For example, a team asks for all the undominated bids. A bid beats another if it improves on price or delivery time and does at least as well on the other measure. The team treats the same price and delivery time as a tie. It has set no priority between a lower price and earlier delivery. Two bids cost 100 each and promise delivery in three days. A third costs 120 and promises delivery in two. These are the only bids and all qualify. The first two tie. Each costs less than the third but takes longer, so each is incomparable with it. The requested set contains all three. If the team instead needs to place one order, breaking the tie between the first two would still leave the choice between price and speed.

Now suppose the team knows only that the third bid either matches the first two or offers delivery in two days for 120. All three bids stay in the requested set either way. The team can report the set now. If the third bid matches, all three tie. Otherwise the third remains incomparable with the first two.

In general, establish which options the rule retains and why. When the recipient requires one course, identify the applicable priority, tie-break or decision still needed. A set can settle a request for alternatives while leaving a purchase or other action undecided.

##### C.11:4.2.2 - Probe-worthiness rule

*What could I do now? What could I find out, and how? Who could act on the answer with the means left then? Would a different test, a different report or a change before testing let us do better?*

**Work from the later choice.** Try the response that would make the inquiry worthwhile. Can the chooser still take it after the test? For example, a test may establish that the only specimen meets the specification while destroying it. That can settle a question about the specimen's past and leave nothing to deliver.

* Start with what you could do without the probe, including any permitted stop. A binding test still governs the use it covers. For each proposed probe, work out what it leaves available, including any new options. Include what it would take to recover a lost option ([C.11.CRC:4](https://fpf.tools/C.11.CRC:4)).
* Group the possible outcomes by everything the **chooser** could distinguish in time, including a missing report if possible. Seek one response the chooser could select and carry out in every case in the group. For a guarantee it must also secure the result in every case. If even a fully informed chooser could fail for lack of a suitable action, change the means or the probe. If the difficulty arises only on grouping, try conveying the missing distinction or moving the choice ([C.43:4.2–4.3](https://fpf.tools/C.43:4.2)).
* For an optional next probe, require a feasible inquiry within `ProbeBudget`, a plausible finding that could change qualification, preference, a tie, rejection, warranted use or the question itself, and an expected improvement worth the full `CostToProbe`. Count delay and displaced work once. If only the intervention helps, compare it as an action. Estimate the value of information or computation at the precision the choice needs. Uncertainty alone gives no reason to probe. If neither a choice nor a further probe is justified, identify the missing grounds (§4.2.4).

**How much could the test and its report cost us?** Suppose one chooser minimizes expected loss. Use a finite table if the figures are available. Give each possible reading under full reporting one row `r`, with probability $p_r > 0$. Here a reading includes everything else the chooser can distinguish then. In each row mark the available responses $A_r$. For each, enter the expected loss $L_r(a)$ from taking action `a` given that reading. Allow for what the test itself changes. Use §4.1a for claims about effects. For an action that may fail, include the consequences of failure. An unavailable response has no entry.

Check for empty rows first. Include stopping if permitted. If any row still lacks a response, this test leaves no feasible rule. Suppose the chooser can implement any assignment of one available response per row. With a separate test cost `c` in the same units, the least expected loss is

$$
c+\sum_r p_r m_r, \qquad m_r=\min_{a\in A_r} L_r(a).
$$

Each row contributes at least its weighted minimum. Taking a minimizing response in each attains the sum. Compare with the best attainable loss without testing and with the other probes, rebuilding the rows for each. A change in what the test leaves available can outweigh the benefit of knowing the result ([C.43:4.4](https://fpf.tools/C.43:4.4)).

**Now keep the test fixed.** Merge readings into groups. Assume that this changes only what the chooser can distinguish. A group `G` needs one response available in all its rows. If there is none, the proposed report fails. Otherwise find the smallest weighted excess over the separate minima.

$$
D(G)=\min_{a\in\bigcap_{r\in G}A_r}\sum_{r\in G} p_r\big(L_r(a)-m_r\big).
$$

Sum these extra losses over the disjoint groups. One group covering all rows represents a withheld report when the chooser has no other clues. The value of seeing the report can exceed the gain from testing (§5.1). Each term is nonnegative, so **a summary preserves the minimum exactly when every group has a common minimizing response**. Keep all ties when looking for that response. Check a secondary criterion separately. If the shorter report also saves a fixed fee, how much must it save? At least the sum of the extra losses to break even.

**What should the tester send?** If the tester knows the row and this message is the chooser's only clue, mark every minimizing response in each row. Find response columns that cover all rows with marks. To preserve the minimum, the response chosen for each message must be marked in every row using it. Conversely the tester can send the name of a covering column marked in the actual row. If any such assignment can be sent and used, the smallest cover gives the least number of distinct messages ([C.39:4.3.4](https://fpf.tools/C.39:4.3.4)). If the recipient must also explain or revise the choice, check what else they need (§5.1).

For a given grouping one scan of the table suffices to exclude unavailable responses and total the losses by group and column. Finding a smallest cover can cost much more. Try a known rule before optimizing. Any cover gives an upper bound. Rows with pairwise disjoint sets of marks require separate messages. Stop when the bounds settle the choice. Include the work of obtaining the entries and using the rule. If reporting changes rights, means or deadlines, rebuild the comparison.

This test concerns one further inquiry. For a sequence of observations and actions, shared preparation or separate choosers, construct and compare whole continuations (C.43). Use C.24 when the answer affects only how to enact an existing choice.

##### C.11:4.2.3 - `ChoiceRule` versus `ChoiceResult`

The `ChoiceRule` says how to use the comparison basis, dependence assumptions and any probe appraisal. The `ChoiceResult` records what follows here and why. It may advise a later chooser or take effect through a delegated procedure. Establish which happened from the procedure or decision.

Apply §4.2.4 to obtain one of four results. “Keep thinking” leaves the comparison unfinished. Identify what is missing.

##### C.11:4.2.4 - Closure rule over the current `OptionSet`

**Close a local choice** on a stable `OptionSet` when no feasible optional inquiry under §4.2.2 would yield enough expected gain to justify its cost, including for reconsidering a rejection. Apply the common basis, prerequisites and rule. The comparison remains open if neither conclusion follows.

* `choose now`. Give the eligible preferred option or the set the task accepts and the grounds for retaining it. Distinguish ties and incomparable pairs. Which comparisons depend on unresolved facts? Could they change the requested set or its use? Retain the outcome of a live inquiry comparison and any limitation the recipient needs.
* `reject current set`. Show why each option fails. Reasons may differ. If work continues, identify the question to take up next.

**Investigate before choosing** (`probe again`) when the next probe meets §4.2.2. Name it, the gap it could resolve and why the gain warrants the cost. If an inconclusive answer matters, say what it would leave open.

Assess the actual inquiry alternatives at the precision needed for the choice. An empty field calls for no investigation, search for omitted probes or waiver.

**Return the question to another method** (`reroute`) when it has left local choice. Identify the new question and use §4.4 to find the method for it.

If no closure condition holds, send the comparison the available basis supports. Identify the eligible alternatives, the missing comparison or priority, and who can settle it. For a requested single choice, retaining several candidates can inform the decision holder while their choice remains open. Record a `ChoiceResult` when the rule supports one of the four forms.

##### C.11:4.2.5 - Minimal decision-record form

A minimal `C.11` decision record has the shape below. Include `ProbeDecisionValue` only for a live inquiry alternative or an inquiry judgement whose content the decision or recipient needs. Include only the relevant information or computation value. A retained prose reason or limitation alone does not activate that block: put only the needed statement in `ChoiceResult`.

```text
DecisionSubject(...)
DecisionSubjectGranularity(...)
OptionSet(...)
ComparisonBasis(
  preferenceOrder or evaluativeMeasure,
  beliefState,
  outcomeModel,
  optional intervention/counterfactual/subjunctive layer
)
ChoiceRule(
  closure rule over the current basis and any applicable probe decision value
)
ProbeDecisionValue(  # conditional as described above
  probeActionSet,
  probeBudget,
  costToProbe,
  relevant valueOfInformation or valueOfComputation or both
)
ChoiceResult(
  choiceDisposition = choose_now | reject_current_set | probe_again | reroute,
  selectedOption or retainedOptions or rejectedCurrentSet or nextProbe or rerouteOwner,
  grounds for this disposition under the current rule
)
```

Exact syntax is unnecessary. The chooser, options, shared comparison basis, `ChoiceRule` and `ChoiceResult` are required. Inquiry content is required only under the stated condition; an absent block requires no placeholder or omission explanation. Use `retainedOptions` when the task accepts that set. Say which comparisons are settled and how. If one option is required and no result is warranted, give the comparison so far, what is still needed and who can settle it (§4.2.4). If an existing record uses `retainedTieSet`, check its rule and grounds before treating any pair as tied. The field name alone cannot settle how the alternatives compare.

Use branch language only when it changes the comparison being performed.

##### C.11:4.2.6 - Resource-aware choice over an archive or front

Identify the `Front`, `Archive` or combination supplying the options. Use one explicit comparison rule over that source. Apply §4.2.2 to any further observation or calculation. An inquiry may be worth its cost for what it could change on a future front. That judgement leaves the present `DominanceSet` and the declaration of any shortlist to their own rules. Give the grounds if one candidate still warrants a probe. A possible future place on the front establishes no membership today.

- For an actual `A.19.SelectorMechanism` application, retain its set-returning declaration and bindings:
  - `A.19.SelectorMechanism` remains the cited set-return floor
  - `SelectionSlot` remains the selector output floor
  - if later selector-facing set-result declaration is required, that set-returning floor may support one `Shortlist` or one `RankedShortlist` in `G.5` rather than one forced single winner

#### C.11:4.3 - Dependence layers and neighboring repairs

##### C.11:4.3.1 - Classical evidential baseline

Stay with the classical evidential baseline when the question is to compare already-available options through preferences, utilities or desirabilities, beliefs, and likely outcomes under uncertainty.

In this baseline, the options are being compared as evidence about what consequences are likely if they are chosen. This is the ordinary default when intervention structure, predictor-coupling, or context-sensitive non-commutativity do not affect the comparison.

Typical choice results are:

- `choose now` because the shared `BeliefState` and `OutcomeModel` support a selected option or the requested set under the rule and no feasible optional probe is worth its cost;
- `probe again` because one further observation, measurement, or comparison pass could still change the ranking without requiring a heavier causal, subjunctive, or context-order repair;
- `reroute` because the current decision question is no longer comparing one fixed `OptionSet`, but has become search, pool policy, selector-result declaration, publication-availability, or enactment work.

The baseline remains unfinished when the comparison cannot keep a shared `BeliefState` and `OutcomeModel` across the options, or when a limitation already calls for a further dependence layer and the comparison still uses only the evidential baseline.

##### C.11:4.3.2 - Causal repair

Switch on one `InterventionModel` when taking one option changes the world through intervention rather than merely signaling which outcome was already likely.

The comparative question changes: the working question is no longer only what this option indicates about the outcome, but what this option causes in the outcome structure.

Typical choice results are:

- `choose now` because, under the declared intervention structure, one option now causally dominates or remains the survivor and no remaining feasible probe can change that comparison with enough expected gain to justify its cost;
- `probe again` because an uncertainty about the effect of an intervention prevents the current comparison and the proposed probe could change which option is preferred;
- `reroute` because the intervention-use question has already moved from local choice into enactment planning, protocol design, or one neighboring question.

The causal repair is incomplete if the comparison still treats options only as evidence after invoking causal language, or if an `InterventionModel` is named without stating what defect of the lighter evidential comparison it repairs.

##### C.11:4.3.3 - Success-first or subjunctive repair

Switch on one `CounterfactualModel` plus one `SubjunctiveDependenceRelation` when Newcomb-like, blackmail-like, or other predictor-coupled cases remain under-described by the older evidential-versus-causal split.

What changes here is that the comparison must stay answerable to linked decision procedures, predictors, or structurally similar choosers rather than only to direct intervention on one local event.

Typical choice results are:

- `choose now` because, under the declared counterfactual or subjunctive structure, one option survives once the predictor-coupled comparison is made explicit;
- `probe again` because one further model clarification, predictor assumption check, or decision-procedure comparison could still reverse the current survivor relation;
- `reroute` because the governing decision question is no longer settling local choice doctrine but has become one wider characterization, negotiation, or enactment question that only borrowed predictor-coupling language.

If that coupled structure is not live, do not activate this branch. If a predictor-coupled or success-first repair is named but the linked structure that changes the comparison is still unspecified, the branch is not yet load-bearing in the current decision.

##### C.11:4.3.4 - Active-inference neighboring repair

Bring the active-inference line into view when the chooser is embodied, online, and socially coupled, and when the decision cannot be understood as one disembodied choose-then-act moment.

The comparison is no longer over one frozen snapshot alone. It must now ask whether an additional observation, coupled update, or socially mediated or role-expectation clarification changes what should be done now.

This minimal choice doctrine makes that social-expectation pressure explicit, but it does not yet operationalize one full `ROE` or `SocialExpectationRegime` object model inside `C.11`. If the case hinges on that machinery, the decision record should state that this local `C.11` floor does not settle it.

Typical choice results are:

- `probe again` because one further embodied observation, coupled update, or explicit role-expectation clarification can still change the state estimate enough to reverse the current survivor relation;
- `choose now` when further delay would close the window for an eligible option and the current comparison supports choosing it;
- `reroute` because the question has already become enactment sequencing or agent-characterization work rather than local choice.

`C.11` keeps the choice question visible there, but `A.13` still governs the narrower question of what kind of agent or agential system is in play. For measured characteristic and evidence claims, use `A.17` for Characteristic identity and arity, `A.18` for Scale and Coordinate bindings, `A.19` for the declared space and reusable predicate, `C.16` for the measurement account, and `A.10` for bounded reliance on the evidence. `C.24` still governs sequencing and enactment once a choice result has already been fixed.

Do not invoke this line only because one agent is acting in the world. Invoke it when embodied coupling, online updating, or explicit social-expectation pressure changes what the chooser should do now from the current `OptionSet`.

##### C.11:4.3.5 - Quantum-like neighboring repair

Bring the quantum-like line into view when context effects, order effects, response-replicability tension, or incompatible-question structure change the comparative state enough that one simple commutative probability reading no longer fits.

What changes here is the practical structure of comparison. One order of questioning or one framing path may produce one different survivor relation from another. The comparison must therefore either stabilize the comparison under one declared order or show why one more clarifying pass is still needed.

This minimal choice doctrine keeps the branch at that measurement-sensitive recognition point. It does not yet claim one full quantum-like state-space package inside `C.11`; it claims only that the live comparison may need one explicit measurement-class or order-sensitive repair rather than one plain commutative reading.

Typical choice results are:

- `choose now` under one declared order or framing because rival orders no longer change which option survives;
- `probe again` because one framing-sensitive comparison pass, one further question order, one response-replicability check, or one explicit measurement-class clarification could still reverse the survivor relation;
- `reroute` when the current decision question is no longer deciding among live options but has become one selector-result declaration, publication-availability, or enactment problem that only borrowed order-effect language rhetorically.

Do not promote this line to the unmarked default unless those repaired limitations are live in the case.

Do not invoke this line merely because a case feels psychologically subtle. Invoke it when one changed order, framing, response pattern, or incompatible-question structure changes the comparison state or the survivor relation in the live choice.

Use the evidential comparison when its dependence assumptions suffice for the decision. If two approaches recommend different options, identify the assumption responsible and what could decide between their uses.

These approaches can model the same choice under different assumptions. A causal or order-sensitive model may reverse a recommendation. To claim that one model strictly refines another, compare their feasible possibilities for the same inquiry and interpretation under B.5.MR. Establish what the second preserves and which previously possible answer it excludes.
#### C.11:4.4 - Reroute as soon as the question stops being local choice

Use `C.11` while the question remains: from this current `OptionSet`, what should the `DecisionSubject` choose, and is another probe worth its cost before commitment?

Return the `ChoiceResult` with the evidence, information and action conditions on which it depends. Under C.43, a change of goal, means or observation can reopen just the affected part of a course of action. The whole control problem need never become one fixed option set.

Reroute immediately when the question changes:

- If the current rows are labels or fragments and the question is how several complete ways could obtain the same result, leave this pattern and work in `C.38` first.
- If a way to obtain the result still needs explanation, use `C.39`. If usable material needs feasible variation and examination, use `C.40`. Use `C.18` when the question concerns the generation account or archive/front stewardship.
- If the options already exist but the question is how broadly to keep exploring or exploiting the candidate pool, leave this pattern and work in `C.19`, where the next useful output is one explicit pool-policy result rather than one local `ChoiceResult`.
- If one option is already chosen and the question is how to sequence, budget, or enact that choice, leave this pattern and work in `C.24`, where the next useful output is one enactment-facing call plan or `CheckpointReturn`.
- If the question has shifted from deciding to declaring or naming selector-facing selected-set content, leave this pattern and work in `G.5`. Its next useful output may be a `Shortlist` or `RankedShortlist` when alternatives remain for later choice, a `JointUseSet` when every named member is included for one bounded use, a narrowed handoff, abstain, or escalation. None is one more local `ChoiceResult`.

  If that result already exists and the current question is presentation or availability to an audience, use `E.17` for the source-backed publication face and return to source and `E.24.PUB` for the publication occurrence and availability.

`ProbeBudget` covers observation and deliberation while the choice or reliance on it can still change. To decide whether to inquire, compare the whole course with acting now (§4.2.2). C.19 and C.24 can use the same comparison. Budgeting the execution of a settled choice belongs to C.24.

Outside this pattern remain candidate generation, pool-wide exploration policy, selector-facing set-result declaration, publication availability, and execution planning.

#### C.11:4.5 - Minimal inventory and mathematical floor

The minimum usable inventory for this pattern is:

- subject and option objects: `DecisionSubject`, `DecisionSubjectGranularity`, `OptionSet`;
- evaluative and epistemic objects: `PreferenceOrder`, `EvaluativeMeasure`, `BeliefState`, `OutcomeModel`;
- dependence and comparison objects: `InterventionModel`, `CounterfactualModel`, `SubjunctiveDependenceRelation`, `ChoiceRule`, `ChoiceResult`;
- probe and bounded-resource objects: `ProbeActionSet`, `ProbeBudget`, `CostToProbe`, `ValueOfInformation`, `ValueOfComputation`.

The applicable objects from this inventory are required because the decision record must carry one explicit path from the `OptionSet` through the `ChoiceRule` to the emitted `ChoiceResult`.

##### C.11:4.5.1 - Always explicit versus conditionally activated objects

A completed `C.11` decision record makes the following objects explicit. For a comparison sent while the decision is open, identify the usable premises and the missing basis under §4.2.4.

- `DecisionSubject` and `DecisionSubjectGranularity`;
- `OptionSet`;
- one evaluative basis through `PreferenceOrder` or `EvaluativeMeasure`;
- `BeliefState`;
- `OutcomeModel`;
- `ChoiceRule`;
- `ChoiceResult`.

The following objects activate when the case needs them:

- `InterventionModel` for causal repair;
- `CounterfactualModel` plus `SubjunctiveDependenceRelation` for success-first or predictor-coupled repair;
- For a live inquiry, identify its `ProbeActionSet`, `ProbeBudget` and `CostToProbe`. Use `ValueOfInformation` for new observations, `ValueOfComputation` for additional reasoning over available evidence, or both when the inquiry needs both.

Use these names or ordinary wording that makes the applicable objects and their roles in the comparison recoverable.

Immediate lexical commitments:

- the default chooser term is `DecisionSubject`, not `Agent`;
- `DecisionSubjectGranularity` identifies the unit to which the decision is attributed. A committee may decide for itself or on behalf of an organization under a mandate. Where scale matters, identify the actual part and whole. B.5.MR compares the levels of abstraction or refinement of two models for a given inquiry; the same chooser can use both models.
- use `A.6.P` if a relation's predicate or participants remain unclear, and `A.6.5` when its argument or slot structure needs clarification.

Local plain glosses for the load-bearing inventory:

- `DecisionSubject`: the system making the decision, which can be a person, an automated controller, a committee or another organized body;
- `DecisionSubjectGranularity`: the unit to which the choice is attributed in this arrangement. A committee member can submit an individual ranking and the committee can decide by vote;
- `OptionSet`: the concrete options already on the table now;
- `PreferenceOrder`: the current better-than / worse-than ordering over those options for this decision subject;
- `EvaluativeMeasure`: the explicit utility-style or desirability-style scoring measure used when the case needs magnitudes, thresholds, or trade-offs rather than only one ordering;
- `BeliefState`: the current uncertainty-bearing state about the world, the case, and the likely consequences of the options;
- `OutcomeModel`: the model that maps options plus the current uncertainty picture to the consequences that matter for this choice;
- `InterventionModel`: the part of the model that says how the world changes because one option is actually taken;
- `CounterfactualModel`: the model used to compare relevant non-actual alternatives or alternate decision procedures;
- `SubjunctiveDependenceRelation`: the dependence between this choice and one predictor, one linked chooser, or one structurally similar decision procedure when intervention talk alone is not enough;
- `ChoiceRule`: the rule for evaluating the current alternatives and any worthwhile probe, and for reaching one of the four result forms;
- `ChoiceResult`: the disposition that follows from applying that rule, with the grounds the receiving use needs;
- `ProbeActionSet`: checks, measurements, simulations or questions available while the choice or its warranted use can still change;
- `ProbeBudget`: the money, time, attention or delay available for those inquiries;
- `CostToProbe`: the resources an inquiry would consume, including the work or benefit displaced by its delay;
- `ValueOfInformation`: the expected gain from using an observation. Compare acting with and without the report after the same test if both are possible;
- `ValueOfComputation`: the expected gain from further reasoning on available evidence. To decide whether to pay for either, compare the attainable results of the courses on offer, counting each cost once (§4.2.2).

A person may make a decision, an organization may decide by an agreed procedure, or an automated controller may choose under delegated limits. An analyst, AI assistant or tool can also supply comparisons while another party decides. Identify the actual arrangement before attributing the decision.

This floor is enough to keep choice doctrine inspectable and stable. It does not yet assume one full branch-specific quantum-like package or one cross-scale geometry-heavy package.

##### C.11:4.5.2 - Boundary on multilevel and social-expectation doctrine

`DecisionSubject` and `DecisionSubjectGranularity` identify who makes the choice and whether it is an individual or collective decision. Several participants can contribute evidence or carry out the chosen course. Attribution to a larger system requires grounds for its decision, such as a collective rule or an authorized delegate acting within a mandate. When the parties retain separate authority, report their individual decisions and what those decisions settle together. A recommendation or its circulation leaves open whether the parties accepted it.

This minimal choice doctrine does not fully settle the broader questions that can accompany that chooser-bearing scope, including:

- collective aggregation doctrine over conflicting preferences or criteria;
- conflicts between the objectives of a participant, a group and a containing organization whose decisions are linked in this case;
- one full `ROE` or social-expectation structure for socially scaffolded choice;
- one full multilevel or geometry-heavy formal package for those cross-scale or cross-collective questions.

If one of these questions matters to the choice, retain the unresolved aggregation, social-expectation or multilevel premise and obtain its needed support. The local choice record alone does not settle it.

#### C.11:4.6 - Minimal decision tuple and finish condition

Can the recipient recover **who chooses, from which options, on what grounds, by which rule and with what result**? Use the meanings and conditions in §4.5.1 and the decision record in §4.2.5. Show how the rule yields the result under the applicable dependence assumptions. For a live inquiry resolve feasibility, cost and gain far enough to justify the choice. Retain the reasons and limits the recipient will need.

Name what to choose, which set to reject, which probe to make or where to take the question (§4.2.4). If one choice is required and the comparison leaves several open, distinguish ties, incomparability and uncertainty. Give what can be settled now, the missing premise or priority and who can decide.

