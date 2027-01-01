---
chunk_kind: "child"
pattern_id: "B.5.MPC"
pattern_title: "Connect Physical, Mathematical and Computational Reasoning"
section_id: "B.5.MPC:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.MPC/B.5.MPC__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.5.MPC — Connect Physical, Mathematical and Computational Reasoning"
  - "B.5.MPC:5 — Archetypal Grounding"
line_start: 53878
line_end: 54046
dependencies:
  - "A.15.9"
  - "A.3.3"
  - "A.6.1"
  - "A.6.3.RT"
  - "B.3"
  - "B.3.3"
  - "B.5"
  - "B.5.4"
  - "B.5.MPC.IC"
  - "C.11.DUA"
  - "C.16"
  - "C.29"
  - "C.29.1"
  - "C.29.2"
  - "C.29.3"
  - "C.39"
  - "C.39.INV"
  - "C.40"
  - "U.Dynamics"
keywords:
---

### B.5.MPC:5 - Archetypal Grounding

The following are constructed cases under stated assumptions. They show how the coordinating Method obtains a jointly interpretable consequence. Physical motion, an assembled gear mechanism and an operating admission system require their corresponding physical arrangements and evidence. Start from the available contribution in each case (§4.1). In §5.1 the engineer has the motion model but needs a command. In §5.2 the designer can use a theorem only after establishing which physical contacts its edges represent. In §5.3 an attendant can already control one entrance. What must stay true across two?

#### B.5.MPC:5.1 - Construct a robot command from a motion question

An engineer wants a robot to advance by 1 m along a straight guide. The guide keeps its direction fixed. For this calculation, the effective rolling radius of the driven wheel is 0.05 m; rolling occurs without slip; the transmission makes ten motor revolutions for one wheel revolution; and successful execution advances the motor by one thousand commanded increments per motor revolution. Positive motor motion is defined to produce forward travel. The initial question is a conditional command design under those assumptions. Suppose a rangefinder rigidly attached to the robot measures along the straight guide to a fixed mark ahead. The mark stays ahead throughout the move. Subtract the final range from the initial one to obtain forward displacement, allowing for measurement error. Neither range alone supplies the displacement.

**Can we tell the two ranges apart after substitution?** Write the subtraction as `r₀ − r₁`, using the subscripts for events. Suppose an existing program already uses them for the two rangefinders. Read that expression in the program and it compares two instruments. Instead write `r₀(start) − r₀(finish)` for observations with the first instrument. Now we can change the instrument without changing either event (§4.3).

First construct the relation from the participants. One wheel revolution rolls through its circumference, 2π × 0.05 m. The motor makes ten revolutions during that wheel revolution, so that travel corresponds to 10 × 1,000 = 10,000 motor increments. Let N be the signed number of motor increments completed after the command begins. The modeled displacement s is:

~~~text
wheel revolutions = N / (1,000 × 10)
s = [N / (1,000 × 10)] × 2π × 0.05 m
distance per motor increment ≈ 0.0000314159265359 m
~~~

The factors identify wheel and motor revolutions and the unit of the command. Compare remaining still with rolling through one full turn of the wheel. The final wheel orientations agree modulo one turn, but the travel differs by one circumference. The accumulated count N retains that distinction.

Invert this relation for the target displacement:

~~~text
N_ideal = 1 m / (2π × 0.05 m) × 10 × 1,000
        ≈ 31,830.9886183791 motor increments
N_command = nearest integer to N_ideal = 31,831
~~~

Compute the ideal count from the target and the three parameters, then round. If arithmetic uncertainty straddles a rounding boundary, refine the calculation or retain the uncertainty.

