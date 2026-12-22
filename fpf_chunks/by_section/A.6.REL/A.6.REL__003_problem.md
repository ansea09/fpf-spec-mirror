---
chunk_kind: "child"
pattern_id: "A.6.REL"
pattern_title: "Relation Obtaining and Individuation: Distinguish Occurrences When Needed"
section_id: "A.6.REL:2"
section_title: "Problem"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.REL/A.6.REL__003_problem.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "A.6.REL — Relation Obtaining and Individuation: Distinguish Occurrences When Needed"
  - "A.6.REL:2 — Problem"
line_start: 17553
line_end: 17570
dependencies:
  - "A.6.0"
  - "A.6.5"
  - "C.2.1"
  - "C.29"
  - "E.24"
  - "E.24.UK"
  - "F.18"
keywords:
---

### A.6.REL:2 - Problem

A report can establish that a relation held and leave open how often it held. A count can settle a decision while leaving open which occurrence a record refers to. When an engineering use does require a particular occurrence, check which of the following claims it needs. Their dependencies concern what warrants each claim. A project can collect the records in a different order.

1. The named participants satisfy the direct relation's predicate under the stated conditions. That establishes at least one occurrence. The direct identity rule determines what counts as the same occurrence.
2. The admitted relation kind falls under `U.Relation`. Its direct pattern states the participant meanings, obtaining condition and occurrence-identity rule. For reusable descriptions a compatible `RelationSignature` declares the corresponding SlotSpecs.
3. A system applies that identity rule to distinguish a particular occurrence for the receiving use. It produces a separate relation-occurrence description episteme only if the recipient needs one.
4. An identifier designates that distinguishable occurrence under a reference scheme.
5. The selected receiving object is either an episteme whose content designates that occurrence, another direct relation that has the occurrence as a participant, or an assertion episteme whose content states that one A.6.1 operation application binds the occurrence as its actual argument value under one named `ArgumentDeclaration`.

The later claim contents do not make the earlier relation obtain. Root `U.Relation` admission is a corpus ontology decision governed by `E.24.UK`. `A.6.REL` supplies the common occurrence discipline, while each direct relation pattern supplies the relation-specific participant meanings, obtaining condition, and occurrence-identity rule used as the admission witness. Project work does not repeat that classification decision.

A system performing explicit-individuation work applies the direct identity rule so one existing occurrence is recoverably distinguishable for the current use; that work neither creates the occurrence nor by itself requires a separate description episteme.

A system performing naming work may subsequently associate a designator with the occurrence, and a receiving episteme may subsequently contain a reference that designates it.

Relation-heavy work often begins from a table row, graph edge, identifier, or reified statement. An engineer can then mistake the represented row, edge, identifier, or reifier identity for world-side relation identity. Applying this method permits use of relation-occurrence identity without reversing representation and ontology and without forcing a relation-occurrence description episteme into every readable sentence.

