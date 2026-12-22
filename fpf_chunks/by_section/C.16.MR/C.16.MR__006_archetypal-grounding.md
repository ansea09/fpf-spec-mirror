---
chunk_kind: "child"
pattern_id: "C.16.MR"
pattern_title: "Construct a Measurement Relation"
section_id: "C.16.MR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.MR/C.16.MR__006_archetypal-grounding.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "C.16.MR — Construct a Measurement Relation"
  - "C.16.MR:5 — Archetypal Grounding"
line_start: 62729
line_end: 62785
dependencies:
  - "A.3.3"
  - "B.5.FM"
  - "B.5.MPC.R"
  - "B.5.RC"
  - "C.11.DUA"
  - "C.16"
  - "C.29.2"
keywords:
---

### C.16.MR:5 - Archetypal Grounding

#### C.16.MR:5.1 - Recover an open-circuit voltage from a loaded indication

An ideal source of voltage E in series with resistance Rs ≥ 0 drives a voltmeter of input resistance Rm > 0. It reads the terminal voltage V exactly. For their common current I,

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

Use actual fractions of gains and losses with whole counts. An empty group contributes zero. With transition probabilities these equations concern the **expected** later fraction. One observed count generally cannot determine that expectation. If the same g and d apply to all starting fractions compared and g + d = 1, all give g. This later fraction alone cannot distinguish them.

**How much difference survives?** With fixed g and d, a difference Δ between earlier fractions becomes (1 − d − g)Δ. Substitute into the response equation with fixed rates for the later assessment. The difference in expected responses is (s − f)(1 − d − g)Δ. If an estimate of each expected fraction has a guaranteed error at most ε, the ranges are disjoint when |(s − f)(1 − d − g)Δ| > 2ε.

For example, three of four can now do the work. Nobody lost the ability and at most half the initially unable **actually gained** it. Thus p_before ≤ 0.75 and 0.75 ≤ p_before + (1 − p_before)/2, so p_before ≥ 0.5. Three with no gain or two with one gain fit. At least half could do it before help. We cannot tell whether at least two thirds could.

A learning probability of 1/2 supplies no such bound. Even four beginners learning independently could produce three successes. With uncertain inputs carry their joint limits through the calculation ([C.16.IR §4](https://fpf.tools/C.16.IR:4)).

Three in four leaves open which three. Individual assessment needs individual evidence. The fractions alone establish neither first choices nor causes.

#### C.16.MR:5.3 - Interpret a wrapping event counter

A modeled counter increments once for each event and retains a value from 0 to 15, returning to 0 after 15. Readings immediately before and after an interval are r0 and r1. The sought quantity is the number N of intervening events. Assume no reset, no missed increment and readings taken at the stated interval boundaries.

The counter operation gives

    r1 = (r0+N) mod 16
    N = d + 16*k

Here d is the least nonnegative remainder of r1−r0 modulo 16. The nonnegative integer k counts **additional blocks of 16 events**. From 14 to 3, d = 5. Even the shortest run crosses zero once. Counts 5, 21, 37 and so on all fit.

With fewer than 16 events, N = 5. With w observed transitions from 15 to 0, N = 16w + r1 − r0, since each wrap takes 16 off the running count. Without such information the displayed difference and even d may mislead. For later measurements choose a wider counter or shorter intervals against a bound on events, or record the wraps.

To infer elapsed time, another relation is needed: the counter must count timing ticks with an applicable tick-duration account. A counter of arbitrary work events alone measures no duration. This identifies a missing relation.

