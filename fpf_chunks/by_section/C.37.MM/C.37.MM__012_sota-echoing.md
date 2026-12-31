---
chunk_kind: "child"
pattern_id: "C.37.MM"
pattern_title: "Coordinate Related Models for Use and Handover"
section_id: "C.37.MM:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.37.MM/C.37.MM__012_sota-echoing.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.37.MM — Coordinate Related Models for Use and Handover"
  - "C.37.MM:11 — SoTA-Echoing"
line_start: 96156
line_end: 96165
dependencies:
  - "B.5.MR"
  - "C.2.1"
  - "C.37"
  - "E.17.0"
keywords:
---

### C.37.MM:11 - SoTA-Echoing

**Which models should I bring together?** Use [ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74393.html) for choosing viewpoints and model kinds for a concern and [Bézivin, Jouault and Valduriez, *On the Need for Megamodels*](https://s23m.com/oopsla2004/bezivin-megamodel.pdf) to follow links among models. Sections 4.1–3 adapt those moves. A map may suffice to locate the work. To rely on a joint answer, test the possible connections and what follows under each. Reopen the match when the use or interpretation changes.

**Can we check or correct the parts locally?** [Bergmann, *Controllable and decomposable multidirectional synchronizations*](https://link.springer.com/article/10.1007/s10270-021-00879-w), §7, treats conditions linking components and the behaviour of the synchronizers. Section 4.2 takes the first question: do checks on the parts, **including** those links, preserve exactly the joint cases? That extra comparison matters when separate checks could pass a joint failure (§5.2). It gives no guarantee about an update procedure. From [Stevens, *Maintaining consistency in networks of models*](https://link.springer.com/article/10.1007/s10270-019-00736-x), on [authority instances](https://www.pure.ed.ac.uk/ws/portalfiles/portal/89729113/Maintaining_Consistency_in_Networks_STEVENS_DoA150519_AFV.pdf#page=11), we take the choice of models to protect on this occasion (§4.4). When that choice changes, a different direction of correction may be needed even for the same editor (§5.5). [Stevens, Lemma 4](https://www.pure.ed.ac.uk/ws/portalfiles/portal/89729113/Maintaining_Consistency_in_Networks_STEVENS_DoA150519_AFV.pdf#page=22) also gives an order of propagation on a tree. It ensures a consistent result under those conditions. Other orders may give a different one.

**How much freedom should the editor retain?** [Matsuda, Nguyen and Wang, *Lenses for Partially-Specified States*](https://link.springer.com/chapter/10.1007/978-3-032-22723-2_2) treats partially specified states. Preserve the difference between a requested setting and a detail the request leaves free. Checking one correction by reading the view again can suffice for a single use. For repeated independent changes, [lens independence, §3.9](https://isa-afp.org/browser_info/current/AFP/Optics/document.pdf#page=12) relates independence to exchanging updates. [C.37.MM.IE §4.2](https://fpf.tools/C.37.MM.IE:4.2) applies that test under restrictions on source changes. [Its §4.3](https://fpf.tools/C.37.MM.IE:4.3) derives a different test when we need only the same opportunities for work. Choose the promise in §4.4 before paying to preserve invisible details.

[Singer](https://web.math.princeton.edu/~amits/publications/angular_synchronization.pdf#page=1) gives a path argument for exact angular differences. There the values wrap around. In §4.4 differences add on a line. The construction of independent controls in §4.4 then asks which links the drafter can choose to change. Revisit it if feasible shifts become restricted or the observations inexact.

