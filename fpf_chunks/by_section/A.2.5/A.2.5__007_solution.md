---
chunk_kind: "child"
pattern_id: "A.2.5"
pattern_title: "SystemRoleAssignmentStateRelation - Assignment-State Recognition for Work Admission"
section_id: "A.2.5:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.5/A.2.5__007_solution.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.2.5 — SystemRoleAssignmentStateRelation - Assignment-State Recognition for Work Admission"
  - "A.2.5:4 — Solution"
line_start: 7734
line_end: 7842
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.2"
  - "A.2.1"
  - "A.2.2"
  - "A.2.7"
  - "A.21"
  - "A.6.5"
  - "A.6.REL"
  - "C.3"
keywords:
  - "Work admission"
  - "assignment-state predicate"
  - "assignment-state relation"
  - "evidence boundary"
  - "state condition"
  - "time window"
---

### A.2.5:4 - Solution

What contribution is needed, under which assignment and when? For a reservation before the holder is named, start at [§4.5](https://fpf.tools/A.2.5:4.5). To devise a condition, trace what could prevent the contribution and compare ways of meeting the same terms (§4.2). For an actual assignment, test the required instants, interval or share under §4.5. Use §4.3 for gaps in the record or a question about distinct episodes. A recalibration can reveal the difference between duration and continuous readiness ([§6.1](https://fpf.tools/A.2.5:6.1)).

When a receiving use needs reusable participant typing, use the declared `RelationSignature`. When it needs occurrence identity, apply the world-side identity rule in section 4.3.

#### A.2.5:4.1 - Direct Relation Declaration

This pattern defines the `RelationSignature` for `SystemRoleAssignmentStateRelation`:

| SlotKind | ValueKind | refMode | Meaning |
|---|---|---|---|
| `SystemRoleAssignmentSlot` | `U.SystemRoleAssignment` | `U.RelationRef` constrained to `U.SystemRoleAssignment` | The exact assignment occurrence being evaluated; its declared species remains recoverable. |
| `StatePredicateSlot` | `SystemRoleAssignmentStatePredicate` | `ByValue` | The exact predicate value identified under section 0.1. |

These are the only two generic participants. `SystemRoleAssignmentStateRelation` obtains exactly while the assignment obtains and the fixed by-value predicate is true under its temporal reading. Its actual extent is the maximal continuous interval of that obtaining.

An affirmative assertion or occurrence description may state the known extent as `systemRoleAssignmentStateExtent` only for an independently established occurrence; a receiving evaluation may state a separate `declaredSystemRoleAssignmentStateEvaluationWindow`. Neither temporal value, assertion polarity, reliance posture, taxonomy episteme, reference scheme, bridge, nor model-use structure is another relation participant.

A relied-on assertion uses a direct evidence-use relation. Another world-side occurrence affects predicate truth only when a truth-condition clause cites that occurrence through its subject pattern.

#### A.2.5:4.2 - Predicate Meaning and Semantic Basis

To propose a condition on an assignment, trace the operation to what its holder must be able to do at the time. Consider what would prevent that contribution, such as lack of equipment or access. Check any admission rule and the rules on authority, suspension and conflicts. Try meeting the same terms with a different arrangement of equipment, access or support. Keep independently required conditions. Check the proposed alternatives together, since dropping one precaution may make another necessary. One `SystemRoleAssignmentStatePredicate` value names:

- the local system-role kind for whose assignment species the predicate is defined;
- normalized truth-condition ClaimGraph clauses, each naming its governed quality or relation, actual participants, and subject pattern;
- the temporal reading, such as truth at an instant, throughout a receiving-use window, or for a declared tolerated portion of that window;
- applicability conditions; and
- only the semantic-basis references whose editions can change those clauses or their interpretation.

This content defines one predicate value. The direct qualities and relations keep their own kinds and subject patterns.

Several predicates can hold at once. If the receiving decision depends on their conjunction, check them at the times required together. For a fixed window, distinguish the episodes that meet the underlying condition from the verdict about the whole window. Losing the condition partway through can defeat that verdict for the entire window. Use an exclusive state configuration only when the subject model needs one ([§6.1](https://fpf.tools/A.2.5:6.1), [6.4](https://fpf.tools/A.2.5:6.4)).

A shared label does not establish shared meaning. Cross-context reuse needs the same predicate identity or an explicit comparison or bridge stating which truth and admission effects are preserved. A bridge or scheme enters the predicate's semantic basis only when the predicate clauses depend on it.

#### A.2.5:4.3 - Occurrence Identity and Repeated Episodes

Do not replace the identity rule with a tuple key. One `SystemRoleAssignmentStateRelation` occurrence begins when one fixed assignment starts satisfying one fixed predicate. It continues while the assignment obtains and the predicate remains true without interruption. It ends when the assignment ceases, the predicate becomes false, or either participant changes. A later return to truth starts another occurrence.

An affirmative assertion or occurrence description may state the currently known `systemRoleAssignmentStateExtent`. Recording an end boundary for a previously open extent refines the description of the same occurrence when assignment obtaining and predicate truth were uninterrupted. A demonstrated predicate gap separates occurrences. Thus `true → false → true` produces two state occurrences inside one continuing assignment.

Check for at least one history consistent with the rules and observations. Resolve or report a conflict if none fits. Allow for gaps within the record and, for future claims, possible continuations. Does the condition hold in all the remaining histories, in none, or can you find both outcomes? In the last case, check what follows across those histories for the question at hand (§4.5). If it still matters which outcome holds, trace the disagreement to a time and condition where the histories differ. Look for records or other grounds that settle it before seeking a further observation. Silence rules out a violation only if it would have been detected and reported by then. A corrected assertion need not change the occurrence. A gap in evidence supplies no third assertion polarity.

#### A.2.5:4.4 - Assertion and Evidence Use

For a relied-on state claim, keep this order:

1. name the exact `U.SystemRoleAssignment`, by-value `SystemRoleAssignmentStatePredicate`, direct claim family, and affirmative or negative assertion polarity;
2. when A.2.5 independently establishes obtaining and the receiving use needs occurrence identity, individuate the occurrence under section 4.3;
3. state a `SystemRoleAssignmentStateAssertion : U.Episteme` whose ClaimGraph carries the predicate, direct claim-family reference, polarity, known `systemRoleAssignmentStateExtent` only for an affirmative claim about an established occurrence, and any separate `declaredSystemRoleAssignmentStateEvaluationWindow`;
4. include a meaning-bearing semantic-basis reference in the predicate identity, while a non-meaning-changing receiving-use selection stays with that use;
5. use `A.2.4` to state the evidence-use relation. When bounded reliance needs a judgement, obtain or reuse it under `A.10` or the directly governing evaluation pattern; add fuller source/provenance detail only when the use requires it.
6. let the direct consumer apply the supported assertion under its own subject pattern.

When the account makes a claim about a particular dated evaluation Work, recover the evaluator System through A.13 and let A.15.1 independently admit that evaluation `W_eval : U.Work`.

Add F.6 `performedUnderAssignment(W_eval, RA_eval)` through the same obtaining A.13 assignment only when this account or its receiving use expressly consumes precise assignment-bound attribution; F.6 identifies neither assignment nor performer, and missing or failed attribution alone leaves independently admitted evaluation Work intact. Recheck any admission premise invalidated by the same finding and its dependent conclusions under A.15.1.

A separately constituted evaluation result is a `C.2.1` episteme whose ClaimGraph states the judgment about the assignment or established occurrence. The evaluation and receiving use add no participants to the state relation: its participants remain the tested assignment and its predicate, and occurrence identity still follows §4.3.

The actual state extent, target evaluation window, and evidence-relevance interval answer different questions. When evidence no longer supports the receiving use, reconsider reliance without retroactively rewriting an earlier world-side occurrence.

#### A.2.5:4.5 - Work-Admission Use

Use [A.15.5 §4.2](https://fpf.tools/A.15.5:4.2) to establish what it takes to start the work. Here, settle the condition on the assignment that this decision uses.

Start from the decision or operation that uses the state. Separate the authority needed to reserve or assign work now from the condition a performer must satisfy when the operation takes place. A warranted conditional reservation can leave that later condition open.

1. Establish what assignment each operation requires and when it must obtain. For a future shift, the applicable rule can allow reservation now and selection of a qualified holder later. Establish who may arrange that coverage and the terms on which it can be assured or confirmed. Identify the exact holder and `U.SystemRoleAssignment` when the decision needs them. A rule can require a named holder in advance or the same holder at two distinct actions even when the intervening period is free.
2. Select the exact `SystemRoleAssignmentStatePredicate` and use its temporal reading. Does the rule require truth at one instant, at several actions, throughout an interval or for a stated portion of it? For a proportion, use the receiving rule's measure and interval.
3. For an account of actual performance, establish coverage from the extents of the relevant state occurrences. For a proposed assignment, establish what can be assured for the required times or make admission conditional on the outstanding state check. Each occurrence retains its own assignment, predicate and uninterrupted extent. For continuous service, cover the required interval. If service relies on a handover, establish who takes over, what must reach them and whether service is maintained across the transition. A permitted substitution can remain unused.
4. Use the evidence and currency required for the decision and establish the other admission conditions under their direct patterns. An adequate ground for a decision about future work can support admission on stated terms. A later claim that the predicate actually held at the required times needs grounds for those times.

**Whose state has to last?** The same holder, the same assignment and one uninterrupted episode are three different demands. Read the predicate first. Apply a condition on the window as a whole once. For a minimum share, establish whose qualifying episodes count. If succession is allowed, test continuity of the service across the handover separately from readiness on either side ([§6.1](https://fpf.tools/A.2.5:6.1)).

Count only periods when the required combination holds. [Combine the intervals](https://fpf.tools/B.1.4:2.1) without counting overlaps twice. Use the same measure for the covered part and the whole positive window. Compare the covered amount with the required share times the window measure. Test required instants separately. Full duration can miss an endpoint.

With incomplete records, establish that at least one history fits. If certain coverage suffices, the minimum holds. If even possible coverage falls short, it fails. Otherwise [test the threshold across the compatible histories](https://fpf.tools/C.16.IR:4.4). Different histories can each cover enough without covering any common instant.

For service by successive holders, test the proposed handovers even when readiness never changes. If different courses are possible, [which transitions can actually be secured?](https://fpf.tools/C.43:4.3) Return the state claim for the times the decision uses. The governing rule for that use determines whether to admit, refuse, defer or leave the matter open.

**May this action proceed?** Check [who holds the permission](https://fpf.tools/A.2.8.PER:4.2) and [which action, arguments, resource, time and conditions it covers](https://fpf.tools/A.2.8.PER:4.4). Compare the proposed use with those terms. For [actual exercise](https://fpf.tools/A.2.8.PER:4.5), check what happened. For an agent acting on instructions, whose objective is authorized? Does this action serve it? Which inputs directed it, who could give those instructions and where may the data go? Apply the governing decision rule, including its treatment of missing information. A refusal can leave readiness unresolved. Use [A.21 §4.1](https://fpf.tools/A.21:4.1) for a gate decision when one is required.

#### A.2.5:4.6 - System-Role-Kind Relation Use

When substitution, incompatibility, bundle, or residual qualification among exact local system-role kinds is selected with `A.2.7`, test state sensitivity through exact assignments, state predicates, and windows.

- Substitution supports one admission condition only when the candidate assignment's current predicate satisfies the selected receiving rule.
- Incompatibility uses the selected species' holder rule, actual-Work or proposed-action identity condition, temporal test over the relevant windows, and state-predicate conditions under which the conflict appears.
- A Work claim needing several system-role kinds uses the independently obtaining assignments and state occurrences needed by that claim. It does not require a Cartesian product of every possible state label.

A conjunction for one Work claim creates no composite system-role kind, assignment, or state predicate by form.

#### A.2.5:4.7 - State-Machine and Change Lenses

Use statecharts or state machines when mutually exclusive configurations, orthogonal regions, guarded changes, or event handling improve the subject-domain model. The notation describes possible configurations and changes; it does not replace the direct relation occurrence.

Check whether an arrow shows a possible transition or reports one that occurred. If it has a condition, trace the inputs to that test. Which actions, if any, does the transition trigger? What could they change? Resetting a display can clear a warning while leaving the calibration unchanged. To test for an actual reset, match the command and its effect to the same device and occasion. If the model runs, which transitions and actions actually ran? Establish what connects those actions or observations to the truth of the predicate. Recover the changed object or relation under its subject pattern. Any prescribed order of work belongs to the Method description.

When the model needs continuous coordinates rather than discrete labels, use `A.19` for the characteristic space and let the by-value state predicate select a region, band, ordering condition, or other condition. Measurement and evaluation stay with `C.16` and their direct patterns.

#### A.2.5:4.8 - Semantic Basis and Receiving-Use Qualification

Use directly governed truth-condition clauses when they suffice for the state claim.

When a `KindSignature`, reference scheme, bridge, or `BoundedModelUseStructure` changes the meaning of a predicate clause, include its edition in `SystemRoleAssignmentStatePredicate` semantic basis and therefore in predicate identity. When it changes only how a separate receiving assertion, comparison, or Work use presents or consumes an unchanged predicate, cite it in that receiving use instead. The generic relation signature remains the two-participant declaration in §4.1. See [§6.4](https://fpf.tools/A.2.5:6.4).

