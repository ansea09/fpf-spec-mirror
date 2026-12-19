---
chunk_kind: "child"
pattern_id: "C.29.1"
pattern_title: "Mathematical Result Transfer"
section_id: "C.29.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.1/C.29.1__005_solution.md"
commit_sha: "4d7650afcd350a22dce87d42393b9429ebf96001"
heading_path:
  - "C.29.1 — Mathematical Result Transfer"
  - "C.29.1:4 — Solution"
line_start: 75705
line_end: 76022
dependencies:
  - "A.3.3"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.MPC"
  - "C.29"
keywords:
---

### C.29.1:4 - Solution

**Recover the intended conclusion and its source → construct the correspondence → compare the relevant operations and their conditions → determine what merged cases can still answer → derive the exact or bounded consequence → return it, or repair the lost connection.**

The arrows show dependencies. An existing map or proof can supply several steps. A counterexample can send the work back to the choice of representation. A sufficient bound can end the inquiry before an exact answer is constructed.

#### C.29.1:4.1 - Recover the result and the direction in which it will be used

Start with the receiving question. Say what is to be determined and what difference the answer makes: whether another reservation is allowed, the cost of a chosen route, the least possible route cost, or a temperature bound at a specified time. These questions can concern the same objects and require different retained information.

Recover the source result together with the ingredients that produced it:

- the allowed inputs and the meaning of their quantities;
- the operations or relations used in the inference;
- the premises and operation conditions on which the conclusion depends.

Use an existing derivation when these ingredients are available. If an explanation gives only a final formula, recover the missing construction or argument through B.5:4.2 and B.5:4.3. The transfer comparison begins once the required source step is clear enough to reproduce.

Then name the direction of use. There are several common possibilities.

| Intended use | Correspondence to establish |
|---|---|
| Represent a source result in another account | Source inputs and steps have receiving counterparts, with the needed conclusion preserved. |
| Calculate in another account and answer about a source input | The receiving calculation, applied to that input's representation, returns the sought source quantity or a justified bound on it. |
| Choose a receiving solution and carry it back as an action | The selected receiving solution has an allowed source counterpart, and the returned counterpart has the claimed properties. |
| Transfer a theorem to an entire receiving domain | The theorem's premises and inference steps survive, and the domain claimed in the conclusion is covered. |

The last two uses are stronger than mapping source cases forward. Keeping the direction explicit prevents an answer about a relaxed problem from becoming an unsupported action recommendation.

#### C.29.1:4.2 - Construct the correspondence from the required distinctions

Choose a source domain X and a receiving domain Y. Construct a map F from the allowed source cases to their receiving representations. Explain its action in the working terms before relying on its notation: F(n,r) = n − r retains available stock and forgets the separate totals; a route endpoint summary forgets which route was taken.

A correspondence can use several maps. An operation may take one kind of input and return another, so its input map and output map can differ. For an operation with several inputs, establish which tuples are allowed in the source. If inputs describe constituents of one whole, ask what makes them parts of the same admissible arrangement. Map those combinations into the receiving account. Taking all combinations of the separate summaries can introduce arrangements with no source counterpart. A guarantee proved on this larger set holds on the represented subset when the property carries back. To return a feasible arrangement, recover one compatible source combination with the required properties. Where the intended account relates one case to several possible representations, use that relation explicitly. Selecting one representation for each source case defines another construction; establish that the selection supports the intended conclusion.

Construct the correspondence by asking what the receiving question needs. Identify a candidate variable, relation or operation that carries that information. Compute its value on source cases. Determine which cases it combines. Try to express the receiving operation using only what remains. If an omitted quantity still appears in the expression, see whether it cancels. If changing it can change the result while the summary stays the same, find which cases you need to distinguish (§4.4). You may be able to retain a comparison or a difference in place of the quantity itself.

For a change of coordinates, construct the inverse when the receiver needs the complete source state. For a summary, identify the source cases compatible with each receiving value. It can give the exact answer to one question while leaving other properties open. Moving from a part to its whole changes what the account describes. To compare levels of abstraction of models, fix the question and interpretation and compare the possibilities each model admits for it (B.5.MR). For the transfer of a particular conclusion, establish the direction and the property it uses.

