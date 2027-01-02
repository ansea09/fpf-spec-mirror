---
chunk_kind: "child"
pattern_id: "C.16.IR"
pattern_title: "Determine What a Measurement Indication Can Resolve"
section_id: "C.16.IR:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.IR/C.16.IR__012_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.16.IR — Determine What a Measurement Indication Can Resolve"
  - "C.16.IR:11 — SoTA-Echoing"
line_start: 67978
line_end: 67995
dependencies:
  - "A.3.3.PI"
  - "B.5.MPC.R"
  - "C.11.DUA"
  - "C.16"
  - "C.16.MR"
  - "C.29.1"
  - "C.29.2"
keywords:
---

### C.16.IR:11 - SoTA-Echoing

**Practice question.** What does an indication determine when an available relation has influential unknowns, lost distinctions or consequential input uncertainty?

Prefer an adequate calibration or estimate with uncertainty. Otherwise use compatible cases or bounds. A bound on the change between observations can suffice to answer a question about the earlier state (§5.1). A threshold can be settled while the exact value remains open (§5.2).

**Measurement-model contribution.** [JCGM GUM-6:2020, §11.4 and §§13.5–13.6](https://www.bipm.org/documents/20126/2071204/JCGM_GUM_6_2020.pdf) distinguishes calibration and analysis functions, permits directly estimating an analysis function, and retains implicit measurement models under a stated local-uniqueness assumption. **Adapt** that direction distinction in :4.1–4.3. When uniqueness is unavailable, :4.4 returns the alternatives needed by the question. The document supplies quantitative measurement-model practice.

**Which limit belongs where?** Use the [VIM, §4.7](https://jcgm.bipm.org/vim/en/4.7.html) for the measuring interval. [JCGM 106:2012, §§3.3.4–9 and 7](https://www.bipm.org/documents/20126/2071204/JCGM_106_2012_E.pdf/fe9537d2-e7d7-e146-5abb-2649c3450b25) distinguishes tolerance on the property from acceptance based on measurement and treats conformance probability. Sections 4.1 and 4.4 use that distinction. The guarantee in §4.4 follows from a bound on every possible error, a stronger premise than a probability statement about an interval.

**Computational contribution.** [Affine arithmetic](https://www.ic.unicamp.br/~stolfi/EXPORT/projects/affine-arith/Welcome.html) keeps one variable per source of uncertainty through linear operations. **Adopt** that representation in §4.3 for bounded errors. [JCGM 100:2008 §5.2.4](https://www.bipm.org/documents/20126/2071204/JCGM_100_2008_E.pdf/cb0ef43f-baa5-11cf-3f85-4dcd86f77bd6?version=1.7#page=34) identifies common influences in uncertainty propagation. The endpoint argument here needs bounds on possible values. Standard uncertainties alone supply no such bounds.

**Adopt** the solution-preserving filters described in [IBEX 2.9, Contractors, Introduction and Forward-Backward](https://ibex-team.github.io/ibex-lib/contractor.html), for the bounded numerical branch. Surviving domains may include infeasible points. The examples need only elimination or finite enumeration.

**When is a count enough?** We adapt [Freixas and Kurz, Definition 2](https://arxiv.org/pdf/1411.0944#page=3) on substituting one voter for another. Unequal contributions may be interchangeable for a particular threshold. Sections 4.4.1 and 5.5 find the distinctions a counter must preserve when the question itself can change. The exchange proof uses unrestricted assignments and disjoint counters. For overlapping observations return to the full range of compatible cases.

Recover states that jointly fit the indications and ask which give different answers. Keep shared influences together in the calculation. A bound may settle a threshold even where the calibration cannot be inverted uniquely. Use a simpler analysis where adequate. Reopen for missed branches or changed relations. The cases use stipulated conditions. Specialist methods supply any further statistical or decision guarantees.

