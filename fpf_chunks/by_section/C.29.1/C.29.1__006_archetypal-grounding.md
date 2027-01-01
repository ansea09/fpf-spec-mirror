---
chunk_kind: "child"
pattern_id: "C.29.1"
pattern_title: "Mathematical Result Transfer"
section_id: "C.29.1:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.1/C.29.1__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.29.1 — Mathematical Result Transfer"
  - "C.29.1:5 — Archetypal Grounding"
line_start: 80883
line_end: 81111
dependencies:
  - "A.3.3"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.MPC"
  - "C.29"
keywords:
---

### C.29.1:5 - Archetypal Grounding

Which distinction changes the answer? In §§5.1–5.4 follow an operation from one representation to another and back. In §§5.5–5.11 try changing who can report what, which question will be asked or what the next user can still recover. Each conclusion depends on the stated conditions of the work.

#### C.29.1:5.1 - Transfer a reservation update to available stock

**Situation and question.** A reservation account stores the quantity on hand n and the quantity reserved r. Both are integers, with 0 ≤ r ≤ n. We may reserve one item if n − r ≥ 1. The only changes during the period we consider are reservations of one item at a time. Can we use a smaller display to tell whether we can make the next reservation and to calculate its effect?

The source reservation update is:

~~~
U(n,r) = (n,r+1), defined when n−r ≥ 1.
~~~

Start with the proposed display H(n,r) = n, labelled “available.” The allowed states (1,0) and (1,1) have the same display, one. In (1,0), another reservation is allowed; in (1,1), it is not. Thus availability is not a function of H alone. Moreover, a permitted reservation leaves H unchanged, whereas the amount still reservable decreases.

The total still tells us how many items are on hand. To answer **only whether one more reservation is allowed now**, we could keep one extra mark. While we still know n and r, mark yes if r < n and no otherwise.

**Can we use the mark again after a reservation?** Suppose we have to update the display ourselves. After the initial display, we receive only a notice for each reservation, with no new stock figures. With two items on hand and either zero or one reserved, the display reads “2, yes” in both cases. After one reservation we can reserve another item in the first case only. We need a distinction that the mark lost.

**How many distinctions will we need?** Take any two accounts with different numbers of items available. Suppose enough notices can arrive to exhaust the smaller supply. Reserve one item at a time in both until then. Both accounts permit this sequence. Only the account with the larger supply permits another reservation. If the smaller supply is zero, the answers differ at the outset. So the display has to distinguish every possible amount still available.

For at most `k` further notices and **only** the yes or no now and after each, group all available amounts `a > k` together. Each stays positive throughout. Keep `min(a,k+1)` initially and subtract one per notice. Any two distinct initial marks can be distinguished by exhausting the smaller supply. A demand for the exact amount calls for the full count.

**Can we now drop the on-hand total?** For the reservation task, try showing only the available stock F(n,r) = a = n − r. The update on this display is V(a) = a − 1 for integer a ≥ 1. Compare updating the account and then reading the display with updating the display directly.

~~~
F(U(n,r)) = F(n,r+1) = n−(r+1)
          = (n−r)−1 = V(F(n,r)).
~~~

The operation conditions also agree: U is defined exactly when F(n,r) ≥ 1, which is the condition for V. After an allowed update, 0 ≤ r + 1 ≤ n and a − 1 ≥ 0, so the result remains inside each account's domain.

For n = 5 and r = 2, the source becomes (5,3), and the display moves from 3 to 2. After k reservations, the same reasoning gives available stock a − k, for integer 0 ≤ k ≤ a. Each intermediate reservation is allowed; the next reservation at k = a is not.

