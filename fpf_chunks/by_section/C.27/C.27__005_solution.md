---
chunk_kind: "child"
pattern_id: "C.27"
pattern_title: "Temporal Claim Adequacy: State Readings, Temporal Trends, and Intervention-Sensitive Change"
section_id: "C.27:3"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.27/C.27__005_solution.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "C.27 — Temporal Claim Adequacy: State Readings, Temporal Trends, and Intervention-Sensitive Change"
  - "C.27:3 — Solution"
line_start: 71443
line_end: 71542
dependencies:
  - "A.10"
  - "A.3.3"
  - "A.3.4"
  - "B.1.4"
  - "B.1.6"
  - "B.3"
  - "C.16"
  - "C.16.IR"
  - "C.18.1"
  - "C.19"
  - "C.22.1"
  - "C.24"
  - "C.25"
  - "C.26"
  - "C.26.3"
  - "C.27.RTA"
  - "C.27.TA"
  - "G.9"
keywords:
  - "braking"
  - "coasting"
  - "dynamic benchmark"
  - "effort window"
  - "intervention-sensitive temporal change"
  - "rate reading"
  - "rate-change"
  - "recovery"
  - "resistance/inertia"
  - "rhythm/cadence"
  - "stabilization"
  - "state reading"
  - "temporal claim"
  - "temporal claim adequacy"
  - "temporal trend"
  - "throughput"
---

### C.27:3 - Solution

Establish the temporal conclusion the recipient needs. An explanation of the observed course can be complete even when the same course of action remains appropriate. A recommendation to change that course also needs grounds for the expected effect.

1. Recover the temporal claim from the available account, keeping its subject, quantity or condition and relevant time explicit. Cite an exact episteme or ClaimAddress when that identity is consumed by the use.
2. Resolve what the timing means: a dated observation, elapsed duration, order, recurring cadence, validity condition or another temporal property. Use `C.27.TA` if this is unclear; a separate temporal-aspect artifact is unnecessary when the claim already states it adequately.
3. Classify the claim as Dyn0, Dyn1 or Dyn2. For timing specified by a proposed schedule, derive the interval from the scheduled events. To establish when the events occurred, use observations that cover them. Two dated counts of the same stock under the same counting rule can establish its net change. If duplicate entries were removed between counts, establish how much of the recorded change came from the correction before crediting it to completed work. The same endpoints can follow a steady decline or a rise followed by a sharper fall. To check the path between them, try §3.5. To attribute a change to an action, compare what the relevant quantity would do under that action and under its alternative.
4. For Dyn0 or Dyn1, return an adequately grounded snapshot, duration or rate when that answers the question. An agreed start and finish time can settle whether one completed case met its deadline. When a shared window or end-to-end guarantee must be derived from the activities, use C.27.TA to relate their timings and handovers to the time promised for the whole. Use C.16 when the measurement is still in question.
5. For Dyn2, connect the proposed input to the claimed temporal effect. Recover the baseline, relevant window and resistance or cost; identify whether the basis is observation, a planning assumption, a model consequence or a causal result. Reuse adequate grounds. When the effect is the unresolved causal question, use C.28 and its construction or mechanism-replacement method as needed.
6. Return the supported conclusion. If resistance or another premise is unknown, narrow the result or keep the question open. Stop when the remaining detail cannot change the answer.

#### C.27:3.1 - A Sufficient Dyn2 Account

A compact account states the input, proposed temporal change, relevant window, resistance or cost and grounds. Its length follows the explanation needed by the receiving use.

For example, will two extra reviewers increase completions in the next two weeks? Suppose they can run more reviews independently but every case still needs shared approval. How much extra work can that step pass in time? Until that is known, the gain in completions remains open.

The optional record below is useful when separately identified claims must be referenced or reviewed:

~~~text
Dyn2TemporalClaimAdequacyCardClaimContent
sourceTemporalClaimRef:
positiveTemporalAspectClaimRef:
move:
claimedInterventionOrInput:
interventionWindow?:
resistanceOrCost:
reasonForReading:
supportedUse:
unsupportedUse?:
reopenTrigger?:
~~~

When this card identifies a separate assessment, `sourceTemporalClaimRef` designates the claim or episteme assessed (§0). Identify the temporal claim under C.27.TA in `positiveTemporalAspectClaimRef`. In ordinary prose state its content directly.

Name the proposed change (the move) and the input expected to bring it about. Keep actual Work, authority, capability and effect separate. Reuse one window where it suffices. Split sampling, baseline, intervention, rhythm, follow-up and validity when they differ consequentially. Give the intervention window if it differs from the temporal claim's window.

Identify resistance such as lag, stored work, queue pressure, coordination cost or residue. “Unknown” can support a local diagnosis. Forecasting sustained acceleration or making a stronger claim (§5) needs its own grounds. Give the actual basis in `reasonForReading` — an evidence relation, measurement result, model or planning assumption, diagnostic judgement or result from another method. State the supported use. Rule out a plausible misuse if it would change a decision now. Give a reason to reopen when later reliance depends on it.

#### C.27:3.2 - Readable Actor and Intervention Boundary

Ordinary practitioner prose may say, for example, “the engineer slowed the rollout” when it recognizably names the System acting in the situation.

If the receiving claim relies on performed Work, identify the actual System actor, recover its A.13 core, and independently admit the dated Work under A.15.1. Add F.6 afterward only when the temporal claim also needs precise assignment-bound attribution.

