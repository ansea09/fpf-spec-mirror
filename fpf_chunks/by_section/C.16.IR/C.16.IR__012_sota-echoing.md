---
chunk_kind: "child"
pattern_id: "C.16.IR"
pattern_title: "Determine What a Measurement Indication Can Resolve"
section_id: "C.16.IR:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.IR/C.16.IR__012_sota-echoing.md"
commit_sha: "166b04736f760725f4d95c82e80434f0702da4b2"
heading_path:
  - "C.16.IR — Determine What a Measurement Indication Can Resolve"
  - "C.16.IR:11 — SoTA-Echoing"
line_start: 63199
line_end: 63212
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

**Selected answer and alternative.** Adopt a question-relative compatible-set calculation or sufficient bound when those features can change the answer. The alternative is direct use of a suitable calibrated analysis function, or a justified estimate with its uncertainty. Keep that cheaper route when it settles the same question. In :5.1, using one loaded reading as E returns the wrong target; two elementary compatible cases expose the loss at comparable effort. In :5.2, a threshold result needs less work than a point estimate. The selected method trades a convenient single output for the alternatives needed by the decision.

**Measurement-model contribution.** [JCGM GUM-6:2020, §11.4 and §§13.5–13.6](https://www.bipm.org/documents/20126/2071204/JCGM_GUM_6_2020.pdf) distinguishes calibration and analysis functions, permits directly estimating an analysis function, and retains implicit measurement models under a stated local-uniqueness assumption. **Adapt** that direction distinction in :4.1–4.3. When uniqueness is unavailable, :4.4 returns the alternatives needed by the question. The document supplies quantitative measurement-model practice.

**Computational contribution.** [Affine arithmetic](https://www.ic.unicamp.br/~stolfi/EXPORT/projects/affine-arith/Welcome.html) keeps one variable per source of uncertainty through linear operations. **Adopt** that representation in §4.3 for bounded errors. [JCGM 100:2008 §5.2.4](https://www.bipm.org/documents/20126/2071204/JCGM_100_2008_E.pdf/cb0ef43f-baa5-11cf-3f85-4dcd86f77bd6?version=1.7#page=34) identifies common influences in uncertainty propagation. The endpoint argument here needs bounds on possible values. Standard uncertainties alone supply no such bounds.

**Adopt** the solution-preserving filters described in [IBEX 2.9, Contractors, Introduction and Forward-Backward](https://ibex-team.github.io/ibex-lib/contractor.html), for the bounded numerical branch. Surviving domains may include infeasible points. The examples need only elimination or finite enumeration.

Connecting the common question, target projection and sufficient-result return is a methodological synthesis. The cases are constructed under their stated conditions. Specialized inverse, statistical and decision methods contribute where the question needs their further operations or guarantees. Reopen the comparison when a cheaper analysis settles the same use with equivalent uncertainty, when a proposed bound misses a compatible branch, or when a changed measurement relation invalidates the result.

