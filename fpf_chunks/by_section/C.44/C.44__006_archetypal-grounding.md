---
chunk_kind: "child"
pattern_id: "C.44"
pattern_title: "Engineer Attention Control for Work with Multiple Demands"
section_id: "C.44:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.44/C.44__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.44 — Engineer Attention Control for Work with Multiple Demands"
  - "C.44:5 — Archetypal Grounding"
line_start: 114329
line_end: 114420
dependencies:
  - "A.15.8"
  - "C.27.RTA"
  - "C.39.QR"
  - "C.43"
  - "C.44.AR"
  - "C.44.BR"
  - "C.44.RG"
keywords:
---

### C.44:5 - Archetypal Grounding

**Example. Which report should I open?** A coordinator must release a document if both reviews are favourable and hold it otherwise. Two offices file one report each. Both were favourable yesterday. The coordinator knows that exactly one office has replaced its report. Its verdict could go either way. There is time to open one report before another appointment.

“Check before release” leaves the choice of report open. Whichever office the coordinator tries, it could be the other that filed the replacement. Reading the unchanged report would then leave both decisions possible. Always holding would miss a required release.

The register knows which office filed the replacement but cannot read the verdict. Show the office with the case until the decision. For either office and either verdict the coordinator can decide if the mark arrives reliably and locating and reading the report still leaves time for the appointment. If a delay leaves no way to identify the replacement in time, the guarantee is lost. Retain the mark with this case until use or choose the report earlier. If finding the report takes too long, open it directly. A display that already does this can suffice. For an AI agent with one call to spare, include the office in the notification and make sure it survives any shortening. Who selected the source? A service can choose and open the changed report before the agent chooses. It can also open whichever report the agent names. In that case, what did the agent use to choose? The office mark alone can identify the report (§4.6). If both reports can change, try reading one as soon as its verdict becomes final, involving a second reviewer or revising the deadline. A reminder about one favourable report cannot settle the other.

**What does the reader learn during inspection?** Use the two designs in §4.6. All four reports were favourable. Two have been replaced. The coordinator can open three and must release exactly when all four are favourable. The register knows which reports changed, with no access to their verdicts.

* With verdicts alone, use 123, 124 and 134. Two distinct triples share a pair and cover only five of the six possible pairs. Three cues are necessary.
* Now let each opening also show whether that report was replaced. Two cues suffice. Divide the six pairs into the consecutive pairs of two lists, **1–2–3–4** and **3–1–4–2**. Signal the list containing the replaced pair as neighbours. Open its second report. If replaced, open its two neighbours. Otherwise only the last pair is possible. Open those two. One cue cannot suffice. If the first report is unchanged, any two of the other three could be the replacements. The next report might also be unchanged, leaving two replacements and one opening.

**Will 150 cues do?** With two replacements in 100 reports and ten openings, the twenty blocks of five in §4.6 would need 190 pairs of blocks. Instead arrange the reports in ten rows and ten columns.

* With replacement flags, the square rule uses 20 row and column cues and 90 ordered pairs of rows. The 110 cues attain the lower bound of `binom(100,2) / binom(10,2)`.
* With verdicts alone use the fixed groups from §4.6 with `p = 11`. In each row skip column 10 if the rule picks it. The 20 row and column cues and 110 further cues meet the budget. The minimum for verdicts alone remains open in this comparison.

**Return to the design.** What can the reader learn only after looking? Before prescribing a list, try a rule that uses that observation. Count the cost of learning and following it. Saving a distinction in the first message can cost more than it saves.

**Example of a reminder that gives away the decision.** Yesterday’s decision could have been either release or hold. A service knows which of the two decisions today’s reports warrant. It sends “Check the reports” exactly when the decision changes. The coordinator knows the rule and yesterday’s decision. By noon the coordinator can tell for certain whether the service sent the reminder. If it did, reverse yesterday’s decision. Otherwise keep it. The same words call for release after a hold and for a hold after release. The coordinator can get all four combinations right without reading a report. A reminder that might go unnoticed would leave silence ambiguous.

For a rehearsal of deciding from the reports, keep yesterday’s decision fixed. Tell the coordinator that a reminder will arrive at noon regardless of the decision. Give the same reminder in both cases. Supply reports that warrant release in one case and a hold in the other, with time to read them. Observe which reports the coordinator uses and why.

If the coordinator had already planned to check, try a separate rehearsal. Leave the reports accessible and observe whether the coordinator returns to them during other work without a reminder. They might also notice the need afresh. To investigate the contribution of a prior intention, use A.15.8:4.2.1.

**Back to the design.** Identify the choice you need to observe before deciding which help to retain. The same reminder can help you observe the use of evidence and prevent you from finding out who would initiate the check.

