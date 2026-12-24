---
chunk_kind: "child"
pattern_id: "F.12"
pattern_title: "Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
section_id: "F.12:6"
section_title: "The binding, as eight practical rules"
source_path: "FPF-Spec.md"
output_path: "by_section/F.12/F.12__007_the-binding-as-eight-practical-rules.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "F.12 — Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
  - "F.12:6 — The binding, as eight practical rules"
line_start: 138210
line_end: 138301
dependencies:
  - "A.10"
  - "A.15.1"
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
Identify the terms in force for the recipient on that occasion. Match the cases they cover to the actions and outcomes you can establish. Investigate unmatched cases. An incomplete work log and an unanswered request can leave the same gap. Was one service due for each recipient, or did the results have to work together? A signed receipt can settle a promise to deliver an existing report. A separately promised new review requires grounds that it took place. If the order leaves the method of judgement to the evaluator, select evidence that distinguishes the outcomes permitted by the terms. Keep the exact promise content, `PromiseContentUse`, delivery and fulfilment distinct under A.2.3. An abstract service label or lexical cell is not enough, and the later evaluation does not make those delivery-side relations obtain.

**R2 — Establish what the evidence concerns.**
Ask whether the evidence directly concerns the promised outcome in its window. A receipt naming the recipient and the promised edition may establish delivery. For a measured characteristic, check whether the observation and measurement model directly concern that characteristic. If they do, use C.16 for measurement and A.10 for evidence use. Commands, approvals and MethodDescriptions can establish a separately promised command, approval or document when the evidence supports it. A claim about a subsequent outcome needs grounds for that outcome.

**R3 — Recover an indicator relation when one is needed.**
If a distinct observed indicator stands in for the promised characteristic or outcome, name both participants and cite the pattern that defines or tests that exact relation. Use C.16.P to recover the construction and distortion risk. If no current rule supplies the relation, return A.6.RCD `missing-governor` for that inference. Look for direct evidence or an independent bound that settles the original question.

Use E.13 only when the indicator is optimized or used as a target, incentive, gate, release argument, reputation signal, repair target, or decision driver.

**R4 — Perform the evaluation.**
Select the delivery facts, affected-state references and measured values that the acceptance rule uses. Apply its comparison or aggregation with the specified population, exclusions, uncertainty treatment and result scale. For example, an incident rule can compare the time from notification to restoration with the promised limit.

**When a record is missing, read the terms before estimating what happened.** Apply any agreed rule for missing data to the calculation it governs. If the provider promised to supply the record or to perform a particular procedure, check that undertaking separately. For a question about the actual outcome, start with what the available evidence establishes.

**Work back from the point at which the verdict would change.** For a promise covering every case, one confirmed failure can settle the question. For a minimum share of equally weighted cases, establish how many cases count and how many more successes would reach the threshold. Could the unclassified cases supply that many? How many successes can other evidence already guarantee? For weighted shares, compare the corresponding weights. If the number of eligible cases itself is uncertain, use §6.2.

Check that the facts you rely on can hold together. Resolve conflicts or use independent grounds that settle the question. If the entire range you can establish gives the same verdict under the rule, report it. If the range spans different verdicts, check which of them can really occur. A tighter bound may settle the question. If several verdicts still fit the evidence, report what you know and what you would still have to establish.

When the claim or receiving use consumes a dated evaluation occurrence, establish the A.13 evaluator at the scale claimed and the Work that enacted the evaluation Method under A.15.1 and A.2.3:4.3. The committee's joint evaluation can answer for the committee. If the terms call for two separate expert judgements, establish both on those terms. Add F.6 only for precise assignment-bound attribution.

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
Use A.2.3 for promise use, delivery, and fulfilment; C.16 for observation and measurement; the defining or testing pattern for any indicator relation; A.10 for the descriptive evidence-provenance path and bounded reliance on independently established direct relations; B.3 only for an actual named assurance claim; and F.9 only when distinct local meanings themselves require a semantic relation.

One generic Bridge cannot establish clause–Work fit, measurement, indicator validity, evidence, evaluation, status, or fulfilment. A passing reliance disposition requires the evidence demanded by the acceptance claim and its direct rule; a descriptive path alone is insufficient.

**R7 — Keep the window and population explicit.**
Count eligible cases from the event the promise names. Compare that population with the one the records cover. Resolve omissions, exclusions and duplicates before relying on a count, or bound their effect. A monthly verdict, a batch verdict and an incident verdict answer different questions. Keep earlier verdicts with the promise, monitor and window used at the time.

