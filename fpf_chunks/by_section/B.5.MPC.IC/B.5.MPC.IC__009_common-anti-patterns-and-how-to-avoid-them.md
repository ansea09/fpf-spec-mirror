---
chunk_kind: "child"
pattern_id: "B.5.MPC.IC"
pattern_title: "Choose Indications and Commands for a Required Physical Effect"
section_id: "B.5.MPC.IC:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC.IC/B.5.MPC.IC__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.5.MPC.IC — Choose Indications and Commands for a Required Physical Effect"
  - "B.5.MPC.IC:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 54836
line_end: 54845
dependencies:
  - "B.5.MPC"
  - "B.5.MPC.R"
  - "C.16.IR"
  - "C.16.MR"
  - "C.29.3"
  - "C.43.CT"
keywords:
---

### B.5.MPC.IC:8 - Common Anti-Patterns and How to Avoid Them

| Temptation | What could go wrong | What to try |
|---|---|---|
| Give one code to each true state. | The sender may have no way to identify that state. | Assign codes to obtainable readings. |
| Keep the best command for each case. | The operator may have to choose before learning the case. | Start with the whole group left open by each report. |
| Combine the largest movements before and after the command. | The same old movement can get counted twice. | Take the total within each history before finding the largest one. |
| Buy the finer display. | The missing distinction may already be lost at the sensor. | Try the command with the full indication first. |
| Let the operator switch modes freely. | The report may suffice for only one mode. | Check each mode through the switch. Can whoever enters the value distinguish the modes in time or use one input across the modes still possible (§4.2)? |

