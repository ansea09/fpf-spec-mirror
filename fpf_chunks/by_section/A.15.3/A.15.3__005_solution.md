---
chunk_kind: "child"
pattern_id: "A.15.3"
pattern_title: "SlotFillingsPlanItem: Plan a Value for an Existing Declaration Member"
section_id: "A.15.3:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.3/A.15.3__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.15.3 — SlotFillingsPlanItem: Plan a Value for an Existing Declaration Member"
  - "A.15.3:4 — Solution"
line_start: 35902
line_end: 36027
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

### A.15.3:4 - Solution

#### A.15.3:4.0 - Planned-filling content and its identity

`SlotFillingsPlanItem` is a content form inside one `U.WorkPlan` ClaimGraph. Its item and row designators have meaning only within that WorkPlan episteme.

C.2.1 and A.15.2 identify the WorkPlan episteme. Changing an identity-bearing row creates different WorkPlan claim content and therefore another WorkPlan episteme. The two are historical editions only if an `EpistemeEditionRelation` predicate obtains between them; a shared file, label, carrier, or revision order does not supply that continuity. A reference may point to the WorkPlan and this content component, but it gives the PlanItem no separate identity or edition rule.

In a **planned-filling claim** for this intended performance and under these conditions, name the planned participant or input, or state which result you expect the operation to return. A.15.2 and A.15.3 state that intention. The member's own pattern still defines what the participant, argument, or result means and what must hold for its later actual use.

A **planned filling** states the intended designation. Establish later relation participation or an operation binding under the selected member's actual-use predicate. A later claim that the plan was fulfilled, missed, or changed belongs to A.15.2, A.6.RCD, or the applicable comparison pattern.

A planned-filling row states a positive intention. To prohibit or exclude a value, require its absence, or claim the list is complete, write a separate constraint or negative plan claim with its own applicability and polarity rule. Omission, an empty filler, and a negated reference do not express those claims.

#### A.15.3:4.1 - Use only members that a declaration already defines

Each row points to one member in one declaration episteme selected for the intended future use. Start with what the plan must settle for the later work. Locate the relation that would have to hold or the operation that would use or return the value. Match the intended part of that claim to the participant, argument or result by what it contributes. For any proposed member, open the declaration and check what its pattern counts as actual use.

| Planned choice | Existing declaration member | What remains defined elsewhere |
| --- | --- | --- |
| participant in a future direct-relation claim | one `SlotSpec` in one `RelationSignature` episteme | the relation pattern defines participant meaning and the obtaining predicate; A.6.5 defines the local `SlotKind`, `ValueKind`, and `refMode`; A.15.3 records only the planned designation |
| argument in a future operation application | one `ArgumentDeclaration` in one A.6.1 `OperationDeclaration` | A.6.1 and the cited mechanism define the argument meaning, ValueKind, designation rule, binding predicate, and cardinality; A.15.3 records only the planned value |
| expected result of a future operation application | one `ResultDeclaration` in one A.6.1 `OperationDeclaration` | A.6.1 and the cited mechanism define result meaning and the result-binding predicate; an expected value is not a returned value |
| another declared future use | one declaration member whose own pattern defines both the member meaning and its actual-use predicate | cite that pattern and declaration; if either definition is absent, return `missing-governor` instead of inventing a target |

A `U.MethodDescription` is not a target merely because it mentions inputs, effects, parameters, bounds, or acceptance conditions. A table or form exposes an A.6.5 SlotSpec only when a cited `RelationSignature` contains that SlotSpec. Operation arguments and results stay in A.6.1 declarations; planning them does not turn them into A.6.5 SlotSpecs.

One item may contain several rows when they serve the same intended performance, baseline policy, and rule for revising the plan. Each row still resolves to its own declared member. Split the item if any of those three differs. The WorkPlan's present EntityOfConcern remains its C.2.1 identity discriminator; a merely possible future performance does not replace it.

#### A.15.3:4.2 - State one planned-filling row

A conforming item contains or resolves these values:

```text
SlotFillingsPlanItem:
  planItemDesignator
  workPlanRef
  intendedPerformanceDesignator
  plannedFillingRows:
    - rowDesignator
      targetDeclarationRef
      targetOperationDesignator?
      targetMemberDesignator
      targetMemberFamily:
        RelationSignatureSlotSpec |
        OperationArgumentDeclaration |
        OperationResultDeclaration |
        OtherDeclaredMember
      memberDefinitionPattern
      plannedValueOrDesignation
      planningConditions?
      declarationEditionPin?
      plannedValueEditionPin?
  baselinePolicyRef?
  laterComparisonPolicyRef?
```

`targetMemberFamily` names the family in an open local vocabulary. It defines no public kind. For an operation argument or result, supply `targetOperationDesignator` to locate the member in the mechanism episteme. Omit it for relation SlotSpecs. Read the member and its actual-use predicate from the cited declaration and the pattern named in `memberDefinitionPattern`.

