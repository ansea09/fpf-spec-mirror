---
chunk_kind: "child"
pattern_id: "C.16.RM"
pattern_title: "Repair a Measurement Model or Arrangement"
section_id: "C.16.RM:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.RM/C.16.RM__005_solution.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.16.RM — Repair a Measurement Model or Arrangement"
  - "C.16.RM:4 — Solution"
line_start: 67252
line_end: 67362
dependencies:
  - "B.5.MPC.R"
  - "B.5.RR"
  - "C.11.DUA"
  - "C.16"
  - "C.16.IR"
  - "C.16.MR"
  - "C.28"
  - "C.29.2"
keywords:
---

### C.16.RM:4 - Solution

Follow the disagreement from the wanted result through the indication-producing relations. Compare changes at the contribution that matters, choose a sufficient available repair, and use the revised relation to obtain the result needed by the work.

**What must we determine, and for which occasion? → How did we get this indication? → What else could have produced it? → What could we learn by changing the model, computation or arrangement? → What would that change erase? → Which repair would suffice, and can we carry it out in time? → Make the change and check the result. → What can we now establish?**

The starting point can be a known fault, an unexplained discrepancy or a proved inability to distinguish the needed cases.

#### C.16.RM:4.1 - Align the comparison and target

State the quantity or distinction sought, its subject, occasion and operating conditions. Convert units where appropriate. If the preparation, scope or interval differs, what relation would justify the comparison? For a discrepancy, put the expectation and the indication on a comparable basis. For an unresolved question, see which values would give different answers (§5.2).

Recover how the indication was produced and interpreted. Separate an observed disagreement from an assumed explanation. A correlation with an operating condition can arise through the subject, the instrument or their interaction. Follow all three paths before deciding which to change (§5.1).

Use C.16.MR when the measurement relation itself is missing. Use C.16.IR to find which alternatives fit an available relation and which distinction remains unresolved. A sufficient bound may already answer the question and end the repair attempt.

#### C.16.RM:4.2 - Locate the contribution that could change the answer

Work back from the indication. Trace the prediction forward if there is one. To investigate ambiguity, start instead from a value compatible with the reading (C.16.IR §4.2) and try a value that would change the requested answer. At each step in the table below, ask what the procedure assumed and what might actually have happened. Compare the explanations you can obtain that way. Keep the indication and established conditions fixed. If you alter the sought value on one account, what else would have to change to leave the reading unchanged? Derive that change from the measurement relation and check whether it is possible. An admissible compensation locates something to hold fixed, observe separately or cancel. Ruling one out narrows the search. If no account fits, trace each incompatible value or relation to the observation, calibration or physical assumption that supplied it. Check which preparation and time each concerns and how they are related before choosing what to change.

| Possible repair location | What to inspect | A useful change |
| --- | --- | --- |
| Subject model | Which interaction, boundary or varying condition is omitted from the predicted quantity? | Include a background contribution or the dependence on the actual preparation. |
| Instrument model | How does the instrument respond in the range and conditions used? | Include loading, offset, saturation or a calibrated nonlinear response. |
| Computation | Does the implemented operation evaluate the intended relation with its units, domains and required accuracy? | Correct a unit conversion, retained branch, numerical approximation or aggregation interval. |
| Subject arrangement | Can a relevant condition be controlled while retaining the target or a usable relation to it? | Shield an unwanted input or hold a consequential condition stable. |
| Measuring arrangement | Can a different interaction or indication distinguish the needed alternatives? | Change the input resistance, operating range, observation timing or reference measurement. |

Use the subject method to establish the law or diagnosis that warrants a proposed change. An influence can enter in several places. Trace its effects together. Could changing it to test one explanation disturb another contribution (§5.1)?

Suspect a computational fault? Derive what the calculation should return. Compare units, intermediate results and branch conditions on the affected input. Use a separate known-answer case if you need to isolate or exercise an operation. Test the adequacy of the underlying relation separately (§5.3).

#### C.16.RM:4.3 - Compare changes by their predicted contribution

Compare feasible changes on the **same target**. Revise the relation for each change. What would it let us determine and what evidence could it erase? A new parameter can represent a missing effect yet remain unknown. A physical change can remove that effect or reduce it enough to bound it.

