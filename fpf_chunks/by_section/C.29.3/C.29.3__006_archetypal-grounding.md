---
chunk_kind: "child"
pattern_id: "C.29.3"
pattern_title: "Computational Realization"
section_id: "C.29.3:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.3/C.29.3__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.29.3 — Computational Realization"
  - "C.29.3:5 — Archetypal Grounding"
line_start: 81775
line_end: 81894
dependencies:
  - "A.3.3"
  - "A.6.1"
  - "B.5.MPC"
  - "C.16"
  - "C.29.2"
keywords:
---

### C.29.3:5 - Archetypal Grounding

These constructed cases expose different realization failures. They establish consequences of the stated models; using an apparatus also requires physical and operating knowledge.

#### C.29.3:5.1 - Carry a calculated count through a finite command interface

The controller has to deliver the requested count. To interpret that count as travel we need a motion model. A robot's supplied motion model uses rolling without slip, effective wheel radius 0.05 m, ten motor revolutions per wheel revolution and one thousand commanded increments per motor revolution. Positive motor increments produce forward travel. Successful execution completes the requested relative increment.

For a requested distance d, calculate and round:

~~~text
N = nearest integer to ((d / (2π × 0.05 m)) × 10 × 1000)
modeled displacement = N / 10000 × 2π × 0.05 m
~~~

One metre gives 31,831 increments and a modeled displacement of approximately 1.0000003576 m. Rounding contributes at most half an increment, approximately 0.0000157080 m. This bound concerns command discretization under the supplied motion relation.

The interface accepts signed 16-bit values from -32,768 to 32,767. The one-metre input is representable. Two metres require 63,662 increments, which cannot be prepared as one positive value in that field.

Suppose the interface wraps modulo 65,536 and interprets the result as signed. Then:

~~~text
63,662 − 65,536 = -1,874
modeled displacement ≈ -0.0588734463 m
~~~

The calculation of the desired count remains correct; input preparation changes the delivered count. An interface that rejects the value would produce a different failure, so the interface behavior matters.

One repair uses two completed commands of 31,831. Under the relative-addition rule, their total is 63,662 and their modeled displacement is approximately 2.0000007151 m. The preparation now supplies two representable values, and the execution argument uses addition across their completed displacements.

If a command means "reach this absolute count," repeating 31,831 leaves the same target. For an absolute interface, reconstruct the target from the initial count and check that the resulting target is representable. B.5.MPC supplies the wider comparison when the motion model or the count's physical meaning also changes.

A range restriction is another useful repair. The largest positive relative command corresponds to approximately 1.0294056648 m under this model. Whether that restriction is adequate depends on the requested motion. A deadline can make two commands unsuitable even when their displacements add.

**What if the drive must start before the wheel size is reported?** Keep the two-metre target and the relative commands. In this variation, the installed wheel has a fixed effective radius of either 0.050 m or 0.049 m. The controller must deliver the nearest whole count for the complete trip. It has time for two positive commands. Either command can take any value from 1 through 32,767. The controller has no other way to distinguish the wheels. It learns the radius after committing the first command but in time to calculate and issue the second. Assume that both commands complete and that all intermediate positions on the way are allowed.

The required totals are 63,662 and 64,961. Repeating a rounded one-metre count for the smaller wheel gives 32,481 twice, one increment too many. Keeping the earlier first command of 31,831 also fails. It leaves 33,130 for the smaller wheel, beyond the range of the second command.

In §4.3.1 both A and B are the integers from 1 through 32,767. The radius report identifies the required count in R. For a total of 64,961 the first command must supply at least 64,961 − 32,767 = 32,194 increments. For 63,662 it must supply at least 30,895. Any first count from 32,194 through 32,767 leaves a positive remainder that fits in both cases. For example, send 32,194. When the report arrives, subtract that count from the required total. Send 31,468 for the larger wheel or 32,767 for the smaller one.

Now suppose that with either wheel the report might arrive only after the second command is due. In its absence, the same two commands would have to produce different totals. That guarantee is impossible under these assumptions. An earlier report, a local way to identify the wheel or a change to the permitted procedure would reopen the calculation.

**Reverse the order.** To see why the first commitment matters, suppose the required total is 1 or 3 counts. The controller learns the total after the first opportunity to act and before the second. It can issue or skip a one-count increment at the first step and a two-count increment at the second. Issue 1 first. Skip the second increment for 1 and issue it for 3. Reverse the available increments. Issuing 2 now rules out 1, while skipping it rules out 3. Both totals are possible with either order if the target is known at the start. Section 4.3.1 asks what remains possible on the information actually available.

**Who did the calculation?** Suppose a service computes a count from a wheel radius supplied by its caller. The count alone leaves open who established the radius and whether the controller used this reply or a value it already held. Look for the measurement and for the controller’s record of the value it used (§4.7).

The result is a command procedure with a stated input range and composition rule. To assess travel, determine whether the commands were completed and use a measurement or physical relation that accounts for consequential slip and effective radius.

#### C.29.3:5.2 - Read an analog sum with the output scale it needs

An existing analog channel is intended to supply the sum of two numbers x and y in the range 0 to 10. Its input preparation sets voltages:

~~~text
Vx = x / 10 volts
Vy = y / 10 volts
~~~

