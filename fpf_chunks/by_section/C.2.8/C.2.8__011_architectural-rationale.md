---
chunk_kind: "child"
pattern_id: "C.2.8"
pattern_title: "ExtractableStructuralInformation — Structure This Reader Can Recover"
section_id: "C.2.8:10"
section_title: "Architectural Rationale"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.8/C.2.8__011_architectural-rationale.md"
commit_sha: "ec1bd0cc4847a8e611ef8a69feb65b2bb674d0ec"
heading_path:
  - "C.2.8 — ExtractableStructuralInformation — Structure This Reader Can Recover"
  - "C.2.8:10 — Architectural Rationale"
line_start: 58432
line_end: 58437
dependencies:
  - "A.17"
  - "A.18"
  - "A.2.2"
  - "A.6.3.NAR"
  - "C.16"
  - "C.2.1"
  - "C.2.4"
  - "C.29"
  - "C.33"
  - "E.17.EFP"
  - "E.23.CDI"
keywords:
  - "bounded observer"
  - "description comparison"
  - "epiplexity"
  - "extractable structure"
  - "reader preparation"
  - "reading budget"
  - "structural information"
---

### C.2.8:10 - Architectural Rationale

Why three bearers? Fixing E and the form F still permits the two orders in §5.3. Fixing X still leaves open who reads it and how. The comparison needs E, X and O with the relevant conditions.

A plan can state a prerequisite completely without teaching a procedure. A diagram can reveal a dependency without settling a design decision. These cases separate articulation, structural amount and task adequacy. Even two estimates of structural amount, such as a path count and a coding estimate, need a justified correspondence and scale before their values can be compared.

