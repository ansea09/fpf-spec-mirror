---
chunk_kind: "child"
pattern_id: "E.23.CDI"
pattern_title: "Developing Capability for a Named Work Family"
section_id: "E.23.CDI:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.23.CDI/E.23.CDI__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.23.CDI — Developing Capability for a Named Work Family"
  - "E.23.CDI:5 — Archetypal Grounding"
line_start: 145323
line_end: 145372
dependencies:
  - "A.15.1"
  - "A.2.2"
  - "A.3.1"
  - "C.32.MWA"
  - "C.36"
  - "E.22"
  - "E.23"
  - "E.23.CAE"
keywords:
---

### E.23.CDI:5 - Archetypal Grounding

**Working rule.** Compare what the holder can do with what the work calls for. Trace the gap to the contributions the work depends on. If the same intervention fits the remaining explanations, show why. Where the choice differs, look for grounds to distinguish the explanations in time or a justified step while the question remains open (§4.2, step 4). Check what the holder can then do in representative work under the intended conditions (§4.2).

**Coordinating an ensemble.** At a tempo change, a cue may come late or the players may respond on different beats. Where the ensemble controls both, rehearse the transition together. Give a preparatory cue earlier while keeping the agreed beat for the change. Either cause can remain open while the ensemble tries this response. Assess coordination in the target performance with the intended support.

The compact range table below is a recognition aid: it shows where the Method can be filled differently.

| Case | Holder and intervention | Protected conditions and transfer |
| --- | --- | --- |
| Human capability development | One person or equipped person is the holder. Practice, coaching, tools, provider Work, or self-development may address the limiting contribution. | Protect the conditions relevant to the use, such as safety or autonomy, and check transfer in representative domain Work. Exercise evidence can serve when it tests the declared target under those conditions. |
| Team or organization capability | One admitted team or organization is the holder. Coordination, operating Methods, tooling, redesign, or provider Work may change its capability. | Protect current operations and affected-System burdens; check transfer in current organization Work. |
| Artistic capability | A performer, pair, or ensemble is the admitted holder. The intervention may change technique, rehearsal, partnering, tool use, or support. | Protect the performance conditions that matter to the use; check transfer in the intended social, staged, recorded, or other representative performance Work. |
| Engineering capability | A practitioner, team, builder, or engineering arrangement is the admitted holder. Training, tools, platforms, support, or an organization change may address the limitation. | Protect applicable assurance, configuration, feedback, and delivery conditions; check transfer in representative project or continuing-engineering Work. |
| Operating capability | An operator, operating team, or operating System is the admitted holder. A changed operating Method, tool, coaching, or provider contribution may address the limitation. | Protect service, resilience, financial, human, and downstream conditions that are current; check transfer in representative cases or operating intervals. |

**Incident-response team.** An incident-response team performs drills successfully but loses coordination during real handovers. The team is independently admitted as the holder System for cross-shift handover Work. Its current baseline covers the present roster, dispatch platform, and staffed incidents: in six representative incidents, three handovers omitted the current owner or next action and median coordination recovery took eleven minutes. Record separately the median from alert to first response and the standing requirement for uninterrupted incident coverage. All six incidents met that requirement. This evidence remains current only for the present roster and platform through the next quarterly qualification point.

For the next five comparable staffed incidents the team requires a handover of owner, current state and next action within three minutes every time. The response-time median may not exceed the baseline median. The same mandatory protection must hold in every incident. The project changes rehearsal and handover support.

The next five comparable staffed incidents each meet the three-minute handover condition. The alert-to-first-response median matches that of the six baseline incidents. The incident records confirm the required protection in all five. This completes the specified five-incident target. To qualify the team for later incidents, establish which roster, platform, duties and operating conditions the series represents, and for how long the conclusion remains current. Attribution of change to the intervention requires its own Work-to-change grounds.

**Robotic inspection cell.** One calibrated robotic vision cell is the holder System for inspecting machined impellers under the declared lighting, temperature, part-finish, and software-configuration envelope. On 200 representative parts, the current configuration detects 89 percent of the seeded reportable cracks, raises 9 percent false alerts, and takes 40 seconds per part; the account remains current through the named calibration window.

The target is to detect at least 97 percent of the reportable cracks, flag at most 5 percent of the crack-free parts and finish each inspection within 45 seconds while traceability and safety interlocks remain unchanged. The intervention changes optical calibration and the inspection Method with support from the sensor provider.

