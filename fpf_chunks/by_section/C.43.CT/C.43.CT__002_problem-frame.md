---
chunk_kind: "child"
pattern_id: "C.43.CT"
pattern_title: "Keep Control through a Change of Controller"
section_id: "C.43.CT:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43.CT/C.43.CT__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.43.CT — Keep Control through a Change of Controller"
  - "C.43.CT:1 — Problem frame"
line_start: 113810
line_end: 113819
dependencies:
  - "B.1.5.RS"
  - "C.32.LCA"
  - "C.32.MWA.PP"
  - "C.43"
  - "C.43.EX"
  - "C.46"
keywords:
---

### C.43.CT:1 - Problem frame

Use this when **the process will keep running as control changes hands**. You may have to change planners while a regulator keeps running, replace a regulator, bring someone in to take over from an automatic system, or decide whether a correction can cease altogether. Both arrangements can work in steady operation and the change can still fail.

**When could the first needed correction still work?** Find the window for its effect. Work back to a start that allows for delays. Can you keep the effect within that window even if its endpoint is excluded? What would the incoming controller have to notice and know, what could it do and when would it be entitled to act? Now follow the last command of the outgoing controller forward. What will still reach the process when the first new command arrives?

Use this method to find when to let go, arrange a change that can be carried out with the means available, or identify what prevents one. You can also use the [withdrawal decision](https://fpf.tools/C.43.CT:4.2) on its own.

For a new installation with no running process to sustain, [design the control arrangement](https://fpf.tools/C.32.LCA). If an established transfer procedure already covers the state, delays, obligations and participants at hand, use it. To [run the process](https://fpf.tools/C.43) after the change, make the next decision from the conditions actually reached.

