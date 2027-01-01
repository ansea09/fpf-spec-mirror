---
chunk_kind: "child"
pattern_id: "A.15.9"
pattern_title: "Use or Request a Bounded Result from Another Practice"
section_id: "A.15.9:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.9/A.15.9__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.15.9 — Use or Request a Bounded Result from Another Practice"
  - "A.15.9:5 — Archetypal Grounding"
line_start: 38290
line_end: 38337
dependencies:
  - "A.10"
  - "A.13"
  - "A.15"
  - "A.15.1"
  - "A.15.7"
  - "A.2.1"
  - "A.2.2"
  - "A.2.8"
  - "A.2.9"
  - "C.11.DUA"
  - "C.2.1"
  - "C.38"
  - "C.39"
  - "E.18.1"
  - "F.6"
keywords:
---

### A.15.9:5 - Archetypal Grounding

#### A.15.9:5.1 - Which payroll scheduling question can the existing result answer?

An administrator asks whether moving one contractor submission from Thursday to Friday will miss the current pay run. The payroll office has confirmed Thursday for this contractor in this run. Only the proposed later date is unresolved. Before requesting new payroll Work, the administrator finds a dated payroll result covering the same payroll entity, cutoff, and calendar edition. The source is current for employee payments but explicitly excludes the contractor batch.

The answer about Friday is still open. The employee calendar would read the same whether the contractor cutoff was Thursday or Friday. If that answer is needed to decide on the move, obtain the rule for this contractor and this pay run while the choice is still available. For a recipient who only needs one date already known to make the current run, Thursday answers the question. An agreement to retain Thursday can close the scheduling decision. A payroll specialist asked for an eligible date can supply one. If also entrusted with choosing and booking that date, the specialist can complete the booking (§4.2).

**When would a summary settle feasibility and still leave the date open?** Consider a different scheduling request. Two groups must submit on the same day. Of three possible dates, each group can use exactly two. Each rules out only one date, so at least one of the three must work for both. Yet either group could rule out the particular date the administrator names. To schedule the submission, the administrator can ask payroll to confirm a date for both groups. Now change the summary. If one group can use all three dates, a date confirmed for the other group suffices.

**Who devised the check?** A worksheet counting eligible groups by date already offers a method. A count of two identifies a common day. The specialist could verify the counts independently against the calendars. To observe which check the specialist devises, give the scheduling requirement and access to the calendars before offering the sheet.

**Now let the groups change.** Suppose the first group can submit on Monday or Tuesday and the second on Tuesday or Wednesday. Each calendar supplies a test. Tuesday passes both. Keeping Tuesday suffices even if either group withdraws (§4.3). Leaving the joint submission drops a test on dates. Losing a date removes a candidate. If Tuesday itself disappears and the second group withdraws, we need Monday. The symmetric case requires Wednesday. If these changes can occur together and we learn which before choosing, keep all three dates. Swapping the calendars leaves every count unchanged. Can the first group submit on Monday? The two assignments of calendars give opposite answers. Retain access to that group's entry if this question will matter. A fresh calculation on the totals alone cannot recover it.

**Will the administrator know enough to book?** Keep those same calendars. Tuesday becomes unavailable and one group withdraws. The administrator knows both facts but cannot tell which group withdrew. Monday alone works for the first group and Wednesday alone for the second. Keeping all three dates still leaves the administrator unable to name one. If payroll knows who withdrew, ask it to confirm a date for the remaining group (§4.3).

Now let Tuesday be the only date for the second group and let the first also offer four other dates. Allow the loss of up to one date and the withdrawal of up to one group, independently. Keep Tuesday and any one extra date. If Tuesday goes, the only remaining way to qualify is for the second group to withdraw. Each extra date has exactly one strictly better substitute, Tuesday. So the four extra dates share one failure set with `d = 1` and `f = 1` (§4.3). Now suppose a date can be missing at booking only if both groups still participate. Tuesday alone suffices. If Tuesday is missing, even the full calendar has no common date. A rule about who was still participating when the date first disappeared would let the second group withdraw afterwards. We would need the extra date again.

#### A.15.9:5.2 - A heat-pump choice needs one acoustic result

An engineering team is choosing a compressor operating region. It already has a general product noise rating, but the decision concerns tonal noise in a named room, mounting configuration, and speed range. The general rating is useful source material but is not qualified for that use.

Suppose the existing qualified operating region remains available, but the proposed region could meet an important capacity need before the controller choice. The acoustics team can answer the configuration-specific question in that window using an available test setup; the expected gain over keeping the existing region warrants the preparation, test, interpretation, and delay together. This case premise selects acquisition; a general rating or merely cheap test would not do so.

The team asks for the observed tonal-noise limits for this compressor, mounting, room and speed range, with the tested conditions and unsupported region. Check whether the order or an applicable rule also calls for vibration limits. If those limits are optional, add them only if the expected further gain warrants the extra cost and time while the choice is still open. A supported limit, objection or missing-test finding can inform the controller decision.

The request could read “For the controller choice, please report the observed tonal-noise limits for this compressor, mounting, room and speed range before we fix the controller. Give the tested conditions and identify the region for which we lack support.” The team supplies the identifiers and the decision date with the request (§4.2). The acoustics practice keeps its Method and evidence rules; the engineering team keeps the architecture decision.

If the question later becomes which complete internal, provider, reuse, or redesign way can make the same accepted control result available, leave this one-contribution question and use `C.38`.

#### A.15.9:5.3 - A fluent tool output is not specialist approval

A case worker receives a generated summary labelled *verified legal review*. The summary cites no governing edition, jurisdiction, case configuration, performing Agent, Method, or authority. It may help locate sources, but it cannot support the current eligibility decision.

The case worker returns: “The generated summary can help locate sources, but is not qualified for this eligibility decision in this jurisdiction. That decision remains blocked on the missing legal basis.”

Suppose the case worker can choose whether to seek a dated assessment. Apply §4.1 step 3 to the contribution it could make and the cost of obtaining it. Now keep the same summary, expected answer and cost. Suppose instead that an authorized officer has already commissioned a fresh assessment and the responsible service has accepted the order under a rule that makes it binding. Arrange that assessment or obtain an authorized change to the order. Here the case worker retains the eligibility decision. An applicable assessment can supply grounds for it.

In either case, evidence that the tool or another Agent performed a particular piece of legal research would support that attribution. Authority to assess the case or decide eligibility needs separate grounds.

#### A.15.9:5.4 - Which test report was missing?

A supplier says it forwards every test report to the release officer. It also chooses which tests to run. Could it omit a test without anyone noticing? Start with the tests required for this revision and occasion. Establish who can change that list. A list the supplier can silently shorten may hide a missing test.

For each required test compare an independent record of runs and results with what the supplier actually sent and what the officer received by the deadline. If the record covers every run through the deadline and contains no run of that test, the test did not run by then. A recorded result missing from the material sent calls for examining how that material was selected. If it was sent in time but arrived late, investigate delivery. If it was dispatched too late, trace the delay back through preparation and testing. A missing report alone need not tell us which happened.

Suppose the release officer has each report the supplier sent. The independent record shows no run of one required test. Does the record cover runs by a subcontractor? If the supplier could have used that route unrecorded, the gap leaves both an omitted test and an unreported result possible (§4.1, step 8). Ask for the subcontractor’s evidence while there is still time to act. Apply the rule for missing results. Even conclusive evidence that the test never ran leaves its result missing. Check whether anyone still owes a test or a report, by when and who can change those terms.

