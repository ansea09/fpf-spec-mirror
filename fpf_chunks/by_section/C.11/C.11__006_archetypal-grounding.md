---
chunk_kind: "child"
pattern_id: "C.11"
pattern_title: "Decision Theory (Decsn-CAL)"
section_id: "C.11:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.11/C.11__006_archetypal-grounding.md"
commit_sha: "2786c31a715796ffa75f147e62516624684f0c21"
heading_path:
  - "C.11 — Decision Theory (Decsn-CAL)"
  - "C.11:5 — Archetypal Grounding"
line_start: 60948
line_end: 61002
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

**Comparison.** The team can choose among three feasible plans. It first minimizes the predicted number of missed defects per 100 reference cases. It breaks ties by schedule. Its current estimates use two equally likely calibration states.

| Calibration state | Plan A | Plan B | Plan C |
| --- | ---: | ---: | ---: |
| First | 4 | 2 | 5 |
| Second | 6 | 5 | 3 |

On this basis, A averages 5 misses, B averages 3.5 and C averages 4. If the team must choose now, its rule selects B.

**Probe.** A one-day calibration run identifies the state before commitment. Assume it preserves all three plans and their losses. Choose B in the first state and C in the second. The expected number of misses falls to `(2 + 3)/2 = 2.5` per 100. The day fits the budget. This gain justifies the delay under the team's rule. Its `ChoiceResult` is `probe again`. If the run is unavailable, choose B now.

**Could the technician send just the instruction?** For this choice, sending “use B” or “use C” works if the technician knows the rule and the team can rely on the message. In this example the two instructions even distinguish the states. Sending just “calibrated” merges the two rows. B then costs an extra `(5 − 3)/2 = 1` expected miss. C costs `(5 − 2)/2 = 1.5` extra and A costs still more. B is best again. The gain disappears.

**Now change the test.** Another run reports the very same state but consumes the last part needed only for C. Even with the full report the team would use B in both states. If this is the only run available and serves no other purpose, choose B without it. Could we reserve a replacement first? Compare the burden of doing so and testing with the one expected miss we could then avoid.

**Can a useful report come from a test we should decline?** Suppose the run instead consumes the part needed only for B. After that run, without a report we choose C and expect 4 misses. With the report we choose A or C according to the state and expect `(4 + 3)/2 = 3.5`. Getting the report is worth half a miss if the run is compulsory. If we can skip the run, B already gives 3.5. No reduction in misses would pay for this run.

After a run, check the result and the means left. If the original calibration unexpectedly used up the part needed for C, the second-state reading can stand while the instruction to use C needs revision ([C.11.DBR:4.2](https://fpf.tools/C.11.DBR:4.2)). In [C.11.DUA §5.2](https://fpf.tools/C.11.DUA:5.2) both states can give the same instruction. Then keeping only that instruction could prevent a later revision.

#### C.11:5.2 - Episteme grounding

A planning team has three models for predicting restart delays. It needs one forecast for the staffing decision due tomorrow. For this use the team judges a model by its mean absolute timing error on comparable held-out shifts.

**Comparison.** Under the agreed mix of shifts the three models miss restart time by 6, 3 and 5 minutes on average. All three can supply the forecast in time. The current comparison supports model 2. Choosing it for staffing does not establish which mechanism caused the delays.

**When another comparison matters.** Suppose tomorrow’s roster includes a previously unrepresented shift. Applying all three models to the same set of comparable logged shifts could change their order. Check whether those logs can be obtained before the roster is fixed and whether the resulting change in staffing would justify the effort.

**Result.** For the original mix, choose model 2 on its lower error. For the changed mix, return `probe again` if the log comparison is feasible and worth doing. If the logs are unavailable and the previous order cannot be supported for the new mix, report that limit to the planner.

This pattern governs neither open-ended hypothesis generation nor operational rollout. Those questions stay outside this pattern even when the decision later feeds them.

#### C.11:5.3 - Collective and contextual grounding

A clinical board must decide whether to escalate a patient now or order one more test. It is the board that must choose. In this case its judgement shifts when it considers prognosis before risk or risk before prognosis. Before using either ranking, distinguish a new fact elicited by the discussion from a change of ranking on the same information. Which comparison can support the decision in time, and would another examination change what the board should do?

Identify who will decide at the scale of the decision: the board is the `DecisionSubject`, and `DecisionSubjectGranularity` records that collective scope. For the available actions in the `OptionSet`, distinguish the board’s current information (`BeliefState`) from the expected consequences (`OutcomeModel`). A proposed test belongs in the `ProbeActionSet` when the information could improve the decision enough to justify its `CostToProbe`.

The changing patient state and the board's update process matter when they change feasible actions or estimated consequences. The observed order effect requires an explicit comparison-order account. Neither collective choice nor an order effect alone establishes that active-inference or quantum-like formalism is needed; use a branch only for the remaining limitation it addresses.

If the order effect still changes which option survives, the comparison should say that directly and keep the comparison unfinished. The next comparison move is then either one framing-stabilizing probe or declaring the comparison order under which the current result will be judged. The record should identify that comparison instability instead of describing it only as mixed intuitions.

An admissible output here therefore looks like one of three concrete records:

- `ChoiceResult = probe again with a comparison under both stated question orders because it can distinguish a missing prognosis premise from a framing-dependent ranking; the expected decision gain justifies the feasible delay`;
- `ChoiceResult = choose now and escalate because the receiving decision accepts the declared risk-first comparison, and no further feasible test offers enough expected decision gain to justify the harmful delay`;
- `ChoiceResult = reroute to C.24 because the board has already chosen escalation and the next task is now treatment sequencing rather than local choice`.

Record which comparison the board used, its conclusion and whether the board acted on it. When the ranking still depends on an unresolved framing choice, retain that uncertainty.