The interface accepts signed relative motor-increment commands from −32,768 to 32,767. It completes a command before reporting success. Thus 31,831 fits, with the intended unit and relative meaning. For the same advance of exactly 31,831 increments, an absolute target would also require the starting count from the zero used to execute it. If a range of advances would do, [how closely must we know that count](https://fpf.tools/B.5.MPC.IC:4.4)? Check both range and mode on this drive. A data sheet giving the range only for absolute targets would not establish that the same number fits in relative mode.

Read the completed command back through the physical model:

~~~text
s_command = 31,831 / 10,000 × 2π × 0.05 m
          ≈ 1.00000035756417 m

maximum error from rounding to the nearest increment
          = 0.5 / 10,000 × 2π × 0.05 m
          ≈ 0.0000157079632679 m
~~~

No whole count gives exactly 1 m in this model. Compare the nearest command’s overshoot of about 0.358 μm with the allowed error. The half-increment bound covers rounding alone. Slip, radius error and incomplete execution can change actual travel. Motor counts alone cannot distinguish rolling from slip. Measuring travel needs a relation to position. The largest single positive command here represents about 1.0294056648 m. If even the smallest acceptable distance exceeds that, justify combining commands or change the realization.

Suppose an encoder measures motor rotation. Even agreement with a simulation based on the same no-slip assumption would leave wheel slip open. Could the wheels slip differently under load? Compare travel measured along the guide with the travel inferred from each wheel. If the counter can also change its zero, [account for the reset](https://fpf.tools/B.5.MPC.R:5.4). For an order that sets speed and duration rather than the number of increments, [change the unknown and test the deadline](https://fpf.tools/B.5.MPC.R:5.1).

**Change the motion task.** After replacing the wheel we need one move of 1,000 ± 20 μm. Travel per increment `h` stays fixed but can be anywhere from 30 to 32 μm. Keep the other assumptions. Exact calibration leaves at most 16 μm rounding error. How coarse a report can we use?

We need `980 ≤ Nh ≤ 1,020`. For a report leaving `[a,b]` possible, take `N = ceil(980/a)`, rounding up. This works if the count fits the interface and `Nb ≤ 1,020`. A larger count cannot cure an overshoot. At 30, 31 and 32 the possible counts are {33, 34}, {32} and {31}. We need at least three replies if the reply alone determines the command.

**Build the report from the commands.** Each positive count N covers `[980/N, 1020/N]`. Start at 30. Among ranges containing that point take the one reaching furthest right. Repeat at its right end until reaching 32. This gives 33, 32 and 31. A calibration service can send the index of a range it can certify. In overlaps either will do.

**What if we learn the target after calibration?** Suppose we may be asked for either 1,000 ± 20 μm or 2,000 ± 20 μm at **any** allowed h, with only the report and the target to guide us. The reply for 33 could mean 30 or 30.8. The longer move needs at least 66 increments at 30 but at most 65 at 30.8. Redesign the report while the service can still measure h.

At each step choose the furthest reach for each target separately, using `[1980/M, 2020/M]` for the longer move. One reply must support either choice, so stop at the nearer end. Repeat from there. The successive pairs (N,M) are (33,66), (33,65), (32,65), (32,64), (32,63), (31,63). The service certifies the common range and sends the pair index. Once the target arrives, use its count.

**Why is this a minimum?** This is the [interval construction in B.5.MPC.IC §4.5](https://fpf.tools/B.5.MPC.IC:4.5). Both targets remain possible at every step size. A pair of counts is one [rule for answering later](https://fpf.tools/C.39:4.3.4.13). Its common interval cannot extend past the earlier of the two ends. Each of the six pairs attains that limit from the point reached.

**Would it help to tell the service the target earlier?** With exact calibration the longer move alone needs four codes by the same rule (66, 65, 64, 63). If the service knows the target before coding and the operator knows it before acting, four codes suffice for either move. If only the operator learns the target early and cannot pass it on, the service still needs six codes. Cutting the range at every switch of either separate plan gives an upper bound of one plus the two and three switches. Here the joint construction needs all six.

**How accurate must the instrument be?** Return to the two moves. Let `y` be the only reading of h before rounding, in μm per increment. Allow every `30 ≤ h ≤ 32` and every error `|y − h| ≤ e`, with `e ≥ 0`. At each change of command pair above, the next pair works from `L` and the previous one up to `R`. Where can we put the switch?

At a switch `t` in the reading, the old pair may have to work up to `t + e` and the new one from `t − e`. Choose `L + e ≤ t ≤ R − e`. Either pair works at the switch. The five overlaps are disjoint, in order, with widths `62/429, 25/88, 29/208, 15/112, 65/248`. Their midpoints therefore suffice for `e ≤ 15/224` with the same six codes.

**Could more codes help?** At each overlap one count drops by one. For that target, just below L we need at least the old count and just above R at most the new one. For the longer move, 63 increments work from `1980/63` and 64 up to `2020/64`. If `e > 15/224`, even the unrounded reading midway between these limits fits steps on both sides of the entire overlap. No count works for both.

**Check an actual display.** Suppose it reports only the nearest multiple of `δ > 0` without saturation. A switch now needs a boundary `(k + ½)δ` between displayed readings. For each overlap try the first boundary at or above `L + e`. Does it fall at or below `R − e`? Five checks suffice. If an interval has no boundary, one display value can come from a step just below L or one just above R. The required counts conflict.

The bound `e + δ/2 ≤ 15/224` suffices for any grid alignment. Even outside it, a particular grid can work. For example, take `δ = 1/7` and `e = 1/224`. The five switches can be `427/14, 429/14, 435/14, 441/14, 443/14`. Shift the grid by half a division. Now one boundary at `220/7` falls exactly at L for the change from 64 to 63 and the next at `221/7` exceeds R. Neither allows for the error.

Use the calculation to specify the instrument before qualification (B.5.1:3). With saturation or restricted errors, test both targets on the actual steps consistent with each display value (§4.3).

**Who can set up the next instrument?** The engineer buys the display and asks the calibration service to teach the technician on the next shift to locate the switches after a change of wheel. Suppose a service message gives the exact switch points the technician worked out and saved last time. It restores access to the technician’s decision. Before sending the new points, let the technician try with the changed step range and the usual records. Look for how they determine which counts can still work on either side of a switch (§4.8).

#### B.5.MPC:5.2 - Use two-colouring to answer a gear question

A designer asks whether every gear in a connected arrangement can rotate while all specified meshes remain engaged. The supplied idealized account has parallel, fixed axes, external gear contacts and positive pitch radii. View every rotation from the same side. At each external mesh, the two gears have opposite signs of angular velocity. Contact geometry and tooth compatibility are additional physical conditions; this first question concerns the consistency of rotation directions.

Construct a finite undirected graph. A vertex represents one gear and an edge represents one of the stipulated external meshes. Assign colour 0 to one rotation direction and colour 1 to the other. An edge requires different colours at its endpoints. This expression makes the physical question a mathematical one: can the vertices be assigned two colours while satisfying every edge? The edge lets us follow a succession of contacts even when their order is hard to see in the assembly (§4.3).

The graph records contact, not geometric closeness on the page. A drawing with crossing lines does not add a mesh between the gears at that crossing. If some contacts are unknown, an odd cycle of established external meshes already rules out nonzero rotation of the gears in that cycle under the stated conditions. Additional meshes cannot remove that obstruction. A colouring of the known edges establishes compatible directions for those edges. To extend it to the entire arrangement, establish that all remaining meshes permit compatible directions, for example from a rule about how the two groups may mesh.

Obtain either a colouring or a witness of failure by the following procedure.

1. Choose an uncoloured vertex as a root. Give it colour 0, depth 0 and no parent; place it on a waiting list.
2. Remove the first vertex from the list and inspect its neighbours. Give each uncoloured neighbour the opposite colour, record the removed vertex as its parent, give the neighbour depth one greater and append it to the list.
3. For a coloured neighbour, compare colours. If they agree, use that edge and the two parent paths to construct the odd-cycle witness explained below, and return it.
4. Continue until the list is empty. Start another root if an uncoloured vertex remains. If every edge joins different colours, return the colouring.

Each vertex enters the queue once at most. Parent paths reach a root because depth decreases. The procedure terminates on a finite graph. With adjacency lists and constant-cost vertex records and queue operations, the work is at most linear in vertices plus edges, including recovery of a witness. A contradiction may stop it early. That count starts with a contact list. It does not pay for discovering the meshes. For a claim about the mechanism, check each edge of the returned cycle against the stated contact rule and the evidence of engagement. Ask the designer about a missing contact fact if needed.

Work a square contact cycle with gears A, B, C and D and contacts AB, BC, CD and DA. Starting at A gives A colour 0; B and D colour 1; and C colour 0. Every contact joins opposite colours. The groups {A,C} and {B,D} therefore give compatible direction choices. Reversing both groups gives the other choice.

Four equal pitch circles can be placed with centres at the corners of a square of side twice the pitch radius to obtain those contact incidences; tooth engagement and motion under load require the corresponding mechanical design.

Now work three gears with contacts AB, BC and CA. Starting at A gives B and C colour 1. Edge BC then joins equal colours. Its endpoints' parent paths B–A and C–A, together with BC, give the three-edge closed path B–A–C–B. Alternating directions around three external contacts asks B to have both directions at once.

The same reasoning constructs a failure witness in a larger graph. For a same-colour edge, follow its endpoints' parent paths until their nearest common vertex. Discard the shared path beyond that vertex. The retained paths have even total length because the endpoints have the same depth parity. The extra edge closes a simple odd cycle. Alternating two colours cannot satisfy every edge of an odd cycle. Conversely, if the procedure finishes without such an edge, its returned colours satisfy every listed constraint.

The physical interpretation can be made quantitative without hiding the direction question. Let rᵢ be a gear's pitch radius and ωᵢ its signed angular velocity. Ideal external meshing with fixed axes gives:

~~~text
rᵢωᵢ + rⱼωⱼ = 0 at each mesh
qᵢ = rᵢωᵢ, so qⱼ = −qᵢ
~~~

For a two-colouring, choose any nonzero value q for one colour and −q for the other, then set ωᵢ = qᵢ/rᵢ. This satisfies those kinematic equations.

For an odd cycle, following the equations around the cycle gives q = −q and hence q = 0. In a connected graph all gears then have zero angular velocity. Thus the odd cycle excludes the requested nonzero coupled rotation under the stipulated contact model; a stationary arrangement remains compatible with the equations.

Return the cycle as the set of physical contacts responsible for the obstruction. Removing one contact from the triangle leaves a chain and permits alternating directions. Deleting only its graph edge leaves the physical obstruction in place. An internal gear contact or a moving carrier changes the contact rule and requires a revised physical account before the colouring test is reused. Who chose the rule for these contacts? Who ran the colouring procedure? Which meshes did the designer reconsider on seeing the cycle? The designer might retain the gears and change the carrier. Check the scope of the calculation again (§§4.4, 4.8).

A compatible direction assignment answers this bounded question. It does not establish adequate torque, tooth phasing, freedom from interference or motion under the intended load. For those questions, retain the graph result and obtain the missing mechanical contribution. The common Method supplies the contact interpretation, the connection to the computational witness and the return to the design. The gear account and graph argument supply the substantive rules that make that return possible.

#### B.5.MPC:5.3 - Maintain an admission bound through material tokens

A demonstration room should contain at most three visitors. Initially the room is empty and three material cards are available. An attendant gives a free card to one visitor before entry. That visitor keeps it while inside and returns it after leaving. A new visitor waits for a card when none is free.

For this case, every entrance and exit follows the procedure, each card is assigned to one visitor at a time, and cards are neither lost nor duplicated. Taking a card removes it from the free stock. A photograph or printed copy of the card is not accepted for entry. Who set the admission rule? To find out how the limit held on a particular visit, trace what each attendant and visitor did with the cards (§4.8).

First consider a moment when every assigned card is held by a visitor inside and every other card is free. The one-card-per-visitor rule gives:

~~~text
occupancy = 3 − number of free cards
~~~

During admission and return, cards can also be held by visitors outside. A visitor may hold a card while waiting to enter; a departed visitor may be walking to its return point. To preserve the physical meaning during those intervals, give each card exactly one of four states (§4.3):

| State | Physical interpretation |
| --- | --- |
| Free | The card is available for a new admission. |
| Reserved | The card is held by a visitor who has not yet entered. |
| Inside | The card is held by its visitor inside the room. |
| Awaiting return | Its visitor has left, but the card is not yet free. |

Let F, R, I and E count cards in those four states. Every card occupies one state, so F + R + I + E = 3. Under the visitor-to-card rule, occupancy = I. Therefore:

~~~text
occupancy = I = 3 − F − R − E
occupancy ≤ 3 − F ≤ 3
~~~

The transition procedure has four ordinary operations: issue one free card to a waiting visitor; admit that card's visitor; let the visitor leave with the card; and return the departed visitor's card to the free stock. Their state changes are Free → Reserved → Inside → Awaiting return → Free. A cancelled admission can return a Reserved card to Free while its visitor remains outside.

Each operation moves one existing card between states. Issuing a card requires a free card; entering requires its exclusive reservation; returning it requires that its visitor is outside. Those conditions preserve the total stock and the association between visitors inside and Inside cards. The argument establishes the capacity bound for every sequence of those permitted operations, including overlapping visits.

Work two entries followed by one exit:

| Operation just completed | F | R | I | E | Occupancy |
| --- | ---: | ---: | ---: | ---: | ---: |
| Initial arrangement | 3 | 0 | 0 | 0 | 0 |
| Issue card A | 2 | 1 | 0 | 0 | 0 |
| Visitor A enters | 2 | 0 | 1 | 0 | 1 |
| Issue card B | 1 | 1 | 1 | 0 | 1 |
| Visitor B enters | 1 | 0 | 2 | 0 | 2 |
| Visitor A leaves | 1 | 0 | 1 | 1 | 1 |
| Return card A | 2 | 0 | 1 | 0 | 1 |

Subtracting the free count from three bounds occupancy from above during handover and return. It gives the exact occupancy when R = E = 0. That distinction changes what an observer may infer from the same stock. The admission rule can preserve the bound without an exact instantaneous occupancy readout.

Connect the abstract transition rule to the physical means. Exclusive possession realizes consumption of a free token. Carrying it through entry preserves the visitor association. Once the visitor enters, returning the card only after exit prevents its use for a fourth visitor while the first three remain inside. If a visitor passes their card to someone outside while staying inside, the allowed-transition premise fails: the reused card no longer represents one occupied or reserved place. The attendant needs to know that a free card is available and be able to give it to just one visitor. The person counting free cards need not have authority to admit anyone.

For two entrances keep the total stock of accepted cards at three. A copied stock of three additional accepted cards permits six simultaneous admissions, even if both attendants follow their local rule correctly. A shared pool of the original three cards preserves the common bound.

Partitioning those cards, for example two at one entrance and one at the other, also preserves it. The partition can make a visitor wait at one entrance while a card is free at the other; redistribution then needs a transfer of an existing free card.

The stock and transfer rules let attendants execute a finite-state admission procedure with material cards. Changing the stock or the return rule can break the occupancy guarantee even when the counting arithmetic stays correct. To recover occupancy at a particular instant yesterday we need evidence about that instant. A reliable record of I would do. So would simultaneous records of F, R and E, or a complete history of the transfers from a known starting state. We need no visitor names for the count. The bound alone cannot give it. Return to §4.2 to decide what the observation must establish.

