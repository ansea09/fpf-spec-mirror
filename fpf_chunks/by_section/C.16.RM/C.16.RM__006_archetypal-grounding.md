---
chunk_kind: "child"
pattern_id: "C.16.RM"
pattern_title: "Repair a Measurement Model or Arrangement"
section_id: "C.16.RM:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.RM/C.16.RM__006_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.16.RM — Repair a Measurement Model or Arrangement"
  - "C.16.RM:5 — Archetypal Grounding"
line_start: 67363
line_end: 67449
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

### C.16.RM:5 - Archetypal Grounding

#### C.16.RM:5.1 - Separate a beam from background and detector offset

A detector reading rises as the room gets warmer. Is the beam brighter, is more background reaching the detector or has its response changed? A lamp used to warm the room could also illuminate the detector. Check the beam and temperature response separately or keep both effects in the model (§§4.1–2).

The wanted quantity is the optical power I from a beam at a detector. A supplied linear response model is:

`r = g*(I + A) + b.`

Here A is the ambient optical power reaching the exposed detector, g = 2 mV/mW is a known response coefficient and b is an electronic offset. The detector is unsaturated, and g and b remain unchanged across all three observations. A remains unchanged between the two exposed readings; the opaque cap blocks both optical contributions:

| Condition | Reading |
| --- | --- |
| Beam on, receiver exposed | 12 mV |
| Beam off, receiver exposed to the same ambient light | 6 mV |
| Opaque cap over the receiver, excluding beam and ambient light | 2 mV |

The capped reading gives b = 2 mV. Subtracting only this offset from the beam-on reading and dividing by g gives 5 mW. That is I + A; it leaves the wanted beam contribution mixed with ambient light.

Use the exposed beam-off reading to cancel both unchanged contributions:

`I = (r_on - r_off)/g = (12 - 6) mV / (2 mV/mW) = 3 mW.`

The same observations give A = (6 - 2)/2 = 2 mW. Substitution reconstructs all three readings. The repaired interpretation supplies I using observations already available.

A possible arrangement repair is to shield the receiver from ambient light while preserving the beam at the detector. Under A = 0 and the same g and b, a new beam-on reading of 8 mV would also give I = 3 mW. That value is conditional until the new measurement is performed. If the shield also alters the alignment, check where the beam lands. If a strong beam saturates the detector, an attenuator could bring the response back into its linear range. Establish the transmission fraction and its uncertainty to work back to the original power (§4.4).

Suppose instead that the shield removes ambient light but transmits a known fraction alpha = 0.9 of the original beam. With the same g and b, a new reading of 7.4 mV gives (7.4 - 2)/2 = 2.7 mW for the transmitted beam. Recover the original beam through the changed relation:

`I = (r - b)/(g*alpha) = (7.4 - 2)/(2*0.9) = 3 mW.`

If the transmission fraction is unknown, this new reading alone leaves the original beam unresolved. The earlier on/off observations still support their result of 3 mW. The shield's changed interaction must be included in any conclusion drawn from the new measurement.

**What if we are about to fit the shield?** Suppose we have kept only the original 12 mV reading. We also need to explain how much of it came from ambient light and how much from the electronic offset. The shield blocks ambient light and transmits the beam unchanged. If the beam, gain and offset stay fixed, a shielded reading of 8 mV would attribute the missing 4 mV to ambient light. A capped reading afterwards could still give the original offset.

Now suppose fitting the shield also resets the offset to zero. With the same gain and the beam still at 3 mW, the new reading is 6 mV. The old 12 mV fits both 2 mW of ambient light with a 2 mV offset and 1 mW with a 4 mV offset. Capping the receiver afterwards gives zero in either case. A capped reading **before** the reset would have separated the two. With the shielded beam reading and the original total it would also have let us calculate the original ambient contribution. Whether we need to take that extra reading depends on which question we want to answer.

**Return to the original pair of readings with the receiver exposed.** We had 12 mV with the beam on and 6 mV with it off. Is I at most 3.2 mW? Suppose each reading has an arbitrary additive error between −0.1 and 0.1 mV. The gain g, ambient power A and offset b remain fixed between the two readings. The difference before measurement error is between 5.8 and 6.2 mV, giving 2.9 ≤ I ≤ 3.1 mW. This settles the question. Drift in A between on and off would add a further term. Alternating readings reduces that uncertainty only with a supplied account of the drift.

**Which third reading should we take (§4.3)?** Suppose instead that the combined background and offset in mV may drift linearly. The first reading is still 12 with the beam on, the second 6 with it off. We can take just one more reading at the same spacing. At times 0, 1 and 2 the unwanted term is `c + dt`. When on, the beam adds the same `2I` in mV with I in mW. We can switch without affecting the drift. Each reading error can take any value within ±0.1 mV in any combination. Can we guarantee an estimate of I within 0.15 mW?

The first two ideal readings alone give `2I + c` and `c + d`. We can alter I, adjust c to match the first reading and adjust d to match the second. Take the third with the beam on. The mean of the first and third unwanted contributions equals the second. Subtract the second reading from the mean of the other two and divide by 2. The weights are ¼, −½ and ¼. They cancel the constant and the drift. The worst error is at most 0.1 mW. With a third reading of 12 this gives 3 mW.

Could we leave the beam off instead? Extrapolate the unwanted term back to time zero by doubling the second reading and subtracting the third. The estimate from the three readings has weights ½, −1 and ½. The bound is 0.2 mW. A large bound alone would leave the question open. But a report of 12, 6, 6 fits both ideal triples 11.9, 6.1, 5.9 and 12.1, 5.9, 6.1. The first gives 2.8 mW, the second 3.2 mW. No one estimate could meet the tolerance in both. For this question we should turn the beam back on. Reconsider the choice if the drift can bend between readings or switching changes the background (§4.5).

