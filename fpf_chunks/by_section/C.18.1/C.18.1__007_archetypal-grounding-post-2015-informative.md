---
chunk_kind: "child"
pattern_id: "C.18.1"
pattern_title: "Scaling‑Law Lens Binding (SLL)"
section_id: "C.18.1:9"
section_title: "Archetypal Grounding (post-2015; informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.18.1/C.18.1__007_archetypal-grounding-post-2015-informative.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.18.1 — Scaling‑Law Lens Binding (SLL)"
  - "C.18.1:9 — Archetypal Grounding (post-2015; informative)"
line_start: 69644
line_end: 69655
dependencies:
  - "C.16"
  - "C.17"
  - "C.18"
  - "C.19"
  - "G.10"
  - "G.5"
  - "G.9"
keywords:
  - "DoE (design‑of‑experiments)"
  - "Scale Variables (S)"
  - "ScaleWindow"
  - "UNM/NormalizationMethod‑based mapping"
  - "compute‑elasticity"
  - "data‑elasticity"
  - "diminishing returns"
  - "elasticity class"
  - "iso‑scale parity"
  - "knee"
  - "knee detection"
  - "probe uncertainty"
  - "resolution‑elasticity"
  - "scale variables (S)"
  - "scale‑probe"
  - "scaling law"
  - "segmented regression"
---

### C.18.1:9 - Archetypal Grounding (post-2015; informative)

Which comparison do the allocations support (§4.4)?

* **LLM training.** Two runs under the same compute limit can allocate it differently between model size and the amount of data processed. Comparing the results can inform that allocation. For an empirical claim about increasing the compute limit, compare performance at a second limit and recover the allocation used there. If only some components run on each request, distinguish total capacity from computation per request. For a claim about use of the trained model, include inference and any retrieval costs on the same basis.
* **RL/Planning.** A controller can spend more time anticipating the effect of its own actions and leave less time to act (C.43 §4.1.1). Measure the effect by the same decision deadline. Give the earlier observations and later actions that each computation budget permits under the same operating constraints.
* **QD/OEE.** To compare the coverage of two retained candidate sets, assign their candidates to the same behavior descriptors, ranges and grid. Merging two cells can change the fraction occupied while all candidates stay the same. For a claim about every cell visited during each run, use the visit records or establish that the retained sets preserve those visits on the chosen grid.

**Constructed classification case.** A matched-probe account supports unchanged performance across the declared resource window, with uncertainty small enough for the comparison's stated tolerance. Report `flat`; the absence of a knee does not turn it into `rising`. In a second account, the uncertainty still permits both an increase and a decrease that would matter to the choice. Leave `χ` unassigned and retain that limitation. A supported monotone increase without a confirmed slope drop can instead support `rising`. These supplied accounts illustrate classification and its limit; they are not empirical scaling results.

**Constructed bounded-error knee.** At resource counts `1, 2, 3`, deterministic throughputs are `10, 18, 19`, each with absolute error at most `0.1`, under the same tested conditions and admissible linear scales. The first adjacent slope is in `[7.8, 8.2]`; the second is in `[0.8, 1.2]`. Both rises are positive and the slope drop is in `[6.6, 7.4]`. A declared drop threshold of `5` is therefore exceeded throughout these bounds, supporting a knee over these three probe counts. No interpolation beyond the admitted counts is claimed. If wider error bounds admit a drop of `5` or less, this knee conclusion is no longer established; use only the behavior class still supported by those observations and bounds.

