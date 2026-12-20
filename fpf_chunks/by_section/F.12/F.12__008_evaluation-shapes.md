---
chunk_kind: "child"
pattern_id: "F.12"
pattern_title: "Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
section_id: "F.12:7"
section_title: "Evaluation shapes"
source_path: "FPF-Spec.md"
output_path: "by_section/F.12/F.12__008_evaluation-shapes.md"
commit_sha: "166b04736f760725f4d95c82e80434f0702da4b2"
heading_path:
  - "F.12 — Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
  - "F.12:7 — Evaluation shapes"
line_start: 136627
line_end: 136648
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

### F.12:7 - Evaluation shapes

Choose the calculation by asking how a failure in one case affects the answer. A promise about each occurrence can fail on a single case. For a share, use the threshold and the eligible total to find how much failure, if any, the rule permits. With nine eligible deliveries, for instance, a promise to make at least 90% on time calls for all nine. Eight would give only 88.9% after rounding. For a percentile, use the agreed order and rank convention. A promise about a continuous interval calls for evidence that covers what could happen between readings. The examples include evaluation Work where its history matters.

#### F.12:7.1 - Availability share

Promise: availability is at least 99.9% for a calendar month. Identify the covered hours, including any during which service was absent. Identify any service-delivery Work that took place. Evidence: observations and measurement results for the promised availability characteristic. A System performs evaluation Work; its A.6.1 application binds the in-scope values and returns the declared result.

If the observation model already concerns the promised characteristic, there is no proxy relation. If synthetic probes measure a different characteristic, identify the rule relating it to user experience. State which regions or degradations the probes leave uncovered and how that limits use of their evidence. Without a defining or testing rule return `missing-governor`. If the rule exists, apply it and limit the verdict to what the probe evidence supports.

#### F.12:7.2 - Latency percentile

Promise: p95 response latency is at most 120 ms for a stated request population and window. Evidence: response-time observations for that population. Evaluation Work applies the declared sampling, exclusion, and percentile rule and binds its result on the declared acceptance scale. Sampling bias or missing paths can leave the percentile threshold open. Apply any F.10 status rule or declared local result scale separately.

#### F.12:7.3 - Safety or quality band

Promise: temperature remains within `[L,U]` during the batch phase. Evidence: calibrated temperature observations for the relevant EntityOfConcern and interval. Evaluation Work applies the stated sampling, uncertainty, and band rule; the exact application binds the values and returns a result on the declared scale. A ClauseStatus follows only through its own rule.

#### F.12:7.4 - Incident duration

Promise: restoration occurs within 60 minutes for each in-scope incident. Find all incidents from the agreed starting event. Match each to the handling Work, if any. Evidence: observations of the defined start and restoration events. Evaluation Work applies the elapsed-time rule to those bindings and returns its declared result. A BPMN design may be a MethodDescription under A.3.2, but it is not either Work occurrence or evidence of the result.

