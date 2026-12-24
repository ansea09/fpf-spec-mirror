---
chunk_kind: "child"
pattern_id: "B.1.5.RS"
pattern_title: "Evaluate a Method Replacement in Its Encompassing Uses"
section_id: "B.1.5.RS:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.5.RS/B.1.5.RS__005_solution.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "B.1.5.RS — Evaluate a Method Replacement in Its Encompassing Uses"
  - "B.1.5.RS:4 — Solution"
line_start: 45779
line_end: 45869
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

Compare the candidate against what the encompassing work needs, then carry the changed contribution through that work. State the direction and conditions of the result.

#### B.1.5.RS:4.1 - Name the proposed change

Identify the constituent, its candidate replacement and the gain: for example, reduced delay, effort or dependence on a scarce specialist. State what changes in the operation, its inputs, outputs, interactions or realization.

Keep a proposed replacement separate from one already performed. Use A.3.1 to settle any needed identity claim: exposing a hidden step, changing an implementation within an admitted variation and proposing another Method need not have the same answer.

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

Under those conditions, follow what the replacement supplies through the whole. Include any interaction before final output that the whole relies on.

Use an available argument, calculation or counterexample when it settles the decision. One violation defeats a guarantee. A targeted trial may resolve a remaining question or show how to do the job in that case.

**Can a faster operation slow the job?** Suppose two operations run back to back and their only interaction is shared preparation. For each feasible pair subtract the preparation time saved from the sum of their separate times. With partner J fixed, replacing B by A takes no longer exactly when

`time(B) − time(A) ≥ saving(B,J) − saving(A,J)`.

Check feasibility for every required J. If the saving lost with any such partner is bounded by the gain in isolation, the time guarantee holds throughout. For example, saving one minute in isolation but losing five in shared setup costs four minutes with that partner. If the only added delay is a wait before J, use each pair’s net saving, the setup time still saved after waiting minus the wait. If you can change the partner too, compare the attainable combinations (C.18 §4.4.3).

**Can we keep the way the recipient decides?** A replacement may tell the recipient enough to succeed and still cause a failure with the rule now in use. For one decision, suppose the reports can vary with the situation but the recipient’s rule does not affect which reports arrive. Group the cases possible after replacement by what the recipient can distinguish in time (C.27.RTA §4.3). Include what they remember and the timing or absence of an expected report. Which actions can the recipient take in time that work in every case in the group? An empty set rules out a guarantee. Otherwise check whether the recipient can implement one rule that makes a suitable choice in each group. This answers whether a way exists.

For a known rule, follow what it prescribes in each group. If several rules fit the record, keep each one whole. On an input missing from the record, allow every response still consistent with the implementation and the earlier observations, including a missed deadline or no response where possible. Check that at least one rule fits and that the alternatives cover the behaviour in question. For a guarantee without changing or identifying the rule, follow each one through the cases possible with it. One possible failure defeats that guarantee. Whether the actual recipient will fail may remain open. Different actions can all work. Conversely, picking a suitable action from one rule here and another there may silently design a new rule.

**What would we learn from another trial?** Find a situation the replacement admits in which the rules that fit the records disagree on whether the job succeeds. Inspect the active procedure or reproduce that situation where the response can be observed safely. If the new setting also changes the recipient’s behaviour, establish what can carry over before using the old records.

**Can we adapt the input when we cannot inspect the rule?** Group the cases by what the adapter can tell apart in time. Include a missing report where possible. For each group try a signal the adapter is allowed and able to deliver in time throughout that group.

In each case follow that signal to the recipient. What else does the recipient know then from memory or independent observations? Take each rule possible in that case and derive what the recipient could do then, including a late or missing response. Keep the signal only if all those outcomes meet the requirement in the cases where they occur.

For example, an adapter might announce only that a test is complete. The recipient can read the result independently and act differently on a pass and a failure. The same announcement can work in both cases. If the independent result arrives too late, check what the recipient can do on the announcement alone.

Can one adapter make a suitable choice in time for every group? Check constraints shared across groups and other uses of the same information. For a conversion meant to serve a whole class of jobs, see C.32.LCA §4.4.1.

If a request affects what arrives, follow each rule through the requests and responses it can produce. For later choices, carry forward the same rule, including how it learns or adapts (C.43 §4.3).

**Can the same test results lead to a different parent?** A developer chooses which methods to develop further after receiving k of n test reports. Replacing the test service changes the possible orders of arrival. For each service assume the same eligible candidates, one report each, and allow exactly the orders respecting required precedence, without ties (B.1.4 §2.1). Keep the preference between candidates fixed. Among candidates reported so far select all undominated ones, or the best under a total ranking with ties settled. For a particular parent X, identify every rival that beats X under that rule (C.18 §4.4).

