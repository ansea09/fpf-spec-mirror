---
chunk_kind: "child"
pattern_id: "E.10.D2"
pattern_title: "EntityOfConcern, Description Episteme, and Specification-Use Discipline"
section_id: "E.10.D2:5"
section_title: "Naming discipline"
source_path: "FPF-Spec.md"
output_path: "by_section/E.10.D2/E.10.D2__006_naming-discipline.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "E.10.D2 — EntityOfConcern, Description Episteme, and Specification-Use Discipline"
  - "E.10.D2:5 — Naming discipline"
line_start: 126975
line_end: 126990
dependencies:
  - "A.7"
  - "C.2.1"
  - "C.2.3"
  - "E.10.D1"
  - "F.15"
  - "F.4"
  - "F.5"
  - "F.8"
  - "F.9"
keywords:
  - "DescriptionContext (legacy cue)"
  - "EntityOfConcern"
  - "checkable claims"
  - "description episteme"
  - "harness"
  - "publication"
  - "representation"
  - "specification use"
  - "viewpoint"
---

### E.10.D2:5 - Naming discipline

**Default suffix.** Use `...Description` when naming a description episteme for a practitioner-facing use.

**Reserved suffix.** Use `...Spec` only when the specification-use conditions above obtain. Do not use it as a synonym for detailed, official, approved, formal-looking, or stored in a schema.

**Entity names.** Name the EntityOfConcern by its independently governed kind and identity: one exact local system-role kind, `Method`, `System`, `ArchitectureRelation`, `Characteristic`, `PromiseContent`, `Work`, `Episteme`, or another exact kind. Append `Description`, `Spec`, `View`, `Publication`, `Form`, `Carrier`, or `Representation` only when that neighboring object is what the name designates.

**Relation language.** Prefer the direct governing verb: a description carries claims about an entity; a publication occurrence makes an edition available; a carrier bears a particular expression; a representation corresponds under a scheme; evidence supports an assertion; an admitted system performs work. Do not turn those verbs into one generic description link.

**Ambiguous role language.** When source wording says that a description, source, standard, clause, evidence item, publication, dashboard, or view “has a role,” identify its actual use, for example as evidence, a source, a standard, a publication, assurance or grounds for a gate decision. For a clause, establish what it states and how someone uses it. A proposed test can guide a trial. If a party is said to be bound, identify the agreement, rule or act that makes the clause apply to them (§4.1.3). For a claimed Work use, name the exact premise, governed reference, decision-use relation, or A.6.1 operation-argument binding and its actual participants.

For a missing relation, try a supported combination under A.6.RCD §4.7. Return `missing-governor` for a predicate or distinction still without a rule. Do not assume a general description-to-Work relation.

Open one exact occurrence of a directly declared `U.SystemRoleAssignment` species only when an independently admitted `U.System` is assigned to one exact local system-role kind for the bounded work; an acting holon is eligible only after that exact entity has independently passed `U.System` admission for this claim.

