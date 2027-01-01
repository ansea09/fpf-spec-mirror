---
chunk_kind: "child"
pattern_id: "B.5.MPC.IC"
pattern_title: "Choose Indications and Commands for a Required Physical Effect"
section_id: "B.5.MPC.IC:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC.IC/B.5.MPC.IC__002_problem-frame.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.5.MPC.IC — Choose Indications and Commands for a Required Physical Effect"
  - "B.5.MPC.IC:1 — Problem frame"
line_start: 54469
line_end: 54478
dependencies:
  - "B.5.MPC"
  - "B.5.MPC.R"
  - "C.16.IR"
  - "C.16.MR"
  - "C.29.3"
  - "C.43.CT"
keywords:
---

### B.5.MPC.IC:1 - Problem frame

Use this when **what to measure depends on how you can give the order**. You know the physical effect you need, but the same indication may call for different settings. Before asking for a better instrument, find out which orders you could carry out on the information you can already get.

Start with a reading. Trace it back to the physical conditions and possible instrument errors. Could a different situation still give the operator that reading? Work out what each command would do in the situations you find. For a guarantee, check the whole group the operator cannot tell apart in time. A working command for each pair need not give one for all. Start with the commands that work in one situation. Strike out each one that fails anywhere else in the group. If the operator must still be free to use either form of command, find a working setting for each form. Can whoever enters the value tell which form applies? If several forms remain possible, [look for one input that works across them](https://fpf.tools/B.5.MPC.IC:4.2).

The result is a choice of observation, report and rule for acting on it, with the conditions under which they secure the effect. You may instead find which cases the present instrument must distinguish but cannot, or which demand on the equipment to change. The operator can be a controller, a person or a team acting under a decision rule. You need a physical account of how the equipment works and enough arithmetic to follow the settings back to their effects.

Use an established setting directly if it already covers the job. To interpret an indication without choosing an action, start with [C.16.IR](https://fpf.tools/C.16.IR:4). To explain a discrepancy in an existing arrangement, [trace the failed connection](https://fpf.tools/B.5.MPC.R:4).