**R8 — Preserve result, status, and assertion boundaries.**
Keep the result on its declared acceptance scale. When the evidence leaves more than one fulfilment outcome open, state the unresolved decision and its grounds. Assert a ClauseStatus such as `Satisfied`, `Violated` or `Pending`, or an EvidenceStatus such as `Inconclusive`, only under its applicable F.10 rule. Create a verdict episteme when another use needs that durable assertion.

#### F.12:6.1 - What can we still establish after changing which cases get through?

**Find the earliest event the promise covers.** Trace one eligible case from there, then check what other routes eligible cases can take. Where could the case disappear before the provider recorded it? Find out who could observe that event before the loss and which cases their observations could miss. A record made before the admission check can show that a request was sent. You may still need evidence that it arrived, that the recipient got a reply, or that a promised way of making requests remained available. Choose from the terms in force (§4).

**Example of identical reports after two different changes.** A maintenance team promises a response within an hour of each alarm at a plant. The team’s register shows eight alarms, all answered in time. Did the plant raise only those eight alarms? A repair could have eliminated a fault. A new relay could instead have suppressed two further alarms before the team saw them. Establish whether the plant’s own alarm history covers every alarm upstream of the relay. Match the alarms to responses, including any made through another channel. If ten alarms occurred and only eight received timely responses, the team missed two. Now vary the promise. If only alarms received at the desk qualify and the hour starts on receipt, establish which alarms arrived and when. Check any separate promise to relay alarms.

**Back to the change you propose.** Keep three questions apart.

* Did the provider meet the promise in each period? Apply that period’s terms to its cases, including those absent from the register. Use R4 when the record leaves the result uncertain.
* How would a different rule score the **same past outcomes**? Keep the cases and their outcomes fixed. Apply each proposed eligibility rule to the full population it needs. If you will lose the detail, decide first which groups to count. For each population subject to a minimum share of successes, multiply that share by its size and round up for equally weighted cases. Combine contributions from disjoint groups before applying a joint threshold. C.29.1 §4.4.1 shows how to preserve that decision for binary outcomes. If cases carry different weights, retain what you need to compare the weight of successes with the required weight (R4). Apply the agreed rule for an empty group. If the deadline itself changes, a count of replies that met the old deadline may be insufficient. Check whether the response times will still be available.
* What would happen **if we changed how we work**? An earlier warning could change the responses. A repair could prevent the events themselves. Choose an outcome that makes the comparison meaningful to the recipient and establish what supports that comparison under C.28. Recounting the old responses cannot supply those new outcomes.

**Who did the work?** Start with the event or period the promise covers. Trace who did what and what reached the recipient. Follow subsequent use when it matters. For example, in the alarm case the relay might have sent an automatic acknowledgement and an engineer might have diagnosed the fault later. Which action did the terms require? Check who performed it under A.2.3 §4.3. If the promise calls for a qualified responder, establish when the qualification had to hold and what happened at any handover (A.2.5 §4.5).

**When you need to know who improved the rule**, start with a case it could miss. Who identified the omission? Compare a report of it with the evidence and hints available to its author beforehand. A reviewer asked to verify a known omission can confirm it without having discovered it. Who chose the change? Follow the proposal into the version installed and the decisions in which it was used. Who tested the revision? Look for the comparison that showed what happened both to the missed case and to cases the old rule handled correctly. An admission log alone can leave all three contributions open.

#### F.12:6.2 - Which unresolved cases could change the verdict?

The terms may be clear while some facts that determine eligibility are still missing. A.2.6 §7.1 asks whether the conditions of a claim apply. The acceptance rule tells you which occurrences count under those conditions. For example, under identical conditions a customer may be owed a reply to each of several requests.

**Keep cases together when the same fact decides them.** Apply any agreed treatment of missing data first (R4). Find the outstanding fact and follow what each possible answer would change. Recalculate both the number of eligible cases and the number of successes among them. If two facts depend on one another, use only combinations that can hold together. When the terms themselves are in dispute, show what follows under each reading and identify who can settle which one governs.

**How many cases missed the target?** When every case either succeeds or fails, subtract the number of successes from the number of eligible cases in each account consistent with the evidence. Report the possible counts of failures or their bounds. Combining the largest population from one account with the fewest successes from another can overstate what was possible. If any number of failures could have gone unrecorded, a register of completed work alone puts no upper limit on misses.

