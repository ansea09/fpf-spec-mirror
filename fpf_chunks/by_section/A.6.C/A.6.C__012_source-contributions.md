---
chunk_kind: "child"
pattern_id: "A.6.C"
pattern_title: "Contract Unpacking for Boundaries"
section_id: "A.6.C:11"
section_title: "Source contributions"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.C/A.6.C__012_source-contributions.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "A.6.C — Contract Unpacking for Boundaries"
  - "A.6.C:11 — Source contributions"
line_start: 18317
line_end: 18329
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
  - "MVPK no-new-semantics"
  - "OPTIONAL or authority-looking wording is ambiguous"
  - "atomic L/A/D/E rows"
  - "commitment or grant"
  - "dated Work"
  - "description and publication"
  - "four-question contract lens"
  - "gate"
  - "inside faces)"
  - "marking it informative does not settle the claim"
  - "obtaining versus representation"
  - "promise content"
  - "recommendation-as-duty or prohibition enters D. When MAY"
  - "retain it as bounded source wording with that uncertainty"
  - "separate result and evidence"
  - "speech-act Work"
  - "use the A6-AW-* choices in A.6.B §4.5. If its object or meaning remains unresolved"
---

### A.6.C:11 — Source contributions

The following sources contribute distinct disciplines to boundary interpretation.

* **Can we act on an acceptance after someone objects?** [Dietz and Mulder, *Enterprise Ontology*, second edition (2024), ch. 8, pp. 133, 136–140, 147, 151–153](https://doi.org/10.1007/978-3-031-53361-7_8) distinguish production from coordination, including tacit acts, and connect transactions through their contributions to an order. They compare the latest request with the promise and the latest declaration with the acceptance. The product accepted can differ from the one promised. They date the social production fact at acceptance and distinguish the period in which it operates. In §4.1 follow the actual terms through a substitution and into the rights the recipient can exercise (§5.5). A technical event may suffice under a local rule without a tacit human act. [Dietz, *The PSI Theory*, §2.6.4, Fig. 11](https://www.researchgate.net/publication/320298882_The_PSI_theory_-_understanding_human_collaboration) follows an attempt to revoke acceptance back to an earlier choice. Adapt that reasoning in §4.1 instead of relying on the last notice alone. Recheck which transactions depend on each result when terms or decisions change. The actual agreement determines whose assent matters and what follows (§§5.4–5.6).

* **How much may the missing party choose?** For composition of both contracts, §4.3.1 derives the weakest remaining specification using the refinement test of [Íncer Romeo et al., *Quotient for Assume-Guarantee Contracts*, §§2–3.1, Theorem 3.5](https://eskang.github.io/assets/papers/memocode18.pdf#page=3). In a restricted input/output language [Incer et al., *Pacti*, Theorem 4.2 and Algorithm 2](https://deepblue.lib.umich.edu/bitstream/handle/2027.42/198157/3704736.pdf?isAllowed=y&sequence=1#page=10) compute a refinement, which can suffice without preserving every choice. Adapt that distinction when interface variables change. Covering more situations or requiring a stronger result can secure the whole at the cost of excluding some implementations. Neither computation establishes an undertaking or what the supplier can know or do. For those, return to §§4.1, 4.3.1 and [A.6.RO §4.6](https://fpf.tools/A.6.RO:4.6). For the reporting options that can be offered together see [A.6.RO §§4.4–4.5](https://fpf.tools/A.6.RO:4.4).

* **Which alternatives may an implementer keep?** Adopt [RFC 2119 §§1–6](https://www.rfc-editor.org/rfc/rfc2119.html#section-1) and [RFC 8174 §2](https://www.rfc-editor.org/rfc/rfc8174.html#section-2) where BCP 14 governs (§§4.2, 4.4). Keep the interoperability requirement even for an optional feature. Check the convention again when translating a specification into an order. Neither typography nor an implementation option establishes a particular party’s duty (§5.2).
* **Which progress can the parties promise?** Adapt the distinction between enabled communication and a pending choice from [Hou, Yoshida and Kuhn, Definitions 3.10–11](https://mrg.cs.ox.ac.uk/publications/less_is_more_revisited_association_with_global_protocols_and_multiparty_sessions/main.pdf) in §4.3. Check assumptions again when changing the delivery model. A law about fair runs supplies neither a duty to implement it nor a verdict on a particular exchange (§5.3).
* **Who must finish the operation?** Adopt the distinction between declared effects and their handling ([A.6 §11](https://fpf.tools/A.6:11)). [OCaml 5.4 §§12.24.4–6](https://ocaml.org/manual/5.4/effects.html) illustrates why preventing a second resumption need not ensure completion. On changing handlers, recheck §4.3 against the promised result and the evidence for its delivery. The analogy establishes no acceptance condition.
* **What may a published explanation leave out?** Adapt the concern and viewpoint distinction of [ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74393.html) in §4.4. Changing the audience can change what must be shown. [A.6 §4.3](https://fpf.tools/A.6:4.3) separates constructing a description from testing conformance and comparing what its readers can infer. The FPF restrictions on introducing claims through a publication face are additional.

