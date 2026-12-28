---
chunk_kind: "child"
pattern_id: "B.3.5"
pattern_title: "Assurance Grounding for Working-Model Relation Claims (CT2R-LOG)"
section_id: "B.3.5:7"
section_title: "Author Standard (at a glance)"
source_path: "FPF-Spec.md"
output_path: "by_section/B.3.5/B.3.5__009_author-standard-at-a-glance.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "B.3.5 — Assurance Grounding for Working-Model Relation Claims (CT2R-LOG)"
  - "B.3.5:7 — Author Standard (at a glance)"
line_start: 51353
line_end: 51364
dependencies:
  - "B.3"
  - "C.13"
  - "E.14"
keywords:
---

### B.3.5:7 - Author Standard (at a glance)

Begin with what the recipient must learn from the relation account.

1. **State or choose the relation.** Work from the question to the relevant participants, their relation and its conditions. Say, for example, “Impeller ComponentOf Pump” for an assembly claim, or “Vehicle 12 belongs to Fleet North under its registration rule” for an enrolment claim. Establish the asserted relation under its defining rule. For a broader conclusion, explain how the required assertions combine. When the supported readable claim completes the commission and the profile has not been elected, publish it directly.

2. **Attach `tv:groundedBy`** for each assertion covered by CT2R-LOG. Select the account by relation kind (§4, S‑3).
3. **Declare the selected `tv:validationMode`** for each such assertion.


> The public graph retains its relation vocabulary. For each assertion covered by the profile, a reviewer can follow the grounding reference to its construction account, argument or empirical evidence.

