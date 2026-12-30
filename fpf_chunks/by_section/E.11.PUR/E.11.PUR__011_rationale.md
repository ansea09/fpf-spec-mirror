---
chunk_kind: "child"
pattern_id: "E.11.PUR"
pattern_title: "Pattern-Use Applicability, Recommendation, and Coordination"
section_id: "E.11.PUR:10"
section_title: "Rationale"
source_path: "FPF-Spec.md"
output_path: "by_section/E.11.PUR/E.11.PUR__011_rationale.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "E.11.PUR — Pattern-Use Applicability, Recommendation, and Coordination"
  - "E.11.PUR:10 — Rationale"
line_start: 129403
line_end: 129414
dependencies:
  - "A.10"
  - "A.15"
  - "A.19"
  - "A.19.CPM"
  - "A.19.ECS"
  - "A.21"
  - "A.6.5"
  - "C.22.PFR"
  - "C.24"
  - "C.30"
  - "E.10.MOVE"
  - "E.11"
  - "E.11.PUA"
  - "E.18"
  - "E.18.1"
  - "G.11"
keywords:
---

### E.11.PUR:10 - Rationale

Applicability, recommendation, and coordination answer different questions. Applicability asks whether a candidate's conditions hold. Recommendation asks which applicable use best serves the current concern. Coordination asks how several candidate uses belong together. Keeping the questions separate prevents a familiar label or score from becoming an unexamined decision.

A set of candidate pattern uses can be unordered, partially ordered, or totally ordered. Only an applicable directed constraint justifies an edge.

A prerequisite-result edge can be established from the required content and selected supplier basis before the result exists. The actual result and its category-correct basis are required for current readiness, including through a reusable earlier result. A PUA closure finding makes that basis addressable when a named later reliance needs it.

When one use requires a result from another, show that dependency as soon as you can justify it under §4.4. Waiting until the dependent work could start would hide the need to arrange the first contribution. For instance, planners can allow time for the test that must supply a finding, even while the result is unknown. Uses with no such order can remain unordered.

Result reuse answers another question: whether an already obtained answer still serves the present concern. The direct result pattern supplies that comparison; A.10 supplies any later reliance account; and G.11 supplies currentness when it matters. Keeping those contributions separate avoids both duplicate work and a generic reuse relation that would hide why the result remains applicable.

