---
chunk_kind: "child"
pattern_id: "C.27"
pattern_title: "Temporal Claim Adequacy: State Readings, Temporal Trends, and Intervention-Sensitive Change"
section_id: "C.27:3"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.27/C.27__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.27 — Temporal Claim Adequacy: State Readings, Temporal Trends, and Intervention-Sensitive Change"
  - "C.27:3 — Solution"
line_start: 77061
line_end: 77190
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
3. Classify the claim as Dyn0, Dyn1 or Dyn2. For a schedule, derive the interval from the events it specifies. To establish when the events occurred, use observations that cover them. Two dated counts of the same stock under the same counting rule can establish its net change. Separate corrections to the record from changes to the stock. To infer one flow from a net change, account for the other flows across that boundary (§3.1). The endpoints alone need not determine the course in between (§3.5). To attribute a change to an action, compare what the relevant quantity would do under that action and under its alternative.
4. For Dyn0 or Dyn1, return an adequately grounded snapshot, duration or rate when that answers the question. For one completed case, compare the established times of the events the deadline refers to with the time allowed. When a shared window or end-to-end guarantee must be derived from the activities, use C.27.TA to relate their timings and handovers to the time promised for the whole. Use C.16 when the measurement is still in question.
5. For Dyn2, connect the proposed input to the claimed temporal effect. Recover the baseline, relevant window and resistance or cost; identify whether the basis is observation, a planning assumption, a model consequence or a causal result. Reuse adequate grounds. When the effect is the unresolved causal question, use C.28 and its construction or mechanism-replacement method as needed.
6. Return the supported conclusion. If resistance or another premise is unknown, narrow the result or keep the question open. Stop when the remaining detail cannot change the answer.

#### C.27:3.1 - A Sufficient Dyn2 Account

A compact account states the input, proposed temporal change, relevant window, resistance or cost and grounds. Its length follows the explanation needed by the receiving use.

