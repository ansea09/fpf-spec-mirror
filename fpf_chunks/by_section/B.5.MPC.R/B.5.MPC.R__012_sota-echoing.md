---
chunk_kind: "child"
pattern_id: "B.5.MPC.R"
pattern_title: "Repair a Physical-Mathematical-Computational Connection"
section_id: "B.5.MPC.R:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC.R/B.5.MPC.R__012_sota-echoing.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "B.5.MPC.R — Repair a Physical-Mathematical-Computational Connection"
  - "B.5.MPC.R:11 — SoTA-Echoing"
line_start: 53865
line_end: 53880
dependencies:
  - "A.15.9"
  - "A.3.3"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.MPC"
  - "B.5.RR"
  - "C.16"
  - "C.29.1"
  - "C.29.2"
  - "C.29.3"
keywords:
---

### B.5.MPC.R:11 - SoTA-Echoing

**How can an expression help locate a failed connection?** Adapt Sussman and Wisdom's [*Structure and Interpretation of Classical Mechanics*, second-edition preface (2015)](https://mitp-content-server.mit.edu/books/content/sectbyfn/books_pres_0/9579/sicm_edition_2.zip/preface001.html): expressing mathematics as executable procedures exposes operations that informal notation can leave implicit. Sections 4.2 and 4.4 use that test to recover dependencies before transforming a relation. The timing test in §5.1 extends the question to the physical supply of an input.

Compared with polishing a symbolic answer alone, it can locate an unusable operation; its extra formalization is worthwhile only for the receiving question.

**What survives a changed computational direction?** Adapt the separation of equation models and generated computations in [ModelingToolkit's version-10 documentation](https://docs.sciml.ai/ModelingToolkit/v10.4/), alongside Ma et al.'s [2021 account](https://arxiv.org/abs/2103.05244). Section 4.4 retains relations while changing givens, unknowns or the obtaining procedure. This supports acausal modelling rather than making one assignment direction part of a physical law.

An adequate explicit formula remains cheaper for a small calculation (§5.1). Reopen the choice when several constraints must be solved together. Generating a procedure does not establish which physical solutions the use permits.

**When must observation be treated as an operation?** Adapt Khrennikov's [Contextual Measurement Model (2024), §§2.1–2.2](https://doi.org/10.1098/rsos.231953): the measurement procedure can change the context used by subsequent inferences. Section 4.3 therefore recovers that operation when it matters. The passive-observation account remains useful where its approximation is adequate. Section 5.3 supplies an elementary circuit construction of an interacting probe; broader physical interpretations need their own assumptions and observable consequences.

**Which sampling repair changes the physical inference?** **Adopt** NI's [sampling and aliasing account, “Sample Rate” and “Aliasing”](https://www.ni.com/en/shop/data-acquisition/measurement-fundamentals/analog-fundamentals/acquiring-an-analog-signal--bandwidth--nyquist-sampling-theorem-.html) for the acquisition constraint and input conditioning. Section 4.3 uses this for a whole band. For a restricted set of signals, §5.2 instead derives which extra sample suffices from the answers that must differ. That choice needs the signal model and the separation argument in §4.3. Compared with increasing numerical precision, changing acquisition can distinguish the physical cases. The instrument's bandwidth, filtering and timing remain part of that repair.

Reconsider the chosen repair when a physical theory, representation, computational method or executing technology supplies a better way to resolve the same disagreement. Compare the operation, consequence and conditions that let the receiving work use it.

