---
chunk_kind: "child"
pattern_id: "C.23"
pattern_title: "Use Evidence to Admit a Method Family for a Task (Method‑SoS‑LOG)"
section_id: "C.23:3"
section_title: "Forces"
source_path: "FPF-Spec.md"
output_path: "by_section/C.23/C.23__004_forces.md"
commit_sha: "0ddb71c2e35f03633dfeccb6be32635bbc7c81ad"
heading_path:
  - "C.23 — Use Evidence to Admit a Method Family for a Task (Method‑SoS‑LOG)"
  - "C.23:3 — Forces"
line_start: 67641
line_end: 67647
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
* **Unknowns (tri‑state).** Missing or `unknown` values in live S2 fields must propagate to *Degrade(mode)* (including *sandbox*) or *Abstain*; no silent coercions.
* **Meaning and implementation.** Keep the family, its description, rule and evaluation result distinct. A particular notation or software implementation must preserve the same admission conditions.

