---
chunk_kind: "child"
pattern_id: "C.29.2"
pattern_title: "Computational Formulation"
section_id: "C.29.2:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.2/C.29.2__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.29.2 — Computational Formulation"
  - "C.29.2:4 — Solution"
line_start: 81717
line_end: 81809
dependencies:
  - "A.10"
  - "A.3.1"
  - "A.3.3"
  - "A.6.1"
  - "A.6.3.RT"
  - "B.1.5"
  - "B.1.6"
  - "B.3"
  - "B.5"
  - "C.16"
  - "C.2.1"
  - "C.29.1"
  - "C.29.3"
  - "C.39"
  - "C.40"
keywords:
---

### C.29.2:4 - Solution

Establish how the computation obtains the requested result and why that result has the required meaning. Read the following steps as connected work with returns: an unaffordable state, an unavailable operation or a failed argument can change an earlier choice. Begin with any contribution already available.

#### C.29.2:4.1 - Specify the answer before selecting its representation

Locate the step that needs the answer, starting from the request if there is one. Work back from that step and any applicable acceptance rule to the properties the output needs. Where possible, try varying one output value. If the recipient can use one but must reject the other, express the reason in terms of the inputs and output. Check the task for the full range of inputs, the operations it permits and what else the recipient must receive, such as grounds for rejecting a candidate. This gives you a test for a proposed answer. You still need a way to obtain one.

* **Value, bound or witness.** Work back from a result you could recognise to an operation that could produce it (§4.3). For a finite search, establish that the candidates cover the allowed possibilities and test each as needed (§4.5). If you also owe a negative verdict, show how to rule out all candidates. A search can find a witness whenever one exists yet run forever when none does.
* **Approximation.** Bound the error in the requested quantity. For absolute error use `|y_hat - y| <= epsilon`. Relative error needs care near zero. A small residual in another equation or a favorable average can leave this error open.
* **Distribution, samples or statistic.** Specify the random quantities and event behind a probability guarantee. For distributional accuracy, name the events, statistics or distance. Obtain a sampler for draws. To infer a population quantity from a sample average, justify the connection. Price the construction actually needed.
* **Continuing response.** Follow the arrival of each input to the performer who must respond. At each choice use only what that performer can then know. Try two later requests to find a conflict. For a guarantee, keep one response for each group of histories the performer cannot yet distinguish. Check that every possible next request still admits a timely response on the information then available. Continue that check at each choice (C.29.3 §4.3).

If the computation must give one exact value from the representation alone, inputs sharing it must require the same value. When any satisfactory witness will do, one common witness can suffice. Show how to obtain the acceptable answer. Restore a missing distinction, change representation or agree on narrower scope (C.29.1).

#### C.29.2:4.2 - Choose represented state and operations together

Choose state and operations together. An integer, interval and symbolic expression for one quantity support different next moves.

* **State.** Trace the first operation from the input and the next one from its result. Include the position in the instructions and any temporary values still needed. Give each stored value an initial meaning and show how the operation updates it. Try changing the history without changing what the computation has stored. Continue both histories with the same input. If they require different responses, work back to where the information first became available and arrange to retain or recover it (A.3.3).
* **Operations.** State what each elementary operation means. Exact addition or wraparound? Compare rationals or rounded readings? Include implementation conditions and cost when consequential.
* **Equations and constraints.** Mark what is given, what you can choose and which results must follow. To reverse the question, release the value that is now to be found. Keep independent constraints on it. Isolate an unknown where the relation and its domain allow it. Substitute into the remaining relations and retain the reconstruction rule. Where several values fit, carry every branch needed by the question. Solve the coupled remainder together. Derive consistent initial values from the constraints. A solver’s starting guess supplies no extra condition. Choose the numerical procedure and its accuracy separately.

**How can I give the executor another operation?** Try making the part that varies an input. List the elementary operations the executor already performs. Give each a distinct instruction and specify its operands. To implement a sequence, keep the current values and the position of the next instruction. Apply its operation, update those values and advance the position. Check which expressions the executor can distinguish and how it interprets them (A.6.3.RT §4.1). For a device, establish which inputs, changes and readings it permits (C.29.3). If every sequence misses a required effect, changing the instruction names cannot supply it.

#### C.29.2:4.3 - Obtain the computational construction

Look first for an applicable calculation. Follow a solved instance or a library call back to the inputs, steps and assumptions it needs (B.5). If you have only a specification, try expressing the required output using operations you already have. Work back from one such operation to its inputs until you can obtain them or locate the missing operation. Check executability and interpretation, including the inputs, guarantees and failures of libraries and solvers.

