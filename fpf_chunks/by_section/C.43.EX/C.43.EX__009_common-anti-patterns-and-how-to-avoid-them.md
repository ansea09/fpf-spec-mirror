---
chunk_kind: "child"
pattern_id: "C.43.EX"
pattern_title: "Explain a Control Response"
section_id: "C.43.EX:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43.EX/C.43.EX__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.43.EX — Explain a Control Response"
  - "C.43.EX:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 112547
line_end: 112554
dependencies:
  - "C.28.CM"
  - "C.28.MR"
  - "C.30.LCA"
  - "C.32.LCA"
  - "C.43"
  - "C.43.CT"
keywords:
---

### C.43.EX:8 - Common Anti-Patterns and How to Avoid Them

| Tempting inference | What to recover |
| --- | --- |
| “The correction came before the report, so it was prearranged.” | Find the last local reading, the return of an earlier command and any forecast available before the report. Derive when they would disagree with the programme. |
| “Removing the signal made no difference, so nobody used it.” | Check for a switch of rule, a substitute path and compensating effort elsewhere. Which command would have changed under the old rule? |
| “The model fits the response, so the controller must have calculated this estimate.” | Combine the proposed calculations into one rule. If the same inputs yield the same command without a separate estimate, seek evidence at the intermediate operation. |

