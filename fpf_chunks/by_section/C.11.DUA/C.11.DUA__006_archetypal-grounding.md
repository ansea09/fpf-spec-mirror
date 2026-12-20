---
chunk_kind: "child"
pattern_id: "C.11.DUA"
pattern_title: "Make Advice and Evidence Demands Worth Their Burden"
section_id: "C.11.DUA:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.11.DUA/C.11.DUA__006_archetypal-grounding.md"
commit_sha: "166b04736f760725f4d95c82e80434f0702da4b2"
heading_path:
  - "C.11.DUA — Make Advice and Evidence Demands Worth Their Burden"
  - "C.11.DUA:5 — Archetypal Grounding"
line_start: 61728
line_end: 61796
dependencies:
  - "A.10"
  - "C.11"
  - "C.11.CRC"
  - "C.18"
  - "C.19.2"
  - "C.28"
  - "D.4"
  - "E.11.PUA"
  - "E.19"
  - "F.19"
keywords:
---

### C.11.DUA:5 - Archetypal Grounding

These illustrative situations state their conditions for the comparison. Reported experience remains attributed; the numerical example uses stipulated decision inputs, not measurements from performed experiments.

#### C.11.DUA:5.1 - A useful distinction now and corroboration for a later claim

**Example of choosing evidence for a question about a criterion.** An engineer recalls a discharge limit below the incoming background level. A colleague asks whether that alone implies a design mistake. A search of the archives would take weeks and might settle what happened. The colleague can already ask which quantity the design sought to limit.

**Answer for this use.** “On your account, the limit was below the incoming background. If it covered only the increase due to the operation, the increase could be small enough even with that background. If it covered the total, preventing any further increase could still leave the total above the limit. In that case examine ways of lowering the total. To judge the choice of limit, compare the protection gained and the burden of achieving it.”

The distinction between the two quantities answers the colleague’s question. The source for the reported limit is the engineer’s recollection. The identity of the decision maker remains open.

**Changed use.** The colleague now plans to name whoever set the limit in a report. Suppose an index has turned up a contemporary decision record that can be checked in an hour. That check could settle the attribution without a general search.

**Advice for the report.** “Check which quantity the record covers and who adopted that limit. If it leaves the decision maker unclear, attribute the recollection to the engineer and leave the decision maker unnamed.” Evidence worth seeking for attribution can be unnecessary for explaining the engineering distinction.

#### C.11.DUA:5.2 - A completed choice with conditional inquiry content

**Example of deciding whether more information could improve a choice.** A research team chooses among feasible plans A, B and C. Two calibration states, s1 and s2, have equal weight. The team prefers the plan with the lowest expected residual loss. It prefers the shorter plan in a tie. The loss figures below are on a common cardinal scale.

| Present model T0 | A | B | C |
| --- | --- | --- | --- |
| Residual loss in s1 | 6 | 2 | 4 |
| Residual loss in s2 | 8 | 3 | 5 |
| Expected residual loss | 7 | 2.5 | 4.5 |

**Decision under T0.** “We choose B for this experiment. With equal weights, expected losses for A, B and C are 7, 2.5 and 4.5. We minimize expected residual loss and use duration to break ties.” Keep T0 with the decision. B has the lowest loss in either state, so learning which of the two states holds would leave the choice unchanged.

The team can record the decision and the table together. Asking it to fill in a budget and estimate information or computation costs for a calibration it has ruled out would add work without improving this choice.

**When the state would change the choice.** Change the loss model to T1 below. A specified one-day calibration can distinguish the states perfectly, an available technician can perform it, and two days remain. The team accepts that delay for a reduction in expected loss.

| Changed model T1 | A | B | C |
| --- | --- | --- | --- |
| Residual loss in s1 | 0 | 3 | 5 |
| Residual loss in s2 | 8 | 3 | 5 |
| Expected residual loss | 4 | 3 | 5 |

**First decision under T1.** “Use the one-day calibration. Choosing B now gives expected loss 3. After calibration we could choose A in s1 and B in s2. Their losses, 0 and 3, give an expected loss of 1.5. We have the day and the technician available and accept the delay for that gain.” Keep T1 with this decision to investigate (`C.11` probe-again). The team still has to perform the calibration and use the result to choose the plan.

**Example of preserving the reason for a choice.** Return to T0. A colleague wants to use B in another calibration range. Pass on T0 with the explanation that B wins in both states it covers. For the new range, check which states can occur and what losses each plan would incur there. This is why the reason for the choice belongs with it even when no further investigation was needed for the first experiment.

#### C.11.DUA:5.3 - Repair a study demand in an external report

**Example of appraising a request for a study.** A consultancy report says, “Do not introduce the revised teaching exercise until a large randomized study proves its effect.” The teaching team is choosing materials for four sessions next month. The proposed study would take two years. The effect on learning is still an open research question. Can the team cover the agreed content and protect participants with less preparation?

In this example both formats cover the agreed content and comply with the rules protecting participants. The course permits either without the proposed study. The teaching team will use the revision only if it works with the tools in the room. A thirty-minute setup rehearsal by the instructor in that room can settle compatibility before any students take part.

For planning, the team estimates ninety minutes of preparation per session with the current exercise and thirty with the revision if it works. The room and tools will be the same for all four sessions. The team puts the chance of compatibility at one half and can fit the rehearsal into the preparation window. Among the permitted options the team prefers the one that takes less instructor time.

If the tools are compatible, the instructor saves an hour of preparation per session, four hours in all. Otherwise the team retains the current exercise and saves nothing. The expected saving is two hours before the rehearsal and ninety minutes after allowing for it. Keeping the current exercise without a rehearsal would forgo that opportunity.

**Advice.** “Run the half-hour rehearsal. If the revision works in this room, use it for the four sessions. Otherwise keep the current exercise. With our estimates the rehearsal saves an expected ninety minutes of instructor time, including the time spent testing. Leave the effect on learning open.”

The advice gives the team a decision it can now make about the rehearsal. Compatibility with the stated room and tools becomes known only after the rehearsal is performed. If domain review identifies an unacceptable participant risk or a binding evidence prerequisite, meet the governing condition before using the materials.

**When the cost changes the advice.** Suppose the same rehearsal takes three hours and still fits the available window. The expected saving before rehearsal remains two hours. “Keep the current exercise for these four sessions. The rehearsal would cost an expected hour more than it saves. The current materials cover the content and comply with the rules protecting participants.” The advice changes because of the instructor’s time. The case for a longer study depends on what its findings could contribute to a later choice or to knowledge about learning.


#### C.11.DUA:5.4 - Earn a long research horizon

**Example of judging the value of research before an intervention is available.** A research group has two rival explanations of a recurrent anomaly. Neither yet supports an intervention. For one instrument setting their predicted ranges overlap in the middle and differ at the ends, even after allowing for measurement error. The instrument is available for four weeks. A broader survey would exhaust the year's allocation without separating the predictions.

The group must choose a design for its next instrument. A result compatible with only one model would change that design. The group judges the chance and value of resolving this design choice worth the four weeks, after comparing the best other use of that time. A result in the overlap would leave both models in contention.

**Completed advice.** “Use the four weeks for the measurement. Compare the observed result, including its uncertainty, with both prediction ranges. If only one accommodates it, use that finding in the design choice. If both do, retain both explanations. If neither does, check the measurement and reconsider both models. The broader survey offers no comparable basis for the design choice.”

The attainable gain is a better basis for instrument design. No immediate operational intervention is required. If instrument uncertainty makes every attainable result compatible with both predictions, or a more valuable use of the four weeks becomes available, reconsider the allocation.

