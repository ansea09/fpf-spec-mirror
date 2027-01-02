---
chunk_kind: "child"
pattern_id: "C.40.CD"
pattern_title: "Develop Problems and Ways of Solving Them Together"
section_id: "C.40.CD:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.40.CD/C.40.CD__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.40.CD — Develop Problems and Ways of Solving Them Together"
  - "C.40.CD:5 — Archetypal Grounding"
line_start: 107323
line_end: 107389
dependencies:
  - "B.5.MPC"
  - "B.5.MPC.R"
  - "B.5.QD"
  - "B.5.RC"
  - "B.5.TU"
  - "C.11.DUA"
  - "C.18"
  - "C.19"
  - "C.39.INV"
  - "C.39.RO"
  - "C.40"
  - "C.40.CD"
keywords:
---

### C.40.CD:5 - Archetypal Grounding

The constructed cases in §§5.1–5.3 give the conditions and operations available for each task. Section 5.4 uses a published experiment to show how work on another task can improve an existing solution.

#### C.40.CD:5.1 - A mixed transfer leaves a narrower comparison available

An investigation requires each error/non-error comparison to share both setup and temperature regime. An existing grouping operation uses setup alone. The permitted target records are:

| Record | Outcome | Setup | Temperature |
| --- | --- | --- | --- |
| T1 | Error | S1 | Warm |
| T2 | Acceptable | S1 | Cool |
| T3 | Error | S2 | Warm |
| T4 | Acceptable | S2 | Warm |

The source operation returns T1–T2 and T3–T4. Comparing those outputs with the target rule exposes the first pair's temperature mismatch.

The changed local problem is to return eligible pairs and expose where no comparison is supported. An available filtering operation adds temperature to the grouping key. It returns T3–T4 and no eligible S1 pair. This operation constructs the target comparison; repeating the old setup-only grouping would preserve the mismatch.

The result permits the S2/warm comparison if it serves the investigation. The S1 question remains open. A next inquiry can seek a comparable S1 record when obtaining it could change the needed explanation; alternatively, receiving work can use the narrower result or stop. The original source operation retains its uses where setup alone was the applicable rule.

The grouping has established eligibility for comparison. A causal explanation would need the separate reasoning and observations for that claim. Section 4.3 permits filtering here because the first grouping offered every pair that could pass the tighter test.

**What should the analyst send before the source closes?** Suppose the next analyst must also be able to revise the grouping if the investigator later allows a comparison across temperatures within a setup. The list of eligible pairs serves today's request. It cannot support the revision. Change T2's outcome to Error and today's list stays the same, but under the relaxed condition the T1–T2 error/non-error comparison disappears. No operation on that list alone can give the right answer in both cases.

If permitted, send the four records with their fields and the rule for deciding eligibility. The recipient can group by setup and temperature or by setup alone and compare the outcomes within each group. Releasing only T3 and T4 may be cheaper but leaves the next investigator unable to recover the S1 pair. If only the two answers were due and sending both was allowed, computing them in advance could suffice. That would leave the revision to the first analyst.

**Which investigation would show why the two grouping methods differ (§§4.2, 4.6)?** Ask for all and only eligible pairs. With T2 marked Error, both methods pass under both temperature rules. Restore T2 to Acceptable. The grouping by setup alone now wins under the relaxed rule and loses under the strict one if the other method always requires the temperature to match. The comparison needs records that differ in temperature within one setup **and** differ in outcome. To find such a comparison, group by setup and look for opposite outcomes at different temperatures in the same group. T1 and T2 qualify after the change. Does the selection shown to the analyst already supply that pair? To establish who chose the records, look at the analyst’s work before either change was suggested. To establish who saw the need to compare, look earlier still, before anyone asked how the methods differ. Seek a new observation only for an unresolved question about current performance.

**Could we let the next analyst do the grouping without giving the names of the temperature regimes?** Suppose the analyst still has record identifiers, setups and outcomes. The only choice is whether to require matching temperatures. For each setup, send which records belong together by temperature, without the temperatures themselves. The analyst can decide whether to keep that division and make the comparisons either way. Neither test asks what a temperature regime is called or compares temperatures across setups. Regrouping therefore needs only the within-setup matches (§4.5). Now allow the investigator to ask for warm comparisons alone. Both T3 and T4 could have been cool instead. The groups would be identical but T3–T4 would no longer qualify. Check what the grouping itself would disclose before offering it.

#### C.40.CD:5.2 - An obstruction changes the mathematical question

A scheduling model represents pairwise conflicts by the finite undirected path A-B-C-D. There are no capacity or precedence conditions in this model. Assigning A and C to session 1, B and D to session 2 satisfies its conflicts.

A new conflict A-C creates the triangle A-B-C. Applying two-coloring now exposes an odd cycle. Two sessions are impossible under the retained pairwise-conflict model.

That result supports the next mathematical question: what is the least number of sessions? The triangle requires at least three. The assignment A=1, B=2, C=3, D=1 satisfies every edge, so three suffice and are minimal. The obstruction and construction together answer the new question.

