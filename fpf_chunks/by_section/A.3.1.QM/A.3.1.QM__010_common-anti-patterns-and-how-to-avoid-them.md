---
chunk_kind: "child"
pattern_id: "A.3.1.QM"
pattern_title: "Qualify a Method for Its Intended Contribution"
section_id: "A.3.1.QM:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.1.QM/A.3.1.QM__010_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.3.1.QM — Qualify a Method for Its Intended Contribution"
  - "A.3.1.QM:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 12233
line_end: 12242
dependencies:
  - "A.3.1"
  - "A.3.1.CC"
  - "A.3.1.DR"
  - "A.3.1.FT"
  - "A.3.1.MR"
  - "A.3.1.WT"
  - "C.39.RQ"
keywords:
---

### A.3.1.QM:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| “This account fits, so it is a Method.” | Retain or exclude the account and send identity to `A.3.1`. |
| “All individual Methods pass, so the architecture is compatible.” | State the unresolved combined structure and use C.32.MWA.PP only when it changes the decision. |
| “The adapter works, so integration is solved.” | Bound the adapter-feasibility result; use C.32.MWA.PP for placement, versioning, responsibility or failure questions only when the combined arrangement changes the decision. |
| “Use the same checklist for every subject.” | Ask only applicable questions but preserve the common result positions needed by the decision. |
| “More evidence is always safer.” | Select evidence by consequence and claim; stop gathering optional evidence when the bounded decision has sufficient grounds. Complete any separately required test or finding (§4.1.1). |