**Can we test the result without computing it in full?** [Work back through the calculation](https://fpf.tools/C.39:4.3.4.4). Write the test on the output first. For a terminating deterministic step `f`, replace the output in the test `Q` by the expression that computes it from the input `x`. Try simplifying the resulting test `Q(f(x))`. Check that the arithmetic and domain justify the simplification. Without simplification the substitution may save no work. Compare the exact test with the approximation in §5.2. For repeated use, compare preparing a test for many inputs with preparing a state that can answer many tests.

For a longer computation, ask what the next step could require from each earlier result. Try retaining just those answers. Can you also update them from what you kept (§4.2 and [C.29.1 §4.4](https://fpf.tools/C.29.1:4.4))? If every available operation preserves a restriction the result must break, work back from the required change and forward from the effects you can produce ([C.39.INV §§4.1–4.4](https://fpf.tools/C.39.INV:4)). Try changing what is represented so an available operation has the required effect. Check the return to the original question. Specify a missing contribution by inputs, available operations, required result and constraints (C.39). To vary a construction or design a search, use C.40. When changing the representation (§5.3), specify how to update it and recover the required output. Bound the error and peak storage, including conversions ([two directions](https://fpf.tools/Library.Reference:7.3.3.3)).

##### C.29.2:4.3.1 - When does capacity tell me every attainable amount?

Which targets can I reach, and how? Take a finite list of independently optional increments, each a positive integer in one exact unit. Each may be used once. A whole lot that can be taken or left contributes one such increment. Start with zero. An increment of size w leaves every old sum available and adds a copy of those sums shifted by w. These are all the choices.

**Try one interval first.** Sort the increments in increasing order, keeping ties. Initially P = 0. Suppose we have reached every integer from 0 through P, the sum so far. If `w ≤ P + 1`, the shifted interval starts at or before the next integer. Increase P by w. At the first failure, P + 1 is impossible. The preceding increments fall short and each remaining one is larger. Passing every step therefore justifies keeping capacity alone for possible totals. To construct a selection for any such target, work backwards through the list. Take the last increment if the target exceeds the sum before it. Subtract what you took and repeat. The interval argument ensures the remainder fits at each step.

**If there are gaps**, a failed scan can still settle a small target. For requests up to a nonnegative integer T, start with just entry 0 marked in a table from 0 to T. For each increment w visit t from T down to w. Mark t if `t − w` is marked. Keep existing marks. Going down reads the old table, so an increment cannot be used twice. To name a selection, record the increment’s index when each sum is first reached and follow the subtractions back to zero. The recorded increments then come from successively earlier steps.

**If the value of a selection matters**, assign a score v to each increment w. For additive scores keep the best score D(t) at each attainable sum. Initially only D(0) = 0 is available. In the same descending order take the better of

`D(t)   and   D(t − w) + v`

among available candidates. The two cases again exhaust the choices. Earlier choices with the same sum can use the same remaining increments. For the optimum value, keep just the best score. If all optimal selections are due, preserve or reconstruct all ties. If neither exists leave t unavailable. Keep a negative score if it is the best attainable. For a minimum take the smaller. With just group subtotals S and a score c per unit in that group, take the best of `D(t − x) + c·x` over feasible x in S using the table **before** this group. To return an optimizing selection retain the choices by stage or recompute them. A later improvement can overwrite a predecessor. With group tables this recovers group amounts. To identify the increments, keep a witness for each amount you need or arrange access to the lists (C.29.3:4.3.1).

**Price the alternatives.** The scan takes linear work after sorting. Allow T + 1 entries and at most n(T + 1) updates for n increments. When processing whole groups, allow two such tables and up to T + 1 visits per listed group value. Allow space for the input and any reconstruction. Count the bits for indices and signed scores. The table grows with the amount, which can be enormous even for a short list. An index of possible totals can cost more than the original list. For repeated use compare preparing it once with recomputing from that list. Try the capacity bound first if it can settle the decision (C.29.1:4.5).

#### C.29.2:4.4 - Explain the result and progress

Trace a particular input when its result is wanted or the state, order or output meaning is unclear. For a whole class derive the result from the operations.

* For a loop, try describing the answer for the part already processed. For a running count this can be “after reading the first `j` items, `s` counts the successes among them”. Both numbers may change. Check the statement before the first iteration. Assume it holds at the start of an iteration and show why it holds again when that iteration ends. Such a statement is a **loop invariant**. Derive the answer from it and the exit condition. If that leaves something missing, try including the missing relation and check the stronger statement from the start. Show separately why exit occurs, for example by a decreasing nonnegative integer. For recursion explain the base, smaller calls and combination of answers.
* For a finite composition substitution may suffice. For randomization give the probability argument. Work back from the error you need to avoid. For a guarantee about absolute error, one available argument uses its square. Whenever the error magnitude reaches a positive tolerance, the squared error is at least the tolerance squared. Elsewhere it is nonnegative. Divide an upper bound on the expected squared error by the tolerance squared to bound the probability of that event. How large a sample would make this fraction small enough? For a fixed positive number of independent readings with the same mean and finite variances, add their variances and divide by the square of the count to get the variance of the average. This is the expected squared error in estimating their common mean. If `V` is a finite upper bound on each variance, their sum is at most the count times `V`, so the expected squared error is at most `V` divided by the count. For equal variances, taking `V` equal to that variance gives equality. To keep the probability of reaching the tolerance at most `α > 0`, divide `V` by the product of `α` and the squared tolerance. Round the sample count up and use at least one reading. Recheck it if readings share a source of error, the quantity to estimate differs from their mean or the stopping rule depends on the readings (§5.5).
* For a continuing interaction, identify the responses due on particular occasions and what has to hold throughout. Check each that applies, including the intervening states where they matter. Show what lets the next step take place.

A trace covers that case. Tests can expose failures or support empirical findings. For a device or finite precision arithmetic, check how far the exact argument carries (§4.5 and C.29.3).

#### C.29.2:4.5 - Resolve accuracy and computational limits that affect the use

What operations can the recipient perform on the actual input? A finite string, a service answering questions and a sequence of approximations can represent the same value with different consequences.

**Can finer readings settle the comparison?** To decide `x ≤ c` for a rational limit *c*, obtain certified bounds `l ≤ x ≤ u`. Accept when `u ≤ c`, reject when `l > c`. Otherwise tighten the bounds, compare directly or reformulate (§5.2). If the distance from *x* to *c* is known to be at least *δ > 0*, an interval narrower than *δ* suffices. Establish what it costs to get one.

Work back from the required accuracy through output conversion, arithmetic, approximation and inputs ([C.29.1 §4.5](https://fpf.tools/C.29.1:4.5)). For physical decisions include relevant measurement and model uncertainty. A common error in two readings can cancel in a difference and persist in their average (C.16.IR §4.3). A precision adequate to report a value may leave a threshold decision open. For a threshold, try carrying the comparison itself back through an increasing function on the relevant domain. When it is strictly increasing, `f(x) ≤ f(c)` is equivalent to `x ≤ c`. You may have an exact comparison even when computing either side to a chosen precision leaves the order open.

Suppose instead that for any positive rational width the supplier can return any closed rational interval of that width containing the same real *x*. You must decide for every *x*. At `x = c` the supplier can always centre the interval on *c*. After any finite number of such answers, a slightly larger *x* fits them all. The procedure would give the same answer where the two cases require different ones. **No procedure using only these replies guarantees an exact verdict in finitely many steps.** The entire sequence with widths tending to zero determines *x*. The recipient cannot wait for the entire sequence.

Change what the supplier provides or what the recipient must decide. Exact counts on a known grid can support exact comparison (C.2.3 §16.4). If either verdict is permitted in a band `[c − ε, c + ε]` for rational `ε > 0`, request width below `2ε`. Accept when `u ≤ c + ε`, otherwise `l > c − ε` permits rejection. This needs authority to use that band. With the original requirement, report an unresolved comparison if the available means leave both answers possible.

If you can list a finite domain and test each item, enumeration gives a terminating baseline. Estimate its cost. Stopping an unbounded search without an answer does not prove nonexistence. If the stored state stops changing, verify that the required accuracy is already attained or return to the arithmetic and stopping rule. The limit of the ideal iteration alone cannot warrant that conclusion.

#### C.29.2:4.6 - Calculate costs from the chosen representation

Begin with the resource that can decide the choice. For a stored array, derive how many elements the representation requires and how much storage each element occupies:

`payload storage = element count × bytes per element`.

Count each live allocation once. Two views of a 40 GiB array share its payload. Two simultaneous copies take 80 GiB, plus the original if still live. Include indices, workspace and temporary copies at the peak. A lower bound can rule out a fit. To establish a fit, bound the peak from above for one enforceable order or, if required, for all allowed orders.

Count operations and cost each one. Name the size parameters and derive the dominant term. Arithmetic steps, bit operations on growing integers, memory transfers and elapsed time give different estimates. For continuous dynamics obtain the duration and accuracy relation with C.29.3.

Include conversion, preparation and output. To price reuse on a common additive scale, subtract the cost per use after preparation from the cost per use without it. For constant costs, multiply this saving by the number of uses before the preparation becomes obsolete. Does it cover the extra preparation cost? Also check the first deadline and peak resources. An exponential output can dominate even with a small state. If over budget, locate what causes the excess and change the procedure, representation, precision, resources or agreed question. Recalculate. A limit for one representation can leave others open. Justify any reduction (C.29.1) and check its execution (C.29.3).

#### C.29.2:4.7 - Return the sufficient result and its next use

For a procedure give the operations, input and output meanings, conditions, result and cost. For an answer use an applicable result or compute it. Perform any required fresh run. For continuing service include state and progress conditions at successive inputs.

Return missing distinctions to formulation, missing algorithms to construction, numerical bounds to the numerical method and execution mismatches to C.29.3. Revising the apparatus may suggest a different computation.

A conditional procedure, a restricted result or an obstruction can be sufficient. Keep “no procedure obtained”, “this representation exceeds the budget”, “no algorithm exists in the stated model”, and “the implementation failed on this case” as different conclusions, each with its own basis.

