---
chunk_kind: "child"
pattern_id: "C.16.RM"
pattern_title: "Repair a Measurement Model or Arrangement"
section_id: "C.16.RM:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.RM/C.16.RM__006_archetypal-grounding.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "C.16.RM — Repair a Measurement Model or Arrangement"
  - "C.16.RM:5 — Archetypal Grounding"
line_start: 63218
line_end: 63275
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

A possible arrangement repair is to shield the receiver from ambient light while preserving the beam at the detector. Under A = 0 and the same g and b, a new beam-on reading of 8 mV would also give I = 3 mW. That value is conditional until the new measurement is performed.

Suppose instead that the shield removes ambient light but transmits a known fraction alpha = 0.9 of the original beam. With the same g and b, a new reading of 7.4 mV gives (7.4 - 2)/2 = 2.7 mW for the transmitted beam. Recover the original beam through the changed relation:

`I = (r - b)/(g*alpha) = (7.4 - 2)/(2*0.9) = 3 mW.`

If the transmission fraction is unknown, this new reading alone leaves the original beam unresolved. The earlier on/off observations still support their result of 3 mW. The shield's changed interaction must be included in any conclusion drawn from the new measurement.

**What if we are about to fit the shield?** Suppose we have kept only the original 12 mV reading. We also need to explain how much of it came from ambient light and how much from the electronic offset. The shield blocks ambient light and transmits the beam unchanged. If the beam, gain and offset stay fixed, a shielded reading of 8 mV would attribute the missing 4 mV to ambient light. A capped reading afterwards could still give the original offset.

Now suppose fitting the shield also resets the offset to zero. With the same gain and the beam still at 3 mW, the new reading is 6 mV. The old 12 mV fits both 2 mW of ambient light with a 2 mV offset and 1 mW with a 4 mV offset. Capping the receiver afterwards gives zero in either case. A capped reading **before** the reset would have separated the two. With the shielded beam reading and the original total it would also have let us calculate the original ambient contribution. Whether we need to take that extra reading depends on which question we want to answer.

**Return to the original pair of readings with the receiver exposed.** We had 12 mV with the beam on and 6 mV with it off. Is I at most 3.2 mW? Suppose each reading has an arbitrary additive error between −0.1 and 0.1 mV. The gain g, ambient power A and offset b remain fixed between the two readings. The difference before measurement error is between 5.8 and 6.2 mV, giving 2.9 ≤ I ≤ 3.1 mW. This settles the question. Drift in A between on and off would add a further term. Alternating readings reduces that uncertainty only with a supplied account of the drift.

#### C.16.RM:5.2 - Reduce loading enough to settle the question

**Is the open-circuit voltage E at most 10.5 V?** With internal resistance 0.8 to 1.2 MΩ, the [ideal reading](https://fpf.tools/C.16.MR:5.1) of 5 V at 1 MΩ gives 9 to 11 V. We could tighten the resistance bound or reduce the loading.

Suppose a 100 MΩ meter in range reads 9.9 V. With the same model and resistance limits,

    9.9(1 + 0.8/100) ≤ E ≤ 9.9(1 + 1.2/100).

Thus 9.9792 ≤ E ≤ 10.0188 V. With a reading error bounded by ±0.1 V, the bounds become 9.8 × 1.008 = 9.8784 V and 10.0 × 1.012 = 10.12 V. The second reading settles the question **at its own time**. For a limit of 10.1 V the error matters.

**Back to the first moment.** Even if the source changed, proof that the voltage fell by at most 0.38 V since then gives the required upper bound of 10.5 V. Without any link, the first reading still allows 11 V. If voltage and resistance both stayed fixed, use [both readings together](https://fpf.tools/C.16.IR:5.1).

#### C.16.RM:5.3 - Recompute a rate from retained observations

A flow logger counts one pulse per litre. At two pulse events it shows 120 pulses at 10,000 ms and 180 at 40,000 ms. With no misses or resets, 60 litres passed in 30 seconds. The program reports an average of 0.002 L/s. Inspect the calculation. Here it divides 60 by 30,000 and labels the quotient L/s.

With N pulses in t milliseconds (t > 0), N/t gives L/ms. In L/s the rate is N/(t/1000) = 1000N/t. Either conversion gives 2 L/s here. Keep fractional seconds. For 1000 < t < 2000 ms, truncating to one second overstates any positive rate.

Recompute affected intervals from the retained counts and times. There is no need to repeat the flow to fix this conversion. Whether the meter counted each litre and the clock kept time still depends on their calibration and performance.