If the receiving project has only two sessions, the new mathematical answer identifies a resource mismatch. Check why each pair cannot meet in one session. For a shared instructor, compare the times they are actually needed and whether another instructor can take over. If A, B and C really must each occupy one of the two sessions and none of the three pairs can share one, change a real conflict condition, obtain another session or report that the stated assignment cannot be supplied. Finding the minimum number of sessions answers the resource question. It does not itself give the project a third session.

The successful three-session construction opens a further question when more conflicts are expected: which additions remain compatible with three sessions? Adding A-D invalidates the old assignment because A and D both use session 1. Retain A=1, B=2 and C=3, and move D to session 2. This changed construction satisfies all five conflicts.

If B-D is then added as well, every pair among the four vertices conflicts. Four sessions are now necessary, and assigning one vertex to each session attains that bound. The successful construction has led to a new question, a local repair and then a limit on that repair. These results distinguish which anticipated conflicts can be accommodated with three sessions and which require changing the allocation conditions. Return to §§4.2 and 4.4 to distinguish the failure of an assignment from a lower bound on every assignment.

#### C.40.CD:5.3 - A physical invariant replaces a timed operation

**The timer works. Why look at the level?** A dispenser must deliver 40 cm³. At a constant `q = 20 cm³/s`, the timer correctly stops the flow after two seconds (`V = q t`). To check the dose independently, look at what the reservoir lost. Could the check itself tell us when to stop?

The reservoir has constant cross-sectional area `A = 10 cm²`, starts at height `h₀ = 15 cm` and has no inflow or leakage. The supplied model treats the level reading and shutoff as ideal. Conservation and geometry give the dispensed volume:

`V = A(h₀ − h)`.

After a correct dose the level is `15 − 40/10 = 11 cm`. Conversely, reaching 11 cm means that 40 cm³ has run out. Use that reading to stop the flow. Both methods work at the original rate. Now ask which can deliver the same dose without knowing the flow rate. With variable outflow, two seconds no longer determine the volume. The level still does. If the flow stops short, however, the level rule alone cannot ensure completion.

The volume balance supplies a control rule under these assumptions. To build the dispenser, check when the level can actually be read (C.16) and how the controller produces and delivers the intended command (C.29.3). For a missing calculation use C.29.2. If flow continues while the valve closes, [work back from the dose](https://fpf.tools/B.5.MPC.IC:4.1). If another `d` cm³ will pass after the signal, give it at `11 + d/10` cm, provided that level is reached and the valve can respond as assumed. If two different amounts could pass after the same signal at the same level, that setting cannot guarantee exactly 40 cm³.

Suppose the dispenser must also finish within eight seconds. Suppose `q(t) ≥ 5 cm³/s` until the target level. If the dose were still unfinished at eight seconds, at least `5 × 8 = 40 cm³` would already have flowed out. Thus the dose is complete by then under the same ideal model. A lower bound of 5 at every instant is sufficient. A pause can still leave enough time. Work forward to the deadline. Divide those eight seconds into intervals. For each, take a flow rate you can guarantee as long as the dose is unfinished and multiply by the interval length, counting zero during pauses. Add the volumes. Under ideal shutoff a sum reaching 40 cm³ by the deadline guarantees completion. For example, a pause of up to three seconds still leaves enough time at 8 cm³/s throughout the rest. If shutoff takes time, include that delay and its outflow as above. If the evidence allows both a late and a timely dose, keep the deadline unresolved or change the physical arrangement. Return to §4.3 if either reaching the level or stopping there comes into doubt.

**What can the dispenser measure?** Keep the times as well as the levels. Under the same balance, divide the volume lost between two readings by the elapsed time. The dose and its duration now give the mean flow. Could we tell whether the flow slowed down? First ask whether the **mean** flow was lower in the last second of a two-second dose than in the first. Read the level at the boundary between them. A steady 20 cm³/s and a first second at 30 followed by a second at 10 both deliver 40 cm³ in two seconds. At one second the levels would be 13 and 12 cm respectively. If only these two histories are possible, any exact reading strictly between the start and finish distinguishes them. Their levels differ most at one second. Even there, a possible error of half a centimetre either way would allow a reading of 12.5 cm for both.

With other flow histories possible, exact readings at the start, the common boundary and the end still give both means. If the second mean is lower, some later flow was lower than some earlier flow. Equal means can hide a slowdown. Compare the steady 20 cm³/s with 30 for the first half of each second and 10 for the rest of each second. Both give 15, 13 and 11 cm at the three readings. Halfway through the first second the levels would be 14 and 13.5 cm respectively. An exact reading then separates these two histories. The readings alone cannot tell us the instantaneous flow. To investigate the change, compare designs by which readings they let us take and retain, even among designs that all dispense the right dose (§4.5).

#### C.40.CD:5.4 - Why try the new gait on flat ground?

In [POET, Figure 7](https://arxiv.org/pdf/1901.01753v3#page=17), a simulated walker could cross flat ground in a crouch. Small stumps let it advance but often tripped it. On that terrain it learnt to stand and jump. Clearing the stumps gave no reason to prefer jumps on a flat course. What else had changed? Transferring the learnt policy back let the walker develop a better **walking** gait. After 3,000 iterations on flat ground, the authors report scores of 349 with this transfer and 309 without it. To budget a new search, ask also what it would cost to generate the terrain and train the other walker (§4.6).

