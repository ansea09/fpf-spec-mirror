---
chunk_kind: "child"
pattern_id: "B.5.QD.CF"
pattern_title: "Reformulate a Problem by Examining Its Conflicting Assumptions"
section_id: "B.5.QD.CF:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.QD.CF/B.5.QD.CF__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.5.QD.CF — Reformulate a Problem by Examining Its Conflicting Assumptions"
  - "B.5.QD.CF:5 — Archetypal Grounding"
line_start: 56653
line_end: 56710
dependencies:
  - "B.1.5.EW"
  - "B.5.FM"
  - "B.5.QD"
  - "B.5.RA"
  - "B.5.TC"
  - "C.11.DUA"
  - "C.40.CD"
keywords:
---

### B.5.QD.CF:5 - Archetypal Grounding

The following constructed cases supply the conditions needed for their reasoning. They demonstrate different reformulations and a case in which the original demand remains impossible.

#### B.5.QD.CF:5.1 - Distinguish operating conditions without inventing a machine

A proposed device has one fixed setting p. Work calls for a setting of at least 6 and quiet operation for one of at most 2. No fixed value can serve both uses.

Recover the extra premise: the setting is fixed across those operating conditions. Let p_work and p_quiet describe the two values. The account is:

- p_work ≥ 6;
- p_quiet ≤ 2;
- p_work = p_quiet.

Release just the equality. The pair (6,2) fits. If both inequalities concern the same operation at the same time, the equality must stand and `6 ≤ p ≤ 2` remains impossible.

**How early must the controller know which value to supply?** Suppose the next period starts in T seconds. The device starts at 2. The next period may be work or quiet operation. During preparation it can hold its setting or move freely between 2 and 6 at any speed up to r units per second (r > 0) in either direction, reversing instantly. For this example the same range applies throughout the next period. The limits above therefore leave only 6 for work and 2 for quiet operation. A reliable signal first tells the controller which period is coming h seconds before the deadline, with `0 ≤ h ≤ T`.

Even with advance knowledge, reaching 6 needs `rT ≥ 4`. Until the signal, either destination is possible. The setting then must be within `rh` of each, yet they are four units apart. Thus `2rh ≥ 4`.

**Both conditions together suffice.** Hold at 2 until `4/r` seconds remain. Move to 4 at full speed. At 4 there are `2/r` seconds left. By then the signal has arrived, since `h ≥ 2/r`. If the message arrived early, retain it until this choice. Continue to 6 for work or reverse to 2 for quiet. The controller can start preparing before it knows the destination.

If the full trip takes three seconds and T ≥ 3, one second of notice still fails. A second and a half suffices. **Change one condition.** Suppose the quiet limit of 2 still applies until the signal arrives. The device must wait at 2. Now the controller needs all three seconds of notice.

**An example with several ties.** Suppose a designer can choose a setting for each of four successive periods A, B, C and D. A and D require at least 6, C at most 2. B allows either value. The controller initially holds one setting throughout. At which boundaries must the designer enable a change? If a separate control draws power even when left idle, the power budget could cap the number of changes we can enable. For this calculation assume there is no such limit, that a change at any boundary is instantaneous and that all settings between 2 and 6 are available.

Keeping the same setting across both A–B and B–C would make A and C share a value. At least one of those ties must go. Try enabling a change at B–C. Now C and D still share a value, which is impossible even with every other boundary open. This second conflict requires a change at C–D. The two conflicts concern disjoint sets of boundaries, so at least two changes are needed. Settings 6, 6, 2, 6 attain that bound. For a real controller, return to the time and means of switching in §4.4.

#### B.5.QD.CF:5.2 - Replace an assumed means while retaining two outcomes

A team must reproduce an earlier calculation and use new prices for new calculations. A file stores the quantity 3 and the price 10, so the earlier result is 30. Tomorrow the price becomes 12 and the new result must be 36.

The proposed practice keeps only one mutable price value. Reproducing the earlier result is taken to require keeping that value at 10; obtaining the new result requires changing it to 12. The conflict depends on that proposed means of recovering the earlier input.

Which operation needs the old price? Replaying the earlier calculation. Which needs the new one? Pricing the new order. Both may read at once, so changing the time of the update need not help. Try separating *which value a read returns*. Can we supply the old input to the replay from a record made before replacement?

For this case, the calculation is quantity times price. Retaining the input pair (3,10), the multiplication rule and the identity of the earlier calculation supplies its result 30. The pair (3,12) supplies 36. A versioned input or a retained calculation record can therefore replace the supposed need for one unchanged current value.

The scope matters. This construction suffices for the supplied arithmetic question. If the earlier result used a rounding rule, exchange rate or other input, that contribution must also remain recoverable. A claim about who approved the transaction asks another question and is not established by recomputing 30.

Now change the retained requirements: every copy of the earlier price must be destroyed, and no equivalent information may remain, but the system must later recover that price uniquely. The retained-input proposal violates the deletion requirement. The conflict has not been repaired under these new conditions. If two original prices can leave exactly the same information available at recovery, they require different answers from that identical state (§5.3).

#### B.5.QD.CF:5.3 - Return an impossibility instead of hiding retained information

A device receives one bit x, either 0 or 1. Complete erasure in this formal task means that, afterward, its entire accessible state is the same s for both inputs; there is no external record or later input revealing x. A deterministic operation g must then recover the original bit for either input.

For the input 0, recovery requires g(s)=0. For the input 1, it requires g(s)=1. The same operation on the same state cannot satisfy both. The required erasure and universal recovery are incompatible under the supplied model.

An external copy or a different final state would allow other constructions, but each changes the complete-erasure condition. Renaming an external copy as a pointer preserves information rather than meeting that condition. Returning a default value changes the recovery requirement. Neither is a solution to the original task.

The result can end the construction search under these premises. If the work instead permits a retained distinction, develop that changed question. A later physical implementation also has a physical model and its own scope; the argument here establishes the finite information constraint stated above.

#### B.5.QD.CF:5.4 - Can everyone take a break while service continues?

Two operators can each handle all ordinary arrivals alone. For one to take over, both must work together for ten minutes before the break. Can they stagger their breaks? [Work back from the handover](https://fpf.tools/B.5.QD.CF:4.3). Each break must leave room for those ten minutes on duty together before the next. Suppose the two operators can still answer ordinary calls during the briefing and the shifts allow those overlaps, including before the first break. With one operator on duty throughout and no other demands on their time, this settles ordinary coverage.

Now include urgent calls that at present only the first of these two operators can answer. A call during that operator’s break needs an immediate answer. Even a longer overlap before the break would leave no one to answer. Could they use the overlap to prepare the second operator to handle **every** such call? If the first operator’s personal authorisation cannot pass to the second, training alone will not cover the break. Establish whether another authorised operator can take over in time. If none can, show the scheduling team which calls would go unanswered and establish who could revise the staffing, break arrangements or service promise.

