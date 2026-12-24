---
chunk_kind: "child"
pattern_id: "C.37.MM"
pattern_title: "Coordinate Related Models for Use and Handover"
section_id: "C.37.MM:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.37.MM/C.37.MM__012_sota-echoing.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "C.37.MM — Coordinate Related Models for Use and Handover"
  - "C.37.MM:11 — SoTA-Echoing"
line_start: 89123
line_end: 89130
dependencies:
  - "B.5.MR"
  - "C.2.1"
  - "C.37"
  - "E.17.0"
keywords:
---

### C.37.MM:11 - SoTA-Echoing

Megamodeling traces typed links to governing models. Architecture description selects views by concern. We still need grounds for joint inference (§4.2) and reproduction (§4.3). In bidirectional transformation, reading back checks an update. Partial requests leave values free. [Lens independence, §3.9](https://isa-afp.org/browser_info/current/AFP/Optics/document.pdf#page=12) relates independence to exchanging updates. Section 4.4 uses this to choose compatible edits when only certain source changes are allowed. Revisit the links when purposes or conventions change. To preserve opportunities alone, §4.4 derives what must stay constant from the work still promised after any further edits. Removing models with no permitted continuation uses the same reasoning as [keeping a practice going](https://fpf.tools/C.36.RP:4.6).

[Singer](https://web.math.princeton.edu/~amits/publications/angular_synchronization.pdf#page=1) gives a path argument for exact angular differences. There the values wrap around. In §4.4 differences add on a line.

[Bézivin, Jouault and Valduriez, *On the Need for Megamodels*](https://s23m.com/oopsla2004/bezivin-megamodel.pdf) · [ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74393.html) · [Stevens, *Maintaining consistency in networks of models*](https://link.springer.com/article/10.1007/s10270-019-00736-x) · [Bergmann, *Controllable and decomposable multidirectional synchronizations*](https://link.springer.com/article/10.1007/s10270-021-00879-w) · [Matsuda, Nguyen and Wang, *Lenses for Partially-Specified States*](https://link.springer.com/chapter/10.1007/978-3-032-22723-2_2)

