---
chunk_kind: "child"
pattern_id: "B.5.2"
pattern_title: "Generate and Compare Candidate Explanations (Abductive Loop)"
section_id: "B.5.2:15"
section_title: "Worked Examples"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.2/B.5.2__016_worked-examples.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "B.5.2 — Generate and Compare Candidate Explanations (Abductive Loop)"
  - "B.5.2:15 — Worked Examples"
line_start: 53351
line_end: 53402
dependencies:
  - "A.10"
  - "A.16"
  - "A.22.CGUS"
  - "A.6.P"
  - "B.3.3"
  - "B.4.1"
  - "B.5"
  - "B.5.2.0"
  - "C.28.CM"
keywords:
---

### B.5.2:15 - Worked Examples

#### B.5.2:15.1 - Service degradation diagnosis

A service team notices recurring latency spikes during one operating window. The prompt species is `AnomalyStatement`: *why does latency spike in the evening batch window despite unchanged nominal load?*

Follow one slow request from arrival to completion. A stable count of arrivals can coexist with a growing downstream queue. A separate evening job could reduce the rate at which requests are served. A scheduled backup on the same storage path could also make a request wait. With other traffic held fixed, a cache invalidation regression could generate extra reads per arrival. Each mechanism can lengthen the wait, and several can act in the same window. A trace showing where this request waited may settle its own delay. To explain the recurring spike, establish how the observed requests contribute to the latency statistic and why the proposed relation holds over the relevant windows.

The evening timing keeps the backup conjecture live. The queue alone cannot rank the accounts. Isolating backup traffic could help if the team can keep the other relevant conditions comparable. Weigh the expected gain against cost and delay before ordering the test. If the test window closes, keep the warranted conjectures and defer any unsupported preference.

**Suppose we can still vary the number of reads per request.** In a controlled replay, two accounts of extra elapsed time remain. One adds a fixed wait per request. The other adds a known positive delay `q` per read. Each allows an arbitrary timing offset fixed across replays. Assume the errors of §4.4. Which two requests should we try?

Choose two counts attainable together in one series. With a difference of `k` reads, the predicted increases are zero and `qk`. A guarantee requires `qk > 4e`. Maximize the feasible separation if needed. Does the observed change fit either prediction within `2e`? With that margin and assuming one account holds, an increase above `qk/2` selects the second. Applying this to the original spikes still requires comparable conditions.

**What should a successor ask the supplier for?** Who chose the counts, who ran the pair and who used the comparison? If the timing offset can reset arbitrarily between runs, even both readings leave the added delay open. With one offset keep the signed change `d` and the conditions. A new rival predicting change `p` fits exactly when `|p − d| ≤ 2e`. For example, with `e > 0`, changes of `qk` and `qk + 2e` both favour the second account over the first. Only the latter admits `p = qk + 4e`.

**How short a report will do if we choose the rival later?** Suppose the report is our only clue to `d`. Sort the agreed `m ≥ 1` distinct predictions. Those that fit form one block in `[d − 2e, d + 2e]`. Each possible block needs its own mark ([C.29.1 §4.4](https://fpf.tools/C.29.1:4.4)).

**How can we read the mark without a table of blocks?** Both sides know the sorted list and `e`. For the window `[x − 2e, x + 2e]`, count the predictions strictly below its left end and those at or below its right end. Call their sum `r(x)`. Send zero for an empty block, otherwise `r(d)`. For a nonempty block the first count is at most `m − 1` and the second at least one. Including zero, `2m` marks suffice.

As the window moves right, neither count falls. When a prediction enters or leaves, at least one count increases. A listed prediction `p` enters at `p − 2e` and stays through `p + 2e`. It therefore fits exactly when `r(p − 2e) ≤ mark ≤ r(p + 2e)`. Find each count by binary search. Compare the cost of maintaining this common list with sending `d`.

Allow **any real prediction** and every difference matters. For `d₁ < d₂`, prediction `d₁ − 2e` fits only the first. No finite codebook covers a continuous range exactly.

**What if the supplier kept only a range?** Suppose every `d` in `[a,b]` and no other is possible. The prediction fits throughout if `b − 2e ≤ p ≤ a + 2e`. It fits nowhere if `p < a − 2e` or `p > b + 2e`. Otherwise the lost reading matters. For a finite set of possible differences, check the nearest to `p`. At least one fits if and only if that distance is at most `2e`. For rounded readings first check the error model.

**How could we have found a different explanation?** Keep even the exact times at both settings. Which part of the delay could move? Suppose the runs share a prefix of reads and we can add individual delays. Under the second account each extra read adds q. For k ≥ 2, move q from the first extra read to the last, if the mechanism allows this. This changes neither endpoint. For the first extra read this rival predicts zero instead of q. This way we can construct a rival before anyone names a particular fault (B.5.QD §5.3).

Would timing just one more setting help? Suppose stopping after the first extra read preserves the delay up to that point. Compare with the original low setting under the same offset. If `q > 4e` and one account holds, an increase above q/2 identifies uniform delay. For `q ≤ 4e`, the two ranges of possible increases overlap. The earlier guarantee `qk > 4e` can hold while this one fails. If intermediate settings are inaccessible, retaining the old readings more precisely cannot supply that experiment.

**Return to the service decision.** C.11 can support diverting this traffic to a spare instance if an independent qualification covers the interval, capacity, permission and remaining causal possibilities. Conjecture alone cannot justify diversion. A successful diversion still leaves the causal question to C.28.

#### B.5.2:15.2 - Opportunity-driven materials inquiry

A research group sees an opportunity rather than a failure: a new fabrication method appears to create a micro-structure with useful thermal behavior. The prompt species is `OpportunityCuePrompt` rather than anomaly.

Candidate hypotheses include:

- the effect is caused by surface geometry,
- it is caused by composition gradients,
- or it is an effect of one measurement regime.

In the trial, smooth and ribbed specimens from each of two batches ran at the same heating power and airflow. In both batches the ribbed specimens ran cooler, on the contact sensor as well as the infrared camera. A larger exposed area could account for that ordering across batches and instruments. A difference between batch averages or a camera-only artefact cannot account for it alone. A composition gradient produced by ribbing is still a rival. The group can compare specimens with the same surface geometry and different measured gradients if distinguishing these explanations serves the next research decision.

#### B.5.2:15.3 - Probe-driven theory repair

A maintenance group models the time needed to process a stream of short and long test jobs. The reported mean rose from 5 to 8 minutes between two periods. In a probe that holds job class fixed, matched trials show that the short jobs still take 2 minutes and the long jobs 10. How could the production mean rise while neither class slowed in the trials? This `ProbeCuePrompt` leads the team to reconsider treating the mean as a property of the equipment.

The reports could cover different shifts, the matched trials could miss a delay in production, or the submitted mix could have changed. Both reports cover the same daily operating hours. Booking notes say long jobs became more frequent. Try that explanation: three long jobs in eight would give a mean of 5 minutes, and six in eight would give 8 while the class times stayed fixed.

The bookings make the changed mix a live conjecture. Weight each class’s earlier production mean by its later share and sum. Compare that prediction with the later overall mean. This calculation needs an earlier mean for each class with positive later share. Compare the two production means within each class as well. Opposite shifts can cancel. A changed mix and a delay can occur together.

