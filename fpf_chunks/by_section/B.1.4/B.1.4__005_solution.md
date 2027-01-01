---
chunk_kind: "child"
pattern_id: "B.1.4"
pattern_title: "Specify Order-Sensitive or Temporal Aggregation (Γ_ctx, Γ_time)"
section_id: "B.1.4:2"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.4/B.1.4__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.1.4 — Specify Order-Sensitive or Temporal Aggregation (Γ_ctx, Γ_time)"
  - "B.1.4:2 — Solution"
line_start: 48124
line_end: 48243
dependencies:
  - "A.14"
  - "A.15.1"
  - "A.15.2"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "B.1"
  - "B.1.1"
  - "B.1.6"
  - "B.2"
  - "B.2.P"
  - "C.13"
  - "C.2.1"
  - "C.27"
  - "C.27.TA"
  - "C.29"
  - "E.18"
  - "E.18.2"
keywords:
---

### B.1.4:2 - Solution

Start with the receiving question and the result it needs. An already adequate aggregation rule and ordinary explanation can be used directly.

1. **Identify what enters the aggregate.** When designing a rule, specify which positions, values, intervals or phases will qualify, how to identify their bearers and what establishes inclusion. For a temporal rule, start from the period the answer must cover. Locate its endpoints by the stated dates or the events that define them. When using records, check what triggers each entry and which time it reports, allowing for any lag. Specify the time reference and how the window will be set. When applying the rule, recover the inputs for this use and ground their identity and relations in the relevant facts. Use a justified conversion when relating different time references.
2. **Choose the combining rule and result.** What should the operation return? Distinguish the ordering of inputs from their combined value and the union of intervals from their elapsed span. When the rule is yours to design, change a possible history while holding the proposed summary fixed. Can two histories with that summary give different answers to the receiving question? If so, the summary alone cannot answer it. Use the events, intervals or joint conditions that distinguish the answers the recipient needs. Supply the order, join, independence, coverage and overlap conditions that this operation uses. If the rule needed by the question is missing, retain that gap rather than naming an unsupported aggregate.
3. **Obtain the requested result.** A specification can suffice. For a computed result apply the operation under the stated conditions. Distinguish the order itself from what the operations produce. For a prediction, follow their effects in the permitted orders. To infer the order from an observed result, find which orders could have produced it (§2.1, illustrated in §5).
4. **Bound the use and stop.** Name any uncertainty or failure that changes the answer. Narrow or withhold the affected conclusion. Follow §2.2 when a distinct claim matters.

When the receiving use needs an inspectable account, reuse an adequate account or materialize a `ContextTemporalAggregation@Context` record. It can state the input conditions and result specification for a proposed rule, or the independently established inputs and result of an application; it does not establish their subject facts:

```text
ContextTemporalAggregation@Context:
  aggregationConcernRef
  aggregatedEntityOfConcernRef
  aggregationMode: contextualOrder | temporalAggregation
  combiningRuleOrOperator
  resultOrResultSpecification
  includedPositionRefs?
  includedIntervalRefs?
  includedPhaseRefs?
  claimScopeRef?: U.ClaimScope
  orderedRelationRefs?
  temporalRelationRefs?
  phaseRelationRefs?
  orderSpecRef?
  temporalReference?
  timeWindowRef?
  carrierIdentityRefs?
  independenceOrJoinConditionRefs?
  coverageAndOverlapPolicyRefs?
  boundaryCrossingRelationRefs?
  relatedMethodRefs?
  relatedMethodDescriptionRefs?
  relatedWorkOccurrenceRefs?
  relatedWorkResourceAggregationRefs?
  relatedTransformationRefs?
  relatedWholeReidentificationRefs?
  evidenceOrSourceRefs?
  admissibleUse
  stopOrReturnCondition?
  nonAdmissibleOverread?
  strongerSourceReturnCondition?
```

The aggregation concern is the receiving question; the EntityOfConcern is the independently identified subject of the aggregation claim. Included inputs retain their bearers and identities. Add each optional value when it changes that claim or its use. Facts and evidence needed to warrant the result remain necessary whether or not a reference field is written.

