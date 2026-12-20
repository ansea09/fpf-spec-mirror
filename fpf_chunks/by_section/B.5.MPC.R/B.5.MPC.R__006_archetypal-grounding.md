---
chunk_kind: "child"
pattern_id: "B.5.MPC.R"
pattern_title: "Repair a Physical-Mathematical-Computational Connection"
section_id: "B.5.MPC.R:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC.R/B.5.MPC.R__006_archetypal-grounding.md"
commit_sha: "2786c31a715796ffa75f147e62516624684f0c21"
heading_path:
  - "B.5.MPC.R — Repair a Physical-Mathematical-Computational Connection"
  - "B.5.MPC.R:5 — Archetypal Grounding"
line_start: 50851
line_end: 50913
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

Return to B.5.MPC:4.3. A robot must travel 1 m along a straight guide. Speed is `v = 0.2u` m/s with `0 < u ≤ 0.8`. Start and stop are immediate. At `u = 0.5` the trip takes 10 s. For a deadline T solve for the command instead. At 5 s, `u = 1/(0.2 × 5) = 1` lies outside the range. The shortest duration is `1/(0.2 × 0.8) = 6.25` s. The requester can change the deadline or seek a different drive.

Suppose the requester chooses 8 s. The controller applies `u = 0.625`, giving 0.125 m/s, counts eight seconds of active program execution and issues stop. During diagnosis a debugger freezes the program and its timer for three seconds. The output stays active. Motion lasts eleven seconds and covers `0.125 × 11 = 1.375` m.

The discrepancy leaves the calculation for eight seconds of motion intact. If pauses can occur in service, what can still stop the motor? For example, start an independent timer with the command. If it keeps running through the pause and cuts off the command after eight seconds of physical time, the robot travels `0.125 × 8 = 1` m even with that pause. Without such a means, obtain a different control arrangement or revisit the requirement.

For actual operation check the applicable timing and displacement, including uninterrupted operation when claimed. A stopping delay or speed transient would change the prediction. Acknowledging stop does not measure displacement.

#### B.5.MPC.R:5.2 - A correct spectrum calculation answers an ambiguous physical question

A spectrum calculation returns a 10 Hz component from uniform sampling at 100 samples/s. The earlier account admitted a single sinusoid below 50 Hz. After an apparatus change, frequencies from 0 to 120 Hz are possible. What does the same sampled sequence now establish?

Consider an ideal unit cosine `cos(2πft)` with known time origin and phase. At `t = 1/100` s the reading requires `cos(2πf/100) = cos(2π·10/100)`, hence `f = 100k ± 10` Hz for integer k. Only 10, 90 and 110 Hz remain. Each gives the same samples at **every** integer multiple of 1/100 s by periodicity and evenness. More samples on that grid or a more precise spectrum calculation cannot separate them. All exceed 5 Hz. Do they exceed 50 Hz?

**Suppose the developer can request one extra sample from the same signal.** For any two remaining frequencies f and g the readings coincide exactly when `(f − g)t` or `(f + g)t` is an integer. This is the same cosine identity that exposed the ambiguity. Now use it to choose the sampling time.

* At 1/200 s the sign answers the 50 Hz question. It is positive for 10 and negative for 90 and 110. The latter two readings coincide because the frequencies sum to 200 Hz.
* To identify the frequency, suppose the instrument offers delays of the form `1/m` s for positive integers m. Cross out every m that divides a pairwise difference (80, 100, 20) or sum (100, 120, 200). If 160 is available it survives, so request 1/160 s. The three readings differ. A service reporting just the sign still merges 90 and 110. Ask for the distinguishable readings while they are available.

These times are relative to the original phase. If the first opportunity has passed, adding any whole number of tenths of a second preserves the three predictions while the signal continues unchanged. If only the old record survives, the ambiguity remains.

For a new acquisition across the whole band, sampling at 300 samples/s places it below half the sample rate. Three seconds at 90 Hz contain 270 cycles, giving a 90 Hz component under the ideal conditions. To infer the earlier frequency, establish its persistence or obtain independent evidence about that interval. Check the input path, timing, phase assumptions and whether reading errors can erase the separation. Filtering out the signal of interest changes the question.

#### B.5.MPC.R:5.3 - The voltmeter changes the circuit being inferred

An ideal 10 V source drives two 1 MΩ resistors in series. The wanted quantity is the midpoint voltage before a meter is connected. The divider relation gives 5 V.

A voltmeter with 1 MΩ input resistance is connected between the midpoint and the lower terminal. In the connected circuit it lies in parallel with the lower resistor, whose combined resistance becomes 0.5 MΩ. The divider construction gives:

V_mid=10\*0.5/(1+0.5)=10/3 V.

The indicated value can agree with the connected-circuit model. Comparing it directly with the unloaded prediction had omitted the meter's interaction.

One repair is inferential: with these resistor, source and meter models, recover the unloaded value from the model, keeping its conditional status. Another is experimental: choose a measurement arrangement whose loading is small enough for the wanted use and account for its remaining effect. Repeating the same connection alone preserves the load.

The result tells the practitioner which voltage was observed and how the wanted voltage can be obtained. A different observed value may require revisiting the assumed source, resistor or instrument behavior through their subject methods.

#### B.5.MPC.R:5.4 - A motion command changes its unit and starting point

In C.29.3's robot case, the effective wheel radius is 0.05 m, ten motor revolutions turn the wheel once, and the interface counts 1,000 increments per motor revolution. A two-metre displacement requires a total of 63,662 motor increments after rounding. C.29.3 handles sending that total through the available command field.

Now change the radius to 0.06 m and the interface to an absolute wheel-position target. It counts 1,000 units per wheel revolution, reads 3,000 and admits targets from 0 to 65,535. The requested forward displacement remains 2 m. Assume rolling without slip and completion at the commanded count.

Recover the count's new meaning before reusing the calculation. If q is the target, the wheel travels (q−3,000)/1,000 revolutions, so the model gives:

d=(q−3,000)/1,000 \* 2π \* 0.06 m.

The new scale counts wheel revolutions; use that scale to obtain the needed increment:

Δq=2/(2π\*0.06) \* 1,000 ≈ 5,305.16477.

Round to 5,305 and add the initial count, giving target q=8,305. This target is admitted. Its modeled displacement is approximately 1.99993788 m. Nearest-integer rounding contributes at most half a count, corresponding to π\*0.06/1,000 m ≈ 0.00018850 m; compare that contribution with the receiving accuracy requirement.

Reusing the former total 63,662 as the absolute target would pass the new range check but give approximately 22.8690 m under this model. The value has changed from a relative motor increment to an absolute wheel position. The repair therefore changes the physical parameter, the count-to-motion correspondence and the computational use of initial state together.

The return is the new command with its displacement and rounding consequence. A changed starting count requires recomputing the target; a changed radius or count scale reopens their correspondence. A slip or incomplete motion requires the relevant physical or execution repair. C.29.3's preparation and completion comparison can then use this revised command.

