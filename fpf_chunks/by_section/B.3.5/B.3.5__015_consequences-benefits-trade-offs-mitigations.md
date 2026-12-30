---
chunk_kind: "child"
pattern_id: "B.3.5"
pattern_title: "Assurance Grounding for Working-Model Relation Claims (CT2R-LOG)"
section_id: "B.3.5:13"
section_title: "Consequences (benefits, trade-offs, mitigations)"
source_path: "FPF-Spec.md"
output_path: "by_section/B.3.5/B.3.5__015_consequences-benefits-trade-offs-mitigations.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "B.3.5 — Assurance Grounding for Working-Model Relation Claims (CT2R-LOG)"
  - "B.3.5:13 — Consequences (benefits, trade-offs, mitigations)"
line_start: 51619
line_end: 51632
dependencies:
  - "B.3"
  - "C.13"
  - "E.14"
keywords:
---

### B.3.5:13 - Consequences (benefits, trade-offs, mitigations)

**Benefits**

* **Readable claims.** Engineers can follow the relation without reconstructing every assurance argument. Reviewers can inspect the support for covered claims.
* **Distinct relation kinds.** One account can show collection belonging, parthood, Method composition and timing together. Each keeps its own grounds.
* **Mapping fit.** A lost distinction can limit or block a conclusion. Any quantitative effect needs a justified receiving model.

**Trade‑offs & mitigations**

* **Extra work for authors.** For each assertion covered by the elected profile, declare `validationMode` and supply the support its branch requires. For `axiomatic` support, link to a current C.13 account. Show which facts it reports and how the applicable rule warrants the relation.
* **Insufficient grounding for the receiving use.** An empirical or logical account can omit a premise or fail to satisfy the elected branch. Use B.3.3 to identify that gap and the worthwhile repair; retain sufficient support without demanding a more formal mode merely for its label.
* **Inspecting mapping limits costs effort.** Recover the correspondence, align units where lawful, and verify the links needed by the claim. Retain a qualitative limitation when no justified numerical reliability model is available.

