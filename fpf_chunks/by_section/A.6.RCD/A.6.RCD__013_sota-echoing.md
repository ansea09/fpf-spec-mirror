---
chunk_kind: "child"
pattern_id: "A.6.RCD"
pattern_title: "Relation Claim Derivation and Relation-Kind Admission"
section_id: "A.6.RCD:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.RCD/A.6.RCD__013_sota-echoing.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "A.6.RCD — Relation Claim Derivation and Relation-Kind Admission"
  - "A.6.RCD:11 — SoTA-Echoing"
line_start: 26099
line_end: 26112
dependencies:
  - "A.11"
  - "A.6.0"
  - "A.6.5"
  - "A.6.P"
  - "A.6.REL"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "E.24"
  - "E.24.UK"
  - "F.17"
  - "F.18"
  - "F.9"
  - "G.11"
  - "U.Signature"
keywords:
---

### A.6.RCD:11 - SoTA-Echoing

| Practice or source line | What this pattern uses | What it rejects or bounds |
| --- | --- | --- |
| W3C [OWL 2 Structural Specification](https://www.w3.org/TR/owl2-syntax/) and [Direct Semantics, Table 6](https://www.w3.org/TR/owl2-direct-semantics/) | Recover the direction of inverse properties and the shared individuals in a property chain (§4.2). A chain inclusion licenses the conclusion from a matching chain. | That inclusion alone does not license an inference from the conclusion to the existence of the intermediate individuals. Use the actual path definition for §5.3. |
| [Alloy language reference](https://alloytools.org/spec.html) relational restriction, transpose, join, product, union, difference, and closure | This mature explicit-operator substrate constrains 4.2 and the supply-chain reachability replay in 5.3, including direction, closure, zero-length, and cycle policy. | Alloy syntax is not a universal FPF constructor algebra and does not admit relation kinds; case 5.3's kind branch remains stopped until a direct subject practice supplies action-facing occurrence semantics and identity. |
| W3C [SPARQL 1.1 Query Language §§9, 18.4](https://www.w3.org/TR/sparql11-query/) | For a single directed link predicate, `*` allows zero steps and `+` requires at least one. This changes the initial states in §4.2. | A query can establish reachability in its graph. Check coverage before excluding a route outside that graph (§5.3). A result row supplies no identity rule for a relation occurrence. |
| [Playwright visual comparisons](https://playwright.dev/docs/test-snapshots) and Open Policy Agent [early exit](https://www.openpolicyagent.org/docs/policy-performance#early-exit-in-rule-evaluation) and [query explanations](https://www.openpolicyagent.org/docs/rest-api#explanations) | Playwright can save a reference image after successive captures agree. Trace how a baseline was selected. OPA can stop eligible searches once a binding matches. Trace the actual evaluation (§4.5a). | Reproducibility leaves conformity to an independent criterion open. Use the evaluator's own stopping rule. The order and first-failure rule in §5.6 are assumptions of that case. |
| Florio and Linnebo, [Introduction to Constructional Ontology](https://www.utwente.nl/en/eemcs/fois2024/resources/papers/florio-linnebo-introduction-to-constructional-ontology.pdf), 2024, and Borgo and Righetti, [Towards Applied Constructional Ontology](https://doi.org/10.3233/FAIA250480), 2025 | Their constructor, input, process, and output-identity distinctions are adapted as a discriminating probe for the occurrence-semantics gate in 4.6 and the primitive-candidate stop in 5.5: authors MUST state in the candidate's direct subject rule which construction is identity-bearing. | A construction description or inherited source category neither constitutes FPF work or a relation occurrence nor admits a relation kind; 5.5 remains stopped until the direct subject practice supplies its own obtaining and identity law. |
| Chris Partridge, [BORO Ontology](https://borosolutions.net/boro-ontology), C-FORS 2025 presentation; bounded extensional comparator | Its temporal-extent, recurrence, and ontology-evolution pressure is adapted for the occurrence-identity requirements in 4.6 and the primitive-candidate stop in 5.5: a temporal gap distinguishes repeated occurrences only when the direct subject rule adopts that discriminator. | FPF rejects universal 4D identity, unrestricted composition, and BORO category architecture. Reopen this bounded comparison if a later BORO edition or a direct FPF identity rule changes whether temporal extent is action-relevant for the 4.6/5.5 stop. |
| Almeida, Guizzardi, Sales, and Fonseca, [gUFO](https://arxiv.org/abs/2603.20948), 2026 preprint relation-reification comparison | Its differentiated relational-aspect and reification patterns stress the object boundary in 4.4 and the occurrence-identity and primitive-candidate stops in 4.6 and 5.5. | FPF adapts those distinctions for this comparison but rejects an OWL class, property, reifier, or imported category hierarchy as proof of obtaining or occurrence identity; the candidate remains stopped until its direct subject rule supplies both. |

Reopen these source-use decisions when a selected substrate changes its operator semantics, a newer practice invalidates one of the representation boundaries, or a direct FPF relation pattern supplies a more action-capable derivation or identity rule without worse ontology truth, reader use, or modeling cost.