If the claim relies on a local system-role kind, System classification, or assignment, add each distinction separately. An assignment does not act and does not supply authority; cite its directly declared relation species and exact obtaining occurrence while still naming the holder System.

For a non-system input, name its actual direct relation to the temporal behavior, or keep it as an unresolved or source-side intervention claim. Keep authority, WorkPlan, capability, performed Work, and claimed effect separate.

#### C.27:3.3 - Rhythm, Coasting, and Reversibility

Observed cadence can remain Dyn1. Explaining how effort, coordination or recovery changes the rhythm is Dyn2, even when nobody proposes to intervene.

For coasting, ask what continues after effort changes or stops, why it may continue, over which window, what use that reading supports, and what change reopens it. Possible bases include habit, automation, stored work, queue pressure, learned capability, commitment momentum, social norm, physical inertia, or unknown.

Keep coasting and debt distinct. Coasting describes continued movement or stability. Debt or hysteresis describes what remains and how costly reversal or recovery is. A claim may need both. Rework, service demand, quality loss, burnout, hidden queues, risk, or coordination cost can appear after acceleration. Reversibility may be unknown; that bounds use.

#### C.27:3.4 - Boundary-Crossing Header

An adequate compact account can finish the work. When the receiving use depends on another pattern's result, include its contribution and an exact reference where that identity is required. This optional header can organize separately referable results:

~~~text
Dyn2TemporalClaimProfileClaimContent

sourceTemporalClaimRef:
positiveTemporalAspectClaimRef:
dynOrder: Dyn2
boundaryCrossingUse:
supportedUse:
unsupportedUse?:
validityOrReopenCondition?:
activeNeighborResults:
  - exact result kind and reference supplied by its direct pattern
    contributionToThisUse:
~~~

Identify the assessment's subject as in §3.1. In `activeNeighborResults` give each result's own kind, reference and contribution. Keep a measurement, causal conclusion, parity assessment, operating envelope, Work occurrence, evidence relation or assurance claim identifiable as such (§5).

#### C.27:3.5 - Did the limit hold between readings?

**How far can each reading carry the claim?** Which quantity had to stay within which limit and over what period? A device that records a peak can answer a question that spot readings leave open. Check its response to a short excursion. For spot readings, find what limits the change between them. A slope fitted to the readings needs separate grounds before you can use it as a speed limit.

Suppose an error must stay at or below `B`. It can change in either direction by at most `Lh` in any elapsed time `h`, with `L > 0`. Take a finite record. Each reading at time `s` places the error in a closed range `[l,u]` ([C.16.IR](https://fpf.tools/C.16.IR:4)). Use the same time reference, units and subject throughout. If the reference signal jumps, check both sides and use the rate bound only where it holds.

**First check that the readings fit together.** Start with the first range. At the next reading, extend the surviving range down and up by `L` times the elapsed time and intersect it with the new range. Repeat in time order. An empty intersection calls for checking the records and the model. Otherwise each surviving value can be reached from some earlier one by a straight segment. With simultaneous readings take their intersection. This test suffices for consistency when those ranges and the rate bound are the only restrictions on the curve. For a nonnegative error keep the ranges nonnegative. With a common unknown calibration offset, for instance, check that one offset works throughout.

**Mark the time each reading covers.** Use each report’s own upper end `u` here. Intersections check consistency. A tighter bound derived from several reports needs its premises whenever you use it. At time `t` the error is at most `u + L|t − s|`. For every reading with `u ≤ B`, mark the interval

`[s − R, s + R]     where R = (B − u)/L.`

If the marks cover the required period, the limit held. Include both ends. Sort the intervals by their starts and extend the covered stretch until you finish or find a gap. Consistency and coverage take two linear scans after sorting the readings and the marks in their respective orders. For exact rational data compare endpoints by multiplication if division would round away a gap. With zero possible change, intersect all the ranges once and use that constant range everywhere.

**What does a gap mean?** For a nonempty finite record under just these restrictions, follow the lowest of the upper bounds `u + L|t − s|` at each instant. This curve obeys the rate bound because none of the individual bounds changes faster. At each reading its own bound keeps the curve at or below the upper end. The curve stays above or at the lower end because it dominates every compatible history, and the first check found that one exists. So it is itself possible and exceeds the limit in every gap.

**Was a breach unavoidable?** Use the highest lower bound `maxₛ(lₛ − L|t − s|)` and include zero among the bounds for nonnegative error. By the same argument this is a possible curve below or equal to every compatible history. Over a closed period each term peaks at the point nearest its reading time. If any such bound exceeds `B` there, even a reading outside the period can force a breach. Otherwise the lower curve stays within the limit and a gap leaves both answers possible. Check both curves against any additional restrictions before relying on them.

**Example.** A printer checks the alignment of two colours. The absolute error can change by at most one micrometre per second. The limit is 10 micrometres. Exact readings of 6 and 8, six seconds apart, cover four seconds from the left and two from the right. The limit held throughout. Using only the larger reading and the distance to the nearest sample gives 11 and leaves the question open. Change the last reading to 9. A straight rise from 6 to 9 fits. So does a rise at unit speed to 10.5 at 4.5 seconds followed by a fall at unit speed to 9.

**Back to the work.** A later observation can settle what happened earlier. To find out how long the operator could justify continuing at the time, keep only reports usable by the choice and allow for how long it takes to act ([C.27.RTA §4.4.1](https://fpf.tools/C.27.RTA:4.4.1)).

