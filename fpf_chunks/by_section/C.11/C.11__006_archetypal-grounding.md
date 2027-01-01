---
chunk_kind: "child"
pattern_id: "C.11"
pattern_title: "Decision Theory (Decsn-CAL)"
section_id: "C.11:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.11/C.11__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.11 — Decision Theory (Decsn-CAL)"
  - "C.11:5 — Archetypal Grounding"
line_start: 65095
line_end: 65165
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

### C.11:5 - Archetypal Grounding

#### C.11:5.1 - System grounding

A research team already has three experiment plans on the table. The option set exists. The question is to decide which plan to run and whether one more measurement is worth the delay.

**Comparison.** The team can choose among three feasible plans. It first minimizes the predicted number of missed defects per 100 reference cases. For equal expected loss it prefers an earlier finish. Its current estimates use two equally likely calibration states.

| Calibration state | Plan A | Plan B | Plan C |
| --- | ---: | ---: | ---: |
| First | 4 | 2 | 5 |
| Second | 6 | 5 | 3 |

On this basis, A averages 5 misses, B averages 3.5 and C averages 4. If the team must choose now, its rule selects B.

**Probe.** A one-day calibration run identifies the state before commitment. Assume it preserves all three plans and their losses. Choose B in the first state and C in the second. The expected number of misses falls to `(2 + 3)/2 = 2.5` per 100. The day fits the budget. This gain justifies the delay under the team's rule. Its `ChoiceResult` is `probe again`. If the run is unavailable, choose B now.

**Could the technician send just the instruction?** For this choice, sending “use B” or “use C” works if the technician knows the rule and the team can rely on the message. In this example the two instructions even distinguish the states. Sending just “calibrated” merges the two rows. B then costs an extra `(5 − 3)/2 = 1` expected miss. C costs `(5 − 2)/2 = 1.5` extra and A costs still more. B is best again. The gain disappears.

**Now change the test.** Another run reports the very same state but consumes the last part needed only for C. Even with the full report the team would use B in both states. If this is the only run available and serves no other purpose, choose B without it. Could we reserve a replacement first? Compare the burden of doing so and testing with the one expected miss we could then avoid.

**Can a useful report come from a test we should decline?** Suppose the run instead consumes the part needed only for B. After that run, without a report we choose C and expect 4 misses. With the report we choose A or C according to the state and expect `(4 + 3)/2 = 3.5`. Getting the report is worth half a miss if the run is compulsory. If we can skip the run, B already gives 3.5. If testing would finish later, the tie favours B now.

