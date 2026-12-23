---
chunk_kind: "child"
pattern_id: "C.16.IR"
pattern_title: "Determine What a Measurement Indication Can Resolve"
section_id: "C.16.IR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.IR/C.16.IR__005_solution.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "C.16.IR — Determine What a Measurement Indication Can Resolve"
  - "C.16.IR:4 — Solution"
line_start: 62893
line_end: 62984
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

Construct the cases compatible with the indication and relevant conditions. Obtain the sought values represented by those cases, retaining the distinction between feasible cases and bounds that contain all solutions. Use that result to answer the question.

#### C.16.IR:4.1 - Fix the sought distinction and available relation

State the quantity or property being sought, its subject and conditions, and the question that depends on it. Distinguish the state before measurement, the state during interaction and the reported indication when they differ. For the voltmeter case in :5.1, the target is open-circuit source voltage, while the reading is the voltage with the instrument connected.

Recover the relation used to interpret the indication, including the domain of each unknown, relevant calibration, influences and error assumptions. Keep a known input as known and an unknown influence as a variable. Derive a missing contribution with C.16.MR before treating it as part of the available relation.

A domain restriction needs its subject meaning. Positive length, a known rotation range and a passive resistance bound can exclude mathematical solutions when those conditions hold. An inconvenient branch is a reason to inspect the model, not a reason to drop that branch.

State whether the receiving question needs a point value, an interval, a threshold decision or a comparison. This selects which remaining differences matter.

#### C.16.IR:4.2 - Construct the jointly compatible cases

Substitute the indication into the relation. Include the domains, calibration and error conditions. For multiple readings identify what is shared, what can change and what constrains the change.

