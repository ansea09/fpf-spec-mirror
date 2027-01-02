---
chunk_kind: "child"
pattern_id: "C.43.CT"
pattern_title: "Keep Control through a Change of Controller"
section_id: "C.43.CT:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43.CT/C.43.CT__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.43.CT — Keep Control through a Change of Controller"
  - "C.43.CT:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 113967
line_end: 113974
dependencies:
  - "B.1.5.RS"
  - "C.32.LCA"
  - "C.32.MWA.PP"
  - "C.43"
  - "C.43.EX"
  - "C.46"
keywords:
---

### C.43.CT:8 - Common Anti-Patterns and How to Avoid Them

| Tempting move | Consequence and repair |
| --- | --- |
| Switch once the replacement passes its own operating checks. | It may be unable to start from the state the old controller will leave. Derive that state, including the pending inputs, and the conditions for entering it. |
| Let both sides cover the gap independently. | A duplicated action may be irreversible. Check what reaches the process together and how the participants learn which action counted. |
| Restore yesterday's settings on failure. | The former regulator may resume with a stale estimate. Reconstruct what happened since its last update and its authority to intervene now. |

