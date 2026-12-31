---
chunk_kind: "child"
pattern_id: "F.12"
pattern_title: "Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
section_id: "F.12:14"
section_title: "Migration notes"
source_path: "FPF-Spec.md"
output_path: "by_section/F.12/F.12__015_migration-notes.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "F.12 — Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
  - "F.12:14 — Migration notes"
line_start: 151230
line_end: 151238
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

### F.12:14 - Migration notes

1. **Promise revision.** Keep the old promise-content identity, evaluation results, and status assertions; evaluate the new claim separately.
2. **Monitor change.** State whether the new observation model directly measures the promised characteristic or needs a separately defined indicator relation; preserve past evidence identity.
3. **Scope correction.** Withdraw the inference about the wrong Work or population. Keep any valid finding within its scope and issue a corrected evaluation for the original promise.
4. **Scale and unit change.** Apply the direct conversion and measurement relations; use F.9 only when local meanings also differ.
5. **Population refinement.** Check what the promise distinguishes. A new regional breakdown can refine the evidence for the same joint test. A minimum for each region changes the test if only the joint total mattered.
6. **Indicator retirement.** Use direct measurement when adequate and permitted by the terms. Check any separate duty to report the indicator. Keep prior indicator-dependent results, status assertions, and evidence uses with their original limits.