Keep the domain visible. A division requires a nonzero denominator; a square-root substitution may impose a sign choice; a route may exist only for certain endpoints or histories. A map justified on one part of X supports conclusions on that part. A receiving value outside F(X), the set of represented source cases, needs a further argument before it is used as a source possibility.

The first result of this step is a usable correspondence with an explained meaning. It may be a formula, a small table, a diagram, or an already defined mathematical map. Its form follows the work.

#### C.29.1:4.3 - Compare performing and representing in both orders

For a source operation U and a proposed receiving operation V, carry out two constructions on the same allowed input:

1. Perform U in the source account, then represent its output.
2. Represent the source input, then perform V in the receiving account.

With input map F and output map G, the exact comparison is:

~~~
G(U(x)) = V(F(x)).
~~~

Read this as an equality of the outcomes relevant to the question. The letters can denote numbers, states, paths or other mathematical objects. For a state update with the same representation before and after, G is F. Use different maps when input and output representations differ.

Derive the equality from the definitions or use an applicable preservation theorem. Numerical examples can discover an error or make the relation understandable. For a general claim, establish the comparison throughout its declared domain. Exhaustive enumeration can establish a claim about a specified finite domain when every permitted case has been included.

Also compare where each operation is available. For a forward representation of a source operation, every source step used by the claim has a defined receiving counterpart. If the receiving account is to decide whether a source step is allowed, its answer agrees with the source condition for the represented case. If a receiving action is to be returned to the source, construct an allowed source action with the required outcome.

An equality on inputs where both sides happen to be defined leaves those availability questions open. This matters in reservations and in routes with restricted continuations.

For a sequence of operations, follow the intermediate representations. If each step has the required correspondence and passes an allowed intermediate result to the next, composing the equalities transfers the sequence. If a later operation depends on a distinction discarded earlier, the stepwise construction exposes where the summary has become insufficient.

An invertible coordinate change offers a constructive route. Given F and its inverse, define the receiving update by V = F ∘ U ∘ F⁻¹ on the represented domain. This definition yields the commuting comparison there. If V was proposed independently, compare it with this expression. A bijection between states alone does not determine whether that proposed update agrees.

The same comparison can relate transformed inputs and outputs within one model. Set V = U, choose F for the input transformation and G for the output transformation: G(U(x)) = U(F(x)) means that transforming a result agrees with applying the operation to transformed inputs. This is equivariance. Invariance of a quantity q under F means q(F(x)) = q(x). To obtain another solution of the original fixed problem by such a transformation, establish that its defining data and conditions are preserved. When the data change, carry that change into the receiving problem.

Always name the transformation whose effect is being compared. Relabelling two components can preserve a quantity which the time update changes. To establish preservation during evolution, compare q(U(x)) with q(x) for that update.

##### C.29.1:4.3.1 - Can we filter before comparing alternatives?

A service offers only alternatives that pass a test. Can you still identify **all those that pass and are undominated in the full set**?

On a finite set S keep the same strict partial order of dominance and the same test outcomes in both computations. Retain comparisons established through omitted members. Write M(S) for all maximal members and P for the passers.

* Compare first, then filter. The answer is M(S) ∩ P.
* Filter first, then compare. The answer is M(S ∩ P).

The first answer lies inside the second. Removing failures cannot displace a surviving maximal member. Could it promote a passing alternative? **The answers agree exactly when every passing alternative dominated in S has a passing dominator in S.** Otherwise filtering first promotes one whose every dominator failed. When the condition holds, every maximal member among the passers is already maximal in S. Each other passer has one of these above it (C.29.PO §4.2.1).

**Future sets.** Fix outcomes and comparisons, including incomparability. The answers agree on every subset exactly when every dominator of a passer passes too. Try a passer and one failing dominator alone. Only filtering first returns the passer. In C.18 §4.4.3 admit all inputs, let G keep the passers and F take all maximal members in the same order at both stages. Each output needs one input, so pairs suffice.

If only certain sets can occur, the pair alone may be impossible. If the other members affect verdicts or comparisons, use those for each permitted set. In both cases establish the condition for each such set and check that the service preserves the verdicts and comparisons among its returns.

For example, each of three revisions supersedes all earlier ones. Only the first and third pass. Both methods return the third. When only the first two existed, filtering first would have kept the first. Comparing first would have left none after filtering.

