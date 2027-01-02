---
chunk_kind: "child"
pattern_id: "F.7"
pattern_title: "Display Source-Local Comparisons in a Concept-Set Table"
section_id: "F.7:15"
section_title: "Acceptance tests"
source_path: "FPF-Spec.md"
output_path: "by_section/F.7/F.7__016_acceptance-tests.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.7 — Display Source-Local Comparisons in a Concept-Set Table"
  - "F.7:15 — Acceptance tests"
line_start: 151164
line_end: 151181
dependencies:
  - "A.6.9"
  - "B.3"
  - "C.16"
  - "E.10.D1"
  - "F.0.1"
  - "F.1"
  - "F.17"
  - "F.2"
  - "F.3"
  - "F.4"
  - "F.5"
  - "F.6"
  - "F.9"
keywords:
  - "comparison surface"
  - "direction"
  - "evidence"
  - "exact local claim"
  - "loss"
  - "obtaining relation"
  - "optional SchemeSenseCell"
  - "receiving use"
---

### F.7:15 - Acceptance tests

#### F.7:15.1 - Static conformance

* **SCR-F7-S01 (exact entries).** Every local entry identifies an exact claim or F.17 cell and its source and edition.
* **SCR-F7-S02 (no row-created fact).** No relation or permission is inferred from co-placement, label similarity, or layout.
* **SCR-F7-S03 (relation basis).** Every finding that a relation holds or fails cites its governing rule and evidence, with direction where relevant.
* **SCR-F7-S04 (receiving use).** The row states the practical use conclusion separately from the relation between the entries and gives the grounds for that use.
* **SCR-F7-S05 (loss disclosure).** Material limitations and counterexamples remain visible.
* **SCR-F7-S06 (parsimony).** Every extra entry changes the current comparison or use.

#### F.7:15.2 - Regression

* **RSCR-F7-E01 (relation drift).** A changed relation triggers re-evaluation of dependent use conclusions, not a global row score.
* **RSCR-F7-E02 (sense split).** A split local claim leaves no ambiguous cell reference.
* **RSCR-F7-E03 (use integrity).** Check each affected use. Do the row, the directions or a rule that consumes the row treat its label as permission beyond the stated conclusion? Trace what follows under the available conventions and remove any unsupported permission. To establish what a particular consumer did, examine the work in which they used the row.
* **RSCR-F7-E04 (no stealth growth).** New entries create no silent relation, closure, or widened use.

