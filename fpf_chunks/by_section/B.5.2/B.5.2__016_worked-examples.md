---
chunk_kind: "child"
pattern_id: "B.5.2"
pattern_title: "Generate and Compare Candidate Explanations (Abductive Loop)"
section_id: "B.5.2:15"
section_title: "Worked Examples"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.2/B.5.2__016_worked-examples.md"
commit_sha: "0ddb71c2e35f03633dfeccb6be32635bbc7c81ad"
heading_path:
  - "B.5.2 — Generate and Compare Candidate Explanations (Abductive Loop)"
  - "B.5.2:15 — Worked Examples"
line_start: 52308
line_end: 52341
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

The evening timing and a plausible mechanism keep the backup-interaction conjecture in consideration. The longer queue can fit each proposed mechanism. To prefer one explanation, identify what that mechanism or combination predicts beyond the shared delay and compare those consequences with available observations or constraints. Keep explanations that the available grounds leave tied. A prospective test can still be worth doing. Isolating backup traffic and comparing latency against prior windows is a possible discriminator. When that probe is obtainable and its expected contribution justifies its cost and delay, it can be selected as separate work. The conjecture records no observation from that unperformed probe.

Now keep the same observations and rival set but make the probe window unavailable. The qualified conjecture and its uncertainty remain; if the available comparison cannot select a winner, defer that selection. No new test, waiver or study proposal is needed to finish the present abductive result.

In both variants, suppose an existing operational qualification independently supports a bounded diversion to a spare instance for this traffic and interval, with sufficient capacity and permission, across the causal possibilities still open for this decision. C.11 can support that service response on the available basis. Diverting traffic does not identify the cause; a causal claim about the mechanism needs the appropriate C.28 support. If that operational basis is absent, do not infer a justified diversion from conjecture plausibility.

#### B.5.2:15.2 - Opportunity-driven materials inquiry

A research group sees an opportunity rather than a failure: a new fabrication method appears to create a micro-structure with useful thermal behavior. The prompt species is `OpportunityCuePrompt` rather than anomaly.

Candidate hypotheses include:

- the effect is caused by surface geometry,
- it is caused by composition gradients,
- or it is an effect of one measurement regime.

In the trial, smooth and ribbed specimens from each of two batches ran at the same heating power and airflow. In both batches the ribbed specimens ran cooler, on the contact sensor as well as the infrared camera. A larger exposed area could account for that ordering across batches and instruments. A difference between batch averages or a camera-only artefact cannot account for it alone. A composition gradient produced by ribbing is still a rival. The group can compare specimens with the same surface geometry and different measured gradients if distinguishing these explanations serves the next research decision.

#### B.5.2:15.3 - Probe-driven theory repair

A maintenance group models the time needed to process a stream of short and long test jobs. The reported mean rose from 5 to 8 minutes between two periods. In matched trials the short jobs still take 2 minutes and the long jobs 10. Which assumption in a model that treats the mean as a property of the equipment should the group reconsider? This is its `ProbeCuePrompt`.

The reports could cover different shifts, the matched trials could miss a delay in production, or the submitted mix could have changed. Both reports cover the same daily operating hours. Booking notes say long jobs became more frequent. Try that explanation: three long jobs in eight would give a mean of 5 minutes, and six in eight would give 8 while the class times stayed fixed.

The mix can reconcile the two observations and the booking notes support the direction of change. Retain it as the working conjecture. Counts by class and start-to-finish times from the two reporting periods would distinguish that account from a production delay missed by the trials.