**Example of keeping the choice to skip a check.** In [C.39:4.3.4](https://fpf.tools/C.39:4.3.4) a writer marks the right reading. A reader can inspect a pair containing it, 1 and 2 or 2 and 3. Either can be right. Without seeing the pair the writer needs to distinguish 2 from both neighbours. With two marks, one reveals 2. With the shared mark the pair 1 and 2 requires answer 1, the pair 2 and 3 requires answer 3. Vary the pair under that mark. With the mark reserved for 2 the pair need never be opened to identify the answer. Observe whether the reader checks or skips under **each** mark. If the writer too sees the pair, marking the position in ascending order leaves inspection necessary after either mark.

**Example of giving necessary help during a rehearsal.** An agent sorting parcels has time to inspect one stamp before sending each parcel to the left or right bay. On one shift a star goes left and a dot goes right. On the other shift the assignments reverse. Either stamp can occur on either shift. The agent knows both rules but cannot tell the shift. Choose the shift and stamp afresh in each trial. The service knows the shift and stamp. The service and the agent agree in advance on a fixed rule for sending one of two notices at the same point before inspection. No other clues are available.

Without a notice, even reading the stamp leaves both bays possible. Sending the bay solves the sorting task but lets the agent skip the inspection. To preserve the need to inspect, put a star and a dot that require different bays under one notice. What can go under the other? The remaining star must go there because it needs the opposite bay from the first star. So must the remaining dot. The two notices now identify the shifts. For either notice the stamp still matters. We can observe how the agent uses the notice and the stamp. The service has already identified the shift. To see who devised the sorting rules we would need to go back to their design.

Suppose the service now receives only the destination bay. With a fixed rule it must give the same notice to all parcels for that bay. If it uses one notice for both bays, a star can still require either destination. If it uses different notices, it gives away the destination. To restore the rehearsal, arrange for a source that can report the shift.

**Back to the test.** A change in what the helper can observe can change what you can establish about the performer, even with the same number of signals and the same success in the work. Look for actual use of the evidence before attributing a particular choice.

**Example of deciding when to interrupt.** One person needs six uninterrupted minutes for a check and starts at the earliest possible time, 19:50. Switching away loses all progress. A handover becomes possible at 19:52 and takes three minutes including recovery of the case. Both jobs must finish by 20:00. A service can watch for the handover without occupying the person. Assume they switch immediately on notification and the service can retain the news.

An immediate interruption finishes the handover at 19:55. Restarting the check then finishes at 20:01. Work back from the handover deadline. The latest switch is 19:57. The check can finish at 19:56, so arrange delivery on completion, with up to one minute for any extra delay. Try two schedules with the same six-minute period. Polling at 19:51 and 19:57 just works if delivery is immediate. Polling at 19:53 and 19:59 and prompting on first detection spoils the check. The service could instead retain the 19:53 observation and deliver it at 19:56. That arrangement needs a reliable completion signal or grounds for relying on the predicted finish. The operator has to know when to start again if the check was stopped. If the service can announce the handover quietly without inducing a switch, leave the timing to the operator within the agreed limits. That changes the assumption of immediate switching ([C.44.BR §4.5](https://fpf.tools/C.44.BR:4.5)).

If the handover has to finish by 19:55, the person must begin it at 19:52. The uninterrupted check fits neither before that start nor after the handover. Change the allocation or the method. Improving recall alone cannot fit the work into those intervals.

**Return to the method.** Separate detection, delivery, switching and recovery. Determine their possible times from the joint result. A useful change can preserve the frequency of observation and alter only the timing or recipient of contact.

#### C.44:5.1 - Can the tutor wait for a report?

A tutor can interrupt at any one of three pauses. The learner needs one consultation. Depending on progress, the tutor could use pauses 1 and 2, 2 and 3, or 1 and 3. Every pair of these schedules shares a pause. No pause works for all three. The schedules look alike at first. Suppose the tutor can learn just one thing after pause 1, in time to act at pause 2. Finding out whether the learner could use pause 2 suffices. Call then if so and at pause 3 otherwise. Finding out whether the learner could have used pause 1 comes too late. A yes leaves two schedules whose only common pause has gone.

Suppose the consultation needs three minutes of a tutor’s four free minutes. Reading a colleague’s report of readiness at pause 2 takes one minute. Checking readiness personally takes two. Allow enough time before the decision for either check and suppose either gives the same answer. Calling at the second or third pause as above takes three minutes in either case, so at most one minute can go on finding out. The report fits if the colleague can observe and report in time. If the only record first available after pause 1 says whether the learner was ready then, even instant delivery of that record cannot settle when to call. The colleague needs to observe something else or be able to report while pause 1 is still open.

If the tutor is to learn from a single report, apply §4.2 at the moment of receipt. Which pauses will still be open then?

**How much should we prepare?** Suppose instead that each consultation can start at any instant within its own window. The first window closes at minute 4. The second opens at minute 8. The tutor can learn at minute 6 which consultation is due. If preparation extends both closing times by two minutes, the tutor can still choose the first consultation at minute 6 or wait for the second. Without that observation or a different note the tutor would have to extend the first window by four minutes to reach the second. The bound in §4.2 uses continuous availability within each window. That assumption fails for the three pauses.

#### C.44:5.2 - Can the dispatcher recover the missing link?

At the end of a shift a dispatcher must remind each site that still owes an inspection and leave the others undisturbed. The dispatcher's only source is a running count of completed inspections, including repeats. Suppose only sites A and B are due, one inspection each. An inspection at A followed by one at B gives the same count at every instant as two inspections at A at the same times. Only the second history calls for a reminder to B. At the point where the service counts completions, can it identify the site? If so, it can remove that site from the list of sites still due. A repeat at A then leaves B on the list. A list read before the last inspection can still prompt an unnecessary call.

**Can we watch the heading alone?** Suppose the dispatcher sees the heading of each arriving report. Two reports under the same heading still give two arrivals. If both belong to a minimal collection that requires action, watching that heading marks both. An earlier heading on the page need never appear on the dispatcher’s screen if the page opens at the latest report. A position higher up on the page does not establish the precedence required in §4.2.1.

Suppose you need to know who owns each open case and when it is due. Begin with a list of case numbers. “For each case, show who is responsible” adds information to the list. “For each case, show its deadline” also adds information to the original list. For the same case, the deadline can move without a change of owner. The owner can change without a change of deadline. Under that comparison the two views are incomparable.

From the original list, “For those same cases, add the owners” marks a move to a more informative view. Switching from one view to the other gains one answer and loses another. “Keep the same cases. Now check deadlines. Bring the owners back before assigning follow-up” marks the switch and the return. Try it after discarding the first view. If you can still recover the owners by case number, allow time to do so. If only a total remains and the correspondence is gone, a stronger reminder cannot recover it.

**Who chose where to look?** An agent consults an original order before revising a date. Did it spot a conflict? A service might have [prompted it](https://fpf.tools/A.15.11:4.1). The agent could itself have set up the prompt earlier, devised the repair or done both. Separate choosing what to preserve, noticing the occasion and using the reply. Before mentioning dates, find out whether the original due date survives replacement. If it would disappear, make sure the agent has ordinary means of keeping earlier material. Observe whether the agent notices the need before drawing attention to that option. Section 4.4 concerns what can be recovered. Section 4.6 concerns who recognised the occasion.

**Were the requests a good guide to the need?** Follow the handovers on a shift, including those that prompted no request. Could a new dispatcher have used help at the handover? A request log would miss the dispatcher who did not know the inspection was due (§4.6).

#### C.44:5.3 - Which delays can occur together?

Start with the aligned schedule in [C.43 §5.7](https://fpf.tools/C.43:5.7). Reads occur every 100 ms and commands every 200 ms, both starting at zero. The next command acts immediately and can use a simultaneous read. The change persists. Suppose a retry in another task now displaces one read. Lose the read at 100 and a change just after zero still gets a response at 200. Lose the read at 200 instead. A change just after 100 waits for the read at 300 and the command at 400. With this second gap a change strictly between 100 and 150 ms misses the 250 ms deadline. At 150 ms it just meets it. Either omission makes a gap of 200 ms. Only the second costs a command opportunity for changes in that range. Protect the read at 200 if the 250 ms limit must hold (§4.5).

**Example of channels that cover each other.** A reminder must arrive by minute eight. In one operating mode X delivers between minutes six and eight and Y between eight and ten. In the other mode they swap. Either can be late, yet the two together suffice. Taking the later times could put both deliveries at minute ten, which neither mode permits. Keep the modes separate. When changing the observer, check which combinations of delays become possible. Here a dispatcher can spare the second interruption if the first delivery has already reached the agent that must act. Which evidence of that arrival could the dispatcher obtain before suppressing the second notice (§4.5)?

#### C.44:5.4 - Which mix of work would favour selective reminders?

In [Wu and colleagues’ comparison, Table 2](https://arxiv.org/pdf/2607.08716#page=8), an agent can select when to send a reminder or send one at every step. Use just those two rows of the comparison. The authors give [50 airline, 114 retail and 114 telecom tasks](https://arxiv.org/pdf/2607.08716#page=7). With one success or failure per task, each percentage reported to one decimal place determines a unique count. Multiply the rate by the number of tasks and round to the nearest whole number. Even for 114 tasks, rounding a percentage by at most 0.05 points moves the implied count by less than 0.06.

| Work | Selective | Every step | Difference in successes |
| --- | ---: | ---: | ---: |
| Airline | 39 | 36 | +3 |
| Retail | 65 | 67 | −2 |
| Telecom | 66 | 68 | −2 |

**Weight each task equally.** Selective reminders give 170 successes against 171. The reported scores are 61.2% and 61.5%. **Weight each field equally.** The averages of the three within-field rates are 64.3% and 63.5%. Which result could apply to tomorrow’s work?

Take the observed rates as fixed for the calculation in §4.6. For an airline share w the difference per task is 3w/50 − 2(1 − w)/114. The last two fields have the same difference here. Selective reminders lead exactly when w exceeds 50/221, about 22.6%. Giving each field a third exceeds this share. The observed 50/278 falls below it.

The authors judge the small difference per task consistent with variation between runs. The calculation explains the reversal in these results. To recommend an arrangement, check whether the gains are reproducible on the relevant mix and what each reminder displaces. In particular, successful completion of the task may coexist with a reply when the agent was meant to remain silent (§11).

