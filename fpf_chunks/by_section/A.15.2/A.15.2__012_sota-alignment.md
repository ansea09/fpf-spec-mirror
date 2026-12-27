---
chunk_kind: "child"
pattern_id: "A.15.2"
pattern_title: "U.WorkPlan: Plan Content for Coordinating Future Work"
section_id: "A.15.2:7d"
section_title: "SoTA Alignment"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.2/A.15.2__012_sota-alignment.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "A.15.2 — U.WorkPlan: Plan Content for Coordinating Future Work"
  - "A.15.2:7d — SoTA Alignment"
line_start: 34042
line_end: 34054
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.15.3"
  - "A.15.4"
  - "A.15.5"
  - "A.2.1"
  - "A.2.2"
  - "A.20"
  - "A.21"
  - "A.3.1"
  - "A.3.2"
  - "A.6.1"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.1.4"
  - "B.1.6"
  - "B.3"
  - "B.5.MR"
  - "C.2.1"
  - "C.27.TA"
  - "C.32.P2S"
  - "E.17"
  - "E.24"
  - "E.24.UK"
  - "F.9"
  - "U.Method"
  - "U.MethodDescription"
  - "U.SystemRoleAssignment"
  - "U.Work"
keywords:
  - "PlanItem content"
  - "horizon"
  - "intended-work episteme"
  - "no actuality by plan"
  - "performer and capability conditions"
  - "positive or governed-negative local fulfilment assertion"
  - "possible future performance"
  - "present EntityOfConcern"
  - "reusable predicate semantics"
  - "variance"
---

### A.15.2:7d - SoTA Alignment

| Source tradition and contribution | FPF use | Shortcut rejected |
| --- | --- | --- |
| ISO 21502:2020 project-management guidance and PMBOK Guide Eighth Edition (2025), cited for planning practice | A plan declares its horizon and intended Method or Method family, adding only the baseline, dependencies, resource expectations and acceptance targets needed for current coordination. Compare planned and performed values when the receiving question needs that result. | Treating a schedule, ticket, or baseline as evidence that the Work already occurred. |
| ISO 55000:2024 asset-management practice | Asset reservations, maintenance windows, lifecycle objectives, risk, and value expectations belong in planning until A.15.1 identifies the performed Work and the applicable change and resource-use predicates are satisfied. | Treating planned asset availability or reserved capacity as actual asset intervention or actual resource consumption. |
| [ISO 9001:2015](https://www.iso.org/standard/62085.html) with Amendment 1:2024, a quality-planning source | Preserve planned quality objectives, acceptance targets and performance-evaluation criteria so actual results can be compared with that baseline. | Rewriting the plan after the fact so that quality, cost or schedule variance disappears. |
| Adaptive-work representation in OMG CMMN 1.1 (2016) | Weakly structured or ad hoc Work can still be compared with identified plan content through a local assertion, or through a direct relation when one is defined. | Forcing every emergency, adaptive, or consolidated Work occurrence into the original plan shape; or minting a universal fulfilment relation from one comparison. |
| [Kubernetes, CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/), “Modifying a CronJob” and “Job creation” | Template changes govern new Jobs. Already started Jobs continue under the old template. One scheduled time can lead to two Jobs or none. Recover what was in force for each start (§4.1) and which work actually took place (§4.5). | Counting schedule entries or Job objects as completed performances. |
| Malcolm Featonby, [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/), “Late arriving requests” | Within the stated scope for EC2 instance creation, a retry can receive an equivalent answer even after termination. Recover which earlier request a reply concerns (§4.5). | Taking the repeated reply as evidence of another creation or of current availability. |