**What must the service supply?** The complete M(S ∩ P) suffices if each entry says whether anything in S dominates it. Remove every entry so marked. The inclusion above guarantees completeness.

**Revising the test.** Hold S and its order fixed. If all of S still counts as rivals, apply a stricter test directly to the old answer M(S) ∩ P whenever its entries supply enough evidence. Admitting former failures may require retrieving them.

If **only the remaining passers** count as rivals, a former loser can return (C.18 §4.4.1). Suppose the developer knows the old passers and can request the maximal members of any subset by name. This reveals their whole order. Request each pair. A sole survivor dominates the other. Two survivors are incomparable. Conversely, the order suffices for every such request and may be recoverable from other records. For a narrower family of tests use §4.4 to find what the answers require.

#### C.29.1:4.4 - Determine whether a merged representation defines the answer

Suppose the source question has answer q(x), and you want a receiving function g with:

~~~
q(x) = g(F(x)).
~~~

Such a g is well-defined on F(X) exactly when all allowed source cases having the same representation give the same answer:

~~~
F(x₁) = F(x₂)  implies  q(x₁) = q(x₂).
~~~

If g exists, both source answers equal g of the same receiving value. Conversely, if the source answer is the same for every case represented by y, define g(y) to be that common answer. Choosing another representative then changes nothing.

First try to express q in terms of the retained variables. If the unwanted variables disappear, the expression gives you g. Otherwise try to find two allowed cases with the same summary and different answers. One such pair rules out g. Ruling out all such pairs proves that g exists. A partial search that finds none leaves the question open.

**What extra information would suffice?** Within each summary value, separate the cases by their answers to q. Cases with different answers must be distinguishable. Those with the same answer may stay together. A yes or no question needs at most two groups. What fact would separate them?

If the inputs are still available, try keeping the answer itself. With only traces left, take two plausible histories giving different answers. Who could have observed or recorded the difference? For an actual finding, require at least one compatible history and agreement among all that fit. For a guarantee, check every possible finding, including silence if a reading can be missing.

