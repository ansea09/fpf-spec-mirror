---
chunk_kind: "child"
pattern_id: "C.28.MR"
pattern_title: "Derive an Intervention Consequence by Mechanism Replacement"
section_id: "C.28.MR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.28.MR/C.28.MR__005_solution.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.28.MR — Derive an Intervention Consequence by Mechanism Replacement"
  - "C.28.MR:4 — Solution"
line_start: 78421
line_end: 78484
dependencies:
  - "A.3.3.TR"
  - "B.5.MPC"
  - "B.5.RR"
  - "C.28"
  - "C.29.1"
keywords:
---

### C.28.MR:4 - Solution

**Choose the intervention and question → recover the mechanisms and the input conditions the answer needs → replace the selected mechanisms → solve the affected relations → obtain the requested consequence → return its interpretation and useful limit.**

*Which rule would the action change, and for how long? What would still act in the same way? What would it act on now? Which differences must we carry through to the answer?* A few equations can carry the complete result.

#### C.28.MR:4.1 - Specify what is changed and what is asked

Identify the target and desired result. `do(X=x)` replaces X's equation by x. For a rule give its allowed inputs and establish which of them would be available at the time of action (C.28:4.10). Specify the horizon. At which events would the replacement operate? If it ends before the horizon, carry its consequences through the mechanisms that resume afterwards (§5.1).

Does the question need one value, a comparison with another intervention or a comparison with ordinary behavior? For the **same historical case** first infer its underlying inputs from factual observations using the original mechanisms and observation procedure. Carry the compatible inputs or their distribution, with dependencies intact, into the alternative calculation. C.28 governs support for that counterfactual. A population mean alone may leave it open.

#### C.28.MR:4.2 - Recover the model that gives the replacement meaning

Write or recover each relevant mechanism in a form such as `X_i = f_i(parents, U)`. The function tells how the modeled quantity is determined by other modeled quantities and by U, the inputs left outside these mechanisms. Recover their domains and what the question requires about U. Use given inputs, a joint law or constraints on the possible inputs or laws. A bound may hold for all of them (§4.5).

**Which equation would the action replace?** Trace what receives the instruction and how it produces its output. Which influence would the action remove, which would it introduce, and what would still respond to the new output? Solving a relation for a different variable preserves the relation wherever the transformation is reversible. It cannot establish which mechanism determines that variable. Recover how the subject of the model works (§5.2).

Preserve common inputs and their dependence. If two disturbances arise from one shared event, retain that event or their joint law when calculating both effects. A simulation must generate one compatible joint input for a case; independent resampling of its components would change the model.

Recover only the mechanisms needed to determine the queried consequence and their relevant conditions. A missing actuator relation may prevent a physical consequence while allowing a useful comparison inside an assumed model. State that assumption where the result uses it.

#### C.28.MR:4.3 - Construct the modified model

Replace each targeted mechanism by the specified constant or function. Keep the other functions and joint input law. For randomization give the law and any dependence on existing inputs. Include changes of environment or population explicitly. State which updates or events trigger replacement (A.3.3.TR).

