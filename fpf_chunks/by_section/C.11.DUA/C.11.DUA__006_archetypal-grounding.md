---
chunk_kind: "child"
pattern_id: "C.11.DUA"
pattern_title: "Make Advice and Evidence Demands Worth Their Burden"
section_id: "C.11.DUA:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.11.DUA/C.11.DUA__006_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.11.DUA — Make Advice and Evidence Demands Worth Their Burden"
  - "C.11.DUA:5 — Archetypal Grounding"
line_start: 65600
line_end: 65693
dependencies:
  - "A.10"
  - "B.5.2"
  - "C.11"
  - "C.11.CRC"
  - "C.18"
  - "C.19.2"
  - "C.28"
  - "C.28.CM"
  - "C.28.IE"
  - "C.38"
  - "C.40"
  - "C.43"
  - "C.46"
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

The distinction between the two quantities answers the colleague’s question. The source for the reported limit is the engineer’s recollection. The identity of the decision maker remains open. Suppose the cap applies to the average over a day of operation (§4.3). If the incoming level would fall during the day anyway, a single high initial reading does not settle how much the operator has to reduce it.

**Changed use.** The colleague now plans to name whoever set the limit in a report. Suppose an index has turned up a contemporary decision record that can be checked in an hour. That check could settle the attribution without a general search.

**Advice for the report.** “Check which quantity the record covers and who adopted that limit. If it leaves the decision maker unclear, attribute the recollection to the engineer and leave the decision maker unnamed.” Evidence worth seeking for attribution can be unnecessary for explaining the engineering distinction.

#### C.11.DUA:5.2 - A completed choice with conditional inquiry content

**Should we ask the research team for a calibration budget?** Suppose the team can choose any of three plans. It minimizes expected residual loss, preferring an earlier finish in a tie. The run fits the budget and costs only time. Compare two models on a common cardinal loss scale. In each, the two states are equally likely. Calibration reveals the state and leaves both plan availability and losses unchanged.

| Model and state | A | B | C |
| --- | ---: | ---: | ---: |
| T0, s1 | 6 | 2 | 4 |
| T0, s2 | 8 | 3 | 5 |
| T0, expected | 7 | 2.5 | 4.5 |
| T1, s1 | 0 | 3 | 5 |
| T1, s2 | 8 | 3 | 5 |
| T1, expected | 4 | 3 | 5 |

