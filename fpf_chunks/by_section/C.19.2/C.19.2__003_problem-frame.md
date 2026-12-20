---
chunk_kind: "child"
pattern_id: "C.19.2"
pattern_title: "Use-Bounded Apparatus Application"
section_id: "C.19.2:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.19.2/C.19.2__003_problem-frame.md"
commit_sha: "166b04736f760725f4d95c82e80434f0702da4b2"
heading_path:
  - "C.19.2 — Use-Bounded Apparatus Application"
  - "C.19.2:1 — Problem frame"
line_start: 66211
line_end: 66216
dependencies:
  - "A.15.1"
  - "A.15.2"
  - "A.7.1"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.19.1"
  - "C.22.1"
  - "C.31.ASAP"
  - "C.39"
  - "C.40"
  - "E.23"
keywords:
  - "configuration or adaptation work"
  - "declared result and guarantee"
  - "one selected apparatus"
  - "reuse horizon"
  - "setup cost"
  - "use-bounded apparatus application"
---

### C.19.2:1 - Problem frame

An engineer can have several methods at hand and still be unsure whether to use an earlier result, run a method again or invest in a different configuration. A change in the way a result will be used can settle that question even when the request sounds the same. For example, a relation name that distinguishes two roles for one team may become ambiguous when two teams exchange records. Find out which distinction the new users rely on before choosing what to change.

The concern is one bounded apparatus application for one declared use and horizon. The apparatus retains its direct kind; this pattern does not introduce a generic `U.Apparatus` kind. The application question is distinct from candidate generation, local choice, planning, performed work, and the domain result.