**If the new rule acts on the proposal, keep the computation that makes it in the model.** Suppose ordinary work uses X = f(H, U) at history H with inputs U. Compute N = f(H, U), then set X = g(Z, N) with the information Z available before action (C.28:4.10). Use that X downstream. Drawing a fresh proposal from its marginal distribution can sever its relation to the job. Can an authorized participant obtain [the distinctions the rule uses](https://fpf.tools/C.28:4.10.2) in time to act? If asking changes the mechanism, derive the proposal under the request and follow its other effects too. What would change if the rule used that reply rather than the ordinary proposal ([C.28.CM:4.6.2](https://fpf.tools/C.28.CM:4.6.2))?

**Which earlier decisions can we reuse?** Find the first point where the two courses could diverge, including what people expect while planning ([C.43 §4.1.1](https://fpf.tools/C.43:4.1.1)). From there, derive each proposal from the history the new rule would produce. Include the effects of announcing a proposal even if it is later withdrawn. A retained function gives the old answer when its inputs are unchanged or the change leaves its output invariant. Otherwise recompute it. If we lack the response to a new history, carry the possible responses into §4.4.

A record of proposals and the evidence for admission may let us [reconsider the same proposals](https://fpf.tools/C.40:4.12.1). If a different winner supplies the starting material for the next proposal, recover [the permitted edit and what it could produce](https://fpf.tools/C.40:4.8.1). If the successor must [change the way proposals are made](https://fpf.tools/C.22.1:7.1), locate the first choice they would have to make themselves. Can they change it while they still have the means to carry it out?

For a physical intervention follow the action from the point of application through all affected mechanisms. What would enforce the replacement? Would it alter a constraint, introduce another connection or change a condition the model holds fixed? Include those effects or state the narrower interpretation the calculation supports (§5.2).

#### C.28.MR:4.4 - Solve what the intervention query requires

For an acyclic model, evaluate the retained and replaced functions in dependency order. For a time-stepped model, propagate from its initial conditions through the selected horizon. For simultaneous equations or continuous dynamics, use the solution method and conditions appropriate to those relations.

Check the transformed relations when a replacement can change existence or select among several solutions. A solver's first returned branch may leave other admitted answers. When solutions exist, agreement among all admitted solutions can settle the queried quantity even if they differ elsewhere (§5.3). If their answers differ, retain the possible answers, derive a useful bound, or expose the condition needed to choose among them. For a guarantee over all admitted inputs, if even one has no relevant solution, return that obstruction and repair the model or question.

For a probability claim, establish a measurable answer almost surely under the input law. Failure on a null set can leave that law determined while defeating a guarantee for every input. For a statistic alone, when solutions disagree with positive probability, check whether the requested statistic is still invariant or what rule selects a solution. A single numerical trace settles only what follows from that trace.

For a dynamically triggered jump, recover the event-order or flow/jump choice if it changes the result. A model's steady-state solution alone does not determine what happens during a transient. The hybrid-system approach discussed in :11 supplies one treatment with explicit conditions; the subject model determines which treatment is appropriate.

#### C.28.MR:4.5 - Calculate the consequence under the retained conditions

Let `Y_g(u)` be the queried output obtained with replacement g and input u. For a finite input population with probabilities `p(u)`, its mean is

`E[Y_g] = sum_u p(u) Y_g(u).`

For continuous inputs use the corresponding integral when it exists. Compare g and h under the same law. Paired simulation can reuse each joint input u. Keep its components dependent as specified. Before summing over cases look for cancellation, as in C.28:4.10.1, or a sufficient bound. Match precision to the requested result and any choice it informs. Separate computation or sampling error from uncertainty about model and parameters.

**Could the difference be better determined than either outcome?** When several accounts still fit, derive the two consequences **within each account**. Keep every shared mechanism, input condition and parameter fixed across the comparison unless the intervention changes it. If either calculation leaves several solutions, establish which pairings the question and model permit. Form the contrast for each permitted pairing before bounding it across accounts.

For a difference, subtracting an independent upper bound on the second outcome from a lower bound on the first gives a lower bound. To claim it as a minimum, establish that one admissible comparison attains both limits together. Try instead to show directly which outcome must be at least as large, or to bound the terms left after cancelling a shared contribution (§5.2). If the required inequality holds throughout, it can settle that part of the choice. To show the choice really can go either way, find admissible comparisons on the two sides of its boundary. Check equality according to the decision rule.

#### C.28.MR:4.6 - Return the result and reopen only what changes it

Return the consequence with its replacement, assumptions, comparison and horizon as needed. Equations may suffice for a question about the model. For a question about the work, explain what the replacement means there, what follows for the result in question and under what conditions. To act on it, establish who can make the change and how. Use C.28 for a referenced conclusion.

For a device or organization, match action to replacement and check omitted interactions that could change the answer. B.5.MPC connects physical account, mathematics, computation and observations. Seek evidence where it could change the use.

Revisit the affected derivation when parameters, scope or mechanisms change. Has the same claim retained its grounds? A new event time may change the continuation, a different disturbance the joint input law. Return the supported consequence to [the advice that depends on it](https://fpf.tools/C.11.DUA:4.2.2). If investigation and action must both succeed, [design their order together](https://fpf.tools/C.28.IE:4.2). A common recommendation can leave a question about the mechanism open ([C.28.CM §4.5](https://fpf.tools/C.28.CM:4.5)).

