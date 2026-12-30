---
chunk_kind: "child"
pattern_id: "A.3.2.DE"
pattern_title: "Describe a Method for Its Intended Use"
section_id: "A.3.2.DE:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.2.DE/A.3.2.DE__010_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "A.3.2.DE — Describe a Method for Its Intended Use"
  - "A.3.2.DE:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 13789
line_end: 13798
dependencies:
  - "A.3.2"
  - "C.37"
  - "C.39"
  - "E.8"
keywords:
---

### A.3.2.DE:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| “Write the complete method once.” | Split the request into named uses and record coverage and omissions for each. |
| “The workflow diagram is the MethodDescription.” | Use the drawing conventions to recover what a box or arrow claims. Check whether it prescribes a step, shows a dependency or records an event (§4.1, A.3.2 §4.2). Identify the episteme that makes the claims and the claims the diagram represents. |
| “Add the project schedule so the description is actionable.” | Keep the reusable Method claims in the description and put dates and intended assignments in the WorkPlan. |
| “The procedure passed review, so the claims are adequate everywhere.” | Record the review or policy claim separately and evaluate each receiving use under its own conditions. |
| “The candidate account is detailed enough to count.” | Detail does not replace Method admission; return improved candidate content. |

