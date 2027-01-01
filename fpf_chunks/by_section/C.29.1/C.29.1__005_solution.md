---
chunk_kind: "child"
pattern_id: "C.29.1"
pattern_title: "Mathematical Result Transfer"
section_id: "C.29.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.1/C.29.1__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.29.1 — Mathematical Result Transfer"
  - "C.29.1:4 — Solution"
line_start: 80333
line_end: 80882
dependencies:
  - "A.3.3"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.MPC"
  - "C.29"
keywords:
---

### C.29.1:4 - Solution

**To recall the transfer.** Start from the next use. Match the inputs, operations and results. Try both orders of calculation and translation. Where cases now look alike, try one answer across the entire group. To refute exact recovery, find two that require different answers. Carry back the result you can justify. Keep enough to answer again after any changes you have undertaken to handle.

An existing map or proof can supply several steps. A counterexample can send the work back to the choice of representation. A sufficient bound can end the inquiry before an exact answer is constructed.

#### C.29.1:4.1 - Recover the result and the direction in which it will be used

What difference will the answer make? Do you need to [check permission once or keep updating it](https://fpf.tools/C.29.1:5.1), [evaluate one option or find a best one](https://fpf.tools/C.29.1:5.2), [check a limit at one time or guarantee it throughout a period](https://fpf.tools/C.29.1:5.3)? To offer a plan you may also have to produce one that achieves the reported result.

Recover the source result, allowed inputs, meaning of quantities, operations or relations, premises and conditions of use. Follow the step you will use in the existing derivation, or reconstruct it if needed. Find where each relevant premise lets you perform the operation or interpret its result. With only the final formula, recover the missing argument (B.5:4.2–4.3). For an unfamiliar entry, [trace how it was produced](https://fpf.tools/C.29:4.1.4). Choose the direction of transfer.

| Intended use | Correspondence to establish |
|---|---|
| Represent a source result in another account | Match each required input and step. Establish which result in the second account expresses the conclusion you need. |
| Calculate in another account and answer about a source input | The receiving calculation, applied to that input's representation, returns the sought source quantity or a justified bound on it. |
| Choose a receiving solution and carry it back as an action | The selected receiving solution has an allowed source counterpart, and the returned counterpart has the claimed properties. |
| Transfer a theorem to an entire receiving domain | Show that the premises hold, that the proof steps are valid there and that the argument covers the claimed domain. |

The last two uses require more than mapping source cases forward. A relaxation can give a bound even when its solution cannot be carried back (§4.5).

#### C.29.1:4.2 - Construct the correspondence from the required distinctions

**Devise a summary or test one you were given.** Start with an allowed case. Try varying an input on which a step in the calculation relies. Follow any changes it forces in the other inputs. For an exact answer, a change in the required value means the recipient must be able to tell those cases apart. For a choice of actions, check instead for an action that works in all the cases they cannot distinguish (§4.4). Try representing just the difference they need, then check it on all the permitted cases. To decide whether one more item can be reserved, begin with the comparison between stock and reservations (§5.1). For a proposed representation, take the allowed source cases `X` and work out which value in `Y` each would give. Call the rule `F` when it gives one value per case. Explain how the recipient would get those values.

Calculate F on source cases. Which ones merge? Try expressing the receiving operation with what remains. Does an omitted quantity cancel? Would a comparison or difference suffice? When changing the quantity changes the answer under the same summary, use §4.4.

* **Several inputs.** Map combinations that can occur together. Separate summaries can admit incompatible parts of a whole. A guarantee on that larger set covers the represented subset if the property carries back. For a feasible arrangement recover one compatible source combination with the required properties.
* **Several representations per case.** Use the relation explicitly. Selecting one per case needs its own justification. For a coordinate change, construct the inverse if the receiver needs the complete source state.
* **Where the map applies.** Derive the domain of each operation and check where the correspondence assigns a unique value. If several values remain possible, what selects one, or does the answer hold for all of them? A receiving value outside F(X) needs further grounds before you treat it as possible in the source ([§5.4](https://fpf.tools/C.29.1:5.4)).

Moving from a part to its whole changes the subject. To compare levels of model abstraction, fix the question and interpretation and compare the possibilities each model admits (B.5.MR). For example, to use a guarantee from a model admitting more cases, show how each case at issue corresponds to one it covers. For any such case, show how passing the test in the model establishes the promised result for the original use. To carry a proposed solution back, find a way to realise it by varying only what the original problem lets you choose (§4.5). For a guaranteed plan, find rules that work together throughout the required range using only what each performer can know at each choice (§4.4). Give the correspondence as a formula, table, diagram or familiar map.

#### C.29.1:4.3 - Compare performing and representing in both orders

For a source operation U and a proposed receiving operation V, carry out two constructions on the same allowed input:

1. Perform U in the source account, then represent its output.
2. Represent the source input, then perform V in the receiving account.

With input map F and output map G, the exact comparison is:

~~~
G(U(x)) = V(F(x)).
~~~

Compare the outcomes the question uses, whether numbers, states or paths. When the same representation serves before and after a state update, G is F. Inputs and outputs of different kinds can need different maps.

Derive the equality from definitions or a preservation theorem over the claimed domain. One permitted input on which the results differ refutes exact transfer. Exhaustion can prove the finite case if every permitted input is covered.

**Where is each operation available?** Compare their domains as well as the outputs where both run. For forward use, find a defined counterpart of each required source step. To decide permission, establish agreement on that condition too. To act, construct an allowed source action giving the result.

For a sequence, compose the equalities. Check that each intermediate result is allowed at the next step. Look for the first step needing information discarded earlier.

**When may I keep just the cheapest beginning?** At a common receiving state, try replacing each discarded beginning by one you keep. Can you still complete every required continuation at no greater total cost? If so, every complete option has a retained counterpart at least as good. If the retained options were allowed originally, the minimum, when attained, is unchanged. In particular, when the same continuations are available and each adds the same cost to any beginning, adding that cost preserves the order. A cheapest beginning then suffices. Check ties separately if you owe all optimal options. If compatibility or cost depends on the history, [refine the state or establish a weaker bound](https://fpf.tools/C.29.1:5.2).

If the input map F is invertible, take `V = G ∘ U ∘ F⁻¹` on the represented input domain. For a state update with `G = F` this is conjugation by F. Check any independently proposed update against it. A bijection alone leaves that check open.

The same comparison can relate transformed inputs and outputs within one model. Set V = U, choose F for the input transformation and G for the output transformation: G(U(x)) = U(F(x)) means that transforming a result agrees with applying the operation to transformed inputs. This is equivariance. Invariance of a quantity q under F means q(F(x)) = q(x). To obtain another solution of the original fixed problem by such a transformation, establish that its defining data and conditions are preserved. When the data change, carry that change into the receiving problem.

Name the transformation. Invariance under a change of description leaves open what happens over time. To establish preservation during evolution, compare q(U(x)) with q(x) for the [actual update](https://fpf.tools/C.29.1:5.3).

##### C.29.1:4.3.1 - Can we filter before comparing alternatives?

A service offers only alternatives that pass a test. Can you still identify **all those that pass and are undominated in the full set**?

On a finite set S keep the same strict partial order of dominance and the same test outcomes in both computations. Retain comparisons established through omitted members. Write M(S) for all maximal members and P for the passers.

* Compare first, then filter. The answer is M(S) ∩ P.
* Filter first, then compare. The answer is M(S ∩ P).

The first answer lies inside the second. Removing failures cannot displace a surviving maximal member. Could it promote a passing alternative? **The answers agree exactly when every passing alternative dominated in S has a passing dominator in S.** Otherwise filtering first promotes one whose every dominator failed. When the condition holds, every maximal member among the passers is already maximal in S. Each other passer has one of these above it (C.29.PO §4.2.1).

**Future sets.** Fix outcomes and comparisons, including incomparability. The answers agree on every subset exactly when every dominator of a passer passes too. Try a passer and one failing dominator alone. Only filtering first returns the passer. In C.18 §4.4.3 admit all inputs, let G keep the passers and F take all maximal members in the same order at both stages. Each output needs one input, so pairs suffice.

If only certain sets can occur, the pair alone may be impossible. If the other members affect verdicts or comparisons, use those for each permitted set. In both cases establish the condition for each such set and check that the service preserves the verdicts and comparisons among its returns. [Section 5.6](https://fpf.tools/C.29.1:5.6) shows why agreement on the present set can mislead.

**What must the service supply?** The complete M(S ∩ P) suffices if each entry says whether anything in S dominates it. Remove every entry so marked. The inclusion above guarantees completeness.

**Revising the test.** Hold S and its order fixed. If all of S still count as rivals, apply a stricter test directly to the old answer M(S) ∩ P whenever its entries supply enough evidence. For arbitrary changes, keep the full M(S) and a way to discover which of its members pass. This suffices since only they could appear. If every subset can pass and you must name all winners, the test admitting everyone would itself return M(S).

If **only the remaining passers** count as rivals, a former loser can return (C.18 §4.4.1). Suppose the developer knows the candidates and can make any named subset the new passers, then request all winners. This reveals their whole order. Request each pair. A sole survivor dominates the other. Two survivors are incomparable. Conversely, the order suffices for every such request and may be recoverable from other records. If the candidates include former failures, apply this argument to them too. For a narrower family of tests use §4.4 to find what the answers require.

#### C.29.1:4.4 - Determine whether a merged representation defines the answer

Suppose the source question has answer q(x), and you want a receiving function g with:

~~~
q(x) = g(F(x)).
~~~

Such a g is well-defined on F(X) exactly when all allowed source cases having the same representation give the same answer:

~~~
F(x₁) = F(x₂)  implies  q(x₁) = q(x₂).
~~~

Both answers must equal g of the same value. Conversely, define g(y) by taking the answer from any case represented by y. Agreement makes the choice immaterial.

Express q in the retained variables. If the others drop out, you have g. Two allowed cases with the same summary and different answers rule it out. Proving no such pair exists establishes existence. An unsuccessful partial search leaves the question open.

**Before keeping more, ask when the distinction matters.** Suppose the same questions can arise for every input and the recipient gets only a mark representing the input and the question to answer. Associate each input with the function giving its exact answer to each question. Include “unavailable” when the recipient must report it. For this purpose alone, two inputs can share a mark exactly when their functions agree. Otherwise some question distinguishes them. If they agree, either function supplies every answer.

If a message or test could settle a conflict, first check which one you can choose on the retained information, within the available means. The mark and that procedure must work together for all the questions promised. For a later report, compare cases that could yield the same report. When overwriting the mark, check that you can construct its successor. If any one action will do, look for an action that still works across the group (§4.4.3).

**What extra information would suffice?** Within each summary value separate cases giving different answers. If you know which question to answer and still have the inputs, try keeping the answer itself. A yes or no needs at most two marks. What could you actually learn before recording it?

With only traces left, reconstruct one history that fits. Try changing the event in question while accounting for the same entries. Look for a witness or a record from the point where those histories diverge. For an actual finding require at least one compatible history and agreement among all that fit. For a guarantee check every possible finding, including silence if a reading can be missing.

**Which readings should I keep?** Could the conflicting cases also give the same extra evidence? Then revise the evidence or limit the claim. Two readings together can distinguish cases neither separates alone. Check feasible combinations (SIE.5 §4.1.1).

**What if the recipient chooses the test later?** Suppose the recipient gets only your mark and a request for any one of `m` yes or no answers. Think of one row of answers per possible input, one column per test. You need as many marks as distinct rows. Different rows disagree on some test. A row identifier and a shared rule for reading it suffice.

Try deriving that rule without building the table. Vary the input to find what can change at least one answer. To find out what every mark must preserve, try recovering a property of the input by choosing a succession of permitted tests. Then check whether the properties you found suffice to answer every test (§4.4.1.3). See the applications to [predictions compatible with a measurement](https://fpf.tools/B.5.2:15.1) and [conflicts after a change of equipment](https://fpf.tools/B.5.4:5.2). For `n` items each given the shortest fixed width for its codebook, replacing `N` possible inputs by `S` distinct rows saves `n(⌈log₂ N⌉ − ⌈log₂ S⌉)` bits before paying for any extra shared code or table. Can the sender find the mark and the recipient use it with the means each will have?

**One reading, a later choice of interval.** Suppose each of `m ≥ 1` agreed tests asks whether a reading lies in a specified closed interval with finite endpoints. Both sides know the intervals. To answer any one test later, at most `2m` marks suffice without storing a table of answer rows.

At a value `x`, count lower endpoints at or below `x` and upper endpoints strictly below `x`, counting repetitions. Call the sum `r(x)`. Send zero if no interval contains the reading, otherwise send `r(x)`. An interval containing it contributes its lower endpoint and still excludes its upper endpoint from the count. The nonzero marks therefore run from 1 to at most `2m − 1`.

For any listed interval `[a,b]`, answer yes exactly when `r(a) ≤ mark ≤ r(b)`. Both counts are nondecreasing. Below `a` the count lacks at least that lower endpoint. Above `b` it has gained at least that upper endpoint. Zero fails every test since `r(a) ≥ 1`. Sort the two lists of endpoints for binary search. If you need the fewest marks, count distinct attainable answer rows as above. A new interval can split an old row.

**What if each Level must cover consecutive readings?** A code may reuse “outside” below and above an interval. A report in consecutive bands cannot. For `m` disjoint closed intervals separated by gaps, with all intervals, gaps and both outer ranges attainable, the answers change at every transition. You need all `2m + 1` bands.

**Choose the fewest bands for the work.** Take a nonempty finite ordered list of readings or elementary ranges between allowed cuts. For each, recover the situations that could give it, including measurement error. The recipient gets the band and may have other information by the time they act. Within a proposed band, group the possible situations by what else the recipient will know. Does each group have a response that works throughout it ([C.45 §4.5](https://fpf.tools/C.45:4.5))? For an exact answer require agreement. Apply this test to all promised uses. Where one choice must serve several uses, keep only responses that work for all of them together in every situation in the group.

Start at the lowest reading. Extend the band as far as that test allows. At the first failure, cut just before the failing addition and start again with it. A failure even on one elementary range calls for a finer observation, other information or a change in the available responses. A larger band cannot repair it.

**Why this takes the fewest bands.** Any part of a working band can reuse its responses. Start with any working partition. Stretch its first band to the end we found. This can only remove whole later bands or shorten one at the front. Repeat on the rest. The count never increases. This assumes fixed observations, freedom to cut between successive entries and independent choices for different bands. If changing a boundary changes the work, [derive the possible responses again](https://fpf.tools/C.43:4.2).

**How do I discover what to represent?** Imagine I could answer every permitted question from the same mark. Keep the input fixed and try varying one term in the question. If two answers include the same additive contribution, try subtracting them to cancel it. If a yes persists as a limit rises, search a finite increasing list of limits for the first yes, if any.

Whatever I recover this way must be determined by the mark. Equal marks give identical answers, hence the same next question under the same rule. The argument may compare answers about mutually exclusive continuations. If I need both readings in one run, I must check whether taking the first still allows a valid second reading.

Now reverse the argument. Find how to obtain the property while the input is available. Can I answer every question from what I keep? Try this [before listing the rows](https://fpf.tools/C.29.1:4.4.1.3).

**Can I ask once more later?** Suppose the first `b` bits must settle every present question. Later the author still has the original and can send `r` more bits. Neither message depends on which question the recipient asks. There is no other information channel. Both sides know the codes. Group originals by identical present answers. In group `c` count the distinct vectors of future answers, `n_c`. With freedom to assign both codes, exact recovery is possible just when

`Σ_c ceil(n_c / 2^r) ≤ 2^b`.

Different present groups need separate first marks. Each mark leaves room for at most `2^r` future vectors. Partition each group into blocks of that size or smaller. Send the block number now and the position inside it later. If the first marks have **already been issued**, check every actual mark for agreement on present answers and count the future vectors left under that mark. The bound for a new design may rely on a redistribution you can no longer make.

When even counting distinct vectors is costly, bounds that settle the inequality suffice. Verify that the author can distinguish, encode and supply the answers in use. [Section 5.6](https://fpf.tools/C.29.1:5.6) shows how an early limit can prevent us from using all the later capacity.

**How many tests to find the mark?** Suppose you can learn one yes or no entry at a time. Each test is reliable, costs one unit and leaves the item unchanged. Choose the next test using the answers so far. To distinguish `N ≥ 1` rows takes at least `⌈log₂ N⌉` tests in the worst case. At depth *d* a binary tree has room for at most 2ᵈ answers to the whole inquiry. If you can always split the remaining possibilities into halves differing in size by at most one, repeated halving attains the bound.

Look for a row which, for each of several columns, has a possible rival differing in that column alone. On that row you have to test all those columns. Skipping one leaves its rival possible. The [same number of marks](https://fpf.tools/C.29.1:5.6) can thus require quite different work to obtain.

**What if only some answers matter?** In a finite table fix which columns you can test and which you must answer. Let *S* be all rows consistent with observations. If none fit, revisit the table or observations. Let *D(S)* be the minimum worst-case number of further tests. Then `D(S) = 0` if all rows in *S* agree on every required column. To recover the full row, require them all. Otherwise

`D(S) = 1 + minⱼ max(D(Sⱼ₀), D(Sⱼ₁))`.

Try the available columns *j* splitting *S* by answer into nonempty Sⱼ₀ and Sⱼ₁. If none splits it, the task is impossible (`D = ∞`). Any useful first test leaves one of the two subproblems. Choosing the best split and continuing optimally attains the bound. Finding the best order can itself be expensive. A new means of observation can change the splits.

**Which one check would settle the choice?** Sometimes you can decide this without building the table. Suppose each of *n* unresolved conditions can pass or fail. Every combination is possible. A test reliably reveals just one chosen status before the decision, leaving all conditions unchanged. Option costs are fixed and finite. Assume a cheapest option exists whenever any option works, as for a finite list. Turning a failure into a pass preserves every feasible option. You need any cheapest feasible option, or proof none exists.

Let *N* contain the unresolved conditions. Compute the minimum cost `v(S)` assuming exactly *S* of them pass. Keep known results fixed. Use ∞ only for proven infeasibility. An unfinished search can leave the minimum unknown. Since adding passes preserves options, `v(N) ≤ v(S) ≤ v(∅)`. If both extremes give ∞, nothing works. If they agree at a finite cost, choose a cheapest option when all fail. It stays optimal.

If the minima differ, order the conditions any way. Assume just the first *i* pass. Starting at 0 and *n*, evaluate the middle prefix and keep a half whose ends disagree. Repeat to adjacent prefixes. These cases require different answers and differ on just one condition *j*. Only testing *j* can distinguish them in one observation.

Before testing *j*, compare the extremes left by each answer. For a pass, does `v({j}) = v(N)`? For a failure, does `v(N ∖ {j}) = v(∅)`? If both hold, apply the same argument within each branch. Take a cheapest option from the end with fewer passes, or report infeasibility for ∞. If either pair differs or *j* is inaccessible, no single test guarantees an answer.

Halving takes at most `⌈log₂ n⌉` evaluations for *n* ≥ 1. Add two for the extremes and at most two for the final comparisons. Can you afford those calculations and still obtain and use the observation? If you stop after finding a feasible option in the all-fail case, you can offer it even if optimality remains open. For a yes or no verdict that can only improve, compare verdicts directly (C.39.MC §4.4.1). With linked outcomes, check the cases that can actually occur and what each observation can reveal.

**Which earlier trials would settle a new choice?** Now take the possible fixed rules as rows, cases as columns and yes or no decisions as entries. For each pair of rules that disagree on a required case, mark the trials on which they predict different decisions. To guarantee the answers with a fixed set of trials, cover every such pair with at least one trial marked for it. Check that you can carry out and read the selected trials together in time. A missed pair could give identical results on the selected trials and different decisions on the required case. For trials already run, check the actual inputs and establish that the same rule applied throughout. A change of rule calls for a different table. Keep the rules that agree with the observations. If none fit, revisit the evidence and assumptions. If any fit, their agreement settles the decisions they all predict alike, even if the trials could not guarantee an answer in advance. To find who chose the rule, trace the selection itself (A.6.RCD §4.5a).

**What could I leave out because I will learn something later?** Now a later report can rule out some possibilities. I can make one mark based only on what I observe now. I must answer exactly from the mark and report. I know the finite table of possible observations, reports and required answers. Include silence if possible. Neither my actions nor the mark affect the report or required answer.

1. Would keeping the full observation suffice? If the same observation and report allow different answers, no mark can work.
2. Take two observations. Could the **same later report** accompany either and require different answers? If so, separate them now. Find all such pairs.
3. Give the observations marks that separate every such pair. To read back, use any row matching the mark and report. Steps 1 and 2 exclude disagreement. If no row fits, check the record and assumptions.

Join observations that step 2 separates by an edge. Valid marks are exactly **proper colourings** of this graph. With freely assignable marks the minimum number is the chromatic number. A colouring establishes an upper bound. A lower bound must exclude every smaller colouring. In a set of pairwise adjacent observations each member needs a separate mark.

**Can we skip the graph?** Suppose the only later reports are integers from 0 to n, all possible after each earlier observation. For one fixed yes-or-no question, suppose a yes stays yes as the report increases. Record the smallest report giving yes. Write 0 for always yes and n + 1 for never. If two minima differ, the smaller is a possible report requiring opposite answers. So exactly as many marks as distinct minima suffice and are necessary.

**Threshold on a sum.** Suppose the earlier count `a` ranges from 0 to `h` and the later count from 0 to `n`, independently in the sense that every pair is possible. To tell whether their sum reaches the integer `k`, record the least later count that would suffice, clipped to the range from 0 to `n + 1`. The mark is

    min(n + 1, max(0, k − a)).

Subtract the mark at `h` from the mark at zero and add one. This counts all the marks since they fall by at most one per step. Even one fixed question can require more than two marks when its answer depends on a later count. If [observation changes the subject](https://fpf.tools/C.16.RM:4.3), derive the possible reports again. If some combinations are impossible, check the separating reports again.

For a supplement that depends on which source is still available see [NOT.5 §4.5](https://fpf.tools/NOT.5:4.5). If your next action affects which report you get, try the comparison under each available action ([C.39:4.3.4.1](https://fpf.tools/C.39:4.3.4.1)). If several answers are acceptable, take each possible combination of mark and report. Find an answer that works for all the rows that fit both. With the same mark, a different report can call for a different answer ([MATH.2:4.3.1](https://fpf.tools/MATH.2:4.3.1)).

**What if you have to update the summary?** Take two cases with the same summary. After the same operation, allowed in both cases, do they still give the same summary? If you have to report which operations are available, check that these agree too. For a prediction several steps ahead, check which results can follow from each starting case.

**Which distinctions will matter later?** Try a sequence of operations allowed in both cases. Could the answer you need at some point differ even though you have received exactly the same information along the way? To guarantee the right answer in both cases you would have to distinguish them at the start. A fresh observation that reliably tells the cases apart in time can change what you need to retain.

If you have to decide whether the next operation is allowed, a difference in availability matters. If you only record the effects of operations already performed, it may be harmless. [MATH.2 §4.3.1](https://fpf.tools/MATH.2:4.3.1) shows how to find the smallest number of groups of states you need to distinguish for the following task. You learn the starting state, which can be any state in the model. From then on you learn only the names of the operations performed. **At the start and after every step**, you must answer the specified questions exactly and report which operations are available. The sets of states and operations are finite. Each available operation takes the current state to a single next state.

**Can I combine summaries?** Try computing the summary of the whole from the summaries of its parts. At the first missing input, trace what each part could supply. Try returning that too. Derive how to obtain it for the whole so you can combine again ([CMP.2 §4.3](https://fpf.tools/CMP.2:4.3)).

Extend the finite task above to operations taking several inputs. Suppose any combination of the specified kinds can be supplied, including results of earlier operations. Group objects of each kind by their answers. Hold all but one argument fixed. Split a group if substituting its members changes availability or, where defined, the result group. Repeat for all positions, settings and operations until no group splits.

There can be at most as many groups as objects. Each split is necessary. Availability matters directly. A question or earlier split already distinguishes results in different groups. Now use any representative from each input group. Replacing them one at a time preserves availability and, where defined, the result group. This gives the operation on groups.

If only certain combinations can be supplied, compare admissible combinations with the same summaries directly. Replacing just one argument may be impossible.

**What if the next state is random?** Suppose a finite set of states is divided into disjoint groups and the system follows one fixed Markov transition law. From each state we know the probabilities of the next state, and the past adds nothing once we know the present state. We want one rule predicting the probabilities of the next group from the present group alone, valid from every starting state. For each starting state and target group, add the probabilities of the transitions from that state into the group. Compare these totals for states in the same starting group. Any difference rules out the rule we want. Starting in one state or the other would require different predictions from the same information.

If the totals agree within each group, use them as its transition probabilities. After any group history of positive probability the weights of the present states may change. Averaging equal totals still gives the same prediction. If totals disagree within the present group, its smallest and largest totals for each target group bound that target’s probability. For a known starting distribution, keep the weights of the states in the observed group and divide by their sum. Pass these weights on according to the transition law and repeat at each observed group. A zero sum calls for checking the model and record. If the question is only whether the probability of a given group reaches a threshold, compare the totals for that target from states in the same present group with the threshold. If all give the same verdict, so does any weighted average. Different verdicts rule out a common answer when every start is allowed. Different probabilities alone need not do so.

For one prediction about the original groups, divide each starting group by its list of totals. Equal lists suffice. **Do we want the same rule to work on the finer groups themselves at every step?** Recompute the totals for the new target groups and split again until nothing changes. Each split adds a group and there are only finitely many states. Every adequate partition retaining the original distinctions must separate states with different totals for an original group. Otherwise adding its finer probabilities would give equal totals. After each forced split the same argument applies to the new groups. This gives the coarsest refinement with its own transition law. Can the observer identify these finer groups, and can the device retain them? A probability law need not reveal which group the system entered. [Follow the possible paths](https://fpf.tools/C.39:4.3.5) through the observations. If the surviving states span several required groups, what would reveal the difference in time?

**Can I write the next note from the one I kept?** I may be working alone, replacing a note each time I learn something. If I design each note from the full history, my second design can require something I have already erased.

Ask what you must still be able to do after erasing the earlier note. Imagine making a table with one row for each possible beginning and a column for each way the input could continue. Enter the required final answer in each cell. With a complete table, a row is an instruction for answering from the remaining inputs. Give identical rows the same mark. When the next input arrives, keep only the columns starting with it. Drop that input from the column headings. The answers that remain form a row in the next table. Use the mark for that row. You need never recover the earlier inputs.

**How can two attainable limits become incompatible?** At a break, two beginnings need separate marks if the same continuation is possible after either and would require different answers. A tight limit can then force other beginnings together. Suppose there are `k` marks and `k − 1` mutually conflicting beginnings. Any other beginnings that conflict with every one of these must share the remaining mark. Check the consequences of that merger after each common next input. It can [force distinctions at the next break](https://fpf.tools/C.29.1:5.7) that a different first note would have avoided.

**How to design all the updates together.** Use the following finite test for a known number of inputs in a fixed order. Each input has finitely many values. Which sequences are possible is known and independent of your actions. Each possible sequence requires one exact final answer. At each step you know the step, the previous mark and the new input. You can use any deterministic rule based on them.

**Try a working update first.** Assign marks only to beginnings that can occur. At each step, beginnings with the same mark followed by the same possible next input must receive the same next mark. Propagate these equalities when trying a merger. Reject a merger if it forces distinct required answers into one final mark. A complete consistent assignment within the limits supplies a rule for each step on every reachable input. This avoids inventing answers on impossible sequences. Finding a suitable assignment can still be costly. A failed merger excludes just that choice.

**For a small full table** the following alternative decides whether any assignment fits.

1. List the full input sequences. For each impossible sequence temporarily enter any answer from the finite answer set. Leave the required answers intact. Including unresolved sequences with their demands can give a conservative design. To prove impossibility, establish that the conflicting sequences really are permitted.
2. At every break form the rows described above from **that same completed table**. Include every beginning, even one that cannot occur. Count the distinct rows at each break.
3. If all counts fit, use those rows to construct the updates. Otherwise try another filling. To rule out the proposed limits, exclude every filling.

Why does this settle the question? For a completed table, different rows give different answers on some common continuation, so they require different marks. Conversely the row update attains all the counts together. Any working rules can be extended arbitrarily to inputs they never encounter. Running those rules on every full sequence gives one of the fillings in step 1. Two beginnings with the same mark must then give the same answers on all continuations. So some filling must fit if the rules exist.

To compare allocations of memory, keep the counts for each filling as a list in the order of the breaks. Cross out a list when another needs no more marks at any break and fewer at some break. Each surviving list gives a possible allocation. To meet specified limits, one list must fit them all. The cost of making an update may also matter. These counts tell you only what must fit between updates.

For one break this recovers the colouring test. Within each colour, fill the blanks alike wherever no answer was required, using the required answer of another row of that colour whenever one exists in the column. For several breaks the best fillings chosen separately may disagree. If you also have to report what can happen next, include that demand before merging rows.

**What if you can choose any one acceptable action?** For a reachable summary y, intersect the sets of feasible, sufficient actions over all compatible sources. One common action suffices if the recipient can use it. The sets may differ. Even if every pair intersects, the whole intersection may be empty. [How many recommendations should you ask for](https://fpf.tools/C.29.1:4.4.3)? If each source x gave one old summary F(x), retaining every exact answer includes retaining a way to recover F(x). You can use it to make any old choice under unchanged conditions. If x could give different reports, [can you lose a choice while keeping every exact answer you could guarantee?](https://fpf.tools/C.39:4.3.5) [Section 5.12 of C.39](https://fpf.tools/C.39:5.12) illustrates the loss. If you can wait for further evidence, use what the decision maker can know and do then (MMP.8:4.2–4.3). A proof of existence can suffice for a mathematical existence question.

**Has the question changed?** An aggregate over a merged class can be well defined even when the value for one unspecified member varies within it. If the member is fixed but unknown, compare its possible answers. If the task is to select a member, show how to obtain one that meets the stated aim (§4.5). Compare these tasks in [§5.2](https://fpf.tools/C.29.1:5.2).

##### C.29.1:4.4.1 - Which groups should we count to test a later threshold?

Which outcomes can share a counter? Work back from each promised decision. Which cases count towards it, and how many successes will be enough? Identifying a particular failure may take more information.

Choose the counters before testing. The same method works for a fixed finite population with known memberships and one success or failure per case in any combination. Reports count passes and must support the promised verdicts whatever the results. Thresholds run from one up to the size of the target group.

**Count each observation in just one pool.** Start with a single pool. Split it wherever a decision counts some cases but ignores others. Pool identical memberships and add the counts for the requested group. Why keep those boundaries? In [the exchange test](https://fpf.tools/C.16.IR:4.4.1), a pass inside contributes 1 and one outside contributes 0. With `k − 1` other passes inside, moving that pass across the boundary changes the verdict at `k`. For weighted thresholds a decisive sum can be unreachable.

**When a case can contribute to several groups**, try counting successes directly for each target. This can save counters when many combinations of group memberships occur. Check again if someone later combines two targets.

**How to find the thresholds at risk with any proposed totals.** Try exchanging which cases succeed while keeping all the reports unchanged. A single swap can miss a loss that [a larger exchange exposes](https://fpf.tools/C.29.1:5.8).

1. Give each case one of three marks, A, B or blank. Keep markings for which each reported group has as many A as B. Compare a history where all the A cases succeed and all the B cases fail with one where those outcomes are reversed. Every reported total stays the same. The blank cases keep their outcomes.
2. Count A and B in the target group of size `k`. Skip ties. Name the larger count `a` and the smaller `b`, exchanging the letters if necessary.
3. This exchange can reverse the verdict “at least `h` successes” exactly when `b < h ≤ k − b`. For a counterexample stop at one such marking. For a guarantee rule out all such markings. For a small population you can try every combination of marks.

**Why this works.** Place the same `x` successes among the blank target cases on both sides. The two target counts are `a + x` and `b + x`. There are `k − a − b` blank target cases. The lower count cannot fall below `b`, and the higher cannot exceed `k − b`. For any threshold in the stated range choose `x = max(0, h − a)`. If `h ≤ a`, this takes no blanks. Otherwise `h − a` fits among the blanks because `h ≤ k − b`. The larger count reaches the threshold and the smaller falls short. Conversely, take any two histories with the same reports. Mark as A the cases that succeed only in the first and as B those that succeed only in the second. Each reported group must balance. If the verdict differs, the test will find a marking that explains why.

**Use the failure to design the record.** For each balanced exchange that can reverse any promised verdict, find observable groups that contain unequal numbers of A and B. Adding a count for one of them defeats that exchange. You must do this for every such exchange. That also suffices. Any histories still giving different verdicts with identical old and new totals would supply an exchange missed by the selection.

For a finite list of proposed counts, take an exchange still open. Try each available count that defeats it, dropping all exchanges that count defeats. Continue until none remain or there is no way to defeat the next one. Every solution extending the choices so far must include some count tried at this step. Check whether the chosen counts can actually be obtained together. If some need additional counts or other work, include that provision in the comparison. If you replace a count, recheck the questions it served. Compare the full cost with keeping one count per part of the partition.

**For a report you already have**, look for one history that fits the totals and all other known facts. If none fits, check the data and assumptions. Otherwise try to reverse its verdict while keeping those facts fixed (§4.5). Even a design without a guarantee can settle today’s decision.

**For a guarantee when outcomes constrain one another**, check every report that can occur. Equivalently, rule out every pair of allowed histories with identical reports and opposite verdicts. In either task, if you use the marks, consider every balanced marking and all compatible ways to fill in the blank cases, including those outside the target. Give each blank case the same outcome in both histories. The choice of `x` in the proof supplies one witness under unrestricted outcomes. The constraints or actual totals may require a different `x`.

Both checks assume you know which cases the report must cover. F.12 §6.1 shows how to investigate a change in what you can observe. When eligibility is uncertain, follow each unresolved fact into both the count of successes and the population size (F.12 §6.2).

If every case has one row and one column, [§4.4.1.1](https://fpf.tools/C.29.1:4.4.1.1) gives a shortcut for those two sets of counts. For [lots that pass as a whole](https://fpf.tools/C.29.1:4.4.1.2), the weight of a lot can change which totals are possible.

**I have the totals. What will it cost to settle the new question?** Suppose the old groups partition the cases. The target now cuts across those groups. Keep the same cases and outcomes. Every assignment of successes consistent with the totals is possible. You may read any individual result at a known nonnegative cost. Costs add. How much must you allow to guarantee a decision?

In each old group of `n` cases, let `s` be its recorded successes and `m` the number of its cases in the target. At most `n − m` successes could lie outside. The possible contributions to the target are all integers from `L = max(0, s − (n − m))` to `U = min(s, m)`. Place that many successes inside and the rest outside. Add the lower bounds and the upper bounds separately.

* To test for **at least `h` successes**, stop if the lower sum reaches `h` or the upper sum falls short. Otherwise, in **each group with L < U**, price two ways of finding the contribution. Within the group, read all the results in the target, or read all the others and subtract those successes from `s`. **Add the cheaper prices**, giving `Σ min(cost inside, cost outside)` over these groups. This is the minimum worst-case cost even if you can choose each read after seeing earlier answers. See the [change of selection in §5.8](https://fpf.tools/C.29.1:5.8).
* For an exact count use the same sum of cheaper prices over all groups with `L < U`. If the count is uncertain, knowing it would settle the threshold one above the sum of the lower bounds. If groups overlap or further facts restrict outcomes, return to the compatible histories above. A new run that might give a different result cannot substitute for reading an old one.

**Why can a single unsettled threshold cost as much as the exact count?** Deduct the fixed contributions from the required count. In each remaining group choose adjacent contributions `a` and `a + 1` so the lower choices together fall short and the upper choices together suffice. To find them, start at all the lower bounds and raise one contribution at a time to the first total that passes. In the group just raised use that last step. In every other group choose an adjacent pair containing its current value.

Let `d` be the shortfall from the sum of the lower choices. Keep both possibilities open in each group until one side has been read in full. Inside the target answer the first `m − 1` distinct reads with `a` successes and the rest failures. Outside answer the first `n − m − 1` with `s − a − 1` successes and the rest failures. The two adjacent possibilities guarantee that these counts fit.

Reserve the last case on each side. Give one of them the remaining success and the other a failure. Defer that choice until the first of the two reserved cases is requested. Commit to the higher contribution for the first `d − 1` groups to reach this point and the lower for later groups. Answer further reads consistently. Just before the last group does so, the lower choices plus the `d − 1` increases leave us one short. The last choice can still reverse the verdict. Thus even an adaptive reader can be made to pay for a whole side of every such group.

**What if you know both totals but neither list?** Keep the disjoint groups and additive prices above. In a group of *n* units, *s* passed one test and *m* passed another. You need the count passing both, or whether the total across groups reaches *h*. The bounds above still apply. Suppose any assignment with those totals is possible and each read gives both results for one named unit. If the bounds leave the answer open, the minimum worst-case cost is the sum, over groups with `L < U`, of the prices for **all but the costliest unit in each group**. The totals determine the last pair. If one unit is inaccessible, leave that one to subtraction and price all the others. Two inaccessible units in such a group defeat the guarantee.

Why can it cost that much? Use the same adjacent counts *a* and *a + 1*. At *a* there is at least one unit passing just the first test and one passing just the second, since `a < min(s,m)`. Replace these two by one passing both and one passing neither. Both totals stay fixed. In either case the first *n − 2* distinct reads, in any order, can reveal the unchanged pairs. Only the next read forces the choice. Commit to the higher count for the first *d − 1* groups to reach this point and the lower for later groups. This proves the summed cost even when the reader can switch groups after any reply.

Compare the cost of keeping and using [one list of identities](https://fpf.tools/C.29.1:5.8) with the cost of reopening the records. A service that can answer about the overlap directly offers a different choice.

###### C.29.1:4.4.1.1 - Which individual results must I keep alongside two sets of totals?

*Whose result counts in each total? Which outcomes can I exchange without changing any total? Would the exchange matter for my new question? Which individual answers would stop it?*

Keep the same finite cases. Each passes or fails once, in any combination. Group the cases twice, once by row and once by column. Keep every row and column pass count and the two group names of each case. [Section 5.8](https://fpf.tools/C.29.1:5.8) shows which exchanges a single reading can prevent.

**How do I choose the readings in advance?** Draw one point per row and one per column. Join them by a link for each case, including separate links for cases at the same crossing. Choose the individual results to record before seeing any answers. Check that you can secure them together. On receipt subtract each known contribution at both ends and remove that link.

* Wherever only one link remains at a point, its result is the remaining count there. Subtract and remove again. Keep a queue of such points. With lists of incident links the work is linear in points and links.
* This recovers every answer for every possible report exactly when the unread links contain **no cycle**. Every finite forest with a link has a leaf. Conversely, on a cycle let alternate links pass. Swap passes and failures around it, leaving everything else fixed. Each point sees the same total because the cycle alternates rows and columns and has even length. Two parallel links already make a cycle.

Build a spanning forest of links to leave unread, one tree per component. Keep all other results. With `m` links, `v` points and `c` connected components including isolated points, the minimum number of readings is `m − v + c`. Each tree with `t` points leaves `t − 1` links unread. To minimize a sum of nonnegative prices, put the most expensive links **in** the forest. First insert all inaccessible links. If they form a cycle the guarantee is impossible. Then try the rest in decreasing price, adding a link unless it closes a cycle. This is Kruskal's algorithm with the required forest already joined. If a best completion lacks the next link, adding it creates a cycle. Remove another link on that cycle joining two current components. It cannot cost more, so the saving cannot fall. To guarantee the pass or fail result for one named case, break every cycle through its link. Without such a cycle, no exchange below can change that result.

**Must I recover every answer?** Suppose you need only the count in a new group of known cases. Mark its links 1 and the rest 0. Work on the unread links. Can you write each mark as the sum of two numbers, one at each end?

Choose a spanning tree of each remaining component. Start one point per tree at zero. Along each tree link subtract the number at the known end from the mark to get the other number. Allow negative numbers. Check the remaining links. If all agree, multiply each point's remaining pass count by its number and sum. Each pass contributes exactly its mark. Add the known passes in the group. If a link disagrees, take it and the tree path joining its ends. Subtract the two alternating sums around this cycle. All the point numbers cancel, leaving exactly the discrepancy on that link. The swap changes the count. This linear test decides the guarantee for **exact counts**. Some thresholds may survive (§4.4.1).

**Which thresholds survive?** Before observing any outcomes, find the smallest of the two alternating counts over cycles where they differ. Call it `b`. With `k` cases in the target, including any chosen for reading, **exactly the thresholds `b < h ≤ k − b` can fail**. Without such a cycle all survive.

A cycle with unequal counts supplies an exchange in §4.4.1. Conversely, take any exchange preserving all reports and readings. Direct the A links from rows to columns and the B links back. Equal numbers enter and leave each point. Split the exchange into directed cycles. If the two marked counts differ, they differ on some cycle, whose smaller count cannot exceed the smaller count for the whole exchange. Thus one cycle with the least `b` covers every threshold at risk.

**How do I find that cycle?** Traverse unread links either way. From row to column add the mark to a running sum at zero cost. Going back, subtract the mark and pay its value. Seek the cheapest closed walk with nonzero sum. Either direction around a cycle works when its counts differ. The cheaper pays the smaller count. Splitting a walk at repeated points preserves the sum and total cost. Some simple cycle must still have nonzero sum at no greater cost.

1. For each start, queue the empty walk with sum and cost zero. Take walks from the front in order of increasing cost, allowing ties. At each endpoint keep the **first two distinct sums** encountered, including the starting zero. Discard repeated sums and any third sum. Stop when you take a nonzero return to the start or exhaust the queue. Take the least return cost over all starts.
2. Extend each accepted walk by every incident link. Put free extensions at the front and the others at the back. Only the current cost and the next can be waiting. Save the preceding step to recover the walk.
3. Why two? For a fixed continuation only one starting sum makes the final sum zero. Replace a discarded prefix by the same sum or one of two distinct sums already accepted there. At least one replacement still works at no greater cost. Repeat at the next step. This relies on allowing repeated points. Per start, each link is tried at most twice in each direction. With incident lists allow `O(v(v + m))` work and `O(v + m)` space, reusing it between starts.

**For totals already received**, even a cycle may allow only one assignment. A zero row settles all its links. After subtracting known passes, check that each count lies between zero and the remaining number of links and that both overall counts agree. Give the rows these supplies and the columns these demands. Send one unit per pass, at most one per unread link. The integral flows meeting these totals are exactly the possible assignments.

* **Find one assignment.** Start empty. Follow unused links from rows to columns and used links back. From a row still owing a unit, seek a path to a column still short. Flip usage along it. Repeat. If stuck, check the reports. A complete assignment would supply such a path through the links on which the two assignments differ.
* **Which individual results are certain?** Keep those directions. An unread result can change exactly when you can get back from the far end of its link to the near end. Flip that cycle. Conversely, any alternative differs by directed cycles. For many names at once find the strongly connected components. Only links within a component can change.
* **How many in my group passed?** Minimize flow cost with link costs equal to the marks. Repeat with costs `1 − mark` and subtract this minimum from the remaining passes to obtain the maximum. Add known target passes to both bounds. A threshold remains open exactly when the lower bound falls short and the upper reaches it.

An integer minimum-cost flow solver accepts this graph. For a small graph, flip directed cycles of negative cost, counting reversed links with opposite cost. Each improvement saves at least one, so at most `m` suffice. Without such a cycle no alternative can save anything. Allow up to `m` path searches and `m + 1` cycle tests per bound. For the latter use Bellman–Ford from an extra point with zero-cost links to every point, at most `v + 1` scans of the enlarged link list per test. For further restrictions on which cases can pass together, bounds still enclose the answer. Check attainability under the actual restrictions (§4.4.1).

###### C.29.1:4.4.1.2 - Which contributions could have made up the reported total?

*Which parts of the total might a later question distinguish? What can each contribute? Which combinations are possible? Can I recover the actual contribution or only bound it?*

**Before handing over the records**, partition the contributors according to distinctions a later question may require (§4.4.1). For a sum in a common unit, report each group’s subtotal if known. The recipient can add these for any union of groups. A rule cutting through a group may require finer records.

**Suppose only the grand total R is known.** Before using R, find how a contributor is credited. If several items must stand or fall together, first count what those items can supply together (§5.9). Work out the possible subtotals for each group under its own rules. Combine independent groups by adding each attainable subtotal from one to each from the other. This works when every combination is possible. If the choices depend on each other, retain only combinations that meet those dependencies.

For independent groups, find the attainable sums A inside the selection of interest and B outside. An empty collection contributes zero. For finite lists keep exactly

`{x in A such that R − x is in B}`.

Each retained value has a witness on both sides. Together they give a possible history. If none fit, check the report and assumptions. For a threshold h, pass if the least reaches h, fail if the greatest falls short. Otherwise both verdicts are possible. Membership settles whether a particular value is possible. Only a singleton identifies the actual contribution.

**What passed or failed together?** For disjoint lots tested as wholes, a lot contributes either zero or its full weight. With positive integer weights and no other restrictions, [compute the subtotals by including or skipping each lot](https://fpf.tools/C.29.2:4.3.1). For n single units of which s passed, any of 0 through m could pass among m selected units before imposing that total. The rest can supply 0 through n − m. Requiring both x and s − x to fit recovers the bounds in §4.4.1. With [whole lots](https://fpf.tools/C.29.1:5.9) those bounds may admit impossible answers.

**What can I discard?** For independent groups with R fixed, apply this test to each group against the rest. Keep just its surviving values. Any tuple of those values summing to R still works, since each group can supply its part independently. If later questions include “Could this group have supplied exactly this amount?” for every group and amount, every difference between these sets matters. For one threshold the two extremes may suffice. Reconsider pruning if the total can change. Compare the cost of combining these sets with keeping the original contributions and computing just the requested answer.

**When the groups change**, ask what the new rule groups. For historical trials, a displaced parent’s features can still determine where to count the attempt. [C.40:4.12.1](https://fpf.tools/C.40:4.12.1) shows what to keep for that count, for a new admission test on the old proposals and for a search that generates proposals from the revised results.

For a new allocation of lots, recover who can commit **which lots** and when ([C.29.3:4.3.1](https://fpf.tools/C.29.3:4.3.1)).

###### C.29.1:4.4.1.3 - What can a selection rule tell me about a collection?

Suppose you know the size `n` of a collection and a list of `m` features. For each request you can ask whether the collection can fill a list of places. Each place requires one feature and a **distinct member** with that feature. A feature may recur. There are no other constraints. The answer is exact. Every request starts afresh with the same collection.

**Which request could expose a loss in keeping just the separate counts?** Allow every arrangement of features consistent with those counts. If at least two features have positive counts, pick the two least frequent of those, A and B, with counts `a ≤ b`. Can you fill b places for B and one for A? If `b < n`, you can put all A inside B or move one A outside, preserving every count. Only the second collection can fill that list. Every B is needed, so the extra A must come from outside.

**Could a shorter list ever do this?** Reject a list asking for more of any feature than its count. On any remaining list of length at most b, fill the A places first. Each other requested feature has at least b eligible members and fewer than b have been taken at any step. Thus the counts settle every such list. Repeated queries within that limit reveal nothing further. If `b = n`, the counts settle every list. Longer lists always fail. The counts also suffice if at most one feature occurs.

**Use selection to measure overlap.** For any two features, recover each count if needed. Ask for that feature alone and find the longest list that fits, searching from zero to n. Now ask for as many B places as fit. How many A places can you add? Every B is occupied and every A outside B is free to serve. Subtract the maximum extra count from the total for A to count members with both features. For [A ⇒ B](https://fpf.tools/C.29.PO:4.2.3), stop once you know whether even one extra A fits.

**Recover the groups without listing every combination.** Start with one group of n. Introduce the features one by one. Each group stands for an exact set of the features introduced so far. We know its size without knowing its members. To split the occupied groups on a new feature X, visit their sets T in increasing order of size.

1. For each group whose set contains a feature outside T, pick one such feature and request it once per member of that group. This list fits by construction. Every match uses up **all** members of those groups. No member outside them has a requested feature, and each listed place takes a distinct member.
2. The maximum number of X's you can add counts the members with X among groups whose sets are contained in T. Every such member is free. Subtract the counts with X already found for proper subsets of T. This gives the split of T itself. Keep the old groups until the pass is complete.

For a group of size t, the known subtotal plus any trial count from 0 through t gives the length of the X part to try. A shorter list always fits if a longer one fits. Test the middle count and keep the half still possible. At most `⌈log₂(t + 1)⌉ ≤ t` answers suffice. Summed over the groups this gives at most `mn` answers in all. A list can have n places. Budget for finding subsets, forming lists and solving the assignments. If you can inspect the members, tally directly.

**What can we discard?** Counts of the exact feature sets suffice. Give each group that many anonymous copies and assign the places to distinct eligible copies (C.32.MWA.PP §4.7.1). Conversely, the recovery above determines every count from any exact replacement. When any collection is possible, distributing n members over `2^m` sets gives `binomial(n + 2^m − 1, n)` distinguishable rows. Place n dots among `2^m − 1` dividers. Names would still require another source.

**Which permissions matter?** If a member can fill one place per distinct feature, assign each feature separately using its count. With unlimited reuse, presence suffices. With one place per member but no repeated feature on the list, [even a feature count can become unknowable](https://fpf.tools/C.29.1:5.9). To decide whether a quantity survives a restriction on requests, compare the collections giving identical answers to all remaining requests (§4.4).

**Must the assignment work under several access rules?** If the rule is known before choosing, solve each assignment separately. To choose once in advance, identify the same members across rules. Retain for each only the features available under every rule. A fixed assignment works exactly when it fits those reduced sets. Permuting member names under one rule preserves all its counts but can destroy a common assignment. To carry out an assignment you also need a way to retrieve those members.

##### C.29.1:4.4.2 - How far should I count if results can be withdrawn?

Group trials with known outcomes by their full feature combinations. After up to `k` individual withdrawals someone may choose any union of groups and ask if at least `h` successes remain, for any integer from 1 to `H`. Nothing else changes.

**Notices report actual losses by group.** For `nᵢ` distinct successes in group `i`, record `cᵢ = min(nᵢ, H + k)`. After `dᵢ` distinct successes are lost from each group the selected groups `S` pass exactly when `Σᵢ∈S (cᵢ − dᵢ) ≥ h`. Either the sum is exact or one capped group still supplies at least `H`.

After `D` withdrawals overall, shorten each entry to `min(cᵢ − dᵢ, H + k − D)`. Recounting with the remaining allowance gives the same result since `dᵢ ≤ D`. See the [effect of the loss notice](https://fpf.tools/C.29.1:5.10).

Why distinguish all these counts? Consider `a < b` successes in one group with `a < H + k`. If `a < H`, ask for `a + 1` in that group alone. Otherwise withdraw `a − H + 1` successes there in both histories. Only the second still meets `H`. This requires those questions and identical notices to be possible.

**Notices name only withdrawn IDs.** Fix the union of groups and threshold `h`. Then counts below `h` always fail and those from `h + k` up always pass. In between, distinguish the exact qualifying ID sets if any sequence of up to `k` distinct IDs can be named. Withdraw enough from the smaller set to leave `h − 1`. A larger set still passes. For unequal sets of equal size start with an ID unique to the first and leave `h − 1` there. At least one withdrawal misses the second.

Include the cost of matching IDs to contributions when reporting group losses.

**Can a whole source withdraw?** For a fixed test with one source per success, group the `n` successes by source. If losses remove up to `k` arbitrary sources in full, subtract the `k` largest groups from `n` to get the guaranteed count (pad with zeros). Losing a larger group instead of a smaller one leaves less.

For later queries on feature groups, count up to `H` per source within each group. Cross out named sources. Each remaining count is exact or already meets `H`.

**Must you produce the evidence?** Fix the test again. Source `i` supplied `bᵢ` qualifying records. Keep a selection `S` now. After withdrawals you have to identify and present `h ≥ 1` distinct survivors by a deadline. How few records can you keep? First establish what you will learn about the withdrawals before you have to choose the records. Can you see which are gone? Could an unavailable record still look usable? Include what access to the records themselves reveals.

**If you will know the losses**, require `min_E |S ∖ L(E)| ≥ h` over the possible events or combinations `E`, where `L(E)` contains the records lost. You need that many survivors in every case and can choose them when you know which they are, provided there is time to retrieve and present them. Count overlaps in [combined losses](https://fpf.tools/C.18:4.4.1) once.

For disjoint groups where any set of up to `k` sources can withdraw in full, first check that the full collection guarantees `h`. Then try a cap of one per source, then two, and so on. At the first cap `t` with `Σᵢ min(bᵢ, t) ≥ h + k·t`, keep exactly `h + k·t` within the cap. At most `k·t` can go. [Section 5.10](https://fpf.tools/C.29.1:5.10) shows how concentrating supplies can raise the cost of that promise.

Why is this shortest? Sort any adequate selection by decreasing group size. Let `s` be the size of group `k + 1`. Losing the largest `k` must leave at least `h`. Trimming those `k` to `s` therefore leaves at least `h + k·s` before losses. Thus `s` passes the test, `s ≥ t` and no shorter list suffices.

**If the notice leaves several losses possible**, suppose you must name the records yourself without trying one first. For each notice use all the evidence you can obtain together by then. Cross out every record that could be lost in **any** of the circumstances you still cannot distinguish. Two records may have to be crossed out even if they cannot both be lost. You must keep at least `h` outside that union for each possible state of your information. A record you name must survive every loss still possible there. Conversely, you can name any `h` of those you kept outside the union if you can identify and deliver them in time.

**Find the smallest stock for those notices.** Suppose the records and possible reports form known finite lists. What you learn by the deadline is fixed for each situation, whichever stock you keep. Include that information in the report. Assume there is time to identify and deliver any selection of survivors once you have the report. For each possible report list the records certain to survive it. If any list is shorter than `h`, even keeping everything fails. Otherwise choose a list with fewer than `h` records selected so far and add enough from it to make up the difference. Try each way of doing so, counting a record on every list to which it belongs. Stop each branch once every list has enough. For one solution keep a shortest selection. If the recipient is to choose among all shortest selections, keep all ties. Why can the search find every one of them? Fix any adequate stock that contains our choices so far. It contains enough unchosen members of this list to fill the gap. One branch adds only members of that stock, so we can repeat the argument. Each addition is permanent and the stock is finite. If it was a smallest adequate stock, we cannot stop with a proper subset of it.

Sometimes we can reuse the cap calculation. Suppose losses only occur by whole source. Strike out every source that could have withdrawn on a given report, including known withdrawals. Suppose each report crosses out at most `r` sources. Any selection surviving `r` arbitrary full withdrawals suffices. If every set of `r` sources can be the set crossed out for some report, this also gives the minimum under the same delivery conditions. For that report none of those sources can be relied on, even if only one can actually withdraw. With fewer possible sets, failure at that cap can leave a cheaper selection or even the feasibility of the offer open. Check the lists for the actual reports.

What if the records themselves reveal whether a source has withdrawn? Adding one record could tell us which *other* record to present. We could rule out a sufficient selection if we discarded every record in doubt before considering what we would learn by keeping it. Whenever the choice affects what we can tell, derive the reports anew for each selection. If you may check first, [plan the check and the handover together](https://fpf.tools/C.2:4.3). In a finite search, try selections in order of increasing size. To establish a minimum, find a timely plan and rule out every permitted way to use a smaller selection. If the recipient is to choose among all smallest stocks, finish comparing selections of that size and keep every selection that works, with a way to use it.

**What if one record can serve several tests?** We will learn the test and which records were withdrawn. Any test can follow any set of up to `k` withdrawals. We can produce exactly the survivors we kept. Their qualifications remain known and unchanged. We must present `H` distinct qualifying records or all that survive if fewer.

For each test with `b` qualifying records, keep at least `min(b, H + k)` of them. Either we keep them all or at least `H` will survive. Keep fewer and we omit one. That omission matters immediately if we keep fewer than `H`. With `s ≥ H` kept, withdraw `s − H + 1 ≤ k` of them. The full collection can still supply `H`. To promise `H` unconditionally first check every `b ≥ H + k`.

**How few records suffice?** Suppose we can order the tests so each record qualifies on one interval. Take finitely many intervals and positions. For closed intervals on a bounded range, check the endpoints and one position per intervening stretch if demands stay constant there. Include the limits of the range.

Visit positions in order. Count the selected intervals covering this position. If short, add the missing number from the others covering it, taking those reaching furthest right. A shortage even with all of them rules out that demand.

Why does this minimize the number? Take a minimum cover containing all choices so far. If it lacks our next interval, it must have another still unchosen here to fill the shortage. Swap that one out. Earlier positions already have enough. The replacement covers at least as far ahead. Repeat.

For a demand of one, [B.5.MPC §4.3](https://fpf.tools/B.5.MPC:4.3) asks what the performer must still be able to do after receiving a signal. [B.5.MPC.IC §4.5](https://fpf.tools/B.5.MPC.IC:4.5) derives the interval a signal can cover when the target comes later. [Wheel calibration](https://fpf.tools/B.5.MPC:5.1) illustrates the return from that cover to an instrument. In [C.2 §5](https://fpf.tools/C.2:5) a report can cover several settings. Section 4.5.1 considers the converse task of choosing points to hit intervals.

**What if costs differ?** Reaching further can cost more than the saving in other records. For nonnegative additive prices per record, the cover just found gives an upper bound. Price the cheapest way to meet each demand separately. The largest of these costs gives a lower bound. If the choice stays open, try a minimum-cost integer circulation solver. Number the positions `1…n`. Make nodes `0…n`. Give each interval `[l,r]` an arc `l−1 → r` of capacity one at its cost. Add free arcs `i → i−1` carrying at least the demand at `i` and at most the number of records. Conserve flow at each node. Take intervals carrying one unit. Across the cut before `i`, the return flow equals the number selected covering `i`. Conversely, each selected interval can send one unit back along its span. Check the selection against the original tests.

For losses affecting several records together check what survives and which survivors you can identify under each permitted notice. Allowing us to skip some positions changes the problem.

**Which sources must I check while I still can?** Now the records are in hand. Each is either confirmed or depends on one uncertain source. Each inquiry checks one source. Approval validates all its records where applicable. Refusal invalidates all. All combinations of approvals can occur. Later, for any setting and any threshold from 1 to *H*, you must say whether enough distinct records qualify and produce that many if so.

Where do fewer than *H* confirmed records apply? With interval coverage, count at the endpoints and between them. Mark every uncertain source with a record covering any such setting. Ask once per marked source. Elsewhere confirmed records suffice. At a shortage you now know every contribution.

Why can’t we guarantee fewer inquiries? Suppose every inquiry yields a refusal. If you skip a marked source, it could still be approved. At a setting that marked it, ask for one more than the confirmed count. Only the second case meets that demand (C.2 §5). For a single higher threshold even approval might leave a shortage.

**When can I stop testing a rejected proposal?** All rules must pass. A revision can only drop named rules. Each retained rule keeps its verdict. Apply the ID test to violations with `h = 1`. The proposal passes exactly when the withdrawals include every failed rule, even if one report lists several.

If any set of up to `k` rules can go, stop at `k + 1` distinct failures. With fewer, keep their IDs once the rest pass. Stopping at one can leave tomorrow’s verdict open.

**Must some rules go together?** Keep only permitted revisions dropping all failures found so far. If none remain, stop. Test only unchecked rules some remaining revision keeps. When no such rule remains, every remaining revision admits the proposal. Explaining all failures can require more tests.

**What if we need the worst remaining grade?** Higher grades mean worse outcomes in one fixed total order. The notice names the checks dropped. Each remaining check keeps its grade. Only the maximum matters for this question. At each threshold, ask whether at least one remaining grade reaches it.

* If any set of up to `k` of the `n` checks can go and `k < n`, sort from worst to best, counting ties. Keep the grade `b` in position `k + 1`. Record IDs and grades only for checks **strictly worse** than `b`. Report the worst such survivor, or `b` if none. At least one of the first `k + 1` survives.
* This keeps exactly the distinctions the answers require. The lowest attainable maximum is `b`. Remove every worse grade. Now require check `i` to stay. The lowest maximum is its own grade if worse, and `b` otherwise. The answers themselves therefore recover this summary.

**Which grades must I obtain before losing access?** Suppose one query reveals one fixed grade. You know lower and upper bounds for each. For each permitted nonempty set of survivors, take the highest lower bound. Mark each survivor whose upper bound **exceeds** it. Ask once per marked ID across all sets. In each set start with the highest lower bound and raise it to any higher grade reported for a survivor. Unmarked grades cannot raise it.

For losses given by a rule, ask whether an uncertain check `i` can survive while every other check whose lower bound reaches or exceeds the upper bound of `i` is lost. Such a loss makes the check worth marking by the preceding test. If you cannot settle that possibility while queries are still available, asking for the grade is conservative. Count the cost of the extra queries before relying on this option.

With arbitrary losses up to `k < n`, just mark uncertain grades whose upper bound exceeds the lower bound in position `k + 1` when sorted worst first. At least one of those first `k + 1` remains. To expose a marked grade, remove all *other* checks with lower bounds above that cutoff. At most `k` need go.

This query count is exact in the worst case if all grades can be at their lower bounds and any one can rise to its upper bound alone. On the all-low answers, skipping a marked ID would miss that rise in a set where it changes the maximum. If the possible grades [depend on one another](https://fpf.tools/C.29.1:5.10), the two assignments needed for this argument may be impossible. As grades arrive, update both bounds and skip any queries no longer needed. For an action subject to several restrictions, use the pass test above on that action (A.21 §4.6).

##### C.29.1:4.4.3 - How many sources should I ask when recommendations can differ?

When the user's task or the means available change, some sources may still be recommending methods for the old situation. The rules on what they may recommend can change separately. How does the number of recommendations you need change if reliable sources must agree? Separate **what would work** from **what the sources can recommend**. Use the calculation below when one suitable method will do, even if nobody named it.

**Set up the comparison.** Start with a finite list of methods. In each possible case, test what every method requires and what its user could achieve. Collect the methods that would work in `G`. If any case has none, more advice alone cannot guarantee a solution. In the calculation below each `G` is nonempty. If one works in every case, use it without asking. Otherwise make one row per case and permitted agreement in that case. Put `G` beside the set `R` of replies a reliable source may give under the agreement. Require `∅ ≠ R ⊆ G`. Within a row the reliable sources can give any combination of replies from `R`. To require unanimity, give each possible common reply its own row with a singleton `R`.

You know this finite table. Choose the sources together before any reply. You can ask any source once. Each request costs the same. Each source asked names one method. For every row, any set of up to `k` sources may be unreliable. Allow all combinations of their replies from the full list, including imitations of reliable replies. All replies arrive in time. You learn only who was asked and what each replied. Minimize the worst-case number of requests that guarantees a suitable choice. Check separately what it takes to arrange agreement, compute the rule and use it in time.

**Find the longest list of replies that could still defeat you.** Keep a row exactly when at most `k` replies fall outside its `R`, counting repetitions. It suffices to treat the sources of those replies as unreliable. Choose from the intersection of the surviving sets `G` if possible. If no row survives, recheck the assumptions.

Call a list ambiguous if some rows survive but have no method in common. Let `L` be the greatest length of such a list, allowing as many sources as needed for this calculation. Then **`q = L + 1`** requests are necessary and sufficient if available. Deleting a reply preserves all the conflicting rows. A longer list that can actually occur always leaves a choice.

To compute `L` under a new agreement, take each group of rows with no common method. How many times could each method be named while keeping the group possible? For nonnegative integer counts `c(x)` of each method `x`, maximize `Σₓ c(x)` subject to `Σ_{x ∉ R} c(x) ≤ k` for every row in the group. Each count is at most `k` because every method lies outside some `G` in this group and hence outside its `R`. Take the largest sum over the groups. Designing the rule this way can be expensive. Two common agreements admit shorter calculations.

* **Free recommendation.** Set `R = G`. Find the largest number `r` of sets `G` with empty intersection such that removing any one restores a common method (the Helly number). Then `q = rk + 1`. In any ambiguity remove rows while the remaining sets still have no common method. At most `r` rows remain. Each reply falls outside at least one of the remaining sets. Each set permits at most `k` such exceptions, so there are at most `rk` replies. To attain that length take a largest conflict. For each row repeat `k` times a method common to all the others. Each row survives.
* **One agreed recommendation.** For each possible common reply `x`, intersect the sets `G` of all rows that prescribe it. Call this `D(x)`. Let `h` be the **smallest number** of distinct replies whose sets `D(x)` have empty intersection. Each contains its own reply, so `h ≥ 2`. Among `n` answers, retain as possible each common reply occurring at least `n − k` times. Ambiguity needs at least `h` of them, hence `h(n − k) ≤ n`. At the largest such integer `n`, repeat each of the conflicting replies at least `n − k` times, filling spare places with any of them. All remain possible. Thus `q = k + 1 + ⌊k/(h − 1)⌋`.

**Could I build a method out of procedures that sometimes fail?** With free recommendation, allowing one wrong answer, `d+1` proposals suffice exactly when every minimal conflict has at most `d` rows. A common method throughout needs no replies. You can turn the intersection test into an operation on proposals. Each procedure stands in for a source. The one that can be wrong may vary from job to job. Even a wrong one must give a proposal. Can you perform the operation again on its own results? With free recommendation you may use any suitable result. With an agreement, a suitable result might lie outside `R`. [Build the procedure and check what it needs](https://fpf.tools/C.39:4.3.4.6).

**Can an early message reduce the count?** Now allow up to `f` unreliable sources. Every such set is possible in every row. A sender who knows only which sources are unreliable chooses one of `b ≥ 1` distinct messages before you place the requests. You receive that message reliably as your only extra clue. Agree on the code in advance. Calculate `q` above with **`k = ⌊f/b⌋`**.

If you have `b` disjoint batches of size `q`, have the sender indicate one containing at most `k` unreliable sources. Such a batch exists since `b(k + 1) > f`. Ask that batch and apply the rule for `k`. Its identity is recoverable from the requests even if the message is lost afterwards.

Why can no code do better, even with overlapping batches? Suppose each message used leads to fewer than `q` requests. For each message take an ambiguous list of that length for `k`. For each conflicting row, mark the sources replying outside its `R`. There are at most `k` of them. Could each marked set be contained in some set of unreliable sources that would prompt this message? The containing set may differ by row. If so, all those rows could still give exactly these replies. Additional unreliable sources can imitate reliable ones. So for each message there must be a marked set that rules it out whenever all members of that set are unreliable. Take the union of one such set per message. The union has size at most `bk ≤ f` and cannot be assigned any message.

Under a different agreement the same guarantee about the batch can call for a different number of requests ([§5.5](https://fpf.tools/C.29.1:5.5)).

**How many sources must be available?** The lower bound on requests holds even if there is no room for the disjoint batches. With `b = f ≥ 1`, so `k = 1`, you need exactly **`q + f − 1` available sources**. Reserve `f − 1` sources. Use one message for each of them and one for the remaining `q`. If any reserved source is reliable, the sender points to it and you ask it alone. Otherwise ask the remaining `q`. At most one of them is unreliable.

Why does one fewer fail even if you ask everyone? You would have `L + f − 1` sources. Take an ambiguous list of length `L = q − 1` for at most one unreliable source. It has at least one entry since a single reply could be unreliable in every row.

* For one message, take all sets of exactly `f` unreliable sources that would prompt it. Could these sets together include every source? If so, take one such set. Give all its `f` members the first reply on the list and give the other sources the remaining `L − 1` replies.
* Each conflicting row originally had at most one reply outside its `R`. If that was the first reply, this set explains all its copies. If it was another, some set for the same message contains that source. If every reply was permitted, any such set works. In each case any other unreliable sources can imitate reliable ones. All conflicting rows still fit the very same message and replies.
* Thus for each message at least one source belongs to none of its sets. Pick one such source per message. Since there are `f` messages, some set of exactly `f` sources contains all the picks. The sender has no message for that set. Fewer sources cannot help, since extra sources can be ignored.

Return to [§5.5](https://fpf.tools/C.29.1:5.5) to compare the number available with the number asked.

**When do I learn whom to trust?** Keep the early message. Suppose I also learn the unreliable set after the replies, in time to choose. I need at least `f + 1` available sources. Otherwise all could be unreliable. Divide `f + 1` sources as evenly as possible into `min(b, f + 1)` groups. Signal a group containing a reliable source. Ask the whole group, then take a reliable reply. This needs at most `⌈(f + 1)/b⌉ = k + 1` requests. With at most `k` per message, the union of all requests could consist entirely of unreliable sources. Even on learning their identities I could face identical replies in every case.

**What if I must never ask an unreliable source?** I need at least `f + 1` messages as well as that many sources. With fewer messages, pick one address from each nonempty batch. All those addresses could be unreliable together. No such batch would be permitted and an empty batch cannot settle the choice. With `f + 1` messages, give each of `f + 1` sources its own signal. The sender can always point to a reliable one. One request suffices.

**Return to your own decision.** Check for ambiguity using all the evidence available when you choose. Exclude batches you have no right to ask. Rebuild the rows when the instructions change. If the pool is small and `b ≠ f`, try the actual assignments by [C.39:4.3.4.1](https://fpf.tools/C.39:4.3.4.1). Recheck the count if replies can be missing or the sender has only partial information. [Library.Reference §1.1.3](https://fpf.tools/Library.Reference:1.1.3) changes just one agreement.

#### C.29.1:4.5 - Derive the consequence in the strength that survives

Take the result back to the work. If someone needs only to decide whether a limit can be met, try a bound first. For an actual plan keep enough of the construction to show how the required outcome can be achieved.

For an exact calculation, substitute the represented inputs and derive the receiving output. When returning an answer, express it in the quantity originally asked for. For a transported derivation, identify which premises and inference steps are covered. For an identity built from compositions of the compared operations, apply the comparison at each step. Equality of the source results gives equality of their images, hence the receiving identity on represented inputs. If a proof also uses order, division or an existence premise, establish how that contribution applies in the receiving account. A quantified claim depends on the cases over which it ranges.

A map that combines source cases can erase differences; equality of their images does not establish equality of the original cases. A receiving domain can contain cases outside the map's image; a result proved only for represented cases does not cover those additional cases. Use an inverse, a separate argument, or a narrower conclusion when the receiving claim requires it.

When the exact queried value is not determined, construct the values compatible with the retained information. For a represented value y, these arise from source cases satisfying F(x) = y and the stated premises. Before drawing a conclusion about an actual case, establish that at least one case fits (§4.4). If none does, revisit the record and the premises. Prove a lower bound L(y), an upper bound U(y), or another relation that holds for all those cases. The resulting interval can answer a threshold question even when it cannot identify one value.

For the threshold q ≤ b, an upper bound U(y) ≤ b establishes the threshold for every compatible case. A lower bound L(y) > b excludes it for every compatible case. When L(y) ≤ b < U(y), the enclosure alone leaves the answer open for one unspecified case. Its bounds can include unattainable values. To establish that the retained information cannot decide the threshold for that case, exhibit a compatible case meeting the limit and another exceeding it, or prove both outcomes are possible. C.16.IR applies this test to quantities inferred from readings. A single permitted case above b already refutes a guarantee that every case meets it.

Make the comparison for the required cases and times, converting the quantities to the same scale and units where needed. A bound for one sampled instant can settle the decision for that instant. To guarantee a condition throughout a period, also establish what can happen between samples.

A relaxation offers another useful transfer. Let S be the allowed source solutions, let T be receiving solutions, and suppose every solution in S has an image in T with the same cost. If the receiving account permits additional solutions, minimizing there can give a lower bound on the source minimum. When the minima exist:

~~~
min over T of receiving cost ≤ min over S of source cost.
~~~

The reason is that the receiving search includes a cost-preserving image of every source option. Maximization gives an upper bound under the analogous assumptions. An optimal receiving solution that has no source counterpart still supports the bound; it does not supply a feasible source plan. A returned plan requires an allowed source witness. If the plan must be usable in an actual operation, establish that the proposed performers can carry out its steps and handoffs with the access, capability and resources available to them. A budget decision may need less than an optimum. For minimization, any feasible source plan at or below budget establishes feasibility. A proven lower bound strictly above budget excludes every plan. If a lower bound equals the budget, establish that the source permits a plan at that cost before promising delivery. Even an infimum can be approached by feasible costs without being attained.

**How accurate must an earlier step be?** Suppose a scalar operation `h` satisfies `|h(a) − h(b)| ≤ K |a − b|` throughout the relevant range, with `K ≥ 0`. An input error of at most `ε` contributes at most `Kε` at the output. If the computed value at that input differs from the exact one there by at most `δ`, the triangle inequality gives `Kε + δ` as an output error bound.

For an output tolerance `T ≥ δ` and `K > 0`, request input error at most `(T − δ)/K`. Repeat backwards through the calculation, then check forwards that each possible input stays in the range used for its bound. If `K = 0`, the exact output is constant on that range. If `δ > T`, improving the input alone cannot make this estimate certify the tolerance. A tighter analysis might still succeed. Where errors share a cause, carry that dependence through the operations before deciding which step needs changing (B.5.MPC §4.4).

##### C.29.1:4.5.1 - How many groups do two separate reports need to prove a limit on a sum?

Suppose two specialists each report an upper bound on one contribution to a sum. Adding the bounds is safe, even if the two largest contributions cannot occur together. If the sum is too high, ask what you could establish by matching the reports to the same cases before adding. This can settle the question without improving either contribution. [Section 5.11](https://fpf.tools/C.29.1:5.11) shows how a report sufficient today can still lose what a successor needs.

**Derive the groups from the required proof.** Use a finite nonempty list covering the required cases. For each case let `a` and `b` be the two upper bounds, expressed on the same additive scale, and let `L` be the common limit. In each group we will use only the largest reported `a` and the largest reported `b`. We can choose the groups freely and the bounds remain valid under regrouping.

* How high an allowance `x` can we give the first contribution while leaving enough for the second? We need `a ≤ x` and `b ≤ L − x`. Each case therefore allows the closed interval `[a, L − b]`. If any interval is empty, even a separate report for that case fails to prove the limit from these bounds. The actual sum may still meet it (§4.5).
* A group works exactly when all its intervals contain a common point. Any such point covers the largest first bound and leaves room for the largest second bound. Conversely, if those two bounds add up to at most `L`, the largest first bound is such a point.
* Among the remaining intervals, choose the smallest right endpoint. Put every remaining case whose interval contains that point into one group. Repeat until no cases remain. Keep the interval that supplied the endpoint each time.
* Why is this enough to prove a minimum? Every interval left after a choice starts strictly to the right of that point. The intervals you kept are therefore pairwise disjoint. Each needs a different group. You constructed exactly that many.

**Return to the reports.** Both specialists must be able to justify their bounds for the same groups. For fixed reporting categories, check the intersection within each actual category. A minimum over freely chosen groups does not show that anyone can supply the grouping. A direct bound on the sum can require less reporting. If the groups guide action, also check what the performer can distinguish when deciding (C.39 §4.3.4). For a new limit or a new partner, recompute the intervals. If only group maxima survived, a split may require returning to the original work.

**Which bounds should I keep for a later calculation?** Suppose each old pair `(a,b)` still applies to its case. A later report gives upper bounds `u` and `v` applying to *all* the original cases. Take the tighter bound in each entry. Add within each row and take the largest sum. This can improve on either report alone ([FPF.Reference §16.5.5.3](https://fpf.tools/FPF.Reference:16.5.5.3)).

**To recover that bound exactly**, keep one copy of each distinct row for which no other distinct row is at least as large in both entries. A row you omit cannot give a larger sum after the update than a retained row that bounds it in both entries. In a finite list, following successive increases always reaches such a retained row.

What must any summary preserve if we may try *every* pair of real caps? The updated maximum equals `u + v` exactly when some old row reaches both caps. Neither contribution after capping can exceed its cap, and one row attains the maximum. Thus the calculation itself tells us which pairs have a row at least as high in both entries. The maximal pairs in that set are exactly the retained rows. Losing even one of them can change the result. This argument concerns what we can calculate for proposed caps. To rely on them we still have to establish them for the same cases.

**What if the only promise is to test one fixed limit `L` after either or both bounds improve?** Keep the union of the closed intervals `[L − b, a]` from the rows with `a + b > L`. Merge overlapping or touching intervals. An empty union means the old report already suffices. If `u + v ≤ L`, the new one suffices. Otherwise the revised calculation fails to prove the limit exactly when the **open** interval `(L − v, u)` meets the union.

Why? In a row, `min(a,u) + min(b,v)` is the least of `a + b`, `a + v`, `u + b` and `u + v`. It exceeds the limit only if all four sums exceed it, and then it must. For the rows and caps still in question that leaves `a > L − v` and `L − b < u`. These are precisely the conditions for intersection. At equality the upper sum can still certify the limit. [Section 5.11](https://fpf.tools/C.29.1:5.11) compares the two ways of keeping the report.

**Work back to a request.** For a proposed first cap `u`, ignore intervals starting at or above it. If none remain, the first cap already suffices with the old report. Otherwise let `r` be the largest right endpoint left. A second cap `v ≤ L − min(u,r)` suffices and any larger cap fails to certify the limit. Indeed, a larger one gives `u + v > L` and reaches into the interval ending at `r`. A smaller one or equality either keeps the two caps within the limit or misses every remaining interval. Which such pairs can the specialists substantiate together, at what cost and by when?

**Could we forget more?** For all real cap pairs the union itself is recoverable from the verdicts. If two finite unions differ, take a point in one outside the other. The other is closed, so some open interval around that point misses it. Use the right endpoint as `u` and subtract the left endpoint from `L` to get `v`. The verdicts differ. If the limit and row entries are integers and all integer cap pairs are allowed, try the open intervals between successive integers. Each stored interval has positive integer length and is the closure of the unit stretches it covers. Those tests therefore still determine the union. With restricted queries compare only the verdicts they can expose (§4.4).

**Which original rows can we drop?** Suppose we will repeat the test on just the retained rows. When the permitted questions determine the union, dropping rows preserves all verdicts exactly when the remaining intervals still cover the union. To retain as few rows as possible give each point of that union demand one and use §4.4.2. For a restricted list of questions, take each cap pair that fails to certify the limit. Mark every row whose capped sum exceeds it. Keep at least one marked row for each such pair. This suffices because deleting rows cannot turn a successful test into a failure. Losing the last witness would change a failure to a pass. If the test needs no witnesses, retain the conclusion that the limit holds throughout the permitted range. For a finite list, try subsets in order of size until one includes a witness for every failure. One row can serve several questions. Keep the scope and grounds of the original assessment. If anyone must explain a particular case, replace an invalid bound or change the limit, keep the identities and grounds that work will need. A failure to certify a limit leaves the actual sum to be investigated (§4.5).

#### C.29.1:4.6 - Return a sufficient result or repair the failed correspondence

Return the conclusion together with the assumptions that change its use. A short calculation can contain the complete transfer. When a recipient or a later use needs to recover the reasoning, preserve the source result, correspondence, comparison and conclusion in the smallest adequate form. C.29:4.4 supplies recording options when a receiving use calls for them.

If the comparison fails, use the failure to choose the next construction.

| What the comparison reveals | Useful next move |
|---|---|
| An omitted variable changes the needed answer | Find which cases with the same summary give different answers (§4.4). Try retaining a comparison that separates them, or keep the variable if that is easier. |
| The receiving operation admits a step unavailable in the source | Retain its enabling condition, restrict the receiving operation, or use the enlarged problem only for the bound it supports. |
| Two representatives give different values | Change the representation or ask for a class property, such as a minimum or interval, and establish that new property's use. |
| Agreement holds only on part of the domain | State and use that restriction if it includes the intended cases; otherwise seek another correspondence. |
| A missing source premise prevents the comparison | Recover or establish that premise before repairing the receiving calculation. |
| A sound bound is too broad for the decision | Try a direct comparison or a tighter bound from the available premises. If compatible cases give different decisions, identify the observation or source condition that could separate them. |

After a repair, repeat the affected comparison and the later steps that depend on it. Keep conclusions whose premises and correspondences remain applicable.

Stop when the exact consequence or bound answers the working question. Locating the failure can also settle an immediate choice [between summaries](https://fpf.tools/C.29.1:5.1). If the missing contribution is a physical model, a measurement relation, a numerical method or a new proof, name that contribution and return to its practice. B.5.MPC handles the wider coordination when several of those contributions must agree.

