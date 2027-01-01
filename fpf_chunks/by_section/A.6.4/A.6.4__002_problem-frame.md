---
chunk_kind: "child"
pattern_id: "A.6.4"
pattern_title: "EntityOfConcern Retargeting: Judge a Bounded Use Across Different Entities"
section_id: "A.6.4:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.4/A.6.4__002_problem-frame.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.4 — EntityOfConcern Retargeting: Judge a Bounded Use Across Different Entities"
  - "A.6.4:1 — Problem frame"
line_start: 24694
line_end: 24705
dependencies:
  - "A.10"
  - "A.15"
  - "A.20"
  - "A.6.0"
  - "A.6.1"
  - "A.6.2"
  - "A.6.3"
  - "A.6.3.RT"
  - "A.6.5"
  - "A.7"
  - "B.3"
  - "C.2"
  - "C.2.1"
  - "C.29"
  - "C.29.PO"
  - "C.3"
  - "E.10.D2"
  - "E.17"
  - "E.24.PUB"
  - "F.9"
keywords:
---

### A.6.4:1 - Problem frame

**What does the receiving claim concern?** For each claim, trace its terms to what it describes (C.2.1). Could the property, question or notation change while that subject stayed the same? Compare the following cases.

* **Cabinet and routing structure.** Tests of a physical cabinet can support a claim about using a particular functional structure without establishing that the cabinet realizes it (§5). To rely on `Realises(Cab-7, Route-A)`, establish that relation under its own conditions.
* **Signal and spectrum.** A technician may examine one signal in two representations or compare two spectra as objects in their own right. The same Fourier calculation can serve either purpose (§5).
* **Observations and fitted model.** A dataset and a learned model can be different entities. Fit and held-out tests can support prediction for some uses even though individual observations and unmodelled distinctions are lost. Fitting the model is a separate activity.

In each case identify the entities independently (C.2.1). Then ask what the transfer would entitle you to do.

A domain relation, mathematical transform or F.9 Bridge supplies only what its own conditions establish.

