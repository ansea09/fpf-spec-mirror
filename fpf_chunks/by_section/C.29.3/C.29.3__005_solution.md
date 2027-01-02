---
chunk_kind: "child"
pattern_id: "C.29.3"
pattern_title: "Computational Realization"
section_id: "C.29.3:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.3/C.29.3__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.29.3 — Computational Realization"
  - "C.29.3:4 — Solution"
line_start: 82111
line_end: 82205
dependencies:
  - "A.3.3"
  - "A.6.1"
  - "B.5.MPC"
  - "C.16"
  - "C.29.2"
keywords:
---

### C.29.3:4 - Solution

Build and compare two routes from an input to the result required by the use:

~~~text
input → abstract computation → required result

input → prepared system
      → system actions
      → interpreted result
~~~

The second route must supply the result relation needed by the receiving work. This can be equality, a bound, agreement of output distributions or a property of continuing behavior. Input preparation and output interpretation can differ.

**Recover the needed result → prepare a representable input → construct the executing actions → interpret the output or behavior → compare the routes → repair the failed connection → use the sufficient result.**

Enter at an available contribution. A known device behavior can guide a revised formulation; a settled implementation can supply an operation within a larger computation.

#### C.29.3:4.1 - Determine what the receiving work needs

Start from the work to be done with the result. Trace which inputs can arise in that work. Check the operating limits and any agreed scope, including cases specified separately for investigation. A device may accept other inputs as well, or reject one you need.

* If someone uses a value to decide, try the same decision throughout the proposed error interval. An interval can suffice even when recovering an exact value would be expensive. For a physical action, trace the command to its effect, as with the travel per wheel revolution (§5.1). If the value itself is also needed or due, obtain it to the precision called for or identify what remains unknown even when a bound settles the decision.
* For continued interaction, locate when someone could act on the result or be affected by it. If a restriction applies throughout, include every intervening state, even one the next report will miss (§5.3). A requirement confined to completion allows a different test.
* For sampling, determine how much discrepancy the receiving work tolerates in the distribution or statistic. Two adequate samplers can give different draws. For a decision in learning or control, vary the estimate within its error limits and check which actions the resulting choices would permit.

Assumptions can justify a conditional design. To report an execution, establish its actual conditions and observations. Carry out any required checks. For an optional test, compare what it could add to the finding, its grounds or the decision with its cost and delay (C.11.DUA §4.2).

#### C.29.3:4.2 - Construct input preparation

