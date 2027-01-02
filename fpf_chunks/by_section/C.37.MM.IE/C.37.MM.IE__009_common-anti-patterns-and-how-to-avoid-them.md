---
chunk_kind: "child"
pattern_id: "C.37.MM.IE"
pattern_title: "Design Independent Edits through Related Views"
section_id: "C.37.MM.IE:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.37.MM.IE/C.37.MM.IE__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.37.MM.IE — Design Independent Edits through Related Views"
  - "C.37.MM.IE:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 97612
line_end: 97617
dependencies:
  - "B.5.MR"
  - "C.36.RP"
  - "C.37.MM"
  - "C.39"
keywords:
---

### C.37.MM.IE:8 - Common Anti-Patterns and How to Avoid Them

**Accepting each pair of versions separately.** A permitted match at one place can force a different match elsewhere. Follow the same source through the other choices before accepting the editors together.

**Storing every possible distinction.** One editor needs a reply for each request. If it can choose which allowed reply to give, try narrowing its choices before buying storage. If the user has the right to select the reply too, include that selection in the requests.

