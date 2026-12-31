---
chunk_kind: "child"
pattern_id: "B.5.TU"
pattern_title: "Construct a Use of an Unfamiliar Theory"
section_id: "B.5.TU:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.TU/B.5.TU__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "B.5.TU — Construct a Use of an Unfamiliar Theory"
  - "B.5.TU:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 55908
line_end: 55917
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

| Difficulty in applying a theory | Repair |
| --- | --- |
| Reuse a composition while overlooking how many inputs it consumes. | Trace what each operation needs, what remains after use and what the rules and available means let you copy (§§4.3, 5.1). |
| Evaluate a familiar-looking expression before filling its arguments. | Recover the operation from its definition. Work back from each argument to what supplies it, including any intermediate operation such as differentiation in §5.2. |
| Refine a calculation before checking whether the model permits the result you need. | Compare what the rules imply with all the conditions on an acceptable result. If they conflict, find the assumption a new design would have to change (§§4.3–4.5). In §5.2 the required endpoint velocities rule out the proposed motion without a force. |
| Discard an infeasible optimizer together with its valid bound. | Check that every eligible choice is covered. A target above an upper bound is then excluded. To claim a maximum, also show that an eligible choice attains the claimed value and none exceeds it (§§4.5, 5.3). |
| Require the same depth of study for using and altering a result. | Locate the contribution the work needs, then recover or obtain the reasoning that enables it. |

