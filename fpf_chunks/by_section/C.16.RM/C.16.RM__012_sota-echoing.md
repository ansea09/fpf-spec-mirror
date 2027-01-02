---
chunk_kind: "child"
pattern_id: "C.16.RM"
pattern_title: "Repair a Measurement Model or Arrangement"
section_id: "C.16.RM:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.RM/C.16.RM__012_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.16.RM — Repair a Measurement Model or Arrangement"
  - "C.16.RM:11 — SoTA-Echoing"
line_start: 68310
line_end: 68323
dependencies:
  - "B.5.MPC.R"
  - "B.5.RR"
  - "C.11.DUA"
  - "C.16"
  - "C.16.IR"
  - "C.16.MR"
  - "C.28"
  - "C.29.2"
keywords:
---

### C.16.RM:11 - SoTA-Echoing

**Practice question and selected answer.** How should one change a measurement whose current model, calculation or arrangement fails the receiving question? Select a contribution-specific repair, compare what it would resolve, and stop at an adequate result. The alternatives are a known applicable correction, a more detailed model, or more observations under the unchanged procedure. An adequate known correction may save work. The selected comparison is useful when repetition preserves the defect or extra model detail adds an undetermined influence. In :5.1 the already available on/off contrast resolves the beam contribution; in :5.2 changing loading yields a sufficient bound without identifying every parameter. Changing equipment can cost more than calculation, so its value depends on availability and the wanted conclusion.

**Model and apparatus alternatives.** [Dounas-Frazer and Lewandowski (2018), §2 and §§4.1–4.3](https://arxiv.org/pdf/1805.10334) explain iterative comparison and revision of physical-system and measurement-system models and apparatus. Their optics cases distinguish controlling unwanted light, avoiding saturation and revising response models. In §§4.2–4.4 we adapt these alternatives to choose what to repair and under what conditions. The paper's educational investigations support these modeling moves in experimental physics. They leave open the effectiveness of the present cross-case Method.

**Adequacy and computational comparison.** [JCGM GUM-6:2020, §12](https://www.bipm.org/documents/20126/2071204/JCGM_GUM_6_2020.pdf) distinguishes comparisons with reference situations, computational tests using generated data, fit over the intended range and the adequacy of a simpler model. **Adapt** those distinctions in :4.2 and :4.5: select a comparison for the contribution and claim being repaired. Section :4.3 applies C.11.DUA to its attainable value and cost. The numerical cases are constructed demonstrations using the instrument laws and conditions stated in each case. This source supplies the comparison distinctions, not those instrument laws or performed observations.

**Choosing a measurement.** [Lenth (2015)](https://journal.r-project.org/articles/RJ-2015-016/), [“Theory of estimability”](https://journal.r-project.org/articles/RJ-2015-016/RJ-2015-016.pdf#page=4), gives the row-space criterion in a linear model. We adapt it in §4.3 to choose the coefficients of an extra reading while the observation is still possible. [NIST/SEMATECH §2.3.3.1.2](https://www.itl.nist.gov/div898/handbook/mpc/section3/mpc3312.htm) uses equally spaced observations and weights that cancel linear drift. We adapt that idea in §4.3. In §5.1 two possible settings both eliminate drift. Testing what the resulting errors can conceal selects one of them. Reopen that choice if the drift law, admissible errors or ability to switch changes.

**Can the reporting rule preserve the answer?** Section 4.3 adapts the absolute change filter in [OPC UA Part 4 §7.22.2](https://reference.opcfoundation.org/Core/Part4/v105/docs/7.22.2) for a single numerical sample with unchanged status, a trigger that includes changes of value and the filter set to `AbsoluteDeadband`. The reference is the last value put in the queue. Check [when the source updated](https://reference.opcfoundation.org/Core/Part4/v105/docs/5.13.1.2) and [what the queue retained](https://reference.opcfoundation.org/Core/Part4/v105/docs/5.13.1.5) before assuming the recipient has that value. The standard specifies the filter. We derive the settings that preserve a required distinction under the delivery assumptions in §4.3. Sending both the reference and the new reading lets the recipient make the comparison directly where time and access permit. Where only the current reading can be sent, even sending it every time can conceal what the recorder knew. Reconsider the comparison when the reference, timing or delivery conditions change.

Trace the influence through both the arrangement and the calculation. A change of model can recover a contribution already present in the readings. A change to the instrument may reveal it or destroy the last comparison that could separate it (§4.3). Reconsider the repair if a cheaper one suffices, the conditions change or a missing influence matters.

