---
chunk_kind: "child"
pattern_id: "A.6.1"
pattern_title: "U.Mechanism - Reusable Law-Governed Operation Declaration"
section_id: "A.6.1:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.1/A.6.1__012_sota-echoing.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.6.1 — U.Mechanism - Reusable Law-Governed Operation Declaration"
  - "A.6.1:11 — SoTA-Echoing"
line_start: 21094
line_end: 21102
dependencies:
  - "A.1"
  - "A.1.1"
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.19"
  - "A.2.6"
  - "A.22"
  - "A.22.CGUS"
  - "A.3.1"
  - "A.3.2"
  - "A.6.0"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "C.3"
  - "E.10"
  - "E.10.ARCH"
  - "E.20"
  - "E.24.PUB"
  - "F.18"
  - "F.9"
  - "G.11"
keywords:
  - "AdmissibilityConditions"
  - "LawSet"
  - "OperationAlgebra"
  - "U.Mechanism"
  - "application binding"
  - "operation application"
  - "operation declaration"
  - "realization"
---

### A.6.1:11 - SoTA-Echoing

| Source line | Source refs | Contribution and boundary | Effect in this pattern |
|---|---|---|---|
| What must a replacement preserve? | Satoshi Kura, ["On Complete Categorical Semantics for Effect Handlers"](https://arxiv.org/abs/2602.03275), 2026, Theorems 6.14 and 6.15. | **Adapt** the separation of equations and models. Both free models and continuation-passing semantics are available in the study. | In §§4.2 and 4.6 test the declared laws and admissions. Requiring the first implementation would exclude other realizations. The paper's completeness result concerns its calculus. |
| Does one allowance cover all arguments? | Kura, Gaboardi, Sekiyama, and Unno, ["A Category-Theoretic Framework for Dependent Effect Systems"](https://arxiv.org/abs/2601.14846), 2026, §6.1, Corollary 31. | **Adapt** the bound conditional on the argument values. A bound uniform over all values can overstate what a particular request needs. | In §4.2 keep dependencies through composition. Recheck after a change to the inputs or the set of possible calls. The program analysis supplies no measured times for §5.3. |
| What does the connector fix? | [Modelica 3.7, connection equations](https://specification.modelica.org/master/MLS.pdf#page=137) and JuliaHub, [Connectors and Networks](https://help.juliahub.com/dyad/stable/manual/language/connectors.html), “Every flow field needs a component equation”, and [One Model, Two Analyses](https://juliahub.com/blog/one-model-two-analyses-steady-state-sizing-transient-simulation). | **Adopt** signed balance with consistent port orientation and distinguish it from the component equations needed in §5.1. **Adapt** the comparison of equilibrium and transient analyses. | §4.2 tests which values the laws determine together. Recheck when the requested result changes. Flow balance does not supply a calculation order or a prediction of the assembled system’s performance. |
| Which effects end on exit? | Bosman, van den Berg, Tang, and Schrijvers, ["A Calculus for Scoped Effects and Handlers"](https://arxiv.org/abs/2304.09697), LMCS 20(4), 2024, §7.1, and Matache, Lindley, Moss, Staton, Wu, and Yang, ["Scoped Effects as Parameterized Algebraic Theories"](https://arxiv.org/abs/2402.03103), 2024, equations 32–34. | **Adapt** the distinction between work inside a scope and the continuation outside. Bosman et al. show a choice escaping its intended scope when work is deferred. | §§4.4 and 4.6 check what remains possible on exit. The extra check matters when forwarding, cancellation or delayed execution could change the effect. Use [A.6 §4.7](https://fpf.tools/A.6:4.7) for changing an interaction protocol. The work in §5.3 has its own timing rule. |

