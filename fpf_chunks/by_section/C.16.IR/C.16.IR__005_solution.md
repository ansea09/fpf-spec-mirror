---
chunk_kind: "child"
pattern_id: "C.16.IR"
pattern_title: "Determine What a Measurement Indication Can Resolve"
section_id: "C.16.IR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.IR/C.16.IR__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.16.IR — Determine What a Measurement Indication Can Resolve"
  - "C.16.IR:4 — Solution"
line_start: 67774
line_end: 67883
dependencies:
  - "A.3.3.PI"
  - "B.5.MPC.R"
  - "C.11.DUA"
  - "C.16"
  - "C.16.MR"
  - "C.29.1"
  - "C.29.2"
keywords:
---

### C.16.IR:4 - Solution

*Whose property, when? What had to happen for us to get this reading? What else could have happened? Which unknowns had to stay the same? What can I already settle, what can I act on and what will I lose if I wait?*

Construct the cases compatible with the indication and relevant conditions. Obtain the sought values represented by those cases, retaining the distinction between feasible cases and bounds that contain all solutions. Use that result to answer the question.

#### C.16.IR:4.1 - Fix the sought distinction and available relation

State the quantity or property being sought, its subject and conditions, and the question that depends on it. Distinguish the state before measurement, the state during interaction and the reported indication when they differ. When the observation can alter the subject, what connects the observed state to the one in question (§5.1)?

Recover the relation used to interpret the indication, including the domain of each unknown, relevant calibration, influences and error assumptions. Keep a known input as known and an unknown influence as a variable. Derive a missing contribution with C.16.MR before treating it as part of the available relation.

Apply a domain restriction only where you can justify it for the subject under the stated conditions. If a mathematical solution falls outside the range, name the condition it violates. If a branch merely looks implausible, inspect the model and the evidence for that restriction (§5.4).

**Which limits may we use to rule out values?** Suppose we have to find out whether the quantity exceeds an agreed maximum. Take the maximum out of the assumptions about the object. Could a higher value have produced the same indication? If so, the reading alone gives no guarantee of conformity. A restriction established independently, such as a limit on what the source can supply, can rule that value out. Trace the grounds for the restriction back to how this source was operating at the time.

The instrument’s measuring interval tells us where we can rely on its stated performance under the specified operating conditions. Could the input have been outside that interval? A mathematical solution there can call the use of the relation into question without being physically impossible. Look for independent evidence of the range or a relation covering the other possibilities, including any saturated response. Until then give the conclusion for the range you can justify and say what remains open.

State whether the receiving question needs a point value, an interval, a threshold verdict, a comparison or a command that will work. Include any evidence or explanation the recipient needs. This selects which remaining differences matter.

#### C.16.IR:4.2 - Construct the jointly compatible cases

