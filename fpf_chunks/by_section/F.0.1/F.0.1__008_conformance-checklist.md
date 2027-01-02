---
chunk_kind: "child"
pattern_id: "F.0.1"
pattern_title: "Source-Local Meaning Recovery"
section_id: "F.0.1:7"
section_title: "Conformance Checklist"
source_path: "FPF-Spec.md"
output_path: "by_section/F.0.1/F.0.1__008_conformance-checklist.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.0.1 — Source-Local Meaning Recovery"
  - "F.0.1:7 — Conformance Checklist"
line_start: 148085
line_end: 148105
dependencies:
  - "E.10"
  - "E.10.D1"
  - "F.0.2"
  - "F.1"
  - "F.17"
  - "F.18"
  - "F.9"
keywords:
  - "actual cross-local relation"
  - "exact source and edition"
  - "local expression"
  - "optional durable address"
  - "source-local meaning"
  - "troubling word use"
---

### F.0.1:7 - Conformance Checklist

#### F.0.1:7.1 - Static checks

- **SCR-F01 (Recoverable source).** Every load-bearing local meaning identifies the exact source, edition, and passage directly or through an unambiguous scoped reference.
- **SCR-F02 (Plain first result).** The passage supports the stated reading, with unresolved alternatives where relevant. Where the passage supplies a premise for a further conclusion, its contribution to that conclusion is identifiable.
- **SCR-F03 (Conditional cell).** A `SchemeSenseCell` appears only for a named reuse, claim, receiver, or relation need and keeps ReferenceScheme, LocalExpression, and LocalSenseClaim distinct.
- **SCR-F04 (Separate support).** A `LocalSenseBasisRelation` is asserted only when current; source identification, reliance, and assurance are not inferred from it.
- **SCR-F05 (No string identity).** Shared wording, family, score, or row does not establish a relation between local senses.
- **SCR-F06 (Explicit relation and use).** Every claimed cross-local relation uses exact F.17 endpoints and the applicable F.9 relation profile. For a proposed use, check what the evidence supports (F.9 §4.2). If the grounds settle the question, a separate C.2.1 claim affirms or denies that the Bridge suits the proposed action in this direction under the stated rule and tolerated loss. Leave suitability open when neither judgement is warranted.
- **SCR-F07 (Temporal honesty).** Designed descriptions and performed occurrences remain distinct wherever the source fixes that difference.
- **SCR-F08 (No subject capture).** The local gloss does not redefine the subject's behaviour, deontics, measurement, kind, proof, or work rules.

#### F.0.1:7.2 - Regression and evolution checks

- **RSCR-F01 (Affected edition change).** A changed edition or passage reopens only local claims and later uses that relied on the changed content.
- **RSCR-F02 (Endpoint change).** A changed cell claim or stance triggers recheck of relations and uses that cite that endpoint.
- **RSCR-F03 (Composition guard).** A relation chain alone establishes neither a direct endpoint relation nor unrestricted substitution.
- **RSCR-F04 (Source-cut relevance).** Reopen F.1 only when the receiving question or use, a relied source role, known rival, counterexample, or transfer limit changes.
- **RSCR-F05 (Historical recovery).** An old Context-shaped artifact is recovered only for a current reliance; missing values return as exact unresolved inputs.

