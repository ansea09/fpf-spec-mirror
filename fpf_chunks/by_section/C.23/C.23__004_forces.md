---
chunk_kind: "child"
pattern_id: "C.23"
pattern_title: "Use Evidence to Admit a Method Family for a Task (Method‑SoS‑LOG)"
section_id: "C.23:3"
section_title: "Forces"
source_path: "FPF-Spec.md"
output_path: "by_section/C.23/C.23__004_forces.md"
commit_sha: "2518c6d3d0081f00da7bdc01c1570fdb1a088792"
heading_path:
  - "C.23 — Use Evidence to Admit a Method Family for a Task (Method‑SoS‑LOG)"
  - "C.23:3 — Forces"
line_start: 68685
line_end: 68691
dependencies:
  - "A.10"
  - "B.3"
  - "C.18"
  - "C.19"
  - "C.22"
  - "E.10"
  - "E.18"
  - "G.11"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.8"
  - "G.9"
keywords:
  - "MethodFamily"
  - "abstain"
  - "admission rules"
  - "admit"
  - "degrade"
  - "evidence"
  - "selector"
---

### C.23:3 - Forces

* **Pluralism vs. dispatchability.** Competing Traditions expose different invariants; selection must compare **without semantic flattening**.
* **Opportunity and operating risk.** A limited trial may be permissible while evidence for production use is still missing. Specify the trial conditions, budget and guards.
* **Unknowns (tri‑state).** A supported bound that the rule accepts may settle a comparison. A live S2 `unknown` follows U2. Where a required value is missing and `unknown` is forbidden, withhold use and request the missing input.
* **Meaning and implementation.** Keep the family, its description, rule and evaluation result distinct. A particular notation or software implementation must preserve the same admission conditions.

