---
chunk_kind: "child"
pattern_id: "C.16.MR"
pattern_title: "Construct a Measurement Relation"
section_id: "C.16.MR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.MR/C.16.MR__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.16.MR — Construct a Measurement Relation"
  - "C.16.MR:4 — Solution"
line_start: 67130
line_end: 67198
dependencies:
  - "A.3.3"
  - "B.5.FM"
  - "B.5.MPC.R"
  - "B.5.RC"
  - "C.11.DUA"
  - "C.16"
  - "C.26"
  - "C.26.1"
  - "C.29.2"
keywords:
---

### C.16.MR:4 - Solution

Fix the property and conditions of interest. Follow the production of the indication, combine the relations that connect it to the sought value, and retain the influences that can change its interpretation. Obtain a first conditional result or expose the missing relation.

#### C.16.MR:4.1 - Fix what the measurement is meant to determine

Specify the subject, Characteristic, Scale and conditions needed to distinguish the sought value. Include timing, location, population or averaging interval where they change the question. Use C.16:5.1-:5.2 for that specification.

At what step could the property change? Locate the target on the appropriate side of that step and determine which state the instrument can register. Either state may be the one we need. If the state observed differs from the one sought, establish the relation between them (§5.1). Decide what must be observed while the original state is still available (§5.2).

Name the receiving question. Estimating a value, deciding whether it exceeds a limit and detecting a change can tolerate different remaining uncertainty. This choice helps decide which influences are consequential.

#### C.16.MR:4.2 - Follow the production of the indication

Trace the interactions, transformations and sampling that lead to the indication. Use a supplied law, operation, conversion or calibration where it applies. Recover a missing construction (B.5.RC), develop a first model (B.5.FM) or identify the empirical relation still needed.

