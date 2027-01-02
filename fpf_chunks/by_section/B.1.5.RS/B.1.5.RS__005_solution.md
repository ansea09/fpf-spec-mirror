---
chunk_kind: "child"
pattern_id: "B.1.5.RS"
pattern_title: "Evaluate a Method Replacement in Its Encompassing Uses"
section_id: "B.1.5.RS:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.5.RS/B.1.5.RS__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.1.5.RS — Evaluate a Method Replacement in Its Encompassing Uses"
  - "B.1.5.RS:4 — Solution"
line_start: 49227
line_end: 49333
dependencies:
  - "A.3.1"
  - "B.1.5"
  - "B.1.5.EW"
  - "B.1.5.RS"
  - "C.11.DUA"
  - "C.29"
keywords:
---

### B.1.5.RS:4 - Solution

*What do we hope to gain by the change? Which methods use this operation, and which only need its result? What choice could change first? For each use, what may each participant choose? Will they be able to make that choice in time? Can one arrangement serve all those uses? Where does the replacement work as it stands, where would we need an adaptation and what would that cost?*

Compare the candidate against what the encompassing work needs, then carry the changed contribution through that work. State the direction and conditions of the result.

#### B.1.5.RS:4.1 - Name the proposed change

Identify the constituent and its candidate replacement. Locate the effect the change is meant to improve in the work of each intended beneficiary. Derive any minimum gain from what that person or system could then do, or use the target they give you. If the aim is simply to preserve a result, establish what would count as the same result in that use. State what changes in the operation, its inputs, outputs, interactions or realization.

