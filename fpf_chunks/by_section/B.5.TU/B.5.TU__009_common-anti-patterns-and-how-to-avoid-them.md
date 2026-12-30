---
chunk_kind: "child"
pattern_id: "B.5.TU"
pattern_title: "Construct a Use of an Unfamiliar Theory"
section_id: "B.5.TU:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.TU/B.5.TU__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "B.5.TU — Construct a Use of an Unfamiliar Theory"
  - "B.5.TU:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 55639
line_end: 55648
dependencies:
  - "A.15.9"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.RA"
  - "B.5.RC"
  - "B.5.RR"
  - "C.29"
keywords:
---

### B.5.TU:8 - Common Anti-Patterns and How to Avoid Them

| Observed difficulty in the method's cases | Repair |
| --- | --- |
| Reuse a composition while overlooking how many inputs it consumes. | Recover the permitted operations and supply their inputs; in the cartesian case in §5.1, copying the input `x` supplies both arguments. |
| Evaluate a familiar-looking expression before filling its arguments. | Construct the path, derivative and substitution required by the operation, as in :5.2. |
| Improve the calculation of a path while overlooking how the carriage has to start and finish. | Work the proposed calculation back to the motion it permits. Compare the velocities as well as the positions at the start and finish. The undriven model rules out the requested trip from rest to rest. A design for making the trip must account for how the motion changes. |
| Discard an infeasible optimizer together with its valid bound. | Interpret each result separately; :5.3 retains the exclusion of value 7. |
| Require the same depth of study for using and altering a result. | Locate the contribution the work needs, then recover or obtain the reasoning that enables it. |