**When should we apply the effort?** Work back from what must have been delivered by each deadline. Which rate would have to change, how soon could the effort affect it and what would keep that change going? Compare feasible schedules from the same starting conditions. To see whether the total effort settles the question, move some of it earlier without changing the total. For each deadline, count what the changed rate would let us complete before then. Include work displaced by applying the effort earlier ([A.3.3.TR §§4.1–4.2](https://fpf.tools/A.3.3.TR:4.1)).

Suppose the rate is constant during each period of length `h`. Each unit of effort adds a positive `g` to the rate from the next period onwards. Moving `u` units of effort one period earlier raises the rate by `gu` for one period. Both schedules give the same rate afterwards. With enough work, no other limits and continuous output, the earlier schedule delivers `guh` more by the end of that period. To cover a shortfall at that deadline, divide the shortfall by `gh`. Can we bring that much effort forward one period? If we can only move whole shifts, find the smallest available move that covers the shortfall. Recheck the other deadlines. If the gain fades, saturates or depends on the pace of the effort, trace the change with that response law instead. A rise measured after the effort cannot by itself establish that law.

**Would a higher rate here suffice?** Start from what must have been achieved by the end of the interval. For a backlog, use the recipients’ deadlines or the applicable service rule to determine which items may still wait and how many. If some items have earlier deadlines, apply the count up to each of those deadlines too. Add new entries and returns to the starting count. Subtract items leaving by other routes and the permitted remainder. The positive part is the number of completions required for those flows (C.29.BB). Use one counting rule and flows possible together. If work returns, distinguish completions from distinct items. Can a second visit start only after the first finishes? Counting every permitted withdrawal gives only a lower bound if some may never occur. Recalculate for the proposed intervention if it changes who enters, which work returns or what qualifies as complete. To establish feasibility with different deadlines, check that the same plan completes the right items by each deadline. If each item takes one slot, include every item that must be complete by the end of the period and choose enough of the others to meet any overall target. Match the selected items to distinct slots that start no earlier than readiness and finish by the applicable deadlines. Check the matches together. To rule out meeting the target, show why no permitted selection and assignment works.

**When must the work be ready?** Take a shared stage with a finite schedule of free slots that can all be used together. Each slot can finish one item by the deadline. Any item ready by its start can take it. Ready items can wait. To finish at least `n` distinct items, take the last `n` slots in order of start. Fewer than `n` rules out the target. By the start of the `i`th of those slots, at least `i` items must have become ready, including those already taken. At a tie test the last position with that start. Only `n − i` slots start later, so fewer ready items would leave too few completions. These conditions suffice too. Assign the first `n` items in order of readiness to the chosen slots.

**How many items must become ready sooner?** Let `N ≥ n` be the number of items, including those now due too late. By each tested start count how many would already be ready on the present plan. Subtract that count from the number required by then. Take the greatest shortfall, or zero if all counts suffice. At least that many items must move forward. One changed date can add at most one to the count at the worst shortfall.

Suppose we can freely advance any dates without delaying anything else. Take that many items with the latest readiness dates and have them ready by the first chosen start. At each tested start we gain the full number unless fewer items were due later. In that case all `N` are now ready by then. So the greatest shortfall suffices. Advancing one item can cover shortfalls at several starts ([§4.1](https://fpf.tools/C.27:4.1)). With limits on preparation, different qualifications or competing demands, try the actual feasible assignments (C.39.SA). The shortfalls still give necessary counts for those slots.

Show the planners how many items must be ready by each tested start, how many the current plan would supply by then and where it falls short (C.43 §4.1.1). Can a change still release enough work by the affected starts, or would you have to move the slots themselves? Compare the possible completions under each plan. A forecast returned in time to alter the plan can prevent the predicted shortfall. To attribute the difference to the change, recover what would have happened under the earlier plan (C.28).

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

Identify resistance such as lag, stored work, queue pressure, coordination cost or residue. “Unknown” can support a local diagnosis. Forecasting sustained acceleration or making a stronger claim (§5) needs its own grounds. Give the actual basis in `reasonForReading` — an evidence relation, measurement result, model or planning assumption, diagnostic judgement or result from another method. State the supported use. Rule out a plausible misuse if it could affect the conclusion, its grounds or the decision. Give a reason to reopen when later reliance depends on it.

#### C.27:3.2 - Readable Actor and Intervention Boundary

Use the names in the plan, procedure or work record. Trace the action to whoever would carry it out or, for work already done, to the system that performed it. If a role name fits several performers, distinguish them where the claim depends on which one acts. When the wording attributes a change to someone, separate the evidence of what they did from the grounds for attributing that effect to it ([§4.2](https://fpf.tools/C.27:4.2)).

If the receiving claim relies on performed Work, identify the actual System actor, recover its A.13 core, and independently admit the dated Work under A.15.1. Add F.6 afterward only when the temporal claim also needs precise assignment-bound attribution.

If the claim relies on a local system-role kind, System classification, or assignment, add each distinction separately. An assignment does not act and does not supply authority; cite its directly declared relation species and exact obtaining occurrence while still naming the holder System.

For a non-system input, name its actual direct relation to the temporal behavior, or keep it as an unresolved or source-side intervention claim. Keep authority, WorkPlan, capability, performed Work, and claimed effect separate.

#### C.27:3.3 - Rhythm, Coasting, and Reversibility

Observed cadence can remain Dyn1. From the work whose rhythm matters, pick the events to time and the spacing or order to compare (C.27.TA §4.4). To infer independent initiation, establish what prompted those events. A practice schedule can concern different events altogether. Explaining how effort, coordination or recovery changes the rhythm is Dyn2, even when nobody proposes to intervene.

For coasting, find what can keep the work going after the input changes and for how long. Separate what the work could already draw on at the change from what would still arrive afterwards. If each completion consumes one prepared unit, then by any date completions cannot exceed the initial stock plus replenishment less other withdrawals. At the first date the proposed output exceeds that bound, sustaining it requires another supply or a different method. To test whether output could have continued without replenishment, set replenishment to zero and establish which other withdrawals would still occur. Check the bound throughout, in the actual order of use. A shortfall rules out that course. To rule out coasting on the initial stock, exclude every permitted course. If the bound holds, check what else could have limited the work. When practice or skill sustains the rhythm, establish what preserves or erodes it and what would distinguish its contribution from remaining prompts or commitments.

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

**How far can each reading carry the claim?** Which quantity had to stay within which limit and over what period? A device that records a peak can answer a question that spot readings leave open. Check its response to a short excursion. For spot readings, trace what can change the quantity, such as relative motion of two print units (§4.5). Use the operating constraints or a supported model to bound how much those changes could add up to during the gap. Include effects of sampling itself (C.26.1 §4.4). A slope fitted to the readings needs separate grounds before you can use it as a speed limit.

Suppose an error must stay at or below `B`. It can change in either direction by at most `Lh` in any elapsed time `h`, with `L > 0`. Take a finite record. Each reading at time `s` places the error in a closed range `[l,u]` ([C.16.IR](https://fpf.tools/C.16.IR:4)). Use the same time reference, units and subject throughout. If the reference signal jumps, check both sides and use the rate bound only where it holds.

**First check that the readings fit together.** Start with the first range. At the next reading, extend the surviving range down and up by `L` times the elapsed time and intersect it with the new range. Repeat in time order. An empty intersection calls for checking the records and the model. Otherwise each surviving value can be reached from some earlier one by a straight segment. With simultaneous readings take their intersection. This test suffices for consistency when those ranges and the rate bound are the only restrictions on the curve. For a nonnegative error keep the ranges nonnegative. If a calibration parameter is unknown but constant across readings, require one value that works throughout.

**Mark the time each reading covers.** Use each report’s own upper end `u` here. Intersections check consistency. A tighter bound derived from several reports needs its premises whenever you use it. At time `t` the error is at most `u + L|t − s|`. For every reading with `u ≤ B`, mark the interval

`[s − R, s + R]     where R = (B − u)/L.`

If the marks cover the required period, the limit held. Include both ends. Sort the intervals by their starts and extend the covered stretch until you finish or find a gap. Consistency and coverage take two linear scans after sorting the readings and the marks in their respective orders. For exact rational data compare endpoints by multiplication if division would round away a gap. With zero possible change, intersect all the ranges once and use that constant range everywhere.

**What does a gap mean?** For a nonempty finite record under just these restrictions, follow the lowest of the upper bounds `u + L|t − s|` at each instant. This curve obeys the rate bound because none of the individual bounds changes faster. At each reading its own bound keeps the curve at or below the upper end. The curve stays above or at the lower end because it dominates every compatible history, and the first check found that one exists. So it is itself possible and exceeds the limit in every gap.

**Was a breach unavoidable?** Use the highest lower bound `maxₛ(lₛ − L|t − s|)` and include zero among the bounds for nonnegative error. By the same argument this is a possible curve below or equal to every compatible history. Over a closed period each term peaks at the point nearest its reading time. If any such bound exceeds `B` there, even a reading outside the period can force a breach. Otherwise the lower curve stays within the limit and a gap leaves both answers possible. Check both curves against any additional restrictions before relying on them.

**Is reaching the limit itself a failure?** If the error must stay strictly below `B`, use the same two curves. Now each reading with `u < B` covers only the open interval `(s − R, s + R)`. That reading’s upper bound reaches `B` at either end. Check the ends of the required period and every point where two open intervals just meet. Unless another reading covers it, even one uncovered instant admits failure. If the lower curve reaches or exceeds `B` anywhere in the period, failure is certain. Otherwise that curve still gives a possible pass.

**How accurately can we report the peak?** Take a nonempty compatible record and a closed, bounded period. When both curves above are possible, their peaks give the smallest and largest possible peak. To find them, check the ends of the period, the reading times inside it and the points where two straight pieces of the bounds cross. Include the zero bound where it applies. Between successive points each curve follows a straight line. If we can report any number, the midpoint of the two peaks minimises the largest possible absolute error. No answer can be closer than half their difference to both extremes. If the display permits only certain values, moving away from the midpoint adds exactly the distance moved to this worst error. Choose a nearest permitted value if there is one.

**When should we take the readings?** We want to estimate the peak over a closed period of length `T > 0` and report a number after the readings. Suppose we can use any sampling times in that period and report any real value. Each reading measures the quantity itself without disturbing it and can err by up to `e ≥ 0` either way. Assume every curve and set of reading errors within this allowance and the rate bound `L > 0` is possible. Take at least one reading. How far in time could a peak be from the **nearest** reading? If there are two or more readings, halve the widest gap between successive readings. At either end count the whole distance to the first or last reading. Take the largest of those distances, `r`.

For spot readings, if the highest reading is `M`, the true peak is at least `M − e`. At any instant the nearest reading puts the quantity at or below `M + e + Lr`. Halfway between those bounds, `M + Lr/2`, gives a worst error of at most `e + Lr/2`. Why allow for **half** the possible rise? A peak can hide between readings, but the largest reading already puts a floor under it.

No rule for reporting the peak can guarantee a smaller error at those times. Take equal readings `M`, with `M ≥ e`. One possible curve stays at `M − e`. Another starts from the value `M + e` at every reading and adds `L` times the distance to the nearest reading at every other instant. That distance changes by at most the elapsed time. Both curves fit the same readings and their peaks differ by `2e + Lr`.

With `n` readings, each can cover at most `2r` of the period. So `r ≥ T/(2n)`. Measure at the centres of `n` equal parts to attain this. Even a rule that chooses the next time from earlier readings has to handle a run of equal readings. Take the times it would choose on that run. The two curves above give it those same answers throughout. Thus the least error we can guarantee with `n` readings is `e + LT/(4n)`. If the agreement requires readings at both ends, use at least two and space them evenly. One of the `n − 1` gaps must be at least `T/(n − 1)`. Equal spacing gives `r = T/(2(n − 1))`.

For a required accuracy, choose the smallest permitted count that makes the appropriate bound fit. For `L > 0`, no finite count here guarantees an error of `e` or less. For a constant quantity one reading already guarantees `e`. If the instrument averages over time or the motion obeys stronger constraints, check what it would actually report and which histories remain possible ([PHY.9 §4.5](https://fpf.tools/PHY.9:4.5)). For a verdict on an actual run use its individual readings and the threshold above. Can we guarantee a correct yes or no in advance? Even exact spot readings can all equal an allowed limit `B`. For `L > 0`, both a constant `B` and the curve starting from that level and rising above it by `L` times the distance to the nearest reading fit that record. Their peaks give opposite verdicts for every finite schedule.

**What would let us promise a verdict?** Suppose we know in advance that the **peak** is at most `a` or at least `b`, with `0 ≤ a < b`. If reaching the limit `B` is allowed, take `a ≤ B < b`. If reaching it fails, take `a < B ≤ b`. First fix the sampling times. For a peak at or below `a`, the highest reading is at most `a + e`. For a peak at or above `b`, a reading within time `r` of the peak must reach at least `b − Lr − e`. If `b − a > 2e + Lr`, the readings distinguish the two cases. Otherwise equal readings `a + e` can come from either a constant `a` or the rising curve from the equal readings argument with `M = a + e`. Its peak is `a + 2e + Lr`. Even equality can conceal the difference. Taking more readings cannot bridge a gap of `2e` or less. If the times depend on earlier readings, follow the rule on repeated answers `a + e`. If the spacing fails the strict test on that branch, both curves give those answers and lead to those same times. When a finite guarantee is possible, even an adaptive rule needs at least as many readings in the worst case as the best fixed schedule. A widely spaced schedule on another branch can still suffice. Even one reading above `a + e` would already settle the question.

Now suppose it is the **quantity at every instant** that must stay out of the open interval between `a` and `b`. The rate bound rules out jumping across that interval. One reading suffices when `b − a > 2e`. For a smaller gap or equality, even the two constant values can give identical records. Before specifying the instrument, find out which exclusion the physical process warrants.

To distinguish two possible histories, look for a time when they give different values. Would the proposed observation, with its actual precision, separate them? To judge the whole period, check the remaining histories against the limit again. Compare the histories in [§4.5](https://fpf.tools/C.27:4.5). What extra reading could rule one of them out?

**Back to the work.** A later observation can settle what happened earlier. To find out how long the operator could justify continuing at the time, keep only reports usable by the choice and allow for how long it takes to act ([C.27.RTA §4.4.1](https://fpf.tools/C.27.RTA:4.4.1)). Follow the same readings into [the operator’s choice](https://fpf.tools/C.27.RTA:5.2).

