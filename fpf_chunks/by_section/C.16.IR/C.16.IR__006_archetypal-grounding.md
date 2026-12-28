---
chunk_kind: "child"
pattern_id: "C.16.IR"
pattern_title: "Determine What a Measurement Indication Can Resolve"
section_id: "C.16.IR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.IR/C.16.IR__006_archetypal-grounding.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "C.16.IR — Determine What a Measurement Indication Can Resolve"
  - "C.16.IR:5 — Archetypal Grounding"
line_start: 66550
line_end: 66602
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

### C.16.IR:5 - Archetypal Grounding

#### C.16.IR:5.1 - One source, two loads and an unidentified influence

The voltmeter reads the voltage with the meter connected. Was the open-circuit voltage E at most 8 V? For E ≥ 0, finite internal resistance Rs ≥ 0 and meter resistance Rm > 0 the [ideal model](https://fpf.tools/C.16.MR:5.1) gives V = E·Rm/(Rs + Rm). A reading of 5 V at 1 MΩ gives E = 5 V·(1 + Rs/(1 MΩ)). Thus E ≥ 5 V. Both 5 V at Rs = 0 and 10 V at Rs = 1 MΩ fit.

**Change the load.** Repeating an ideal reading adds nothing if conditions stay fixed. Increasing meter resistance raises a positive reading when Rs > 0 and leaves it unchanged when Rs = 0. At 3 MΩ suppose we read 7.5 V. If E and Rs stayed fixed,

    V1*(1 + Rs/R1) = V2*(1 + Rs/R2)
    Rs = (V2 - V1)/(V1/R1 - V2/R2)   for a nonzero denominator.

This gives Rs = 1 MΩ and E = 10 V, ruling out E ≤ 8 V. Substitution returns both readings. If the denominator vanishes, return to the original equations. For two zero readings E = 0 and any allowed Rs fits.

**Can we still answer about the first moment if E changed?** Keep only Rs fixed. Write r for Rs in MΩ. In volts the two equations give E₁ = 5 + 5r and E₂ = 7.5 + 2.5r. Subtract. The drop d = E₁ − E₂, in volts, is −2.5 + 2.5r. Eliminating r gives

    E₁ = 10 V + 2d.

If the voltage could only fall or stay level, E₁ ≥ 10 V still settles the question. If it could rise by 1 V, r = 0.6 gives 8 and 9 V. With no change, r = 1 gives 10 V twice. Both fit the indications but give opposite answers. With changing Rs the elimination itself needs revision.

#### C.16.IR:5.2 - A saturated reading can settle one threshold

An ideal instrument reports r = min(y,10), where y ≥ 0 is a quantity expressed on the instrument's stated scale. For r = 10, every y ≥ 10 is compatible.

If the working question is y ≥ 8, the reading settles it. If the question is y ≥ 12, y = 10 and y = 13 are compatible cases with different answers. Reporting y = 10 as the determined quantity would lose that distinction.

Now suppose the reported reading follows `r = min(y,10) + e`, with -0.2 ≤ e ≤ 0.2. This error is applied after the clipping operation. For the same r = 10, the ideal clipped value can lie from 9.8 to 10. The compatible set becomes y ≥ 9.8: y = 9.8 with e = 0.2 is a feasible endpoint, and every y ≥ 10 fits with e = 0.

The reading still settles `y ≥ 8`. It leaves `y ≥ 10` open since both 9.8 and 10 fit. Keep *y* fixed and allow all combinations of errors within the same bounds. If the second reading is 10 again, both values still fit. If it is 9.7, the ideal clipped value must be between 9.5 and 9.9. Together the readings give `9.8 ≤ y ≤ 9.9`, so `y ≥ 10` is false (§4.5). No probabilities were needed. We could not have guaranteed this verdict before repeating the measurement. Now allow *y* to fall by as much as 0.1. An initial 10 followed by 9.9 also explains the readings 10 and 9.7. For the original value the threshold question is open again.

#### C.16.IR:5.3 - Combining counter remainders

A counter starting at zero advances once per event, without misses or resets. It records N modulo 16. A reading of 5 with 0 ≤ N < 100 gives N = 5 + 16k for integers k from 0 to 5. Thus N < 90, but 21 and 37 give different answers to N < 30.

A second counter starting at zero over **the same events** reports 4 modulo 17. Since 16 is one less than 17, we need 5 − k to leave remainder 4. Hence k = 1 + 17j and N = 21 + 272j for integral j. Only 21 fits. With N < 300, 293 fits too. A counter installed later needs a relation between its own interval and the earlier one.

#### C.16.IR:5.4 - Which uncertainty can we leave unresolved?

**A bound and a possible value.** Suppose a length in metres is `x` and satisfies `x² = 9`. A calculation that returns `0 ≤ x ≤ 4` leaves 2 inside the interval. Can the length be less than 2? Of the two roots only 3 is nonnegative. The question is settled. For a signed position the negative root could matter. A rotation limit or a restriction to passive resistance likewise needs grounds in the subject (§4.1).

**What remains after measurement?** Weighing a dry residue gives a lower bound on wet mass if the sample lost only water. Two samples with the same dry mass could have held different amounts of water. Weighing all the water removed from this sample would let us add its mass back. Drying another sample would require grounds for relating the two (§4.2).

**Which error affects the decision?** Return to the [pump in C.2.P §4.1.3](https://fpf.tools/C.2.P:4.1.3). The planner calls for inspection when the pressure rise is below 3 bar. This time the outlet and inlet gauges read 4 and 2 bar at the same operating point and against the same pressure reference, with stable additive offsets of up to 1 bar either way. In bar the true rise is `2 − (e_out − e_in)`. A common offset cancels. If all combinations are possible, the rise can be anywhere from 0 to 4. Apply equal pressure to both gauges. Their difference gives `e_out − e_in` even at unknown pressure. By §4.3 we need only know whether it exceeds −1 bar. At exactly −1 bar the rise is 3 bar and this rule does not call for inspection.

**Can the operator act?** Suppose a counter can reset during motion. For a target position, how closely must we know the original start from the new zero? For an increment, how far might the device have moved before it starts the increment? [The same current reading](https://fpf.tools/B.5.MPC.R:5.4) can leave both questions open. If a previous command can still move the device afterwards, include that movement for both choices. Return to §4.5 to decide which distinction to recover.

#### C.16.IR:5.5 - Which pass counts will settle a later question?

A first trial takes one item of each of three kinds. Each item either passes or fails. The buyer wants the rate these outcomes would give at a mix of one part of the first kind, two of the second and four of the third. Keep this mix fixed. Every combination of outcomes is possible. This calculation uses the trial results. Predicting performance on a new order would require further grounds (§4.4.1).

Two passes could give 3/7, 5/7 or 6/7. To find out whether the rate reached 5/7, one counter can cover the first two items. A pass on either together with a pass on the third suffices. Without the third, even both together fall short. Count the third separately. Any counter pooling the third with one of the others would hide a consequential swap. Let the item outside that pair pass. A pass on the third takes us to the threshold or above it. Moving that pass to the other member of the pair leaves just 3/7.

What if the buyer may ask for 6/7 instead, after the individual outcomes are gone? With the third passing, exchanging a pass between the first two now changes the verdict. For the two thresholds we need all three counters under §4.4.1. If we knew in advance that only 6/7 mattered, the second and third could share a counter. We would just ask whether both passed. A rule free to calculate before discarding the outcomes could store the agreed verdict directly.