Distinguish a proposal from a change already made. [What does the method allow](https://fpf.tools/A.3.1:4.7)? A clearer description can reveal an existing operation. A different implementation can fall within the variation it allows.

**Which method would change?** Suppose the proposed substitute is a different method. Does the [rule for combining the parts](https://fpf.tools/B.1.5:4.1) already admit both for this contribution? Choosing between them under that rule can preserve the encompassing method. If admitting the substitute requires a different rule, identify the resulting method anew. The same applies when the rule changes to exclude a previously admissible method. A supplier can withdraw an offer while the rule continues to allow that method. If the rule is unclear, leave that judgement open. When we only need a supplied result, a change in how the supplier obtains it can affect availability or fitness without changing our method. Check those effects too.

**Who gets to choose the submethod?** Find the choices the provider can narrow and the choices the caller retains. If the rule for the whole gives the caller the right to choose on each occasion, providing just one of several permitted methods can violate that rule. If only a separate agreement confers that right, the provider could follow the method and still break the agreement. For every choice that must stay open, trace what the provider would need to supply and work back to what they would have to prepare before learning the caller’s decision. Can one preparation support them all (§5.1)?

#### B.1.5.RS:4.2 - Recover the receiving wholes

Follow the change to each use in scope. An intermediate result can stay the same while its timing or explanation changes. Even for one use, trace effects on others through shared resources, commitments and interfaces.

For wider adoption, justify coverage. An interface rule guaranteeing every needed contribution may cover unnamed users. Where a gap matters, restrict adoption or establish the missing condition.

For each whole, recover:

- what it supplies or assumes at the constituent's entry;
- what result or interaction it needs from the constituent;
- timing, ordering, coordination and resource conditions that affect this use;
- what variation or loss it can tolerate.

Use plain statements or an existing interface or contract that lets you make the comparison.

#### B.1.5.RS:4.3 - Compare the contribution under those conditions

When could the replacement first change a choice? Start there, even if the only change so far is an estimate made during planning (C.43 §4.1.1). Follow the responses it could prompt, including any reservations and changes to what others will see. Compare what each arrangement could deliver under the same initial commitments. For a change during work, begin with the actual commitments still in force.

Use an available argument, calculation or counterexample when it settles the decision. One violation defeats a guarantee. A targeted trial may resolve a remaining question or show how to do the job in that case.

**Can a faster operation slow the job?** Suppose two operations run back to back and their only interaction is shared preparation. For each feasible pair subtract the preparation time saved from the sum of their separate times. With partner J fixed, replacing B by A takes no longer exactly when

`time(B) − time(A) ≥ saving(B,J) − saving(A,J)`.

Check feasibility for every required J. If the saving lost with any such partner is bounded by the gain in isolation, the time guarantee holds throughout (§5.3). If the only added delay is a wait before J, use each pair’s net saving, the setup time still saved after waiting minus the wait. If you can change the partner too, compare the attainable combinations (C.18 §4.4.3). [Compare the same two operations with different partners](https://fpf.tools/C.18:6.3).

**Can we keep the way the recipient decides?** A replacement may tell the recipient enough to succeed and still cause a failure with the rule now in use. For one decision, suppose the reports can vary with the situation but the recipient’s rule does not affect which reports arrive. Group the cases possible after replacement by what the recipient can distinguish in time (C.27.RTA §4.3). Include what they remember and the timing or absence of an expected report. Which actions can the recipient take in time that work in every case in the group? An empty set rules out a guarantee. Otherwise check whether the recipient can implement one rule that makes a suitable choice in each group. This answers whether a way exists.

For a known rule, follow what it prescribes in each group. If several rules fit the record, keep each one whole. On an input missing from the record, allow every response still consistent with the implementation and the earlier observations, including a missed deadline or no response where possible. Check that at least one rule fits and that the alternatives cover the behaviour in question. For a guarantee without changing or identifying the rule, follow each one through the cases possible with it. One possible failure defeats that guarantee. Whether the actual recipient will fail may remain open. Different actions can all work. Conversely, picking a suitable action from one rule here and another there may silently design a new rule.

**Does receiving a report earlier always help?** For each possible finding trace when its report could reach the recipient under the old arrangement. Include silence at the moment of choice. Derive what each time alone could rule out. Repeat for the replacement and keep the combinations of time and content newly possible at that choice. Under the replacement, derive how the active rule treats each newly possible combination. A recipient free to change rules can still use an old distinction if the new information lets them recover it in time. An unchanged rule can respond to the new input in a way the earlier arrangement precluded (§5.4).

**What would we learn from another trial?** First compare the possible rules on the situations the replacement admits. If their implications differ, what decision still depends on which rule is active? The disagreement itself can already rule out relying on an unchanged procedure without further grounds. An adaptation below might work with every rule. If identifying the active rule still matters, look for an input on which the difference in action could be observed. What rules would each possible observation leave open? Can you use the answer in time? Inspect the procedure or earlier records first. Arrange a safe trial if required or if its expected value justifies it (§4.4). If the new setting also changes the recipient’s behaviour, establish what can carry over before using the old records.

**Can we adapt the input when we cannot inspect the rule?** Group the cases by what the adapter can tell apart in time. Include a missing report where possible. For each group try a signal the adapter is allowed and able to deliver in time throughout that group.

In each case follow that signal to the recipient. What else does the recipient know then from memory or independent observations? Take each rule possible in that case and derive what the recipient could do then, including a late or missing response. Keep the signal only if all those outcomes are acceptable for the receiving use in the cases where they occur.

The same signal may therefore work across cases in which the recipient must act differently. What distinguishes those cases for the recipient? When would they learn it? Recheck the signal if that information can arrive late (§5.4).

Can one adapter make a suitable choice in time for every group? Check constraints shared across groups and other uses of the same information. For a conversion meant to serve a whole class of jobs, see C.32.LCA §4.4.1.

If a request affects what arrives, follow each rule through the requests and responses it can produce. For later choices, carry forward the same rule, including how it learns or adapts (C.43 §4.3).

**Which alternative would we want to retain?** Look at what we could develop or test with each one, even when all give the same result today. What would we be unable to do if we kept only the first successes reported? If a useful starting point could disappear before selection, [find where it can still be recovered](https://fpf.tools/C.40:4.2.10).

**When can we retain a specified alternative if reports arrive in a different order?** Take the alternatives still eligible for selection, the comparisons that exclude an alternative and the occasions on which selection is allowed. In choosing a parent for a further proposal, the alternatives are the candidate methods. Compare the orders of arrival under each service. Suppose a developer chooses which candidate methods to develop further after receiving k of n test reports. For each service assume the same eligible candidates, one report each, and allow exactly the orders respecting required precedence, without ties (B.1.4 §2.1). Establish that the requirements admit an order. Keep the preference between candidates fixed. Among candidates reported so far select all undominated ones, or the best under a total ranking with ties settled. For a particular parent X, identify every rival that beats X under that rule (C.18 §4.4).

Use the next three tests with **that fixed ranking**. In each, X is selected exactly when its report has arrived and no report of a rival that beats it has arrived. Only the order can vary (§5.5).

* **Possible at k?** Require X among the first k and exclude every such rival. Try exactly those requirements in B.1.4 §2.1. Even one rival can make selection impossible if its report must precede X’s.
* **Certain at k?** Let L be the latest position of X and F the earliest of any such rival, or n + 1 if none (B.1.4 §2.1). X is selected in every order exactly for `L ≤ k < F`. Outside those bounds some order leaves X out or lets a rival in.
* **Can we decide when to stop as reports arrive?** Suppose we can stop after any count from a through b (1 ≤ a ≤ b ≤ n), recognize X on receipt and keep every result in play. We need `L ≤ b` and `a < F`. Otherwise X can arrive too late or a rival by the first permitted stop. X must also precede each such rival in **arrival**. Otherwise some allowed order puts a rival before X. No stop in that order selects X. Together these conditions suffice. Stop as soon as at least a reports are in and X is present. No such rival can be present at a or arrive while we wait for X.

**What if the ranking could depend on arrival?** For a fixed count, take each feasible combination of order and findings. At the decision, can X be absent or any candidate present outrank it under the comparisons that then apply? Either possibility defeats the guarantee. Testing more combinations than can occur gives a sufficient test for preservation. A failure needs a feasible combination to establish a loss (§5.5).

**Could a different stopping rule preserve X?** Use the streams of reports and findings that can actually occur. Required precedences alone may admit too many (§5.5). Let one participant decide after each report from a through b. Suppose they remember what they have learned, know the count and can only stop or wait. Waiting allows the same stream of reports to continue. For each history they could observe at an allowed stop, ask whether stopping would select X in **every** situation still possible on that history. If someone else selects the parent, first fix how they respond to a stop. Apply that rule to what **they** can tell when they must choose. Include every response it leaves open.

Try stopping at the first such opportunity. Does every possible stream reach one by b? If so, this rule works. Otherwise, along a stream with none, any stop by b would also stop in a situation where X could be lost. An opportunity on each stream, identifiable only afterwards, would not suffice. If the participant sees the selection that would follow a stop, they can act the first time that selection includes X. If seeking more results can alter the stream, follow each request through its consequences (C.43 §4.3, C.27.RTA §4.4).

**Who can use the stop as a signal?** If we can choose both rules, take each possible stopping rule based on what the first participant can tell. Follow it through all possible streams. Group the resulting stops by what the selector can tell, including the time or count at the stop if available. Even different beginnings may look the same now. For each group, which permitted selections would keep X in every situation in it? If there is no common selection, try another stopping rule. Changing when the signal arrives may distinguish the situations (§5.5).

If the choices for different groups are independent, one such selection per group supplies the second rule. Otherwise find choices that also meet the shared conditions. This search covers every solution for finite histories and choices. Any successful pair uses one of the stopping rules and must give compatible responses on the groups that rule produces.

**Back to replacement.** With a fixed acceptance threshold, a candidate assessed in both arrangements keeps its verdict if its result stays on the same side under the stated equality rule. Early stopping can leave it unassessed. If arrival order can change the result, check that verdict too, even when the parent stays the same. Check the cost and authority to change the stopping rule (§§4.4–4.5), including any deadline in clock time. To try the other parent, restore the state before the first changed observation or choice (C.40 §4.8.3). If the parent was already lost there, go back to where it could still be kept or regenerated. Can the successor vary it and test the new child? Rescoring the old children leaves that open.

**How accurate must the replacement be?** Work back from the decision. For “strictly above a limit”, a lower bound above it establishes yes, an upper bound at or below it establishes no. For a strict ordering bound the **difference** under the same conditions. If the estimates have absolute error bounds `a` and `b`, subtracting can put the two errors in opposite directions. An estimated lead greater than `a + b` guarantees a positive lead. At equality a tie is still possible if the opposing extremes can occur together. A shared error can cancel. Where the bounds leave two decisions open, check which joint values are attainable before requiring a more expensive estimate (§5.2).

For each combination of uses allowed over time, check what each caller must get and when. Account for resources they draw on together. Even successive uses can exhaust a supply. Can one configuration serve them all? If an authorized participant must choose, what will they know before committing? For a single use, follow the dependencies it needs.

#### B.1.5.RS:4.4 - Classify the replacement by use

| Comparison result | What can follow |
| --- | --- |
| The needed contribution and conditions are preserved. | Report that the replacement is compatible with that use under the established conditions. |
| Preservation holds only under a narrower condition. | Identify the condition of compatibility and the uses requiring another solution. |
| An adapter or changed combination can restore the needed contribution. | Treat that adaptation as part of the candidate and check its burden and behavior. |
| A required contribution is lost. | Reject the replacement for that whole, seek an authorised change to what that whole must supply or how it can operate, or choose another candidate. |
| Information does not distinguish compatibility from failure. | State what the supplied evidence establishes and which condition would decide compatibility. Obtain any evidence required. Weigh further inquiry by what it could add to the finding or decision and what it would cost (C.11.DUA §4.2). |

This is a directed conclusion. Replacing A by B in one use does not show that A can replace B, that they are the same Method, or that B is preferable in all uses.

#### B.1.5.RS:4.5 - Adopt or retain alternatives

If you are commissioned to recommend or choose an alternative, compare the compatible options at the supported scope, including adaptation, learning, operation and maintenance costs. Separate variants can be worthwhile when their different strengths justify their cost. Return a commissioned recommendation to its intended recipient. For adoption, establish who may decide and whether an existing authorization already covers the replacement. A service acting under that authorization can introduce the change when its conditions hold.

For an ongoing operation, use its ordinary rules for introducing change and retaining continuity. If users may switch at different times, establish which combinations of versions and unfinished requests can arise. Follow what each side can send, accept and still do together, including with results in transit. Cover the permitted transitions with a common argument or by tracing the possible orders. If an order or a temporary connection is necessary, who can secure it (C.32 §4)? State the condition that would require reconsideration: changed inputs, another receiving whole, a tighter timing limit, lost support or a newly relevant result property.

Return the decision in the form its receiver needs. Where the conclusion is only recognition of a plausible substitute, say so. A claim of guaranteed preservation needs an argument appropriate to that claim. Use B.3 when a named assurance claim about its support is current; a local decision under uncertainty uses C.11 and C.11.DUA.

