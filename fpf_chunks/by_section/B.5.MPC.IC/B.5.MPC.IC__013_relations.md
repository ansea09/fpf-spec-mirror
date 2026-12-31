---
chunk_kind: "child"
pattern_id: "B.5.MPC.IC"
pattern_title: "Choose Indications and Commands for a Required Physical Effect"
section_id: "B.5.MPC.IC:12"
section_title: "Relations"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC.IC/B.5.MPC.IC__013_relations.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.5.MPC.IC — Choose Indications and Commands for a Required Physical Effect"
  - "B.5.MPC.IC:12 — Relations"
line_start: 54427
line_end: 54432
dependencies:
  - "B.5.MPC"
  - "B.5.MPC.R"
  - "C.16.IR"
  - "C.16.MR"
  - "C.29.3"
  - "C.43.CT"
keywords:
---

### B.5.MPC.IC:12 - Relations

* [B.5.MPC §4.3](https://fpf.tools/B.5.MPC:4.3) connects the settings to an interpreted mathematical relation. When the sender must report before learning the target, use §4.5 above to place each switch where the rules on both sides still work despite reading error. The [calibration example](https://fpf.tools/B.5.MPC:5.1) tests whether the display can make those switches. [B.5.MPC.R §5.4](https://fpf.tools/B.5.MPC.R:5.4) compares what to hold fixed to use a target or an increment when a change of zero could conceal motion.
* With the required distinction known, [C.16.IR §4.5](https://fpf.tools/C.16.IR:4.5) takes it back to what the instrument can resolve. [C.29.3 §4.3.1](https://fpf.tools/C.29.3:4.3.1) works back through execution to what can be sent before learning the target.
* If the report changes who can act, [C.32.LCA §4.4](https://fpf.tools/C.32.LCA:4.4) revisits the division of decisions. [C.28.IE §4.3](https://fpf.tools/C.28.IE:4.3) helps arrange the intervention so that someone else can establish what happened.

