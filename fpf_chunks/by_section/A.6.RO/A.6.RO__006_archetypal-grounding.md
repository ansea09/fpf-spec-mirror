---
chunk_kind: "child"
pattern_id: "A.6.RO"
pattern_title: "Choose Which Reporting Options to Offer Together"
section_id: "A.6.RO:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.RO/A.6.RO__006_archetypal-grounding.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "A.6.RO — Choose Which Reporting Options to Offer Together"
  - "A.6.RO:5 — Archetypal Grounding"
line_start: 19032
line_end: 19091
dependencies:
  - "A.4"
  - "A.6"
  - "A.6.C"
  - "C.32.LCA"
keywords:
---

### A.6.RO:5 - Archetypal Grounding

#### A.6.RO:5.1 - How much do we need to know to release a batch?

Each of two checks concerns a different part of a batch. Both must pass for release. The first laboratory reports the first result. A second laboratory, which sees both results, can report the second or report whether the two agree. Either rule is allowed for each of the four outcomes. The supervisor knows these terms but cannot tell which rule the second laboratory used. The supervisor knows which report came from which laboratory, and both arrive before the decision with no other clues ([A.6 §5.4](https://fpf.tools/A.6:5.4)).

**Release if and only if both passed.** If the first answer is no, withhold the batch. If the first answer is yes, the second message gives the second result under either rule. We can leave the choice open.

**Where did those two rules come from (§4.4)?** Allow any table of yes/no messages for the second laboratory. Keep the release rule: two yeses. After a pass on the first check, the message must give the second result. After a failure on the first, either message works for each second result. That gives four tables. Reporting the second result and reporting agreement are two of them. If the laboratory sees only the second result, it must send the same message for that result whether the first check passed or failed. Only reporting the second result survives. For the repair decision, let the second laboratory see both results again and return to the two original rules.

**Tell the workshop to correct all and only the failed parts.** Take the same first answer, no. The second message says yes. If it reports the second check, correct only the first part. If it reports agreement, correct both. The supervisor cannot issue one correct repair order on this evidence. A notice of the rule with the report when the first check fails would do. The second laboratory knows when that happens. [What if the clerk issuing the notice does not?](https://fpf.tools/A.6.C:5.7) Get the notice to the supervisor before the order. If the workshop chooses what to repair, it needs the distinction itself (§4.6).

**What if we cannot identify the sender?** If the supervisor knows the reports concern this batch but hears just one “yes” and one “no”, either part may have failed alone. Both could have failed if the second laboratory confirmed agreement. Even knowing that the second laboratory reported the result itself would leave a choice between two different repairs. For release alone, two “yes” answers still mean exactly that both passed. Could a batch pass both checks and still fail in use? [Test the checks against the intended use](https://fpf.tools/SYSE.2:4.3) before relying on them for that further claim.

**What would we gain by identifying the senders or announcing the rule?** Keep both rules available. Count the yes/no questions about the two test results we could answer on every batch (§4.2). With the names and the rule we know both results. Four separate outcomes give 16 questions. Names alone distinguish both passes, failure of the second alone and failure of the first with the second result unknown. Three groups give eight questions.

Now remove the names. A separate notice tells us the second laboratory’s rule without identifying its report. A single “yes” under direct reporting links the two single failures. A single “yes” under the agreement rule links failure of the second alone to failure of both. So all three failure cases must give the same answer. Two passes stay separate. We get four questions, the same as with neither label. Yet two “no” replies under the direct rule identify both failures on **that** batch. Without the notice, two “no” replies could also mean that only the first failed.

**Which information should we keep when setting up the sorter?** The sorter reads the first result directly. If the first part passed, it ignores the switch. If the first part failed, the sorter sends it for repair and includes the second part when the switch is on. The supervisor has only the two replies and their labels or accompanying notice and must set the switch on every batch before seeing what the sorter does. When the sorter sends the first part for repair, it must send the second if and only if the second also failed.

With the unnamed replies, add only the rule notice. When the switch matters the first report says “no”, so any “yes” must come from the second laboratory. Set the switch on for two “no” replies under direct reporting or exactly one “yes” under the agreement rule. Set it off otherwise. If the first part passed, either setting works. Labelling the replies with the senders’ names instead leaves the second result open precisely when the setting matters. The names settle more yes/no questions and still lose this choice (§4.2).

**Preserve what the supervisor could establish about the first check.** Now compare records for the same batch, with all four outcomes possible and no other evidence. The old record showed only whether both checks passed. It established that the first passed when both did. Otherwise it left the first result open. A new record showing only the first result keeps that finding. It groups two passes with a first pass and a second failure. The supervisor could not tell in that second case before, but the first result is the same. The new record does not tell us whether the old one established the pass.

A record showing only the second result would instead group two passes with failure of the first and success of the second. The old record was inconclusive there too. This time the earlier finding would be false in the case now indistinguishable from two passes. That change loses a finding (§4.1).

**Could we use a different short report?** Restore the sender names and keep the first report. The supervisor must again order exactly the repairs needed. Make one row for each possible first result. On either row the supervisor must be able to tell whether the second check passed. So, for a fixed second reporting rule with just two messages, assign different messages to the two second results on each row. You can choose the assignment separately on the two rows. Of these four tables, which also work with the original release rule? The row for a pass on the first check must give the second result. That leaves two possibilities for the other row, giving the direct and the agreement rules. For repair alone, take any two of the four tables. How could the supervisor tell which assignment applies on each row where they differ?

For repair alone, if the second laboratory chooses before testing and may keep **all four** rules, each pair differs on some row. On that row either “yes” or “no” would require opposite readings under the two rules. No single rule can be added to another without notice. To identify how to read the reports, a notice fixed by the rule alone needs four distinct values (§4.4). If we also retain the original release rule, only the two tables common to both tasks remain. A notice with two values suffices and one cannot distinguish their different assignments after a failed first check.

If the laboratory has to give notice **before choosing and before testing**, and we promise it every choice after that, the supervisor will still have to allow for both readings. No number of advance notices will do.

With just the rule and the first result to go on, the second laboratory can say which assignment applies on the actual row. After both results are in, it could also send the second result itself if permitted. In either case two values suffice and one cannot, since either second result remains possible for the same two reports (§4.6). This tells us how to read this batch without necessarily telling us how the laboratory would report on another. If the agreement leaves only the original two rules open, a notice whenever the first laboratory reports “no” suffices as above.

**Which choice is largest?** Keep the first report. This time the second laboratory sends a digit for the second result, without identifying its rule. For fail and pass respectively the three rules use X: 0 and 1, Y: 1 and 0, Z: 2 and 0. Each works alone. Under X a 0 means failure. Under either other rule it means success. If we first accept X, we cannot add Y or Z. Without X we can keep both: 0 means success and 1 or 2 means failure. This is the only longest list. Neither list includes the other, so no workable list includes them all (§4.4).

#### A.6.RO:5.2 - Can any two teams shorten their handovers?

Three teams each have the same confirmed delivery date. The incoming shift has to give it to a customer by noon. Each team offers a full handover with the date or a short one without it. Either version identifies the order. Nothing else would tell the shift the date.

Take two possible dates. If everyone sends the short version, the evidence is the same. Look at the choices used in the conflict: **three short handovers**. Require one team to use the full version. Any of the three will do if their handovers arrive in time. Under §4.3 a team entitled to send a short handover cannot be counted on to distinguish even one pair of dates. With one team assigned the full report, the other two can choose freely. Apply §4.5. Choosing one of the three full handovers to require gives three different agreements, none of which permits another short option. Combining all their freedoms would recreate the conflict.

**Who can choose which pair?** To let *any* two shorten their reports on a given day, let the pair claim that choice in time to assign the duty to the remaining team before the handovers. The three teams can now use any combination except three short reports, provided the assignment can be settled in time. Naming the same team in advance would take away its chance of shortening. Who can make and communicate that assignment? Without it or another way to keep one full handover, giving each team permission to shorten its report would allow all three to do so.

#### A.6.RO:5.3 - What if we only have to book a visit?

Three branches must meet. Each branch offers to report its hours or simply to confirm that it has an opening. Only one branch has a restriction, and the organiser already knows which one. It can attend on Monday or Tuesday, Tuesday or Wednesday, or Wednesday or Monday. The others can attend on all three days. The organiser must book one day without further consultation.

Try §4.2 on the three possible restrictions together. The restricted branch's confirmation alone leaves all three possibilities open. Any two have a day in common. No day suits all three. It is enough for that branch to name **one** day it can attend. There is no need to disclose its other openings. Now suppose the clerk who sends the report at each branch is shown just one available day, not how many more there are. The clerk cannot tell from this whether the organiser needs a report from that branch. Either identify the restricted branch to its clerk or ask every clerk to send the day shown without giving up any other day the branch could attend. The organiser can then use the day named by the branch known to have the restriction. Check the proposal again: if a branch's offer binds it to that day, even the unrestricted branches can now make incompatible offers.

**Which reporting rules could the restricted branch keep?** Restore the nonbinding reports and let the clerks see the schedules. Let the branch name the first or the last of its two days in calendar order and identify the rule. Either rule splits the three restrictions. The two rules need not distinguish the same pairs. The organiser can use the named day even if the rule name is lost, since that day is available under either reading (§§4.2–4.3). To leave the organiser **every possible day and no other**, the same report must never cover two different pairs of available days. One rule that always names the earliest day fails that test. A rule identifying the unavailable day preserves the choice (§4.1).

Let the branch choose either rule for every pair. Even when the rule is named, “first, Monday” fits both Monday–Tuesday and Monday–Wednesday. “Last, Wednesday” fits Monday–Wednesday and Tuesday–Wednesday. The three restrictions are connected. Only constant yes/no questions about the restriction can always be answered (§4.2). We can still book a meeting. Each report supplies a suitable day even though no one day works along the entire chain.

**Can we agree on one simple rule for booking?** Replace those reports with one notice of our own design (§4.6). The organiser knows which branch has the restriction but has no other information about its available days. Group the openings that allow Monday and those that allow Tuesday. These groups cover all the openings and overlap when both days suit. Assign that opening to Monday. Now the branch can send Monday if available and Tuesday otherwise. A single possible value would leave all three restrictions together. Two distinct values are necessary and sufficient to book. To preserve every available day, the notice must distinguish all three restrictions. Naming the unavailable day does this in three values.

**Whose knowledge counts?** Suppose next the branch has chosen one day and a courier must report that exact day. The organiser knows which two were available. The courier knows the day chosen but not the pair. Each pair is possible and either day in it could be chosen. Two signals per pair would be enough if the courier also knew the pair. Without that knowledge the courier must distinguish **all three** days: for any two given the same signal, the organiser might be looking at precisely those two. Sending the day always works (§4.6).

A binding offer, by contrast, changed the meeting choices themselves. A shorter report might also free time for a further check, or a new reporting duty change who volunteers. Return to §4.6: who can still participate and what can each tell in time?

