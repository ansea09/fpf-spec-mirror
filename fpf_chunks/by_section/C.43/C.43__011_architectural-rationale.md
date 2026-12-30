---
chunk_kind: "child"
pattern_id: "C.43"
pattern_title: "Control a Process: Coordinate Planning and Correction"
section_id: "C.43:10"
section_title: "Architectural Rationale"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43/C.43__011_architectural-rationale.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.43 — Control a Process: Coordinate Planning and Correction"
  - "C.43:10 — Architectural Rationale"
line_start: 111056
line_end: 111065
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

The mantra is meant to help practitioners recall how the decisions depend on one another. To test its help during work, compare later performance on similar jobs with and without the reminder. Use groups with comparable prior knowledge. Observe each attempt before asking what anyone recalls.

To examine later recall after learning with the reminder, compare groups that learnt with and without it. Withhold the reminder from both at the later attempt. Observe when participants use the reasoning in their work. Afterwards ask them to recall how one decision affects the next, without showing the wording. Distinguish what they can recall when asked from what they used on their own. A good choice alone leaves open whether they recalled the argument or worked it out afresh ([A.15.8 §4.2.1](https://fpf.tools/A.15.8:4.2.1)). Allow for other differences in learning and practice before attributing a gain to the reminder. A sufficient existing continuation can be kept; a changed dependency reopens the contribution that relied on it. The general explanation supports that selective use across the different subject constructions.