**For a minimum share, count what each case contributes towards the target.** Suppose the list of possible cases is complete, each eligible case has equal weight and the required minimum share of successes is `p/q`, with `0 ≤ p ≤ q` and `q > 0`. For `s` successes among `n > 0` eligible cases, the target is met exactly when `q × s − p × n ≥ 0`. So each eligible success contributes `q − p`, each eligible failure contributes `−p` and an excluded case contributes zero. Check a possible empty population separately under the terms. For fixed nonnegative weights, multiply each contribution by its weight. Use the comparison only for positive total eligible weight.

**Which fact should you check if you have time for one enquiry?** Suppose the cases that certainly count have positive total weight. The remaining cases fall into disjoint groups. Each group counts in full or stays out, and any combination of those choices is possible. You know how each case would score if included. You can establish whether any one group counts. The answer tells you only about that group.

1. Add the contributions of the cases that certainly count. For each unsettled group, add up what it would contribute if included.
2. For the lowest possible total, include all groups with negative contributions and omit the positive ones. For the highest, do the reverse. Both choices are possible under the assumptions. If the lowest is at least zero, the target was met. If the highest is below zero, it was missed.
3. If both verdicts remain possible, choose a group whose contribution has the largest absolute value. Call that value `w`. The more favourable answer includes a positive contribution or excludes a negative one. It raises the lowest total by `w`. The other answer lowers the highest by `w`. In each case the other groups can still vary as before. Will the raised minimum reach zero and the lowered maximum fall below zero? If so, either answer settles the verdict. If either test fails, every smaller change fails that test too. No single question about one group's eligibility can then guarantee a verdict, though a particular answer can still help.

**Example of choosing which fact to recover.** A repair service promises a timely reply to at least two thirds of eligible requests. The service replied to three requests known to be eligible, two on time and one late. Three more requests qualify together under a possible contract extension. The service replied to two of them on time and one late. A separate order would add one request that received a late reply. Either, both or neither may qualify. Before reporting you have time to check just one approval, for the extension or for the separate order. Each group counts exactly when the corresponding approval was in force.

At two thirds, each timely reply adds one and each late reply subtracts two. The three known cases total zero. So do the three covered by the extension if it applies. The one late reply on the separate order would subtract two. The totals range from −2 to 0. Only the order can change which side of the threshold you reach. Retrieve the decision on that order. Inclusion means the service missed the target. Exclusion means it met the target exactly. The number of late replies to eligible requests still ranges from one to three before that check. If the order counts, the answer is two or three. If it does not, the answer is one or two. In each case the remaining difference turns on the extension.

Now suppose that any subset of the four disputed requests could qualify and that you could check just one of them. Counting only the late one of the three under the extension can turn a pass into a failure. Counting only the two timely ones can offset the late reply on the separate order. The range is now −4 to 2. No one request shifts an endpoint by more than two. Even the most favourable answer leaves a possible failure, so a single eligibility check cannot guarantee a verdict.

**What will the next evaluator need?** To find a later target the record could fail to settle, look for two possible accounts that agree on everything the record retains but give different shares. Any minimum above the smaller share and at most the larger one gives different verdicts. For example, return to the original groups and suppose the separate order counts. With or without the extension, the two-thirds calculation gives −2. The shares are 4 out of 7 with the extension and 2 out of 4 without it. A 55% target separates them. Even the order decision and the original total together leave that verdict open. For your own record, keeping the success count and the eligible count together allows any minimum share to be tested on the same cases with the same success criterion. For a weighted share with unchanged weights, keep the total eligible weight and the weight of successes together. If eligibility itself may change, apply §6.1 to decide which groups you will need to count separately and which eligibility facts will still have to be established.

**For your own evaluation**, look for the fact that links the cases before treating them as independent choices. When groups depend on each other, one answer can settle several contributions at once. Recompute the attainable range under each answer, observing the joint conditions. The largest individual contribution can then point you to the wrong question. If the evidence permits no consistent account, resolve the conflict before relying on the calculation. For a duty to reply in an individual case, establish separately who was bound and on what grounds (A.2.8).

**Further reading.** Feng, Huber, Glavic and Kennedy, [*Efficient Uncertainty Tracking for Complex Queries with Attribute-level Bounds*, §3.2](https://arxiv.org/pdf/2102.11796#page=4), explain how alternative completions of incomplete data affect query results. The calculation here uses the stated eligibility conditions to identify attainable totals.