**Was that the original state?** [Work back](https://fpf.tools/C.16.MR:4.2) through the observation and the change to the subject. Which states could have yielded this indication? Which earlier states could have led to those? Carry shared unknowns through both steps. If a calibration already relates this reading to the original state, use it directly.

For example, weighing a dry residue can settle a question about the wet sample. Suppose the only change was loss of water. Then the original mass was at least the dry mass. If the recovered water accounts for the entire loss, add its mass back. If only the residue survives, two initial water contents could leave it in the same state. Even a perfect new weighing of that residue cannot distinguish them. A replacement sample needs its own relation to the original.

With bounded error, include the unknown error in its stated range. If a relation gives an ideal indication f(x,z), x is the sought value, z contains influential unknowns and r is the reported reading, a common model is:

`r = f(x,z) + e, with e in the supplied error range.`

Use that equation only when additive error describes the indication convention. An error before clipping, an error after clipping and a missed event can require different relations.

A mathematical expression for the compatible sought values is:

`S(r) = {x : there exist admitted z and e for which r = f(x,z) + e}.`

An implicit relation can be used in the same way without converting it to a single-valued function. Retain dependencies among unknowns: independently combining their separate ranges can introduce cases excluded by their joint relation.

A probability model supplies a different additional contribution. Values inside a bounded-error range have no assigned likelihood merely from membership in that range. A confidence interval or posterior distribution requires its corresponding statistical method and assumptions.

#### C.16.IR:4.3 - Obtain values or bounds without losing alternatives

Try elimination, a direct bound or a small finite calculation. Estimate the work before enumerating cases (§5.3). For a harder numerical formulation see C.29.2.

During elimination, preserve the conditions of each operation. Dividing by an unknown expression can discard its zero case. Squaring an equation can admit additional roots. Test the retained cases in the original relation and domains. Finding one root establishes a possible case; uniqueness requires an argument covering the admitted domain or a sufficient justified restriction.

**Which errors still matter?** After substituting the readings, collect all terms from the same unknown influence before bounding the result. For an affine expression `y = y₀ + Σ cᵢ eᵢ` with `|eᵢ| ≤ Bᵢ`, the deviation from `y₀` is at most `Σ |cᵢ| Bᵢ`. A zero coefficient removes that influence. If all combinations are possible, choosing each error at its limit with the sign of its coefficient reaches the upper endpoint. Reversing all signs reaches the lower. Otherwise these may be outer bounds. A common calibration certificate alone leaves open which errors had the same value.

For example, take the pump in C.2.P §4.1.3. The outlet and inlet gauges read 4 and 2 bar at one operating point. Suppose each shows true pressure plus a stable offset within ±1 bar. In bar, the true rise is `2 − (e_out − e_in)`. A common offset cancels and leaves a rise of 2. With separate offsets and all combinations possible, the rise can be 0 to 4. For a rise below 3 the planner schedules inspection. So the planner needs only to know whether `e_out − e_in > −1`. Apply the same pressure to both gauges while the offsets hold. Subtract the inlet gauge reading from the outlet gauge reading. This gives the offset difference even if you do not know the applied pressure. Later drift could defeat this recovery.

Return to the quantity needed. Other influences may stay unknown when every compatible case gives the same answer. In §5.1 two zero readings settle the voltage while leaving internal resistance open.

**If a full solution costs too much**, distinguish a feasible case satisfying all conditions from an outer bound containing every solution. Two feasible cases can prove ambiguity. A bound entirely on one side of a threshold can settle it. A bound straddling it may just leave the calculation unfinished. For example, if x ≥ 0 and x² = 9, the bound 0 ≤ x ≤ 4 straddles 2 but only x = 3 fits.

Use a validated enclosure method when the conclusion depends on retaining every solution through numerical calculation. Ordinary sampling can discover a counterexample but can miss another branch. When computation has not established existence, completeness or a needed bound, retain that limitation in the answer instead of interpreting solver termination as the missing result.

#### C.16.IR:4.4 - Test what is resolved for the receiving question

For a point value, do all compatible cases agree? For a threshold, test the condition throughout that set or a sufficient outer bound. First establish that a case exists. To show ambiguity exhibit two feasible cases with the same readings and different answers. A bound crossing the threshold alone leaves that open.

An empty set signals a conflict among readings, model and domain. A failed search can leave consistency open. Check recording, uncertainty and a possible change of subject. After a change of readings, uncertainty, calibration or domain, recover the feasible set. If it is a nonempty subset of the earlier set, the old bounds on the same quantity still hold. Justify them separately for any additional cases. Recalculate when the verdict or requested range needs it. Sensitivity within one branch and ambiguity between branches can require different remedies.

**Can we separate a change of rate from a change of mix?** Ask what the new rates would have produced at the old mix, or price the new mix at the old rates. The choice depends on [whose costs, contributions or savings you are trying to explain](https://fpf.tools/Library.Reference:1.1.9). In either order the quantity to recover is an **intermediate total** `H`. More generally, take totals `A` and `B` and apply just the first change of interest to A on a comparable basis. Then

`B − A = (H − A) + (B − H)`.

With both totals fixed, shifting H adds exactly as much to one part as it takes from the other. So the split is identifiable exactly when H is. In a longer chain recover each intermediate total from the start and the preceding differences. If a stage has no defensible meaning, combine stages or leave that split open. A causal interpretation requires separate evidence.

**Which records would suffice?** For a weighted sum H try moving an amount `d` within a reported group from weight `a` to weight `b`. H changes by `d(b − a)`. Equal weights let you use just the group total. If this transfer can occur by itself, unequal weights require a distinction for exact recovery. With restrictions compare feasible reallocations.

##### C.16.IR:4.4.1 - Which counts can we pool and still compare rates?

What would the success rate be at a different mix? Each observation succeeds or fails once, the kinds partition them and their sizes `nᵢ > 0` are known. Check the reported total against those sizes. With target shares `wᵢ ≥ 0` summing to one and counts of successes `sᵢ`, the rate is `Σ wᵢ sᵢ/nᵢ`. Thus each success has weight `wᵢ/nᵢ` in §4.4.

**With just a total**, fill the lowest weights first for a lower bound, highest first for an upper bound. Any move to a cheaper open place lowers the sum. With unrestricted outcomes both extremes are attainable, so opposite verdicts leave a threshold open. One lower bound above the other's upper bound establishes a higher rate. This is necessary too if those extremes can coexist. Restrictions may exclude an extreme (§4.2).

**Which counters should we keep?** Before observing outcomes, allow all binary assignments and count each observation once in one group. Imagine a borderline pass. Could exchanging one success and one failure tip the verdict? That is how [voting theory distinguishes the influence of two voters](https://arxiv.org/pdf/1411.0944#page=3). Apply the exchange to the comparisons you promise. Pool two observations exactly when no assignment of the remaining outcomes lets a swap change any required answer.

* If swaps AB and BC are harmless, so is AB, BC, AB, which swaps A and C. Swaps within each resulting group connect all allocations with its count. To recover the answers, place its successes anywhere inside it. A harmful swap within a counter would be invisible. So these are the coarsest groups.
* For exact rates compare the [weights](https://fpf.tools/MATH.11:4.3) at every required mix. If all mixes matter, count each kind separately.
* For a threshold verdict of at least `T`, separate weights `a < b` exactly when the other successes can contribute `T − b ≤ s < T − a`. Adding `b` reaches the threshold where `a` falls short.

**Which pairs need testing?** For one threshold, sort contributions. Only test neighbours. With all other outcomes fixed, put one success among three ordered contributions. If exchanging the extremes never matters, the middle placement gives the same verdict. So too for one failure among the three. Thus interchangeable observations form consecutive groups. For several thresholds or mixes sort separately for each comparison. Keep observations together only if they are interchangeable in all of them.

**Can we afford the calculation?** Constant verdicts require no count. For positive integer threshold `T` and nonnegative integer contributions in exact common units, keep a row of `T` bits, initially marking only zero. For each observation outside the pair, shift a copy by its contribution and merge the marks, discarding sums at least `T`. A mark means that some subset so far gives that sum. Is any mark in the interval above? The work per pair is at most the number of observations times `T` bit positions. Scaling fractions exactly can make `T` enormous. If so, use the grouping for exact rates. It can keep extra counters.

**Two populations, both rates at both mixes.** Let `pᵢ` and `qᵢ` be the observed fractions of each kind in the respective populations, all positive. Then a success in the first population of size `N` has weight `(qᵢ/pᵢ)/N` at the second mix. The reverse uses reciprocal ratios. Thus pool equal ratios and keep one count per pool per population. The same counts serve every mixture of these mixes.

With [overlapping counters](https://fpf.tools/C.29.1:4.4.1), unchanged totals can require several exchanges together. For a missing kind with positive target share seek other evidence or bound the missing contribution. To predict a rate at a new load or with other people, justify the transfer separately.

#### C.16.IR:4.5 - Choose the useful return

Return the value, range or comparison with the conditions that support it. Stop when it is sufficient for the intended use. A lower bound can be more useful than an unnecessarily precise estimate.

[What could disappear while we calculate](https://fpf.tools/C.16.RM:4.3)? In §4.2 we might need to retain the water now. If a bound is inconclusive, try tightening it. If two answers fit, that may settle the question of identifiability. For a more definite answer, look for an observation that would separate them. In §5.3 both counters had to cover the same events. Use C.11.DUA to weigh the gain against the work. Consider acting under uncertainty or leaving the question open. B.5.MPC.R connects physical, mathematical and computational revisions.