**Which readings should I keep?** Can two cases with the same summary and different answers also give the same extra evidence? If so, revise the evidence or limit the claim. Check feasible combinations. Two readings together can distinguish cases neither separates alone ([SIE.5 §4.1.1](https://fpf.tools/SIE.5:4.1.1)).

**What if the recipient chooses the test later?** List the possible rows of answers for one item, one column per yes or no test. Suppose the recipient gets only your mark and a request for any one of these *m* answers. You need as many marks as distinct rows. Any two differ on a possible request. A row identifier and the shared table suffice.

**How many tests to find the mark?** Suppose you can learn one entry at a time. Each test is reliable, costs one unit and leaves the item unchanged. Choose the next test using the answers so far. For example, each task below needs *m* + 1 marks.

- Test one quantity against *m* distinct upper limits. All *m* + 1 ranges occur. Ask at a limit halving the remaining ranges, rounding up if needed. At worst this takes `⌈log₂(m + 1)⌉` tests. No shallower tree suffices since depth *d* distinguishes at most 2ᵈ rows.
- At most one test passes. Each can pass alone and all can fail. On the all-fail row you must ask all *m* questions. Any omitted test could be the only pass.

**What if only some answers matter?** In a finite table fix which columns you can test and which you must answer. Let *S* be all rows consistent with observations. If none fit, revisit the table or observations. Let *D(S)* be the minimum worst-case number of further tests. Then `D(S) = 0` if all rows in *S* agree on every required column. To recover the full row, require them all. Otherwise

`D(S) = 1 + minⱼ max(D(Sⱼ₀), D(Sⱼ₁))`.

Try the available columns *j* splitting *S* by answer into nonempty Sⱼ₀ and Sⱼ₁. If none splits it, the task is impossible (`D = ∞`). Any useful first test leaves one of the two subproblems. Choosing the best split and continuing optimally attains the bound. Finding the best order can itself be expensive. A new means of observation can change the splits.

**Which earlier trials would settle a new choice?** Now take the possible fixed rules as rows, cases as columns and yes or no decisions as entries. To guarantee the answers in advance, choose trials separating every pair of rules that disagree on a required case. Otherwise the same trial results allow different decisions there. If the trials separate every such pair, all rules fitting the observations agree on the required decisions. To find who chose the rule, trace the selection itself (A.6.RCD §4.5a).

**What could I leave out because I will learn something later?** Now a later report can rule out some possibilities. I can make one mark based only on what I observe now. I must answer exactly from the mark and report. I know the finite table of possible observations, reports and required answers. Include silence if possible. Neither my actions nor the mark affect the report or required answer.

1. Would keeping the full observation suffice? If the same observation and report allow different answers, no mark can work.
2. Take two observations. Could the **same later report** accompany either and require different answers? If so, separate them now. Find all such pairs.
3. Give the observations marks that separate every such pair. To read back, use any row matching the mark and report. Steps 1 and 2 exclude disagreement. If no row fits, check the record and assumptions.

Join observations that step 2 separates by an edge. Valid marks are exactly **proper colourings** of this graph. With freely assignable marks the minimum number is the chromatic number. A colouring establishes an upper bound. A lower bound must exclude every smaller colouring. For example, five pairwise adjacent observations need five different marks.

For a worked example with a later source note see [NOT.5:4.5](https://fpf.tools/NOT.5:4.5). If your next action affects which report you get, try the comparison under each available action ([C.39:4.3.4.1](https://fpf.tools/C.39:4.3.4.1)). If several answers are acceptable, take each possible combination of mark and report. Find an answer that works for all the rows that fit both. With the same mark, a different report can call for a different answer ([MATH.2:4.3.1](https://fpf.tools/MATH.2:4.3.1)).

**What if you have to update the summary?** Take two cases with the same summary. After the same operation, allowed in both cases, do they still give the same summary? If you have to report which operations are available, check that these agree too. For a prediction several steps ahead, check which results can follow from each starting case.

**Which distinctions will matter later?** Try a sequence of operations allowed in both cases. Could the answer you need at some point differ even though you have received exactly the same information along the way? To guarantee the right answer in both cases you would have to distinguish them at the start. A fresh observation that reliably tells the cases apart in time can change what you need to retain.

If you have to decide whether the next operation is allowed, a difference in availability matters. If you only record the effects of operations already performed, it may be harmless. [MATH.2 §4.3.1](https://fpf.tools/MATH.2:4.3.1) shows how to find the smallest number of groups of states you need to distinguish for the following task. You learn the starting state, which can be any state in the model. From then on you learn only the names of the operations performed. **At the start and after every step**, you must answer the specified questions exactly and report which operations are available. The sets of states and operations are finite. Each available operation takes the current state to a single next state.

**Can I write the next note from the one I kept?** I may be working alone, replacing a note each time I learn something. If I design each note from the full history, my second design can require something I have already erased.

Ask what you must still be able to do after erasing the earlier note. Imagine making a table with one row for each possible beginning and a column for each way the input could continue. Enter the required final answer in each cell. With a complete table, a row is an instruction for answering from the remaining inputs. Give identical rows the same mark. When the next input arrives, keep only the columns starting with it. Drop that input from the column headings. The answers that remain form a row in the next table. Use the mark for that row. You need never recover the earlier inputs.

**Example of two limits that cannot be met together.** A tester learns the product version, then the test mode, then the reading. At each of the two breaks the tester can keep just one mark, chosen from a limited set. At the second break it replaces the first. The rule is known throughout. The tester must return the specified code after the reading. A dash means the combination cannot occur.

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

**How to design all the updates together.** Use the following finite test for a known number of inputs in a fixed order. Each input has finitely many values. Which sequences are possible is known and independent of your actions. Each possible sequence requires one exact final answer. At each step you know the step, the previous mark and the new input. You can use any deterministic rule based on them.

1. List the full input sequences. For each impossible sequence temporarily enter any answer from the finite answer set. Leave the required answers intact. Treat an unobserved combination as possible unless you have grounds for excluding it.
2. At every break form the rows described above from **that same completed table**. Include every beginning, even one that cannot occur. Count the distinct rows at each break.
3. If all counts fit, use those rows to construct the updates. Otherwise try another filling. To rule out the proposed limits, exclude every filling.

Why does this settle the question? For a completed table, different rows give different answers on some common continuation, so they require different marks. Conversely the row update attains all the counts together. Any working rules can be extended arbitrarily to inputs they never encounter. Running those rules on every full sequence gives one of the fillings in step 1. Two beginnings with the same mark must then give the same answers on all continuations. So some filling must fit if the rules exist.

To compare allocations of memory, keep the counts for each filling as a list in the order of the breaks. Cross out a list when another needs no more marks at any break and fewer at some break. In the example this leaves two choices, (2, 3) and (3, 2). The cost of making an update may also matter. These counts tell you only what must fit between updates.

For one break this recovers the colouring test. Within each colour, fill the blanks alike wherever no answer was required, using the required answer of another row of that colour whenever one exists in the column. For several breaks the best fillings chosen separately may disagree. If you also have to report what can happen next, include that demand before merging rows.

**What if you can choose any one acceptable action?** For a reachable summary y, take the source cases compatible with y and consider the actions allowed and sufficient in each. To return one action with a guarantee on y, choose one the recipient can carry out successfully in every such case. The complete sets of acceptable actions may differ. Even if every pair of cases shares some action, the whole group may have none in common. If the work permits a decision after further information arrives, construct the rule at that later decision point using what its performer can then know and do. MMP.8:4.2–4.3 develops that formulation. When only the mathematical existence of a choice was asked for, the corresponding existence argument can suffice.

Distinguish defining a value on a merged class from changing the question. “The cost of this route” requires the chosen route's cost. “The least cost among these routes” combines several costs by taking a minimum. The second is a new, potentially useful function; it does not make the first independent of its representative.

##### C.29.1:4.4.1 - Which groups should we count to test a later threshold?

Which group totals let you judge later whether enough cases succeeded? List the cases covered by each question and the threshold it sets. Identifying a particular failure may require more.

Fix a complete finite population and known group memberships. Each case succeeds or fails once in any combination. Before seeing outcomes, choose which groups to report. Each report counts successes. For every target group and its given threshold (one to the group size), we want the correct verdict from **every possible report**.

**If each case contributes to one group**, start with a single group. For each target, split each current group that straddles its boundary into members inside and outside. Each target is now a union of whole groups. Add their counts.

Could you merge two groups separated this way? Pick two cases the merger would join across a target boundary. Set the other target cases one success short of the threshold. Let just one of the chosen pair succeed. Swap their outcomes. Every reported count stays fixed while the verdict changes. Every partition mixing such cases admits this swap. Cases left together face identical target questions.

**When a case can contribute to several groups**, try counting successes directly for each target. This can save counters when many combinations of group memberships occur. Check again if someone later combines two targets.

**Example of what overlapping counts can lose.** A test service keeps the overall count of passes and separate counts for night tests and weekend tests. There is one afternoon test and one night test on a weekday, and one of each on the weekend. These three totals let the developer check any minimum pass count for all tests, for night tests or for weekend tests. A partition for those questions would need four groups. Can the next developer apply a rule requiring at least two passes among tests run at night or on a weekend, counting each test once?

| Which tests passed? | All passes | Night passes | Weekend passes | Passes at night or on a weekend |
| --- | ---: | ---: | ---: | ---: |
| Weekday afternoon and weekend night | 2 | 1 | 1 | 1 |
| Weekday night and weekend afternoon | 2 | 1 | 1 | 2 |

The last column shows the answer sought. The service reports only the three counts in the middle. For the three tests in the target group we can always tell whether at least one passed. Check whether the night count or the weekend count is positive. We can also tell whether all three passed. Both the night and weekend counts must then be two, and that suffices. A threshold of two is the one we can miss. If we count passes on weekend nights as well, we can add the night and weekend counts and subtract that overlap once.

**How to find the thresholds at risk with any proposed totals.** Try exchanging which cases succeed while keeping all the reports unchanged. A single swap can miss a loss like the one above.

1. Give each case one of three marks, A, B or blank. Keep markings for which each reported group has as many A as B. Compare a history where all the A cases succeed and all the B cases fail with one where those outcomes are reversed. Every reported total stays the same. The blank cases keep their outcomes.
2. Count A and B in the target group of size `k`. Skip ties. Name the larger count `a` and the smaller `b`, exchanging the letters if necessary.
3. This exchange can reverse the verdict “at least `h` successes” exactly when `b < h ≤ k − b`. For a counterexample stop at one such marking. For a guarantee rule out all such markings. For a small population you can try every combination of marks.

**Why this works.** Place the same `x` successes among the blank target cases on both sides. The two target counts are `a + x` and `b + x`. There are `k − a − b` blank target cases. The lower count cannot fall below `b`, and the higher cannot exceed `k − b`. For any threshold in the stated range choose `x = max(0, h − a)`. If `h ≤ a`, this takes no blanks. Otherwise `h − a` fits among the blanks because `h ≤ k − b`. The larger count reaches the threshold and the smaller falls short. Conversely, take any two histories with the same reports. Mark as A the cases that succeed only in the first and as B those that succeed only in the second. Each reported group must balance. If the verdict differs, the test will find a marking that explains why.

**Use the failure to design the record.** Find a group you can observe that contains unequal numbers of A and B. Adding that count defeats this exchange. Try the other exchanges too. If you can replace a count, recheck the questions it served. Compare the work of updating several counts with keeping one count per part of the partition. The fewest groups in a partition need not give the cheapest arrangement.

**For a report you already have**, look for one history that fits the totals and all other known facts. If none fits, check the data and assumptions. Otherwise try to reverse its verdict while keeping those facts fixed (§4.5). Even a design without a guarantee can settle today’s decision.

**For a guarantee when outcomes constrain one another**, check every report that can occur. Equivalently, rule out every pair of allowed histories with identical reports and opposite verdicts. In either task, if you use the marks, consider every balanced marking and all compatible ways to fill in the blank cases, including those outside the target. Give each blank case the same outcome in both histories. The choice of `x` in the proof supplies one witness under unrestricted outcomes. The constraints or actual totals may require a different `x`.

Both checks assume you know which cases the report must cover. F.12 §6.1 shows how to investigate a change in what you can observe. When eligibility is uncertain, follow each unresolved fact into both the count of successes and the population size (F.12 §6.2).

##### C.29.1:4.4.2 - How far should I count if results can be withdrawn?

Group trials with known outcomes by their full feature combinations. After up to `k` individual withdrawals someone may choose any union of groups and ask if at least `h` successes remain, for any integer from 1 to `H`. Nothing else changes.

**Notices report actual losses by group.** For `nᵢ` distinct successes in group `i`, record `cᵢ = min(nᵢ, H + k)`. After `dᵢ` distinct successes are lost from each group the selected groups `S` pass exactly when `Σᵢ∈S (cᵢ − dᵢ) ≥ h`. Either the sum is exact or one capped group still supplies at least `H`.

After `D` withdrawals overall, shorten each entry to `min(cᵢ − dᵢ, H + k − D)`. Recounting with the remaining allowance gives the same result since `dᵢ ≤ D`. For example, with thresholds up to two and one possible withdrawal, record zero, one, two or “three or more”. After the withdrawal stop at two everywhere.

Why distinguish all these counts? Consider `a < b` successes in one group with `a < H + k`. If `a < H`, ask for `a + 1` in that group alone. Otherwise withdraw `a − H + 1` successes there in both histories. Only the second still meets `H`. This requires those questions and identical notices to be possible.

**Notices name only withdrawn IDs.** Fix the union of groups and threshold `h`. Then counts below `h` always fail and those from `h + k` up always pass. In between, distinguish the exact qualifying ID sets if any sequence of up to `k` distinct IDs can be named. Withdraw enough from the smaller set to leave `h − 1`. A larger set still passes. For unequal sets of equal size start with an ID unique to the first and leave `h − 1` there. At least one withdrawal misses the second.

Include the cost of matching IDs to contributions when reporting group losses.

**Can a whole source withdraw?** For a fixed test with one source per success, group the `n` successes by source. If losses remove up to `k` arbitrary sources in full, subtract the `k` largest groups from `n` to get the guaranteed count (pad with zeros). Losing a larger group instead of a smaller one leaves less.

For later queries on feature groups, count up to `H` per source within each group. Cross out named sources. Each remaining count is exact or already meets `H`.

**Must you produce the evidence?** Fix the test again. Source `i` supplied `bᵢ` qualifying records. After notice you must produce any `h ≥ 1` distinct survivors. How few records can you keep? First check that the full collection guarantees `h`. Then try a cap of one per source, then two, and so on. At the first cap `t` with `Σᵢ min(bᵢ, t) ≥ h + k·t`, keep exactly `h + k·t` within the cap. At most `k·t` can go. For example, to show two after losing one source, take one from each of three sources. With only two sources you need two from each.

Why is this shortest? Sort any adequate selection by decreasing group size. Let `s` be the size of group `k + 1`. Losing the largest `k` must leave at least `h`. Trimming those `k` to `s` therefore leaves at least `h + k·s` before losses. Thus `s` passes the test, `s ≥ t` and no shorter list suffices.

For a proposed selection `S`, require `min_E |S ∖ L(E)| ≥ h` over allowed events or combinations `E`. Use the actual loss `L(E)`. If it is the union of individual losses, count overlaps once (C.18 §4.4.1). The cap proof assumes disjoint source groups.

**When can I stop testing a rejected proposal?** All rules must pass. A revision can only drop named rules. Each retained rule keeps its verdict. Apply the ID test to violations with `h = 1`. The proposal passes exactly when the withdrawals include every failed rule, even if one report lists several.

If any set of up to `k` rules can go, stop at `k + 1` distinct failures. With fewer, keep their IDs once the rest pass. Stopping at one can leave tomorrow’s verdict open.

**Must some rules go together?** Keep only permitted revisions dropping all failures found so far. If none remain, stop. Test only unchecked rules some remaining revision keeps. When no such rule remains, every remaining revision admits the proposal. Explaining all failures can require more tests.

#### C.29.1:4.5 - Derive the consequence in the strength that survives

Derive the receiving consequence from the comparison.

For an exact calculation, substitute the represented inputs and derive the receiving output. When returning an answer, express it in the quantity originally asked for. For a transported derivation, identify which premises and inference steps are covered. For example, an identity built from compositions of the compared operations gives the corresponding receiving identity on represented inputs. If a proof also uses order, division or an existence premise, establish how that contribution applies in the receiving account. A quantified claim depends on the cases over which it ranges.

A map that combines source cases can erase differences; equality of their images does not establish equality of the original cases. A receiving domain can contain cases outside the map's image; a result proved only for represented cases does not cover those additional cases. Use an inverse, a separate argument, or a narrower conclusion when the receiving claim requires it.

When the exact queried value is not determined, construct the values compatible with the retained information. For a represented value y, these arise from source cases satisfying F(x) = y and the stated premises. Prove a lower bound L(y), an upper bound U(y), or another relation that holds for all those cases. The resulting interval can answer a threshold question even when it cannot identify one value.

For the threshold q ≤ b, an upper bound U(y) ≤ b establishes the threshold for every compatible case. A lower bound L(y) > b excludes it for every compatible case. When L(y) ≤ b < U(y), the enclosure alone leaves the answer open for one unspecified case. Its bounds can include unattainable values. To establish that the retained information cannot decide the threshold for that case, exhibit a compatible case meeting the limit and another exceeding it, or prove both outcomes are possible. C.16.IR applies this test to quantities inferred from readings. A single permitted case above b already refutes a guarantee that every case meets it.

Preserve the domain, units and relevant time of the comparison. A bound for one sampled instant can settle the decision for that instant. To guarantee a condition throughout a period, also establish what can happen between samples.

A relaxation offers another useful transfer. Let S be the allowed source solutions, let T be receiving solutions, and suppose every solution in S has an image in T with the same cost. If the receiving account permits additional solutions, minimizing there can give a lower bound on the source minimum. When the minima exist:

~~~
min over T of receiving cost ≤ min over S of source cost.
~~~

The reason is that the receiving search includes a cost-preserving image of every source option. Maximization gives an upper bound under the analogous assumptions. An optimal receiving solution that has no source counterpart still supports the bound; it does not supply a feasible source plan. A returned plan requires an allowed source witness. If the plan must be usable in an actual operation, establish that the proposed performers can carry out its steps and handoffs with the access, capability and resources available to them. A budget decision may need less than an optimum. For minimization, any feasible source plan at or below budget establishes feasibility. A proven lower bound strictly above budget excludes every plan. If a lower bound equals the budget, establish that the source permits a plan at that cost before promising delivery. Even an infimum can be approached by feasible costs without being attained.

Where the comparison is approximate, derive the error relation for the needed operation and propagate it through later steps. For example, if a later scalar operation h satisfies |h(a) − h(b)| ≤ K|a − b|, with K ≥ 0, on the relevant interval, an input error at most ε contributes at most Kε at its output. Any additional error introduced by computing h is added to that contribution. Adding the errors of successive steps without accounting for amplification can understate the final error.

##### C.29.1:4.5.1 - How many groups do two separate reports need to prove a limit on a sum?

Suppose two specialists each report an upper bound on one contribution to a sum. Adding the bounds is safe, even if the two largest contributions cannot occur together. If the sum is too high, ask what you could establish by matching the reports to the same cases before adding. This can settle the question without improving either contribution.

For example, two successive operations must finish within 10 minutes. For one kind of job the operations take at most 7 and 2 minutes respectively. For another the bounds are 3 and 6. With no further delay, each kind permits a proof of completion within 9 minutes. Using just the two overall bounds gives 13. Could both teams make a single division of the ten minutes that their bounds justify? To cover the first reported bound we must allow the first team at least 7 minutes on the first kind of job. On the second kind we can allow it at most 4. For this proof we must keep the two kinds separate. The teams may already work fast enough without consulting a label.

**Derive the groups from the required proof.** Use a finite list covering the required cases. For each case let `a` and `b` be the two upper bounds, expressed on the same additive scale, and let `L` be the common limit. In each group we will use only the largest reported `a` and the largest reported `b`. We can choose the groups freely and the bounds remain valid under regrouping.

* How high an allowance `x` can we give the first contribution while leaving enough for the second? We need `a ≤ x` and `b ≤ L − x`. Each case therefore allows the closed interval `[a, L − b]`. If any interval is empty, even a separate report for that case fails to prove the limit from these bounds. The actual sum may still meet it (§4.5).
* A group works exactly when all its intervals contain a common point. Any such point covers the largest first bound and leaves room for the largest second bound. Conversely, if those two bounds add up to at most `L`, the largest first bound is such a point.
* Among the remaining intervals, choose the smallest right endpoint. Put every remaining case whose interval contains that point into one group. Repeat until no cases remain. Keep the interval that supplied the endpoint each time.
* Why is this enough to prove a minimum? Every interval left after a choice starts strictly to the right of that point. The intervals you kept are therefore pairwise disjoint. Each needs a different group. You constructed exactly that many.

**Return to the reports.** Both specialists must be able to justify their bounds for the same groups. For fixed reporting categories, check the intersection within each actual category. A minimum over freely chosen groups does not show that anyone can supply the grouping. A direct bound on the sum can require less reporting. If the groups guide action, also check what the performer can distinguish when deciding (C.39 §4.3.4). For a new limit or a new partner, recompute the intervals. If only group maxima survived, a split may require returning to the original work.

**Which bounds should I keep for a later calculation?** Suppose a later report can tighten each contribution across *all* the original cases. It gives upper bounds `u` and `v`, one for each contribution. Each old pair `(a, b)` still applies to its case. Update it to `(min(a, u), min(b, v))`. Add within each row and take the largest sum. This can beat using only the new report (FPF.Reference §16.5.5).

If you need to reproduce that calculation for any later pair of limits, keep one copy of each distinct row for which no other distinct row is at least as large in both entries. A row you omit cannot give a larger sum after the update than a retained row that bounds it in both entries. In a finite list, following successive increases always reaches such a retained row.

Could you keep fewer original rows? For any retained row, try its own two entries as the later limits. It gives their full sum. Every other distinct row falls short in at least one entry and the other is capped. Omitting this row would change the calculated bound. This proves necessity among subsets of rows when every such query is allowed and the exact result of the calculation is wanted. A single threshold test may need less. If someone must explain a particular case or a later change can invalidate a row, keep the identities and grounds needed for that work.

For example, add a third kind of job with bounds (4, 4) to the example above. It can share a group with (3, 6) for the ten-minute proof. Saving only that group's maxima gives (4, 6). Later bounds of 4 and 6 for every job give updated upper sums of 6, 9 and 8 minutes respectively. With the other group holding (7, 2) alone, the grouped calculation still gives 10. Keeping just enough for today's proof can prevent tomorrow's comparison against nine minutes.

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

Stop when the exact consequence or bound answers the working question. A located failure can also settle the immediate question: “This summary cannot determine availability; retain reserved stock or use available stock.” If the missing contribution is a physical model, a measurement relation, a numerical method or a new proof, name that contribution and return to its practice. B.5.MPC handles the wider coordination when several of those contributions must agree.