Each source is connected through an equal resistor R to one common node. The supplied electrical model has ideal voltage sources, equal resistances, settled behavior and zero readout current. The resistor-current relation and current balance at the node give:

~~~text
(Vx − Vout) / R + (Vy − Vout) / R = 0
Vout = (Vx + Vy) / 2
~~~

The arrangement produces an average voltage. To obtain the intended sum, derive its readout:

~~~text
decoded result = 20 × [Vout expressed in volts]
               = x + y
~~~

For x = 8 and y = 6, preparation gives 0.8 V and 0.6 V. The node gives 0.7 V. Decoding returns 14. Reusing the input scale, ten units per volt, would return 7.

The calculated sum now agrees with the decoded voltage in the stipulated circuit model. To use a reading from an actual channel, establish that the wiring, loading and time allowed for settling justify the model. Input preparation and output interpretation use different factors because the intervening operation halves the voltage sum.

Now allow each prepared input voltage an error of at most 0.001 V. Suppose the readout indication has an additional error of at most 0.002 V under the same circuit model. Adding the separate bounds gives an upper bound for the error in the indication. The errors need not reach their limits together.

~~~text
absolute error in the indication ≤ 0.5 × 0.001 V + 0.5 × 0.001 V + 0.002 V = 0.003 V
decoded-result error ≤ 20 × 0.003 = 0.06
~~~

An absolute tolerance of 0.1 is therefore met under these bounds. A tolerance of 0.01 is not established by them. Compare better input setting or readout with a different realization. Consider relaxing the tolerance only if the receiving work permits it and any change to an agreed limit is authorized. The bound is deterministic. It assumes neither cancellation nor a probability distribution.

If the instrument loads the node or the resistor values differ, the stated averaging relation needs revision. Those changes belong in the circuit and measurement account, through C.16 where appropriate. The common realization method supplies the preparation/execution/readout comparison and the receiving error calculation. Electrical design supplies the physical law and component behavior.

#### C.29.3:5.3 - Limit admissions and estimate how many visitors are inside

A demonstration room has a capacity of three visitors. It starts empty with three distinct cards in a free stock. One card is issued to a visitor before entry; the visitor retains it inside and returns it after exit. Every entry follows this rule, each visitor inside holds one card, each card is exclusively assigned, and cards are not lost or duplicated.

At each arrival the attendant has to decide whether to admit the visitor. The rule must keep the number inside at or below three, including while other people enter and leave. The attendants can carry out this computation with the cards themselves.

A card can be Free, Reserved outside, Inside with its visitor, or Awaiting return after exit. Let F, R, I and E count those states. The fixed stock gives:

~~~text
F + R + I + E = 3
occupancy = I
occupancy = 3 − F − R − E ≤ 3 − F ≤ 3
~~~

Issuing a card changes Free to Reserved. Entry changes Reserved to Inside. Exit changes Inside to Awaiting return. Return changes Awaiting return to Free. Cancellation can return a Reserved card to Free while its visitor remains outside.

Every operation moves one existing card between states. Entry requires its exclusive reservation. Return requires that its visitor is outside. These conditions preserve both the stock and the association between visitors inside and Inside cards. They establish the capacity bound throughout permitted histories, including overlapping admissions.

After two cards have been issued, one visitor may be inside and the other waiting outside. Then F = 1, R = 1, I = 1 and E = 0. The count of unavailable cards is 2, while occupancy is 1. Reading occupancy as 3 − F would be wrong. That count is an upper bound and equals occupancy when R = E = 0.

An entrance with access to a free card can reserve it for one visitor. If all three cards are issued and none is free, another reservation must wait. The room itself could be empty with all three cardholders still outside, or full with all three inside. The total free-stock count tells whether any card remains to be issued. To issue one at a given entrance, that entrance needs access to it. With all three cards free, the room is known to be empty. When several occupancies fit the available count and the exact number matters, count the visitors inside or reconcile entries and exits to the same instant.

A second entrance can share the same stock or receive a partition of it, such as two cards at one entrance and one at the other. Both preserve the total of three. Giving the second entrance three copied cards instead permits six simultaneous admissions, despite each attendant following their local procedure.

Partitioning can cause waiting at one entrance while a card is free at the other. Moving an existing free card preserves the total; creating another accepted card changes it. This separates the capacity property from the additional question of useful service across entrances.

Under these rules at most three visitors can be inside. Subtract the number of free cards from three. This gives an upper bound on how many visitors are inside now. Some issued cards may still be outside. The administrative method supplies controlled entry, exclusive possession and return. The count works because each visitor inside has a different card from that stock and none of those cards is free.

#### C.29.3:5.4 - What the separate results leave open

**Where should we choose the lots?** Two packing lists can have the same total and name entirely different lots. If the lists have no lot in common and the sender cannot tell which list applies, the sender cannot reliably name even one lot. Can the sender request the amount and leave the selection to a storekeeper who can see the list? That works only if the storekeeper can reserve and dispatch suitable lots in time and the agreement allows that choice (§4.3.1).

**Did the sampler supply the required pair?** We need two independent fair bits. They differ on two of the four equally likely pairs, giving a probability of one half. Reporting the same fair bit twice produces two individually fair outputs that never differ. Testing each output separately would miss the failure. Return to §4.5 to derive the probability for the joint event.

