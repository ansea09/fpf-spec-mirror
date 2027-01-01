---
chunk_kind: "child"
pattern_id: "C.16.MR"
pattern_title: "Construct a Measurement Relation"
section_id: "C.16.MR:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.MR/C.16.MR__012_sota-echoing.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.16.MR — Construct a Measurement Relation"
  - "C.16.MR:11 — SoTA-Echoing"
line_start: 67304
line_end: 67315
dependencies:
  - "A.3.3"
  - "B.5.FM"
  - "B.5.MPC.R"
  - "B.5.RC"
  - "C.11.DUA"
  - "C.16"
  - "C.26"
  - "C.26.1"
  - "C.29.2"
keywords:
---

### C.16.MR:11 - SoTA-Echoing

Use a direct calibration when it already connects the indication to the requested property over the needed range. In §5.1 the indicated 5 V answers the terminal question directly. Reconstructing the circuit gives 10 V open circuit and shows when a simpler bound suffices. In §5.2 a new procedure can change what even a perfectly calibrated result refers to.

[GUM-6:2020, §§7, 9-10](https://www.bipm.org/documents/20126/2071204/JCGM_GUM_6_2020.pdf) develops measurement models from a principle, empirical information and effects of implementation. **Adapt:** :4.2-:4.4 combine those contributions, locate an influence where it acts, and retain unknown effects when no useful correction is available. The guide concerns quantity measurement; the assessment and counter constructions here use their separately stated response and operation models.

[Dounas-Frazer and Lewandowski (2018), §2](https://arxiv.org/pdf/1805.10334), distinguishes the investigated phenomenon, measuring equipment and their models. **Adapt:** :4.1-:4.2 recover the measurement contribution, while :4.5 preserves the separate model and arrangement repairs. The source studies experimental physics education.

For §5.2 adapt the [Rogan–Gladen correction](https://pmc.ncbi.nlm.nih.gov/articles/PMC7619182/) for a binary classification. It uses sensitivity and specificity relative to a particular state. In [their account of Bayesian knowledge tracing, §2](https://arxiv.org/html/2401.09456#S2), Shchepakin, Sankaranarayanan and Zimmaro distinguish the probability of a correct response at a given level of proficiency from the probability of learning after feedback. In §§4.2 and 4.4 ask which state the rates describe before correcting for change. Applying a second correction when the first already covers learning would change the answer. Our count argument allows losses too and requires bounds on actual changes. The probabilistic models supply no such guarantees. The balance alone gives no rate of learning.

Track what the procedure changes in the subject and then how the instrument responds. In a circuit this separates loading from indication. In assessment it separates learning during a task from evidence about earlier ability. Use an adequate calibration directly. Reopen the relation when another interaction matters. Use specialist methods for calibration, uncertainty propagation and model identification.

