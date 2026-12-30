---
chunk_kind: "child"
pattern_id: "F.12"
pattern_title: "Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
section_id: "F.12:9"
section_title: "Micro-examples"
source_path: "FPF-Spec.md"
output_path: "by_section/F.12/F.12__010_micro-examples.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "F.12 — Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
  - "F.12:9 — Micro-examples"
line_start: 149826
line_end: 149871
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

### F.12:9 - Micro-examples

#### F.12:9.1 - SaaS uptime

* **Promise content:** availability ≥ 99.9% for the named service scope in June.
* **Coverage:** Account for the agreed service hours in June, including intervals with no requests. Identify the delivery Work during those hours under A.2.3.
* **Evidence:** synthetic-probe observations, with regions and outage-detection coverage stated. If their measurement model directly concerns the promised availability characteristic, no proxy is added; otherwise the distinct probe-to-user indicator relation needs a defining or testing pattern.
* **Evaluation:** the evaluating System applies the rule to the June window. Check both bounds in [§7.1](https://fpf.tools/F.12:7.1), using the established coverage and any required indicator relation. For 30 full days (43,200 minutes), the allowance for unavailability is 43.2 minutes. Suppose 42 minutes are known bad, two are unclassified and the rest are known good. Could more than 1.2 of the two minutes be bad? If so, failure is possible. Could at least 0.8 be good? If so, success is possible. For an exact A.6.1 application bind the in-scope durations to the declared result.
* **Status or summary:** report whether the threshold was met, missed or remains open. Where a formal status is needed, apply the rule for that status and retain its basis.

#### F.12:9.2 - Furnace temperature band

For a batch soak the promise covers the product throughout the soak phase, within `[720,740] °C`. The operator has readings from a thermocouple at one point. Which parts of the product and which times can those readings cover? Use the measurement model for that point. To use it as an indicator elsewhere, establish the relation between that point and the rest of the product.

**What can happen between readings?** At the start and end of a ten-minute soak the instrument reads 730 °C, with absolute error at most 1 °C. Suppose the temperature at that point can change by at most 2 °C per minute over every part of the soak. A constant 730 °C fits. So does a rise from 731 to 741 °C in five minutes followed by a return to 731. The endpoint readings leave compliance open ([§7.3](https://fpf.tools/F.12:7.3)).

Now recover a reading of 730 °C at minute five with the same error bound. Every instant is within 2.5 minutes of a reading. Allowing 1 °C for measurement and up to 5 °C for change puts the point between 724 and 736 °C throughout. If the temperature anywhere in the product differs from that point by at most 3 °C, the whole product stays between 721 and 739 °C. This establishes compliance for the batch. A bound of 6 °C would leave the verdict open. A uniform 730 °C fits. The point could also rise from 731 to 736 °C in the first 2.5 minutes, return to 731 at minute five and stay there. Another location 6 °C warmer throughout would then reach 742 °C. An established excursion anywhere in the covered product would settle it against compliance. Use F.10 for a separate clause or evidence status.

#### F.12:9.3 - Incident restoration duration

For a promise to restore service within 60 minutes of each notification, a notification starts an eligible case. The provider's two closed tickets show restoration after 20 and 35 minutes. The recipient's notification log identifies a third incident. For that case the service record shows continuous loss of access for 70 minutes after notification. That one incident defeats the promise. Suppose instead that the record ends at minute 40 while access is still down. The evaluator needs to know whether service returned by minute 60. A separate observation of restoration at minute 55 would settle that case. If the provider also promised the recipient a continuous record through restoration, check delivery of the record separately. The evaluation Work compares elapsed time from the agreed event with the limit for each incident. The BPMN playbook describes the procedure (A.3.2). See [§7.4](https://fpf.tools/F.12:7.4).

#### F.12:9.4 - A choice that went unused

A customer could choose collection or delivery until noon or until placing a binding order, whichever came first. At ten the supplier gave up the only delivery slot and had no other way to deliver in time. At eleven the customer placed a binding order for collection and collected the goods. The supplier completed the order. From ten until eleven the customer had lost an option the supplier had promised to keep open. Had the customer committed to collection at nine, releasing the slot at ten would have been consistent with the promise. See [§4](https://fpf.tools/F.12:4).

A signed receipt can establish delivery of the promised report. Did the customer also order a fresh review? If two separate expert judgements were due, a single committee decision still leaves us to establish what each expert did. A committee decision can suffice when that was the judgement ordered (§6, R1 and R4).

#### F.12:9.5 - All eight alarms in the log got a reply

A maintenance team promises a response within an hour of each alarm raised at a plant. The team’s register shows eight alarms, all answered in time. Did the plant raise only those eight alarms? A repair could have eliminated a fault. A new relay could instead have suppressed two further alarms before the team saw them. Establish whether the plant’s own alarm history covers every alarm upstream of the relay. Match the alarms to responses, including any made through another channel. If ten alarms occurred and only eight received timely responses, the team missed two. Now vary the promise. If only alarms received at the desk qualify and the hour starts on receipt, establish which alarms arrived and when. Check any separate promise to relay alarms.

**What would we lose by switching relays?** Test the old and new recording rules on the same ten alarms without changing the responses. Each rule records eight distinct alarms. From those counts alone, between six and eight appear in both logs ([§6.1](https://fpf.tools/F.12:6.1)). With six in common, two previously visible alarms disappear and two others become visible. Every alarm appears somewhere. With eight in common, the same two are invisible to both. Compare the alarm identities before withdrawing the old relay. Under the original promise the hour starts when the plant raises the alarm, even if the new relay reports it again.

What if the relay acknowledged an alarm immediately and an engineer diagnosed the fault later? Which action was due within the hour? Check who performed it and when. If an earlier warning might have changed the engineer’s response, rescoring the old responses cannot establish what the engineer would have done.

#### F.12:9.6 - Which approval could change the verdict?

A repair service promises a timely reply to at least two thirds of eligible requests. The service replied to three requests known to be eligible, two on time and one late. Three more requests qualify together under a possible contract extension. The service replied to two of them on time and one late. A separate order would add one request that received a late reply. Either, both or neither may qualify. Before reporting you have time to check just one approval, for the extension or for the separate order. Each group counts exactly when the corresponding approval was in force.

At two thirds, each timely reply adds one and each late reply subtracts two. The three known cases total zero. So do the three covered by the extension if it applies. The one late reply on the separate order would subtract two. The totals range from −2 to 0. Only the order can change which side of the threshold you reach. Retrieve the decision on that order. Inclusion means the service missed the target. Exclusion means it met the target exactly. The number of late replies to eligible requests still ranges from one to three before that check. If the order counts, the answer is two or three. If it does not, the answer is one or two. In each case the remaining difference turns on the extension.

Now suppose that any subset of the four disputed requests could qualify and that you could check just one of them. Counting only the late one of the three under the extension can turn a pass into a failure. Counting only the two timely ones can offset the late reply on the separate order. The range is now −4 to 2. No one request shifts an endpoint by more than two. Even the most favourable answer leaves a possible failure, so a single eligibility check cannot guarantee a verdict.

Return to the original groups and suppose the separate order counts. With or without the extension, the two-thirds calculation gives −2. The shares are 4 out of 7 with the extension and 2 out of 4 without it. A 55% target separates them. Even the order decision and the score of −2 at the original threshold together leave that verdict open ([§6.2](https://fpf.tools/F.12:6.2)). At a target of 90% for nine eligible requests, all nine would have to succeed (§7).

