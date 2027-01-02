---
chunk_kind: "child"
pattern_id: "F.12"
pattern_title: "Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
section_id: "F.12:6"
section_title: "The binding, as eight practical rules"
source_path: "FPF-Spec.md"
output_path: "by_section/F.12/F.12__007_the-binding-as-eight-practical-rules.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.12 — Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
  - "F.12:6 — The binding, as eight practical rules"
line_start: 153192
line_end: 153283
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.17"
  - "A.18"
  - "A.2.3"
  - "A.3.2"
  - "A.6.1"
  - "A.6.RCD"
  - "B.3"
  - "C.16"
  - "C.16.P"
  - "C.2"
  - "E.13"
  - "F.0.1"
  - "F.1"
  - "F.10"
  - "F.11"
  - "F.17"
  - "F.2"
  - "F.3"
  - "F.5"
  - "F.9"
  - "U.PromiseContent"
keywords:
  - "ClauseStatus"
  - "EvidenceStatus"
  - "PromiseContent"
  - "declared result scale"
  - "delivery Work"
  - "evaluation Work"
  - "indicator recovery"
  - "measured value"
  - "observation"
  - "operation result binding"
---

### F.12:6 - The binding, as eight practical rules

**R1 — Match the promise to delivery.**
Identify the terms in force for the recipient on that occasion. Match the cases they cover to the actions and outcomes you can establish. Check what an unmatched case could change. Resolve it or bound its effect for the judgement at hand (R4). Carry out any investigation the terms require. An incomplete work log and an unanswered request can leave the same gap. Was one service due for each recipient, or did the results have to work together? Was the provider bound to supply an existing result or perform the work anew? In the latter case establish that performance too ([§9.4](https://fpf.tools/F.12:9.4)). If the order leaves the method of judgement to the evaluator, ask which differences in performance would change the required verdict, including failure to deliver. Select evidence that can distinguish those cases (§6.2). Keep the exact promise content, `PromiseContentUse`, delivery and fulfilment distinct under A.2.3. An abstract service label or lexical cell is not enough, and the later evaluation does not make those delivery-side relations obtain.

**R2 — Establish what the evidence concerns.**
Ask whether the evidence directly concerns the promised outcome in its window. A receipt naming the recipient and the promised edition may establish delivery. For a measured characteristic, check whether the observation and measurement model directly concern that characteristic. If they do, use C.16 for measurement and A.10 for evidence use. Commands, approvals and MethodDescriptions can establish a separately promised command, approval or document when the evidence supports it. A claim about a subsequent outcome needs grounds for that outcome.

**R3 — Recover an indicator relation when one is needed.**
If a distinct observed indicator stands in for the promised characteristic or outcome, name both participants and cite the pattern that defines or tests that exact relation. Use C.16.P to recover the construction and distortion risk. If no current rule supplies the relation, return A.6.RCD `missing-governor` for that inference. Look for direct evidence or an independent bound that settles the original question.

Use E.13 only when the indicator is optimized or used as a target, incentive, gate, release argument, reputation signal, repair target, or decision driver.

**R4 — Perform the evaluation.**
Select the delivery facts, affected-state references and measured values that the acceptance rule uses. Apply its comparison or aggregation with the specified population, exclusions, uncertainty treatment and result scale.

**When a record is missing, read the terms before estimating what happened.** Apply any agreed rule for missing data to the calculation it governs. If the provider promised to supply the record or to perform a particular procedure, check that undertaking separately. For a question about the actual outcome, start with what the available evidence establishes.

**Work back from the point at which the verdict would change.** For a promise covering every case, one confirmed failure can settle the question. For a minimum share of equally weighted cases, establish how many cases count and how many more successes would reach the threshold. Could the unclassified cases supply that many? How many successes can other evidence already guarantee? For weighted shares, compare the corresponding weights. If the number of eligible cases itself is uncertain, use §6.2.

Check that the facts you rely on can hold together. Resolve conflicts or use independent grounds that settle the question. If the entire range you can establish gives the same verdict under the rule, report it. If the range spans different verdicts, check which of them can really occur. A tighter bound may settle the question. If several verdicts still fit the evidence, report what you know and what you would still have to establish.

When the claim or receiving use consumes a dated evaluation occurrence, establish the A.13 evaluator at the scale claimed and the Work that enacted the evaluation Method under A.15.1 and A.2.3:4.3. For a joint judgement establish how it was reached. Where separate judgements were due, establish each one (§9.4). Add F.6 only for precise assignment-bound attribution.

Recover an exact A.6.1 application and its argument/result binding when claimed or required by the rule. Cite a particular MethodDescription edition when its content changes the evaluation or replay.

**R5 — Use the declared result scale.**
Read the admissible results from the acceptance specification’s `verdictScaleDescriptionRef`. For a measured promise, recover the characteristic, scale, unit, aggregation and comparison used by its rule. Typical calculation shapes include:

* a value at or above, or at or below, a threshold;
* a stated percentile at or below a target;
* a share such as good time divided by total time;
* an event count within a limit;
* all relevant values remaining inside a band.

The calculation shape does not select a verdict scale. Use the exact scale declared by the acceptance specification.

**R6 — State every needed relation directly.**
Use A.2.3 for promise use, delivery, and fulfilment; A.15.1 for observing the delivery, C.2 for combining the resulting claims, A.17 and A.18 for the characteristic, scale and unit, C.16 for measurement; the defining or testing pattern for any indicator relation; A.10 for the descriptive evidence-provenance path and bounded reliance on independently established direct relations; B.3 only for an actual named assurance claim; and F.9 only when distinct local meanings themselves require a semantic relation.

One generic Bridge cannot establish clause–Work fit, measurement, indicator validity, evidence, evaluation, status, or fulfilment. A passing reliance disposition requires the evidence demanded by the acceptance claim and its direct rule; a descriptive path alone is insufficient.

**R7 — Keep the window and population explicit.**
Count eligible cases from the event the promise names. Compare that population with the one the records cover. Resolve omissions, exclusions and duplicates before relying on a count, or bound their effect. A monthly verdict, a batch verdict and an incident verdict answer different questions. Keep earlier verdicts with the promise, monitor and window used at the time.

**R8 — Preserve result, status, and assertion boundaries.**
Keep the result on its declared acceptance scale. When the evidence leaves more than one fulfilment outcome open, report what the evidence settles, what remains open and which fact would distinguish the outcomes. Assert a ClauseStatus such as `Satisfied`, `Violated` or `Pending`, or an EvidenceStatus such as `Inconclusive`, only under its applicable F.10 rule. Create a verdict episteme when another use needs that durable assertion.

#### F.12:6.1 - What can we still establish after changing which cases get through?

**Find the earliest event the promise covers.** For each change of equipment or rule, [find the first place an eligible case could disappear](https://fpf.tools/A.1.CSD:4.1). Who could still observe it before this happens? Whom could that observation miss? Trace eligible cases to the result the terms require. Include every route that could change the verdict. A record of sending can leave receipt, response and the continued ability to send undecided. Which of these was promised?

**Before withdrawing the old monitor**, follow a case that starts before the change and could finish after it. Use the terms governing that case. Trace the agreed start time and any case identifier across the change. If the identifier changes or is missing, compare the originating event, the recipient and the sequence of reports. Check whether more than one match still fits. Try matching a repeated report and a second event with the same description. If the records would look alike, find what could still distinguish the events or bound the effect of the uncertainty (§6.2). If the terms still measure from the original event, neither switching nor rolling back restarts the clock. [What provision does the transition need](https://fpf.tools/SYSE.55:4.2)? Keep what you will need to match events and responses across the change, including responses by other means. [Could moving the observation closer to the user](https://sre.google/workbook/implementing-slos/) reveal a failure? [Could the comparison itself change who gets through](https://fpf.tools/SYSE.17:4.1)?

**If only counts survive**, what could both monitors miss? Suppose each records at most once per case and nothing else. On the same `n` eligible cases, the old monitor records `a` and the new one `b`. [How many of the cases in the new record could also have appeared in the old one](https://fpf.tools/C.29.1:4.4.1)? Use one counter per eligible case. Mark any `a` counters to represent the old record. You need no names to find the possible counts. To minimise overlap, choose as many of the `b` new entries as possible from the `n − a` unmarked cases. To increase overlap by one without changing either total, replace an unmarked case in the new record with a marked one outside it. Repeat until all `b` are marked or all `a` marked cases are in the new record. With just those totals, the number `r` recorded by both can be any integer from `max(0, a + b − n)` to `min(a, b)`. Thus `a − r` cases visible to the old monitor disappear from view and `n − a − b + r` appear in neither record. Use the same `r` for both. Without a bound on the number of cases, the two logs alone put no ceiling on omissions ([§9.5](https://fpf.tools/F.12:9.5)).

**Which question are you asking?**

* Did the provider meet the promise in each period? Apply that period’s terms to its cases, including those absent from the register. Use R4 when the record leaves the result uncertain.
* How would another rule score the **same past outcomes**? Keep the underlying events and outcomes fixed, including cases the old rule omitted. Reapply eligibility, duration and success rules to all cases each rule needs. Before losing the detail, [select the groups to count for each later decision](https://fpf.tools/C.29.1:4.4.1). Add contributions from disjoint groups before applying a joint threshold. For weighted cases add the corresponding weights (§6.2). A count of timely replies may cease to suffice if the deadline changes. Which response times or counts by time interval will still be available?
* What would happen **if we changed how we work**? The change can alter which events occur and how the provider responds. Choose an outcome that matters to the recipient and establish grounds for the comparison under C.28. Rescoring old outcomes alone leaves the effects of the change open.

**Who did the work?** What action was due and who performed it ([§9.5](https://fpf.tools/F.12:9.5))? Trace what reached the recipient and any subsequent use that matters (A.2.3 §4.3). If the promise calls for a qualified responder, establish when the qualification had to hold and what happened at any handover (A.2.5 §4.5).

**When you need to know who improved the rule**, trace the change back to a case that the old rule could miss or handle differently. For a possible omission, look for evidence of who noticed it and how. An early report can lead you to whoever recognised the gap or to someone passing on another’s finding. Trace the observation to the evidence and hints available to whoever made it at the time. To credit a first discovery, check what is known about earlier attempts. A reviewer asked to verify a known omission can confirm it without having discovered it. Who chose the change? Follow the proposal into the version installed and the decisions in which it was used. Who tested the revision? Look for the comparison that showed what happened to the case that prompted the change and to cases the old rule handled correctly. An admission log alone can leave all three contributions open.

#### F.12:6.2 - Which unresolved cases could change the verdict?

The terms may be clear while some facts that determine eligibility are still missing. A.2.6 §7.1 asks whether the conditions of a claim apply. The acceptance rule tells you which occurrences count under those conditions. One condition can admit several occurrences. Count the units the promise names, even when one fact decides eligibility for all of them.

**Keep cases together when the same fact decides them.** Apply any agreed treatment of missing data first (R4). Find the outstanding fact and follow what each possible answer would change. Recalculate both the number of eligible cases and the number of successes among them. If two facts depend on one another, use only combinations that can hold together. When the terms themselves are in dispute, show what follows under each reading and identify who can settle which one governs.

**How many cases missed the target?** When every case either succeeds or fails, subtract the number of successes from the number of eligible cases in each account consistent with the evidence. Report the possible counts of failures or their bounds. Combining the largest population from one account with the fewest successes from another can overstate what was possible. If any number of failures could have gone unrecorded, a register of completed work alone puts no upper limit on misses.

**For a minimum share, count what each case contributes towards the target.** Suppose the list of possible cases is complete, each eligible case has equal weight and the required minimum share of successes is `p/q`, with `0 ≤ p ≤ q` and `q > 0`. For `s` successes among `n > 0` eligible cases, the target is met exactly when `q × s − p × n ≥ 0`. So each eligible success contributes `q − p`, each eligible failure contributes `−p` and an excluded case contributes zero. Check a possible empty population separately under the terms. For fixed nonnegative weights, multiply each contribution by its weight. Use the comparison only for positive total eligible weight.

**Which fact should you check if you have time for one enquiry?** Suppose the cases that certainly count have positive total weight. The remaining cases fall into disjoint groups. Each group counts in full or stays out, and any combination of those choices is possible. You know how each case would score if included. You can establish whether any one group counts. The answer tells you only about that group.

1. Add the contributions of the cases that certainly count. For each unsettled group, add up what it would contribute if included.
2. For the lowest possible total, include all groups with negative contributions and omit the positive ones. For the highest, do the reverse. Both choices are possible under the assumptions. If the lowest is at least zero, the target was met. If the highest is below zero, it was missed.
3. If both verdicts remain possible, choose a group whose contribution has the largest absolute value. Call that value `w`. The more favourable answer includes a positive contribution or excludes a negative one. It raises the lowest total by `w`. The other answer lowers the highest by `w`. In each case the other groups can still vary as before. Will the raised minimum reach zero and the lowered maximum fall below zero? If so, either answer settles the verdict. If either test fails, every smaller change fails that test too. No single question about one group's eligibility can then guarantee a verdict, though a particular answer can still help.

[Try one approval covering several requests, then allow separate approvals](https://fpf.tools/F.12:9.6).

**What will the next evaluator need?** Take the cases with the same success criterion and unchanged weights. For a given record, find one account consistent with it and all the other evidence the evaluator will have. If none fits, resolve the conflict. Can another such account reverse the verdict? If one can, the evidence cannot settle it. Otherwise the first verdict holds throughout. For a guarantee, [check every record that could arise](https://fpf.tools/C.29.1:4.4.1).

For positive total eligible weight, consider which minimum shares the next evaluator might have to test. First suppose any allowed minimum can be applied to the same record with the same other evidence, whatever the true share. Two possible shares give different verdicts exactly for minima above the smaller and at most the larger. The record and available evidence suffice if no allowed minimum separates any two shares still possible. To answer for **every minimum from zero to one**, they must therefore determine the share itself. Conversely the exact share settles all those tests. Keeping the total eligible weight and the weight of successes suffices. For unit weights the two counts suffice. If the minimum is known before the report is made, a verified answer for that minimum may suffice for that use alone. If the choice of minimum itself reveals information, compare only the shares still possible with that minimum and the other evidence. Apply the terms for an empty group or zero total weight separately. If eligibility can change, return to §6.1. [Which information can an earlier pass or failure hide](https://fpf.tools/F.12:9.6)?

**For your own evaluation**, trace each disputed case to the condition that would make it count. Check which other cases the same approval, period or event would include or exclude. When groups depend on each other, one answer can settle several contributions at once. Recompute the attainable range under each answer, observing the joint conditions. The largest individual contribution can then point you to the wrong question. If the evidence permits no consistent account, resolve the conflict before relying on the calculation. For a duty to reply in an individual case, establish separately who was bound and on what grounds (A.2.8).

**Further reading.** Feng, Huber, Glavic and Kennedy, [*Efficient Uncertainty Tracking for Complex Queries with Attribute-level Bounds*, §3.2](https://arxiv.org/pdf/2102.11796#page=4), explain how alternative completions of incomplete data affect query results. The calculation here uses the stated eligibility conditions to identify attainable totals.

