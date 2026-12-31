---
chunk_kind: "child"
pattern_id: "C.29.2"
pattern_title: "Computational Formulation"
section_id: "C.29.2:3"
section_title: "Forces"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.2/C.29.2__004_forces.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.29.2 — Computational Formulation"
  - "C.29.2:3 — Forces"
line_start: 80773
line_end: 80783
dependencies:
  - "A.10"
  - "A.3.1"
  - "A.3.3"
  - "A.6.1"
  - "A.6.3.RT"
  - "B.1.5"
  - "B.1.6"
  - "B.3"
  - "B.5"
  - "C.16"
  - "C.2.1"
  - "C.29.1"
  - "C.29.3"
  - "C.39"
  - "C.40"
keywords:
---

### C.29.2:3 - Forces

| Force | Choice the practitioner must make |
| --- | --- |
| Answer specification and obtaining a result | Work back from the requested answer and its tolerance to operations the performer can use (§4.1). Check what they produce. |
| Sufficient state and affordable representation | Retain distinctions needed by later steps without storing the whole history by default. |
| Familiar algorithm and problem-specific structure | Reuse an understood construction when applicable; exploit special structure when its gain warrants another argument. |
| Exactness and useful approximation | Match error to the receiving question instead of treating every real number as exactly available or every approximation as adequate. |
| Transparent procedure and resource efficiency | A simple construction can be a good first answer or reference calculation even when a different implementation is needed at scale. |
| Abstract operations and executing capabilities | Let available system operations inform formulation while keeping their physical correspondence separately established. |

