---
chunk_kind: "child"
pattern_id: "C.43"
pattern_title: "Control a Process: Coordinate Planning and Correction"
section_id: "C.43:2"
section_title: "Problem"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43/C.43__003_problem.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.43 — Control a Process: Coordinate Planning and Correction"
  - "C.43:2 — Problem"
line_start: 112684
line_end: 112691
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

### C.43:2 - Problem

A planner chooses a course the process could follow in the absence of disturbances. The regulator can counter the disturbances while holding a steady reference. **Can it still do so while following this plan?** The plan and the correction can draw on the same actuator or commit the same capacity. Meanwhile the regulator may already have changed what the planner takes as the starting state. A faster calculation on yesterday’s state can make matters worse.

Solving everything at every correction may take longer than the process allows. Solving the parts separately can discard the very interaction that sets the limit. What should the planner leave in reserve? What may the regulator do on its own, what must it return and how long can either rely on the last exchange?

A steady output can hide growing corrective effort. A controller that corrects the error without reporting the effort can leave the planner expecting the same performance after the reserve runs out. Which premise of the next choice should change, and who can still change it?

