---
chunk_kind: "child"
pattern_id: "C.16.IR"
pattern_title: "Determine What a Measurement Indication Can Resolve"
section_id: "C.16.IR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.IR/C.16.IR__005_solution.md"
commit_sha: "d3212970e4c6348277db705d37a2d7ec3b9ef787"
heading_path:
  - "C.16.IR — Determine What a Measurement Indication Can Resolve"
  - "C.16.IR:4 — Solution"
line_start: 62997
line_end: 63064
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

Construct the cases compatible with the indication and relevant conditions. Obtain the sought values represented by those cases, retaining the distinction between feasible examples and bounds that contain all solutions. Use that result to answer the question.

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

**If a full solution costs too much**, distinguish a feasible example satisfying all conditions from an outer bound containing every solution. Two feasible cases can prove ambiguity. A bound entirely on one side of a threshold can settle it. A bound straddling it may just leave the calculation unfinished. For example, if x ≥ 0 and x² = 9, the bound 0 ≤ x ≤ 4 straddles 2 but only x = 3 fits.

Use a validated enclosure method when the conclusion depends on retaining every solution through numerical calculation. Ordinary sampling can discover a counterexample but can miss another branch. When computation has not established existence, completeness or a needed bound, retain that limitation in the answer instead of interpreting solver termination as the missing result.

#### C.16.IR:4.4 - Test what is resolved for the receiving question

For a point-value question, test whether all compatible cases agree on that value. For a threshold or other condition, test whether it holds throughout the compatible set or a sufficient outer bound. Establish that the premises admit a case before using such a bound as the interpretation of a measurement; substitution of an available feasible case may suffice.

To establish that the readings leave two answers possible, find two cases that satisfy all the readings, shared parameters and domain conditions and give different answers. If the calculation has only produced a bound spanning both answers, try to find such cases or sharpen the bound. Report which possibility is still untested when neither calculation succeeds.

Separate a proved empty compatible set from a search that has not found a case. An empty set shows that the combined readings, model and conditions are inconsistent. Locate a consequential conflict; the cause may be a recording error, a changed subject, an unsuitable error bound or an inadequate measurement relation. A failed search instead limits the computational result.

A point result under ideal data can broaden when input uncertainty is restored. After a reading, calibration coefficient or domain changes, compare the revised compatible cases with the grounds for the earlier answer. If the revised cases form a nonempty subset of the earlier admissible cases, the earlier bound still holds throughout that subset and may settle the same threshold question. If additional cases are admitted, establish the required conclusion for those cases too. Recalculate when the change affects the needed conclusion or the commission requires the revised range itself. Numerical sensitivity and branch ambiguity can require different remedies.

#### C.16.IR:4.5 - Choose the useful return

Return the value, range or comparison with the conditions that support it. Stop when it is sufficient for the intended use. A lower bound can be more useful than an unnecessarily precise estimate.

[What could disappear while we calculate](https://fpf.tools/C.16.RM:4.3)? In §4.2 we might need to retain the water now. If a bound is inconclusive, try tightening it. If two answers fit, seek an observation that separates them. In §5.3 both counters had to cover the same events. Use C.11.DUA to weigh the gain against the work. Consider acting under uncertainty or leaving the question open. B.5.MPC.R connects physical, mathematical and computational revisions.