**Returned result.** Available stock is sufficient to decide and update this reservation operation. It does not determine n and r separately: (5,2) and (7,4) both give a = 3. If the next question asks how many items are reserved, retain that distinction. If the next operation is shipment or cancellation, recover its definition and compare it separately. Before relying on an actual display, check the display rule. If possible, trace a reservation made while the stock on hand stayed fixed. Check which total the display reads and when it updates. Establish separately how the count of physical items was checked. Return to [§4.3](https://fpf.tools/C.29.1:4.3) for the new update and [§4.4](https://fpf.tools/C.29.1:4.4) for the distinctions to keep.

#### C.29.1:5.2 - Separate route cost, minimum cost and a relaxation bound

**Situation and assumptions.** Two routes p and q go from A to B, with costs 1 and 4. A route r goes from B to C, with cost 2. These are the only elementary routes considered, costs add when routes are composed, and initially either p or q may be followed by r. The question is the least cost from A to C.

First examine a coarser, different question: whether A can reach B. Both p and q answer yes. A summary that records only their endpoints can answer this reachability question. It cannot define “the cost of the route” by choosing a representative: choosing p gives 1 and choosing q gives 4.

To answer the least-cost question, construct a different operation. Take the minimum over alternatives, and add the cost of a permitted continuation. In the stated case:

~~~
cost(p followed by r) = 1 + 2 = 3
cost(q followed by r) = 4 + 2 = 6

min(1+2,4+2) = min(1,4)+2 = 3.
~~~

The equality holds because the same continuation is available after both alternatives and adds the same amount. For arbitrary finite costs a and b and common continuation cost c, adding c preserves their order, so min(a+c,b+c) = min(a,b)+c. This explains why the lower-cost prefix can be retained for this continuation. The source witness p followed by r has cost 3.

**Change the compatibility premise.** Now r is allowed only after q; taking p consumes a permission needed for r. The two arrivals at B have the same location but different permitted continuations. The allowed complete route is q followed by r, with cost 6.

The arithmetic min(1,4)+2 = 3 still holds. Its use as the attainable minimum fails because its selected prefix p cannot be followed by r. Recording just the location at B hid the loss of permission after p.

Repair the state at B by retaining whether the continuation permission remains. Let p arrive at (B,0) and q at (B,1). Only (B,1) has the r transition to C. Minimizing over the allowed complete routes in this expanded account yields 4 + 2 = 6. Returning q followed by r supplies an allowed source witness.

There is also a useful result from the coarser account. With the permission restriction removed, every allowed source route remains available at the same cost. The relaxed minimum of 3 rules out a source route within a budget of 2. For a budget of 4, the lower bound alone is inconclusive. The permission rule and the stated complete list of routes show that the only permitted complete route costs 6. At a budget of 6, q followed by r is feasible in the model. To offer it for an actual trip, check who can take each leg and whether the handoff at B preserves access to r. A courier authorized only as far as B can hand over to another authorized for r if both can do their part in time and the complete route stays within budget.

**Returned result.** Endpoint reachability, the cost of a selected route and the minimum over compatible routes are different questions. For the minimum cost alone, retain history that can affect compatibility or cost. If you owe a route, all ties or an explanation, also keep what you need to recover them. When a coarser account is cheaper to use, its lower bound may still answer the receiving question without constructing the optimal source route.

What if we could first check whether taking p consumes the permission? In the two networks the minima are 3 and 6. That one check decides which route to take for least cost. To [choose a check](https://fpf.tools/C.29.1:4.4) among several independent permissions, keep the permission state from [§4.3](https://fpf.tools/C.29.1:4.3) and find a shortest path on each assumed network with fixed nonnegative lengths (C.2.1 §4.0.11).

#### C.29.1:5.3 - Change temperature coordinates, then choose what can be forgotten

**Situation and physical meaning.** Consider two bodies with equal, constant heat capacity C > 0, each represented by one uniform temperature, T₁ or T₂. The bodies exchange heat only with each other. For one chosen sampling interval, stipulate a heat transfer from body 1 to body 2 of Q = αC(T₁ − T₂), with fixed 0 ≤ α ≤ 1/2. Negative Q means transfer in the opposite direction. Temperature differences use kelvins; temperature values below are expressed in degrees Celsius.

This is a supplied discrete model. Equal heat capacities and the opposite heat changes give:

~~~
T₁' = T₁ − Q/C = (1−α)T₁ + αT₂
T₂' = T₂ + Q/C = αT₁ + (1−α)T₂.
~~~

The range of α makes each new temperature a convex combination of the old temperatures, without reversing which body is warmer. The model does not prescribe the continuous temperature history inside an interval.

The working question is whether the warmer body's modeled temperature is at most 60 °C after two intervals. Direct iteration is possible. A coordinate change can also expose which information the answer needs.

Add the two updates to cancel the heat exchange. Subtract them to isolate the temperature difference. Halve both combinations so their sum and difference recover the original temperatures.

~~~
m = (T₁+T₂)/2
d = (T₁−T₂)/2

T₁ = m+d
T₂ = m−d.
~~~

The inverse recovers both temperatures. Thus (m,d) loses no distinction between admitted temperature pairs. Substitute the source updates and compare:

~~~
m' = (T₁'+T₂')/2 = (T₁+T₂)/2 = m
d' = (T₁'−T₂')/2 = (1−2α)(T₁−T₂)/2 = (1−2α)d.
~~~

The receiving operation preserves the mean and scales the contrast. It is a simpler expression of the same discrete update. Equal heat capacities explain the physical significance of the preserved mean: the two heat changes cancel. The warmer temperature is M = max(T₁,T₂) = m + |d|.

**Relabelling and evolution.** Let S(T₁,T₂) = (T₂,T₁) swap the bodies, and let U denote the update above. Equal heat capacities and the shared α give S(U(T₁,T₂)) = U(S(T₁,T₂)): both sides equal (αT₁+(1−α)T₂, (1−α)T₁+αT₂). The same update therefore applies after the swap. The warmer temperature M is invariant under S. It changes under U: for α = 1/4, (20,80) becomes (35,65), so M falls from 80 °C to 65 °C. Preservation of the mean during that update follows from the separately derived identity m′ = m.

Now consider discarding d and retaining only m. The identity update m' = m is still exact, but the current maximum is no longer determined. The states (0,100) and (50,50) both have m = 50. For α = 1/4, the first becomes (25,75), then (37.5,62.5); the second stays at (50,50). They give opposite answers to the 60 °C threshold question after two intervals. For α = 1/2, in contrast, one update sets both temperatures to m.

For α = 1/4, the contrast halves each interval. Starting from (20,80) gives this trajectory:

| Sampling instant | T₁ in °C | T₂ in °C | m in °C | d in K | M in °C |
|---|---:|---:|---:|---:|---:|
| Initial | 20 | 80 | 50 | −30 | 80 |
| After one interval | 35 | 65 | 50 | −15 | 65 |
| After two intervals | 42.5 | 57.5 | 50 | −7.5 | 57.5 |

**A bound on the contrast suffices after two intervals.** Suppose the individual temperatures are unknown, but m = 50 °C and |d₀| ≤ 30 K are known. Repeatedly applying the receiving update yields dₖ = 2⁻ᵏd₀. Therefore:

~~~
50 °C ≤ Mₖ ≤ 50 °C + 2⁻ᵏ × 30 K.
~~~

Temperature differences are added to a temperature on the same scale. At k = 1, an initial pair of (20,80) gives a maximum of 65 °C and refutes a 60 °C guarantee covering all compatible pairs. An initial pair of (50,50) stays at 50 °C, so for one unknown pair the retained information leaves the answer open. At k = 2 the upper bound is 57.5 °C. Every compatible pair now meets the 60 °C limit at that sampling instant.

If an exact maximum is wanted, retaining (m,|d|) is sufficient under this symmetric update. The sign of d is needed only for questions distinguishing which body is warmer. Retain the distinction needed by the question, rather than restoring both coordinates automatically.

**Returned result and return condition.** The bound answers the stated question at the second sampling instant under the supplied model. It does not assert that the bodies were always below 60 °C: the initial pair (20,80) was not. Unequal heat capacities, external heat exchange or a changed transfer rule require a new update and a new comparison. Establishing that this discrete model predicts a pair of bodies requires physical and measurement work; B.5.MPC connects that work to the mathematical result. For a new transformation repeat the comparison in [§4.3](https://fpf.tools/C.29.1:4.3). For a new limit apply [§4.5](https://fpf.tools/C.29.1:4.5).

#### C.29.1:5.4 - Return a rational result from a real-number construction

A calculation accepts positive rational settings x and needs `|x² − 2| ≤ 0.01`. If a rational candidate is already supplied, substituting it can settle this question. The following construction uses an available positive real root of `x² = 2` to obtain a rational candidate.

The inclusion of the rationals in the reals retains their equality, order, addition and multiplication. The larger domain also contains limits of rational sequences that have no rational limit. This supplies new mathematical objects without merging distinct rational inputs. The needed return is still a rational setting satisfying the original inequality.

The root lies between 1 and 2. Over that interval a step of 0.001 changes the square by at most 0.004, since the change is the step times the sum of the endpoints of the step. So a neighbouring grid point meets the tolerance on the square. On this grid look for the last point whose square is below 2. Squaring preserves order here, so compare the square of the middle point with 2 and keep the half containing the change (compare C.29.2 §5.2). Check that point and the next:

~~~text
1.414² = 1.999396 < 2
1.415² = 2.002225 > 2
~~~

Squaring is increasing on the positive reals, so the root lies between those endpoints. Choose the rational setting `x = 1.414` and check the requested result: `|x² − 2| = 0.000604 ≤ 0.01`. The returned setting and its error calculation answer the original question. C.29.2 develops a procedure when obtaining such bounds requires one.

Now ask for a rational setting with `x² = 2` exactly. Suppose `x = p/q` is in lowest terms, with integers p and nonzero q. Then `p² = 2q²`, so p is even. Substituting `p = 2r` shows that q is also even, contradicting lowest terms. The real root therefore has no rational counterpart. Report that obstruction. For a revised task, check whether the calculation can use a rational approximation within tolerance or accept a setting from a larger domain containing the root.

The extension supports a useful approximation and an existence argument in the larger domain. Which result can be returned depends on the requested property and the allowed source settings. Check the range of the correspondence in [§4.2](https://fpf.tools/C.29.1:4.2) before carrying an existence claim back.

#### C.29.1:5.5 - How many sources must we keep available?

Of eight sources at most two may be unreliable. A colleague knows only which sources are unreliable. One bit can select one of two disjoint batches. As [§4.4.3](https://fpf.tools/C.29.1:4.4.3) shows, we can count on at most one unreliable reply in the selected batch, and we have to allow for one. From the list A, B, C the possible sets of suitable methods are {A, B}, {B, C} and {A, C}. Prepare two batches of the indicated size and ask the one the sender identifies as having at most one unreliable source.

| What reliable sources can say | Requests needed | How to choose |
| --- | ---: | --- |
| Each can name either suitable method | 4 | All three pairs together form the minimal conflict (`r = 3`). Take a repeated recommendation. With four replies from three methods there is a repeat and at least one occurrence is reliable. |
| They agree on either suitable method | 3 | As a common reply, A leaves {A, B} and {A, C} possible, so only A is assured. Likewise for B and C. Thus `h = 2`. Take the majority. |
| They must name A for {A, B}, B for {B, C}, C for {A, C} | 2 | Each possible common reply now identifies a pair. Thus `h = 3`. For different replies take the method shared by both pairs. One of the two replies must be reliable. For a match use the named method. |

**Could we work with fewer sources?** We have two possible messages and at most two unreliable sources. So `b = f = 2` in [§4.4.3](https://fpf.tools/C.29.1:4.4.3). Reserve one source. If that source is reliable, the colleague points to it and we ask it alone. Otherwise the colleague tells us to ask the others. At most one of them can be unreliable. The three agreements need five, four and three available sources respectively, while we ask at most four, three and two. With one fewer source in each case, even asking everyone can leave no assured choice, by the argument in §4.4.3.

If we change what the colleague knows or when the bit arrives, which choices can it still guide? Compare [C.39 §5.9](https://fpf.tools/C.39:5.9).

#### C.29.1:5.6 - Decide what to recover after a change of test

**Can we drop rejected revisions before looking for the latest?** Each of three revisions supersedes all earlier ones. Only the first and third pass. Comparing all three first and filtering first both give us the third. Consider the earlier choice, when only the first two existed. Then filtering first would have kept the first. Comparing first would have left none after filtering. In [§4.3.1](https://fpf.tools/C.29.1:4.3.1), the passing first revision then had a dominator but no passing dominator. If the commission was to find the latest passing revision at that time, the first qualified. If the latest available revision itself had to pass, neither qualified.

**What must we send now?** Suppose a decision today has two possible answers. Among records giving the first answer, there are three different lists of answers to the agreed future questions. Among those giving the second, just one occurs. The author keeps the original record and can send one bit now and one later. The recipient remembers the first bit and has no further clues. There are four possible pairs of bits. Can they cover the four possibilities? The present decision uses both values of the first bit. After the first answer only the later bit remains free, too little to distinguish three possibilities. With three first marks we can use two for that group and one for the other. One later bit then suffices. Compare the count in [§4.4](https://fpf.tools/C.29.1:4.4).

**What would it take to find the mark?** Test a reading against *m* distinct upper limits. All *m* + 1 ranges occur. Ask at a limit halving the remaining ranges, rounding up if needed. At worst this takes `⌈log₂(m + 1)⌉` tests. Now take *m* tests where each can pass alone, no two can pass together and all can fail. We still have *m* + 1 answer rows. On the all-fail row, any unasked test could be the only pass. Allow all *m* tests. To choose the tests under different restrictions, use the split in [§4.4](https://fpf.tools/C.29.1:4.4).

#### C.29.1:5.7 - Can a tester replace a note twice within the same limit?

A tester learns the product version, then the test mode, then the reading. At each of the two breaks the tester can keep just one mark, chosen from a limited set. At the second break it replaces the first. The rule is known throughout. The tester must return the specified code after the reading. A dash means the combination cannot occur.

| Version | Mode | Code for reading 0 | Code for reading 1 |
|---|---|---|---|
| A | 0 | 0 | — |
| A | 1 | — | — |
| B | 0 | — | 1 |
| B | 1 | — | 1 |
| C | 0 | 1 | — |
| C | 1 | 0 | 0 |

Allow only two possible marks at the first break. Keep C separate and group A with B. With enough room at the second break, use a mark for the combination of first mark and mode. Together with the reading they give the answer. Now impose the two-mark limit only at the second break. Keeping the version until then lets you record the final code as soon as you learn the mode. The codes in each row agree wherever a reading is possible.

Impose both limits. Mode 0 and reading 0 force A apart from C. Mode 1 and reading 1 force B apart from C. So the first mark must group A with B. After mode 0 that group needs the instruction “copy the reading”. C in mode 0 needs “return 1” when the reading is 0. C in mode 1 needs “return 0” for either reading. No two of those instructions can share a mark. The first two disagree at 0, the first and third at 1, the last two at 0. Three marks suffice at the second break since the A or B group in mode 1 can use “return 1”. The tester can therefore choose where to provide a third mark while designing the procedure. Once the tester has erased the version, enlarging the first note comes too late.

The [comparison of allocations in §4.4](https://fpf.tools/C.29.1:4.4) leaves just (2, 3) and (3, 2). One mark at the first break fails on A and C after mode 0 and reading 0. One at the second fails on the same two possibilities. If the apparatus rules out some combinations, reconstruct the possible continuations before deciding where to enlarge the memory.

#### C.29.1:5.8 - Can a test service reuse old counts for a new decision?

A test service keeps the overall count of passes and separate counts for night tests and weekend tests. There is one afternoon test and one night test on a weekday, and one of each on the weekend. These three totals let the developer check any minimum pass count for all tests, for night tests or for weekend tests. A partition for those questions would need four groups. Can the next developer apply a rule requiring at least two passes among tests run at night or on a weekend, counting each test once?

| Which tests passed? | All passes | Night passes | Weekend passes | Passes at night or on a weekend |
| --- | ---: | ---: | ---: | ---: |
| Weekday afternoon and weekend night | 2 | 1 | 1 | 1 |
| Weekday night and weekend afternoon | 2 | 1 | 1 | 2 |

The last column shows the answer sought. The service reports only the three counts in the middle. For the three tests in the target group we can always tell whether at least one passed. Check whether the night count or the weekend count is positive. We can also tell whether all three passed. Both the night and weekend counts must then be two, and that suffices. A threshold of two is the one we can miss. If we count passes on weekend nights as well, we can add the night and weekend counts and subtract that overlap once.

**Would one individual result suffice?** Subtract night and weekend counts separately from the total to get afternoon and weekday counts. Draw the [row and column links of §4.4.1.1](https://fpf.tools/C.29.1:4.4.1.1). One test occupies each crossing. With one pass in each row and column, the passes can lie on either diagonal. The four links form a cycle. Marking tests run at night or on a weekend gives sums 1 and 2 on its diagonals. With `k = 3` and `b = 1`, only a threshold of two is at risk. Reading any one test breaks the cycle and settles all four.

**What does it cost to change the selection?** A method succeeded on 85 of 100 tests. A buyer now counts 90 of those tests. Between 75 and 85 succeeded. The only rival scored 75 on those 90. If more successes are better and either winner will do, choose the first method. To name **all** winners, find out whether it reached 76. With equal prices allow ten reads. Check the ten excluded tests. One failure there settles a strict win. Ten successes mean a tie.

**What changes if we lose the list?** If 90 of the same 100 units passed each of two tests, the overlap is between 80 and 90. Deciding whether at least 85 passed both can take 99 reads, each returning both answers for one unit. If you kept the identities of the ten failures on one test, ten lookups on the other suffice (C.2.2 §4.3). Subtract the successes among those ten from 90. Which of the [two cost calculations in §4.4.1](https://fpf.tools/C.29.1:4.4.1) fits depends on what the service retained and what each read returns.

#### C.29.1:5.9 - Recover a contribution or an overlap from the work allowed

**Which site earned the credit?** Three units came from two sites. All units in a lot pass or fail together. Only one unit passed. Site X supplied two units and Y one. If X supplied a single lot, Y passed. If X supplied two singletons, either site could account for the pass. Both packings give the same numbers supplied by each site. Those numbers cannot tell us where the lot boundary fell. The old result for Y settles which site to credit under either packing. If it is unavailable, ask X about the packing. A single lot would settle the question. Two separate tests leave us needing evidence of an outcome. The [possible subtotals in §4.4.1.2](https://fpf.tools/C.29.1:4.4.1.2) for X are 0 and 2 in one packing, 0, 1 and 2 in the other.

**Which request would reveal a shared member?** An editor has four worked examples. Two show A and two show B. The editor needs a different example in each place. Can a request for three places expose an overlap? Two B and one A fit with A, A, B, B and fail with AB, AB and two showing neither. A yes still leaves open how many A are free. Ask for two B and two A. A refusal after that yes means exactly one A is outside B. The editor can recover the overlap without seeing the examples.

Now allow only lists mentioning each feature at most once. Two examples showing A and B respectively fill exactly the same permitted lists as two examples each showing both. Asking for A twice would separate them. The recovery in [§4.4.1.3](https://fpf.tools/C.29.1:4.4.1.3) relied on the right to repeat a request within the list.

Suppose instead that the editor must nominate one example of A before learning which access rule will apply. Under each rule just one example of A is available. Each list of counts can stay the same if we change **which** example that is. A fixed nomination works only if the same example is available under every rule.

#### C.29.1:5.10 - Keep enough evidence after a withdrawal

**How far do we have to count?** A reviewer may ask for one or two successes after at most one individual withdrawal. The notice identifies the group and whether we lost a success. Record zero, one, two or “three or more” for each group. After the withdrawal subtract the loss and cap the remaining counts at two everywhere. Compare two with three successes before the notice. Losing one success from either leaves only the latter group able to supply two.

**What if one supplier can withdraw all its records?** The reviewer now needs to see two surviving records, each originally supplied by just one supplier. The notice identifies the withdrawn supplier, if any, and we can retrieve the others in time. Take one from each of three suppliers if available. Two records cannot guarantee two survivors. With only two suppliers we need two from each, since either may have to supply both. Check what can be lost together before applying the [cap in §4.4.2](https://fpf.tools/C.29.1:4.4.2).

**Must we learn both grades?** A gate may allow a trial with restrictions or block it (A.21 §4.6). Suppose exactly one of two checks blocks it and the other permits it with restrictions. We must give the worst remaining grade after either check is dropped. Reading either grade tells us both. We cannot apply the lower bound in [§4.4.2](https://fpf.tools/C.29.1:4.4.2) that needs all grades to be at their lowest together.

#### C.29.1:5.11 - Keep the grounds for a later limit on completion time

**Will one division of the time do?** Two successive operations must finish within 10 minutes. For one kind of job the operations take at most 7 and 2 minutes respectively. For another the bounds are 3 and 6. With no further delay, each kind permits a proof of completion within 9 minutes. Using just the two overall bounds gives 13. Could both teams make a single division of the ten minutes that their bounds justify? To cover the first reported bound we must allow the first team at least 7 minutes on the first kind of job. On the second kind we can allow it at most 4. For this proof we must keep the two kinds separate. The teams may already work fast enough without consulting a label.

**Suppose the limit may change.** Add a third kind of job with bounds (4, 4). It can share a group with (3, 6) for the ten-minute proof. Saving only that group's maxima gives (4, 6). Later bounds of 4 and 6 for every job give updated upper sums of 6, 9 and 8 minutes respectively. With the other group holding (7, 2) alone, the grouped calculation still gives 10. Keeping just enough for today's proof can prevent tomorrow's comparison against nine minutes.

**If the limit stays at eight minutes, what can we drop?** Take another service with bounds (5, 5), (6, 4) and (7, 3). Their intervals for the fixed limit in [§4.5.1](https://fpf.tools/C.29.1:4.5.1) are [3, 5], [4, 6] and [5, 7]. Keeping just the first and last preserves the union [3, 7]. It settles the same eight-minute question as all three after any pair of common caps. Yet with caps (6, 4) the middle row alone gives 10. The others give 9. If the next manager might ask whether nine minutes suffice, we need the distinction again.

Can a tighter first bound of 6 help us certify eight? The rightmost remaining endpoint is 7. Ask whether the second team can establish a common bound of `8 − min(6,7) = 2`. If they can establish only 3, the query interval (5, 6) meets [3, 7]. The last job could still take up to nine minutes by this calculation. Reconsider the evidence or the work before promising eight.

