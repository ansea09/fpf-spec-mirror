---
chunk_kind: "child"
pattern_id: "A.3.3.TR"
pattern_title: "Construct a Rule for State Change"
section_id: "A.3.3.TR:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.3.TR/A.3.3.TR__006_archetypal-grounding.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "A.3.3.TR — Construct a Rule for State Change"
  - "A.3.3.TR:5 — Archetypal Grounding"
line_start: 14359
line_end: 14444
dependencies:
  - "A.22.CGUS"
  - "A.3.3"
  - "A.3.3.CC"
  - "B.5.FM"
  - "B.5.MPC"
  - "B.5.MPC.R"
  - "C.11.DUA"
  - "C.29.1"
  - "C.29.2"
keywords:
---

### A.3.3.TR:5 - Archetypal Grounding

#### A.3.3.TR:5.1 - Two correct local increments can lose a global increment

Participants A and B each read an integer counter and later write the saved value plus one. Individual reads and writes are atomic. Each participant reads before it writes. Initially x = 0.

Use the state x, positions pA and pB in the two local procedures, and saved values rA and rB after their reads. Positions 0, 1 and 2 mean before read, after read and finished. Initially pA = pB = 0 and rA = rB = 0; each participant overwrites its saved value before using it.

The four action rules are:

| Action | Enabled when | Changed values | Other values |
| --- | --- | --- | --- |
| ReadA | pA = 0 | rA' = x; pA' = 1 | x, pB and rB retain their values |
| WriteA | pA = 1 | x' = rA + 1; pA' = 2 | rA, pB and rB retain their values |
| ReadB | pB = 0 | rB' = x; pB' = 1 | x, pA and rA retain their values |
| WriteB | pB = 1 | x' = rB + 1; pB' = 2 | rB, pA and rA retain their values |

The next step is any one enabled action. From pA = pB = 0 there are six complete histories respecting the local orders. ReadA, WriteA, ReadB, WriteB and its A/B reversal finish at x = 2. In the other four, both reads precede either write. Both saved values are zero, so the final value is one. In particular, after A writes 1, B can still write rB + 1 = 1 even though x + 1 would give 2.