**What could the recipient get from this measurement?** Follow one possible sample from the instrument to the person or system using it. Which sample, from which source and time, would the reading describe? What would cause it to be saved, combined with others or left out? Include what the recorder uses to make that choice, even if the recipient never sees it. Follow the resulting [record](https://fpf.tools/MMP.16:4.2) through delivery. What could still arrive in time if the sample were missed or a later value replaced it?

**What changed on the way?** Follow the subject from the requested state to its state during measurement, then follow the instrument or observer from that state to the indication. Identify the quantity shared at each connection. For simultaneous interactions solve the relations together (§5.1). For successive stages substitute the result of one into the next. If calibration already relates the final indication to the original state under this procedure, applying the intervening change again would count it twice.

**Could the procedure do part of the work we meant to measure?** If the property concerns a choice, identify the alternatives the participant could still take after each instruction or demonstration. Could the procedure supply the same indication even if someone else made that choice? Could the participant have produced the same response without making the choice at all? Try following a [cue in the task or its timing](https://fpf.tools/A.15.11:4.3) alone. What trace of the attempt would distinguish that shortcut from the choice you want to assess? Trace what the participant could observe before committing, including the preparations for the test. Preserve evidence of [who made the choice](https://fpf.tools/C.26.2:4.3.1) while it is still available. A later attempt can address a different question if the first one changed what the participant could do.

For a statistical procedure distinguish the expected response from a realized sample. Establish how the probabilities depend on the property and conditions. Estimating or transferring them calls for the relevant subject methods.

#### C.16.MR:4.3 - Include the influences needed by the question

Ask which features of the arrangement can change the interpretation at the intended range or decision boundary. Relevant candidates include loading the subject, offsets, limited resolution, sampling, timing, saturation and dependence on environmental or operating conditions. Follow the procedure to choose among them.

Describe a consequential effect where it enters the relation. An offset at an instrument's input can propagate differently from an offset added to its displayed output. A known correction follows from that relation; an uncertain effect retains its uncertainty. Several effects can be modeled together when their combined contribution is sufficient for the use.

Retain an unknown influential value as unknown. Available bounds or a justified probability model can support a useful conditional answer. Do not assign zero solely because the influence has not been measured.

To judge an omission, bound how far the answer could move if the omitted influences acted together under the conditions of use. Include interactions. If the bound is smaller than the distance to a decision boundary in the same units, these influences alone cannot carry the result across it. Include remaining uncertainty before relying on that decision. An estimate requested in its own right must also meet its accuracy requirement.

#### C.16.MR:4.4 - Compose the relation and obtain a first result

Combine relations only after their shared quantities, units, stages and conditions agree. Use substitution, a joint equation system, a conditional response calculation or another operation appropriate to the supplied model. C.29.2 helps construct the computation when obtaining the consequence is itself difficult.

A direct formula for the sought value is convenient but not required. Keep an implicit relation when solving it needs additional information or when several sought values remain compatible. A computational procedure can express the relation when its steps and interpretation are available.

**How much of the distinction survives?** Take two proposed values of the sought property. Derive the difference they would make to the indication. For a stage with fixed relation `y = a + b x`, subtracting the outputs gives `b Δx`. Along a chain of such stages multiply the slopes. A zero slope erases the distinction along that path. If the recipient always gets the final number with an error of at most `ε`, a separation greater than `2ε` keeps the possible reports disjoint. At or below that separation the ranges can overlap. With variable influences, compare the jointly possible indications directly ([C.16.IR §4.2](https://fpf.tools/C.16.IR:4.2)).

For a fraction `p` of a population having a property, split the population into those with and without it. If the corresponding positive response rates are `s` and `f`, their contributions give `q = sp + f(1 − p)`. The slope is `s − f` while the rates stay fixed. Apply this once per stage, matching each rate to the population and time at which the property was assessed. With conditional probabilities this gives the expected fraction. With actual proportions the counts in each group must be possible, and an empty group contributes zero.

For the same population before and after a change, suppose at most a fraction `u` of those without the property gained it, and at most a fraction `v` of those with it lost it. The later fraction includes at least those who must have retained the property and at most all who had it plus all possible gains. Thus `(1 − v)p_before ≤ p_after ≤ p_before + u(1 − p_before)`. Use bounds on actual transitions for actual counts. Probabilities alone bound expectations instead (§5.2).

**Can we wait until after the change to count?** Suppose we need to know whether at least `k` of `N` had the property *before* the change, with `1 ≤ k ≤ N`. We will have only the exact later count. Can the change carry a population across the threshold?

* With `i` initially positive, at most `i + u(N − i)` can be positive later. This bound increases or stays level as `i` increases. For all counts below the threshold, check it at `k − 1`. If `u(N − k + 1) < 1`, even there the count cannot reach `k`.
* At least `(1 − v)i` remain positive. For counts at or above the threshold, check this bound at `k`. If `v × k < 1`, the count cannot fall below `k`, since it is a whole number.

When both conditions hold, apply the same threshold to the later count. When every starting count and every combination of gains and losses within the bounds is possible, we need both conditions. If the first fails, one gain from `k − 1` gives the same count as no change from `k`. If the second fails, one loss from `k` gives the same count as no change from `k − 1`. If other constraints rule out a history, [compare the cases that still fit](https://fpf.tools/C.16.IR:4.4).

**Could we inspect just some items early?** If a single gain or loss across the threshold is possible, which item could change? Work out whether two earlier states that differ on that item alone could leave the same later evidence. If so, what [must we still check before the change](https://fpf.tools/C.16.RM:4.3)? What if the user chooses the threshold after the change? For an exact guarantee at all integer thresholds consider two different original counts. Use the larger count as the threshold. The verdicts differ. So the evidence must determine the original count. Conversely the count answers all those questions. What can we [leave for the later observer to resolve](https://fpf.tools/C.28.IE:4.5)?

A repeating display poses a different problem. If one unit is added per event and the display repeats every `m` increments through distinct positions with no other changes, number the positions from `0` to `m − 1` in the order of advance. Subtract the initial position number from the final one. Add multiples of `m` to that difference and keep the sums in the admissible range of event counts. Every full period leaves the same display. With no other constraints, all remaining counts fit. To distinguish them, obtain a tighter bound or count the transitions from position `m − 1` to `0`. At a wrap the displayed change is `1 − m` instead of `1`, so the signed difference falls short of the event count by `m` for each wrap. Add `m` per transition to the signed difference (final position minus initial position), even if the shortest possible run already crosses zero. To infer a different quantity from the count, derive the relation for the interval actually observed, including what lies between its boundaries and the counted events (§5.3).

Carry uncertainty that can change the conclusion. C.16:5.4 gives its interpretation requirements; the mathematical propagation Method depends on the relation. Algebraic solvability alone does not determine whether a near-threshold decision is resolved.

#### C.16.MR:4.5 - Return the relation and its next useful use

Return the relation with the meanings of its inputs and sought value, the conditions that make it applicable, and the first result it supports. Preserve this information in the calculation, model or explanation being used; a new record is needed only when the receiving work requires one.

Can one estimate cover the compatible values within the requested tolerance? Even when the decision is settled, an estimate or explanation may still be due. If needed distinctions are missing, locate the first stage that loses them. Could an earlier observation survive that stage, or could a change in the procedure keep the responses apart? If the difference survives but falls within uncertainty, bound the reduction needed. Compare the attainable gain and cost with C.11.DUA.

When a discrepancy calls for repair, keep open the distinct possibilities of changing the subject model, the measurement model, the subject arrangement or the measuring arrangement. Additional mathematical detail is one option. Removing an unwanted interaction or restoring the specified procedure can be simpler.

Reopen the affected part when the target conditions, measuring procedure, calibration range or consequential influence changes. Use B.5.MPC.R when that change also affects connected physical, mathematical and computational work.