Use the next three tests with **that fixed ranking**. The reports may arrive in different orders.

* **Possible at k?** Require X among the first k and exclude every such rival. Try exactly those requirements in B.1.4 §2.1. Even one rival can make selection impossible if its report must precede X’s.
* **Certain at k?** Let L be the latest position of X and F the earliest of any such rival, or n + 1 if none (B.1.4 §2.1). X is selected in every order exactly for `L ≤ k < F`. Outside those bounds some order leaves X out or lets a rival in.
* **Can we decide when to stop as reports arrive?** Suppose we can stop after any count from a through b, recognize X on receipt and keep every result in play. We need `L ≤ b` and `a < F`. Otherwise X can arrive too late or a rival by the first permitted stop. X must also precede each such rival in **arrival**. Otherwise some allowed order puts a rival before X. No stop in that order selects X. Together these conditions suffice. Stop as soon as at least a reports are in and X is present. No such rival can be present at a or arrive while we wait for X.

**Example.** Only one parent will be used. Rank four candidates A, B, C, D from best to worst. Choose after two reports. B must arrive before A and D, and C before A. B is certain by two and A impossible before three. Now remove just the requirement that B precede D. The latest B and earliest A now both have position three, in different orders. No fixed count guarantees B. In the order C, D, B, A the first two give C. In B, C, A, D the first three give A. Yet choosing at two if B is present and at three otherwise guarantees B. Could two observers of the same stream have found C best at two and A best at three? No. If C won at two, C and D arrived first. B must then arrive before A, leaving A fourth.

**What if the ranking could depend on arrival?** With unknown results, excluding every potential rival while ensuring X is reported suffices. To disprove a guarantee, exhibit an allowed order **and** results that can occur with it. For example, X must precede B and always beats B. A beats X exactly when A arrives last. After two of these three reports X is certain to win, even though A can arrive first and can beat X on another occasion.

**Back to replacement.** With a fixed acceptance threshold, a candidate assessed in both arrangements keeps its verdict if its result stays on the same side under the stated equality rule. Early stopping can leave it unassessed. If arrival order can change the result, check that verdict too, even when the parent stays the same. Check the cost and authority to change the stopping rule (§§4.4–4.5), including any deadline in clock time. To try the other parent, restore the state before the first changed observation or choice (C.40 §4.8.3). If the parent was already lost there, go back to where it could still be kept or regenerated. Can the successor vary it and test the new child? Rescoring the old children leaves that open.

For an approximation identify what must survive, such as a bound, ordering, feasible action or error limit. Agreement after rounding in one case may leave that open.

Check shared and individual requirements for the permitted combinations over time. Even successive uses can exhaust a supply. Can one configuration serve them all? If an authorized participant must choose, what will they know before committing? For a single use, follow the dependencies it needs.

#### B.1.5.RS:4.4 - Classify the replacement by use

| Comparison result | What can follow |
| --- | --- |
| The needed contribution and conditions are preserved. | Report that the replacement is compatible with that use under the established conditions. |
| Preservation holds only under a narrower condition. | Identify the condition of compatibility and the uses requiring another solution. |
| An adapter or changed combination can restore the needed contribution. | Treat that adaptation as part of the candidate and check its burden and behavior. |
| A required contribution is lost. | Reject the replacement for that whole, change the requirement through the relevant decision, or choose another candidate. |
| Information does not distinguish compatibility from failure. | State what the supplied evidence establishes and which condition would decide compatibility. Seek further evidence when the decision warrants that inquiry or when obtaining the evidence is itself commissioned. |

This is a directed conclusion. Replacing A by B in one use does not show that A can replace B, that they are the same Method, or that B is preferable in all uses.

#### B.1.5.RS:4.5 - Adopt or retain alternatives

If you are commissioned to recommend or choose an alternative, compare the compatible options at the supported scope, including adaptation, learning, operation and maintenance costs. Separate variants can be worthwhile when their different strengths justify their cost. Return a commissioned recommendation to its intended recipient. For adoption, establish who may decide and whether an existing authorization already covers the replacement. A service acting under that authorization can introduce the change when its conditions hold.

For an ongoing operation, use its ordinary rules for introducing change and retaining continuity. State the condition that would require reconsideration: changed inputs, another receiving whole, a tighter timing limit, lost support or a newly relevant result property.

Return the decision in the form its receiver needs. Where the conclusion is only recognition of a plausible substitute, say so. A claim of guaranteed preservation needs an argument appropriate to that claim. Use B.3 when a named assurance claim about its support is current; a local decision under uncertainty uses C.11 and C.11.DUA.