**What does x = 1 tell us?** If x was sampled after both writes had finished and these are the only operations, both reads must have preceded the first write. Which read came first is still open. A sample taken after the first write can arrive after the second. Then x = 1 in the report is even consistent with a serialized run ending at 2 ([§4.3.2](https://fpf.tools/A.3.3.TR:4.3.2), [§4.4](https://fpf.tools/A.3.3.TR:4.4)).

The result identifies how interference defeats the intended total. Serializing the two read-and-write pairs or supplying an indivisible increment changes the transition rule and removes these lost-increment histories. If serialization introduces waiting, a claim of eventual completion still needs its scheduling conditions.

If the scheduler chooses uniformly among enabled actions at each step, a serialized history has probability ½ × ½ × 1 × 1 = ¼. Each history with both reads first has probability ½ × ½ × ½ × 1 = ⅛. The four together have probability ½. Drawing a whole history uniformly gives ⅔ instead. [A.3.3 §5.9](https://fpf.tools/A.3.3:5.9) shows why the second operation alone settles whether an update is lost.

If this counter reports occupancy of a one-place buffer, a final value of one cannot prove that only one item was accepted. Clipping the count at one conceals overflow too. [Check](https://fpf.tools/A.3.3.TR:4.4) what prevents both writers from taking the last space or model what happens if both do.

#### A.3.3.TR:5.2 - A fixed connection and two force equations determine acceleration

Two carts of positive masses m1 and m2 move on an ideal frictionless straight track. A massless rigid connector keeps their positions q1 and q2 at q2 - q1 = L with L > 0. Signed external forces along the track are F1 and F2. The connector exerts equal and opposite signed forces, written -lambda on cart 1 and +lambda on cart 2. What is the acceleration? What load must the connector carry? Could a taut cord do the job?

The positional constraint alone permits many common motions. Differentiating the constant-separation condition gives v2 = v1 and a2 = a1 = a for compatible motion. To predict that motion, draw the boundary around both carts and the connector. The connector forces cancel within it, so the net external force gives the centre-of-mass acceleration `a = (F1 + F2)/(m1 + m2)`. Rigidity makes this the acceleration of each cart.

For the load, draw a boundary around either cart. The respective force balances under the stated sign convention are

    m1*a = F1 - lambda
    m2*a = F2 + lambda

Substituting `a` into either balance gives `lambda = (m2*F1 - m1*F2)/(m1 + m2)`. The split between the external forces matters to this answer even at the same total force.

For m1 = 1 kg, m2 = 3 kg, F1 = 4 N and F2 = 0, we get a = 1 m/s² and lambda = 3 N. Substitution gives 4 − 3 = 1 N on cart 1 and 0 + 3 = 3 N on cart 2. If F1 = 0 and F2 = 4 N, the acceleration stays 1 m/s² while lambda becomes −1 N. Both balances still hold. Start at q1 = 0, q2 = L with both velocities zero. Under either constant loading, q1(t) = t²/2 and q2(t) = L + t²/2 in metres for time in seconds. Both velocities are t metres/second.

**Can the cord exert these forces?** A massless inextensible cord of length L can pull the left cart to the right, so −lambda must be nonnegative while taut. Under the second loading, tension of 1 N maintains the motion. Under the first, a rigid connector pushes the carts apart. A cord goes slack. Without the constraint the left cart accelerates at 4 m/s² and the right at zero, so their separation initially decreases. The calculation for constant separation found the force that would be needed and thereby identified when to give up that constraint ([§4.2](https://fpf.tools/A.3.3.TR:4.2)).

**What if the forces vary?** The net external force determines the acceleration of the centre of mass. For its final velocity, divide the net external impulse by the total mass and add the initial velocity of the centre of mass. A bound may suffice to settle a threshold. For its trajectory, also obtain the initial position and how the resultant varies in time. While separation stays fixed, both carts share the velocity of the centre of mass. Once the cord slackens, each cart needs its own balance. If the connector stretches or has appreciable mass, include its behavior in the rule. A smaller numerical time step cannot supply that missing law.

**Can I recover the load from the motion?** The two constant loadings on the rigid pair give identical trajectories and opposite signs for the connector force. Measuring F1 at the time of the acceleration reading gives lambda = F1 − m1·a. An earlier F1 reading can serve if we know it held until that instant. Otherwise follow its possible changes under [§4.3.2](https://fpf.tools/A.3.3.TR:4.3.2).

#### A.3.3.TR:5.3 - Preserving a value and making progress require different arguments

**A failed proof of preservation.** Take states {0,1,2}, start 0 and transitions 0→0, 1→2 and 2→2. The step 1→2 defeats direct preservation of x ≤ 1. Starting at 0, [the search in §4.4](https://fpf.tools/A.3.3.TR:4.4) finds only 0 again. This gives the stronger invariant x = 0, which implies x ≤ 1. The permitted loop keeps it true forever.

**A computation that must finish.** For nonnegative integers a and b with `a >= b > 0`, use integer division `a = k*b + r`, where k and r are integers and `0 <= r < b`. Take the transition `(a,b) -> (b,r)`. Every common divisor of a and b divides `r = a - k*b`; every common divisor of b and r divides `a = k*b + r`. The integer quotient makes both implications valid. The transition therefore preserves the common divisors and hence the greatest common divisor. At `b = 0`, stop and return a.

From (30,18), the successive states are (18,12), (12,6), (6,0). The terminal result is 6. The second component is a nonnegative integer and decreases at every nonterminal step, establishing termination.

Keep the same inputs and stopping condition. A rule that returns `(a,b)` unchanged whenever `b > 0` preserves every common divisor at every step. From any such input it runs forever. What establishes termination for the Euclidean rule is the decrease of `b` within the nonnegative integers.

This is a transition account for a mathematical construction. An implementation must supply integer operations with the assumed meanings; using a bounded machine representation introduces its own arithmetic conditions.

#### A.3.3.TR:5.4 - A switch changes the law within the prediction interval

Consider a temperature model with T in degrees Celsius and heater mode OFF or ON. While OFF, temperature falls at 1 degree/minute; while ON, it rises at 2 degrees/minute. OFF at T<=18 switches immediately to ON. ON at T>=20 switches immediately to OFF. A switch changes the mode and preserves T.

Start at T=19, OFF. The requested result is temperature and mode at 1.5 minutes. In OFF mode, flow is permitted while T>18. The trajectory T(t)=19-t reaches 18 at minute 1; the event then switches the mode to ON. The new law gives T(t)=18+2\*(t-1) until T reaches 20. At 1.5 minutes the result is **19 degrees, ON**.

At minute 2, the upper-threshold event switches to OFF; the next segment uses T(t)=20-(t-2). This continuation follows from retaining the mode and restarting the evolution after each event.

Keeping the initial OFF law through the whole first interval would give 17.5 degrees. Checking the switch only at the interval's end describes a controller that samples at those times, with different behavior from the supplied immediate-event model. A real controller's sampling or delay therefore belongs in its modeled timing.

**Could the temperature have exceeded 19.5 degrees?** Suppose only the initial and final temperatures are known, both 19, 1.5 minutes apart. The OFF start above gives a minimum of 18 and never exceeds 19 in that interval. From an ON start, T reaches 20 after half a minute, then falls to 19 in OFF mode. Both histories fit. At minute 1 the temperatures are 18 and 19.5 respectively. Suppose the two endpoint readings are exact and the extra measurement affects neither temperature nor switching. Its possible readings separate the histories for any absolute error bound below 0.75 degrees. If errors of either sign up to 0.75 are possible, 18.75 fits both ([§4.4](https://fpf.tools/A.3.3.TR:4.4)).

#### A.3.3.TR:5.5 - Example of a guarantee lost between readings

Return to the dispatch question in A.3.3.CC §5.5. In each round exactly one of three stations A, B and C is busy. In each of two fixed rounds the dispatcher asks one station whether it is busy. Each reply gives the status in that round. Either reply can be missing in any history of the stations, but at least one arrives. The dispatcher knows by the second request whether the first reply arrived. The dispatcher has to send the job to one station in the second round, just after the second reply or its timeout. The selected station must be free then. Station status can change only between rounds. No station can be reserved. The dispatcher has only these observations.

Suppose first that the same station stays busy. One reply suffices. Send the job to the reporting station if it is free and to either other station if it is busy.

**Can we repair the rule by changing the order?** Now allow any station to be busy in the second round regardless of which one was busy in the first. Suppose the first reply arrives and the second is missing. For any first reply and any choice of the second station, each of the three stations could now be busy. Each destination fails in one of those histories. Even choosing the second request in response to the first reply cannot give the guarantee. The limit comes from the missing second reading together with the allowed change.

**Could the earlier reply still suffice under another law of change?** Suppose the busy position advances one place in the cycle A, B, C, A between requests. Use the second reply if it arrives. If it is missing, take the station named in the first reply and move one place along the cycle. Its successor now has the status that the first station reported. This gives one current status, enough to choose a destination.

**How would you choose the first station under a different transition rule?** Try each first station. For each status it could report, find all stations that could be busy in the second round. If the list includes all three, the second reply could be missing and no destination would be safe. Reject that first station whatever you planned to ask next. Otherwise choose a station outside the list when the second reply is missing. When the first reply is missing, the second must arrive. A current reply always suffices. This test assumes that asking leaves the stations unchanged.

**Back to the transition rule.** To justify using the older reading, derive the condition required at the time of action from the earlier reading and the permitted changes. In this example the dispatcher can guarantee acceptance without identifying the busy station on every run. For an actual dispatch, trace which replies the dispatcher used and which command reached the station (A.3.3 §5.1).

