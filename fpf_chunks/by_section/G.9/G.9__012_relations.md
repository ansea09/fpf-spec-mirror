---
chunk_kind: "child"
pattern_id: "G.9"
pattern_title: "Parity and Benchmark Harness"
section_id: "G.9:10"
section_title: "Relations"
source_path: "FPF-Spec.md"
output_path: "by_section/G.9/G.9__012_relations.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.9 — Parity and Benchmark Harness"
  - "G.9:10 — Relations"
line_start: 161955
line_end: 161975
dependencies:
  - "A.19"
  - "A.2.6"
  - "A.21"
  - "C.18"
  - "C.19"
  - "C.21"
  - "C.22.1"
  - "C.23"
  - "C.27"
  - "C.28"
  - "E.10"
  - "E.17"
  - "E.18"
  - "E.5.2"
  - "F.15"
  - "F.17"
  - "F.9"
  - "G.0"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.Core"
  - "U.ClaimScope"
keywords:
  - "adaptation parity"
  - "benchmark plan"
  - "comparator pins"
  - "freshness windows"
  - "pairwise relations"
  - "parity harness"
  - "selection when commissioned"
---

### G.9:10 — Relations

**C.27 temporal-claim relation.**

- C.27 may flag: dynamic parity when a benchmark compares rate-change, rhythm change, recovery speed, intervention effect, effort budget, or dynamic outcome.
- This pattern keeps: baseline, freshness, comparator edition, effort/budget parity, bridge discipline, parity plan, parity report, and reproducible benchmark publication.
- A faster improvement can settle a comparison of observed rates while leaving the cause or the preferred method open. A `dyn2BenchmarkParityBlock?` in a source can supply inputs. Establish the comparison separately.
- For a dynamic comparison, recover the temporal claim (C.27), baseline, sampling and applicable adaptation, intervention or effort windows. Identify the measures and what must be common about effort or budget (§4.2). For a claim about the effect of an input, recover the grounds for that dependence. Resolve any local `dynOrderCompared`, `G9ParityPlanRef` and `G9ParityReportRef` against that claim, `ParityPlanRef` and the actual report, if any. Use G.5 for any requested selector result.

**C.29 mathematical-lens use relation.**

- C.29 may flag: parity or benchmark input whose comparator, distance, descriptor geometry, embedding, normalization, surrogate model, learned representation, parity measure, model-family label, or model-selection basis depends on a mathematical lens that changes the parity claim and is missing, under-specified, or overread.
- This pattern keeps: baseline set, freshness, comparator edition, normalization ids, bridge discipline, parity plan, parity report, and reproducible benchmark publication.
- The `C.29` mathematical-lens account is a cited input to parity. `G.9` governs the benchmark report and conclusion, and `G.5` governs any selector-facing output declaration. Parity-measure admissibility comes from the cited `CG‑Spec`/`MM‑CHR`.
- If the comparison lacks a suitable mathematical representation or calculation, start from the work being compared. Trace the proposed ranking or choice back to the property on which it depends. Use C.29 §4.1 to construct the correspondence and check what it permits. If someone draws a stronger conclusion than the calculation warrants, vary a feature of the work the model omits and check what follows. Cite the applicable `C.29` output for that use. It may be `NoMathLensUseNeeded`, `MathLensUse.LensCandidateNote`, `MathLensUse.OneLine`, `MathLensUse.MiniCard`, `MathLensUse.FullCard`, or `NeighborGoverningPatternNote`. Use the least costly adequate account for the requested conclusion and its required grounds. Use the full card when the comparison requires it.

**Builds on:** `G.Core`, `G.6`, `F.15`, `E.17`, `E.18`, `A.21`, `F.17`, `E.5.2`, `E.10`. Use `G.5` when the commission includes selection and `G.4` when the comparison consumes an acceptance rule.
**Publishes to:** **UTS** (plan/report ids), **G.11** (refresh wiring), **G.10** (shipping publication form; parity records are cited records).
**Uses:** **G.0**, **A.19**, `A.2.6` for exact `U.ClaimScope`, **F.9**, and `C.28` when parity compares causal methods or causal-use claims.
**Uses (optional, via Extensions):** **G.7**, **C.18 and C.19** (QD/OEE wiring), **C.23** (SoS‑LOG narration and failure‑policy pins).

