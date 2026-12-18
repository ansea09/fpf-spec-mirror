---
chunk_kind: "child"
pattern_id: "F.12"
pattern_title: "Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
section_id: "F.12:9"
section_title: "Micro-examples"
source_path: "FPF-Spec.md"
output_path: "by_section/F.12/F.12__010_micro-examples.md"
commit_sha: "67309ac30d90ed0d9e525a61580df609ea57032f"
heading_path:
  - "F.12 — Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
  - "F.12:9 — Micro-examples"
line_start: 136275
line_end: 136294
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

### F.12:9 - Micro-examples

#### F.12:9.1 - SaaS uptime

* **Promise content:** availability ≥ 99.9% for the named service scope in June.
* **Coverage:** Account for the agreed service hours in June, including intervals with no requests. Identify the delivery Work during those hours under A.2.3.
* **Evidence:** synthetic-probe observations, with regions and outage-detection coverage stated. If their measurement model directly concerns the promised availability characteristic, no proxy is added; otherwise the distinct probe-to-user indicator relation needs a defining or testing pattern.
* **Evaluation:** the evaluating System applies the rule to the June window. Verified good time gives a lower bound. Include any unclassified time that could still be good when finding the upper bound. Check whether either bound already settles the threshold, using the indicator relation and regional coverage above.
* **Status or summary:** report whether the threshold was met, missed or remains open. Where a formal status is needed, apply the rule for that status and retain its basis.

#### F.12:9.2 - Furnace temperature band

For a batch soak the promise covers the product throughout the soak phase, within `[720,740] °C`. The operator has readings from a thermocouple at one point. Which parts of the product and which times can those readings cover? Use the measurement model for that point. To use it as an indicator elsewhere, establish the relation between that point and the rest of the product.

Suppose that throughout the soak the monitored point is known to stay between 724 and 736 °C, including uncertainty and the changes possible between readings. If the temperature anywhere in the product differs from that point by at most 3 °C, the whole product stays between 721 and 739 °C. This establishes compliance for the batch. A bound of 6 °C would leave the verdict open on these grounds. An established excursion anywhere in the covered product would settle it against compliance. Use F.10 for a separate clause or evidence status.

#### F.12:9.3 - Incident restoration duration

For a promise to restore service within 60 minutes of each notification, a notification starts an eligible case. The provider's two closed tickets show restoration after 20 and 35 minutes. The recipient's notification log identifies a third incident. For that case the service record shows continuous loss of access for 70 minutes after notification. That one incident defeats the promise. Suppose instead that the record ends at minute 40 while access is still down. The evaluator needs to know whether service returned by minute 60. A separate observation of restoration at minute 55 would settle that case. If the provider also promised the recipient a continuous record through restoration, check delivery of the record separately. The evaluation Work compares elapsed time from the agreed event with the limit for each incident. The playbook describes the procedure (A.3.2).

