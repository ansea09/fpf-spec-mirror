---
chunk_kind: "child"
pattern_id: "C.43"
pattern_title: "Control a Process: Coordinate Planning and Correction"
section_id: "C.43:3"
section_title: "Forces"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43/C.43__004_forces.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.43 — Control a Process: Coordinate Planning and Correction"
  - "C.43:3 — Forces"
line_start: 112692
line_end: 112704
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

### C.43:3 - Forces

| Force | What it changes in control |
| --- | --- |
| The world changes during deliberation | Relate information and proposed action to the time at which they can matter. |
| Fast correction and slower planning | The regulator needs a reference it can track. The planner needs the limits and costs of tracking it before committing to that reference. |
| Internal feedback and independent observation | What the controller requested can improve the next estimate. To establish what took effect, use the execution rule where it settles the matter or obtain evidence of execution (§4.1.1). |
| Useful action under incomplete knowledge | Preserve distinctions that could change the action without requiring a complete description of the system. |
| Present gain and future choice | Compare what a continuation obtains and what it leaves possible, including its informational effects. |
| Several participants and shared conditions | Keep affected interests, commitments, resources and authority visible before aggregating consequences. |
| Local correction and structural change | Change the part of the explanation or arrangement whose premise failed; preserve sufficient contributions. |
| General explanation and specialized construction | Retain a common question while making the additional assumptions of each field recoverable. |