For each input, derive the system states you can prepare from the controls and starting conditions. Include finite range, reference point, units and uncertainty. Can two required inputs leave the executor in the same state with the same remaining information? To guarantee the result, an action based on that information must serve both. Apply [C.29 §4.1.2](https://fpf.tools/C.29:4.1.2) to the whole group. Which distinction must reach the executor, and by when?

If the input cannot be set, try another encoding, apparatus or computation. A narrower range can suffice if it still covers the work and any agreed cases (§4.1). Otherwise give the restricted result with its limits. Treat a proposed change of scope as agreed only once those entitled to decide have accepted it. For a split command, compute the effect of the first part and apply the second to that state. Two relative moves can add. Two absolute commands may just set the last target. Express rounding and other losses in the quantity at issue. Stop at a sufficient bound. Identify the lost distinction before buying precision.

#### C.29.3:4.3 - Construct the actions that execute the operations

Start with one available action. From the states the preparation can produce, derive which states the action can leave. Compare each with what the next step needs. If something is missing, trace it back to an earlier control or try another sequence (A.3.3, A.6.1 §4.6).

* **Several actions.** Mark the last state before commitment and the first one with the intended effect. Between them, what else can happen? Include intermediate states whenever another action can use, interrupt or depend on them.
* **Shared state.** For each action, find what it reads and what it can change before another action finishes. Try interleavings that change what a participant can observe or do. Check the required property across the permitted interleavings (§4.5). For instance, to enforce a fixed capacity, issue at most one exclusive claim per unit. Require a distinct claim for each unit in use and release it only after use ends or the reservation is cancelled before use. Issue claims one at a time from a common stock or allocate disjoint stocks. At any instant, units in use are bounded by claims outstanding, including those reserved or awaiting release. To establish service as well as this bound, show how the next user can obtain a claim in time.
* **Repetition.** Compose the actual state changes in order. For an additive effect the completed increments sum. An operation that sets a target can leave it unchanged on repetition. Check interruption, completion and reset before substituting a sequence for one operation.
* **Physical evolution.** Choose preparation, controls, interval, readout and, where needed, a temporal model. A sampler may need stationarity, an estimator a transient.

**Can we start before we know the whole input?** [Work back from the possible ways to finish](https://fpf.tools/C.39:4.3.4.4). For a guarantee, work back from the acceptable results to the states and commands of the device that would secure one of them. Include the different ways of finishing when they could change which earlier commands will work. At each choice group the histories the performer cannot yet tell apart. Include what the performer still knows from earlier steps (C.43 §4.3). Try a single available command for each group. Drop a proposal if any possible outcome prevents timely completion. If earlier plans call for different commands on the same information, try another way of finishing, or arrange to supply the missing information before that choice. Check that a single executable rule works for the whole task. Separate successes may rely on unavailable information. For a statistical target derive the distribution or statistic the rule produces (§§4.4–4.5).

##### C.29.3:4.3.1 - Which command can I issue before I know the target?

Issue increment `x` from A, learn the exact sum `r` required from the two increments (one of the targets in R), then add an increment from B. Suppose the sets are finite, R nonempty and each target possible after any first command and every pair of commands executable (C.29.2 §4.3.1 for optional increments). The last step turns “can I hit r?” into “is `r − x` in B?” Keep x only if the answer is yes throughout R. A refusal gives a missed target. A survivor works by commanding the remainder. No survivor means no guarantee. If the first action affects B, use the B that x actually leaves.

With a membership index for B, allow one lookup per first command and target tested together. Include the cost of building the index if needed. With integers and fixed B the full interval L through U, intersect A with `[max(R) − U, min(R) − L]`. The bounds come from the largest and smallest targets (§5.1).

**What must reach the participant issuing the second command?** Suppose the final sum must be exact. The effect of the first command may still be uncertain. In each case find what it will have contributed by the required finish, even if some of it comes after the second command. Assume that contribution is independent of the second choice, the effects add and the second increment is applied exactly once. Subtract the contribution from the required sum **in that case**. Cases requiring different remainders need to be distinguishable in time. If the remainder is the same, and the performer can issue and complete it in every case, that one increment gives the required sum. We can therefore sometimes leave **both** the total requested and the first contribution uncertain. For a tolerance, [look for a common increment](https://fpf.tools/B.5.MPC.IC:4.4) in the ranges of remainders. If one command sets a value, check which earlier effects it replaces. If the device can do either, [who selects the command, and what must the signal carry](https://fpf.tools/B.5.MPC.IC:4.3)?

**Does the order matter?** If you can change the order, repeat the test with the commands available at each decision in the new order. Even when completed additions commute, an early commitment must leave every required remainder attainable. If the report identifies the required remainder, issue that one. Otherwise check for a single feasible command that works in every case still possible on that report. If no first command leaves every required remainder attainable, could you learn the target earlier or change the operations available at either step (§5.1)?

**Who can issue the command?** Does an instruction name an amount or commit specific units? For indivisible lots, find who can identify and reserve the actual lots in time. If someone else could act on a request for the amount, check what they can tell apart then and their authority to choose (§5.4). Delegating the same choice leaves an impossibility intact if it changes neither the available information nor what can be done in time. To credit execution, trace what actually moved (§4.7).

#### C.29.3:4.4 - Construct result interpretation

**Construct the readout.** Express the available indication in terms of the prepared inputs, the system’s operation and the time of observation. Now express the requested answer through that indication. If the indication equals a known nonzero multiple of the answer plus a known offset, subtract the offset and divide by the multiplier. Divide the indication’s absolute error bound by the multiplier’s magnitude too. An uncertain multiplier or offset requires the range of answers compatible with them together ([C.16.IR §4.3](https://fpf.tools/C.16.IR:4.3)).

If several outcomes still look alike, keep what follows across them all. Suppose each unit in use has one distinct claim and every other outstanding claim is reserved or awaiting release. Subtract those other claims from all outstanding claims at the same instant to obtain current usage. Without that adjustment, the total gives an upper bound. Receipt of a command leaves completion open unless the mechanism connects the two. Account for loading, resolution, disturbance and dependence among readings (C.16).

#### C.29.3:4.5 - Compare the routes over the claimed scope

Follow admitted inputs through preparation, execution and readout. Use operating rules, evidence or both. For an actual execution recover its observations and conditions. If relying on a finite calculation for a general guarantee, show why any violation in use would appear in the comparison. Even with one input, different orders of access to shared state can give different results. For a property that must hold throughout, establish it at the start. For each permitted action show why it still holds afterwards. Where the claim includes the intervening states, cover the whole action too. Include any other changes the system allows. If a step would break the property, can the system reach that step from an admitted start? [Trace it back or strengthen the argument](https://fpf.tools/A.3.3.TR:4.4). Where a result must eventually arrive, [also establish progress](https://fpf.tools/A.3.3.TR:4.5). For a deadline, account for waiting as well as execution. Propagate approximation errors into the receiving quantity.

For a probability requirement, identify the event in the interpreted output and derive which execution histories produce it. Sum their probabilities for a finite set of histories. Compare that probability or a bound with the target and tolerance. Estimating it from observations requires sampling assumptions and an uncertainty calculation.

**Check joint behavior.** To predict how often a combination of outputs will occur, derive its probability from the way those outputs are generated together. For a finite sequence of discrete outputs, multiply the probabilities conditional on the preceding values along each possible path. Replacing these by the separate probabilities requires independence or a proof that the substitution preserves the result. To test whether the separate laws suffice, keep them fixed. Can two permitted ways of producing the outputs give different probabilities for the required event (§5.4)?

While the verdict is open, compare what each account predicts for an input and starting state you can arrange. Where they differ at an admissible endpoint, start there. Can a permitted overlap of actions or a readout error put the interpreted result outside tolerance? Use the operating rules to settle what you can. If the verdict still depends on which behavior occurs, seek evidence where the predicted observations differ. One permitted execution confirmed outside tolerance refutes a universal guarantee. For repeated use, check what connects the outputs. If both must reproduce one draw exactly, two values known to differ refute that promise. For the probability of a combination, use the joint calculation above or a justified reduction. If the law allows both outcomes together, their difference alone leaves agreement with the law open.

Separate three possible outcomes:

- The interpreted execution supplies the required result under the stated conditions.
- It supplies a weaker result, such as an interval or occupancy bound, that may still answer the receiving question.
- A connection fails or remains unknown, and its location determines the next construction, observation or restriction.

#### C.29.3:4.6 - Repair the connection and its dependents

Repair preparation for an unrepresentable input, execution for a violated operation or interpretation for a misread output. If the state omits a relevant distinction, revise the model.

Compare repairs including preparation, conversion, repeated operation and readout. A restriction may suffice if the remaining range covers the task (§4.2). Splitting commands can extend it at a cost in time. If a bound settles the action, the existing sensor may suffice.

Recheck dependent uses of the changed quantity, meaning or condition. Retain results whose premises hold. When changing both model and apparatus, ask which computation the available operations support (C.29.2) and which physical change would ease execution or improve reliability (B.5.MPC). Identify any further model or notation design needed.

#### C.29.3:4.7 - Return the result at the strength obtained

Give the usable realization and the conditions that make its result interpretable. For an execution order, prepare the specified input, perform the operations and return the interpreted result. When designing continuing service, establish how preparation, operation and readout remain available across the admitted histories and how service can resume within the promised time. When entrusted with operating it, use the available observations to act or secure the required response from its responsible operator in time. Establish whether the promised behavior continued or was restored. A claim about service already provided needs evidence from the period concerned. A question confined to the design can be settled from its operating conditions.

When it matters who made a choice, trace the result in use or the last step you can establish (A.15 §4). Distinguish who supplied the physical relation, who selected the computation, who ran it and who used the result. For a command, trace which value the controller actually used. A stored value could have produced the same command. Look for a reading or access record that distinguishes the sources (§5.1). Give only the attribution the evidence supports.

A conditional design can finish before a device is built. An observed execution can establish a result under its conditions. An identified incompatibility can stop an unsuitable implementation and open another. Further information or assurance is obtained when the receiving use requires its contribution.