Read the designation rule from the selected member instead of copying it into the plan. An A.6.5 member uses its `refMode`; an A.6.1 member uses its `bindingDesignationRule`. A ByRef value must use the concrete reference kind required there and resolve to the declared ValueKind. A generic `Ref`, `SpecRef`, stored token, or merely compatible value does not pass.

Use the selected member's semantic cardinality. For a single-valued member, conditions and a resolution rule must make at most one planned value effective for one intended use. A required choice also needs a value when due. Work back to each earlier commitment. For every situation still possible on the information the selector can obtain together by then, find which commitments let the selector finish under the rule. Keep a commitment only if it works throughout that group and leaves each promised later choice available from the same preparation. A rule that requires identifying the applicable row calls for that further distinction. A rule requiring only the same value in every case can sometimes be applied by cases without it (§4.5). Row order alone supplies neither priority nor exclusivity. A multivalued member keeps the declaration's set, sequence, multiset, repetition, and ordering semantics. If the declaration and cited policy do not decide the needed cardinality, return `missing-governor` for the member cardinality or selection policy.

Omitting a row leaves that planned filling unstated by this item. It does not say the value or later participant is absent. Prohibition, exclusion, required absence, and closed-world completeness remain separate plan claims with their own applicability and polarity rules.

`intendedPerformanceDesignator` names the future use being planned. The enclosing WorkPlan keeps its already identified present EntityOfConcern under C.2.1 and A.15.2.

