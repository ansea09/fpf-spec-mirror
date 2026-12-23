---
chunk_kind: "child"
pattern_id: "A.6.C"
pattern_title: "Contract Unpacking for Boundaries"
section_id: "A.6.C:11"
section_title: "Source contributions"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.C/A.6.C__012_source-contributions.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "A.6.C — Contract Unpacking for Boundaries"
  - "A.6.C:11 — Source contributions"
line_start: 17498
line_end: 17510
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.2.3"
  - "A.2.8"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.6"
  - "A.6.B"
  - "A.6.C"
  - "A.6.P"
  - "A.7"
  - "B.3"
  - "E.10"
  - "E.17"
  - "F.12"
  - "F.18"
  - "U.Commitment"
  - "U.PromiseContent"
  - "U.SpeechAct"
  - "U.Work"
keywords:
  - "A.6.B separately classifies the claim"
  - "MVPK no-new-semantics"
  - "OPTIONAL or authority-looking wording is ambiguous"
  - "atomic L/A/D/E rows"
  - "commitment or grant"
  - "dated Work"
  - "description and publication"
  - "four-question contract lens"
  - "gate"
  - "marking it informative does not settle the claim"
  - "obtaining versus representation"
  - "promise content"
  - "recommendation-as-duty or prohibition enters D. When MAY"
  - "retain it as bounded source wording with that uncertainty"
  - "separate result and evidence"
  - "speech-act Work"
  - "the visible keyword alone does not establish its object or whether an individual relation obtains"
  - "use the A6-AW-* choices in A.6.B §4.5. If its object or meaning remains unresolved"
---

### A.6.C:11 — Source contributions

The following sources contribute distinct disciplines to boundary interpretation.

* Dietz and Mulder distinguish production from the acts that request, promise, declare and accept a product. They connect several transactions for one order through the results each requires. In FPF, the terms governing a particular order determine what counts as its acceptance. [Enterprise Ontology, second edition, ch. 8, §§8.2.5–8.2.7](https://doi.org/10.1007/978-3-031-53361-7_8)

* [Íncer Romeo et al., *Quotient for Assume-Guarantee Contracts*, §3.1](https://eskang.github.io/assets/papers/memocode18.pdf) derive a specification for a missing component given a specification of the whole and of the part already supplied. In [*Pacti*, Algorithm 2](https://deepblue.lib.umich.edu/bitstream/handle/2027.42/198157/3704736.pdf?isAllowed=y&sequence=1#page=10), Incer et al. compute a refinement for input/output contracts. Section 4.3.1 takes the question of what one supplier can leave open and tests a finite set of reporting options against what the recipient can distinguish. The proof uses C.29.1 §4.4. Establishing a supplier's duty still requires the terms and acts in §4.1.

* **BCP 14 (RFC 2119 and RFC 8174)** supplies the interpretation of capitalized requirement keywords. A.6.B separately classifies the claim; the visible keyword alone does not establish its object or whether an individual relation obtains.
* **Behavioural and session types** describe typed interactions, including safety and progress properties. These support the distinction between model properties, admission conditions, implementer obligations and actual trace results.
* **Algebraic effects, handlers and effect systems** distinguish declared operations from their handling. This is a useful analogy for declaration versus actual application; a result, production, delivery, evidence use or acceptance requires its own relation.
* **ISO/IEC/IEEE 42010:2022 viewpoint discipline** supplies conventions for descriptions under viewpoints. E.17.0 tests a selected episteme's `U.View` conformance, while A.6.3 governs any separately claimed construction. A.6.C keeps the boundary claims traceable across ordinary E.17 publication faces.

