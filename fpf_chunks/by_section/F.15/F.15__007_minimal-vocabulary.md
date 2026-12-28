---
chunk_kind: "child"
pattern_id: "F.15"
pattern_title: "Static and Regression Conformance Harness for Naming and Semantic Unification"
section_id: "F.15:5"
section_title: "Minimal vocabulary"
source_path: "FPF-Spec.md"
output_path: "by_section/F.15/F.15__007_minimal-vocabulary.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "F.15 — Static and Regression Conformance Harness for Naming and Semantic Unification"
  - "F.15:5 — Minimal vocabulary"
line_start: 150056
line_end: 150067
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.2"
  - "A.2.1"
  - "A.2.5"
  - "A.2.6"
  - "A.2.7"
  - "A.22"
  - "A.6.1"
  - "A.6.5"
  - "B.3"
  - "B.3.4"
  - "C.2.1"
  - "E.10.D2"
  - "E.17"
  - "E.24.PUB"
  - "F.10"
  - "F.13"
  - "F.14"
  - "F.17"
  - "F.18"
  - "F.19"
  - "F.4"
  - "F.6"
  - "F.8"
  - "F.9"
  - "G.11"
keywords:
  - "Bridge"
  - "NameCard"
  - "RSCR"
  - "SCR"
  - "SchemeSenseCell"
  - "UnifiedTermRow"
  - "exact versions"
  - "finite naming slice"
  - "regression"
  - "result reuse"
  - "static conformance"
---

### F.15:5 - Minimal vocabulary

* **Finite harness scope** - an F.15-local by-value selection of exact current refs, versions, triggered rules, and one receiving use; not a U-kind, relation, evidence set, or selected Structure by default.
* **Static Conformance Rule (SCR)** - an F.15-local declared predicate over exact current inputs.
* **Regression and Stability Conformance Rule (RSCR)** - an F.15-local declared predicate over exact earlier/later inputs plus the continuity or change claim and receiving use.
* **Check application** - an actual A.6.1 operation application with exact rule and object bindings, when current.
* **Dated assessment Work** - a specific `U.Work` occurrence relevant to a performance claim. The team or system providing an assessment service can be the performer. For a claim about one examiner, identify that examiner's own work. Both use A.13 at the claimed scale and A.15.1 for the actual Work. F.6 supplies a further assignment-specific attribution when the use needs it.
* **Result claim** - one C.2.1 episteme for one exact rule application, scope version and use. Report `pass` when conformance follows, `fail` for a demonstrated violation, otherwise `undetermined`. Proving a required record absent can settle a documentation failure while performance remains open.
* **Witness** - an exact example, counterexample, invariant, trace, or edition note cited by the result claim; its presence is not the result or an evidence-use relation.
* **Conformance record** - an optional C.2.1 episteme that packages refs to the scope, applications/work, result claims, witnesses/evidence paths, non-admitted uses, and reopen conditions; it performs no check.
* **Changed member** - a change compared across two exact states of the selected scope (RSCR-F15-E1). An addition, retirement, split or expired basis may change what the reader can use.