#### C.16.RM:5.2 - Reduce loading enough to settle the question

**Is the open-circuit voltage E at most 10.5 V?** With internal resistance 0.8 to 1.2 MΩ, the [ideal reading](https://fpf.tools/C.16.MR:5.1) of 5 V at 1 MΩ gives 9 to 11 V. We could tighten the resistance bound or reduce the loading. The meter reads the voltage while it draws current. The requested voltage is the one without that load (§4.1).

Suppose a 100 MΩ meter in range reads 9.9 V. With the same model and resistance limits,

    9.9(1 + 0.8/100) ≤ E ≤ 9.9(1 + 1.2/100).

Thus 9.9792 ≤ E ≤ 10.0188 V. With a reading error bounded by ±0.1 V, the bounds become 9.8 × 1.008 = 9.8784 V and 10.0 × 1.012 = 10.12 V. The second reading settles the question **at its own time**. For a limit of 10.1 V the error matters.

**Back to the first moment.** Even if the source changed, proof that the voltage fell by at most 0.38 V since then gives the required upper bound of 10.5 V. Without any link, the first reading still allows 11 V. If voltage and resistance both stayed fixed, use [both readings together](https://fpf.tools/C.16.IR:5.1). Must we restrict the fall that tightly? With independent choices of resistance at the two times the bound is sharp if every combination is possible. If the resistance stayed fixed, the first reading constrains it at the same time as it constrains the voltage. [Using both constraints together](https://fpf.tools/Library.Reference:1.4.26) allows a fall of 0.39 V (§4.3). Write the shared resistance as r in MΩ and the voltages in volts. The first voltage was 5(1 + r) and the later one is at most 10(1 + r/100). A violation at the first reading requires r > 1.1. The fall would then be at least 4.9r − 5, strictly more than 0.39.

**Could we promise a verdict before switching meters?** Even with E and the resistance fixed throughout each trial, consider two sources that would both give the first reading. With 10.5 V and 1.10 MΩ the new meter would ideally read about 10.386 V. With 10.6 V and 1.12 MΩ it would read about 10.483 V. If every error within ±0.1 V is possible, either can show 10.4 V. Only the first source meets the limit.

Could we guarantee a verdict by increasing the meter resistance further? For each E near 10.5 V the first reading allows the internal resistance `(E / (5 V) − 1) × 1 MΩ`. Substituting it in the [voltage relation](https://fpf.tools/C.16.MR:5.1) gives an indication continuous in E for every fixed positive meter resistance. If every error within a positive allowance is possible, a source just above the limit can still give the same reading as one at the limit. Replacing the meter alone can settle some cases, as 9.9 V did. For a promise covering all these sources, we need another way to handle the cases close to the limit.

#### C.16.RM:5.3 - Recompute a rate from retained observations

A flow logger counts one pulse per litre. At two pulse events it shows 120 pulses at 10,000 ms and 180 at 40,000 ms. With no misses or resets, 60 litres passed in 30 seconds. The program reports an average of 0.002 L/s. Inspect the calculation. Here it divides 60 by 30,000 and labels the quotient L/s.

With N pulses in t milliseconds (t > 0), N/t gives L/ms. In L/s the rate is N/(t/1000) = 1000N/t. Either conversion gives 2 L/s here. Keep fractional seconds. For 1000 < t < 2000 ms, truncating to one second overstates any positive rate.

Recompute affected intervals from the retained counts and times. There is no need to repeat the flow to fix this conversion. Whether the meter counted each litre and the clock kept time still depends on their calibration and performance.

#### C.16.RM:5.4 - Inspect before washing

Did at least seven of ten parts arrive clean? Eight are about to be washed. The other two are sealed in another container until later. Suppose we can inspect the first eight now. Only our message about them will survive. The last two will stay as received. Every combination is possible. Send just how many clean parts we still need.

| Clean among the first eight | What to tell the next inspector |
|---|---|
| 0–4 | Already impossible |
| 5 | Need both |
| 6 | Need at least one |
| 7–8 | Already enough |

Four messages suffice and are necessary (§4.3). Number the rows from the bottom by 0, 1, 2 and 3. A need of 3 stands for “impossible” with only two later parts. To distinguish any two rows, let the later container hold exactly the smaller number of clean parts. Even for the top two rows, two clean parts are possible and settle the question in opposite ways. Stop at seven clean or four dirty. After six clean and one dirty the eighth inspection distinguishes “already enough” from “need at least one”.

If the first inspection was missed, a wash that erases every trace of dirt leaves the same parts clean however many arrived dirty. A replacement part needs a separate basis for any claim about this shipment. If the recipient may need to locate the dirt or change the threshold, reconsider what to keep before washing.

Suppose the recipient can choose any threshold later. With both sealed parts dirty, even seven and eight early passes give opposite verdicts at eight. By the same argument every one of the nine counts from zero through eight needs a different message. We must inspect all eight. What if the inspector will instead see the original group again after some results may have changed? Compare the later counts possible for the original totals still in doubt. If those ranges are disjoint, the recipient can distinguish the totals even with the same message. Check whether one message will work if we stop inspecting now ([C.28.IE §4.5](https://fpf.tools/C.28.IE:4.5), [the class of four](https://fpf.tools/C.28.IE:5.3)).

