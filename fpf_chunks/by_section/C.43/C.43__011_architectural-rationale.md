---
chunk_kind: "child"
pattern_id: "C.43"
pattern_title: "Control a Process: Coordinate Planning and Correction"
section_id: "C.43:10"
section_title: "Architectural Rationale"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43/C.43__011_architectural-rationale.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "C.43 — Control a Process: Coordinate Planning and Correction"
  - "C.43:10 — Architectural Rationale"
line_start: 110477
line_end: 110484
dependencies:
  - "A.12"
  - "C.11"
  - "C.11.CRC"
  - "C.11.DBR"
  - "C.30.LCA"
  - "C.32.LCA"
  - "C.40.OD"
  - "C.43"
  - "C.43.CT"
  - "C.43.EX"
keywords:
---

### C.43:10 - Architectural Rationale

Keeping a process under control calls for a choice that can survive its own consequences. Planning changes which deviations the regulator will face. Correcting them changes what the planner can still ask for. Waiting for the measured outcome before returning news of either decision can cost the next opportunity to act. That is why control calls for reasoning across these decisions even when different participants make them.

An estimate, a feasible plan and a well-tuned regulator can each rest on assumptions the others violate. Compare the proposed continuation of the process under their joint operation, including the time and means of steering. Preserve the subject constraints that make the comparison possible. The return of a binding commitment to a planner can serve a similar purpose to the return of an actuator command to an estimator. The terms that make a commitment binding and the dynamics that make a command effective require different grounds.

The mantra makes the developed relations easier to retain while each operation remains usable at its point of need. A sufficient existing continuation can be kept; a changed dependency reopens the contribution that relied on it. The general explanation supports that selective use across the different subject constructions.

