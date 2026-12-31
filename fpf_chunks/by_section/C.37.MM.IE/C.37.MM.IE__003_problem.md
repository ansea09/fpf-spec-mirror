---
chunk_kind: "child"
pattern_id: "C.37.MM.IE"
pattern_title: "Design Independent Edits through Related Views"
section_id: "C.37.MM.IE:2"
section_title: "Problem"
source_path: "FPF-Spec.md"
output_path: "by_section/C.37.MM.IE/C.37.MM.IE__003_problem.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.37.MM.IE — Design Independent Edits through Related Views"
  - "C.37.MM.IE:2 — Problem"
line_start: 96186
line_end: 96189
dependencies:
  - "B.5.MR"
  - "C.36.RP"
  - "C.37.MM"
  - "C.39"
keywords:
---

### C.37.MM.IE:2 - Problem

Two source models can look the same in every editable view. Does it matter which one the editor returns? The next edit may depend on a distinction the previous one erased. Even if each editor can undo its own change, using them together may defeat the promised return.

