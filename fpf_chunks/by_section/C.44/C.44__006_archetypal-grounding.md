---
chunk_kind: "child"
pattern_id: "C.44"
pattern_title: "Engineer Attention Control for Work with Multiple Demands"
section_id: "C.44:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.44/C.44__006_archetypal-grounding.md"
commit_sha: "67309ac30d90ed0d9e525a61580df609ea57032f"
heading_path:
  - "C.44 — Engineer Attention Control for Work with Multiple Demands"
  - "C.44:5 — Archetypal Grounding"
line_start: 100328
line_end: 100371
dependencies:
  - "A.15.8"
  - "C.27.RTA"
  - "C.39.QR"
  - "C.43"
keywords:
---

### C.44:5 - Archetypal Grounding

**Example of deriving what to show before someone can decide.** A coordinator can release a document only when two reviews are favourable. Both were favourable yesterday. Exactly one report has been replaced. The replacement may confirm the old judgement or reverse it. The coordinator has to release or hold accordingly. The coordinator is also due at another appointment. There is time to read one report before leaving. The coordinator already knows that exactly one report changed. The register identifies the issuing office but has no access to the judgement. Each office supplies one of the reports.

The proposed reminder says “Check before release.” Which report should the coordinator open? Try either fixed choice. If it opens the unchanged report, the coordinator sees the same thing whether the other office confirmed or reversed its judgement. Always holding would miss a required release. No choice of a fixed report works throughout.

Work back one decision. A reader can decide after opening the replacement. What distinguishes the occasions when the reader should open the first report from those when they should open the second? The office that filed the replacement. The register already has that information at filing. Keep the office with the case and show it at the release decision. Have the coordinator open that office's current report. The register can select the source without being able to make the release decision.

Test both offices and both judgements. Each of the four combinations now leads to the right choice **if** the mark belongs to this case, arrives reliably, and using it plus reading one report still leaves time for the appointment. If finding the indicated report takes too long, have the register open it directly while showing which earlier report it replaces. If the purpose is to teach how to select the report, this change supplies the choice the learner was meant to practise.

Can the coordinator wait? If the register loses the mark before the deferred decision, the correct report will still exist in each case. Without another way of locating it, the coordinator cannot be sure of opening it in time. Keep the mark until use or make the choice before it expires.

If the normal display already opens the replacement, try completing the work with that display alone. Keep it if that serves the purpose.

In the same example, an AI agent may have time for just one tool call to read a report. If discovering which office filed the change takes another call, include the office in the notification already reaching the agent. Check that it survives any shortening of the record before the agent chooses a report. If a service selects the report for the agent, test what the service accomplished separately from what the agent could select on its own.

Change one premise. Both offices can now revise their reports. One favourable replacement no longer settles the case. Check whether the second result can be obtained earlier or supplied by another reviewer. If neither is possible and both judgements matter, reopen the timing or assignment. More frequent reminders about one report cannot settle the other.

**Return to the method.** Derive what a cue has to distinguish from the recipient's next choice. Check that someone can supply that information and the recipient can still perform the remaining work. Reopen the design if the range of changes, the available time or the choice the recipient must make independently changes.

**Example of a reminder that gives away the decision.** In this case yesterday’s decision could have been either release or hold. A service knows which of those two decisions the reports warrant today. It sends “Check the reports” exactly when today’s decision differs from yesterday’s. The coordinator knows the rule, yesterday’s decision and that they will notice any reminder by noon. Try all four combinations of yesterday’s and today’s decisions. One reminder accompanies a release and one a hold. Even so, at noon the coordinator can reverse yesterday’s decision on receiving a reminder and keep it otherwise. All four answers can be correct without reading a report.

For a rehearsal of deciding from the reports, keep yesterday’s decision fixed. Tell the coordinator that a reminder will arrive at noon regardless of the decision. Give the same reminder in both cases. Supply reports that warrant release in one case and a hold in the other, with time to read them. Observe which reports the coordinator uses and why.

If the coordinator had already planned to check, try a separate rehearsal. Leave the reports accessible and observe whether the coordinator returns to them during other work without a reminder. They might also notice the need afresh. To investigate the contribution of a prior intention, use A.15.8:4.2.1.

**Back to the design.** Identify the choice you need to observe before deciding which help to retain. The same reminder can help you observe the use of evidence and prevent you from finding out who would initiate the check.

**Example of giving necessary help during a rehearsal.** An agent sorting parcels has time to inspect one stamp before sending each parcel to the left or right bay. On one shift a star goes left and a dot goes right. On the other shift the assignments reverse. Either stamp can occur on either shift. The agent knows both rules but cannot tell the shift. Choose the shift and stamp afresh in each trial. The service knows the shift and stamp. The service and the agent agree in advance on a fixed rule for sending one of two notices at the same point before inspection. No other clues are available.

Without a notice, even reading the stamp leaves both bays possible. Sending the bay solves the sorting task but lets the agent skip the inspection. To preserve the need to inspect, put a star and a dot that require different bays under one notice. What can go under the other? The remaining star must go there because it needs the opposite bay from the first star. So must the remaining dot. The two notices now identify the shifts. For either notice the stamp still matters. We can observe how the agent uses the notice and the stamp. The service has already identified the shift. To see who devised the sorting rules we would need to go back to their design.

Suppose the service now receives only the destination bay. With a fixed rule it must give the same notice to all parcels for that bay. If it uses one notice for both bays, a star can still require either destination. If it uses different notices, it gives away the destination. To restore the rehearsal, arrange for a source that can report the shift.

**Back to the test.** A change in what the helper can observe can change what you can establish about the performer, even with the same number of signals and the same success in the work. Look for actual use of the evidence before attributing a particular choice.

**Example of deciding when to interrupt.** One person needs six uninterrupted minutes for a check and starts at the earliest possible time, 19:50. Switching away loses all progress. A handover becomes possible at 19:52 and takes three minutes including recovery of the case. Both jobs must finish by 20:00. A service can watch for the handover without occupying the person. Assume they switch immediately on notification and the service can retain the news.

An immediate interruption finishes the handover at 19:55. Restarting the check then finishes at 20:01. Work back from the handover deadline. The latest switch is 19:57. The check can finish at 19:56, so arrange delivery on completion, with up to one minute for any extra delay. Try two schedules with the same six-minute period. Polling at 19:51 and 19:57 just works if delivery is immediate. Polling at 19:53 and 19:59 and prompting on first detection spoils the check. The service could instead retain the 19:53 observation and deliver it at 19:56. That arrangement needs a reliable completion signal or grounds for relying on the predicted finish.

If the handover has to finish by 19:55, the person must begin it at 19:52. The uninterrupted check fits neither before that start nor after the handover. Change the allocation or the method. Improving recall alone cannot fit the work into those intervals.

**Return to the method.** Separate detection, delivery, switching and recovery. Determine their possible times from the joint result. A useful change can preserve the frequency of observation and alter only the timing or recipient of contact.

