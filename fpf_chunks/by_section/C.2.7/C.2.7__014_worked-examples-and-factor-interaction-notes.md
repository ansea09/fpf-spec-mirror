---
chunk_kind: "child"
pattern_id: "C.2.7"
pattern_title: "LanguageStateRepresentationFactorBundle — How Is the Representation Organized?"
section_id: "C.2.7:13"
section_title: "Worked Examples and Factor Interaction Notes"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.7/C.2.7__014_worked-examples-and-factor-interaction-notes.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.2.7 — LanguageStateRepresentationFactorBundle — How Is the Representation Organized?"
  - "C.2.7:13 — Worked Examples and Factor Interaction Notes"
line_start: 62164
line_end: 62174
dependencies:
  - "A.16"
  - "A.16.0"
  - "A.16.1"
  - "A.18"
  - "A.19"
  - "B.4.1"
  - "B.5.2.0"
  - "C.2.2a"
  - "C.2.6"
  - "C.2.8"
  - "C.2.LS"
  - "F.9"
  - "F.9.1"
keywords:
  - "factor bundle"
  - "locality"
  - "representation factors"
  - "representation organization"
  - "sparsity"
  - "symbolicity"
---

### C.2.7:13 - Worked Examples and Factor Interaction Notes

#### C.2.7:13.1 - Distributed but explicit
The pair code in §5 distributes the identity of the complete state across the two active positions. Together they identify one of 28 states. Knowing only that a particular light is on leaves seven possible partners. If the sender always reports the lower address, receiving 7 identifies the pair (§5). Publishing its unit order and complete decoding rule can make its interpretation highly articulated without changing the code's locality. A symbolic wrapper with an unspecified decoder would leave that interpretation unresolved.

#### C.2.7:13.2 - Symbolic but still low-articulation
A shift card tells the dispatcher to send the alert to `R2`. Two crew lists use that code, one for North and one for West. The symbol is legible on the card. To direct the call, the dispatcher needs the list in force for this shift and its entry for `R2`.

#### C.2.7:13.3 - Mixed representation publication
An operator decision aid may display alert codes beside text explaining a back-end model. Assess the alert code, the text and the model-side code on their stated units. A text summary of a distributed model does not inherit the model's distribution merely by describing it. If one bundle reports several components, identify which readings concern which component.

