---
chunk_kind: "child"
pattern_id: "F.10"
pattern_title: "Apply and Interpret Evidence, Standard and Clause Statuses"
section_id: "F.10:5"
section_title: "Archetypal grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/F.10/F.10__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.10 — Apply and Interpret Evidence, Standard and Clause Statuses"
  - "F.10:5 — Archetypal grounding"
line_start: 152737
line_end: 152772
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.2.4"
  - "A.6.1"
  - "B.3"
  - "B.3.4"
  - "C.2.1"
  - "C.28"
  - "C.29"
  - "E.17"
  - "E.24.PUB"
  - "F.17"
  - "F.18"
  - "F.9"
  - "G.11"
  - "G.6"
keywords:
  - "ClauseStatus"
  - "EvidenceStatus"
  - "StandardStatus"
  - "direct result"
  - "governed target"
  - "interpretation rule"
  - "scope"
  - "status families"
  - "status value"
  - "window"
---

### F.10:5 - Archetypal grounding

#### F.10:5.1 - Service acceptance from runtime evidence

**Which conclusion does the availability figure support?** The service operator reports 99.95% availability in July. The measured result (C.16) is the share of the agreed service hours during which users could connect. The report states that claim (C.2.1). Under the monitoring scheme, the calibrated observations and the coverage of those hours warrant `EvidenceStatus=Measured` for the claim (A.2.4).

**Compare two uses of the same threshold.** A customer shortlists services when the reported value of this measure for those July hours reaches 99.9%. The reported 99.95% qualifies the service for the shortlist. The customer had also asked the operator for 99.9% availability. What did the operator undertake to provide? Look for the terms the parties accepted. If they agreed on the same test on that reported value, the comparison establishes fulfilment of the availability clause as well. Until you know what was agreed, report the selection result and leave fulfilment open.

For the agreed clause, report `ClauseStatus=Satisfied` for July if the status rule assigns that value to a passing result. To explain how the evaluator obtained it, identify the evaluation Work, the rule applied and the values used.

**Which observations would settle a different question?** Suppose 99.9% was the operator’s forecast and the customer asked for uninterrupted access during a particular event. Find out what the parties agreed about that event. To check continuity, match the event times to the interruptions. The same monthly figure is possible whether the interruption fell inside or outside the event.

If the comparison relies on a semantic correspondence between the monitoring and service-management senses, test the F.9 Bridge and the bounded use. If the evaluation draws on the `Measured` status itself, use `StatusInterpretationRelation` to check whether the rule admits that status for the clause question. The measurement, evidence status, bridge, interpretation, evaluation work/result, clause status, dashboard display, gate, assurance, and release decision remain distinct.

Now set aside the reported service figure. Suppose we have only the channel records. Under a different July clause, the service is available exactly when at least one of two channels is available and the promise allows no interruption. Each channel was down for one hour. If the outages overlapped even for part of the hour, the promise was missed. If they were disjoint it was met. Recover the overlap, or a direct service observation that settles it. A question about the recorded downtime of one channel can use that channel’s result directly.

#### F.10:5.2 - Approved method description

One exact safety-controller MethodDescription has `StandardStatus=Approved` under the named standard/profile edition, source relation, scheme, scope, window and selection use. If the effective policy permits use of approved editions, check that this one qualifies. If the policy also calls for a named approver’s signature, check the signature. For a verdict on response time, obtain evidence about the controller’s behaviour. Status presupposes the identified MethodDescription.

For a controller run independently admitted as `U.Work` under A.15.1, keep that occurrence separate from its response-time measurement result. That result and its evidence-use relation can enter direct clause evaluation. A separate clause status may follow from the evaluation; it does not inherit `Approved` by label or family edge.

Suppose two experts independently interpret the same temperature record from the run. They provide two judgements about one observation. Repeating the test in two modes of one instrument may satisfy a request to vary conditions. If the question is whether both readings could share a calibration error, trace their dependence on the same calibration (§4.5).

#### F.10:5.3 - Model card and a fairness clause

A model card reports high cross-validation AUC. Recover the exact predictive-performance result and claim episteme first; distinguish that claim from the card's publication or display. F.10 may assert an `EvidenceStatus` for that predictive claim under its validation scheme and window.

The AUC result leaves the clause “demographic parity delta ≤ 0.1” open. Apply the clause's selection-rate definition to the eligible groups and production window. Measurement can supply the rates. If both groups are nonempty and the evidence establishes the same constant decision for every eligible member throughout the window, their rate difference is zero. A promised measurement procedure or trace has its own completion condition. For a status assertion, retain the policy clause, evidence used, rule application and result. Recover dated evaluation Work when its history is claimed or consumed.

#### F.10:5.4 - Status display cue

A dashboard shows `Ready` beside lot L. The shift lead wants to know whether its dimensional inspection is complete. The dashboard legend defines `Ready` for that inspection, and the current signed entry identifies lot L, the drawing revision and the completed check. The lead can report completion for that lot and revision. To decide whether it may ship, consult the applicable release rule. If the signed inspection entry itself authorizes shipment under that rule, cite it; if release requires another decision, identify its holder and whether it has been made.

**Could the decision stand even if the test never ran?** A team requires a GitHub Actions job for merging. The job would run the acceptance test, but its condition was false. GitHub treats the skipped job as successful for this check. Passing this check alone would also be consistent with a successful run. The recorded reason for skipping resolves the difference (§4.7). Suppose the team merges with no other attempt. If it promised to run that job’s test on that revision before merging and no exception applied, it missed its commitment. A test afterwards can still tell the team how the revision behaves.

