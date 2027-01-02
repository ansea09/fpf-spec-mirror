---
chunk_kind: "child"
pattern_id: "C.32"
pattern_title: "Architecture Candidate Synthesis"
section_id: "C.32:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32/C.32__012_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32 — Architecture Candidate Synthesis"
  - "C.32:11 — SoTA-Echoing"
line_start: 89098
line_end: 89125
dependencies:
  - "A.10"
  - "A.15"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.22"
  - "A.3.4"
  - "A.6.F"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.18"
  - "C.19"
  - "C.19.1"
  - "C.25"
  - "C.30"
  - "C.30.ASV"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.P"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.HCS"
  - "C.32.LCA"
  - "C.32.MLAO"
  - "C.32.MWA"
  - "C.32.P2S"
  - "C.32.PAD"
  - "E.18"
  - "E.22"
  - "E.23"
  - "G.5"
  - "U.Structure"
keywords:
  - "CandidateArchitecturePalette@Project"
  - "architecture candidate synthesis"
  - "architecture characteristics"
  - "retained alternatives"
  - "selected structures"
  - "trade-off front"
---

### C.32:11 - SoTA-Echoing

**When is another design worth developing?** Sensitivity and trade-off analysis can identify decisions that affect several results. Comparing the structures themselves can reveal alternatives hidden by similar scores. If the present design meets the need and the user needs no further choice, stop there. When every design tried so far depends on the same limiting connection, ask what could replace it. In §4 we take the extra step of constructing a different way to supply the contribution and following it through to the result in use. Compare the effort of doing that with what could change if the obstacle were removed. Return to this question when a constraint or the freedom of choice promised to the recipient changes. The studies of software below supply methods to try wherever the corresponding dependence can be established.

