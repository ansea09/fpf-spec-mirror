---
chunk_kind: "child"
pattern_id: "C.37.MM.IE"
pattern_title: "Design Independent Edits through Related Views"
section_id: "C.37.MM.IE:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.37.MM.IE/C.37.MM.IE__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.37.MM.IE — Design Independent Edits through Related Views"
  - "C.37.MM.IE:1 — Problem frame"
line_start: 97467
line_end: 97474
dependencies:
  - "B.5.MR"
  - "C.36.RP"
  - "C.37.MM"
  - "C.39"
keywords:
---

### C.37.MM.IE:1 - Problem frame

**If I undo my changes through different views, what will I get back?** I may recover the settings and still lose a detail needed for the next edit. The question arises even when I am the only one editing the model and every view agrees.

To design or check an editor, start with work someone will want to do after trying a change and undoing it. Compare paths from the same start to any one set of settings, including a return to the old ones. Could the paths leave different work possible? Determine when they need the identical source and when they need the same opportunities for work (§4.1). Find a rule for choosing the revised source model on every request, determine how much the editor must remember or show which change prevents the promised return.

For [one correction](https://fpf.tools/C.37.MM:4.4), trace what it changes and find a source that meets the commitments. For [a sequence of replacements](https://fpf.tools/C.31.IA:4.2), establish who may choose the order and which intermediate arrangements have to work. Come here when the next request can reopen a choice indefinitely, even if all combinations already work.

