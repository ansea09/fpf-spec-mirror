---
chunk_kind: "child"
pattern_id: "C.37.MM.IE"
pattern_title: "Design Independent Edits through Related Views"
section_id: "C.37.MM.IE:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.37.MM.IE/C.37.MM.IE__012_sota-echoing.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.37.MM.IE — Design Independent Edits through Related Views"
  - "C.37.MM.IE:11 — SoTA-Echoing"
line_start: 96906
line_end: 96913
dependencies:
  - "B.5.MR"
  - "C.36.RP"
  - "C.37.MM"
  - "C.39"
keywords:
---

### C.37.MM.IE:11 - SoTA-Echoing

Here a *lens* in bidirectional programming pairs an operation for reading a view from a source with an operation for updating the source given a requested view. C.29 uses *mathematical lens* more broadly. A calculation on a representation can answer a question without giving anyone a way to edit the source through it. The [constant complement account of lenses](https://www.cs.ox.ac.uk/people/jeremy.gibbons/publications/ssbx-intro.pdf#page=8) explains why an editor that forgets overwritten settings can retain a stable partner. [Foster, Pardillo-Laursen and Zeyda, §3.9](https://isa-afp.org/browser_info/current/AFP/Optics/document.pdf#page=12) give the independence laws for separate views. For exact restoration by an editor using just the current source and request, check them together with readback, reselection and overwriting for each choice (§4.2). When the permitted changes are given instead, §4.2 works back to compatible groups. Checking each view alone costs less but misses a conflict forced by the other edits. With separate authors we apply the same laws to the commands they can install together. If each editor may choose a command afresh, §4.3 derives a test for all the offered replies from the right to continue any edit. It can reject an offer even when every fixed installation works (§5.1). Reconsider that test if the available commands depend on earlier choices.

[Matsuda, Nguyen and Wang](https://mengwangoxf.github.io/Papers/ESOP26.pdf#page=2) allow partly specified updates to express what the user cares to change. Establish what is left open before requiring any value to stay fixed. Even a fully specified choice can leave several sources. When exact restoration would impose unnecessary restrictions, §§4.3–4.4 derive what to retain from the promised work. They require an account of opportunities and legal replies that a comparison of displayed values alone cannot supply.

When only the work matters, matching the sources themselves can rule out a design that serves the user (§5.2). If there is room for the identity of the selected table, the elimination in §4.3 can save a search over subsets. Spend the extra design effort in §4.4 when storage matters: overlaps in the surviving lists need not be compulsory (§5.3). Reopen the choice if requests become conditional or the record starts to serve the work as well (§4.5).

