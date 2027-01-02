---
chunk_kind: "child"
pattern_id: "C.39.SC"
pattern_title: "Track Structural Coordinates in Reasoning"
section_id: "C.39.SC:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.39.SC/C.39.SC__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.39.SC — Track Structural Coordinates in Reasoning"
  - "C.39.SC:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 100648
line_end: 100655
dependencies:
  - "A.17"
  - "A.18"
  - "A.6.3.RT.OE.LR"
  - "C.39"
  - "C.39.MC"
  - "C.39.PAR"
keywords:
---

### C.39.SC:8 - Common Anti-Patterns and How to Avoid Them

| Temptation | Recovery |
|---|---|
| Follow the same grade into a different branch. | Find the common starting position. Release assumptions peculiar to the branch you have left. |
| Infer that the last step is wrong because the path fails there. | Check where you first equated positions that permitted different continuations. |
| Treat a list of things that can happen as a schedule. | Restore shared choices, resources and timing across the list. |

