---
chunk_kind: "child"
pattern_id: "C.44"
pattern_title: "Engineer Attention Control for Work with Multiple Demands"
section_id: "C.44:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.44/C.44__006_archetypal-grounding.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "C.44 — Engineer Attention Control for Work with Multiple Demands"
  - "C.44:5 — Archetypal Grounding"
line_start: 101081
line_end: 101129
dependencies:
  - "A.15.8"
  - "C.27.RTA"
  - "C.39.QR"
  - "C.43"
keywords:
---

### C.44:5 - Archetypal Grounding

**Example. Which report should I open?** A coordinator must release a document if both reviews are favourable and hold it otherwise. Two offices file one report each. Both were favourable yesterday. The coordinator knows that exactly one office has replaced its report. Its verdict could go either way. There is time to open one report before another appointment.

“Check before release” leaves the choice of report open. Whichever office the coordinator tries, it could be the other that filed the replacement. Reading the unchanged report would then leave both decisions possible. Always holding would miss a required release.

The register knows which office filed the replacement but cannot read the verdict. Show the office with the case until the decision. For either office and either verdict the coordinator can decide if the mark arrives reliably and locating and reading the report still leaves time for the appointment. If a delay leaves no way to identify the replacement in time, the guarantee is lost. Retain the mark with this case until use or choose the report earlier. If finding the report takes too long, open it directly. A display that already does this can suffice. For an AI agent with one call to spare, include the office in the notification and make sure it survives any shortening. Opening the report for the agent takes over the choice of source. If both reports can change, try reading one as soon as its verdict becomes final, involving a second reviewer or revising the deadline. A reminder about one favourable report cannot settle the other.

**How much can we leave for the reader to find out?** Release exactly when all `n` verdicts are favourable. All started favourable. The register knows only which `t` reports have been replaced. Any set of that size and any combination of replacement verdicts are possible. After one reliable cue from the register the coordinator can open at most `b` reports, with `1 ≤ t ≤ b ≤ n`. Nothing else changes or reveals information.

* Each opening shows just the current verdict. Consider the path on which every verdict is favourable. Every replacement must be read. Any missed one could alone reverse the decision unseen. Thus the reports on this path, padded if necessary to `b`, must contain every replacement set assigned to that cue. Conversely, reading such a group suffices. The minimum number of cues is the covering number `C(n,b,t)`, the fewest groups of size `b` that between them contain every set of size `t`. For one replacement, group the offices in batches of at most `b`. Exactly `⌈n/b⌉` cues suffice.
* For example, with four reports, three openings and two replacements, use 123, 124 and 134. Two triples share a pair and can cover only five of the six pairs. Three cues are necessary.
* Now let each opening also show whether that report was replaced. Two cues suffice. Divide the six pairs into the consecutive pairs of two lists, **1–2–3–4** and **3–1–4–2**. Signal the list containing the replaced pair as neighbours. Open its second report. If replaced, open its two neighbours. Otherwise only the last pair is possible. Open those two. One cue cannot suffice. If the first report is unchanged, any two of the other three could be the replacements. The next report might also be unchanged, leaving two replacements and one opening.

More generally, with replacement flags, one cue can cover at most `binom(b,t)` sets, the number of ways to choose `t` positions among `b`. Follow its rule with all verdicts favourable. Ignore repeated readings and complete shorter paths with unread reports in a fixed order up to `b` distinct readings. The positions of the replacement flags now determine the path step by step and hence all `t` replacements. Divide `binom(n,t)` by `binom(b,t)` and round up for a lower bound on the number of cues. Attaining it still takes a construction.

**Can we afford a working scheme?** Divide the reports into blocks of at most `floor(b/t)` reports. Use `m = ceil(n / floor(b/t))` blocks. Signal the blocks containing replacements, padding with other blocks to exactly `t` if needed. There are at least `t` blocks and reading all reports in the selected blocks takes at most `b` openings. This works even without flags and uses at most `binom(m,t)` cues. Both parties can use ordered block numbers. If bits are scarce, check the cost of encoding and decoding the set.

**Will 150 cues do?** For 100 reports, two replacements and ten openings, the twenty blocks of five give 190 possible pairs of blocks. The lower bound is 110. Look for groups that cover more pairs per cue. Arrange the reports in ten rows and ten columns.

* **With replacement flags, 110 cues suffice.** For two replacements in one row or column, name it and open it. That uses 20 cues. Otherwise send the two rows in order of increasing column of the replacements. There are 90 ordered pairs. Scan the first row from the left until the flag at position `i`, counting from one. In the second row open everything to its right. Both replacements are among the `i + (10 − i)` reports opened. For a square of side `b ≥ 2` this gives `2b + b(b − 1) = b(b + 1)` cues, meeting the counting bound with `b` openings.
* **With verdicts alone, 130 cues suffice.** Keep the 20 row and column cues. Number both coordinates from 0 to 9. For other pairs of replacements signal a starting column `c` from 0 to 10 and a step `m` from 1 to 10. In row `x` open column `(c + mx) mod 11`, skipping column 10. That gives 110 further cues. To find one, try each step, setting the start to hit the first replacement. At the other row the ten steps give ten distinct columns other than the first, since 11 is prime and the rows differ by less than 11. One must hit the second replacement. This construction settles the budget of 150 without finding the minimum for verdicts alone.

**Return to the design.** What can the reader learn only after looking? Before prescribing a list, try a rule that uses that observation. Count the cost of learning and following it. Saving a distinction in the first message can cost more than it saves.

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

