---
chunk_kind: "child"
pattern_id: "C.29.2"
pattern_title: "Computational Formulation"
section_id: "C.29.2:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.2/C.29.2__005_solution.md"
commit_sha: "166b04736f760725f4d95c82e80434f0702da4b2"
heading_path:
  - "C.29.2 — Computational Formulation"
  - "C.29.2:4 — Solution"
line_start: 75796
line_end: 75879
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

State the admitted inputs and the answer the receiver needs. Say whether the result is a value, a witness satisfying a condition, a bound, an approximation or a continuing response to inputs. These are illustrative result forms; choose the one used by the task.

Distinguish the answer condition from the proposed calculation. For a value, ask how it will be obtained. For a witness, ask how candidates will be constructed and tested. For a negative answer, ask what establishes that no admitted witness was missed. A search that eventually finds a witness need not decide the cases in which none exists.

Make an approximation requirement operational. `|y_hat - y| <= epsilon` means an absolute error bound on the requested quantity; relative error uses a different comparison and needs care near zero. A probability guarantee must state what is random and the event whose probability is bounded. Neither a small residual in a different equation nor a favorable average automatically supplies the required result.

For stochastic computation, distinguish a requested distribution, samples from it and an estimated statistic. Those outputs require different constructions and resources. For an approximate distribution, name the events, statistics or distance over which accuracy is required. A distribution's definition does not by itself supply a sampler; a sample average needs an argument connecting it with the requested population quantity.

Derive the input distinctions from the operations the recipient needs. A representation for an exact value must distinguish inputs with different required values. If the order allows any satisfactory witness, a witness common to all inputs with the same representation can suffice. For an ongoing response, determine what its performer will know at each step and what subsequent inputs may require. Establish that the resulting computation can obtain an acceptable answer for the admitted inputs. Restore missing information, use an adequate alternative, or agree a change in scope when the present representation precludes the requested work. C.29.1 develops the preservation argument.

#### C.29.2:4.2 - Choose represented state and operations together

Choose data in which the next operation can be expressed. Explain what each stored value means, how an input initializes it, and how a returned value will be interpreted. The same mathematical quantity may be represented by an integer, an interval, a symbolic expression or another subject-appropriate object; the operations must match that choice.

Construct the state from what the continuation needs. In a sequential procedure this often includes a control position and intermediate values. For each proposed next step, ask what it reads, changes and preserves. If two histories reach the same stored state but require different continuations, recover the omitted condition or summary. Use A.3.3 for the underlying state-and-continuation construction; keeping every past observation is only one possible repair.

Specify the meaning of an elementary operation at the level used by the argument. An exact integer addition is different from modular word addition. A comparison of exact rational numbers is different from comparing rounded observations. If an operation is available only through another procedure, expose that dependency when its conditions or cost can change this computation.

A formulation can specify equations or constraints without choosing an evaluation order. Identify the supplied quantities or boundary conditions, admissible solutions and the output the receiver needs. An applicable solver or modeled computational process must connect those relations to obtaining a result; its execution order may remain an implementation choice. When restructuring the equations, preserve the required solutions under the stated conditions and retain expressions that recover requested quantities removed from the computational state. If no such construction is available, the equations still characterize answers and the missing way remains a task under :4.3.

The available operations can also be the starting contribution. A collaborator working under C.29.3 may supply preparable inputs, controllable changes, readable outputs and their limits for a candidate system. Use those capabilities to propose computational states and operations that can answer a useful question; do not force them into an unsuitable instruction set. Keep the physical model and the experimental or conditional basis of that contribution visible. A new computational model or language needs meanings for its expressions as well as formation rules. A.6.3.RT helps construct expressions under available notation rules; designing missing rules is separate notation or language-design work.

#### C.29.2:4.3 - Obtain the computational construction

If a known construction answers the question, recover its inputs, operative rules or steps and assumptions from its explanation and use it. B.5 supports that recovery. Check that the available operations can perform those steps and that their result has the required interpretation. A library or solver can supply the construction, but its accepted input class, result guarantee and failure behavior must fit the present use.

When the connection is missing, work back from the required output to an operation that could produce it. Which inputs would that operation need, and how could they be obtained from the data or state already available? A direct substitution can complete the construction. To build a procedure from smaller operations, determine what remains after an available step, retain the information needed by the next step and show how the joined results satisfy the original condition. A calculation on a small instance can reveal an intermediate value or dependency to carry into that argument. Recurrence construction, search, optimization, numerical discretization and other techniques have their own subject methods. Use C.39 to find or develop a missing way; use C.40 when a workable change-and-test operation is already available and branching search is the live difficulty.

For a still-missing contribution, return a substantive task: the available inputs and operations, the result or intermediate relation needed, the conditions it must preserve, and what would count as a useful solution. “Find a better algorithm” is usually too weak. After a dense-state rejection, for example: “Given this circuit family and this requested observable, provide a representation and update/readout procedure with a justified error bound and a peak-memory estimate below the stated budget; do not materialize the full amplitude array in a hidden conversion.”

#### C.29.2:4.4 - Explain the result and progress

Follow the construction from its inputs to the result the recipient will interpret. A derivation from the operation rules can establish the result for their whole input class. Work through a particular input when the order calls for its result or a trace can resolve uncertainty about state, instruction order or output meaning.

Supply the argument appropriate to the claimed range. For a loop, find a statement relating the current state to the work already completed and the answer still sought. Show that initialization establishes it, each iteration preserves it, and the stopping condition makes the desired conclusion follow. This statement is the loop invariant. Separately explain why the loop reaches that condition, for example through a nonnegative integer that decreases at every iteration. For a recursive construction, explain its initial cases, the smaller calls and how their results give the caller's answer.

