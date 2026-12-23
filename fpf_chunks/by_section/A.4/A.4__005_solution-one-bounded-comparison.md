---
chunk_kind: "child"
pattern_id: "A.4"
pattern_title: "Compare a System's Intended Design with Its Operating Conditions"
section_id: "A.4:4"
section_title: "Solution - One Bounded Comparison"
source_path: "FPF-Spec.md"
output_path: "by_section/A.4/A.4__005_solution-one-bounded-comparison.md"
commit_sha: "2518c6d3d0081f00da7bdc01c1570fdb1a088792"
heading_path:
  - "A.4 — Compare a System's Intended Design with Its Operating Conditions"
  - "A.4:4 — Solution - One Bounded Comparison"
line_start: 15052
line_end: 15106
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

1. **Select the subject, account and use.** Identify the System, the design account edition and the decision this comparison must inform. Keep the System's identity under its own rule and the account's identity under C.2.1. Choose the relevant account claim rather than treating the entire design as one test.
2. **Recover the operative criterion.** State the target or expected behavior, relevant conditions, any units and tolerances required by the comparison, and the rule for comparing the account claim with actual facts. Where you must choose an acceptance rule, check how well it limits false acceptance and what false rejections it would cost (§9). Establish the force of the account claim.

   | Account claim | What the comparison can establish |
   |---|---|
   | Normative target, such as a required minimum flow | Whether the actual operation meets that target under the rule. A miss does not by itself make the target inapplicable. |
   | Descriptive prediction | Agreement or discrepancy between predicted and actual behavior under the prediction's conditions. Model revision remains a separate decision. |
   | Applicability condition | Whether the named condition is met. Use A.1.1 when the question is the model's applicability to this subject/use; do not substitute target conformance for that judgment. |

3. **Obtain or reuse comparable facts.** Recover the actual operating conditions and results required by the criterion. Check their temporal reference, units, tolerance, relevant configuration and measurement uncertainty when it affects the selected decision rule. If the design and observation concern different conditions, use an already justified translation only within its limits. Otherwise name the missing basis. Use C.27 when temporal adequacy is itself unresolved. If you need to preserve earlier comparisons when changing how you observe the System, see §4.2.
4. **Perform the comparison and return its boundary.** State what meets the criterion, the discrepancy, or the missing or incomparable premise. Qualify the result to the named System, account claim, conditions and use. When a rule withholds acceptance because the evidence is too uncertain, distinguish that outcome from an established physical failure. A partial comparison can leave other requirements unexamined.
5. **Separate any response decision.** Keeping the present use, qualifying reliance, changing the System and revising the account are different possible next decisions. Use their own authority and subject methods when needed; B.4 coordinates repeated adaptation. Do not replace the selected target with an easier one and report that as improved conformance. Stop at the comparison when it answers the working question.

#### A.4:4.1 - Observation, change and continuity

An observation may involve dated measurement Work. Recover that Work under A.13 and A.15.1 only when the receiving claim needs the occurrence; identify the result and its relied-on evidence under their own patterns. A new record does not establish a target change. A.3.4 governs any actual before/during/after change claim, and A.12 distinguishes actual acting and changed participants when internal action is asserted.

Changed account claim content identifies a different C.2.1 episteme. An obtaining edition relation is a further claim with its own conditions, including any actual branching. Neither an account edit nor overlapping operation and design work decides the System's continuity. Practices may define design and operating regimes where useful.

#### A.4:4.2 - Which departures from the design could a replacement instrument miss?

**Start with the requirement.** Identify the operating conditions and times at which the System must meet the requirement. Which of those occasions could go unrecorded? Include them when reconstructing the runs that could have produced the record (A.3.4 §4.1.1). For a requirement that must hold throughout a period, try to fit a violation between readings. What about the System or the instrument would rule it out?

**What could you establish from each record?** Suppose the old and proposed instruments observe the same range of possible runs without affecting how the System operates. Keep the requirement and the deadline for a finding fixed. Use the following test for conclusions that must hold in every case consistent with the evidence. If the decision rule permits a risk of error, assess that risk under the proposed arrangement (§9).

