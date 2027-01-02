---
chunk_kind: "child"
pattern_id: "A.15.3"
pattern_title: "SlotFillingsPlanItem: Plan a Value for an Existing Declaration Member"
section_id: "A.15.3:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.3/A.15.3__001_intro.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.15.3 — SlotFillingsPlanItem: Plan a Value for an Existing Declaration Member"
  - "A.15.3:intro — Intro"
line_start: 35830
line_end: 35875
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

## A.15.3 - `SlotFillingsPlanItem`: Plan a Value for an Existing Declaration Member

> **Tech-name:** `SlotFillingsPlanItem`
> **Plain-name:** planned-filling plan item
> **Short code:** `SFPI`
> **Type:** WorkPlanning pattern
> **Status:** Stable
> **Normativity:** Normative unless explicitly marked informative

> **Builds on:** `C.2.1` episteme identity, `A.15.2 U.WorkPlan`, `A.6.5` relation-declaration SlotSpec discipline, `A.6.1` operation declarations, and the pattern that defines any other target member
> **Used by:** planners who need to record a future participant, operation argument, expected result or other value for a declared member


**At a glance.** Which participant, argument or expected result did the plan specify? What did it leave open? For ordinary planning use [A.15.2 §4.2](https://fpf.tools/A.15.2:4.2). If the plan specifies a value for an existing declaration member, such as the instrument argument of a measurement operation, use `SlotFillingsPlanItem`. Identify the member, record what you fixed in advance and say how to settle any remaining choice ([§4.2](https://fpf.tools/A.15.3:4.2)). When you need to know what happened, compare the plan with independent evidence of use ([§4.5](https://fpf.tools/A.15.3:4.5)). A field name, compatible type, Method phrase, form position or plan label alone establishes neither a declaration nor use.

**Use this when.** Use this pattern only when the choice points to a member already defined in a `RelationSignature`, an A.6.1 `OperationDeclaration`, or another declaration whose own pattern states both the member's meaning and the rule for its later actual use. If the plan merely says *use this method*, *reserve this resource*, or *meet this threshold* without reusing such a member, keep ordinary A.15.2 plan content.

**First useful object.** One `PlanItem` inside an identified `U.WorkPlan` with at least one row that names the intended future use, declaration episteme, declaration-local member, planned value or designation, and the conditions under which that choice applies. The row follows the member's designation rule and semantic cardinality; it does not redefine either.

**Working use order.**

1. Identify the `U.WorkPlan` episteme and the future performance being planned. Keep the WorkPlan's already identified present EntityOfConcern unchanged.
2. Open the declaration that will be used later and choose one member it defines. Verify that the declaration's own pattern states both what that member means and what must hold for actual use.
3. Record the declaration episteme, its local member designator, and the planned value or designation. Do not substitute a description, record, form field, or matching label.
4. Apply the member's ValueKind, designation rule, and semantic cardinality. Check rows for the same use together. Resolve conflicts before relying on the choice. For alternatives, identify what determines the selection and when. At each earlier decision, work out which action the selector can justify across all cases still alike to them. Establish the particular condition then if the rule requires it (§4.2). Pin editions where they matter. State prohibitions, exclusions, and completeness as separate plan claims; omission is not prohibition.
5. When a later question requires comparison, establish each claimed relation participant or operation binding independently. Identify a dated Work under A.15.1 only when that occurrence claim is needed. Compare actual with planned under the applicable policy, preserving the plan as the baseline.

**Ordinary use.** For a single choice one row may suffice. Give the declaration episteme, member designator, planned value or designation and any condition on its use. The declaration's own pattern must already define the member and its later actual-use rule.

**When a later decision depends on the choice.** Cite the exact rule and reference when coordination, replay, audit or readiness depends on them. Recover the member’s cardinality and required reference kind from its declaration. Include the conditions for choosing among alternatives, the relevant edition pins and the later comparison policy where they affect the decision.

**Stop condition.** Finish with one of these results.

1. The effective rows resolve to existing declaration members. Together they meet the ValueKind, designation, cardinality and condition rules for the use.
2. No reusable member is needed, so the choice stays ordinary A.15.2 plan content.
3. Typed reuse is needed but the member, its meaning, its actual-use rule, or the pattern that defines them is missing; return `missing-governor` for that planned use.
4. Required planning information is missing or unresolved; name what must be recovered (§12b). Reject or revise an incompatible choice.

Do not invent a SlotSpec, wrapper declaration, generic field, or actual-use relation here.

**What goes wrong if missed.** A plan silently turns method prose or a schema field into a slot, treats type compatibility as planned or actual participation, treats omission or an empty filler as a prohibition, or later edits the baseline to match what happened.

**What this buys.** You can tell what the plan settled, what remained open and, given evidence of actual use, where it differed from the plan.

**Not this pattern when.** Use the declaration predicate and ClaimGraph located through `A.6.5`, `A.6.1`, or another declared-member source when defining the member; use A.15.2 for ordinary intended work without a planned filling; use A.15.1 for dated work; and use the applicable predicates for actual relation participation, operation bindings, methods, evidence, assurance, gates, acceptance, results, publication, or representation.