What reached you? If a report combines or selects readings, first recover which [samples and reporting decisions](https://fpf.tools/C.16.MR:4.2) could have produced it. Keep their links to the source and occasion. With no message by the deadline, which possibilities would have led to a report you would have received and recognised by then? Rule those out. Keep any remaining possibility, including a missed observation or failed delivery. Substitute each compatible set of indications into the measurement relation. Include the domains, calibration and error conditions. For multiple readings identify what is shared, what can change and what constrains the change.

**Was that the original state?** [Work back](https://fpf.tools/C.16.MR:4.2) through the observation and the change to the subject. Which states could have yielded this indication? Which earlier states could have led to those? Carry shared unknowns through both steps. If a calibration already relates this reading to the original state, use it directly.

**What has the procedure removed?** Where an additive quantity can only have decreased, the remainder gives a lower bound on the original. Recover the loss or bound it and add it back under the same balance. If two starts can leave the same remainder and all other traces available to you agree, observing just that remainder more precisely cannot distinguish the starts. A replacement sample needs its own relation to the original (§5.4).

With bounded error, include the unknown error in its stated range. If a relation gives an ideal indication f(x,z), x is the sought value, z contains influential unknowns and r is the reported reading, a common model is:

`r = f(x,z) + e, with e in the supplied error range.`

Use that equation only when additive error describes the indication convention. An error before clipping, an error after clipping and a missed event can require different relations.

A mathematical expression for the compatible sought values is:

`S(r) = {x : there exist admitted z and e for which r = f(x,z) + e}.`

An implicit relation can be used in the same way without converting it to a single-valued function. Retain dependencies among unknowns: independently combining their separate ranges can introduce cases excluded by their joint relation.

A probability model supplies a different additional contribution. Values inside a bounded-error range have no assigned likelihood merely from membership in that range. A confidence interval or posterior distribution requires its corresponding statistical method and assumptions.

#### C.16.IR:4.3 - Obtain values or bounds without losing alternatives

For a threshold, try bounding the quantity first. For a value, eliminate shared unknowns where possible. With a finite range of distinct alternatives, estimate the work of considering all of them. A single repeating count can admit many totals ([C.16.MR §4.4](https://fpf.tools/C.16.MR:4.4)). For several such counters with known starts observing the same events, generate candidates from the longest period and check the other readings. If none fit in the complete range, the assumptions and readings conflict. Once one count fits, use the periods to recover the rest. Every other solution differs by a multiple of each period, and adding any common multiple preserves every reading. Thus the least common multiple gives the spacing before imposing the range (§5.3). For a harder numerical formulation see C.29.2.

During elimination, preserve the conditions of each operation. Dividing by an unknown expression can discard its zero case. Squaring an equation can admit additional roots. Test the retained cases in the original relation and domains. Finding one root establishes a possible case; uniqueness requires an argument covering the admitted domain or a sufficient justified restriction.

**Which errors still matter?** After substituting the readings, collect all terms from the same unknown influence before bounding the result. For an affine expression `y = y₀ + Σ cᵢ eᵢ` with `|eᵢ| ≤ Bᵢ`, the deviation from `y₀` is at most `Σ |cᵢ| Bᵢ`. A zero coefficient removes that influence. If all combinations are possible, choosing each error at its limit with the sign of its coefficient reaches the upper endpoint. Reversing all signs reaches the lower. Otherwise these may be outer bounds. A common calibration certificate alone leaves open which errors had the same value.

**Can we measure just the correction we need?** Express the error in the requested result as a combination of unknowns. Look for an input on which the true result is known and the same combination still enters additively. For a difference, try giving both instruments a common input. Subtract the known result from the indicated one to recover the error, then subtract that error from the original result. Check its stability across the two occasions.

**How accurately must we recover a difference?** Let the indicated difference be `d` and the combined additive error be `e`. For a true difference below `T`, we need `d − e < T`, or equivalently `e > d − T`. An observation that settles this comparison suffices even if it cannot determine either offset. Check the strictness at the boundary (§5.4).

Return to the quantity needed. Other influences may stay unknown when every compatible case gives the same answer (§5.1).

**If a full solution costs too much**, distinguish a feasible case satisfying all conditions from an outer bound containing every solution. Two feasible cases can prove ambiguity. Once feasibility is established, a bound entirely on one side of a threshold can settle it. A bound straddling it may just leave the calculation unfinished. Try to obtain a feasible value on each side or to exclude one side using the original relation (§5.4).

Use a validated enclosure method when the conclusion depends on retaining every solution through numerical calculation. Ordinary sampling can discover a counterexample but can miss another branch. When computation has not established existence, completeness or a needed bound, retain that limitation in the answer instead of interpreting solver termination as the missing result.

#### C.16.IR:4.4 - Test what is resolved for the receiving question

For a point value, is it defined and the same in every compatible case? For a threshold, test the condition throughout that set or a sufficient outer bound. First establish that a case exists. To show ambiguity exhibit two feasible cases with the same readings and different answers. A bound crossing the threshold alone leaves that open. A particular reading can settle the question even if another possible reading would leave it open. Before changing the procedure, [check what you could promise for every reading](https://fpf.tools/C.16.RM:4.3). If one more original result could reverse the verdict, could changing just that item make the two histories look alike afterwards? Which difference could we still observe now?

**What measured values would justify acceptance?** Suppose the property must be at most `T`, the corrected measured value is `m` and we have a justified absolute error bound `e` for this use. Start with a compatible case. Even the upper bound `m + e` is within tolerance when `m ≤ T − e`. This gives a sufficient test for guaranteeing conformity. Is it the most permissive one? If every attainable `m` above that cut can come from a value above `T`, adding any such `m` would admit a violation. Otherwise use the tighter information where it applies.

If `m − e > T`, even the lower bound exceeds the maximum. Between these decisions, does the corrected value leave both outcomes possible? If every value from `m − e` through `m + e` is compatible, then for `T − e < m ≤ T + e` the lower endpoint qualifies and the upper one fails. If other evidence restricts the range, return to §4.3. A refusal under a conservative rule can leave conformity open. A standard uncertainty alone gives neither of these guarantees. For a decision under an agreed rule allowing some risk, apply that rule to the measurement result. To report what the property actually was, return to the evidence for its value.

An empty set signals a conflict among readings, model and domain. A failed search can leave consistency open. Check recording, uncertainty and a possible change of subject. After a change of readings, uncertainty, calibration or domain, recover the feasible set. If it is a nonempty subset of the earlier set, the old bounds on the same quantity still hold. Justify them separately for any additional cases. Recalculate when the verdict or requested range needs it. Sensitivity within one branch and ambiguity between branches can require different remedies.

**Can we separate a change of rate from a change of mix?** Ask what the new rates would have produced at the old mix, or price the new mix at the old rates. The choice depends on [whose costs, contributions or savings you are trying to explain](https://fpf.tools/Library.Reference:1.1.9). In either order the quantity to recover is an **intermediate total** `H`. More generally, take totals `A` and `B` and apply just the first change of interest to A on a comparable basis. Then

`B − A = (H − A) + (B − H)`.

With both totals fixed, shifting H adds exactly as much to one part as it takes from the other. So the split is identifiable exactly when H is. In a longer chain recover each intermediate total from the start and the preceding differences. If a stage has no defensible meaning, combine stages or leave that split open. A causal interpretation requires separate evidence.

**Which records would suffice?** For a weighted sum H try moving an amount `d` within a reported group from weight `a` to weight `b`. H changes by `d(b − a)`. Equal weights let you use just the group total. If this transfer can occur by itself, unequal weights require a distinction for exact recovery. With restrictions compare feasible reallocations.

##### C.16.IR:4.4.1 - Which counts can we pool and still compare rates?

What would the success rate be at a different mix? Each observation succeeds or fails once, the kinds partition them and their sizes `nᵢ > 0` are known. Check the reported total against those sizes. With target shares `wᵢ ≥ 0` summing to one and counts of successes `sᵢ`, the rate is `Σ wᵢ sᵢ/nᵢ`. Thus each success has weight `wᵢ/nᵢ` in §4.4.

**With just a total**, fill the lowest weights first for a lower bound, highest first for an upper bound. While a success at a higher weight can move to a vacant lower weight, moving it lowers the sum. Once none can move, the lowest places are filled up to ties. Reverse the argument for the upper bound. With unrestricted outcomes both extremes are attainable, so opposite verdicts leave a threshold open. One lower bound above the other's upper bound establishes a higher rate. This is necessary too if those extremes can coexist. Restrictions may exclude an extreme (§4.2).

**Which counters should we keep?** If the questions are known in time and you can compute and retain the answers before discarding the outcomes, consider doing so (§5.5). For a plan that can keep only counts, choose the grouping before observing the outcomes. Suppose all binary assignments are possible, each observation goes into exactly one counter, and only the counts will be available. A counter gives the number of successes in its group. Imagine a borderline pass. Could exchanging one success and one failure tip the verdict? That is how [voting theory distinguishes the influence of two voters](https://arxiv.org/pdf/1411.0944#page=3). Apply the exchange to the comparisons you promise. Pool two observations exactly when no assignment of the remaining outcomes lets a swap change any required answer.

* If swaps AB and BC are harmless, so is AB, BC, AB, which swaps A and C. Swaps within each resulting group connect all allocations with its count. To recover the answers, place its successes anywhere inside it. A harmful swap within a counter would be invisible. So these are the coarsest groups.
* For exact rates compare the [weights](https://fpf.tools/MATH.11:4.3) at every required mix. If all mixes matter, count each kind separately.
* For a threshold verdict of at least `T`, separate weights `a < b` exactly when the other successes can contribute `T − b ≤ s < T − a`. Adding `b` reaches the threshold where `a` falls short.

**When will we know the threshold?** Use every threshold the recipient may still select after the individual outcomes are gone. If any threshold is allowed, two different rates must be distinguished. The larger rate is itself a threshold giving opposite verdicts. Keeping the exact rate suffices. For a limited menu, apply the exchange test just to those comparisons (§5.5). When the later user also gets [a new count after a change](https://fpf.tools/C.28.IE:4.5), check what it tells them together with the record.

**Which pairs need testing?** For one threshold, sort contributions. Only test neighbours. With all other outcomes fixed, put one success among three ordered contributions. If exchanging the extremes never matters, the middle placement gives the same verdict. So too for one failure among the three. Thus interchangeable observations form consecutive groups. For several thresholds or mixes sort separately for each comparison. Keep observations together only if they are interchangeable in all of them.

**Can we afford the calculation?** Constant verdicts require no count. For positive integer threshold `T` and nonnegative integer contributions in exact common units, keep a row of `T` bits, initially marking only zero. For each observation outside the pair, shift a copy by its contribution and merge the marks, discarding sums at least `T`. A mark means that some subset so far gives that sum. Is any mark in the interval above? The work per pair is at most the number of observations times `T` bit positions. Scaling fractions exactly can make `T` enormous. If so, use the grouping for exact rates. It can keep extra counters.

**Two populations, both rates at both mixes.** Let `pᵢ` and `qᵢ` be the observed fractions of each kind in the respective populations, all positive. Then a success in the first population of size `N` has weight `(qᵢ/pᵢ)/N` at the second mix. The reverse uses reciprocal ratios. Thus pool equal ratios and keep one count per pool per population. The same counts serve every mixture of these mixes.

With [overlapping counters](https://fpf.tools/C.29.1:4.4.1), unchanged totals can require several exchanges together. For a missing kind with positive target share seek other evidence or bound the missing contribution. To predict a rate at a new load or for a different population, justify the transfer separately.

#### C.16.IR:4.5 - Choose the useful return

Return the value, range or comparison with the conditions that support it. Stop when it is sufficient for the intended use. A lower bound can suffice. If the question is whether the readings determine the answer, two compatible histories giving different answers can complete the inquiry. If a decision is still due, check what you can do under either explanation and every other one that fits.

[What could disappear while we calculate](https://fpf.tools/C.16.RM:4.3)? What would distinguish two histories that still fit? When could we still arrange to record it? When could we observe it? To combine readings, establish what stays fixed. Include possible changes in the joint relation. Can we eliminate the unknown change when solving for the quantity of interest? If it still affects the answer, what bounds would suffice (§5.1)? Before repeating a measurement, ask what each possible reading could rule out and whether some reading would still leave the question open (§5.2). For a finite choice of tests and outcomes with a limit on the number of tests, [work back from the last opportunity](https://fpf.tools/C.28.CM:4.6.1). Can you choose the next test so that **every** result you might get leaves a way to finish? Try the continuations together. Where the next chooser cannot tell the histories apart in time, the same instruction must serve them all. Group the histories again if an earlier result is no longer available. When one participant observes and another decides, [what report would let the second act](https://fpf.tools/MMP.16:4.5.1)? For a confidence interval, [justify coverage under the stopping rule you use](https://fpf.tools/CMP.9:4.4). For an optional repeat, [compare the gain at each possible first result](https://fpf.tools/C.11.DUA:4.2.2) with the work, delay and opportunities lost.

**Would the distinction change the action?** Group histories by everything the operator can distinguish by the decision time. Different indications may leave the operator with the same report or with no report. In each group, which commands secure the effect throughout that group? A command common to all can make the remaining uncertainty immaterial. If there is none, would better information reveal a usable choice, or is the effect unattainable even in a known situation? Check also whether the operator must [remain free to choose the form of command](https://fpf.tools/B.5.MPC.IC:4.2).

For an absolute setting, determine which previous changes it replaces and which reference the device will use. For an increment, recover the state to which the device will add it. For **either** command, what might still change after it finishes and before we need the result? Keep earlier and later contributions together as they can occur in one history. Work back from [the tolerance on the total effect](https://fpf.tools/B.5.MPC.IC:4.4) before choosing what to observe or hold fixed (§5.4). Check any separate obligation to measure or explain what happened.

