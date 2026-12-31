---
chunk_kind: "child"
pattern_id: "B.5.MPC.R"
pattern_title: "Repair a Physical-Mathematical-Computational Connection"
section_id: "B.5.MPC.R:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC.R/B.5.MPC.R__006_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "B.5.MPC.R — Repair a Physical-Mathematical-Computational Connection"
  - "B.5.MPC.R:5 — Archetypal Grounding"
line_start: 54025
line_end: 54093
dependencies:
  - "A.15.9"
  - "A.3.3"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.MPC"
  - "B.5.RR"
  - "C.16"
  - "C.29.1"
  - "C.29.2"
  - "C.29.3"
keywords:
---

### B.5.MPC.R:5 - Archetypal Grounding

These are constructed cases under stated models. They demonstrate different repair locations and the contributions that follow from them.

#### B.5.MPC.R:5.1 - A robot receives a new deadline, then keeps moving during a pause

[Change the unknown](https://fpf.tools/B.5.MPC:4.3) without changing the motion model. A robot must travel `d = 1 m` along a straight guide. Its drive calls the dimensionless setting `u` “power”. It does not measure watts. Assume constant speed `v = ku`, with `k = 0.2 m/s` and `0 < u ≤ 0.8`. Start and stop are immediate. From `d = vT`, the duration at a given setting is `T = d/(ku)`, hence 10 s at `u = 0.5`. For a given duration solve instead for `u = d/(kT)`. At 5 s the required `u = 1` exceeds 0.8. At the highest available setting the trip takes `1/(0.2 × 0.8) = 6.25` s. No lower setting is faster. Can the requester accept this deadline? Compare the cost of waiting with that of obtaining a faster drive.

**What does a change of duration do to the distance?** Write `travel(u,T) = kuT` (§4.2). Keeping the setting fixed, the rate of change with duration is `ku`. If a planner selects `u(T) = d/(kT)` for each permitted duration, substitute that function first. Now `travel(u(T),T) = d` and the derivative is zero in the interior of the feasible range. This compares different plans. It does not say that the robot stands still during any one trip.

Suppose the requester chooses 8 s. The controller applies `u = 0.625`, giving 0.125 m/s, counts eight seconds of active program execution and issues stop. During diagnosis a debugger freezes the program and its timer for three seconds. The output stays active. Motion lasts eleven seconds and covers `0.125 × 11 = 1.375` m.

Write the stopping rule as “while running, issue stop when `elapsed()` reaches eight seconds”. Which clock supplies `elapsed()`? Even with a clock that keeps time, can the frozen program issue stop? The calculation predicted travel during eight seconds of motion. The measurement covers eleven. Comparing them as if the intervals agreed would send us back to the wrong calculation. If pauses can occur in service, what can still stop the motor? For example, start an independent timer with the command. If it keeps running through the pause and cuts off the command after eight seconds of physical time, the robot travels `0.125 × 8 = 1` m even with that pause. If control can fail during a pause, try another way to stop the drive in time. If the trip would have to change, find out from the requester what depends on the distance and arrival time and who can agree to a revision.

For actual operation check the applicable timing and displacement, including uninterrupted operation when claimed. A stopping delay or speed transient would change the prediction. Acknowledging stop does not measure displacement. Reconsider the relation in §4.1 if the time in motion differs from the time commanded.

#### B.5.MPC.R:5.2 - A correct spectrum calculation answers an ambiguous physical question

A spectrum calculation returns a 10 Hz component from uniform sampling at 100 samples/s. The earlier account admitted a single sinusoid below 50 Hz. After an apparatus change, frequencies from 0 to 120 Hz are possible. What does the same sampled sequence now establish?

Suppose the samples match a 10 Hz unit cosine and the signal has the form `cos(2πft)` with that same time origin and phase. At `t = 1/100` s the reading requires `cos(2πf/100) = cos(2π·10/100)`, hence `f = 100k ± 10` Hz for integer k. Only 10, 90 and 110 Hz remain. Each gives the same samples at **every** integer multiple of 1/100 s by periodicity and evenness. More samples on that grid or a more precise spectrum calculation cannot separate them. All exceed 5 Hz. Do they exceed 50 Hz?

**Suppose the developer can request one extra sample from the same signal.** For any two remaining frequencies f and g the readings coincide exactly when `(f − g)t` or `(f + g)t` is an integer. This is the same cosine identity that exposed the ambiguity. Now use it to choose the sampling time.

* At 1/200 s the sign answers the 50 Hz question. It is positive for 10 and negative for 90 and 110. The latter two readings coincide because the frequencies sum to 200 Hz.
* To identify the frequency, suppose the instrument offers delays of the form `1/m` s for positive integers m. Cross out every m that divides a pairwise difference (80, 100, 20) or sum (100, 120, 200). If 160 is available it survives, so request 1/160 s. The three readings differ. A service reporting just the sign still merges 90 and 110. Ask for the distinguishable readings while they are available.

These times are relative to the original phase. If the first opportunity has passed, adding any whole number of tenths of a second preserves the three predictions while the signal continues unchanged. If only the old record survives, the ambiguity remains.

For a new acquisition across the whole band, sampling at 300 samples/s places it below half the sample rate. Three seconds at 90 Hz contain 270 cycles, giving a 90 Hz component under the ideal conditions. To infer the earlier frequency, establish its persistence or obtain independent evidence about that interval. Check the input path, timing, phase assumptions and whether reading errors can erase the separation. Filtering out the signal of interest changes the question. Return to the acquisition and separation tests in §4.3 if the candidate observations or their errors change.

#### B.5.MPC.R:5.3 - The voltmeter changes the circuit being inferred

An ideal 10 V source drives two 1 MΩ resistors in series. The wanted quantity is the midpoint voltage before a meter is connected. The divider relation gives 5 V.

A voltmeter with 1 MΩ input resistance is connected between the midpoint and the lower terminal. In the connected circuit it lies in parallel with the lower resistor. Their combined resistance is 0.5 MΩ. The divider construction gives:

V_mid=10\*0.5/(1+0.5)=10/3 V.

The indicated value can agree with the connected-circuit model. Comparing it directly with the unloaded prediction had omitted the meter's interaction. Here the instrument obeys its own model. It is the assumed circuit during observation that must change (§4.1).

One repair is inferential: with these resistor, source and meter models, recover the unloaded value from the model, keeping its conditional status. Another is experimental: try increasing the meter’s input resistance. For a meter whose input resistance in MΩ is the number `R`, the lower branch now has resistance `R/(1 + R)` in MΩ. Substituting it in the divider gives `10R/(1 + 2R)` volts. The shortfall from 5 V is `5/(1 + 2R)` volts. Compare the predicted departure from 5 V with the error the use permits, allowing for the meter’s own uncertainty. For instance, if loading alone may cost at most 0.1 V, solve `5/(1 + 2R) ≤ 0.1`. This requires `R ≥ 24.5`, so the meter must present at least 24.5 MΩ. Merely repeating the reading leaves the same load connected.

The result tells the practitioner which voltage was observed and how the wanted voltage can be obtained. A different observed value may require revisiting the assumed source, resistor or instrument behavior through their subject methods. Use §4.3 to separate the earlier state from the one that produced the reading.

#### B.5.MPC.R:5.4 - A motion command changes its unit and starting point

In C.29.3's robot case, the effective wheel radius is 0.05 m, ten motor revolutions turn the wheel once, and the interface counts 1,000 increments per motor revolution. A two-metre displacement requires a total of 63,662 motor increments after rounding. C.29.3 handles sending that total through the available command field.

Now change the radius to 0.06 m and the interface to an absolute wheel-position target. It counts 1,000 units per wheel revolution, reads 3,000 and admits targets from 0 to 65,535. The requested forward displacement remains 2 m. Assume rolling without slip and completion at the commanded count.

The target q and initial reading 3,000 count wheel position from one zero. With no reset or wrap, the displacement in metres is

`d = (q − 3,000) × 2π × 0.06 / 1,000`.

Invert for the increment. The required `2 × 1,000 / (2π × 0.06) ≈ 5,305.16477` counts round to 5,305. Add the initial reading. The target 8,305 fits and gives about 1.99993788 m. Compare this command’s shortfall of about 62.12 μm with the permitted error. The half-count bound of about 188.5 μm covers every rounding here and may be too loose to decide this command. Reusing 63,662 as the absolute target would pass the range check and give about 22.8690 m. Repair the radius, the relation of wheel motion to counts and the use of initial state together.

**Could the zero change before execution?** Suppose the zero moves `s` counts forward and then stays fixed. The starting position now has count `3,000 − s`. Reaching the same rounded endpoint requires `q = 8,305 − s`. Check the range again.

**Can we move without finding out?** Suppose the shift is zero or one count and the allowed error is 320 μm either way. Send 8,305. From 3,000 the wheel advances 5,305 counts, about 62 μm short. From 2,999 it advances 5,306 counts, about 315 μm over. Both meet the requirement.

Tighten the tolerance to 300 μm. Only an advance of 5,305 counts works. One count less falls short by about 439 μm and one more overshoots by about 315 μm. Each further step increases the error on that side. The two possible starts require different absolute targets, 8,305 and 8,304. Greater precision in calculating the circumference cannot tell us which to send.

How could the device supply `s`? Hold the wheel still across the reset. Its physical position cancels, so subtract the reading just after the reset from the one just before it. With unknown motion during the reset that subtraction confounds the motion with the shift.

**Would one more position reading suffice?** Keep the original start and the 300 μm tolerance. Compare no change with a one-count advance during a one-count forward shift of the zero. The new reading is 3,000 in both cases. In the first we need target 8,305 or an increment of 5,305. In the second the original start now reads 2,999. We need target 8,304 or another 5,304 counts. Even an exact new position reading of 3,000 leaves both choices unresolved.

What could we hold fixed instead? Keep the zero fixed through execution and an absolute target of 8,305 still gives the required total even if the wheel has already advanced one count. Hold the wheel still until the command starts and a single increment of 5,305 works even if the zero shifted. These conclusions assume both routes are allowed and the device can complete the chosen command in time. With a changed starting count check whether the old target [still fits the tolerance](https://fpf.tools/B.5.MPC.IC:4.4). With a new radius or scale reopen the conversion. Check preparation and completion (C.29.3). Slip or incomplete motion still requires a physical or execution repair.

