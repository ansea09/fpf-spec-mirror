---
chunk_kind: "child"
pattern_id: "C.16.IR"
pattern_title: "Determine What a Measurement Indication Can Resolve"
section_id: "C.16.IR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.IR/C.16.IR__006_archetypal-grounding.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "C.16.IR — Determine What a Measurement Indication Can Resolve"
  - "C.16.IR:5 — Archetypal Grounding"
line_start: 62981
line_end: 63015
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

Was the open-circuit voltage E at most 8 V? For E ≥ 0, finite internal resistance Rs ≥ 0 and meter resistance Rm > 0 the [ideal model](https://fpf.tools/C.16.MR:5.1) gives V = E·Rm/(Rs + Rm). A reading of 5 V at 1 MΩ gives E = 5 V·(1 + Rs/(1 MΩ)). Thus E ≥ 5 V. Both 5 V at Rs = 0 and 10 V at Rs = 1 MΩ fit.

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

The reading still settles y ≥ 8. It no longer settles y ≥ 10, since y = 9.8 and y = 10 are both compatible. This is a bound-based result; no probability was assigned to the error. Repeated readings do not narrow that bound merely by being repeated. A narrower result needs a relation that supports the reduction, such as a justified stochastic error model or a smaller error bound.

#### C.16.IR:5.3 - Combining counter remainders

A counter starting at zero advances once per event, without misses or resets. It records N modulo 16. A reading of 5 with 0 ≤ N < 100 gives N = 5 + 16k for integers k from 0 to 5. Thus N < 90, but 21 and 37 give different answers to N < 30.

A second counter starting at zero over **the same events** reports 4 modulo 17. Since 16 is one less than 17, we need 5 − k to leave remainder 4. Hence k = 1 + 17j and N = 21 + 272j for integral j. Only 21 fits. With N < 300, 293 fits too. A counter installed later needs a relation between its own interval and the earlier one.

