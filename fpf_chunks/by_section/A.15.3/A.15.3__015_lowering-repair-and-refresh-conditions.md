---
chunk_kind: "child"
pattern_id: "A.15.3"
pattern_title: "SlotFillingsPlanItem: Plan a Value for an Existing Declaration Member"
section_id: "A.15.3:12b"
section_title: "Lowering, repair, and refresh conditions"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.3/A.15.3__015_lowering-repair-and-refresh-conditions.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "A.15.3 — SlotFillingsPlanItem: Plan a Value for an Existing Declaration Member"
  - "A.15.3:12b — Lowering, repair, and refresh conditions"
line_start: 35383
line_end: 35391
dependencies:
  - "A.15.1"
  - "A.15.2"
  - "A.15.5"
  - "A.6.1"
  - "A.6.5"
  - "A.6.RCD"
  - "C.2.1"
  - "E.17"
  - "E.24.PUB"
  - "U.WorkPlan"
keywords:
  - "WorkPlan claim content"
  - "actual-use predicate"
  - "baseline replay"
  - "concrete RefKind and policy"
  - "direct owner"
  - "edition pin"
  - "exact declaration member"
  - "intended-performance designator"
  - "no actuality by plan"
  - "open-world omission"
  - "participant/argument/result meaning"
  - "positive planned designation"
  - "semantic cardinality"
---

### A.15.3:12b - Lowering, repair, and refresh conditions

Use ordinary A.15.2 plan content when no reusable declaration member is needed. For typed use, name any missing or unresolved planning information, including the intended-performance designator, declaration episteme or member designator; an operation argument or result also requires its operation designator. Recover that information so the row identifies the intended use and resolves to an existing declaration member. For the declaration, return `missing-governor` when the necessary member, defining pattern, meaning, designation rule, cardinality or actual-use predicate is undefined. For a required selection or comparison rule with no applicable definition, return `missing-governor` for that rule (§§4.2, 4.5). Do not replace that blocker with a generic slot-bearing description.

State prohibitions, exclusions, required absence, and completeness under their plan-constraint or negative-claim patterns instead of using omission or an empty filler. A later missing-filler, substitution, or variance result needs a comparison policy whose closure or negative criterion applies to the case facts.

Apply §4.6 to decide whether the selected declaration must change. Revise the WorkPlan ClaimGraph when its selected target member, planned value, intended-performance designator, condition, selection rule or relied-on declaration reference changes. If a C.2.1 identity discriminator changes, identify another WorkPlan episteme and relate it to the earlier one only when `EpistemeEditionRelation` obtains. Preserve the earlier WorkPlan reference already cited by work or another actual use. Refresh only a declaration, reference resolution, policy, or WorkPlan episteme whose changed resolution would alter the later decision; re-evaluate an actual-use change under its relation predicate or A.6.1 application predicate.