1. Take one possible run. What could each instrument report by the deadline? Include runs in which nothing arrives. If the recipient cannot tell a missing report from an occasion when none was due, keep both possibilities. Include the other information the recipient would have by then under each arrangement. Keep every pair of old and new records possible for that run. Repeat for the other runs.
2. Take each record **on its own**. Which runs could give it? If none fit, check the report and your assumptions. Can you establish that the operating conditions for this comparison held (§4 step 2)? If so, you can establish conformance when every run that fits meets the requirement and a discrepancy when every such run violates it. If both outcomes remain possible, the question stays open.
3. Take a pair in which the old record established conformance or a discrepancy. Could the same **new** record come from a run outside the required conditions? Could it come from one with the opposite outcome? Either run exposes a loss, even if its own old record was inconclusive. If you can rule out both for every pair, every earlier finding of conformance or discrepancy survives. To repair a loss, find what would distinguish the conflicting runs in time (C.29.1 §4.4).

**Could the change affect operation too?** If a controller acts on the readings, check whether it would issue the same commands. Where it would act differently, derive the possible runs under each rule of action (A.3.3 §4.4.1) before judging performance.

**Who detected the discrepancy?** In an actual run, follow the observation through the first assessment and any corrections. Who first identified the discrepancy? Who received that finding in time to act (C.44 §4.6)? If the equipment received several commands, trace which took effect (A.3.4.P §4.4.1).

**Which limits would expose a loss?** Return to the comparison of records for the same runs. Here both records independently establish the required operating conditions. Suppose a developer needs to retain the ability to check whether a quantity meets a minimum that may change later. For each record, find the lowest and highest values the quantity could actually take among the runs that fit. The following test assumes both extremes are attained. When the quantity must meet the limit at each of several checks, first find the minimum *within each run*, then compare those minima across runs. The best reading at each check may come from a different run (§5.3).

* Any limit up to and including the lowest value is met in every possible run. If the new record admits a lower value, set the limit at the old minimum. The new record leaves open whether the System met it.
* Any limit above the highest value is missed in every possible run. If the new record admits a higher value, set the limit at the new maximum. The old record established a discrepancy. The new one allows the quantity to reach the limit.

To preserve both kinds of finding for **every** lower limit, the interval between the new extremes must therefore fit inside the old interval for each pair. This is sufficient too. If every value in the old interval met a limit, every value in the new one meets it. The same argument holds when all values fall short. For one specified limit, use the test for that requirement alone. If you have only conservative estimates of the extremes, a wider interval may reflect the estimates alone.

##### A.4:4.2.1 - Which combinations of functions must we still be able to check?

Suppose the next engineer can require any set of functions to be available together at a particular time. For each possible run, list all the functions available at once at that time. This test assumes one such set per run. The System meets a requirement exactly when that set includes every required function. If the decision concerns what someone could configure next, first establish who can choose the configuration and by when (A.2.3 §4.1.1). Apply §4.2 to that requirement under those rules.

As in §4.2, compare every pair of old and new records that could come from the same run. Suppose both records establish the required operating conditions. For each record, list the possible sets of available functions over all the runs that fit that record. Assume each list is finite. Two sets can each contain a function that the other lacks. To compare these sets, use the partial order by inclusion (C.29.PO §4.2). What takes the place of the lowest and highest values in §4.2?

* **To preserve every finding of conformance**, find the functions common to all sets on the old list. Each must remain common to all sets on the new list. A record establishes conformance exactly when every required function is common to all its sets. If one function drops out of that intersection, a requirement for just that function exposes the loss.
* **To preserve every finding of a discrepancy**, take each maximal set on the new list, one that no other set on that list strictly includes. Does some set on the old list contain it? If none does, require that whole combination. The old record ruled it out and the new one leaves it possible. Every set on the finite new list is contained in some maximal set on that list. So if each maximal set passes this test, every combination possible under the new record was possible under the old one.

**Example of losing a finding about a combination.** An old record leaves two possibilities for a device. Either A alone or B alone was available. A new record allows those same two possibilities and one more in which A and B were available together. Either record leaves open whether A was available. The same goes for B. The old record established that the device fell short of a requirement for both at once. The new one leaves that question open.

**What to keep for later comparisons.** The common functions and the maximal sets suffice for these requirements. If all the required functions are common, the System met the requirement. If no maximal set contains all of them, it fell short. In the remaining cases the record leaves the answer open. To decide what several reporting systems must preserve between them, use A.6 §4.7.1.

