---
chunk_kind: "child"
pattern_id: "C.18"
pattern_title: "Open-Ended Search Archive and Front Stewardship"
section_id: "C.18:10"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.18/C.18__012_sota-echoing.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "C.18 — Open-Ended Search Archive and Front Stewardship"
  - "C.18:10 — SoTA-Echoing"
line_start: 65270
line_end: 65292
dependencies:
  - "A.15"
  - "A.19"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "C.16"
  - "C.19"
  - "C.30"
  - "C.36"
  - "C.40"
  - "E.18"
  - "E.18.1"
  - "E.23"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
  - "currentness"
  - "descriptors"
  - "exploration archive"
  - "generation history"
  - "lineage"
  - "non-dominated front"
  - "open-ended search"
  - "refresh"
  - "retained exploration value"
  - "telemetry"
---

### C.18:10 - SoTA-Echoing

The cited editions contribute different parts of archive and front practice. Retention value, current dominance and a claim of open-ended change keep separate grounds.

| Source and scope | Contribution | Use boundary |
| --- | --- | --- |
| [Danilov, *Introduction to the theory of choice and stable contracts*, I §1, (1)](https://www.mathnet.ru/eng/rm10231) | Consistency and substitutability let us select again from the selections made separately. | §4.4.6 derives both conditions from the permission to keep just the selection on every offer. Keeping some rejected candidates can still allow a reduction where that permission fails. |
| [Litvakov (1985), p. 127, Theorem 5, first row](https://www.mathnet.ru/eng/at6893) and [MathEconLib, Substitute hull](https://mathecon.dev/docs/MathEconLib/Choice/SubstituteHull.html) | Take the candidates chosen on some larger offer, including the offer itself. This gives the least enlargement under which rejection persists with additions. | To choose again from that stock by the original rule, §4.4.6 also asks what removing rejected candidates can change. |
| [Sfikas, Liapis and Yannakakis](https://arxiv.org/abs/2104.08781) and [Calamita et al.](https://arxiv.org/abs/2611.06522) | The first use offspring survival in parent selection. In the second study a predictor of retention gave no gain when used to bias parent sampling. | Recover the actual sampling policy (§4.3). Persistence alone cannot establish the value of an edit to another lineage. |
| [Dowson, Gandibleux and Kof, *MultiObjectiveAlgorithms.jl*, §1.1](https://optimization-online.org/wp-content/uploads/2025/07/MOAjuly2025.pdf) | Separates efficient decisions, their nondominated objective images and representative decisions for those images. | State which of these the receiving use requires and the eligible domain of the claim. |
| [Tamby and Vanderpooten, *Enumeration of the Nondominated Set of Multiobjective Discrete Optimization Problems*](https://doi.org/10.1287/ijoc.2020.0953) | Rules out regions that could otherwise contain further nondominated points. | A valid exclusion argument can establish completeness without individually testing every candidate. |
| [Papadias et al., *Progressive Skyline Computation in Database Systems*](https://home.cse.ust.hk/~raywong/comp5331/References/ProgressiveSkylineComputationInDatabaseSystems.pdf), §§3.4 and 4.6 | Incremental maintenance after withdrawal and the skyband of points dominated by at most *k* others. | Section 4.4.1 derives what a developer can keep for bounded withdrawals. A bound on suppliers lost need not bound the number of candidates lost by the same amount. |
| [Hendriks et al., *Interface Modeling for Quality and Resource Management*, Corollary 3.10](https://lmcs.episciences.org/7513/pdf#page=8) and [Ji et al., *Automating Thinning Theorem*, Theorem 3.7](https://arxiv.org/pdf/2202.12208#page=15) | Dominance preservation and thinning in dynamic programming. | Section 4.4.3 derives a bound for constructions sharing one input pool. The target is every output front member. |
| [Buneman, Khanna and Tan, *Why and Where*, §5.2](https://homepages.inf.ed.ac.uk/opb/papers/ICDT2001.pdf#page=10) and [Wei, *Tutorials on Advanced Optimization Methods*, Definition C.7](https://optimization-online.org/wp-content/uploads/2020/07/7907.pdf#page=108) | Minimal witnesses and two-stage minimax regret. | In §4.4.3 recover sufficient inputs for construction, then choose what to retain before learning the request. |
| [Nemesch et al., *A survey of exact and approximation algorithms for linear-parametric optimization problems*, §3.1](https://doi.org/10.1007/s10898-025-01512-6) and [Roijers, *Efficient Methods for Multi-Objective Decision-Theoretic Planning*, §2](https://roijers.info/pub/dcijcai15DMR.pdf#page=1) | The Eisner–Severance construction and coverage of linear preferences by a set of solutions. | Section 4.4.4 uses the remaining methods to measure loss and the original methods to design a package. Preserving every tied method needs an additional check. |
| [Yi et al., *Efficient Maintenance of Materialized Top-k Views*](https://cse.hkust.edu.hk/~yike/topk/icde03.pdf) and [Marek, *Satisfiability*, p. 85](https://www.cs.uky.edu/~marek/satslides.pdf#page=85) | Keep extra ranked entries for deletions. In dual Horn reasoning one can find the largest set satisfying the implications. | In §4.4.5 rank whole sources and remove one only when no solution can keep it. The loss bound here is deterministic. |
| Lin et al., *Quality-Diversity Optimization as Multi-Objective Optimization*, arXiv:2602.00478v1 (2026-01-31) | Treats QD/Q-front comparison through declared objective components and dominance. | Cell filling or popularity does not supply the comparator. Keep the front, archive, selected-set declaration and publication uses separate. |
| Qin et al., *A survey on Quality-Diversity optimization: Approaches, applications, and challenges*, *Swarm and Evolutionary Computation* 100:102240 (2026), DOI `10.1016/j.swevo.2025.102240`, `https://www.sciencedirect.com/science/article/pii/S2210650225003979` | Surveys approaches, applications, archive/diversity use and open challenges. | Its taxonomy does not replace the retention, comparison or generation relations. G.5 governs a selected-set declaration; E.17/E.24.PUB govern its publication when needed. |
| Batra et al., *Quality Diversity for Robot Learning: Limitations and Future Directions*, arXiv:2407.17515v1 (2024-07-09) | Makes retained exploration value, generalization pressure and archive limitations relevant beyond current dominance. | Bounded archive occupancy alone does not establish usefulness or open-ended evolution. State the retention basis and cite telemetry only when the claim relies on it. |
| Zhang et al., *Darwin Godel Machine*, arXiv:2505.22954v3 (2026-03-12) | Connects generated agents, archive lineage and empirically evaluated changes. | An archive or generated change does not establish improvement. Repeated evaluation and source-currentness questions use their own conditions. |
| Novikov et al., *AlphaEvolve*, arXiv:2506.13131v1 (2025-06-16) | Connects generated algorithm candidates to evaluation and retained search results. | Generated text remains distinct from its Method, evaluation result, selected set and performed Work. The next question determines the needed subject rule. |
| Taylor, [*Evolutionary Innovations and Where to Find Them*](https://arxiv.org/abs/1806.01883), 2019; Di Bona et al., [higher-order novelties](https://www.nature.com/articles/s41467-024-55115-y), 2025; Kalambokidis et al., [diversity and open-ended evolution](https://www.nature.com/articles/s44260-026-00072-4), 2026 | Distinguishes exploration, expansion and transformation through the generator, evaluator, building blocks, retention/reproduction and environment. | A taxonomy or high novelty value does not establish space change in a transferred case. Section 4.3a requires the earlier/candidate relation and evidence limit; causal production uses C.28. |

