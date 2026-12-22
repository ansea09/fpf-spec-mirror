---
chunk_kind: "child"
pattern_id: "C.29.3"
pattern_title: "Computational Realization"
section_id: "C.29.3:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.3/C.29.3__005_solution.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "C.29.3 — Computational Realization"
  - "C.29.3:4 — Solution"
line_start: 75659
line_end: 75751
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

Which inputs are admitted? What must the receiver obtain from them?

* An integer command may require the exact count, a physical reading an interval containing the computed value. In §5.1 the controller must deliver the count. Interpreting it as travel also requires the actuator’s motion model.
* For continued interaction, which property must hold across histories? Concurrent admission can require a capacity bound at every intermediate state.
* For sampling, determine how much discrepancy the receiving work tolerates in the distribution or statistic. Two adequate samplers can give different draws. In learning or control, what accuracy does the next decision need?

Assumptions can justify a conditional design. To report an execution, establish its actual conditions and observations. Choose additional tests by what they could change (C.11.DUA).

#### C.29.3:4.2 - Construct input preparation

Set the required input. Check what represents it. A signed field has a range, a voltage has units and a reference, a single stock of three exclusive cards differs from two such stocks. Recover the initial state for relative inputs.

If the input cannot be set, change the encoding, apparatus, admitted inputs or computation. Splitting a large integer works only if execution preserves the composition. Express rounding and other losses in the quantity at issue. Stop at a sufficient bound. Identify the lost distinction before buying precision.

#### C.29.3:4.3 - Construct the actions that execute the operations

Which circuit, interaction or procedure leaves the state needed next (A.3.3, A.6.1 §4.6)?

* **Several actions.** A card can be reserved before entry or outstanding after exit. Include such states or justify ignoring them.
* **Shared state.** Prevent overlapping admissions on one card by exclusive use of a common stock or disjoint allocations.
* **Repetition.** Check order, completion and reset. Completed relative increments can add. Repeating an absolute target usually asks for it again.
* **Physical evolution.** Choose preparation, controls, interval, readout and, where needed, a temporal model. A sampler may need stationarity, an estimator a transient.

**Can we start before we know the whole input?** [Bring the requirement back](https://fpf.tools/C.39:4.3.4.4) through the actual device. For a guarantee, work back from completion. Where the performer cannot yet distinguish histories, seek one command covering them. After it, can the performer still finish within the limits, whatever happens? At each choice group all histories still possible by what the performer can then tell, including earlier information still accessible (C.43 §4.3). If histories merge, reconcile earlier plans. Can one executable rule still secure completion? A command can leave several possible states. Separate successes may rely on unavailable information. For a statistical target derive the distribution or statistic the rule produces (§§4.4–4.5).

##### C.29.3:4.3.1 - Which command can I issue before I know the target?

Issue increment `x` from A, learn the exact sum `r` required from the two increments (one of the targets in R), then add an increment from B. Suppose the sets are finite, R nonempty and each target possible after any first command and every pair of commands executable (C.29.2 §4.3.1 for optional increments). The last step turns “can I hit r?” into “is `r − x` in B?” Keep x only if the answer is yes throughout R. A refusal gives a missed target. A survivor works by commanding the remainder. No survivor means no guarantee. If the first action affects B, use the B that x actually leaves.

Allow one indexed lookup per pair. With integers and fixed B the full interval L through U, intersect A with `[max(R) − U, min(R) − L]`. The bounds come from the largest and smallest targets (§5.1).

**Does the order matter?** For targets 1 and 3 and optional increments 1 then 2, issue 1 first. In reverse order 2 precludes 1 and 0 precludes 3. Learn the target earlier or change which increment is available first. Delegating the same early choice cannot help without better information or means.

**Who can issue the command?** Even for an attainable amount, different packing lists with identical totals may require naming different indivisible lots. Can the holder of the list select and reserve them on request? Check authority and availability. To credit a dispatch, trace the lots actually sent.

#### C.29.3:4.4 - Construct result interpretation

Which indication is available? Derive its scale, reference, timing and aggregation from the execution. In §5.2 one volt means ten units at input and twenty at output. For an estimate from several readings include their dependence.

Which outcomes still look alike? Unavailable cards bound occupancy. Acknowledgment can establish command receipt while leaving completion open. Use a bound when it settles the question. For measurement (C.16), account for consequential loading, calibration, resolution and disturbance.

#### C.29.3:4.5 - Compare the routes over the claimed scope

Follow admitted inputs through preparation, execution and readout. Use operating rules, evidence or both. For an actual execution recover its observations and conditions. A finite domain may allow complete analysis. For an invariant check the initial state and preservation at every step. Propagate approximation errors into the receiving quantity.

For a binary sampler targeting probability 0.5, suppose under the intended preparation the probability lies between 0.49 and 0.51. Then the discrepancy is at most 0.01, within tolerance 0.02. Estimating it from draws needs sampling assumptions and an uncertainty calculation.

**Check joint behavior.** For two independent fair bits, unequal outputs have probability 1/2. Returning one fair bit twice gives zero, despite each output being fair. Two independent fair draws restore probability 1/4 for each pair. Check that the device supplies that relationship.

Choose a distinguishing case where competing accounts differ, such as a range endpoint, initial state, overlap or readout error. One permitted execution confirmed outside tolerance refutes a universal guarantee. For a distributional guarantee use the probability law. Two differing draws alone settle neither fit nor failure.

Separate three possible outcomes:

- The interpreted execution supplies the required result under the stated conditions.
- It supplies a weaker result, such as an interval or occupancy bound, that may still answer the receiving question.
- A connection fails or remains unknown, and its location determines the next construction, observation or restriction.

#### C.29.3:4.6 - Repair the connection and its dependents

Repair preparation for an unrepresentable input, execution for a violated operation or interpretation for a misread output. If the state omits a relevant distinction, revise the model.

Compare repairs including preparation, conversion, repeated operation and readout. Restricting the range may suffice. Splitting commands can extend it at a cost in time. If a bound settles the action, the existing sensor may suffice.

Recheck dependent uses of the changed quantity, meaning or condition. Retain results whose premises hold. When changing both model and apparatus, ask which computation the available operations support (C.29.2) and which physical change would ease execution or improve reliability (B.5.MPC). Identify any further model or notation design needed.

#### C.29.3:4.7 - Return the result at the strength obtained

Give the usable realization and the conditions that make its result interpretable. For an execution order, prepare the specified input, perform the operations and return the interpreted result. When designing continuing service, establish how preparation, operation and readout remain available across the admitted histories and how service can resume within the promised time. When entrusted with operating it, use the available observations to act or secure the required response from its responsible operator in time. Establish whether the promised behavior continued or was restored. A claim about service already provided needs evidence from the period concerned. A question confined to the design can be settled from its operating conditions.

When it matters who made a choice, trace it back through the calculation (A.15 §4). Who supplied the physical relation? Who chose the computation, who ran it, and how did the result enter the command that was issued? For example, a service can compute a count from a wheel radius supplied by its caller. The count alone leaves open who established that radius and whether the controller used this reply or a value it already held.

A conditional design can finish before a device is built. An observed execution can establish a result under its conditions. An identified incompatibility can stop an unsuitable implementation and open another. Further information or assurance is obtained when the receiving use requires its contribution.