`stopOrReturnCondition?` states an action-changing limit; `strongerSourceReturnCondition?` is used only for a distinct stronger claim that the receiving work needs. Include `nonAdmissibleOverread?` only when it passes F.19's plausible-reader test; `groundedNonAdmissibleOverread?` is an alias for that same optional value.

#### B.1.4:2.1 - Two Aggregation Modes

| Mode | Object | Required relation discipline | Typical use |
| --- | --- | --- | --- |
| Contextual order aggregation | Positions and relation facts whose order, partial order or join structure matters to the stated use. | Specify how inputs and their relations qualify, the combining rule, required result, `OrderSpec`, applicable join or independence conditions and ClaimScope. For an actual aggregate, identify the inputs and relations used. | Ordered method relation, order-bound argument chain, staged construction description, controlled sequence. |
| Temporal aggregation | Interval or time-indexed facts about named bearers or occurrences. | Specify which bearers and intervals qualify, how to place them on a common time reference and select the `TimeWindow`, and how to combine them with coverage and overlap accounted for. A claim about an occurrence identifies the actual inputs and their temporal relations. The proper-phase profile additionally requires one continuing carrier and the phase relation. | Work-interval union or elapsed span, asset phases, observation windows, or chronology over episteme identities. For proper phases of one episteme, its complete C.2.1 identity triple stays fixed; distinct editions require their identities and any claimed edition relation. |

When a use combines order and temporal claims, distinguish what each contributes and state the correspondence on which the joint result relies; one sufficient account may contain both. A Method may have an ordered relation structure. Work that enacts it may have A.15.1 temporal parts, episodes, operational parts or separate occurrences, while C.27.TA supplies any independently declared overlap or other interval relation. Aggregate those inputs under the chosen rule. Use `PhaseOf` only for the proper-phase profile of one enduring carrier, not as a substitute for Work or temporal relations.

**Which time does the recipient need?** For finitely many intervals in a bounded window, clip them to the window and keep the nonempty results. Merge overlaps and add the durations of the disjoint stretches for covered time. Each instant covered contributes once. If any stretch remains, the elapsed span runs from the earliest start to the latest end, including intervening gaps. Repeating an input changes neither result. If the question is whether several contributions were available **together**, intersect their times of availability. A long union can hide an empty intersection. Preserve endpoint conventions when even a single decision instant matters (A.15.1 §9.1). Compare coverage and elapsed time in §5.

**What does the order tell us?** From each admissible initial state follow the possible orders, carrying forward the effects of each operation on the next. Keep an intermediate result if a decision can depend on it. To infer the order from an observation, rule out only histories incompatible with that observation. A final value identifies the order exactly when at least one history fits and every fitting history has that order. For a prediction, a bound can suffice even if several final values remain possible (§4). See the order-dependent calculation in §5.

**Will any alternative still work at the decision?** A replacement may be ready at the source before the old result expires. Will the recipient have a usable result when the choice has to be made? Identify one result the recipient needs at that decision. For each alternative, list the events that must all have happened before decision D. Include receipt and clearance wherever needed. Assume these suffice unless one specified event, such as withdrawal, has already ended its use. An alternative may have no such end.

Take a finite set of distinct events, including D, with a strict partial order of required precedence. Each prerequisite and end is distinct from D. Suppose the possible histories are exactly the sequences that contain each event once and respect that order, without ties. To see whether **one particular alternative could work**, add a precedence from each prerequisite to D and from D to its end, if any. This is possible exactly when adding those precedences leaves no cycle. Then repeatedly taking an event with no outstanding predecessor gives such a history.

**Could all alternatives fail together?** Return to the original order. Use B.1.1 §4.4 to mark what would have to come **before D** in any such failure.

