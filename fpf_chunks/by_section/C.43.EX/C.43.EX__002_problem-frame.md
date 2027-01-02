---
chunk_kind: "child"
pattern_id: "C.43.EX"
pattern_title: "Explain a Control Response"
section_id: "C.43.EX:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43.EX/C.43.EX__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.43.EX — Explain a Control Response"
  - "C.43.EX:1 — Problem frame"
line_start: 113622
line_end: 113631
dependencies:
  - "C.28.CM"
  - "C.28.MR"
  - "C.30.LCA"
  - "C.32.LCA"
  - "C.43"
  - "C.43.CT"
keywords:
---

### C.43.EX:1 - Problem frame

Use this when you need to **explain a control response or the lack of one**. A correction you expected may never have come. Or the process recovered before the planner received the next report. Did a local regulator correct the deviation? Did the planner anticipate it? Would the process have recovered on its own?

**When could action have made a difference?** What decisions could have affected the process by then? Which observations could have reached each decision? What did the controller already know about its own actions? Follow each possible explanation to a difference you could still observe. A nearly constant output can be hiding a large change in the effort needed to keep it there.

You can finish with a supported account of how the response depends on a signal or on an earlier action, even when the internal arrangement remains uncertain. Say what that uncertainty leaves open for the next change of plan, sensor or controller.

If the question is [how the parts are connected](https://fpf.tools/C.30.LCA), an adequate account of the structure can suffice. If you already know enough to [act in time](https://fpf.tools/C.43:4.2), you can act on those grounds while the mechanism remains open. If you also owe an explanation, [check which accounts you can still distinguish](https://fpf.tools/C.43.EX:4.6). What evidence can you secure before or during the change?

