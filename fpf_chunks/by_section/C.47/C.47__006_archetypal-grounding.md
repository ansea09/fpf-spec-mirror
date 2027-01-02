---
chunk_kind: "child"
pattern_id: "C.47"
pattern_title: "Explain a Mathematical Method in Natural Language"
section_id: "C.47:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.47/C.47__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.47 — Explain a Mathematical Method in Natural Language"
  - "C.47:5 — Archetypal Grounding"
line_start: 115726
line_end: 115737
dependencies:
  - "A.6.3.RT.OE.LR"
  - "C.29"
  - "C.39.PAR"
keywords:
---

### C.47:5 - Archetypal Grounding

A designer writes “For every load, choose a suitable setting.” Here `P(l,s)` means “at speed `s` the machine can finish a batch of size `l` within one shift.” The capacity chart has one row per possible batch size, listing all speeds that work. The chart and each list are finite and nonempty.

`∀l ∃s P(l,s)` says that each size has a suitable speed. The speeds can differ. When the operator knows the size and can set the speed for that batch, write “Read the batch size on the order. Choose a speed from its row.”

If one speed must work for every size, the designer needs `∃s ∀l P(l,s)`. Write “Start with the first row. Cross out any speed missing from another row.” Each survivor works throughout. Every speed excluded fails for some size. If none remain, no single speed will do. Give the operator all the survivors if the choice is theirs. The need to set the speed before the order arrives would come from the production schedule.

The order may give a range before the exact size is known. Use everything the operator can establish by the time the speed must be set. Apply the same test to just the rows for sizes still possible.

The same issue arises in “There is an explanation for every school’s result.” A book can give a different argument in each chapter. For a [common inference](https://fpf.tools/C.39.SMS:4.3.2), show which reasoning stays the same as you substitute each school’s premises.

