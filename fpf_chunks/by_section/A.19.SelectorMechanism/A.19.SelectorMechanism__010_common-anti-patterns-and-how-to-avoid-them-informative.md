---
chunk_kind: "child"
pattern_id: "A.19.SelectorMechanism"
pattern_title: "Selection Kernel"
section_id: "A.19.SelectorMechanism:8"
section_title: "Common Anti-Patterns and How to Avoid Them — informative"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.SelectorMechanism/A.19.SelectorMechanism__010_common-anti-patterns-and-how-to-avoid-them-informative.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.19.SelectorMechanism — Selection Kernel"
  - "A.19.SelectorMechanism:8 — Common Anti-Patterns and How to Avoid Them — informative"
line_start: 45245
line_end: 45258
dependencies:
  - "A.19.CHR"
  - "A.19.CN"
  - "A.19.CPM"
  - "A.19.ULSAM"
  - "A.19.USCM"
  - "A.6.0"
  - "A.6.1"
  - "C.22"
  - "E.18"
  - "G.0"
  - "G.5"
keywords:
  - "ComparisonResultSlot"
  - "SelectEligibility"
  - "SelectorMechanism"
  - "explicit criteria"
  - "finite basis of binary CPM applications"
  - "pass/degrade/abstain"
  - "required comparison coverage"
  - "selected candidate set"
  - "selection kernel"
---

### A.19.SelectorMechanism:8 - Common Anti-Patterns and How to Avoid Them — informative

| Misleading result | What to check |
| --- | --- |
| The selector authorizes deployment or writes a decision log. | Keep GateDecision and DecisionLog with their governing patterns. Recover SelectEligibility and the actual selection separately. |
| One winner every time, even for incomparable options | Locate the rule in CriteriaSlot. “Take the cheaper one” requires explicit criteria and an admissible comparison. |
| A summary score decides. | Obtain scores upstream. Compare under the declared rule. Use the returned relations for selection. Keep other summaries as reports. |
| A missing value passes. | Apply the declared restricted use or abstain. |
| Select computes comparisons, or one binary result stands for a batch. | Recover the upstream pair and producing application for every required result. Check coverage against the criteria. |
| A token union survives a change to the basis, pair, eligibility, predicate, scope, slices, plane, window or conditions. | For a new `Select` application, recheck the required pairs and their coverage. Reuse comparisons that still qualify. Obtain any missing required comparison or abstain (§4.1). |
| SelectionSlot includes replay data or telemetry. | Bind use conditions on the application. Preserve the selected set alone in the result. Govern publication and telemetry separately. |

---