| Source to inspect | Source-use class and why it matters here | Transfer into C.32 | Blocked overread |
|---|---|---|---|
| Architecture synthesis and quality-attribute optimization: Di Pompeo and Tucci 2023 (`https://arxiv.org/abs/2301.07516`), [ATRAF, §5.1.4](https://arxiv.org/pdf/2505.00688#page=12) (2025), and current FPF `C.32.HCS`, `C.32.ACS`, `C.32.ACE`, `C.25`, `C.31`, `C.16` | **Research comparison and FPF guidance:** In ATRAF the analysis of a particular architecture (ATRAM, steps 6–7) locates decisions with a strong effect on one characteristic and then examines their effects on others. Multi-objective analysis can expose competing aims. | **Adapt.** [Trace the joint effects](https://fpf.tools/C.32:4) before assuming a trade-off. Make the relevant characteristics and Q-Bundle slots explicit, reusing criteria rows or constructing them through ACS when needed. Use ACE evaluation results as feedback under the rule for the receiving inference. | A user function, metric, benchmark, scalarized score, evaluation result, or apparent improvement is not architecture synthesis, comparison, project architecture decision, or improvement-cycle closure. |
| Mark Sh. Levin, [Towards Electronic Shopping of Composite Product](https://arxiv.org/pdf/1203.0648#page=4) (2012), p. 4 | **Adapt** Levin’s choice of one alternative per part with pairwise compatibility. His separate resource calculation also addresses a total limit. | In §4, step 4, look for a limit shared by several parts. To find one assembly, the tree construction can save a search through whole designs when the local lists are small. Otherwise try extending partial designs. | A tree of components alone does not guarantee a tree of restrictions. Recheck when we change what connects the parts. Use the project’s own criteria to compare the designs. |
| DSM, multiple-domain matrix, and DSM modularization research, including Jiang and Luo 2026 (`https://arxiv.org/abs/2604.28018`) | **Research comparison with DSM lineage:** modularization is useful, while LLM-based DSM work also exposes divergence between functional priors and structural objectives. | **Adapt:** use DSM or clustering as one candidate-generation and inspection source; recover selected structures, structural objective, and engineering semantics before treating the result as architecture-synthesis material. | A cohesive cluster, graph partition, or generated modularization is not architecture adequacy by itself. |
| FPF architecture kernel: `A.22`, `C.30`, `C.30.ASV`, `C.30.ILC`, `C.31`, `C.31.ASAP` | **FPF architecture basis:** obtaining architecture relations connect a described holon to selected structures for a named architecture question and use. | **Adopt:** ground the holon, synthesis question and intended use, then use domain and research contributions to construct the relevant structures and alternatives. Recover each proposed change, gain, loss and use condition as the candidate develops. | Diagrams, source expressions, software-system templates, and platform proposals remain source cues until the described holon, selected structures, architecture criteria, gain, loss, and pattern for the next question are recovered. |
| ISO 42010:2022 architecture-description standard (`https://www.iso.org/standard/74393.html`) | **The 2022 standard:** it distinguishes architecture, description, view, viewpoint, concern, correspondence, and model kind, while leaving architecture itself outside the standard's subject. | **Adopt narrowly:** treat architecture-description artifacts as source cues or description material until a candidate selected-structure change is recovered. | An architecture-description artifact or publication face is not a candidate architecture by itself. |
| Ford, Parsons, Kua, and Sadalage, `Building Evolutionary Architectures`, 2nd ed.; overview at `https://evolutionaryarchitecture.com/` and O'Reilly page `https://www.oreilly.com/library/view/building-evolutionary-architectures/9781492097532/` | **Practitioner comparison:** guided incremental change makes affected architecture characteristics and feedback visible. | **Adapt.** Recover what the fitness function measures and how. Use [C.32.ACE](https://fpf.tools/C.32.ACE:4) to evaluate the affected criteria. Use the result to identify alternatives worth developing. State when to return to the source. Check separately [which first steps can be reversed and what would remain](https://fpf.tools/C.32.MWA:4.3.1). | Evaluation results need a comparison, local-choice, or other preference-use assertion before they affect preference. They can start the next synthesis iteration when characteristic pressure changes and the feedback conditions in Solution 4 hold. |
| Shaw and Petre, `Design Spaces and How Software Designers Use Them` (`https://arxiv.org/abs/2407.18502`); Cortellessa, Diaz-Pace, Di Pompeo, Tucci, [Towards Assessing Spread in Sets of Software Architecture Designs](https://arxiv.org/abs/2402.19171) | Shaw and Petre contrast working with a provisional division and exploring how decisions depend on one another (pp. 2, 7). Cortellessa and colleagues compare how designs were generated. The range of scores alone can miss structural diversity. | **Adapt** both in §4. Search a fixed division when its choices suffice. If changing the division could open an alternative, ask which decisions the search treated as independent or already settled. Compare the connections in the designs themselves, including those with similar scores. | A Pareto front, score, spread indicator, or generated set does not select the architecture and does not replace architecture-space inspection. |
| MOSA and open-system engineering from `C.31.RSA` (`https://www.cto.mil/sea/mosa/`; `https://www.cto.mil/wp-content/uploads/2025/03/MOSA-Implementation-Guidebook-27Feb2025-Cleared.pdf`); product-line variability and product-platform practice from `C.31.RSA` and `C.31.ASAP` (`https://www.sei.cmu.edu/library/variability-in-software-product-lines/`; `https://arxiv.org/abs/2605.21353`; `https://link.springer.com/article/10.1007/s00163-023-00427-1`; `https://arxiv.org/abs/2510.11089`); information-hiding lineage carried by `C.31.RSA` | **Standards, practice comparison and information-hiding lineage:** the sources expose interface conformance, substitution, variability, extension, exception, assembly, and hidden-change pressures. | **Adapt as candidate prompts:** change the interface grammar, substitution policy, variation slot, evidence scope, exception boundary, or bearer only when the current architecture question needs it. | Before a candidate is preferred, use `C.31.RSA` for reusable-structure accounting, `C.31.ASAP` for scale preference, `A.6.M` for interface grammar, `C.16` for measurement, `A.19.CPM` for comparison, `G.5` for selected-set result declaration, and `C.11` for local choice, as applicable to the current claim. |
| TRIZ ideality, Ideal Final Result and patterns of technical evolution as historical prompts | A contribution may be available from an existing component, from a shared resource or from a carrier capable of several uses. | **Compare** sharing, keeping separate components and changing the interaction to dispense with the contribution. Check shared failures and what happens when both demands grow together. Where sharing would break a promise, which alternative preserves it? | Fewer components alone say little about behaviour at scale. Use [C.19.1 §7.1](https://fpf.tools/C.19.1:7.1) when relying on a scaling advantage or applying a declared preference for generality. |
| NAS survey line: Elsken, Metzen, and Hutter 2019 (`https://www.jmlr.org/papers/v20/18-598.html`); multi-objective differentiable NAS 2025 (`https://arxiv.org/abs/2402.18213`); hardware-aware NAS 2024 (`https://arxiv.org/abs/2404.12403`); Sutton's Bitter Lesson (`https://www.incompleteideas.net/IncIdeas/BitterLesson.html`) and scaling-law practice | **ML research and practice comparison:** functional graph search works under performance, resource, hardware, and transfer constraints. | **Adapt:** treat functional architecture as one selected structure and qualify bearer feasibility under the relevant module, deployment, resource, control, information and evidence conditions. Failed or unresolved feasibility can inform diagnosis and comparison; it does not make an option feasible for choice. | A neural cell graph, function graph, benchmark winner, or scale curve is not holonic architecture adequacy unless selected structures and bearers are recovered. |
| [Conway on design organizations](https://melconway.com/research/committees.html), [mirroring research](https://fpf.tools/C.32.CONWAY:11), [DORA on loosely coupled teams](https://dora.dev/capabilities/loosely-coupled-teams/) and [Team Topologies](https://teamtopologies.com/key-concepts) | Conway asks what the organization lets designers explore. DORA asks which design changes need outside approval as well as which services can be tested and deployed separately. A team may have both freedoms within an interface nobody can revise. | **Adapt** the design question in §4. Before ranking the proposals received, look for a division of the system that no group could develop alone. Could the groups reconsider an interface before fixing their designs? Compare changing how they work together with changing what the product requires of them. | Reopen the inquiry when a proposal falls between assignments or unexpected coordination suggests a dependency. Someone must still develop the design. Identify actual work, responsibility, ability to act and the means of deployment separately. |
| MAAD 2025 (`https://arxiv.org/abs/2507.21382`) and LLM-assisted ADD 2025 (`https://arxiv.org/abs/2506.22688`) | **Research comparison:** generated alternatives are practical, while the studies retain knowledge, trade-off, evaluation, and human-oversight limits. | **Adapt:** use AI outputs to widen candidate space, then recover source-side referent, selected structure, architecture-change kind, gain, loss, source-return condition, and pattern for the next question before palette admission. | A generated blueprint, evaluation report, benchmark, or agent consensus is not an authority relation for architecture adequacy, evidence sufficiency, assurance, gate passage, or decision. |

**Source-currentness boundary.** Use each source row only for the C.32 candidate-generation move that the row transfers. Recheck the row before using it again when:

- a named standard, guide, book edition, survey, or research line changes that move; or
- a receiving FPF pattern named in the row changes how it handles the source family.

If the project needs comparison, selection, selected-set result declaration, publication, local choice, decision, evidence, or assurance, leave C.32 and open the pattern for the next question.

Rows named as lineage, such as TRIZ ideality, information hiding, or mature DSM lineage, stay lineage until a current source relation is recovered.