After a run, check the result and the means left. If the original calibration unexpectedly used up the part needed for C, the second-state reading can stand while the instruction to use C needs revision ([C.11.DBR:4.2](https://fpf.tools/C.11.DBR:4.2)). In [C.11.DUA §5.2](https://fpf.tools/C.11.DUA:5.2) both states can give the same instruction. Then keeping only that instruction could prevent a later revision.

**When the object itself is at stake.** A test can establish that the only specimen met the specification while destroying it. That can settle a question about the specimen’s past and leave nothing to deliver. For a delivery decision, check whether an alternative test or a replacement still allows performance in time (§4.2.2).

#### C.11:5.2 - Episteme grounding

A planning team has three models for predicting restart delays. It needs one forecast for the staffing decision due tomorrow. For this use the team judges a model by its mean absolute timing error on comparable held-out shifts.

**Comparison.** Under the agreed mix of shifts the three models miss restart time by 6, 3 and 5 minutes on average. All three can supply the forecast in time. The current comparison supports model 2. Choosing it for staffing does not establish which mechanism caused the delays.

**When another comparison matters.** Suppose tomorrow’s roster includes a previously unrepresented shift. What is different about the new shift? Look for logs of shifts with those staffing and operating conditions. Before commissioning a comparison, check whether the logs can be obtained, assessed and used before the roster is fixed and what change in staffing could justify the effort. For a feasible comparison, recover the inputs that would have been known at forecast time and the actual restart times. Use the same comparable held-out cases and revised mix for all three models. If the new shift lacks observations, compare the models in pairs. Multiply the shift’s share by justified lower and upper bounds on the difference in their mean absolute errors there. Add that range to the difference on covered shifts, weighting those shifts by their shares of the new mix. For example, suppose the old mix still describes four fifths of tomorrow’s work. Model 2’s two-minute advantage over model 3 there contributes 1.6 minutes. A disadvantage of eight minutes on the new fifth would just cancel it. A bound strictly below eight on that disadvantage suffices to rank these two. If the needed bounds are unavailable or leave the order open, retain that uncertainty.

**Result.** For the original mix, choose model 2 on its lower error. For the changed mix, return `probe again` if the log comparison is feasible and worth doing. If the logs are unavailable and the previous order cannot be supported for the new mix, report that limit to the planner.

This pattern governs neither open-ended hypothesis generation nor operational rollout. Those questions stay outside this pattern even when the decision later feeds them.

#### C.11:5.3 - Collective and contextual grounding

A clinical board must decide whether to escalate a patient now or order one more test. It is the board that must choose. In this case its judgement shifts when it considers prognosis before risk or risk before prognosis. Before using either ranking, distinguish a new fact elicited by the discussion from a change of ranking on the same information. Which comparison can support the decision in time, and would another examination change what the board should do?

Identify who will decide at the scale of the decision: the board is the `DecisionSubject`, and `DecisionSubjectGranularity` records that collective scope. For the available actions in the `OptionSet`, distinguish the board’s current information (`BeliefState`) from the expected consequences (`OutcomeModel`). Include available tests in the `ProbeActionSet` while they could inform the choice. For an optional test, compare acting now with what the board could still do by the deadline under each possible report, including no timely report if that can happen. Recommend the test only if that gain warrants its full `CostToProbe` (§4.2.2).

Changes in the patient or the board’s information can change which actions remain available and what to expect. Where the records permit, reconstruct the order, premises and timing of each judgement. Compare orders with equivalent information and account for carry-over from earlier judgements. A difference alone cannot identify its cause or establish a need for active-inference or quantum-like models.

If the ranking still turns on the frame, identify the grounds for choosing one. Apply §4.2.4 to any further inquiry or decision. In the absence of grounds, report what remains unresolved.

Depending on what the board establishes, it might record

- `ChoiceResult = probe again. A missing entry on what the board knew at each vote could reverse the ranking. Retrieval fits before either option closes and the expected decision gain warrants the delay.`
- `ChoiceResult = choose now. The authorized risk-first comparison favours escalation and no further feasible test offers enough gain to justify delay.`
- The board keeps its decision to escalate. The next question is how to arrange the service calls. Use `C.24` with the agreed escalation and its limits. Reconsider the choice if the required calls prove infeasible and that would undermine the decision.

Record which comparison the board used, its conclusion and whether the board acted on it. When the ranking still depends on an unresolved framing choice, retain that uncertainty.

**Whose agreement counts?** A member’s ranking and a board decision can differ. A witnessed vote can establish the decision when the board’s rule gives that vote effect. A rule requiring a signed record adds that condition. The board can decide for itself or act for a larger organization within a mandate. If a further decision by an independent body is required, establish what each body decided and how the two decisions take effect together. Agreement on a course can leave the bodies separate choosers (§§4.2, 4.5.2).

#### C.11:5.4 - Is the set settled before we place an order?

A team asks for all the undominated bids. A bid beats another if it improves on price or delivery time and does at least as well on the other measure. The team treats the same price and delivery time as a tie. It has set no priority between a lower price and earlier delivery. Two bids cost 100 each and promise delivery in three days. A third costs 120 and promises delivery in two. These are the only bids and all qualify. The first two tie. Each costs less than the third but takes longer, so each is incomparable with it. The requested set contains all three. If the team instead needs to place one order, breaking the tie between the first two would still leave the choice between price and speed.

Now suppose the team knows only that the third bid either matches the first two or offers delivery in two days for 120. All three bids stay in the requested set either way. The team can report the set now. If the third bid matches, all three tie. Otherwise the third remains incomparable with the first two. The rule in §4.2.1a settles which bids to retain even though the team cannot say which comparisons are ties.

#### C.11:5.5 - Can we shorten the report of a draw?

Suppose two teams have equal claims to a place. They agree to give each a half chance by a draw with two equally likely results. Only a fixed instruction based on the reported draw is allowed. Either assignment of the two results to different teams works equally well. For either result we could find a best rule that gives the place to the first team. Giving it to that team on both results would break the agreement. Reporting only that the draw took place leaves no way to honour the agreement. The test in §4.2.2 fails because neither complete rule works on that report. If the chooser may instead make an equivalent independent draw, neither result of the original draw needs reporting.

**Where may the draw take place?** Change the agreement. A tester establishes which team has priority or that they are tied. A team with priority must get the place. A tie requires equal chances. The chooser learns nothing else. Suppose only the chooser can draw. Three messages are necessary and sufficient. The chances of choosing the first team must be 1, 0 and ½ respectively. Now allow the tester to draw on a tie and send the winning team’s name. If that instruction carries the same authority and the agreement requires only those chances, two messages suffice. One cannot do, since the two priority decisions differ. Requiring the chooser to identify a tie as well restores the need for three messages.