The proof form depends on the computation. A direct finite composition may need only substitution through its operations. A randomized procedure needs its probability argument. For an estimated statistic, state the sampling assumptions and connect the claimed error or uncertainty to the sample count. For a continuing interaction, state the preservation or response property required and the assumptions under which progress is claimed; global termination may be the wrong requirement.

Limit the claim to what the argument or observation supports. A trace establishes that traced case. A proof using exact arithmetic establishes the stated abstract procedure under exact arithmetic. A finite precision implementation or an executing device requires the additional comparison. Tests can expose failures and support selected empirical claims; a few passing tests do not prove an unrestricted input claim.

#### C.29.2:4.5 - Resolve accuracy and computational limits that affect the use

What operations can the recipient perform on the actual input? A finite string, a service answering questions and a sequence of approximations can represent the same value with different consequences.

**Can finer readings settle the comparison?** To decide `x ≤ c` for a rational limit *c*, obtain certified bounds `l ≤ x ≤ u`. Accept when `u ≤ c`, reject when `l > c`. Otherwise tighten the bounds, compare directly or reformulate (§5.2). If the distance from *x* to *c* is known to be at least *δ > 0*, an interval narrower than *δ* suffices. Establish what it costs to get one.

Justify the combined bound from input, approximation, arithmetic and output conversion errors. For physical decisions include relevant measurement and model uncertainty. A common error in two readings can cancel in a difference and persist in their average (C.16.IR §4.3). A precision adequate to report a value may leave a threshold decision open.

Suppose instead that for any positive rational width the supplier can return any closed rational interval of that width containing the same real *x*. You must decide for every *x*. At `x = c` the supplier can always centre the interval on *c*. After any finite number of such answers, a slightly larger *x* fits them all. The procedure would give the same answer where the two cases require different ones. **No procedure using only these replies guarantees an exact verdict in finitely many steps.** The entire sequence with widths tending to zero determines *x*. The recipient cannot wait for the entire sequence.

Change what the supplier provides or what the recipient must decide. Exact counts on a known grid can support exact comparison (C.2.3 §16.4). If either verdict is permitted in a band `[c − ε, c + ε]` for rational `ε > 0`, request width below `2ε`. Accept when `u ≤ c + ε`, otherwise `l > c − ε` permits rejection. This needs authority to use that band. With the original requirement, report an unresolved comparison if the available means leave both answers possible.

If you can list a finite domain and test each item, enumeration gives a terminating baseline. Estimate its cost. Stopping an unbounded search without an answer does not prove nonexistence. If the stored state stops changing, verify that the required accuracy is already attained or return to the arithmetic and stopping rule. The limit of the ideal iteration alone cannot warrant that conclusion.

#### C.29.2:4.6 - Calculate costs from the chosen representation

Begin with the resource that can decide the choice. For a stored array, derive how many elements the representation requires and how much storage each element occupies:

`payload storage = element count × bytes per element`.

Identify which storage must coexist and which arrays share it. Two views of the same 40 GiB allocation can each expose the entire array while using that payload once. Two independent 40 GiB copies require 80 GiB while both are live. Include the original allocation if it is live at the same time. For a design allowed to choose the execution order, one enforceable order can establish a fit. For a guarantee over all permitted orders, bound the peak in each or establish one bound covering them all. Count each live allocation once, including workspace, indices and temporary copies that can affect the peak. A payload lower bound can reject a design. To establish that it fits, give a sufficient upper bound for the required execution.

In a model of discrete operations, count how often each operation is performed and what each performance costs. State the size parameters. An instruction count with one unit per arithmetic operation answers a different question from bit operations on growing integers, memory transfers or elapsed time on a machine. Explain the dominant term before using asymptotic notation. A bound for one representation is not a lower bound for every algorithm solving the mathematical problem.

A computation described by continuous dynamics may need a cost relation for duration and accuracy rather than an instruction count; obtain the estimate with C.29.3.

Include input conversion, preparation computation and output production when they can dominate the result. Precomputation can be worthwhile across many uses, but say how many uses amortize it. A compact internal state does not make an explicitly requested exponential-size output cheap to enumerate.

When resources fail, change one of the causes: represented structure, stored precision, retained data, procedure, admitted problem class, requested answer or proposed execution resources. Recompute for the chosen alternative. An exact structural reduction, a lossy approximation and a different cost model are different changes. C.29.1 supplies a needed consequence-transfer argument; C.29.3 assesses whether the resulting execution arrangement supports the selected computation.

#### C.29.2:4.7 - Return the sufficient result and its next use

Return what the recipient asked you to obtain. To deliver the procedure, supply its operations, the meaning of their inputs and outputs, and the conditions under which its result and cost meet the requirement. For a result on supplied inputs, carry out the computation or use an existing result whose grounds apply. If a fresh execution is part of the order, that execution remains to be performed. For a continuing response, provide the state, operations and progress conditions needed at successive inputs. A short derivation can supply these connections.

If a contribution is absent, identify it at the failing connection. A missing state distinction returns to formulation; an unavailable algorithm returns to its construction; an unsupported numerical bound returns to the numerical method; an execution mismatch returns to C.29.3, which may in turn supply a reason to revise this formulation. The iteration can change both model and executing arrangement.

A conditional procedure, a restricted result or an obstruction can be sufficient. Keep “no procedure obtained”, “this representation exceeds the budget”, “no algorithm exists in the stated model”, and “the implementation failed on this case” as different conclusions, each with its own basis.

