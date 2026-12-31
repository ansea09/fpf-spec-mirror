---
chunk_kind: "child"
pattern_id: "B.1.3"
pattern_title: "Knowledge Aggregation (Γ_epist): Synthesis and Target-Scheme Compilation"
section_id: "B.1.3:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.3/B.1.3__001_intro.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.1.3 — Knowledge Aggregation (Γ_epist): Synthesis and Target-Scheme Compilation"
  - "B.1.3:intro — Intro"
line_start: 47484
line_end: 47499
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
  - "C.11.DUA"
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

**What changes in practice.** Start from what the recipient needs to establish. If the conclusion is still open, take a finding from one source. Try applying it to the subject and conditions in the question. What could make that answer wrong? Check those possibilities against the other findings (§§4.3–4.4). Use an existing argument directly if it settles that question in light of the evidence and no separate check is required. For a synthesis of evidence, work back to the premises, sources and dependencies to combine. State what they establish together and why. For transfer, check what survives a change of grounds (§4.5). To devise a method across schools use C.39.SMS. Use B.1.3 for the support that account needs.

**Mereology and identity (A.14/C.2.1).** Use **ConstituentOf** for semantic parts. Measure a text or data split on its selected expression or carrier under C.2.1 and E.24.PUB; use **PortionOf** only when those measured entities independently meet A.14:5.1. Use `PhaseOf` only for a proper interval of one unchanged C.2.1 episteme. When a MethodDescription or document episteme's claim content, EntityOfConcern, or effective ReferenceScheme changes, identify another episteme and assert `EpistemeEditionRelation` only when its historical-continuation predicate obtains. Work segmentation uses A.15.1; no **ComponentOf** is used here.

> **Γ\_epist** composes epistemic holons into a single episteme. Preserve provenance and show how each contribution supports or limits the result. B.3 governs assurance calculations.

