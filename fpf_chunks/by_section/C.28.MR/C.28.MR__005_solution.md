---
chunk_kind: "child"
pattern_id: "C.28.MR"
pattern_title: "Derive an Intervention Consequence by Mechanism Replacement"
section_id: "C.28.MR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.28.MR/C.28.MR__005_solution.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "C.28.MR — Derive an Intervention Consequence by Mechanism Replacement"
  - "C.28.MR:4 — Solution"
line_start: 73365
line_end: 73422
dependencies:
  - "A.3.3.TR"
  - "B.5.MPC"
  - "B.5.RR"
  - "C.28"
  - "C.29.1"
keywords:
---

### C.28.MR:4 - Solution

**Choose the intervention and question → recover the mechanisms and input law → replace the selected mechanisms → solve the affected relations → obtain the requested consequence → return its interpretation and useful limit.**

These moves form a derivation. A few equations can carry the complete result.

#### C.28.MR:4.1 - Specify what is changed and what is asked

Identify the target and desired result. `do(X=x)` replaces X's equation by x. For a rule give its allowed inputs, such as readings available before the command (C.28:4.10). Specify the horizon. Setting an alarm to zero now differs from holding it there for an hour with feedback.

Does the question need one value, a comparison with another intervention or a comparison with ordinary behavior? For the **same historical case** first infer its underlying inputs from factual observations using the original mechanisms and observation procedure. Carry the compatible inputs or their distribution, with dependencies intact, into the alternative calculation. C.28 governs support for that counterfactual. A population mean alone may leave it open.

#### C.28.MR:4.2 - Recover the model that gives the replacement meaning

Write or recover each relevant mechanism in a form such as `X_i = f_i(parents, U)`. The function tells how the modeled quantity is determined by other modeled quantities and by U, the inputs left outside these mechanisms. Recover their domains and the joint distribution of U, or their given values for a deterministic calculation.

Keep the subject interpretation with the equations. An equation's left-hand side is selected by the causal account. Algebraically rearranging `I=V/R` to `V=IR` preserves the equality but does not decide which physical component an intervention replaces. In :5.2 the supply controls V and the resistor relates V to I.

Preserve common inputs and their dependence. If two disturbances arise from one shared event, retain that event or their joint law when calculating both effects. A simulation must generate one compatible joint input for a case; independent resampling of its components would change the model.

Recover only the mechanisms needed to determine the queried consequence and their relevant conditions. A missing actuator relation may prevent a physical consequence while allowing a useful comparison inside an assumed model. State that assumption where the result uses it.

#### C.28.MR:4.3 - Construct the modified model

Replace each targeted mechanism by the specified constant or function. Keep the other functions and joint input law. For randomization give the law and any dependence on existing inputs. Include changes of environment or population explicitly. State which updates or events trigger replacement (A.3.3.TR).

**If the new rule acts on the proposal, keep the computation that makes it.** Suppose ordinary work uses X = f(H, U) at history H with inputs U. Compute N = f(H, U), then set X = g(Z, N) with the information Z available before action (C.28:4.10). Use that X downstream. Drawing a fresh proposal from its marginal distribution can sever its relation to the job. Check that an authorized participant can obtain N in time to change X. If asking changes the mechanism, derive the proposal under the request and follow its other effects too. What would change if the rule used that reply rather than the ordinary proposal ([C.28.CM:4.6.2](https://fpf.tools/C.28.CM:4.6.2))?

For example, after changing which prototypes go to trial, recompute the next recommendation from the results the revised search would receive. Reclassifying past results answers a historical question. You can also apply a new admission rule to the old queue if you retained its rejected proposals and required observations. But once an earlier admission changes how later proposals are generated, the old queue no longer supplies that continuation. Keep the old proposal only where its determining conditions still hold.

For physical interventions recover all affected mechanisms. Changing a supply command and attaching a device that forces its output can have different effects on current limits and other connections.

#### C.28.MR:4.4 - Solve what the intervention query requires

For an acyclic model, evaluate the retained and replaced functions in dependency order. For a time-stepped model, propagate from its initial conditions through the selected horizon. For simultaneous equations or continuous dynamics, use the solution method and conditions appropriate to those relations.

Check the transformed relations when a replacement can change existence or select among several solutions. A solver's first returned branch may leave other admitted answers. If all admitted solutions agree on the queried quantity, that agreement can answer the question. If their answers differ, retain the possible answers, derive a useful bound, or expose the condition needed to choose among them. For a guarantee over all admitted inputs, if even one has no relevant solution, return that obstruction and repair the model or question.

For a probability claim, establish a measurable answer almost surely under the input law. Failure on a null set can leave that law determined while defeating a guarantee for every input. For a statistic alone, when solutions disagree with positive probability, check whether the requested statistic is still invariant or what rule selects a solution. A single numerical trace settles only what follows from that trace.

For a dynamically triggered jump, recover the event-order or flow/jump choice if it changes the result. A model's steady-state solution alone does not determine what happens during a transient. The hybrid-system approach discussed in :11 supplies one treatment with explicit conditions; the subject model determines which treatment is appropriate.

#### C.28.MR:4.5 - Calculate the consequence under the retained conditions

Let `Y_g(u)` be the queried output obtained with replacement g and input u. For a finite input population with probabilities `p(u)`, its mean is

`E[Y_g] = sum_u p(u) Y_g(u).`

For continuous inputs use the corresponding integral when it exists. Compare g and h under the same law. Paired simulation can reuse each joint input u. Keep its components dependent as specified. Before summing over cases look for cancellation, as in C.28:4.10.1, or a sufficient bound. Match precision to the choice. Separate computation or sampling error from uncertainty about model and parameters.

#### C.28.MR:4.6 - Return the result and reopen only what changes it

Return the consequence with its replacement, assumptions, comparison and horizon as needed. Equations may suffice. Use C.28 for a referenced conclusion.

For a device or organization, match action to replacement and check omitted interactions that could change the answer. B.5.MPC connects physical account, mathematics, computation and observations. Seek evidence where it could change the use.

Revisit only the affected derivation when parameters, scope or mechanisms change. A new event time may change the continuation, a different disturbance the joint input law. Stop at an answer or useful supported limit.

