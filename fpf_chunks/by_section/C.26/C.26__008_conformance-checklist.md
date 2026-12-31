---
chunk_kind: "child"
pattern_id: "C.26"
pattern_title: "Quantum-Like Modeling Lens"
section_id: "C.26:7"
section_title: "Conformance Checklist"
source_path: "FPF-Spec.md"
output_path: "by_section/C.26/C.26__008_conformance-checklist.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.26 — Quantum-Like Modeling Lens"
  - "C.26:7 — Conformance Checklist"
line_start: 74645
line_end: 74664
dependencies:
  - "A.10"
  - "A.15"
  - "A.19"
  - "A.3"
  - "A.6"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.P"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.25"
  - "C.26.1"
  - "C.26.1-C.26.3"
  - "C.26.2"
  - "C.26.3"
  - "E.17"
  - "E.17.EFP"
  - "E.24.PUB"
  - "E.8"
  - "E.9"
  - "F.9"
keywords:
  - "QL-NQ"
  - "QL-lite"
  - "QQ equality"
  - "incompatible probes"
  - "instrument update"
  - "minimal admissible output"
  - "order effect"
  - "probe frame"
  - "quantum-like"
  - "source-loss coarsening"
  - "state export"
---

### C.26:7 - Conformance Checklist

| ID | Check |
| --- | --- |
| CC-C26.1 | The text names the ordinary FPF pattern before admitting QL wording. |
| CC-C26.2 | The text names the contextual-model obstruction, its assumptions and its consequence under the :4 activation test; a general probe, frame, export or coarsening effect alone is insufficient. |
| CC-C26.3 | The text states a practical representational payoff. |
| CC-C26.4 | The text states the minimal admissible output. |
| CC-C26.5 | The text states a local stop or neighboring-pattern handoff. |
| CC-C26.Order | For a claimed prediction across orders, identify what is held fixed, what the update implies for an observable outcome and whether selection or missing answers could account for the comparison. |
| CC-C26.6 | The text inherits `QL-NQ` and does not repeat global physical-quantum exclusions as local guidance. |
| CC-C26.7 | A representation shortcut identifies its source, retained and lost distinctions, and the use they support. Add a specific excluded use or return condition where it affects the receiving conclusion, its grounds or the action; a separate card is optional. |
| CC-C26.8 | A comparative speed, cost, compression or tractability claim states a comparable baseline, operation/resource basis, claimed gain, relevant loss/error conditions and support. A linearity claim states the operator or law that is linear; it does not by itself establish a performance advantage. |
| CC-C26.9 | The support matches the receiving claim and reliance described in :12b. A prediction, model-adoption, assurance or comparative-performance conclusion receives its needed account; a conditional explanation reused under the same assumptions retains its sufficient account. |
| CC-C26.12 | The claim's subject and necessary scheme, scope, probe/model and comparison conditions are recoverable. A claimed empirical-grounding relation uses C.2.1's coverage predicate; known nonobtaining and unresolved support are distinguished. Exact identity fields are included when the receiving use consumes them. |
| CC-C26.13 | Any viewpoint use has one `U.ViewpointRef` resolving to exact P; the evaluator, P, and the reference remain distinct. |
| CC-C26.14 | A positive QL use rests on a named contextual-model obstruction under its stated assumptions. An inconclusive examination preserves the unresolved premise; local outputs remain in their own algebras unless a justified comparison route exists. |
| CC-C26.15 | A `BoundedModelUseStructure` is selected independently for a named receiving use, and any subject crossing has its own exact direct governor and occurrence. |
| CC-C26-CAUSAL-EXIT | If the question under repair is intervention, counterfactual comparison, causal effect, causal fairness, causal policy, off-policy causal evaluation, or realizability of counterfactual-rung data, the text redirects the claim or question to `C.28` before retaining QL-lite or QL-NQ. |