1. Mark the required predecessors of D. For every marked event, mark its required predecessors too.
2. Whenever all prerequisites for one alternative are marked, even if it needs none, mark its end. Without an end the alternative would work, so the assumed failure is impossible. Repeat both rules until no mark can be added or failure proves impossible.
3. Marking D itself would put D before D. This too rules out failure. Otherwise put all marked events first, then D, then the rest, respecting precedence within each group. Every predecessor needed in the first group is there, as is every predecessor of D. At D each alternative lacks a prerequisite or has already ended. This constructs a permitted sequence with a gap.

**Which extra precedence could close the gap?** Try adding just X before Y, keeping the events and conditions of use fixed. Reject changes that create a cycle. If Y is neither D nor marked, the same first group still works. Y can go after D, and if X is also in the last group it can go before Y there. If Y is D or marked, any gap now requires X before D. Mark X and continue. The change closes the gap exactly when this rules out failure. If the marks settle without contradiction, the new first group gives a gap as before.

When a gap is possible and you have many proposals, let S be the final set of marks in the original gap test. Let T consist of those events X for which marking X as well and applying the same rules leads to a contradiction. For feasible single changes,

`X before Y closes every gap  ⇔  X ∈ T and Y ∈ S ∪ {D}.`

Compute the answer just once per proposed X. Retest a combination as a whole. Two changes that do nothing separately could complete the prerequisites together.

**Can the participant choose a usable alternative?** Suppose the participant must name one at D. Take what they can tell about the order by then. If this adds only known precedences, add them and check that a history still exists. A particular alternative is assured exactly when the resulting order forces every prerequisite before D and D before any end of its use. Look for a chain in the required direction for each comparison. If a chain is missing, imposing the reverse order creates no cycle and gives a history in which this alternative fails. Repeat for each distinguishable state of information, including what the participant could learn from silence. A different state can permit a different choice. Where several orders still fit the same information, one choice must work across them all (C.27.RTA §§4.3–4.4).

**What could we order in advance to make one alternative dependable?** Suppose we have to name it now and may require one more event to precede another. Use only the order we can already enforce or count on at that choice. For each alternative list the missing chains just identified. To supply a missing chain from P to Q, work back from using the added link X before Y. X must be P or already follow P. Y must be Q or already precede Q. Every new chain must cross the added link. Try a common X and a common Y for all the missing chains of that alternative. Check that the added precedence can be enforced and creates no cycle. Then joining the old chains with that link supplies every missing comparison. No addition is needed if none is missing.

When could we guarantee that some alternative works and still be unable to name one? See the change of reports in §5.

**Back to the work.** For several required points with independently usable evidence, apply the test to each group in B.1.3 §4.5. A gap in any one defeats the promise. If durations, shared resources or other constraints exclude some sequences, a guarantee over the larger set still holds for the feasible ones. Check feasibility before promising delivery or using a proposed gap to refute it (A.22.CGUS). For missing events, ties or several possible ways to end use, establish the applicable cases first.

**Can we prevent the gap while planning?** From a possible gap at D, work back to the earlier choice that could still change the order. Try bringing a missing receipt or clearance forward, delaying a withdrawal or moving the decision itself if the deadline permits. Test the proposed change against every order it would still allow (§2.1). Trace the proposed change to whoever can enforce that order. Allow time for the forecast to reach them and for the revision to take effect. Apply the same availability test at this earlier decision with the grounds for the forecast. After a revision, recover the order again, including work set in motion by the proposal (C.43 §4.1.1). To establish who actually used a report, follow the work (A.22 §4.5).

**What if the decision follows the first k reports?** The count now constrains the order. Take n reports received one at a time. As above, allow exactly the orders respecting required precedence. List the reports that must be in the first k as I and those that must still be outstanding as O. Can the first k reports in one permitted order include all of I and none of O?

* Mark I and all their predecessors as needed early (L). Mark O and all their successors as needed late (U). Count each report once in each set.
* A suitable order exists exactly when `L ∩ U = ∅` and `|L| ≤ k ≤ n − |U|`. The marks are necessary. For sufficiency list L first, then the unmarked reports, then U, respecting precedence within each group. No required predecessor of an early report lies outside L. No required successor of a late one lies outside U.

