---
chunk_kind: "child"
pattern_id: "A.4"
pattern_title: "Compare a System's Intended Design with Its Operating Conditions"
section_id: "A.4:4"
section_title: "Solution - One Bounded Comparison"
source_path: "FPF-Spec.md"
output_path: "by_section/A.4/A.4__005_solution-one-bounded-comparison.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.4 — Compare a System's Intended Design with Its Operating Conditions"
  - "A.4:4 — Solution - One Bounded Comparison"
line_start: 16126
line_end: 16196
dependencies:
  - "A.1"
  - "A.1.1"
  - "A.3.4"
  - "B.4"
  - "C.2.1"
  - "C.27"
keywords:
  - "comparison criterion"
  - "conformance"
  - "design account"
  - "discrepancy"
  - "missing basis"
  - "operating facts"
---

### A.4:4 - Solution - One Bounded Comparison

1. **Select the subject, account and use.** Follow the intended use back to the equipment or service that supplies it. Identify that System and what you must compare with its operation. Identify the design target and any applicable rule. Distinguish them from a prediction about how the System would work. The same observation can bear on both. To establish what someone actually relied on, look at the decision they made and the evidence they used. Check the agreement or the design record for the edition applicable to that installation and period. For a proposed alternative, identify it as such. State what someone needs to establish or decide from the comparison. Keep the System's identity under its own rule and the account's identity under C.2.1. Which claim in the account could this comparison settle? If two accounts are in question, [compare each with the same operation where their conditions allow](https://fpf.tools/A.4:5.1).

   **Does the test describe the use?** In [acceptance test-driven development](https://fpf.tools/SYSE.2:4.0) the design of the System's behavior at its boundary takes the form of a test programme. At entry into service use the applicable programme to assess the available evidence. Does it establish the response under the stated conditions? Where a fresh test is due or needed to settle the question, reproduce those conditions, observe the behavior and compare it with the expected result. [Which commitments already apply](https://fpf.tools/A.6.B:5.3)? Whether the programme adequately describes the use remains a hypothesis.

   Trace what the part supplies to where it is used in the enclosing System. Identify the intended or predicted outcome there. Who relies on it, and what else does it depend on? For a prediction of success on every occasion, recover the range of uses it covers. Look for a case in that range where the part passes its test and the outcome fails. A possible failure under all the stated assumptions refutes the implication. To establish it, rule out such a failure throughout that range. To check how the whole actually worked, use evidence from its operation. If the local test passes and the result still fails, compare the operating conditions and check what the part delivered during that run. Follow the delivery to the point of use, looking for diversion, delay or modification. If the part supplied the specified contribution and all the stated assumptions held in the failed run, revise any claim that together they guarantee success. If you need to tell two explanations apart, look within their common range for conditions under which they predict distinguishable outcomes. Allow for uncertainty and use observations from those conditions, if available. For a predicted success rate, compare rates across the specified population and period (step 2). If the whole succeeds despite a local failure, find what supplied the result before attributing it to the System. An obligation can still be unmet ([§5.1](https://fpf.tools/A.4:5.1)).
2. **Recover the operative criterion.** State the target or expected behavior, relevant conditions, any units and tolerances required by the comparison, and the rule for comparing the account claim with actual facts. Where you must choose an acceptance rule, check how well it limits false acceptance and what false rejections it would cost. Establish the force of the account claim.

   **Which observations should lead to acceptance?** When you can choose a binary rule, distinguish the range of actual values that qualify from the readings on which you will accept an item. With a justified joint distribution of actual values and readings, divide the possibilities by both boundaries. Find the probability of each of two regions. One contains nonconforming items accepted on their readings. The other contains conforming items rejected on theirs. Sum the probabilities of the cases in each region for a finite list. For a joint density, integrate it over the region. With the distribution fixed, moving a group of readings from acceptance to rejection removes the former error on that group and introduces the latter there. Use the two probabilities for that group to calculate the change in the overall risks. Check which risks the agreement limits. For a limit on the fraction of accepted items that fail to conform, divide the first region’s probability by the probability of acceptance under that rule when it is positive. With no acceptances that fraction is undefined. Apply each limit to the quantity it governs. Where the trade-off is open, follow the consequences of each error for the parties affected and find out which risks they would accept. Compare the expected costs of the errors under the rules still in contention. If costs vary by case, weight each case by its own cost before adding.

   For a decision on one measured item, use the probabilities conditional on its result. When only the expected cost of the two errors matters and correct decisions carry no cost, take the action with the smaller conditional expected cost. Minimising that cost separately for each reading minimises total expected cost when each choice is free and the distribution is fixed. The total is the average of these conditional costs. A prescribed common limit or a change in how items are submitted can require [comparing whole rules](https://fpf.tools/A.3.3.PI:4.2.1). A nonempty range of compatible values can support a guarantee if all qualify. It gives no probabilities for the two errors.

   | Account claim | What the comparison can establish |
   |---|---|
   | Normative target | Whether the actual operation meets that target under the rule. A miss does not by itself make the target inapplicable. |
   | Descriptive prediction | Agreement or discrepancy between predicted and actual behavior under the prediction's conditions. Model revision remains a separate decision. |
   | Applicability condition | Whether the named condition is met. Use A.1.1 when the question is the model's applicability to this subject/use; do not substitute target conformance for that judgment. |

3. **Obtain or reuse comparable facts.** Recover the actual operating conditions and results required by the criterion. Check their temporal reference, units, tolerance, relevant configuration and measurement uncertainty when it affects the selected decision rule. If the design and observation concern different conditions, use an already justified translation only within its limits. Otherwise name the missing basis. Use C.27 when temporal adequacy is itself unresolved. If you need to preserve earlier comparisons when changing how you observe the System, see §4.2.
4. **Perform the comparison and return its boundary.** State what meets the criterion, the discrepancy, or the missing or incomparable premise. Qualify the result to the named System, account claim, conditions and use. When a rule withholds acceptance because the evidence is too uncertain, distinguish that outcome from an established physical failure. A partial comparison can leave other claims in the account unexamined.
5. **Separate any response decision.** Keeping the present use, qualifying reliance, changing the System and revising the account are different decisions. A [response time can meet the target and contradict the prediction](https://fpf.tools/C.32.ACE:5). Use the grounds and authority for the decision at hand. B.4 coordinates repeated adaptation. Changing the target leaves the comparison with the original target intact. Stop at the comparison when it answers the working question.

#### A.4:4.1 - Observation, change and continuity

An observation may involve dated measurement Work. Recover that Work under A.13 and A.15.1 only when the receiving claim needs the occurrence; identify the result and its relied-on evidence under their own patterns. A new record does not establish a target change. A.3.4 governs any actual before/during/after change claim, and A.12 distinguishes actual acting and changed participants when internal action is asserted.

Changed account claim content identifies a different C.2.1 episteme. An obtaining edition relation is a further claim with its own conditions, including any actual branching. Neither an account edit nor overlapping operation and design work decides the System's continuity. Practices may define design and operating regimes where useful.

#### A.4:4.2 - Which departures from the design could a replacement instrument miss?

**Which departures could matter?** From the comparison in §4, identify the behaviour to check, the operating conditions and when it matters. Which of those occasions could go unrecorded? Include them when reconstructing the runs that could have produced the record (A.3.4 §4.1.1). For a limit that applies throughout a period, try to fit a violation between readings. What about the System or the instrument would rule it out?

**What could you establish from each record?** Suppose the old and proposed instruments observe the same range of possible runs without affecting how the System operates. Keep the comparison criterion and the deadline for a finding fixed. Use the following test for conclusions that must hold in every case consistent with the evidence. If the decision rule permits a risk of error, assess that risk under the proposed arrangement (§4, step 2).

1. Take one possible run. What could each instrument report by the deadline? Include runs in which nothing arrives. If the recipient cannot tell a missing report from an occasion when none was due, keep both possibilities. Include the other information the recipient would have by then under each arrangement. Keep every pair of old and new records possible for that run. Repeat for the other runs.
2. Take each record **on its own**. Which runs could give it? If none fit, check the report and your assumptions. Can you establish that the operating conditions for this comparison held (§4 step 2)? If so, apply the comparison criterion to the System’s behaviour in each compatible run. You can establish conformance if the behaviour matches the target or prediction in every such run. You can establish a discrepancy if it matches in none. If both outcomes remain possible, the question stays open.
3. Take a pair in which the old record established conformance or a discrepancy. Could the same **new** record come from a run outside the required conditions? Could it come from one with the opposite outcome? Either run exposes a loss, even if its own old record was inconclusive. If you can rule out both for every pair, every earlier finding of conformance or discrepancy survives. To repair a loss, find what would distinguish the conflicting runs in time (C.29.1 §4.4).

**Could the change affect operation too?** If a controller acts on the readings, check whether it would issue the same commands. Where it would act differently, derive the possible runs under each rule of action (A.3.3 §4.4.1) before judging performance.

**Who detected the discrepancy?** In an actual run, follow the observation through the first assessment and any corrections. Who first identified the discrepancy? Who received that finding in time to act (C.44 §4.6)? If the equipment received several commands, trace which took effect (A.3.4.P §4.4.1).

**Which limits would expose a loss?** Return to the comparison of records for the same runs. Here both records independently establish the required operating conditions. Suppose a developer needs to retain the ability to check whether a quantity meets a minimum that may change later. For each record, find the lowest and highest values the quantity could actually take among the runs that fit. The following test assumes both extremes are attained. When the quantity must meet the limit at each of several checks, first find the minimum *within each run*, then compare those minima across runs. The best reading at each check may come from a different run (§5.3).

* Any limit up to and including the lowest value is met in every possible run. If the new record admits a lower value, set the limit at the old minimum. The new record leaves open whether the System met it.
* Any limit above the highest value is missed in every possible run. If the new record admits a higher value, set the limit at the new maximum. The old record established a discrepancy. The new one allows the quantity to reach the limit.

To preserve both kinds of finding for **every** lower limit, the interval between the new extremes must therefore fit inside the old interval for each pair. This is sufficient too. If every value in the old interval met a limit, every value in the new one meets it. The same argument holds when all values fall short. For one specified limit, compare the findings for that limit alone. If you have only conservative estimates of the extremes, a wider interval may reflect the estimates alone.

If the possible values have finite bounds but an extreme need not occur, which comparisons change at equality? Every value is at least the greatest lower bound. For a minimum set at the least upper bound, every value falls short exactly when that bound cannot occur. Thus for inclusive minima retain both bounds and whether the upper one can occur. Even with the same bounds, a replacement that admits a previously excluded upper endpoint can lose a finding of failure. For inclusive maxima reverse the inequalities and track whether the lower bound can occur. [Which upper limits might a later engineer use](https://fpf.tools/SYSE.19:4.1.2)?

**How much of the record must we keep?** Suppose the only change is to shorten the final record. The records under comparison establish the same operating conditions. The reviewer knows how to read the summary and will have no other evidence about the run. For each criterion the reviewer may apply to those same runs, ask whether the record shows conformance, shows a discrepancy or leaves both possible. [Group records by their answers to all the permitted questions](https://fpf.tools/C.29.1:4.4). One distinct report per group suffices. All the records in the group support the same definite findings and leave the same questions open. Merging groups would destroy a finding. Where two answers differ, one record settles the question and the other admits a run with the opposite outcome. Two records can therefore share a report even when they would give different findings on a question outside the agreed scope.

Suppose you have exact values at every required check. For one fixed minimum, a single bit can report whether all values reached it. If only one answer is possible, even that distinction is unnecessary. To answer for any minimum chosen later, keep the lowest value in the run. A limit set at the larger of two different minima tells them apart. Under the uncertainty assumptions above, keep the two attained extremes of the possible minima. A difference in either changes the finding for some limit. If a decision is due during the run, repeat the reasoning for what can be known and must be reported **by then** ([§5.3](https://fpf.tools/A.4:5.3)).

##### A.4:4.2.1 - Which combinations of functions must we still be able to check?

Suppose the next engineer can ask whether any chosen set of functions was available together at a particular time. For each possible run, list all the functions available at once at that time. This test assumes one such set per run. The answer for that run is yes exactly when the set includes every function the engineer asked about. If the decision concerns what someone could configure next, first establish who can choose the configuration and by when (A.2.3 §4.1.1). Under those rules apply §4.2 to what the new configuration would have to provide.

As in §4.2, compare every pair of old and new records that could come from the same run. Suppose both records establish the required operating conditions. For each record, list the possible sets of available functions over all the runs that fit that record. Assume each list is finite. Two sets can each contain a function that the other lacks. To compare these sets, use the partial order by inclusion (C.29.PO §4.2). What takes the place of the lowest and highest values in §4.2?

* **To preserve every finding of conformance**, find the functions common to all sets on the old list. Each must remain common to all sets on the new list. A record establishes conformance exactly when every function under consideration is common to all its sets. If one function drops out of that intersection, ask about that function alone to expose the loss.
* **To preserve every finding of a discrepancy**, take each maximal set on the new list, one that no other set on that list strictly includes. Does some set on the old list contain it? If none does, ask whether that whole combination was available. The old record ruled it out and the new one leaves it possible. Every set on the finite new list is contained in some maximal set on that list. So if each maximal set passes this test, every combination possible under the new record was possible under the old one.

Checking each function separately preserves the answers for combinations only when those separate answers determine which combinations could occur. Try to add a jointly available set while keeping every separate answer fixed. If it permits a previously excluded combination, the separate checks would miss that loss ([§5.4](https://fpf.tools/A.4:5.4)).

**What to keep for later comparisons.** The common functions and the maximal sets suffice for these comparisons. If every function in the chosen set is common to all possible runs, all were available together. If no maximal set contains them all, they could not all have been available at that time. In the remaining cases the record leaves the answer open. Why must a summary of the final record retain this much information? Asking for one function at a time recovers all the common ones. Ask about all combinations. Among those the record still allows, keep each one with no strictly larger possible combination containing it. These are exactly the maximal sets. If the engineer can ask about only some combinations, [compare the findings on those combinations](https://fpf.tools/A.4:4.2) before deciding what to keep.

When several systems share the work, [test the proposed replacement](https://fpf.tools/A.6:4.7.1). Which sources may change their reports independently? Under the [conditions in A.6.RO §4.3](https://fpf.tools/A.6.RO:4.3), find who can preserve each required distinction through every change. If those conditions fail, including when we cannot identify what came from each source in time, [compare what reaches us from all of them](https://fpf.tools/A.6.RO:4.2).

