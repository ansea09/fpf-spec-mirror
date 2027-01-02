---
chunk_kind: "child"
pattern_id: "C.11"
pattern_title: "Decision Theory (Decsn-CAL)"
section_id: "C.11:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.11/C.11__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.11 — Decision Theory (Decsn-CAL)"
  - "C.11:4 — Solution"
line_start: 64900
line_end: 65296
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

*Whose choice is it? What could they do now? Which consequences would change with the choice? What might we learn in time, at whose expense? What could the chooser still do then? Which decision can we justify, and what would reopen it?*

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

Omit the tail when neither the comparison nor the result or its stated grounds rely on a causal claim. Otherwise supply the support (§7, CC-C11.15) or narrow the claim and reconsider what follows. A C.28 result does not choose, permit, or deploy an option; C.11 uses it with the other decision premises and may still select, defer, or abstain.

#### C.11:4.1 - Primary EntityOfConcern and admissible choice result

`C.11` governs theory-side choice among already-available options. Its selected decision result states what should be chosen from the current `OptionSet`, including whether further probing, information gathering, or computation is rational before the choice is fixed.

The OptionSet choice question begins only after an option set already exists. It does not form complete ways of obtaining one result, govern open-ended generation of options, or govern the execution order of a plan after a choice has already been made.

#### C.11:4.2 - Decision discipline over a live option set

Apply the `ChoiceRule` to the available `OptionSet`. A completed comparison yields one explicit `ChoiceResult` under that rule. If the basis still leaves the requested single choice open, §4.2.4 explains what to return to the holder now.