**Can one change remove several unknowns?** Write the indication with and without the contribution sought. If the other terms are unchanged and additive, subtraction cancels them together. If you suppress an unwanted term instead, write what remains. Can you now recover the target with the other contributions known or eliminated? If not, which combinations still fit both readings? If a repair also multiplies the target by a factor, use the revised sensitivity. For exact recovery by division the factor must be known and nonzero. A range bounded away from zero may suffice for a bound (§5.1). Check the consequences of drift with [C.16.IR §4.3](https://fpf.tools/C.16.IR:4.3).

**Would repeating the measurement help?** Update the possible answers using all the readings together. A new reading may exclude an answer even at the same tolerance ([C.16.IR §5.2](https://fpf.tools/C.16.IR:5.2)). For a guarantee, can two alternatives that matter still produce the same sequence? If so, no rule using just those readings can always tell them apart. A stable unwanted contribution survives averaging. If every error could have the same extreme value, the average can retain that full error. A tighter error bound can rule out extreme cases. A probability claim about the benefit of averaging needs a justified model of how the errors vary together. Try varying the setting, the timing or what is present when the reading is taken.

**How much improvement is enough?** For an earlier quantity with an inclusive upper limit, bound its later value, then add an upper bound on the amount by which it could have fallen. Hence the gap from the later upper bound to the limit tells you how much fall this argument can allow (§5.2). If the result is inconclusive, check the joint restrictions before requiring a more accurate instrument. To find which ceilings on the fall suffice, temporarily set that restriction aside. Keep all other conditions. In which compatible histories did the earlier value exceed the limit? If none did, this restriction is unnecessary. For each violation subtract the later value from the earlier one. A rise gives a negative difference. If these differences have no finite lower bound, no finite ceiling on the fall excludes every violation. Otherwise find [the greatest lower bound of the differences](https://fpf.tools/Library.Reference:1.4.26). Every smaller ceiling rules out all violations. Every larger one permits some violation, since it cannot be another lower bound. Equality permits a violation exactly when some violating history attains the bound. With the proposed restriction restored, check that some history remains possible.

**Will a new reading settle the question whatever it shows?** Hold fixed what we know now. Take one candidate setting. For each answer still possible, which reports could the recipient get by the deadline? Consider each report together with whatever else the recipient will know then. Allow for what the procedure does to the subject and any evidence it preserves or destroys. Where two answers fit the same body of evidence, this setting cannot guarantee an exact answer. Otherwise the evidence identifies the answer in every case. Check that the recipient can make that inference in time.

If the earlier evidence will remain available unchanged, try one extra numerical reading. Compare the ideal indications for every pair of compatible cases with different answers. Suppose each indication can incur any additive error from `−e` to `+e`, and this reading supplies all the new evidence. An absolute difference **greater than** `2e` separates the pair. Otherwise the midpoint of the two indications could be reported in either case. Look for one feasible setting that separates every required pair (§5.2).

If the ideal indication varies continuously across a sharp limit and cases on opposite sides can approach the same point, the difference can be smaller than any positive `2e`. Even very small errors can then prevent a guaranteed verdict. Check for a known gap between the possible cases, a different observation or a way to act when the verdict remains open. If the subject can change before we measure it, [work out what a later count can tell us](https://fpf.tools/C.16.MR:4.4).

Prefer a reference observation, an existing contrast or a small reversible change when it can settle the repair choice. If two explanations predict the same indication under every condition of the proposed test, a deterministic reading cannot distinguish them. For probabilistic predictions compare likelihoods for the recorded value, or the probabilities assigned to its reported interval or category, as appropriate. A result possible under both explanations can still favor one. For each possible report, including no report in time, what could we still do or investigate? What could we do now? Include any evidence the measurement itself might destroy ([C.28.CM §4.6.1](https://fpf.tools/C.28.CM:4.6.1)). For optional tests, [compare the gain](https://fpf.tools/C.11.DUA:4.2) with effort, delay and work displaced.

The needed conclusion sets the reach of diagnosis. Replacing a defective assembly and obtaining the required response may restore the measurement without identifying which internal component failed. Retain the unresolved cause if later reliability, maintenance or causal explanation depends on it. Use C.28 when the required result is a causal attribution.

**What will be lost when we put things right?** Work back from the intended use. Could two different original states leave identical evidence after the change? Include surviving traces elsewhere. [What would even a perfect later observation fail to distinguish](https://fpf.tools/C.28.CM:4.6.1)? Look for an unchanged reference, an earlier reading or a comparison still possible with both arrangements. Check [which changes still permit an answer](https://fpf.tools/C.16.IR:4.2). If you must restore the measurement and someone else has to establish the original reading, [what will reach that person](https://fpf.tools/C.28.IE:4.3)? To explain why an indication changed, include effects on both subject and instrument.

**What should we measure while we still can?** Start with the readings that will remain available. Express each in terms of the original quantities and any intervening changes. Reuse the same unknown wherever its value persists. What could still vary without changing any of these readings? If the surviving evidence suffices even allowing for error, no extra reading is needed for that inference. Carry out any required observations.

**Find the missing part of the answer.** Suppose the ideal readings and the quantity sought are linear combinations of finitely many unknowns, with known coefficients and offsets. Solve one reading equation for an unknown with a nonzero coefficient. Substitute throughout, including in the quantity sought. Repeat until no other unknown can be eliminated. Keep any consistency conditions on the readings. The quantity sought now consists of a known offset, a weighted sum of readings and possibly a remainder in the free unknowns. Check [which joint changes are possible](https://fpf.tools/MMP.11:4.2). [Two different values of the remainder at identical readings](https://fpf.tools/MMP.12:4.2) rule out exact recovery. A bound can still settle a threshold.

**Design one extra reading.** Express its coefficients in terms of the settings you can choose, such as time, input or reference. If taking it changes the later observations, [derive their equations again for that sequence](https://fpf.tools/MMP.16:4.2). If a remainder persists, apply the substitutions for that sequence to the extra reading. To recover the remainder by a weighted sum, pick one of its nonzero coefficients. The corresponding coefficient in the extra reading must be nonzero for this match. Divide the first by the second. Multiply all remaining coefficients of the extra reading by that ratio and equate them to the corresponding coefficients of the remainder. Include zeros for unwanted influences. Solve these conditions for settings feasible with the information available before the change. Subtract the extra reading’s known terms, multiply the difference by that ratio and add it to the part of the answer already determined.

**When is the match necessary for exact recovery?** Hold the ideal later readings fixed. Suppose the remaining unknowns can vary independently in an open neighbourhood in real space. Without a match the extra equation either removes no unknown or leaves some unknown with a nonzero coefficient in the answer after substitution. Vary it slightly within that neighbourhood and adjust the eliminated ones by substitution. All readings stay fixed while the answer changes. For discrete or otherwise restricted values, check the admissible cases directly.

**Will the setting give the required accuracy?** Collect the final weights `wᵢ` on all the readings, including the extra one. With exact coefficients and offsets, additive errors of magnitude at most `eᵢ` contribute at most `Σ |wᵢ| eᵢ` by the triangle inequality. [Combine contributions from a shared error first](https://fpf.tools/C.16.IR:4.3). Uncertain coefficients need their own joint bounds. To obtain other weights, equate the weighted sum of the readings’ coefficients for each unknown to its coefficient in the target. Subtract the reading offsets before combining and restore the target offset.

**Can we allow drift without measuring its rate?** If an unwanted contribution is constant plus a fixed but unknown rate times elapsed time, it contributes two terms. To cancel both, the weights on the affected readings must sum to zero and their products with the respective times must sum to zero, assuming the drift enters each with unit coefficient. Keep the target coefficient as well. Choose observation times or settings that let us meet these conditions. Compare the error bounds of the resulting estimates. A setting can distinguish the target exactly in the ideal model and still leave too much uncertainty (§5.1).

**Can any estimate meet the tolerance?** Even when the ideal readings determine the answer, check the [values compatible with each possible report](https://fpf.tools/C.16.IR:4.2), including errors and joint restrictions. An actual report with no compatible case calls the report or assumptions into question. If the quantity is a scalar and any real estimate is allowed, take the midpoint of finite lower and upper bounds. If the span is at most twice the allowed absolute error, every compatible value lies within tolerance of that midpoint. If only the outer bounds are too far apart, try tightening them. If the actual span is larger or unbounded, two compatible values differ by more than twice the tolerance. No one estimate can serve both. For a guarantee, choose a feasible setting with a usable estimate for every report it can yield.

**What must we keep now?** Can the earlier and later observations together give the required answer? Suppose they determine one exact answer, all combinations are possible and the message is the only early evidence retained. Assume the message cannot affect the later observation. Hold a possible later reading fixed and compare the answers for different early readings. Group early readings together exactly when their answers agree for each possible later reading considered in this way. The answer may change with the later reading. One message per group suffices. Different groups need distinct messages because some later reading requires different answers. If only certain combinations are possible, separate two earlier readings whenever some later reading can accompany either and would change the answer. For an estimate within tolerance, look instead for one acceptable estimate across the possibilities the recipient cannot distinguish (C.29.1 §4.4). Can the first observer tell which message to send? Can the recipient obtain and use it in time?

**When may inspection stop?** We must decide whether at least an agreed number of items passed originally. Some original results will be available to the recipient only later. The others can be inspected now and only our message about them will survive. Suppose all combinations are possible. Each inspection reveals one original result without affecting the work. The recipient will learn just the message and the later results. Neither the time we stop nor any other trace conveys information.

Subtract the early passes from the requirement. Group nonpositive needs as “enough” and those greater than the number available later as “impossible”. Keep each other need separately ([C.29.1 §4.4](https://fpf.tools/C.29.1:4.4)). To prove this is necessary, represent “enough” by zero and “impossible” by one more than the later supply. For two distinct possible needs the smaller is always attainable later. Exactly that many later passes give opposite verdicts. Conversely, comparing the message with the later count gives the right verdict. Count only messages that can occur (§5.4).

Compare the messages if all remaining early items pass and if none pass. The need can only decrease as passes accumulate. Agreement at the two extremes lets us stop. If they differ, no message chosen now could serve both. The same test works when earlier results guided which items to inspect.

**Who sets the threshold, and when?** If the recipient can choose any whole number from zero to the total after inspection, any difference in early counts matters. Fix the same later results and take the larger original total as the threshold. The evidence must distinguish the two counts. Conversely, the early count suffices alongside the later results. If the later measurement instead covers the same items after a change, [what could its outcome let us omit now](https://fpf.tools/C.28.IE:4.5)?

When we know which readings to retain but the reader cannot use them jointly in time, reconsider the message. Could we send the result of a calculation instead? Account for the time to do it and which questions it would leave open.

**What if the change can affect just one item?** Did at least `k` of `N` items originally pass, with `1 ≤ k ≤ N`? We know which results will stay unchanged and which are at risk. Can we trust the later results enough to skip some early inspections?

Suppose any initial arrangement is possible. Each early inspection tells us one original result without affecting what can happen. We can read the final state of every item but will have no other evidence of the change. Every starting arrangement can also stay unchanged. For each item at risk, suppose that with exactly `k − 1` passes among all the **other** items, that item alone could change a failure to a pass, or a pass to a failure, however those other passes are distributed. One direction suffices.

* Stop when we know of `k` original passes or `N − k + 1` original failures. We can also stop once every item at risk has been checked. The unchanged results can wait.
* Otherwise take any unchecked item at risk. Among the others we can still place exactly `k − 1` original passes while respecting all our inspections. Give the chosen item opposite original results in two histories. Change it in one and leave it alone in the other. Even the identities of the final passes agree, yet the original verdicts differ.

So if we are short of both stopping counts and any item at risk remains unchecked, we cannot stop now and promise a verdict. We might reach a stopping count on the very next inspection. This holds even when the earlier results guided whom to check next. A later reading may still settle the question **for a particular outcome** ([C.16.MR §5.2](https://fpf.tools/C.16.MR:5.2)). If the change leaves a trace, if some items can change only together or if inspection itself affects the work, [compare the histories under the proposed procedure](https://fpf.tools/C.28.IE:4.2) again.

#### C.16.RM:4.4 - Carry the selected repair through the measurement

Keep the target and receiving question fixed while revising the selected contribution. If an alternative target or operating condition is acceptable, make that change part of the receiving decision and derive the relation for the new use.

For a model repair, include the consequential influence and obtain its value, range or relation from available information. An added correction term needs that basis. Carry any remaining uncertainty into the sought result.

For a computation repair, correct the operation and recalculate the affected results from retained inputs. Reuse observations whose meaning and conditions still fit. Identify outputs that depended on the incorrect operation so that subsequent comparisons use the repaired result.

For an arrangement change, derive how preparation, interaction, indication and calibration are affected. If the change suppresses an influence and also alters sensitivity to the target, include both effects and their uncertainty. Establish that the revised arrangement preserves the target or supplies a justified way back to it (§§5.1–2).

A planned change supports a conditional result. Once performed, use the resulting observations and conditions to interpret that measurement. Older observations can still answer their original question or be reinterpreted through a supported revised relation.

#### C.16.RM:4.5 - Test the repaired contribution at the needed scope

Start with the effect the repair should have. Compare the suspect and revised procedures on the affected input. If you need a revealing case, trace what changed in the relation and look for inputs in the range of use where that change affects an answer or its uncertainty. Compare the predictions, including the error bounds. Two procedures can give the same displayed value and differ in how closely it determines the quantity you need. Can the available reference or observation resolve that difference? For a computation, derive the expected result independently from the intended relation on the affected input. For an omitted influence, hold the others fixed or account for them. For an arrangement change, establish what actually happened to the subject and instrument. If the disputed quantity itself has changed, recover what links the two occasions before judging the repair. If an independent reference is available, compare its result with the one the repaired procedure gives under the same conditions. What difference would count against the proposed repair once the uncertainties of both results and their dependence are allowed for?

Recalculate under the revised relation with its consequential uncertainty (C.16.IR). A closer match can still leave rival answers. For a range claim cover the intervals as well as any critical boundaries. A monotonicity argument may let endpoints settle an interval. Where the result remains open, revisit the influence, narrow the claim, change the use by agreement or stop.

#### C.16.RM:4.6 - Return the usable result

Give the supported value or comparison, applicable conditions and consequences. Reach those who may still rely on the old interpretation with the correction and the grounds they may receive. This can settle the present use. Check whether a wider investigation or explanation is due. For an optional one, compare what it could establish with the cost.