For a particular report, putting only its required predecessors before it gives its earliest position. Leaving only its required successors after it gives its latest. Thus a report with p predecessors and s successors can first arrive at position `p + 1` and must arrive by `n − s`. Count all indirect dependencies too. Use these bounds to decide when to select a parent ([B.1.5.RS §4.3](https://fpf.tools/B.1.5.RS:4.3)). For two claims about the same stream see [B.1.5.RS §5.5](https://fpf.tools/B.1.5.RS:5.5).

**Do several such accounts fit one order?** Start each report with possible positions 1 through n. Each claim “among the first k” caps its latest position at k. Each “still missing after k” raises its earliest to at least k + 1. Along each required precedence, raise the later report’s earliest position to at least one past the earlier report’s, working forwards. Working backwards, lower the earlier report’s latest position to at most one before the later report’s. An empty interval rules out the account.

Fill positions in turn. Among remaining reports whose earliest position has been reached, take one with the smallest latest position. The account is impossible if none is available or an unplaced report is overdue. To see why, temporarily set precedence aside. In any list that fits the adjusted intervals and agrees with the choices so far, exchange the chosen report with the one in the current position. Both can go here. The displaced report can go at least as late as the chosen one, so both still fit. Thus the procedure fills all positions if the intervals permit it. It also respects precedence. Any predecessor still missing when we choose a report would have reached its earliest position already and would have a strictly earlier limit. We would have taken it or another report with an earlier limit first.

Use this test for joint claims about one fixed stream. These positions count receipts. A deadline in clock time needs a separate calculation. As in the gap test, check that any order used as a counterexample is feasible. If the first decision changes which reports can arrive, follow its consequences before setting bounds on later choices.

#### B.1.4:2.2 - Where Stronger Claims Go

| Claim | Pattern to use |
| --- | --- |
| Method as semantic way of doing | `A.3.1` |
| Method-description membership or a description-use question | `A.3.2` defines membership and description boundaries. For SOPs, code or simulator configurations, use A.3.2 when the question is whether the identified episteme has an admitted Method as its exact EntityOfConcern and makes a substantive claim about it as a way of doing; representation form alone does not select the branch. Use the applicable subject or publication pattern for another claim. |
| Work plan | `A.15.2` |
| Dated work occurrence, performed episode, or evidence that work happened | `A.15.1` |
| Work-resource roll-up, spent resource, cost, effort, energy, material, or comparable ledger | `B.1.6` |
| Episteme identity and historical continuity between distinct epistemes | `C.2.1`; aggregate only identities and an already obtaining `EpistemeEditionRelation` when the bounded use needs their chronology |
| Proper `PhaseOf`, portion, membership, or other parthood relation for a non-Work carrier | `A.14`, `B.1`, and `C.13` as appropriate; Work temporal and part relations remain with `A.15.1` |
| Holon delimitation or boundary-crossing relation | `A.1`, `B.1`, `A.12`, `A.3.4`, or the pattern that defines the relation |
| Bounded change under conditions | `A.3.4` |
| Whole reidentification, emergence-family wording, MHT, MET, MFT, synergy, or metric-mirage wording | Use `B.2.P` when emergence-family wording hides the claim kind. If a whole-reidentification question remains, including one raised by an autonomy or capability change, use `B.2`; `B.2.2` and `B.2.3` handle System and Episteme result recognition, and `B.2.4` is the capability/functioning decision bridge. Use `B.2.5` separately for a two-sided supervisor-subholon feedback claim, whether or not whole reidentification is current. |
| Architecture structural view or selected structure | `C.30.ASV`, `A.22`, or the pattern that defines or tests the architecture claim |
| Mathematical order, graph, algebraic notation, graph path or morphism used as expression | Use the applicable mathematical or subject rule directly when it supplies the result. Use `C.29` for a separate unresolved representation-choice, transfer or reliance question. Use `E.18` when its selected transformation-flow structure is the subject, and `E.18.2` for a mathematical description of that TFS or a selected TFS network. |

