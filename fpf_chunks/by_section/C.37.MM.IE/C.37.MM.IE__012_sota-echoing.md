---
chunk_kind: "child"
pattern_id: "C.37.MM.IE"
pattern_title: "Design Independent Edits through Related Views"
section_id: "C.37.MM.IE:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.37.MM.IE/C.37.MM.IE__012_sota-echoing.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "C.37.MM.IE — Design Independent Edits through Related Views"
  - "C.37.MM.IE:11 — SoTA-Echoing"
line_start: 94651
line_end: 94658
dependencies:
  - "B.5.MR"
  - "C.36.RP"
  - "C.37.MM"
  - "C.39"
keywords:
---

### C.37.MM.IE:11 - SoTA-Echoing

The [constant complement account of lenses](https://www.cs.ox.ac.uk/people/jeremy.gibbons/publications/ssbx-intro.pdf#page=8) explains why an editor that forgets overwritten settings can retain a stable partner. [Foster, Pardillo-Laursen and Zeyda, §3.9](https://isa-afp.org/browser_info/current/AFP/Optics/document.pdf#page=12) give the independence laws for separate views. For exact restoration by an editor using just the current source and request, check them together with readback, reselection and overwriting for each choice (§4.2). When the permitted changes are given instead, §4.2 works back to compatible groups. Checking each view alone costs less but misses a conflict forced by the other edits.

[Matsuda, Nguyen and Wang](https://mengwangoxf.github.io/Papers/ESOP26.pdf#page=2) allow partly specified updates to express what the user cares to change. Establish what is left open before requiring any value to stay fixed. Even a fully specified choice can leave several sources. When exact restoration would impose unnecessary restrictions, §§4.3–4.4 derive what to retain from the promised work. They require an account of opportunities and legal replies that a comparison of displayed values alone cannot supply.

When only the work matters, matching the sources themselves can rule out a design that serves the user (§5.2). If there is room for the identity of the selected table, the elimination in §4.3 can save a search over subsets. Spend the extra design effort in §4.4 when storage matters: overlaps in the surviving lists need not be compulsory (§5.3). Reopen the choice if requests become conditional or the record starts to serve the work as well (§4.5).

