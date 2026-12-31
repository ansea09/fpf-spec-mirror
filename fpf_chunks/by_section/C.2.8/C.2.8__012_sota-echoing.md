---
chunk_kind: "child"
pattern_id: "C.2.8"
pattern_title: "ExtractableStructuralInformation — Structure This Reader Can Recover"
section_id: "C.2.8:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.8/C.2.8__012_sota-echoing.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.2.8 — ExtractableStructuralInformation — Structure This Reader Can Recover"
  - "C.2.8:11 — SoTA-Echoing"
line_start: 62201
line_end: 62216
dependencies:
  - "A.17"
  - "A.18"
  - "A.2.2"
  - "A.6.3.NAR"
  - "C.16"
  - "C.2.1"
  - "C.2.4"
  - "C.29"
  - "C.33"
  - "E.17.EFP"
  - "E.23.CDI"
keywords:
  - "bounded observer"
  - "description comparison"
  - "epiplexity"
  - "extractable structure"
  - "reader preparation"
  - "reading budget"
  - "structural information"
---

### C.2.8:11 - SoTA-Echoing

**What can a bounded observer extract?** We adopt observer dependence and the distinction between structural amount and downstream value from [Finzi and colleagues, v2, Definitions 7–8](https://arxiv.org/pdf/2601.03220v2). Section 4.6 requires a correspondence to the selected relations. Their criterion chooses a program by total description length. Our question may concern just one dependency. Neither an accurate prediction nor a short program establishes its recovery by a human reader.

**What if a writer makes one relation easier to read?** We use [Grünwald’s account of MDL](https://homepages.cwi.nl/~pdg/book/book.html) to separate the costs of describing the model and the data given it. For a fixed question we instead adapt [Hewitt and colleagues, Definitions 1–3](https://arxiv.org/pdf/2109.09234#page=8) and [Appendix B.3](https://aclanthology.org/2021.emnlp-main.122.pdf#page=10) to compare prediction with and without the added input. In §§4.6 and 5.5 we derive which other questions compete for the same space and when combining fields makes the addition redundant. The choice changes if readers have other evidence or if their access changes.

For human explanation, current preparation-sensitive research supplies a different constraint. The 2025 expertise-reversal meta-analysis supports treating assistance and prior knowledge jointly, with variation by population and domain. For a reader comparison, state what the readers already knew and what assistance they received. Check how those two factors could have affected recovery together. The study supplies no ESI scale. [Tetzlaff et al.](https://doi.org/10.1016/j.learninstruc.2025.102142)

**When should help arrive?** [He, Fiorella and Lemons](https://link.springer.com/article/10.1007/s10648-025-09993-3) found a near-transfer advantage for attempting problems first in introductory biology and for instruction first in biochemistry. Neither experiment established a sequence advantage on its far-transfer test. We use this contrast in §4.5 to separate predictions for different tasks and preparations. The studies do not establish that prior knowledge alone caused the difference.

**Can the answer identify the strategy?** We adapt [de Schipper and colleagues](https://doi.org/10.1186/s40536-025-00259-6) on interpreting records from a mathematics task. Some groups of responses were difficult to interpret. In §4.5 compare the traces different strategies could have left. A shared trace can leave the choice unresolved even when the answer is right (§5.1).

**How much did the words tell the reader?** [Keenan and Betjemann](https://doi.org/10.1207/s1532799xssr1004_2) used questions without their passages to examine a reading test. [Webson and Pavlick](https://aclanthology.org/2022.naacl-main.167/) found that some language models could perform well with misleading prompts. We combine the comparison without the passage with changes to meaning and wording, adapting [Ribeiro et al.](https://aclanthology.org/2020.acl-main.442/) and [Kunievsky and Evans](https://proceedings.mlr.press/v306/kunievsky26a.html) in §4.5. A reader can give the right answer from a familiar convention. Switching the convention in the text can reveal that reliance. The model studies supply ways to probe that dependence. Their results do not measure human readers. Reconsider the comparison if the task itself gives the rule away or if the two versions impose different demands besides the intended change.

At comparable effort, ordinary source-based reconstruction often answers which needed relation became available. Use it for that question. Honour any requirement for a coding estimate, repeated reading or transfer observation. For an optional check, compare what it could add to the finding, its grounds or the next action with its cost (§4.1). Reopen a model correspondence or empirical generalization when new evidence contradicts the qualified use.