**Could I use a different value under the same plan?** Start with the alternatives and constraints in the [WorkPlan](https://fpf.tools/A.15.2:4.4). Follow the selection rule up to the point when the value is due. For a proposed substitution, hold the plan fixed. Try the substitute with the other choices still available under the plan. Establish who can choose it, by when and under which rule. Work back from its use. When could we secure each prerequisite? Can we still arrange them together under the commitments already made? If both robots qualify but one needed a booking yesterday for use today, permission to choose today can leave only one available. If the rule already determines the value, uncertainty about the facts gives no discretion. For the alternatives that must remain open, [derive the entry conditions](https://fpf.tools/A.15.5:4.2) if necessary. [Apply the criterion to the particular plan item](https://fpf.tools/A.15.5:4.1) to find out which substitutions meet it ([§5.1](https://fpf.tools/A.15.3:5.1)).

Use `planningConditions` only for conditions that can change whether the row applies or which value is selected. If the choice depends on readiness, state that condition. Where the plan or the terms require a particular condition to be established, specify how and when to establish it under its own rule. Where only the value is needed, show how to select it even if the applicable row remains uncertain. Cite the independently established results when relying on them to make or explain the choice.

When a baseline or comparison policy selects a planned value or judges a match, identify its kind, defining pattern, applicable episteme, conditions and reference scheme. A generic `PolicyRef` or shared label supplies no policy. Pin a declaration or value when another resolution could change the planned meaning, and make the reference and pin agree. Such a pin identifies the selected episteme; it asserts historical continuity only when the C.2.1 `EpistemeEditionRelation` is separately established.

#### A.15.3:4.3 - Plan a future relation participant

For a RelationSignature row:

1. open the relation pattern and its obtaining predicate;
2. choose the `RelationSignature` episteme the plan will use;
3. choose its declaration-local SlotSpec and `SlotKind`;
4. check the planned designation against the SlotSpec's `ValueKind` and `refMode`;
5. apply the declaration's semantic cardinality and participant constraints; and
6. record the row as a positive intended designation.

The row does not fill the SlotSpec. The SlotSpec remains reusable declaration content. The planned designation does not become the actual participant, and the direct relation does not obtain until its direct predicate is satisfied for independently identified participants.

#### A.15.3:4.4 - Plan a future operation argument or result

Open the cited A.6.1 mechanism episteme, choose its `operationDesignator`, then choose the `argumentDesignator` or `resultDesignator`. Apply that declaration's ValueKind, `bindingDesignationRule`, binding predicate, semantic cardinality, and the plan's stated conditions.

The row plans a value; it is not an application or binding. An actual argument binding needs an identified application whose argument-binding predicate holds. An actual result binding additionally needs that application to return the value under the declared result meaning. Type compatibility, an expected result, a method phrase, a ticket value, or a matching token establishes neither binding.

#### A.15.3:4.5 - Compare later use without changing the plan

Which planned choice applied to this use? Recover the rule then in force. Check each row’s conditions for the time and on the evidence it specifies. Set inapplicable rows aside and look for an applicable alternative. When a choice remained open, what settled it and when? To attribute it, [recover what the chooser could vary](https://fpf.tools/A.6.1:4.5.1) and what they did. If an unresolved condition matters, recover the missing fact or rule (§12b).

**Which conditions can I leave out of a plan extract?** With the retained information fixed, vary the omitted conditions together over their permitted combinations. A change in one alone may be impossible. Which rows apply? Could the effective planned value or the judgement on the same actual use change? To explain the selection, also check whether the alternatives, the chooser or the point of decision could differ. [The same match can conceal a different choice](https://fpf.tools/A.15.3:5.1).

For each difference that matters, identify what would reveal it. [Check which facts you can obtain together in time](https://fpf.tools/E.18.1:4.2) for that use. Restore enough information to settle the question across the remaining possibilities, or state what the extract leaves open. What suffices to apply the plan may leave a later inquiry unanswered ([§5.2](https://fpf.tools/A.15.3:5.2)).

Establish actual participation under the relation’s predicate or the operation binding under [A.6.1 §4.5](https://fpf.tools/A.6.1:4.5). What event does the record describe? Distinguish supplying an input, using it in the declared position and returning a result. An operation can be cancelled before it uses the input.

**Can I recover an argument from the result?** Check what produced the record. Trace it to a completed return from the operation, looking for any default, cached result or later edit. Check which different returns the display could represent. For example, a displayed tie could be the interface’s way of reporting that it cannot rank the alternatives. Check how the operation and the display distinguish that case from equal scores (§5.4). If there might have been no such application, keep that possibility open. For each possible application, use its declaration to find the bindings consistent with the return and the other facts. Include departures from the plan and, for an optional argument, possible absence.

If nothing fits, resolve the discrepancy. You can recover the value if every remaining possibility requires that argument with the same value. Other inputs and even the identity of the invocation may still be unknown. Where the possibilities differ on this argument, seek evidence of how it was used ([§5.4](https://fpf.tools/A.15.3:5.4)). To attribute a binding to one particular application, identify that application.

Admit A.15.1 Work independently when the comparison needs that dated occurrence. For fulfilment of a plan item, apply [A.15.2 §4.5](https://fpf.tools/A.15.2:4.5).

If the team must state whether actual use matched the plan, name the comparison policy and the independently established actual facts. A one-off comparison may use A.6.RCD disposition 2 for a local compound assertion. Repeated parameterized comparisons may use disposition 3: keep a compound law subject-bounded when every reuse concerns one subject, or identify a reusable predicate-definition episteme when the rule is used across subjects. Do not admit a comparison relation kind unless a named receiving use needs distinct comparison occurrences as such; then name that use and follow relation-kind admission. None of these comparisons changes the WorkPlan or creates a universal planned-to-actual relation.

An unplanned participant is still an actual participant when the relation's obtaining predicate holds for the complete participant set. To say that a planned value was missing, excluded, or substituted, apply the comparison policy's closure or negative criterion to the case facts. Return `missing-information` when facts required to decide the comparison are unavailable; return `missing-governor` when the required comparison predicate or policy rule is absent.

#### A.15.3:4.6 - Preserve revisions and replay

Pin the declaration episteme or edition-bearing planned value only when another resolution could change the planned meaning. A mutable name, a publication view or an untyped policy label alone cannot identify that edition. When the plan leaves a value to be selected later, what must a repeat preserve ([§5.4](https://fpf.tools/A.15.3:5.4))?

* To reuse the same value, keep what identifies it and a way to obtain it when needed.
* To select again by the same rule, preserve the rule and apply it to the facts it calls for on the new occasion. The answer may change.
* To justify the earlier choice, recover the rule and the facts that governed selection then. Check what the chooser could know and do at that point.

If only the result must match, trace how the choice could affect what you compare. Locate the first operation where the alternatives could change the result. Try fixing that input or using the same implementation there in both runs (§11, Go rebuild). Check which differences the rule still permits. Two implementations can sort by the same key yet put records with equal keys in different orders. Show why every variation you intend to allow preserves the required result, or narrow the claim. An explicit requirement to use a particular value still stands. For a claim about what happened, establish actual use under [§4.5](https://fpf.tools/A.15.3:4.5).

When a newer declaration becomes available, establish which declaration the planned use selects and whether that selection remains admissible. Retain an unchanged earlier selection while it remains admissible. A different outcome of an unchanged rule can still fulfil the original intention. Revise the WorkPlan claim content when the intended member, planned value, conditions, selection rule or selected declaration reference changes, including a change required by the governing rule. If the necessary rule or selection is unresolved, identify that gap before claiming the row is usable. An identity-bearing change creates another WorkPlan episteme; assert historical continuity only when `EpistemeEditionRelation` obtains. Preserve the earlier WorkPlan reference already cited by work or another actual use, and state substitution or variance separately. A carrier or representation change alone does not reidentify the plan while the C.2.1 discriminators stay fixed.

When presenting selected WorkPlan content, keep it traceable to the plan under the applicable publication rules. A new planned row, default, condition or baseline rule belongs in a revised WorkPlan under §4.0; it cannot acquire authority merely from that presentation.

