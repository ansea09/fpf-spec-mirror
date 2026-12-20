---
chunk_kind: "child"
pattern_id: "B.1.3"
pattern_title: "Knowledge Aggregation (Γ_epist): Synthesis and Target-Scheme Compilation"
section_id: "B.1.3:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.3/B.1.3__001_intro.md"
commit_sha: "ec1bd0cc4847a8e611ef8a69feb65b2bb674d0ec"
heading_path:
  - "B.1.3 — Knowledge Aggregation (Γ_epist): Synthesis and Target-Scheme Compilation"
  - "B.1.3:intro — Intro"
line_start: 44549
line_end: 44564
dependencies:
  - "A.1"
  - "A.10"
  - "A.12"
  - "A.14"
  - "A.15"
  - "A.15.1"
  - "A.15.PROD"
  - "A.6.1"
  - "A.7"
  - "B.1"
  - "B.1.1"
  - "B.1.2"
  - "B.1.4"
  - "B.1.6"
  - "B.2"
  - "B.3"
  - "C.11"
  - "C.19.2"
  - "C.2"
  - "C.2.1"
  - "E.17"
  - "E.24.PUB"
  - "F.9"
keywords:
---

## B.1.3 - Knowledge Aggregation (Γ_epist): Synthesis and Target-Scheme Compilation

> **Status:** Stable

**At a glance.** Combine claims and their grounds into one account. What will the recipient be able to conclude, and what could they reconsider if a source withdrew its finding?

**Use this when** a synthesis or its transfer to another reference scheme depends on how claims, models, datasets or arguments are combined. Keep the sources, mappings, conflicts, order and time qualifications open to inspection.

**Not this pattern when.** Use C.2.1 for episteme identity and edition continuity, A.14 for a proper temporal restriction of one unchanged episteme, A.15.1 for Work parts or occurrences, B.1.4 for a bounded aggregation of already recovered order or temporal relations, and B.3 for the assurance claim that consumes the aggregate.

**What changes in practice.** Identify the claim the recipient needs. Use a sufficient existing argument directly when asked for that conclusion. For a synthesis work back from it to the premises, sources and dependencies to combine. Give a justified calculation or a reasoned synthesis with its limits. For transfer, check which answers survive a change in the grounds (§4.5).

**Mereology and identity (A.14/C.2.1).** Use **ConstituentOf** for semantic parts. Measure a text or data split on its selected expression or carrier under C.2.1 and E.24.PUB; use **PortionOf** only when those measured entities independently meet A.14:5.1. Use `PhaseOf` only for a proper interval of one unchanged C.2.1 episteme. When a MethodDescription or document episteme's claim content, EntityOfConcern, or effective ReferenceScheme changes, identify another episteme and assert `EpistemeEditionRelation` only when its historical-continuation predicate obtains. Work segmentation uses A.15.1; no **ComponentOf** is used here.

> **Γ\_epist** composes epistemic holons into a single episteme. Preserve provenance and show how each contribution supports or limits the result. B.3 governs assurance calculations.