The following questions guide a first comparison. Trace which facts each answer needs and when the chooser must act. The order of presentation alone settles neither. If you need to describe the possible continuations, identify what permits each, where several results are needed together and when an earlier choice can reopen ([A.22.CGUS §4](https://fpf.tools/A.22.CGUS:4)). Distinguish those dependencies from the plan for this occasion and the work actually done.

1. **Identify the chooser.**
   Name the `DecisionSubject`. Use `DecisionSubjectGranularity` to identify the unit to which the choice is attributed in this arrangement. Establish what would give a decision effect and whose agreement it requires. When the comparison depends on an earlier decision or you are reporting one, establish what each participant actually decided. When a component acts for a larger system, check what the delegation covers. When several parties decide separately, establish what their decisions settle together (§5.3).
   Distinguish the chooser from participants who provide evidence, advice or execution. Use `A.13` for a disputed claim about agency and the applicable assignment or mandate for a claim about who can decide.

2. **Freeze the current option set.**
   Start with the choice at hand. Check what the chooser may select and which alternatives the task calls for comparing. Treat the available alternatives in this comparison as one `OptionSet`. For a claim about the whole permitted domain, establish what an omitted option could change. For one workable option, show how an eligible option achieves the intended result with the means available and complies with the applicable rules. To claim a greatest option under the governing preference, establish that it is at least as preferred as every eligible alternative. Under a partial order an eligible option is nondominated when no eligible alternative strictly dominates it. To name all options attaining a best value, account for other alternatives that could tie (§5.4).
   If the rows are only labels or fragments and the question is several complete ways to obtain the same result, stop here and apply `C.38`. Use `C.39` when a way to obtain the result still needs explanation, or `C.40` when usable material needs feasible variation and examination. Use `C.18` when generation-account or archive/front claims are needed.

3. **Make the comparison basis explicit.**
   Recover the chooser’s aims and deadlines from the assignment, applicable rules or the chooser’s own account. Check which terms apply together. Where the intended use is unclear, imagine the recipient has just the proposed comparison. What would they still have to work out or decide ([PSDA.11 §4.1](https://fpf.tools/PSDA.11:4.1))? Follow the work to what could change for those affected. Which priorities have they expressed and which govern this choice? Use a judgement already given where it applies. Honour any [separate duty to consult](https://fpf.tools/PSDA.21:4.2). If the rule is open, compare what each eligible option gains or loses on those aims. Where an unsettled trade-off could change the result and consultation is warranted, put the alternatives and the size of the differences to whoever can settle it in time. For instance, would avoiding a day of testing justify one more expected miss per hundred cases (§5.1)? Leave any missing priority open until settled. State the preference or measure, current facts and uncertainty, and the `OutcomeModel` used to estimate each option’s consequences. Trace how each option would be used. Check what could prevent it from working there and which rules or commitments would bar it regardless of its score. A preference can affect the ranking without ruling an option out. Apply the same interpretation, horizon and material assumptions across options.
   The comparison is not usable if some options are being judged under one belief state and other options under one later, unmarked update.
   Compare the same options under each credible model. Which choices survive a change of model? Find the assumption on which any reversal depends. A measurement may inform a parameter or test that assumption. A disputed preference or mandate requires its own decision.

4. **Which dependencies change the comparison?**
   For a prediction, use what observing the choice would tell you under the current `BeliefState`.
   For an intervention, set the action in the `InterventionModel` and trace what it changes (§4.1a).
   If the decision procedure itself matters, vary it in the `CounterfactualModel`. Use the `SubjunctiveDependenceRelation` to identify what else would vary with it, including a linked prediction or another choice.
   Start before the first act that could make the options diverge. Even a request for a forecast can change what others prepare or reserve. For each option trace what others would do in response and how this would affect the result the chooser needs. Hold fixed what the model leaves independent. Bring the forecast and its grounds back to the chooser while the proposal can still change ([C.43 §4.1.1](https://fpf.tools/C.43:4.1.1)). If a revision changes those grounds, compare again from the position now reached. Distinguish effects already incurred from those still conditional on the choice. Apply the same dependence assumptions across the options (§4.3).

5. **Compare a live inquiry alternative before commitment.**
   Could a plausible finding change the choice, the claim supporting it or its permitted use? If so, compare feasible inquiries with deciding now (§4.2.2). Identify whose resources it consumes. A mandatory check governs eligibility or use on its own terms. If a prerequisite remains unmet, keep the affected choice or use open, narrow it where permitted or select an eligible alternative.
   After a probe, update the comparison with what actually happened. With the action fixed, use A.15.2 to coordinate intended work or `C.24` to plan tool or service calls.

6. **Apply the `ChoiceRule` and report what it supports.**
   Report what the rule supports, why, and which assumptions and limits on use the recipient must retain (§§4.2.3–4.2.4). For a retained set, which choice, if any, remains before acting? When another party must decide, send the supported comparison even if the choice remains open.

##### C.11:4.2a - Receive heterogeneous premises without relabeling them as signals

An interesting observation, information-gain estimate, capability result, objective or reward, articulated former cue, or `C.17` characterization enters this pattern only under its exact source/result identity. Use `E.10.LRN` first when *learning* wording still hides that identity. Preserve the source and support needed for the bounded premise use. Reuse an adequate existing account; use `A.10` when the source-to-use account remains implicit or must be replayable. An applicable `RelianceDisposition` qualifies only that premise use.

An objective, reward, preference, or loss enters as the `EvaluativeMeasure`, `PreferenceOrder`, or `ChoiceRule` input it actually supplies and is not evidence by numerical form. When an `A.16.1` cue pack remains current as a source or provenance episteme, preserve that source identity and route the separately articulated endpoint result through its direct claim owner. A `C.17` novelty, surprise, use, or creativity characterization remains a characterization and does not license a move by itself.

No separate premise-qualification result sits between those owners and `C.11`. Use the qualified inputs to compare the options and any proposed inquiry. Return a `ChoiceResult` when justified. Otherwise give the comparison so far and say what remains open and who can settle it (§4.2.4). When the missing comparison basis is specifically what a finite candidate contributes relative to the current configuration, use `C.11.CRC` to construct that ordinary comparison claim and return here. If every premise and the finite comparison are already explicit, proceed directly.

When a later outcome must first be compared with an earlier decision's actual relied-on basis, use `C.11.DBR` to localize the material difference and preserve unaffected uses. Return here when the current chooser, finite `OptionSet` and comparison basis are available. This prepares a particular reconsideration; it adds no qualification layer for otherwise ready premises.

##### C.11:4.2.1 - Well-formed comparison state


Well-formedness constraint: a live `C.11` comparison state is usable only when the decision record states the following, subject to the stated condition on inquiry:

- one `DecisionSubject` at one `DecisionSubjectGranularity` for the choice being represented. When the receiving outcome requires several independent choices, use the respective subjects and establish how their decisions combine.
- one current `OptionSet`;
- a shared `PreferenceOrder` or `EvaluativeMeasure`, `BeliefState` and `OutcomeModel` for each comparison. Retain the alternatives where these grounds remain disputed.
- dependencies modelled together within each comparison, with grounds for any change between comparisons;
- when an inquiry alternative is live, an account of its feasibility, cost and possible contribution to the choice; when a decision or later use needs a retained inquiry limitation or reason, that minimum content in the same decision result.

C.11 requires no entry or waiver solely because no inquiry took place. Keep any explanation or record required by the applicable procedure.

The comparison is unfinished when:

- the comparison moves between a participant’s preference and the collective decision without establishing whose rule applies;
- the option set is still changing while the record also claims to rank the options;
- an update has been applied to only some options and could alter how the others compare;
- an added dependence is unexplained or a material one is missing;
- the record recommends an optional inquiry without grounds for its feasibility and worth (§4.2.2).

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

**What does keeping several options mean?** A rule can treat two options as equally good or leave them incomparable even with complete information. With incomplete information, compare the results the rule would give under the possible resolutions of the missing facts. For a requested set, which options belong under every resolution, and which under at least one? If these two sets agree and there is at least one possible resolution, the set is settled even if some pairwise comparisons remain open. If they differ, take an option in the difference. Find what admits it on one account and excludes it on another. That difference matters to the set. A requested explanation or a single choice can call for further distinctions.

**Will the ranking survive a change in the mix of work?** For a difference of averages, divide the new workload into groups so that each case counts exactly once. Use the same group shares for both options. Estimate or bound the difference within each group on comparable cases. Include groups absent from the earlier comparison. Multiply the bounds by each group’s share and add the lower and upper bounds separately. If the resulting interval settles the comparison, stop there. Otherwise check which differences can occur together before claiming that the order can reverse. If only one group lacks data, work back from a tie to the difference in that group that would cancel the advantage elsewhere (§5.2).

Establish which options the rule retains and why. When the recipient requires one course, identify the applicable priority, tie-break or decision still needed. A request for a set can be settled while the choice of one member remains open (§5.4).

##### C.11:4.2.2 - Probe-worthiness rule

*What could I do now? What could I find out, and how? Who could act on the answer with the means left then? Would a different test, a different report or a change before testing let us do better?*

**Work from the later choice.** Start from a choice still open, an option you had to set aside or a proposed inquiry that might open another option. Trace the case for or against it back to a premise in doubt or a consequence you still need to work out. Work out which finding could change the choice or supply missing grounds. Check who could obtain it and by when. Try the response that might then justify the inquiry. Can the chooser still take it after the test? Check separately what the inquiry could establish about the earlier situation and what the chooser could achieve afterwards (§5.1).

* Start with what you could do without the probe, including any permitted stop. A binding test still governs the use it covers. For each proposed probe, work out what it leaves available, including any new options. Include what it would take to recover a lost option ([C.11.CRC:4](https://fpf.tools/C.11.CRC:4)).
* Group the possible outcomes by everything the **chooser** could distinguish in time, including a missing report if possible. Seek one response the chooser could select and carry out in every case in the group. For a guarantee it must also secure the result in every case. If even a fully informed chooser could fail for lack of a suitable action, change the means or the probe if that guarantee is required. For a promised chance of success, keep every case that can arise and check the chances under one rule below. If the difficulty arises only on grouping, try conveying the missing distinction or moving the choice ([C.43:4.2–4.3](https://fpf.tools/C.43:4.2)).
* For an optional next probe, require a feasible inquiry within `ProbeBudget`, a plausible finding that could change qualification, preference, a tie, rejection, warranted use or the question itself, and grounds for judging the gain worth the full `CostToProbe` under the chooser’s rule. If the rule compares guarantees, try to defeat each immediate response with a possible failure. Can a feasible plan using the report secure the required result throughout, including the cost and time limits? If the rule compares expected losses, use the calculation below. A ranking alone gives no sizes of gains to average. Count delay and displaced work once. If only the intervention helps, compare it as an action. Estimate the value of information or computation at the precision the choice needs. Uncertainty alone gives no reason to probe. If neither a choice nor a further probe is justified, identify the missing grounds (§4.2.4).

**How much could the test and its report cost us?** Suppose one chooser minimizes expected loss. For the following calculation take a finite set of readings and responses. Give each possible reading under full reporting one row `r`, with probability $p_r \ge 0$. Here a reading includes everything else the chooser can distinguish then. In each row mark the available responses $A_r$. Use all rows for feasibility and for intersections of response sets. Only rows with $p_r > 0$ enter the sums below. In those rows enter the expected loss $L_r(a)$ from each available action `a` given that reading. Allow for what the test itself changes. Use §4.1a for claims about effects. For an action that may fail, include the consequences of failure. An unavailable response has no entry. If performance is required even in admitted circumstances assigned probability zero, restrict the responses to those meeting that duty wherever the chooser cannot tell those circumstances apart from others. For a distinct reading of probability zero, keep its permitted responses as a constraint on each proposed commitment, group and message below. All those responses tie for the expected-loss calculation. The reading adds no term to the sum.

Check for empty rows first. Include stopping if permitted. If any row still lacks a response, this test leaves no feasible rule. Can the chooser combine any available response in one row with any of the available responses in the others? A promise about success over several readings can constrain that combination. Begin with the case of free combination. With a separate test cost `c` in the same units, the least expected loss is

$$
c+\sum_r p_r m_r, \qquad m_r=\min_{a\in A_r} L_r(a).
$$

Each row contributes at least its weighted minimum. Taking a minimizing response in each attains the sum. Compare with the best attainable loss without testing and with the other probes, rebuilding the rows for each. A change in what the test leaves available can outweigh the benefit of knowing the result ([C.43:4.4](https://fpf.tools/C.43:4.4)).

**What must we reserve before we can know which response we need?** Suppose the chooser must make one commitment before receiving the report. Try each available commitment in turn. For that commitment build the table above. Include a missing report if possible. Can the chooser respond in every row? If so, find the least expected loss for that table, including the commitment and test costs once. Compare these complete proposals with each other and with acting now.

**How much does committing early cost us?** Suppose we have a finite list of reservations and at least one feasible plan. Use as reports everything the chooser can tell apart in time to respond. Suppose all reservations leave the same possible reports with the same positive probabilities. Keep the independent choice of response for each report as above. For each report mark every reservation giving the lowest attainable loss for that report, including all costs on the same scale. Start by allowing a different reservation for each report. Average the row minima with the report probabilities. This gives a lower bound on expected loss under the same terms. We can attain it with an advance reservation exactly when one reservation is marked in every row. It then suffices to book that one and use a best response on each report. Any feasible reservation missing a mark loses on at least one report and cannot make up the difference elsewhere.

Subtract this bound from the least expected loss with one advance reservation. If the difference matters, ask [what could be booked without settling its use](https://fpf.tools/PSDA.5:4.2). Price the supplier’s new terms. Moving the booking can change availability or cost. If it does, or the booking changes what we can learn, rebuild the tables. [A smaller gain can still justify the test](https://fpf.tools/C.11.DUA:5.2).

**Now keep the test fixed.** Still allowing independent choices, merge readings into groups. Assume that this changes only what the chooser can distinguish. A group `G` needs one response available in all its rows. If there is none, the proposed report fails. Otherwise find the smallest weighted excess over the separate minima.

$$
D(G)=\min_{a\in\bigcap_{r\in G}A_r}\sum_{r\in G} p_r\big(L_r(a)-m_r\big).
$$

Sum these extra losses over the disjoint groups. One group covering all rows represents a withheld report when the chooser has no other clues. Each term is nonnegative and each row in the sum has positive weight. So **a summary preserves the minimum exactly when every group has an available response minimizing loss in every positive-weight row of the group**. That response must also meet any duties on readings of zero weight in the group. Keep all ties when looking for that response. Check a secondary criterion separately. If the shorter report also saves a fixed fee, how much must it save? At least the sum of the extra losses to break even.

**A report worth receiving can come from a test worth declining.** Before ordering a test, compare three attainable courses from the same starting point, including costs. Let their least expected losses be `N` without testing, `H` after testing with the result withheld, and `R` after testing with the result reported. The gain from ordering the test with its report is `N − R = (H − R) − (H − N)`. The gain from arranging disclosure, `H − R`, can be outweighed by the cost of testing and the opportunities it removes (§5.1). If the test has already taken place, use what is known now and compare the remaining choices. If one course is impossible, compare the feasible alternatives directly.

**What should the tester send?** If the tester knows the row and this message is the chooser's only clue, mark every minimizing response in each row. Find response columns that cover all rows with marks. To preserve the minimum, the response chosen for each message must be marked in every row using it. Conversely the tester can send the name of a covering column marked in the actual row. If any such assignment can be sent and used, the smallest cover gives the least number of distinct messages ([C.39:4.3.4](https://fpf.tools/C.39:4.3.4)). For a later revision, take rows receiving the same message. Compare the responses still available in those rows, updating the losses for any change in the facts, probabilities or priorities. Mark the minima again. Group the rows by what the recipient could still tell at the time of choice. If a group has no response marked throughout it, find out what evidence could still separate it into groups that do. Secure that evidence before it disappears ([C.11.DBR §4.2](https://fpf.tools/C.11.DBR:4.2)). A separate demand for grounds can require more even when the response stays the same.

For a given grouping one scan of the table suffices to exclude unavailable responses and total the losses by group and column. Finding a smallest cover can cost much more. Try a known rule before optimizing. Any cover gives an upper bound. Rows with pairwise disjoint sets of marks require separate messages. Stop when the bounds settle the choice. Include the work of obtaining the entries and using the rule. If reporting changes rights, means or deadlines, rebuild the comparison.

**What if the chooser will learn the price later?** Keep the finite comparison and assume each reading considered here has positive probability. Suppose one unchanged response minimizes expected loss among the old options on every reading. Someone has devised an alternative. For each reading, how much would switching save? Subtract the expected loss under the new action from that under the old one on [comparable grounds](https://fpf.tools/C.11:4.3.2). Leave out only the price paid to switch. Treat ties among the old options as settled by the common response unless you owe the full choice. Assume both actions remain available, the price affects only the cost of switching and we can decide separately on each reading. Choose the new response if the saving exceeds the price and the old one if the saving falls short. Either will do at equality.

If the tester can learn the price first, a recommendation can suffice when one best action is enough. Suppose instead the tester knows the saving and must send one message before knowing the price. The chooser will have just the message and the price. Require a best response for every pairing of a listed price and a saving. Suppose all these pairings are possible and learning the price leaves the saving unchanged. If the only goal is to preserve minimum expected loss, the same argument applies when each pairing has positive probability. Otherwise check which responses are owed on zero-weight pairings (§4.2.2) before counting messages. Which savings can share a message? No possible price may fall strictly between two of them. That price would require opposite decisions. Otherwise switch if the price is at or below the smallest saving in the group and keep the old response if it is higher.

For finite lists, sort the savings. Starting with the least, group as many consecutive values as this rule allows, then repeat. Each new starting value was the first that could not join the preceding group. Some possible price therefore lies strictly between those two groups’ starting values. Thus every pair of starts needs distinct messages. One message per group achieves this minimum if the tester may send it and the chooser can use it in time. To identify a tie between switching and the common old response, group only savings giving the same verdict, including equality, at every price. If the chooser needs all best actions, group readings only when the winning sets agree at every price. Where the old response wins or ties, include every old action tied with it. Can the tester tell the required sets apart? If asking for the price changes the offer or the observations, compare the [actual procedures](https://fpf.tools/C.11.DUA:4.2.2).

If the report could change only this choice, [bound its value](https://fpf.tools/C.11.DUA:4.2.3) at each price the chooser would learn anyway. Use the savings possible at that price. The largest of those bounds applies even before we know how often each price occurs. If we must pay to learn the price too, compare the whole arrangements. If the act of selecting a reading conveys information, [include that selection in the comparison](https://fpf.tools/C.16.RM:4.3).

**What if one promise links the responses?** A minimum chance of success for each recipient can constrain what the chooser does on several readings together. For each circumstance the promise covers, calculate the chance of success over the readings that can arise there ([MMP.8 §4.4](https://fpf.tools/MMP.8:4.4)). With a finite list of fixed rules, retain those meeting every promise and compare their expected losses. When the chooser may use an independent draw, consider the permitted distributions of actions as well. A draw between instructions that each miss a different target can meet both. If no rule qualifies, revisit the test, the means of responding or the promise with whoever can change it.

**Can we shorten the report and still attain the minimum?** Suppose the only change is to merge readings that the chooser could previously distinguish. Keep a rule if it prescribes the same response throughout each group. Such a rule can run on the shorter report. Conversely every rule using the shorter report gives one of these rules on the full readings. So an attained minimum survives exactly when **one of the best complete rules** survives. Picking responses from different best rules can break a promise (§5.5).

**Who may draw lots?** Consider one decision. The tester knows the reading and the message is the chooser’s only clue. Suppose the verdict on a rule depends on the distribution of actions given each reading, and the permitted draws have no other effect. Count a fixed action as a distribution giving it full weight. Compare prescribed distributions even when two actual draws happened to give the same action.

* If the tester sends one fixed message per reading and the chooser can implement each prescribed response, find a best rule using the fewest distinct responses. Sending the response as the message attains that count. Fewer messages cannot specify that many different actions or distributions.
* If the tester can also draw, try a list of messages with one permitted response per message. For each reading, can the tester mix those responses in permitted proportions to give the distribution required by the rule? Every such arrangement gives that mixture by conditioning on the message. Conversely the tester can send a message with its assigned probability and the chooser can carry out its response, using an independent draw if needed. With unrestricted proportions, the shortest list whose mixtures give all the required distributions for **one** best rule suffices and is necessary. For fixed actions at the receiving end, that rule needs one message for every action used with positive probability anywhere (§5.5).

Check that the messages can actually be used and sent in time. A shared draw available to both parties, a need to justify each action or a rule governing several actions together or the probabilities of their selection can change the comparison. In that case work from what each party can tell and what the complete arrangement must preserve.

This test concerns one further inquiry. For a sequence of observations and actions, preparation across several decisions or separate choosers, construct and compare whole continuations (C.43). Use C.24 when the answer affects only how to plan tool or service calls for an action already chosen.

##### C.11:4.2.3 - `ChoiceRule` versus `ChoiceResult`

The `ChoiceRule` says how to use the comparison basis, dependence assumptions and any probe appraisal. The `ChoiceResult` records what follows here and why. It may advise a later chooser or take effect through a delegated procedure. Establish which happened from the procedure or decision.

Apply §4.2.4 to obtain one of four results. “Keep thinking” leaves the comparison unfinished. Identify what is missing.

##### C.11:4.2.4 - Closure rule over the current `OptionSet`

**Close a local choice** on a stable `OptionSet` under common grounds, prerequisites and rule. Before choosing now or rejecting the set, establish why no available optional inquiry in scope, including one that could reverse a rejection, warrants its cost (§4.2.2). A bound may settle many at once. For expected loss with unchanged actions and consequences include in the state every distinction bearing on losses that the inquiries could reveal. Subtract the expected loss of choosing optimally with full knowledge of the state from the loss expected on acting now. No informed response beats the minimum in the actual state, so information alone can save at most this difference. Compare with costs in the same units. Check ties under the full rule. Recalculate if inquiry changes what can be done.

* `choose now`. Give the eligible preferred option or the set the task accepts and the grounds for retaining it. Distinguish ties and incomparable pairs. Which comparisons depend on unresolved facts? Could they change the requested set or its use? Retain the outcome of a live inquiry comparison and any limitation the recipient needs.
* `reject current set`. Show why each option fails. Reasons may differ. If work continues, identify the question to take up next.

**Investigate before choosing** (`probe again`) when the next probe meets §4.2.2. Name it, the gap it could resolve and why the gain warrants the cost. If an inconclusive answer matters, say what it would leave open.

An empty field creates no obligation to search for probes or excuse their absence. Neither does it exclude a feasible inquiry already at issue.

**Another question is current** (`reroute`). Use this result when applying the rule shows that the choice as framed no longer addresses the work required. What would a choice among these options leave unresolved? Name the question to settle instead, the result needed and a way to obtain it (§4.4). Keep what the comparison established and say what would make the choice relevant again, if anything.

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
  applicable intervention, counterfactual and subjunctive dependencies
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
  selectedOption or retainedOptions or rejectedCurrentSet or nextProbe or
  changedQuestion(question, resultNeeded, applicableMethod, usableInputs, whenToReconsider),
  grounds for this disposition under the current rule
)
```

Exact syntax is unnecessary. The chooser, options, shared comparison basis, `ChoiceRule` and `ChoiceResult` are required. Inquiry content is required only under the stated condition; an absent block requires no placeholder or omission explanation. Use `retainedOptions` when the task accepts that set. Say which comparisons are settled and how. If one option is required and no result is warranted, give the comparison so far, what is still needed and who can settle it (§4.2.4). If an existing record uses `retainedTieSet`, check its rule and grounds before treating any pair as tied. The field name alone cannot settle how the alternatives compare.

For a record with `reroute` and `rerouteOwner`, keep the original entry. Use the cited work and the grounds recorded at the time to establish whether the comparison itself displaced the original question, the work moved on after a decision or rejection, or the comparison could not yet start (§4.4). Keep any settled result. A method name may suggest where to look. Leave any missing grounds, assignment or condition of return open.

Use branch language only when it changes the comparison being performed.

##### C.11:4.2.6 - Resource-aware choice over an archive or front

Identify the `Front`, `Archive` or combination supplying the options. Use one explicit comparison rule over that source. Apply §4.2.2 to any further observation or calculation. An inquiry may be worth its cost for what it could change on a future front. That judgement leaves the present `DominanceSet` and the declaration of any shortlist to their own rules. Give the grounds if one candidate still warrants a probe. A possible future place on the front establishes no membership today.

- For an actual `A.19.SelectorMechanism` application, retain its set-returning declaration and bindings:
  - `A.19.SelectorMechanism` remains the cited set-return floor
  - `SelectionSlot` remains the selector output floor
  - if later selector-facing set-result declaration is required, that set-returning floor may support one `Shortlist` or one `RankedShortlist` in `G.5` rather than one forced single winner

#### C.11:4.3 - Dependence layers and neighboring repairs

**Apply the same choice rule after modelling the dependencies.** Find what could alter the decision. A possible reversal makes the inquiry relevant. To recommend `probe again` establish its worth under §4.2.2. To `choose now` or reject the options, apply §4.2.4. Return any missing grounds. When the task changes, use §4.4 to see what has already been decided and whether the comparison itself showed a need for a different question.

##### C.11:4.3.1 - Classical evidential baseline

What would learning which option the chooser took tell you about the likely consequences? Use the same prior information and outcome model for all options. For a finite comparison under expected utility, take an option with positive probability. Keep the cases in which the chooser takes it and divide their probabilities by the probability of that choice. These weights sum to one. Multiply each weight by the utility of the outcome in that case and add. Under the evidential rule, prefer the options with the greatest such average among the eligible alternatives. Prediction alone stops before that preference. A choice given zero probability has no average by this calculation. Establish the missing grounds before ranking it that way.

Which differences between the groups were already present before anyone acted? Could those differences influence both the choice and the outcome? Check whether further observation could distinguish rival predictions. To compare what setting the action would do, use §4.3.2.

##### C.11:4.3.2 - Causal repair

Use an `InterventionModel` when the decision turns on an effect of acting.

Compare the effects of setting each action under the same initial conditions. To compare interventions on the same utility scale as in §4.3.1, use one common distribution of starting conditions for all the actions. Within each condition use the outcome probabilities under that intervention to calculate the average utility. Average those results with the common starting weights. If all the actions leave the outcome distribution and utility unchanged within each condition, this comparison gives a tie. The averages in §4.3.1 can still differ because the choices select different mixtures of starting conditions. Use available evidence to identify or bound the effects (C.28 §4.4). What still needs resolving for this choice?

##### C.11:4.3.3 - Success-first or subjunctive repair

Use a `CounterfactualModel` plus a `SubjunctiveDependenceRelation` when Newcomb-like, blackmail-like, or other predictor-coupled cases remain under-described by the older evidential-versus-causal split.

For each possible procedure find the choices and predictions linked to it. What would the resulting combination achieve? Check the assumed link. If changing the procedure could leave the prediction fixed, compare that model too. Where no such dependence matters, the ordinary comparison suffices.

##### C.11:4.3.4 - Active-inference neighboring repair

Consider active inference when what the chooser does changes what they can sense or learn next, including how others may respond.

Work forward from a possible action to the observations and responses it makes available. Work back from the next choice. Would a different observation, a changed expectation about a role or another participant’s response alter the action to take now? Allow for opportunities lost during the delay. A group can teach members what to watch for and which observations to pass on. To examine a proposed regime of expectations (`ROE` or `SocialExpectationRegime`), trace the expectation to what each participant seeks or ignores, then to what the chooser could learn from their reports. Could the practice itself keep evidence against that expectation from reaching the group? Compare an available way to look for what was missed. Where the choice needs a full model of how the group acquires and revises these expectations, supply it separately.

`C.11` keeps the choice question visible there, but `A.13` still governs the narrower question of what kind of agent or agential system is in play. For measured characteristic and evidence claims, use `A.17` for Characteristic identity and arity, `A.18` for Scale and Coordinate bindings, `A.19` for the declared space and reusable predicate, `C.16` for the measurement account, and `A.10` for bounded reliance on the evidence. Use `C.24` to plan tool or service calls for the chosen action.

Do not invoke this line only because one agent is acting in the world. Invoke it when embodied coupling, online updating, or explicit social-expectation pressure changes what the chooser should do now from the current `OptionSet`.

##### C.11:4.3.5 - Quantum-like neighboring repair

Bring the quantum-like line into view when context effects, order effects, response-replicability tension, or incompatible-question structure change the comparative state enough that one simple commutative probability reading no longer fits.

Compare the rankings in each relevant order or frame. Recover the premises available at each judgement. Recover what the first question revealed. If possible, compare the next judgement with one made on the same facts without that prompt. Use the reasons given at each step, the information shown and the options still available then to investigate whether attention, priorities or available actions changed. Keep rival accounts open when those traces do not distinguish them. The later answer alone can leave the initial preference open. What order, if any, does the decision require?

An ordinary model that remembers the question and its answer can also allow the next answer to depend on their order. What would a more restrictive model predict across orders? For two binary questions, [C.26 §4.6](https://fpf.tools/C.26:4.6) derives a test using the chance of disagreement. When the restriction fits and has grounds, check which options the resulting comparison supports. Agreement with that prediction alone leaves the competing explanations open.

If an ordinary update explains the difference, use it. A change of order can instead change what either answer measures. Establish that difference before relying on a comparison across orders (§12a).

Use the evidential comparison when its dependence assumptions suffice for the decision. If two approaches recommend different options, identify the assumption responsible and what could decide between their uses.

These approaches can model the same choice under different assumptions. A causal or order-sensitive model may reverse a recommendation. To claim that one model strictly refines another, compare their feasible possibilities for the same inquiry and interpretation under B.5.MR. Establish what the second preserves and which previously possible answer it excludes.
#### C.11:4.4 - What remains of the choice when the question changes?

Use `C.11` while the question remains: from this current `OptionSet`, what should the `DecisionSubject` choose, and is another probe worth its cost before commitment?

Start with what happened to the original choice. If there were only fragments when you needed complete options, use C.38. There is no comparison result yet. If the rule already supported rejection, keep that rejection even if you now need new options. Likewise, planning how to carry out a decision leaves the decision in place. Record a change of question as the comparison result only under §4.2.4.

Which earlier facts, limits and conclusions still hold for the new task? Check what each depended on. Work back from the next choice, if one remains. What would have to be known and which actions would still have to be available then? If someone must return, establish who can notice the change and reconsider in time. Under C.43, a change of goal, means or observation can reopen just the affected part of a course of action. The whole control problem need never become one fixed option set.

Choose the method by the result now needed.

- If the current rows are labels or fragments and the question is how several complete ways could obtain the same result, leave this pattern and work in `C.38` first.
- If a way to obtain the result still needs explanation, use `C.39`. If usable material needs feasible variation and examination, use `C.40`. Use `C.18` when the question concerns the generation account or archive/front stewardship.
- **What can we now try because the first choice worked?** Follow the result to someone who could use it. What can they now distinguish or do? Where would that have helped, even in work that [already succeeded](https://fpf.tools/C.40.NP:4.2)? If together you devise a new option, find [which comparisons still hold](https://fpf.tools/C.11.DBR:4.2). Could a reading that made no difference before now tell you when to use it (§4.2.2)? If the aim itself changes, find out who can agree to it and what is still owed under the earlier decision.
- If the options already exist but the question is how broadly to keep exploring or exploiting the candidate pool, leave this pattern and work in `C.19`, to establish what to do with each affected part and whether the commitments fit together. A local `ChoiceResult` answers a different question.
- Once the action is fixed, use A.15.2 to coordinate intended work. For the order, budget or checkpoints of tool or service calls use `C.24` for a call plan or `CheckpointReturn`.
- If the question has shifted from deciding to declaring or naming selector-facing selected-set content, leave this pattern and work in `G.5`. Its next useful output may be a `Shortlist` or `RankedShortlist` when alternatives remain for later choice, a `JointUseSet` when every named member is included for one bounded use, a narrowed handoff, abstain, or escalation. None is one more local `ChoiceResult`.

  If that result already exists and the current question is presentation or availability to an audience, use `E.17` for the source-backed publication face and return to source and `E.24.PUB` for the publication occurrence and availability.

`ProbeBudget` covers observation and deliberation while the choice or reliance on it can still change. To decide whether to inquire, compare the whole course with acting now (§4.2.2). C.19 and C.24 can use the same comparison. C.24 budgets the tool or service calls needed for a settled choice.

Outside this pattern remain candidate generation, pool-wide exploration policy, selector-facing set-result declaration, publication availability, and execution planning.

#### C.11:4.5 - Minimal inventory and mathematical floor

The minimum usable inventory for this pattern is:

- subject and option objects: `DecisionSubject`, `DecisionSubjectGranularity`, `OptionSet`;
- evaluative and epistemic objects: `PreferenceOrder`, `EvaluativeMeasure`, `BeliefState`, `OutcomeModel`;
- dependence and comparison objects: `InterventionModel`, `CounterfactualModel`, `SubjunctiveDependenceRelation`, `ChoiceRule`, `ChoiceResult`;
- probe and bounded-resource objects: `ProbeActionSet`, `ProbeBudget`, `CostToProbe`, `ValueOfInformation`, `ValueOfComputation`.

For a completed comparison, show how applying the `ChoiceRule` to the `OptionSet` on the stated grounds supports the `ChoiceResult`. Where the comparison could not begin, explain what was missing (§4.4).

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
- `DecisionSubjectGranularity` identifies the unit to which the decision is attributed. Where scale matters, identify the actual part and whole. B.5.MR compares the levels of abstraction or refinement of two models for a given inquiry; the same chooser can use both models.
- use `A.6.P` if a relation's predicate or participants remain unclear, and `A.6.5` when its argument or slot structure needs clarification.

Local plain glosses for the load-bearing inventory:

- `DecisionSubject`: the system making the decision, which can be a person, an automated controller, a committee or another organized body;
- `DecisionSubjectGranularity`: the unit to which the choice is attributed in this arrangement (§5.3);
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

**How should we reach a decision together?** If an existing procedure meets the need, apply it. To [choose or revise the procedure](https://fpf.tools/C.11.GD:4), try using the answer. Do we need authority to act, a consistent set of judgements, an order of preference or a single choice? Who can put forward another option or require a reconsideration? When considering an offer, ask these questions on both sides. Each side may need a decision of its own.

For connected judgements, try to find a combination of answers the group must never adopt. Could the rules for the separate questions let them all through, even if no member held that combination? If you can propose a different procedure, compare changes to who considers which questions, which premises to decide together or what to leave open. Check who could authorise the change. A vote on whether to undertake the work can settle that choice without establishing that the group can perform it.

#### C.11:4.6 - Minimal decision tuple and finish condition

Can the recipient recover **who chooses, from which options, on what grounds, by which rule and with what result**? Use the meanings and conditions in §4.5.1 and the decision record in §4.2.5. Show how the rule yields the result under the applicable dependence assumptions. For a live inquiry resolve feasibility, cost and gain far enough to justify the choice. Retain the reasons and limits the recipient will need.

Name what to choose, which set to reject, which probe to make or why another question is current. For the last, recover what is needed next, how to obtain it, what is still usable and when to reconsider (§§4.2.4, 4.4). If one choice is required and the comparison leaves several open, distinguish ties, incomparability and uncertainty. Give what can be settled now, the missing premise or priority and who can decide.

