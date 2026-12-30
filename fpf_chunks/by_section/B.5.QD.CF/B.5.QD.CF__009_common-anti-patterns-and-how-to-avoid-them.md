---
chunk_kind: "child"
pattern_id: "B.5.QD.CF"
pattern_title: "Reformulate a Problem by Examining Its Conflicting Assumptions"
section_id: "B.5.QD.CF:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.QD.CF/B.5.QD.CF__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "B.5.QD.CF — Reformulate a Problem by Examining Its Conflicting Assumptions"
  - "B.5.QD.CF:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 56401
line_end: 56411
dependencies:
  - "B.1.5.EW"
  - "B.5.FM"
  - "B.5.QD"
  - "B.5.RA"
  - "B.5.TC"
  - "C.11.DUA"
  - "C.40.CD"
keywords:
---

### B.5.QD.CF:8 - Common Anti-Patterns and How to Avoid Them

| Failure invited by conflict repair | Better move |
| --- | --- |
| “This way has always worked, so the result requires it.” | Recover what the way supplies and ask whether another operation supplies that contribution. |
| A solver returns a solution after a constraint is removed. | Identify the omitted constraint and test the proposed solution against it. If the solution fails the omitted constraint, explain what change the relaxed problem represents and whether anyone can make that change. |
| Two names are introduced for one quantity in one condition. | Establish the distinction or retain the incompatibility, as in :5.1. |
| The small conflicting set is repaired while another affected use is ignored. | Test all the intended uses together. Inspect the transition time or lost information that the change can affect. |
| A consistent description is presented as an implemented repair. | State the operation and support needed to obtain the result. |
| The author promises that a change of design will always let the participants achieve all their aims. | If no repair is justified, explain what you can rule out or specify the change to consider and who can decide on it. |

