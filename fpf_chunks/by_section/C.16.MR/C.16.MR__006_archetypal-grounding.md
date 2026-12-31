---
chunk_kind: "child"
pattern_id: "C.16.MR"
pattern_title: "Construct a Measurement Relation"
section_id: "C.16.MR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.MR/C.16.MR__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.16.MR — Construct a Measurement Relation"
  - "C.16.MR:5 — Archetypal Grounding"
line_start: 66884
line_end: 66946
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

### C.16.MR:5 - Archetypal Grounding

#### C.16.MR:5.1 - Recover an open-circuit voltage from a loaded indication

Do we want the voltage with the meter connected or the voltage before we connected it (§4.1)? An ideal source of voltage E in series with resistance Rs ≥ 0 drives a voltmeter of input resistance Rm > 0. It reads the terminal voltage V exactly. Assume the source parameters at the two times agree. For their common current I,

    E = I*Rs + I*Rm
    V = I*Rm
    V = E*Rm/(Rs+Rm)
    E = V*(1+Rs/Rm)

For Rs = Rm = 1 MΩ and V = 5 V we get I = 5 µA and E = 10 V. Substitution gives 5 V across each resistance. For terminal voltage we already had the answer.

Can we ignore loading? The correction E − V = V·Rs/Rm is at most 0.005 V at 5 V if Rs/Rm ≤ 0.001. It tends to zero as Rm increases with E and Rs fixed. Compare it with the required accuracy and other uncertainties.

Even with unknown Rs, a bound may suffice. With V = 5 V, Rm = 1 MΩ and 0.8 ≤ Rs ≤ 1.2 MΩ, the ideal model gives 9 ≤ E ≤ 11 V. For an actual measurement include uncertainty in readings, resistances and model adequacy.

#### C.16.MR:5.2 - Build the relation for an assessment of independent performance

**When could they do it?** Fix the action, population, working conditions and time. Let p be the fraction able to perform independently then. Suppose the probabilities of a positive response among those able and unable are s and f respectively. Splitting the population gives the expected positive fraction

    q = s*p + f*(1-p) = f + (s-f)*p.

Thus p = (q − f)/(s − f) when s differs from f. At equality the expected fraction cannot distinguish any two values of p. The expected q must lie between the rates. For s = 0.9 and f = 0.1 a sample positive fraction of 0.7 gives the estimate 0.75. Account for sampling, rate uncertainty and applicability. A sample fraction can fall outside the expected range. Reconsider the estimate if it gives an impossible fraction.

**Suppose help was given.** If the rates for this procedure were calibrated against ability **before** help, the same calculation already addresses the earlier question. If calibrated against ability **after** help, it addresses the later one. With unknown rates a change in responses alone need not mean a change in ability.

**How much could have changed?** Follow the same population. Of those initially unable, let a fraction g gain the ability. Of those initially able, let a fraction d lose it. Add those who gained to those who retained it.

    p_after = g*(1-p_before) + (1-d)*p_before
    p_before = (p_after-g)/(1-d-g)    if d+g differs from 1.

With fixed transition probabilities this relation gives the expected later fraction. One observed count generally cannot determine that expectation. With fixed actual rates it relates actual proportions (§4.4). When the same g and d apply to all the starting fractions compared and g + d = 1, all give g.

**How much difference survives?** Hold g and d fixed across the starting fractions compared. Use the same later response rates s and f throughout. An initial difference Δ gives a later difference (1 − d − g)Δ and hence a difference (s − f)(1 − d − g)Δ in the expected fraction of positive responses. Apply §4.4 to compare its magnitude with twice the error bound on each estimate. When the rates can vary, compare the possible responses under their joint limits. Even a perfect count of present ability cannot restore a distinction erased from that count during learning.

With three of four able now, no losses and at most half of the initially unable gaining, §4.4 gives `0.5 ≤ p_before ≤ 0.75`. Two initially able with one gain and three with no gain both fit. At least half could do it before help. The two-thirds threshold remains open.

**Could we have promised to tell whether at least half were able before help?** With no losses, apply §4.4 at `k = 2`. If just one learner could do the work, one of the other three could learn it. We would then count two. We could get the same result if two were able from the start and nobody gained the ability, or if all four started as beginners and two learned to do the work. Even a perfect test afterwards might leave the question open. If we need that guarantee, [arrange to keep evidence before the change](https://fpf.tools/C.16.RM:4.3). Which part of the work can you let the learner attempt unaided? Could the preparation itself [give away the choice](https://fpf.tools/A.15.11:4.3)?

Suppose for the moment we could establish each learner’s earlier ability exactly without affecting anyone. We have checked three and found one able. If the fourth was initially able, two could remain able. If the fourth was unable, that same learner could gain the ability. Even identifying both learners afterwards need not settle the question. If the first three had already included two able, we could have stopped. In an actual assessment, what does a first attempt establish about ability? Could watching another learner change it before the attempt? If a learner follows a partner’s gesture, what did the gesture leave them to decide? Could repeating the same interval after every beat also have passed the test?

If the question is which thresholds the original count reached, a record saying only “at least two” can fail even with the later count. Two initially able and three initially able could both give three later. [Can the observer keep a short note and still stop early](https://fpf.tools/C.28.IE:5.3)?

A learning probability of 1/2 does not limit actual gains to half the group that started without the ability. Even four beginners learning independently could produce three successes. With uncertain inputs carry their joint limits through the calculation ([C.16.IR §4](https://fpf.tools/C.16.IR:4)).

Three in four leaves open which three. Individual assessment needs individual evidence. The fractions alone establish neither first choices nor causes.

#### C.16.MR:5.3 - Interpret a wrapping event counter

A modeled counter increments once for each event and retains a value from 0 to 15, returning to 0 after 15. Readings immediately before and after an interval are r0 and r1. The sought quantity is the number N of intervening events. Assume no reset, no missed increment and readings taken at the stated interval boundaries.

The counter operation gives

    r1 = (r0+N) mod 16
    N = d + 16*k

Here d is the least nonnegative remainder of r1−r0 modulo 16. The nonnegative integer k counts **additional blocks of 16 events**. From 14 to 3, d = 5. Even the shortest run crosses zero once. Counts 5, 21, 37 and so on all fit.

With fewer than 16 events, N = 5. With w observed transitions from 15 to 0, N = 16w + r1 − r0, since each wrap takes 16 off the running count. Without such information the displayed difference and even d may mislead. For later measurements choose a wider counter or shorter intervals against a bound on events, or record the wraps.

To infer elapsed time, establish what the events tell you about time. For regular ticks, count those after the start up to and including the end. Multiply by the period. Add the time since the last tick at the end and subtract the time since the last tick at the start. If the two offsets are unknown, allow for a difference of up to one period. For jobs of known duration, count only time inside the interval, count overlapping time once and include any gaps when finding total elapsed time. A count of arbitrary work events alone gives no duration. This identifies a missing relation.