The follow-up covers 300 identified parts over three shifts. Independent reference labels give 160 parts with one reportable crack each and 140 crack-free parts. The cell detects 157 cracks (98.125%) and wrongly flags six distinct parts among the 140 crack-free parts (about 4.29%). A 43-second mean is compatible with half the inspections taking 41 seconds and half 45, or with half taking 40 and half 46. Only the first timing record meets the 45-second limit on every part. With the first record, complete part coverage and qualified traceability and interlock operation, the records establish conformity of this finite series to the stated criteria. An engineer empowered to accept it can act on that finding. To report acceptance, establish how the governing terms give effect to the finding or to an authorized act.

Did the cell improve? Suppose that in the original 200 parts there were 78 easy and 22 difficult cracks. Detecting all easy cracks and half the difficult ones gives 89 of 100. In the later series, 154 easy and six difficult cracks give 157 of 160 at exactly the same sensitivity within each grade. Compare the cell for a common part mix and operating envelope before claiming a change in capability. To attribute a change to optical calibration, the Method or provider Work, distinguish their effects from other changes that could explain the result.

A time guarantee for later parts can have a different basis. Suppose the entire interval from entry to result delivery consists of two serial stages taking at most 18 and 25 seconds, plus at most two seconds for everything else, including transfer and waiting. If these bounds hold for every admitted part, each inspection finishes within 45 seconds. Check these bounds for the installed configuration. A shared controller with an unbounded wait would leave the guarantee open. Detection and false alerts retain their respective qualification conditions.

**Acquisition choice — a rhythmic controller.** This example develops the choice in A.2.2:6.5. The controller receives every pulse and a signal at each attack. At each attack it must indicate the hand that alternation on every pulse, including silent pulses, would assign. Could alternation only on attacks give the same answer? Start both rules on the left and place the attacks at pulses 0, 3 and 6 in an eight-pulse cycle. Both give left, right, left. Repeat the cycle. Three attacks reverse the starting hand under attack-wise alternation. Eight pulses restore it under pulse-wise alternation. Observing the next attack distinguishes the two rules. A phase change can also expose the difference.

If the controller needs this specified rule and installation is permitted, compare the existing controller with direct implementation. Check the required phase and cycle transitions, response time, protected functions and cost. Where the current controller fails and an affordable implementation meets the requirements, it can supply the capability without a learning experiment. The result concerns the configured controller.

Now suppose the System must learn families of rules from examples as those families change. Installing the one known rule no longer supplies that capability. A fixed sequence of examples that distinguish the relevant rules is a candidate when the distinction set is known. Adaptive selection becomes a candidate when successive observations can change which examples are useful.

For adaptive selection, the choice Method must define the observations and how they change later choices. Select it only when the additional effort is justified against the fixed sequence under the same resource boundary.

Suppose a trial learner's training signal improves while it still produces the attack-wise answer at the second cycle. The next action is to check whether the supplied examples and feedback ever distinguish the silent-pulse transition, then add or change that contrast as needed. Keep separate receiving cases for the phase/cycle behavior the claim promises. A successful training update does not settle those cases; a passing case supports only its stated scope. If the holder must retain another rule as well, check that contribution rather than trading it away unnoticed. This comparison specifies a proposed learning use and a response to a stipulated failure; it reports no completed training result.

**How to change the test when another rule fits.** Return to the eight pulses. Suppose the controller could alternate on attacks but restart with the left hand every cycle. Repeating the original cycle would never separate that rule from pulse-wise alternation. Start on pulse 0 and put one silent pulse between the first two attacks. At the second attack, two pulse intervals call for the starting hand again. Only one attack has passed, so the restart rule calls for the other hand.

For example, with attacks at 0, 2 and 3 the two rules give left–left–right and left–right–left in each cycle. Observing the sequence distinguishes them. Counting left-hand attacks over two cycles gives four for both. If the count is all we can observe, keep the three attacks but choose how many land on even pulses. One attack on an even pulse gives two left-hand attacks in two cycles under pulse-wise alternation. Continuous attack-wise alternation gives three and restarting gives four. Attacks at 0, 1 and 3 meet that requirement.

The count distinguishes the predictions of these three rules under the stated conditions. The controller could compute the hand from the pulse number at each attack. It could also replay a stored answer for that exercise. If we want to learn whether the test designer can choose the pulse positions, we need to leave that choice open.

**Which source of variation?** For two specified grading rules, derive the verdicts on the same answer and evidence. For actual judges compare their judgements on that fixed material. For variation in generation compare outputs for the same question under the intended conditions. Use comparable records first and obtain new observations where needed. Regenerating for the second judge could change both the answer and the judge.