**With T0.** “We choose B. It has the lowest loss in both states.” Keep the rule and T0 with this decision. By [C.11 §4.2.2](https://fpf.tools/C.11:4.2.2), merging the rows costs nothing for this choice. Spare the team a budget calculation. If a colleague proposes B in another calibration range, check the possible states and losses there. “Use B” alone leaves out why the decision held here.

**Change to T1.** “Use the one-day calibration. Choosing B now gives expected loss 3. With the state known, A in s1 and B in s2 give `(0 + 3)/2 = 1.5` on average. The run distinguishes the two states exactly. The technician is available, two days remain and we accept the delay for that gain.” Keep T1 with this `probe again` decision. The technician still has to determine the state and get it to the team before the team chooses.

**How reliable would a quicker calibration have to be?** For the quick tests suppose the one-day calibration would be too late. Compare with choosing B now. In T1 we can set C aside for this choice: B is always better. By [§4.2.3](https://fpf.tools/C.11.DUA:4.2.3), choosing A costs an extra 5 in s2, choosing B an extra 3 in s1. With equal chances that gives 2.5 against A and 1.5 against B. Suppose the chance of naming the true state is the same in each state and at least one half. For a gain it must exceed 2.5/4, or 5/8. At three quarters the gain is only half a unit: 1.5 × 0.75 less 2.5 × 0.25. If only a quarter of the readings named the true state in each state, reversing the signals would give the same gain. An extra cost of half a unit would absorb it all.

**Would two quick readings pay?** Suppose each names the true state with probability 0.6 in either state and costs 0.05 units. We can order one or both in advance. Both can arrive in time. One reading leaves B best even on a report of s1. A second copy of the same reading cannot change that. Now suppose errors are independent given the state. Switch from B to A only when both name s1. Across all runs this saves 1.5 × 0.6² − 2.5 × 0.4² = 0.14 on average before costs. A split tells us nothing about the state, and two reports of s2 favour B. So one reading loses its cost, but ordering both gives a net gain of 0.04 ([§4.2.2](https://fpf.tools/C.11.DUA:4.2.2)). If we can order the second in time after seeing the first and pay only for readings taken, repeat only after a report of s1. After a report of s2 even a second reading naming s1 would leave us with B. We make the same choice at an average cost of 0.05 + 0.5 × 0.05, so the net gain rises to 0.065. Now suppose we have records of repeats only after a first report of s1. Keep the accuracy of the first reading and of those repeats at 0.6 in each true state. We no longer assume independent errors given the state or an overall accuracy of 0.6 for the second reading in each state. A second test that always identifies the true state after a first report of s2 would fit the same records. If we always repeated, the second reading would then be correct in 0.6 × 0.6 + 0.4 = 0.76 of cases in state s1 and 0.4 × 0.6 + 0.6 = 0.84 in state s2. After a report of s2 the chance of state s1 is 0.4, so a perfect reading would save 0.4 × 3 = 1.2 on average before its cost of 0.05. Those reports occur half the time. In this account repeating there too raises the net gain to 0.065 + 0.5 × (1.2 − 0.05) = 0.64. To decide between the two policies we need grounds for the prediction where we stopped (§4.2.2).

**Now suppose we must book before calibration.** Return to exact calibration. Keep the losses and probabilities in T1. A and B each require a different instrument. We can reserve at most one, at no extra cost, and cannot switch after the run. C is always available. Without calibration we can still book B. With calibration we cannot promise to use A or B according to the result. Should we still ask for the run?

* Book B. On either reading B beats C. Expected loss stays at 3.
* Book A. Use A in s1 and C in s2. Expected loss is `(0 + 5)/2 = 2.5`.
* Book neither. C alone gives 5.

Book A and calibrate. The gain over choosing B now is half a unit. If the run also costs half a unit on this loss scale, the tie favours B now. To recover the original gain, could the supplier keep both instruments available and let us choose one after the report? The right to choose then would save one further unit compared with the best advance booking, provided it changes nothing else.

**What if the booking has already been made?** With A booked the team could use A or C. Without a report A costs 4 on average against 5 for C. Calibration now saves 4 − 2.5 = 1.5 units. With B booked it saves nothing. The half-unit gain above compares two decisions still open before booking. The team could choose a different instrument if it skipped the run ([§4.2](https://fpf.tools/C.11.DUA:4.2)).

**Would we book A to use the quicker test?** Return to one quick reading, correct with the same probability `p ≥ 1/2` in either state and available at no extra charge. Once A is booked, compare A with C, not B. Choosing C loses an extra 5 in s1 and A an extra 3 in s2. The two weighted losses are again 2.5 and 1.5. A report worth half a unit at `p = 3/4` brings expected loss down from 4 to 3.5. Before booking, B without the test gives 3. To improve on that we must save **more than one** after booking A. By [§4.2.3](https://fpf.tools/C.11.DUA:4.2.3), this takes `4p − 2.5 > 1`, or `p > 7/8`. With B booked no reading helps, and booking neither leaves only C.

**Would such a comparison cover a promise to each customer?** In the allocation problem in [MMP.8 §5.2](https://fpf.tools/MMP.8:5.2), always serving the more frequent request maximizes average success without that promise and leaves the other request unserved every time. Following a noisy report gives the two requests success chances of 0.8 and 0.7 respectively when each is the one in need. Both exceed the promised 0.65. Rejecting this rule because it fails on some reports would ask for a guarantee that was never promised. Could we drop that report? Without information the chances of assigning the one resource to the two requests sum to one, even if we draw lots. The two minima sum to 1.30. Keep a means of distinguishing needs or change what the service can supply (§4.2).

#### C.11.DUA:5.3 - Repair a study demand in an external report

**Example of appraising a request for a study.** A consultancy report says, “Do not introduce the revised teaching exercise until a large randomized study proves its effect.” The teaching team is choosing materials for four sessions next month. The proposed study would take two years. The effect on learning is still an open research question. Can the team cover the agreed content and protect participants with less preparation?

In this example both formats cover the agreed content and comply with the rules protecting participants. The course permits either without the proposed study. The teaching team will use the revision only if it works with the tools in the room. A thirty-minute setup rehearsal by the instructor in that room can settle compatibility before any students take part.

Preparation takes an estimated ninety minutes per session now, thirty with a compatible revision. All four sessions use the same room and tools. The team estimates an even chance of compatibility. Time allows for the rehearsal and preparing either exercise afterwards. Among the permitted options the team prefers lower expected instructor time.

If the tools are compatible, the instructor saves an hour of preparation per session, four hours in all. Otherwise the team retains the current exercise and saves nothing. The expected saving is two hours before the rehearsal and ninety minutes after allowing for it. Keeping the current exercise without a rehearsal would forgo that opportunity. This answers the team’s question about preparation (§§4.1–2).

**Advice.** “Run the half-hour rehearsal. If the revision works in this room, use it for the four sessions. Otherwise keep the current exercise. With our estimates the rehearsal saves an expected ninety minutes of instructor time, including the time spent testing. Leave the effect on learning open.”

The advice gives the team a decision it can now make about the rehearsal. In the proposed plan, the rehearsal settles compatibility with the room and tools. If existing evidence already settles it for the same setup, use that finding and reconsider the rehearsal under §4.2. If domain review finds an unacceptable risk to participants, withhold the materials from use until the risk is addressed and judged acceptable. Meet any binding evidence prerequisite before use, even if the rehearsal succeeds.

**When the cost changes the advice.** Suppose the same rehearsal takes three hours and still fits the available window. The expected saving before rehearsal remains two hours. “Keep the current exercise for these four sessions. The rehearsal would cost an expected hour more than it saves. The current materials cover the content and comply with the rules protecting participants.” The advice changes because of the instructor’s time. The case for a longer study depends on what its findings could contribute to a later choice or to knowledge about learning.


#### C.11.DUA:5.4 - Earn a long research horizon

**Example of judging the value of research before an intervention is available.** A research group has two rival explanations of a recurrent anomaly. Neither yet supports an intervention. For one instrument setting the two ranges of possible readings, including measurement error, overlap in the middle and differ at the ends. The instrument is available for four weeks. A broader survey would exhaust the year's allocation without separating the predictions.

The group must choose a design for its next instrument. A result compatible with only one model would change that design. The group judges the chance and value of resolving this design choice worth the four weeks, after comparing the best other use of that time. A result in the overlap would leave both models in contention.

**Completed advice.** “Use the four weeks for the measurement. Compare the reading with both ranges of possible readings. If only one accommodates it, use that finding in the design choice. If both do, retain both explanations. If neither does, check the measurement and reconsider both models. The broader survey offers no comparable basis for the design choice.”

The attainable gain is a better basis for instrument design (§4.2). No immediate operational intervention is required. If instrument uncertainty leaves the same range of possible readings under both models, or a more valuable use of the four weeks becomes available, reconsider the allocation.

**Which uncertainty should come first ([§4.2.3](https://fpf.tools/C.11.DUA:4.2.3))?** Suppose the designers agree that an answer about the anomaly would change the detector. A second, even less understood effect could change only the housing, which is already fixed for this build. For this decision, resolving the second question has no value. Change two conditions. The maker can still alter the housing and new evidence puts the questions on a par for uncertainty. Take one unit of relevance to mean a specified reduction in missed detections over the instrument’s life when the design is matched to the actual cause. A change to the detector could save two units. The designers expect to save one unit if only a coating can change, three if the mounting can also change. With the same positive multiplier the detector ranks first under the first judgement and second under the other. Ask the maker which change is still possible. Even if the mounting can change, a study unable to settle the housing question before the drawings are due would lose that advantage. If the broad survey cannot distinguish the relevant answers, a higher priority for the question gives no reason to buy that survey.

**Would a second instrument help?** Both instruments read the same prepared sample. If preparation itself introduces the anomaly, both could report it correctly but mislead us about its origin. To test this explanation the group measures part of the same material before preparation, using a method sensitive enough there. If the anomaly was already present, preparation alone cannot explain it. If the reading is normal, check whether the anomaly could have appeared during the wait without preparation. A matching portion kept for the same time without preparation can help separate the effects ([§4.2.2](https://fpf.tools/C.11.DUA:4.2.2)).

#### C.11.DUA:5.5 - What will the review time tell us?

**Can the adviser and a later investigator answer the same question?** An editor may request a review at nine or at ten, or never ask. For now the whole review must start at nine or ten. A request made at either time is visible before the reviewer decides, with no delay. The review takes an hour and must finish by eleven. Once the review starts, the editor no longer asks. Nothing about the arrangement influences the editor before that. If obtaining access to the draft would itself alert the editor, start the comparison with that request (§4.2.2).

The investigator wants to know whether the editor would have asked by ten without prompting. Suppose the investigator knows the rule and can learn only when the review began. Start at nine if a request comes then. In the absence of a request at nine, starting then would leave no way to tell whether the editor would have asked at ten. [Wait until ten](https://fpf.tools/C.28.IE:4.4). Now the reviewer knows the answer and can still finish by eleven. But the investigator sees the same start time whether the editor asked at ten or never asked. No choice of start time alone can meet both demands.

Suppose we may also record whether a request had arrived when the review began, without changing the editor’s behavior. Under the rule above that one fact answers the question. Now move the deadline to half past ten. The review must start at nine. Even the extra record can no longer settle the question in every case. Now allow the reviewer to split the work. Could the reviewer do half an hour of preparation before ten without prompting the editor, leaving half an hour to finish? Suppose the reviewer's preparation fits that half hour whatever the editor decides, draws on no competing commitment and gives the editor no hint. Before the visible review, doing the common work at 9:30 leaves the reviewer free to observe requests through ten. Half an hour then suffices on every answer. Keep the entry about a request by ten. If the whole hour must still be worked by that reviewer, preparing any less before ten would not leave enough time. If preparation signals help to the editor, reconsider the plan from that earlier influence ([§4.2.2](https://fpf.tools/C.11.DUA:4.2.2)).

**[Who could make the extra entry?](https://fpf.tools/C.28.IE:4.5)** Return to the eleven o’clock deadline and the original undivided review. Start every review at ten. The editor asks at most once. The investigator knows only the start time and whether a request came at nine. A clerk knows only whether one came at ten. Could a note from the clerk settle the question? The scheduler sees only the start time and the note. The agreement allows the scheduler to learn whether the editor asked, but the two request times must look alike.

A request at nine and no request at all look the same to the clerk. Neither brings a request at ten. The entries must match for those two cases. They must also match for requests at nine and ten to protect the time. That leaves one entry for all three cases. The investigator still cannot tell a request at ten from no request. What would it cost to have the reviewer who watched for requests at both times report simply whether the editor asked? Could the investigator consult the clerk separately with permission? Compare the cost and timing of both arrangements with what the investigation requires. Would the recommendation change if only the review were due (§4.2.2)?

