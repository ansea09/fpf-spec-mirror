---
chunk_kind: "child"
pattern_id: "C.16"
pattern_title: "Measurement & Metrics Characterization (MM‑CHR)"
section_id: "C.16:14.1"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16/C.16__017_sota-echoing.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "C.16 — Measurement & Metrics Characterization (MM‑CHR)"
  - "C.16:14.1 — SoTA-Echoing"
line_start: 65158
line_end: 65175
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.6.1"
  - "B.1.6"
  - "B.3"
  - "C.11"
  - "C.16.P"
  - "C.2.1"
  - "C.28"
  - "C.29"
  - "G.11"
  - "G.4"
  - "G.6"
keywords:
  - "C.2.1 result episteme"
  - "Characteristic"
  - "Level/Coordinate"
  - "Scale"
  - "Scale order"
  - "Unit"
  - "actual bindings"
  - "bounded later use"
  - "calibration"
  - "comparability"
  - "dated measurement work"
  - "indication-producing procedure"
  - "input/output quantities"
  - "measurand"
  - "measurement result"
  - "measurement subject"
  - "measurement-model construction"
  - "method"
  - "model"
  - "provenance"
  - "uncertainty"
---

### C.16:14.1 - SoTA-Echoing

These sources contribute different parts of measurement interpretation. Their quantity, model and observation concepts retain their source meanings; correspondence to an FPF concept requires F.9 only when the use depends on that semantic mapping.

| Source | Measurement contribution | Use boundary |
| --- | --- | --- |
| [JCGM 200:2012, VIM3, entry 2.9](https://jcgm.bipm.org/vim/en/2.9.html) | A measurement result comprises attributed values with the relevant information needed to interpret them. | An indication, raw output, actual subject state, diagnosis, verdict or decision has a different role in the measurement and its use. |
| [JCGM GUM-6:2020, *Developing and using measurement models*](https://doi.org/10.59161/JCGMGUM-6-2020) | Model construction and adequacy connect actual inputs, output quantity, assumptions, calibration, covariance and uncertainty propagation within a validity domain. | Model input/output roles are not universal Work relations. A formula does not establish performed measurement work; more provenance pointers do not reduce uncertainty. |
| [ISO 80000-1:2022, *Quantities and units — Part 1: General*](https://www.iso.org/standard/76921.html) and [ISO/IEC 25024:2015, *Measurement of data quality*](https://www.iso.org/standard/35749.html) | Quantity, unit and data-quality-measure definitions can supply the terms used by a measurement. | A standard label alone establishes neither Scale-compatible arithmetic nor comparability, acceptance or a C.16 result. |
| [QUDT 3.4.0, relations for units and quantity kinds](https://github.com/qudt/qudt-public-repo/releases/tag/v3.4.0) and the [QUDT catalogue](https://www.qudt.org/catalog/qudt-catalog.html) | Use identifiers for quantity kinds, units, dimensions and datatypes. For a conversion in §5.2, distinguish a unit used to measure a quantity kind from one classified under it. The broader association can be present in both cases. | A shared URI alone establishes neither the same measurand nor the validity of a conversion. A citation can retain the catalogue’s meaning. If the intended local sense differs, establish the correspondence. Check the Scale, model and calibration before comparing (§5.6). |
| [W3C/OGC SOSA/SSN Recommendation, 19 October 2017](https://www.w3.org/TR/2017/REC-vocab-ssn-20171019/), [first draft of the 2023 edition](https://www.w3.org/TR/2025/WD-vocab-ssn-2023-20250916/) and [4 December 2026 draft, §§5.3.4.2.13–14](https://www.w3.org/TR/2026/WD-vocab-ssn-2023-20261204/) | Use the observation and procedure descriptions for the subject and observed property. In §5.2 ask when the result applies. The December draft distinguishes that time from availability of the result and the end of execution. Check the meaning in the [edition used](https://www.w3.org/TR/vocab-ssn-2023/). | A draft has no force as a Recommendation. An [observation graph](https://www.w3.org/TR/vocab-ssn/) alone does not establish receipt by a particular user, FPF Work identity, actual bindings, a measurement result, its episteme or a later use. A correspondence claim needs its own basis. |

**Value and result distinctions.** [VIM3 entry 1.1](https://jcgm.bipm.org/vim/en/1.1.html), [entry 1.9](https://jcgm.bipm.org/vim/en/1.9.html) and [entry 1.27](https://jcgm.bipm.org/vim/en/1.27.html) distinguish a quantity, its adopted unit reference and a quantity-value scale; [entry 2.9](https://jcgm.bipm.org/vim/en/2.9.html) includes attributed values and the information needed to interpret a measurement result. The [measurand (entry 2.3)](https://jcgm.bipm.org/vim/en/2.3.html), [indication (entry 4.1)](https://jcgm.bipm.org/vim/en/4.1.html) and [resolution (entry 4.14)](https://jcgm.bipm.org/vim/en/4.14.html) locate three different questions in the measurement. FPF also uses nominal Scales and non-measurement evaluations; VIM terminology does not classify all such readings or admit an FPF kind. `ReadingContent` is the bounded FPF interface construction in :5.5.1.

**Constructing and revising the model.** GUM-6:2020, §§7, 9-10 and 12, supplies the distinction between the measurement principle, effects of implementation and adequacy for use. Section :5.3.1 turns that distinction into a construction and an ambiguity test. The circuit and assessment cases work this instruction using their stated subject models.

[Dounas-Frazer and Lewandowski (2018), §2](https://arxiv.org/pdf/1805.10334) distinguish models of the phenomenon and measurement equipment and allow revision of either model or either physical arrangement. C.16 adopts those different returns. In §5.3.1 the intended use governs the stopping decision. A sufficient interval can end the work. A consequential discrepancy can require further investigation. B.5 and C.11.DUA supply the wider inquiry and choice.

