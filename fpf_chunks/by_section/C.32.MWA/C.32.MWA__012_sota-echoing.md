---
chunk_kind: "child"
pattern_id: "C.32.MWA"
pattern_title: "Synthesize an Architecture Account of Methods and Their Use"
section_id: "C.32.MWA:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.MWA/C.32.MWA__012_sota-echoing.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.32.MWA — Synthesize an Architecture Account of Methods and Their Use"
  - "C.32.MWA:11 — SoTA-Echoing"
line_start: 91241
line_end: 91257
dependencies:
  - "A.13"
  - "A.15.1"
  - "A.22"
  - "A.3.1"
  - "B.1.5"
  - "B.2"
  - "C.17"
  - "C.18"
  - "C.30"
  - "C.30.AD"
  - "C.30.ILC"
  - "C.30.STRAT"
  - "C.32"
  - "C.32.MLAO"
  - "C.36"
  - "E.23.CDI"
  - "E.4.DPF"
  - "E.4.PFAD"
  - "F.6"
keywords:
---

### C.32.MWA:11 - SoTA-Echoing

When is a richer account worth the effort? Keep a sequence of steps if it settles the question. Where the same steps give different people different opportunities, trace the first choice that differs and the relations it depends on. Add another description only if it can change a conclusion or its grounds, reveal an otherwise missing choice or help a practitioner follow a connection they need to use the result.

| Source line | Contribution and limit | Decision and transfer into this pattern |
| --- | --- | --- |
| [ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74393.html), current architecture-description standard | Distinguishes the architecture of an entity from an architecture description and supports concerns, viewpoints, model kinds, and correspondences. It explicitly does not specify an architecting Method and is not a system or practice ontology. | **Adopt narrowly:** keep subject, architecture, description, view, and correspondence distinct. **Reject:** treating standard conformance or a view set as the practice architecture. |
| Grootenboer and Edwards-Groves, [*The Theory of Practice Architectures* (2024)](https://link.springer.com/book/10.1007/978-981-99-7350-7), and Olney and Wood, [learning-design practice study (2023)](https://doi.org/10.3389/feduc.2023.1291032) | Current practice-research line showing that professional practice is shaped across multiple sites and material-economic, cultural-discursive, and social-political arrangements. It challenges procedure-only accounts on empirical grounds, but its three media are one theory's selected structures rather than universal FPF kinds. | **Adopt** the comparison of sites in §4.1, step 4 (§5, terminology check). Ask what the participants can propose and agree on before inferring how a new practice might spread. **Adapt:** recover the Method, Work, subject, description, capability/provider, and cultural relations needed by the case. **Reject:** importing the three media as a mandatory universal view set. |
| Alter, [*Work System Theory* (2013)](https://aisel.aisnet.org/jais/vol14/iss2/1/), established work-system line | Provides a practitioner-readable way to examine participants, activities, information, technologies, products/services, customers, environment, infrastructure, and strategy together rather than reducing work to IT or a process chart. Its fixed framework is valuable for recognition but does not distinguish every FPF Method, Work, description, capability, and cultural relation. | **Adapt** in §4.1, steps 1–4: start from useful Work and its result and look beyond one technical structure. **Reject:** treating the nine elements as a complete or mandatory practice ontology. |
| Bartolomei et al., [Engineering Systems Multiple-Domain Matrix (2012)](https://doi.org/10.1002/sys.20193), with DSM/DMM lineage | Organizes source-side node classes in diagonal blocks and relation types within and between those classes in off-diagonal blocks; it supports tagging, storing, retrieving, and analyzing engineering-system information. It is engineering-modeling lineage, not current authority for practice ontology, and its source categories are not universal FPF kinds. | **Adopt** for §4.1, steps 4–5: make the source-side class and relation type visible when several structures are compared. **Adapt:** show which links a practitioner can infer from the entries and where the underlying decisions or work may still differ. Use a matrix where practitioners can read the relevant connections from it. **Reject:** row alignment, matrix membership, or visual clustering as a world-side relation. |
| [Ralyté and Rolland on method assembly](https://cui.unige.ch/~ralyte/publications/CAISE01%28Ralyte-Rolland%29.pdf), [verification, validation and evaluation of modeling methods](https://doi.org/10.1007/s10270-025-01304-2) and [DBEmap](https://doi.org/10.1007/s10270-025-01335-9) | Assembly through products or integration where work overlaps. DBEmap §2.2.1 distinguishes condition, inclusion and feedback. Evaluation in use adds evidence. | In §4.3.1 **adapt** the choice between passing a product and working out a decision together. Check the grounds as well as the report. If objections can still be heard and answered, feedback alone need not bind the releases (§5.1). |
| [Baldwin and Clark on options in modular design](https://www.hbs.edu/ris/Publication%20Files/01-075_3a180fce-22c4-4d49-97ed-956e3bdbccc8.pdf#page=5) | Separate experiments can give a designer the choice of adopting an improvement. | §4.3.1 **adapts** that option to trials of methods. Compare choosing before and after the trial on the same terms (§5.1). An extra trial costs work even when rejected. If it uses up evidence or rules out the earlier method, revalue what is still possible. |
| [Ford et al., ch. 2, pp. 28–29](https://api.pageplace.de/preview/DT0400.9781492086864_A49444518/preview-9781492086864_A49444518.pdf#page=46), [Sangwan et al. on release planning](https://www.sei.cmu.edu/library/optimization-of-software-release-planning-considering-architectural-dependencies-cost-and-value/) and [rollback safety](https://d1.awsstatic.com/builderslibrary/pdfs/ensuring-rollback-safety-during-deployments.pdf#page=3) | The software quantum joins functional cohesion, static dependencies and synchronous coupling to independent deployment. Release planning trades early value against dependency and rework. A temporary arrangement can keep a transition reversible. | §4.3.1 **adapts** these distinctions. Separate installation can leave an immediate call for help. Preparing recipients first can cost an extra change but let them handle outstanding work after a return (§5.1). Check again if recipients or available support change. For the timing and cost of releases use [C.32.MWA.RL §4](https://fpf.tools/C.32.MWA.RL:4). |
| Current FPF `A.3.1`, `B.1.5`, `A.15.1`, `A.22`, `B.2`, `C.30`, `C.30.AD`, `C.30.ILC`, `C.32`, `C.32.MLAO`, and `C.36` | Supplies the maintained distinctions among Method, performed Work, selected-structure identity, whole reidentification, architecture, description, conflict, candidate synthesis, moved residual, and cultural change. | **Adopt and compose:** these patterns provide the tests used by the eight actions. C.32.MWA adds the obtaining/prospective discriminator, several-structure synthesis, conditional product comparison, and one readable result; it does not redefine the neighboring kinds or relations. |

Recheck these source uses when a newer applicable architecture-description standard, practice-architecture synthesis, work-system method, or multi-domain technique changes the practical move, or when unlike cases show that the eight actions no longer preserve a decision-relevant structure at proportional effort.

