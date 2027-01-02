---
chunk_kind: "child"
pattern_id: "C.29"
pattern_title: "Mathematical Lens Use"
section_id: "C.29:4"
section_title: "Solution - selected answer"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29/C.29__006_solution-selected-answer.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.29 — Mathematical Lens Use"
  - "C.29:4 — Solution - selected answer"
line_start: 79772
line_end: 80381
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.15.4"
  - "A.19"
  - "A.3.3"
  - "A.6.0"
  - "A.6.1"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.P"
  - "A.6.RCD"
  - "B.3"
  - "B.5.MPC"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.18.1"
  - "C.19.1"
  - "C.2.P"
  - "C.26"
  - "C.27"
  - "C.27.TA"
  - "C.28"
  - "C.29.1"
  - "C.29.2"
  - "C.29.3"
  - "C.29.BB"
  - "C.29.PO"
  - "C.31.ASAP"
  - "C.39"
  - "E.10"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.18.1"
  - "E.19"
  - "E.8"
  - "F.19"
  - "F.9"
  - "G.10"
  - "G.2"
  - "G.5"
  - "G.9"
keywords:
---

### C.29:4 - Solution - selected answer

#### C.29:4.1 - Construct and test the correspondence

1. **Recover the work the mathematics must support.** Start from the question, a request or a difficulty in the work. State what you are trying to establish or construct. For a calculation under stated assumptions you can start there. For a proposed use, trace the work to the step that needs the result. Find out who will use it and which choices remain open. Try two possible outcomes of that step to see what the answer must distinguish. Establish which cases to cover, over what period if time matters, and with what precision. Where readings of the task differ, state what follows on each set of premises or establish which reading applies. An explanation needs a derivation connecting the premises to the outcome. To construct a way of working, establish who or what can perform the operations and how the results fit together. A controller can calculate a command using a scale that a technician has checked on the instrument. The calculation can guide the action when the scale applies to that controller and instrument. For a particular execution, use or obtain the result of that execution. To keep a service working as conditions change, determine which property must continue to hold and what those responsible can observe and do in time. Try continuing with the ordinary account. The first comparison, prediction or construction you cannot yet make suggests a use for mathematics. For an unfamiliar representation, [start from the way it was made](https://fpf.tools/C.29:4.1.4).
2. **Construct a representation for that use.** Try expressing a dependence you found in the work. A known law may already relate the quantities. To find a candidate, use [§4.2b](https://fpf.tools/C.29:4.2b). When the answer depends on composition, hold a part fixed and vary how the whole uses it. Then hold the reported whole fixed and vary how its parts produced it. Which variation could change the required result or the grounds for explaining it? Follow each relevant kind through its own constituents. The stages specified by a method, the operations performed on one job and the records of those operations can have different compositions. Connect them by the relations the work requires. Ask whether the question concerns what holds for each constituent, how one affects another or what they produce together. At each relevant scale, keep distinctions on which that use depends. Try treating the remaining cases alike and work the proposed inference. Restore a distinction if cases so grouped require incompatible results or different grounds the recipient needs. Across different models for the same inquiry, identify the alternatives each admits and which conclusion transfers in which direction. Stop when the correspondence supports the work. C.39.SA develops this choice when the range is open. Several representations can suffice. If a mathematical object is still missing, retain the candidate and the next useful construction or observation.
3. **Establish the correspondence.** Name a relation in the work before giving it a mathematical name. For a proposed dependency, trace what one operation supplies and how another uses it. Find how that dependence would appear in the representation. Conversely, start with a term or link in a representation and [find out what in the work could justify it](https://fpf.tools/B.5.FM:4.3). Show how a practitioner obtains the inputs and interprets the result. Justify the direction of inference. Identify anything added for the calculation alone. Distinguish analogy, a fitted representation, simulation and an exact map for the relations or operations specified. State the assumptions, scale and context.
4. **Test the mathematical step you intend to use.** For instance, to count different jobs by adding the lengths of two lists, check how the entries were selected. If the lists together include just the jobs of interest, each exactly once, every job contributes one to the sum. A missing job and a duplicate could also give the right total by accident. In general, compare doing the work and representing its outcome with performing the proposed operation on the representation. Establish the agreement you need throughout the claimed range. For an estimate, justify the accuracy. Try changing a detail the representation omits. If the work then calls for a different answer, recover that detail or narrow the claim. If the calculation allows extra options, check which way the argument runs. Suppose every way of doing the work appears in the calculation at its actual cost. A lower bound on cost over that wider choice then holds for the work. To offer a plan, try carrying it out on paper. Who could know what to do at each choice, and how could they act together in time? Establish that the plan can be realised. C.29.1 §4.5 develops the comparison.
5. **Do the mathematical work.** Calculate, derive, construct or demonstrate the obstruction. For a missing computational formulation or procedure, use C.29.2; for an unsettled connection to an executing system, use C.29.3. Return the result through the correspondence to the working question. A statement that a queue “exposes bottlenecks” is not yet the bottleneck calculation.
6. **Return the result to the work.** For an explanation, show which relation and premises make the claimed outcome follow. For a construction, return the object or operations and establish the properties required of them. For an execution, apply those operations and return the result actually obtained. For continued use, check first whether the recipient still needs the same result. Trace how changes in the work or its surroundings affect preparation, execution or interpretation. Show how to maintain or restore the result now needed. For a conclusion about an actual system, establish how the observations were made and why the rule and assumptions apply there. To use the same mathematics for a different job, [build that correspondence afresh](https://fpf.tools/C.29:4.1.4). If a choice is required with several states still possible, an action that works in all of them can suffice. A later observation can support different actions when it reaches the chooser in time. A bound or an existing result can complete the commission. Use :4.4 when someone needs to recover the reasoning.

##### C.29:4.1.1 - Transfer the result through the operations

A source operation or result is available, and you need to use it through another representation. Use **C.29.1 - Mathematical Result Transfer** to recover the operation and its permissions, compare performing then mapping with mapping then performing, and test whether choosing another represented source case changes the answer.

Its Solution constructs a transferable consequence, a justified bound or a specific repair of the correspondence. It also separates a receiving operation that gives a useful relaxation from one whose result can be realized as a source action. The reservation and route-cost entries in :7.1–:7.2 lead to its worked constructions.

##### C.29:4.1.2 - Construct a computation for the question

The needed answer is identified, but the available representation and operations do not yet explain how to obtain it. Use **C.29.2 - Computational Formulation** to select the distinctions retained in computational state, construct a procedure or solver formulation, establish the claimed result and estimate the cost that matters to its use.

**Can we always answer from the encoded value?** Work back from what the recipient must be able to establish or do. In each possible situation, keep the answers that warrant that finding or let the recipient achieve that effect with the means available (§4.1.3). An encoding may give the same value to several situations. With no further information, a rule using that value alone must return one answer acceptable in *all* of them. Intersect their sets of acceptable answers ([C.29.1 §4.4](https://fpf.tools/C.29.1:4.4)). If a situation has no acceptable answer even when fully known, trace what rules each one out (§4.1.3). Check whether the effects the recipient needs can be achieved together. If every situation admits an answer but the intersection is empty, the encoding loses a distinction the recipient needs. This can happen even when every pair has an answer in common. Look for which situations rule out each answer. Try distinguishing those situations in the encoding or by an observation available in time. Repeat the comparison for each resulting group. A common answer per value suffices for independent choices. If choices must fit together, check that one rule meets those conditions too. Where participants decide separately, find local rules that work together. Under a deterministic rule, the same information available to a participant at a choice must lead to the same action ([C.32.LCA §4.4](https://fpf.tools/C.32.LCA:4.4)). We still need an affordable way to compute it.

##### C.29:4.1.3 - Realize the computation and read its result

A computation is available, but how a concrete system performs it is unsettled. Use **C.29.3 - Computational Realization** to connect input preparation, system actions and result interpretation, then compare the required result with the interpreted execution. For a design calculation, the comparison uses the supplied system model; a claim about an actual run uses its observations.

For each available instruction, follow preparation, execution and readout in each situation it could face. To guarantee the effect, keep the instruction in a situation only if it can be executed there and every admitted execution gives an acceptable result. Use these sets of instructions in §4.1.2. If a situation has none, a finer description of that situation alone cannot help. Can the device produce the effect even with the correct command? If a physical limit rules it out, change the arrangement or the plan. If the representation loses an attainable choice, return to [C.29.2](https://fpf.tools/C.29.2). If every situation offers a choice but the choices have no common member, look for information the executor could obtain in time ([B.5.MPC §4.3](https://fpf.tools/B.5.MPC:4.3)). A new way to act can also restore a common choice. A narrow command field may allow rescaling at both ends within tolerance or splitting a command where the actions compose (C.29.3 §5.1).

##### C.29:4.1.4 - From a representation back to the work, then to another use

**Start with what you have.** If the work is to study the representation itself, its construction rules can be enough. If you have only a diagram, calculation or trained model and no argument yet, start with a mark you can read or an output you can obtain. If you have neither, inspect the legend, a worked run or the controls. If even its use is unknown, [look for a question you could investigate with it](https://fpf.tools/B.5.FM:4.3). For an existing argument take a mark, value or operation it uses. Follow it back to the rule, observation or transformation that produced it. Follow it forward to what someone takes it to mean. A witness to the work, the instructions in force and the actual records may answer different questions. For a proposed model, state the interpretation you intend and work out how someone could test it.

**Try a competing reading.** Trace the steps by which an entry could have been made. Look for two points at which someone could have recorded the same kind of value. Look for a case in which the proposed origins predict distinguishable entries after allowing for uncertainty. Match independent observations to that same case on comparable scales. Check other plausible origins before accepting the match. If needed and authorised, try varying one source while holding the other fixed. To apply a present test to an earlier record, establish which recording rule operated then (§7.6). If several readings still fit, give what follows on all of them and keep the rest conditional.

**Use the method in another setting.** Carry over the operation and the reason it worked. Start again from what a practitioner there needs to do. Find how they can supply the inputs. Then work back from the proposed use of the mathematical result. To identify what it applies to or to act on it, they may need a source the calculation never used. Try leaving out a contribution that made the corresponding step possible in the first practice. If the step still works, look for what replaces that contribution or why the step needs less here. Test the proposed omissions together, including the replacements you would have to use at the same time. Check what else could prevent it even with all those contributions. Locate or arrange the events and observations on which you plan to rely.

For a finite nonempty set of prerequisites that stay available, the last to become ready determines the first possible start if they suffice together. If a prerequisite can lapse, find the start times that would keep it available for as long as needed. Do this for each prerequisite under one feasible arrangement and take the times common to all. When you can choose among arrangements, repeat for each and collect the resulting starts. Combining the times for each prerequisite first could make a start look possible by relying on incompatible arrangements. If no start survives, the proposed start conditions cannot be met together. Otherwise check whether there is a first possible start and whether work would actually start then (E.7 §4.1).

**What can we promise now?** First suppose the booking leaves the possible situations and the information due to reach the scheduler unchanged. For each situation keep the combinations of arrangement and start time that work there. If only the time is due now and the scheduler can freely pick an arrangement after learning the situation, keep the times available in every situation. If both choices are due now, keep only combinations available throughout. With partial information at the later choice, fix a proposed time. Group situations by everything the scheduler could tell at the later choice. Include the possibility of no timely report. Within each group cross out every arrangement ruled out by even one situation in that group at the proposed time. Any remaining arrangement will serve throughout the group. If none remains, each prescription would fail in at least one situation still possible then. Where the scheduler can choose independently for different groups, this gives a way to keep the promise exactly when every group leaves a choice. Where a standing agreement links the choices, keep only combinations permitted by that agreement. Try other times where this fails. Reverse the choices when the assignment comes first. If an early choice affects what can happen or what the scheduler will learn, derive both afresh for each early choice. If someone else makes the later choice, group the possibilities afresh by what that participant can tell then, including what the booking reveals. Check that those responsible [can make and carry out the choices in time](https://fpf.tools/C.27.RTA:4.4) (§4.1.2). See §7.6 for a transfer between practices.

To teach the transfer between practices, show how you found the relation in the first practice and how to look for it or bring it about in another. [C.47](https://fpf.tools/C.47) shows how to explain that reasoning in ordinary language. If an explanation in words requires the reader to reconstruct a formula, supply its interpretation and show how to use it, or teach the reasoning directly in the practice ([A.6.3.RT.OE.LR §4.4.1](https://fpf.tools/A.6.3.RT.OE.LR:4.4.1)). The same marks can have different uses. Different constructions can serve the same purpose.

#### C.29:4.2 - Mathematical Lens Use Principle

Use a mathematical representation when you can justify a useful step through it. For instance, an order in a list lets you infer which job finished first if the jobs were listed in order of completion and the list resolves the difference in time. Identify the differences that the representation leaves out and the conclusions they affect. A proof under mathematical assumptions establishes that consequence inside the model. Reliance on the phenomenon additionally requires the correspondence and application conditions to hold; prediction and other model-bearing uses require their validation under :4.5a.

**Two comparisons.** To use a model of an existing process, trace what in the work determines the outcome. Check whether each condition the model uses is required in the work and whether those conditions suffice together. Where they differ, derive what comparison or bound still holds. To compare proposed changes, derive the consequences under each set of assumptions (§7.6). To predict the effect in practice, establish which other operating conditions each change could affect. State the property at issue and how far the comparison takes you. Include a warning about a mistaken use when a reader could plausibly make it (F.19 §4.4).

#### C.29:4.2a - When mathematicalization pays

Introduce a representation when it changes what can be derived, compared, observed, constructed or ruled out for the working question. An adequate ordinary calculation may already supply the answer. If no useful consequence or next inquiry follows, keep ordinary prose or the domain result; no C.29 output is required.

#### C.29:4.2b - Discover a candidate from the working cue

**What will someone do with the answer?** Look at what they checked before accepting it or why they went back to the source. If the use is still open, take one difference you can detect. [Look for work that stalls or takes extra effort](https://fpf.tools/B.5.FM:4.3) because someone has to tell those cases apart. Compare what they could do with and without that information. Check which uses the work calls for.

If you start with an observation, trace how it reached you. Use an account of the work, its instructions or a demonstration to look for a step that could affect what happened, what was recorded or both. Propose how the observation might have arisen. In each account, try changing the work while keeping the reporting procedure fixed, then changing the reporting alone. If a check changes the work, [trace that effect too](https://fpf.tools/C.26.1:4.4). What could a witness, independent record or instrument show in each case? Compare those predictions with the evidence already available. Where the explanations still fit, derive what follows across them. They may already support the same action. If a difference still matters, [work out what a further observation could settle](https://fpf.tools/C.28.CM:4.6) before arranging it. To devise a change, follow the intended effect back to a step you can influence.

**What should I represent?** Keep one use fixed. Vary something you had to look up or expect someone to check, along with anything that must change with it. Could the recipient still have the same information yet need different conclusions, actions or grounds? Trace the difference back to where someone could detect it.

Now keep one case fixed and vary the use. Take a request the recipient may change later or a choice they can make afresh. You can represent the way the answer depends on it. For a comparison, vary the things compared as the work permits. The combinations that pass form a relation. To find a match, hold one participant fixed and test each candidate on a short list. For one exact answer per request, [try recovering a property of the case from the answers](https://fpf.tools/C.29.1:4.4).

To find a mathematical operation, try the move in the practice first. Express its effect on what you kept. If this takes another fact, find how to obtain it and, for repeated use, [keep it current](https://fpf.tools/C.29.1:4.4). For instance, follow one handover and draw an arrow for a permitted transfer. Following arrows in succession can suggest a route. If the recipient needs two deliveries together, trace what would happen with just one. Before planning a route, show which operation needs both deliveries and by when. Trace where each comes from and whether both can be available then. Represent the dependence on the pair so that a route supplying just one cannot count as sufficient. Try the rows below by the operation you need, or use a closer construction from your field. The menu is informative. Identify the elements and conditions of the construction you choose. Alternatives in a row can require different structures. The shared test is :4.1.

| Working cue | Candidate structure and first mathematical work | Conditions that can change the use |
| --- | --- | --- |
| Waiting, backlog, throughput | Queue or flow network: identify stations, routing, arrivals, service and waiting; derive a capacity bound or waiting relation. | Check discipline, batching, rework, finite buffers and station availability before applying the result. |
| State change, trajectory, stabilization or control | State space, Markov model, ODE or control model: name state, transition law and constraints; add an observation map when the receiving use needs it. | If you keep only the current group, can you still predict the probabilities of the next groups ([C.29.1 §4.4](https://fpf.tools/C.29.1:4.4))? A.3.3 supplies dynamics semantics; C.27.TA and C.27 apply to the temporal aspect and temporal-use claim being made. |
| Conditional independence or computational-boundary cue | Probabilistic graph, Markov blanket or active-inference model: state variables, conditional-independence assumptions, observation/action partition and model boundary. | Recover a separately claimed physical interface, component or agency condition through its direct pattern. |
| Dependency, interface, composition or change of algebra | Try composing two steps. Check that the first can supply what the second needs. For a step needing several inputs together, a directed hyperedge can indicate all of them as its sources. Consider a graph, hypergraph, category, operad, optic or semiring according to the operation you need. Recover its own operands and laws: for example, vertices and incidence for a graph; objects, morphisms, identities and composition for a category; or the two operations and their laws for a semiring. Test the composition or transform used. | Match what passes between steps to what the second can use. Check which inputs, relations and results still correspond after the operations are composed or transformed. Classical, tropical, Fourier–Laplace or Legendre transforms can change the retained law; F.9 applies when cross-context semantic correspondence is needed. |
| Local-to-global flow or balance | For additive accounts start with C.29.BB. For a field consider a boundary operator, exterior derivative, divergence or Stokes-like construction: name domain, boundary, field/form/flow, local operator, boundary conditions and source or conservation balance. | The chosen domain law and regularity assumptions must support the global inference. |
| Local rule with no global extension | Cohomology, closed/exact distinction or another obstruction: identify the cycle/cocycle, equivalence class, local closure and failed global witness. | Use the obstruction to delimit this transfer; the failure does not select the rival model or identify a cause. |
| Sameness under transformations | Group action, symmetry, invariant or equivariant representation: take a change that could leave the question intact. Apply it to the data and work out how the answer would have to change. Check the proposed rule for the transformations claimed, including the case where the answer stays the same; derive a conservation link only under its theorem's assumptions. | State coordinate details and distinctions lost; a physical conservation claim needs its domain basis. |
| Extremum, trade-off, potential or dual view | Variational, Lagrangian/Hamiltonian, action, energy, free-energy, loss, value or entropy functional; constrained optimization or Legendre/convex duality. Name variation space, constraints, boundary conditions and stationarity/extremum or dual transform. | Whether a system follows that extremum is a separate dynamics or causal question. |
| Similarity, distribution shift, population or shape movement | Metric, topology, order, embedding, coupling or optimal transport: define neighborhood/distance or transport plan, conserved mass and cost; calculate the comparison. | State what is transported and lost. C.16 supplies a used measurement/comparability construction; a policy effect or fairness claim needs its own argument. |
| Scale transition, coarse behavior, universality or knee | For an order, establish the relation (C.29.PO §4.1). For a claim across levels, check what must carry over (C.29.PO §4.4). For an RG or fixed-point argument: name scale variable/window, coarse-graining rule, fixed point or attractor, basin/regularity assumptions and invariant or exponent. | Return to the microdescription when an omitted distinction matters. C.18.1, C.19.1 and C.31.ASAP supply the separately claimed scale-law, method preference and architecture preference results. |
| Self-reference or a universal evaluator | Diagonal, self-application or fixed-point construction: specify encoding, evaluator/self-map, tested universal claim and exact obstruction. | A recursive-looking loop alone does not establish a no-go result. |
| Uncertainty, missing observation or next sample | Probability/information measure, Bayesian workflow, BED/OED, active learning or Bayesian optimization: state variables, priors/likelihood, utility or information criterion, design/acquisition variable and estimation method. | Check prior-data conflict, predictive mismatch, estimation cost, uncertainty and robustness to model/noise error; use the result within its validation boundary. |
| Recoverable structure under a resource bound | MDL, epiplexity or another code/measure: name source episteme/trace, observer, admissible model/coding scheme and execution bound; distinguish selected structure from residual description. | Apply the correspondence and observation/postulate boundary in :4.2c; return to source when the discarded structure matters. |
| Learning update, curvature or optimization trajectory | Information geometry or a learning-dynamics model: specify update variables, metric/noise relation and the property being calculated. | If you combine states to save memory, [check what you can still predict](https://fpf.tools/C.29.1:4.4). For the test with transition probabilities, first establish a fixed Markov law on a finite set of states. What else does the next update depend on? Establish the mapping to the particular learning process before using the result beyond the formal model. |
| Nonlinear dynamics needing a tractable observable | Koopman/operator, DMD or system-identification construction: select observables, operator and approximation; derive the forecast or diagnostic consequence. | Finite closure and predictive/control validity need checking; A.3.3 and C.27 supply the dynamics and temporal-use conditions. |
| Learned scientific representation or surrogate solver | Neural operator, latent representation, embedding or world model: specify function/state/field mapping, observation map, training or simulation regime and resolution policy. | Apply :4.5a's learned-lens and validation conditions, including generalization scope and approximation loss. |
| Intervention, policy effect or counterfactual | SCM, causal graph or micro-to-macro causal abstraction: specify assignment/intervention, outcome and preserved or approximated intervention/counterfactual structure. | C.28 supplies identification and causal-use justification; an associative graph or latent manifold may not answer this question. |
| Probe, order or context effect with incompatible frames | Quantum-like or contextual-probability model: identify the contextual obstruction that still changes inference or action after the ordinary subject patterns. | Apply C.26's adequacy conditions. A physical quantum claim additionally needs the relevant physics and observations. |
| Storage, computational or realizability limit | Count represented objects and operations; apply a resource bound or constructive/impossibility argument. | Recompute for the alternative representation. A valid rejection of one implementation does not yet supply a feasible replacement. |

For a constrained extremum or stationary construction, construct or reuse a family of allowed candidates and calculate the resulting change in the target quantity. Distinguish an improving candidate, a necessary stationary condition and a justified optimum; carry the resulting conclusion and its assumptions into the working question.

For a symmetry argument, follow the transformation through the problem's data, conditions and required answer. Derive the transferred solution, restriction or obstruction to selection, and say which problem that consequence answers.

When a balance must be constructed or its boundary changes, C.29.BB identifies the additive quantity, included stores and crossing transfers. It combines compatible accounts and returns the total, a bound or the missing contribution.

For a first candidate, compare with ordinary prose, direct observation or the accepted domain model before a broader survey. When the question is a tradition-scale source synthesis, use G.2; C.29 needs only the candidate or rival relevant to this working question.

When expected information gain determines which observation to obtain, choose a feasible way to estimate it. If density approximations are used, allocate samples between fitting them and computing the expected gain. In high dimensions, consider reducing the parameter or observation space and account for the information lost by that reduction. Compare estimation cost and error with the distinction needed for the choice. [Li, Baptista and Marzouk (2026)](https://arxiv.org/abs/2411.08390v3) develop these sample-allocation and dimension-reduction choices.

When a relation is meant to support “higher”, “at least” or “throughout these levels”, C.29.PO constructs the order and tests that inference. C.39.SA:4.1 follows a dependence between scales. C.29.PO:4.4 distinguishes that reasoning, repeated application, a flow of effective models and physical invariance.

#### C.29:4.2c - Bounded-observer structural-information lens

Use this subcase when a mathematical lens estimates, compresses, codes, compares, or otherwise exposes how much selected structure a bounded observer can recover from a description, relation trace, generated graph, model, or reusable-structure accounting result. Typical examples include MDL-like two-part codes, epiplexity-style extracted-structure estimates, compression-complexity comparisons, and information-functionals over relation graphs.

`C.2.8` defines extractable structural information for the episteme, the particular expression conveying it and the observer under stated conditions. When this lens output is used to estimate that characteristic, state how its mathematical objects, admissible models, selected structure and resource bound correspond to that expressed account, observer and comparison conditions. A comparison that uses an adequate domain method directly needs no mathematical lens.

For an epiplexity estimate, distinguish the selected model's description length from the residual data description, the model-execution bound from estimation effort, and conditional model information from all familiar structure a reader can recover. To claim that an observer can recover a particular dependency, show how they could recover it within the budget. The estimated number of bits alone does not identify that dependency. State which distinctions needed in use the estimate leaves open. Use the existing fields for the source, correspondence and limits. The formal model and its application conditions are explained in `C.2.8:4.6`; a numerical measurement claim also uses `C.16`.

Content to recover for this use, in the sufficient form selected under :4.4:

```text
MathLensUse.StructuralInformationLensUse@Context:
  TargetPhenomenon:
  SourceEpistemeOrTraceRef:
  BoundedObserverRef or observerBoundary:
  CandidateMathObject:
  LensMappingMode:
  PreservedStructure:  // For any dependency you claim the observer can recover, give the operation and resources needed.
  LostStructure:       // Give a difference lost for this use, show how to recover all you need, or state what the estimate leaves unresolved.
  VisiblePayoff:
  ObservationBoundary?:
  PostulateBoundary?:
  SourceReturnCondition?:
  LensUseBoundaryValue:
  declaredLensUse:
  StopCondition:
  blockedLensOverread?:
```

When the target is a physical, organizational, or project-world situation, the account must say whether the structural-information claim is observational, postulated, simulated, or only a description-local compression. When the lens is used in architecturing, `C.30` governs architecture as EntityOfConcern, `C.30.ASV` governs structural-view adequacy, `C.30.AD` governs architecture descriptions, and `C.31` or `C.31.RSA` governs modularity or reusable-structure accounting. `C.29` records only the declared lens use: which dependencies or operations the observer can recover, how to do so and what remains outside that use.

#### C.29:4.2d - Architecture-local lens descriptions

Architecture work may use C.29-local descriptions for graph, flow, control, structural-information, RG or coarse-graining, and multilevel-learning or frustration lenses.

| Local C.29 description | Candidate mathematical object | Visible payoff | Stop condition |
| --- | --- | --- | --- |
| `MLU.Description@ArchitectureGraphDSM` | typed graph, hypergraph, DSM, DMM, or MDM matrix | which items are directly connected or grouped under the stated rule. To predict how a change will spread, check how each recipient would respond. To locate a bottleneck, compare demand with available capacity | for semantic interface correctness, compositional quality, or an architecture decision, apply the pattern for that separate claim |
| `MLU.Description@TransformationFlowStructure` | graph, morphism-family, wiring, matrix, or network expression over a selected `TransformationFlowStructure` | flow topology, crossings, carried relations, and path slices without hidden scalarization | for a Work occurrence, gate decision, or evidence claim, apply its subject pattern |
| `MLU.Description@ArchitectureLCA` | a graph that groups functions by control responsibility and represents their connections, or a multi-rate model with an update rule for each controller | Where the design assigns a target to a regulator, show which function sets it and how it reaches the regulator. Different update periods alone identify no such assignment. A timing claim also depends on when measurements arrive and outputs can change. | Stability needs the dynamics and the conditions of operation. A causal-use question also needs its C.28 grounds. |
| `MLU.Description@EpiplexityStructuralInformation` | bounded-observer structural information or two-part code | Compare the selected model description with the residual. To claim a dependency is recoverable, show how this observer could obtain it within the budget (§4.2c). | establish any utility, assurance, out-of-distribution guarantee, or causal-proof claim through its subject pattern |
| `MLU.Description@RGArchitecture` | scale map over architecture descriptions, fixed-point or basin metaphor, or declared coarse-graining map | Check which relations still support the inference after grouping and where a finer distinction changes it. A metaphor can suggest this test. | a literal physical-RG claim requires its domain theory |
| `MLU.Description@MultilevelLearningFrustration` | multilevel learning over structurally renormalizable descriptions, frustrated optimization landscape, or variational residual model | residual-reducing architecture moves across declared scopes or composition scales | a project-wide optimization claim requires a separately justified global function |

`MLU.Description@RGArchitecture` applies only when the use names a declared aggregation scope, scale variable or scale window, coarse-graining rule, which relations or operations still justify the inference across scales, which distinctions are lost and when to consult the finer account, declared use, and stop condition. Include a blocked overread only when it passes F.19's plausible-reader test. If the claim becomes a scale-preference claim, `C.31.ASAP` governs the architecture preference side; C.29 keeps the declared mathematical-lens use.

Content of an RG architecture description, using an adequate existing account where available:

```text
MLU.Description@RGArchitecture:
  TargetPhenomenon:
  CandidateMathObject:
  LensMappingMode:
  ScaleWindow?:  // Always state the aggregation scope and the scale variable or range, here or in the mapping.
  CoarseGrainingRule:
  PreservedStructure:  // Name the property or dependence you use. Show how to follow it after grouping.
  LostStructure:       // Try different arrangements or values that give the same grouped description. State which effects it cannot show.
  VisiblePayoff:
  SourceReturnCondition?:
  declaredLensUse:
  NextLensUseAction:
  StopCondition:
  blockedLensOverread?:
```

For architecture work, a common RG-shaped candidate object is:

```text
A_l = (Holons_l, FunctionalRelations_l, FlowRelations_l, ControlRelations_l,
       ModuleRelations_l, InterfaceSpecificationRefs_l, DependencyEdges_l,
       WorkMethodRefs_l, EvidencePackageRefs_l, QualifierRefs_l)

R_l : A_l -> A_{l+1}
```

`InterfaceSpecificationRefs_l` contains only `U.EpistemeRef` values that resolve independently identified `InterfaceSpecification` epistemes under the identifying rule located at A.6.M. The references, their resolution, and the specification content remain separate; changing a lens token or retargeting a reference does not edit the specification.

The index `_l` selects the aggregation scope declared for this representation. State which parts form the whole at that scope and which distinctions the coarse-graining rule leaves open for the requested inference. The index can group system components while the referenced work or specification concerns a different whole. Use the relation to that work or specification when its result supplies a premise. Return to the finer account when a distinction it retains changes the conclusion.

`MLU.Description@MultilevelLearningFrustration` applies only when the use names declared composition scales or declared scopes, a mapping between them, conflicting constraints or residuals, the relations and operations still usable after mapping and the distinctions lost, and the nearest neighboring FPF pattern for any measurement, causal, evidence, assurance, work, selected-set, or decision claim.

Content of a multilevel-learning and frustration description, using an adequate existing account where available:

```text
MLU.Description@MultilevelLearningFrustration:
  TargetPhenomenon:
  CandidateMathObject:
  LensMappingMode:
  PreservedStructure:  // Trace a restriction on what the parts can do together into the model of the whole, or give the relation used here.
  LostStructure:       // Keep the mapped result fixed. Try varying a demand on one part, adjusting others if necessary. Identify any conflict the result would hide.
  VisiblePayoff:
  declaredLensUse:
  NextLensUseAction:
  SourceReturnCondition?:
  StopCondition:
  blockedLensOverread?:
```

Declared lens use: triage, explanation, candidate generation, rival-lens comparison, scale-window reasoning, source-return triggers, and architecture-decision rationale only when the neighboring pattern defines or constrains any non-C.29 claim.

Return to the source or stop when the mapping, the range of scales, the relation you relied on or the evidence for it no longer supports the use. A causal-proof, assurance-score, or necessary-complexity-growth claim needs its own argument and source basis. Apply `C.11`, `C.28`, `B.3`, `C.16`, `G.5`, or the applicable stakeholder or ethics pattern when its respective non-C.29 claim is current. Include a project-wide-optimizer or other blocked overread only when it passes F.19's plausible-reader test.

#### C.29:4.3 - Use boundary

Use C.29 for a consequential choice or transfer of mathematical representation. Ordinary equations, data structures and accepted domain models remain usable directly when no such issue is open. A separate causal, measurement, dynamics, semantic-bridge or other claim uses its subject pattern under :4.4.6.

In discovery prose, name the correspondence established. Use **structure-preserving representation** when you can show which relations or operations correspond, in which direction and why (§4.1); name equivalence or identity only when that stronger relation has been established.

#### C.29:4.4 - Record the result for its receiving use

First complete or delimit the mathematical move in :4.1. Record the question, the mathematical object, how it represents the work, which relations you can use and which differences it hides, the consequence and the next action when another reader or later reliance needs them. Choose the smallest sufficient form below; a form does not replace a missing construction, derivation or observation.

**One reliance rule.** A conditional derivation, diagnostic comparison or reusable explanation may remain a MiniCard when it retains the same object, assumptions, correspondence, loss and narrow use, and its consequence is used to understand the model or choose the next inquiry. A FullCard is required when the result is relied on as an adequate model of the phenomenon for prediction, an operational or consequential decision, model adoption, benchmark or assurance input, Bridge-dependent reliance, or transfer as a reusable model to further cases. It then needs the applicability, rival and validation information relevant to that reliance. Publication or repetition of the same conditional explanation alone does not change its class.

Keep adequate existing domain/model documentation and refer to it; FullCard means a recoverable full account, not recopying that information into a blank form. Reassess the same rule whenever the intended use or reliance changes.

Application output classes:

| Output class | Output | Use condition | Required content |
|---|---|---|---|
| `NoMathLensUseNeeded` | No C.29 output; keep the ordinary local result or Plain orientation | Accepted local mathematics or didactic language makes no separate lens-use claim requiring resolution. | Finish with the local result. A short `NoMathLensUseNeededNote` is useful only when a proposed or disputed lens use needs an explanation; it is not a certificate required for ordinary local mathematics. |
| `LensCandidateNote` | `MathLensUse.LensCandidateNote` | A problem whose next lens-use action can depend on a mathematical lens is stable enough for a first candidate lens, but no adequate mathematical object has been named yet. | `TargetPhenomenon`, `ProblemStructureCue`, `CandidateLensFamily`, optional `CandidateMathObject?`, `WhyThisLensCouldHelp`, `ExpectedVisiblePayoff`, `ObservableOrControllableCue?`, `NextLensUseAction`, `OrdinaryRivalOrFallback?`, `StopCondition`, `NextMathLensUseOutput`. |
| `OneLine` | `MathLensUse.OneLine` | A concrete object and correspondence can support a bounded first inspection or repaired phrase; adequacy for further reliance remains open. | `TargetPhenomenon`, `CandidateMathObject`, `LensMappingMode`, `PreservedStructure`, `LostStructure`, `VisiblePayoff`, `NextLensUseAction`, optional `ObservationOrReadoutNeeded?`, `OrdinaryRivalOrFallback?`, `StopCondition`. |
| `MiniCard` | `MathLensUse.MiniCard` | Conditional derivation, diagnostic comparison, choice of a next inquiry, or reusable explanation within the same declared assumptions and losses. | `OneLine` content plus the mathematical result (`MathematicalResult`, §4.6), `LensUseBoundaryValue`, `declaredLensUse`, optional `blockedLensOverread?`, a principal rival when comparison affects the current use, and `RivalLensRelation?` when that relation is needed. |
| `FullCard` | `MathLensUse.FullCard` | Reliance on the result as an adequate phenomenon model under the rule above. | Full `MathLensUse.Card@Context`, using existing references where adequate, plus the applicable overlays and receiving subject-pattern result. |
| `NeighborGoverningPatternNote` | `NeighborGoverningPatternNote` | The next action concerns a separately governed question. | Name that question and follow its receiving action in :4.4.6. |

See §7.6 for the choice of a candidate, the evidence for a correspondence and a conditional comparison. For a sustained rate or a deadline, derive the relevant consequence under §4.4.2.

```text
MathLensUse.OneLine := {
  TargetPhenomenon,
  CandidateMathObject,
  LensMappingMode,
  PreservedStructure,  // Name the dependency in the work and show how to read it here (§4.6).
  LostStructure,       // Say which distinctions or operations are lost, or show how to recover all those needed for this use.
  VisiblePayoff,
  NextLensUseAction,
  ObservationOrReadoutNeeded?,
  OrdinaryRivalOrFallback?,
  StopCondition
}
```

For `MathLensUse.OneLine`:

- `VisiblePayoff` says what the lens makes visible, such as a bottleneck, invariant, obstruction, incompatibility, loss boundary, or diagnostic split.
- `NextLensUseAction` states the reader's next action within the result's limits, such as computing a local quantity, comparing only inside a declared structure, running a validation slice, applying a neighboring pattern, keeping the phrase as local metaphor, or removing the phrase from claim-affecting use. If the result already answers the question, say where to stop.
- `ObservationOrReadoutNeeded?` names the missing observable, readout, assignment, outcome, validation slice, or scale point needed before the repaired line makes the stated action usable.
- `OrdinaryRivalOrFallback?` records a relevant available alternative when its comparison changes selection or use: ordinary prose, accepted local domain theory, direct measurement, a causal model, a queueing model instead of a quantum-like metaphor, an `A.19` space declaration instead of `C.29`, or an `F.9` bridge instead of category-like wording.

If two mathematical lenses already change the next action at this cheap-output class, add one ordinary-language note about the disagreement and use `MathLensUse.MiniCard` or `MathLensUse.FullCard` before claiming a reusable rival-lens relation.

No extra rival is required for an already justified conditional result; if a consequential choice lacks a known adequate fallback, retain that limitation rather than invent one.

```text
MathLensUse.LensCandidateNote := {
  TargetPhenomenon,
  ProblemStructureCue,
  CandidateLensFamily,
  CandidateMathObject?,
  WhyThisLensCouldHelp,
  ExpectedVisiblePayoff,
  ObservableOrControllableCue?,
  NextLensUseAction,
  OrdinaryRivalOrFallback?,
  StopCondition,
  NextMathLensUseOutput
}
```

`MathLensUse.LensCandidateNote` records a first candidate. The next result may be ordinary work with no further C.29 output, `MathLensUse.OneLine`, or the result of the neighboring subject pattern. Retain a no-lens or neighboring-pattern note only when its explanation is useful.

Do not use `MathLensUse.OneLine` with an empty `CandidateMathObject`. If the candidate object has not yet been named, use `MathLensUse.LensCandidateNote` first, keep ordinary prose, or write a `NeighborGoverningPatternNote` when a non-lens claim is being made.

Cheap stop: if the mathematical phrase does not affect any claim beyond orientation, do not use the full card. If the first output is `NoMathLensUseNeededNote`, that is a successful `C.29` result, not an underfilled card.

##### C.29:4.4.1 - Output set and declared-use boundary

Use the single output/reliance rule in :4.4. The form states the mathematical account; a used empirical, causal, semantic-bridge, assurance or decision result additionally needs its subject-pattern basis in :4.4.6.


`LensMappingMode`, `LensUseBoundaryValue`, and declared lens use are separate fields.

| Lens-use aspect | Question it answers | Where it is recorded |
|---|---|---|
| Mapping construction | Follow one operation in the work. Locate what represents its participants, how to obtain its result and what that representation cannot tell you. Give the construction used (§4.1). | `LensMappingMode`, `PreservedStructure`, `LostStructure`, and any `ScaleWindow?` or `CoarseGrainingRule?`. |
| Lens-use boundary value | What limited lens-use value is declared for this use? | `LensUseBoundaryValue`, validation overlay when validation use is being claimed, and neighboring evidence or assurance patterns when their claims are being made. |
| Declared lens use | What can the working reader now do, and when must the use stop or return? | `declaredLensUse`, `NextLensUseAction`, `StopCondition`, optional `blockedLensOverread?`, and named governing FPF patterns. |

`LensMappingMode` names construction, not permission. Typical local values include `representation`, `abstraction`, `quotient`, `coarse-graining`, `embedding`, `homomorphism`, `isomorphism`, `functor-like transfer`, `simulation`, and `learned or fitted representation`. A broad family name such as graph, field, category, geometry, quantum-like, variational, or Bayesian is only a prompt. Show how the particular construction expresses the relation used in the argument and what it leaves out.

`LensUseBoundaryValue` declares only a limited lens-use boundary:

| `LensUseBoundaryValue` value | Declared use | Stop or neighboring-pattern condition |
|---|---|---|
| analogy-only prompt | orientation, hypothesis generation, recognition cue | decision, assurance, causal claim, or publication as established model |
| diagnosticOnly | finding a candidate obstruction, bottleneck, mismatch, missing state variable, or rival-lens split | prediction, decision, causal use, bridge substitution, assurance, or ontology without the neighboring-pattern result named by value |
| formal derivation inside accepted theory | local explanation or theorem-backed transfer when assumptions hold | empirical claim without observation or evidence |
| simulation | candidate model and scenario exploration | real-world causal or predictive reliance without validation |
| empirical fit | local prediction inside validation regime | out-of-regime generalization and causal use |
| accepted domain theory | local domain model use | cross-context ontology import |
| SoTA-echo candidate | structured exploration and lens-use testing | accepted FPF law, assurance, release, or foundation claim |
| mechanized proof | formal property under assumptions | real-world adequacy unless assumptions and evidence hold and any needed semantic Bridge is established |

State the declared lens use in `declaredLensUse` and its stopping or return boundary in `StopCondition`. Elegance, familiarity, source prestige, and mapping type supply no substitute for that declaration. Include `blockedLensOverread?` only when it passes F.19's plausible-reader test.

##### C.29:4.4.2 - From lens to local action

**What must a model of proposed work retain?** Start with the quantity that would settle the choice. A sustained rate depends on how much work each completion requires from each shared resource. For each resource, obtain a lower bound on its average use per completion at the required mix. Over a long run with bounded initial work in progress, multiply the proposed rate by that bound. Compare the product with an upper bound on the supply per unit time. If demand still exceeds supply, the rate is impossible. Meeting each bound leaves open whether the resources can be used together. For a deadline, derive the completion times from what must be ready together at each start, including the availability of the resources left by preceding work. Count the completions by the deadline. One feasible schedule shows that the work can finish. For a guarantee, identify who controls each start. Can they choose in time so the deadline holds for every continuation still allowed? A change that brings a completion forward can leave the sustained rate unchanged (§7.6). For an actual count, a complete record of completions may suffice. See §4.4.6 for the additional grounds each use needs.

**Which contributions can I recover, construct or commit?** For an additive result, fix a contribution and ask whether the rest can supply the difference. Given the total, [recover the possible contributions](https://fpf.tools/C.29.1:4.4.1.2). To produce it, [construct a selection that attains it](https://fpf.tools/C.29.2:4.3.1). To start before the required total arrives, [keep first actions that leave every required difference attainable](https://fpf.tools/C.29.3:4.3.1). If the first action changes what can follow, derive the remaining choices from that action. At each later choice, can one continuation still work for all totals the chooser cannot yet distinguish (§4.1.2)?

**When storage rules out a representation.** Count the entries that must coexist, allow for their sizes and compare with the available space. If they do not fit, work back from the requested output to the distinctions that must survive each operation (C.29.2 §§4.2, 4.6). For example, at 16 bytes each, `2^50` complex amplitudes for 50 qubits require `2^54` bytes, or 16,777,216 GiB. This rules out that dense array in 64 GiB. Ordinary storage arithmetic needs no lens card. What observable is required? [C.29.2:5.3](https://fpf.tools/C.29.2:5.3) derives a smaller representation under restricted operations. For another domain or approximation, obtain the algorithm, cost and accuracy. Check conversion and losses through [A.6.3.RT:4.1][fpf-a6-3-rt-4-1-ref].

##### C.29:4.4.3 - No-lens entry: choosing a first candidate lens

Use this when a mathematical construction could help but no adequate object has been named. Recover the working cue and the consequence needed, choose a plausible construction from :4.2b or a domain Method, and obtain its first object or relation through :4.1. A `LensCandidateNote` can retain that proposal and the next useful action. Compare an available ordinary fallback when it can settle the choice; broaden the search only for a remaining consequential question.

Even when the calculation works, what did the practitioner have to decide before using the answer? [Look for what the calculation took as given](https://fpf.tools/C.47:4.1). Who could establish it and get it to whoever needs it in time? If the difficulty is not yet articulated, use `C.2.LS`, `A.16`, `A.16.1`, `B.4.1` or `B.5.2.0` for the missing contribution. A concrete observation, variation or model sketch can help articulate the question; do not require a completed mathematical object to begin that inquiry. Construct a measurement or experiment only when the receiving question needs that result.

##### C.29:4.4.4 - First C.29 entry cases

For E.11-style first-entry recognition, distinguish the working entry case before choosing an output:

| First entry case | What the working reader met | First `C.29` answer |
|---|---|---|
| Pre-articulation cue | Something feels structurally wrong, but the needed claim or question is not yet clear. | Use the appropriate language-state or inquiry operation in :4.4.3. A concrete model sketch or observation can contribute; a formal lens-use conclusion waits for its object, correspondence and consequence. |
| A question that could benefit from a model | A problem situation is stable enough for mathematical help, but no `CandidateMathObject` has been named. | Try a construction (§4.4.3). If needed, keep a `MathLensUse.LensCandidateNote`: `ProblemStructureCue` -> `CandidateLensFamily` -> `NextLensUseAction`. |
| Under-specified lens | A phrase such as field-like, graph-like or quantum-like leaves it unclear what mathematical object to use, how it would represent the work or which distinctions it would show or hide. | Trace a step in the work to the relation the term might express. Try representing that relation and deriving the needed consequence (§§4.1, 4.2b). Keep a `LensCandidateNote` while the object is missing. Use `OneLine` only after the object and correspondence can be supplied; otherwise keep ordinary prose. |
| Useful lens with overread | A useful conditional result is presented for a use its assumptions or correspondence do not support. | Narrow the claim and use the corresponding class in :4.4, or establish the fuller reliance through its required basis and receiving subject pattern. |
| Ordinary local math | A Markov kernel, ODE, graph data structure, or accepted domain theory appears inside its local domain use. | Stay with the local pattern and finish its result without a C.29 note or card. A separate proposed or disputed transfer retains the explanation, lost-condition examination, and validation required by that use. |
| Wrong first pattern | A mathematical construction is offered for a question about measurement, meaning or cause, or the subject method still lacks the needed representation. | Identify the missing result (§4.4.6). Use the subject method directly if it suffices. Use §4.1 for a missing construction or transfer and take its result back to that question. |

##### C.29:4.4.5 - False-positive bank and entry stops

An ordinary ODE in physics, a Markov kernel in local stochastic dynamics, a graph data structure, an A.19 distance/topology/order/embedding, a category-theoretic proof internal to its domain, or a one-off teaching metaphor needs no C.29 output merely because mathematics appears. The same applies to Markov-blanket wording used only to recognize a physical interface or boundary already recovered through its subject pattern.

Enter C.29 when a separate representation or transfer issue affects the result: unexplained waiting may need a queue construction; an important comparison may need a distance with explicit losses; transferring the same graph between contexts may need both mathematical correspondence and F.9 semantics. A learned representation used for scientific explanation needs :4.5a's observation and validation conditions. For an inference across levels see C.29.PO §4.4. For a scaling law or scale preference use the corresponding argument in :4.4.6.

If no stable structural question can yet be stated, continue only the useful articulation or inquiry identified in :4.4.3. An inconclusive candidate, a rejected lens, an ordinary local answer and a receiving subject-pattern result are all useful stopping points.

##### C.29:4.4.6 - Subject-pattern boundary table

Use this table when the mathematical result contributes to a separately governed question. Name that question and the first receiving action; cite the existing result when it already supplies the needed basis.

`CandidateMathObject` names the mathematical object used in the representation. State its correspondence and preserved and lost structure in the accompanying account.

For a relation claim with clear participants and meaning, apply the current direct relation pattern's rule and use its result. If a case fact is unavailable, try to construct a case consistent with what you know. Resolve conflicting evidence before drawing conclusions that depend on it. Apply the rule across the possibilities still open and give any conclusion justified throughout that nonempty range. Where the answers differ, trace the difference back to the missing fact and leave the dependent claim open. Use `A.6.P` when the relation or participant meaning remains unclear; use `A.6.RCD` only after recovery when no current direct predicate can state the needed claim. Explicitly identify an obtaining relation occurrence under its direct identity rule only when a receiving claim or operation must distinguish that occurrence.

Use `A.6.0`'s FormalSubstrate profile when a separate declaration of vocabulary, laws, imports and applicability is needed. Apply `A.6.1` for mechanism import or realization of that declaration, and `E.18.1` when accepted problem-side material needs the declaration carried into later work. The same mathematical object may be designated in several epistemes or uses; select the subject pattern for the object and claim.

| Object or claim being made | Governing FPF pattern | C.29 contribution |
|---|---|---|
| mathematical-lens use | `C.29` | Names the C.29 discipline: candidate mathematical object, lens mapping mode, what the representation lets us establish about the subject, distinctions it omits, the mathematical result, `LensUseBoundaryValue`, declared lens use, any justified blocked overread, and stop or return condition. |
| durable reusable names beyond pattern-local fields | `F.18` | Cite when `MathLensUse` names become durable beyond C.29-local use. |
| broad wording and epistemic precision restoration | `F.19`, `E.10`, `C.2.P` | Use F.19 for ordinary precise-plain-language repair, E.10 for cues and unresolved wording, and C.2.P for unresolved epistemic meaning. |
| relation precision, arity, polarity, needed-claim derivation, and slot structure | The direct relation pattern; `A.6.P` for unresolved relation or participant meaning; `A.6.RCD` for a needed claim with no suitable current predicate; `A.6.5` for reusable typed participant declarations | C.29 applies only if a mathematical object represents the settled claim or derivation and changes the stated lens use. |
| object, description, and carrier distinction | `A.7` | Identify the subject, mathematical object and representation or carrier; establish the correspondence used, including identity or equivalence when that stronger relation holds. |
| dynamics state space and transition law; temporal aspect | `A.3.3`; `C.27.TA` for the temporal aspect | Supply the imported or contested representation and its losses to the stated dynamics/temporal question. |
| `CharacteristicSpace`, slots, topology, order, and metric-space distance overlays | `A.19` | C.29 applies when a separate correspondence or transfer issue in the overlay affects the intended use. Publication alone does not create that issue. |
| local choice among available options | `C.11` | Supply the bounded mathematical result or rival-lens note to the option comparison; use `C.11` for the `ChoiceResult` or local choice record. |
| selected method, method-family selection, `U.WorkPlan`, performed `U.Work`, work-result record, or work-relevant appearance-based reliance repair | `A.15`, `A.15.1`, `A.15.2`, `A.15.4` and `G.5` for method-family dispatch | Can contribute method-relevant lens use; method, plan, performed Work, and any result record stay with their direct patterns, while A.15.4 only repairs reliance on a misleading appearance. |
| evidence relation, source currentness, provenance, evidence carrier, or model card or datasheet used as evidence | `A.10` | States `LensUseBoundaryValue` only; evidence relations and provenance remain A.10 matters. |
| assurance, readiness, reliability, release confidence, safety, trust, or engineering justification | `A.15.5` for work-entry readiness; `A.10` for evidence reliance; `B.3` only for a named assurance claim; the direct domain pattern for other readiness, reliability, release, safety, trust, or engineering-justification claims, plus relevant G patterns when their claims are made | Treats declared lens use as possible input only; mathematical elegance does not raise assurance. |
| measurement conditions, comparability or evidence | `C.16` for measurement and direct comparability, `A.17` and `A.18` for the Scale and any preference, `A.10` and `G.6` for provenance | State the resulting limit on mathematical use in `LensUseBoundaryValue`. Follow any evidence locator to the grounds the use requires. |
| explanation-facing rendering or generated explanation use | `E.17.EFP` | States mathematical-lens use for the mathematical explanation used inside the rendering; explanation-use discipline stays with `E.17.EFP`. |
| bounded comparative review unit | `E.17.ID.CR` | States declared lens use for a mathematical comparison construction or rival lens when that construction affects the comparative review use. |
| same-EntityOfConcern representation transition | `A.6.3.RT` | C.29 applies only if the representation shift imports a contested or use-affecting mathematical lens. |
| coarsened rendering with narrower declared lens use and source-bearing reopen | `A.6.3.CSC` | C.29 applies only if the coarsening depends on mathematical abstraction, quotienting, or coarse-graining. |
| cross-context meaning, bridge kind, direction, CL, loss, and substitution | `F.9` | Reference the Bridge and its separate bounded-use claim; keep Bridge semantics in `F.9`. |
| causal-use question or verdict | `C.28` | Block causal overread or cite a `C.28` application or `CausalUseSupportResultRef`. |
| forecast, rate, trajectory, rhythm, recovery, convergence, stabilization, temporal window, or rate-change used as sufficient for a use | `C.27` | Can state a prediction-relevant or distinction-relevant mathematical-lens use; temporal-claim adequacy stays with `C.27`. |
| scale-law and Bitter-Lesson preference claims | `C.18.1`, `C.19.1`, `C.31.ASAP` | Cite scale-window, scale-law, BLP, or architecture scale-preference evidence when scale behavior, general method scale preference, or architecture scale preference is being claimed. |
| quantum-like modeling | `C.26` | Treat `C.26` as C.29-compatible specialization, not as full-card inheritance for every QL-lite note. |
| selected-set result declaration, parity or benchmark result use, source harvesting and synthesis, Part-G shipping, or publication | `G.5`, `G.9`, `G.2`, `G.10`, `E.17`, and `E.24.PUB` | Use `G.5` for selected-set result declaration, `G.9` for parity or benchmark result use, `G.2` for source harvesting and synthesis, `G.10` for shipping Part-G outputs, `E.17` for a source-backed publication face and return to source, and `E.24.PUB` for an actual publication occurrence and availability. Supply the bounded mathematical result or rival-lens note with its declared use as input. |

#### C.29:4.5 - `MathLensUse.Card@Context` shape

The full card collects the account needed for a declared reliance under :4.4. `MathLensUseOutputRef` may reference any applicable C.29 output; its use does not require a FullCard. Local naming conditions are in :6.1a.

Read `MathLensUse.Card@Context` through three aspects:

| Aspect | Fields or refs | Boundary |
|---|---|---|
| Selected mathematical representation and lens mapping | `CandidateMathObject`, `LensMappingMode`, `PreservedStructure`, `LostStructure`, `MathematicalResult` | Names the selected mathematical object and the representation or correspondence used for the C.29 account. |
| Use boundary and validation | `LensUseBoundaryValue`, `ValidationUseOverlayRef?`, `LearnedLensOverlayRef?`, failure case, uncertainty or approximation note | States the lens-use boundary value for this lens use. |
| FPF use and boundaries | `declaredLensUse`, `StopCondition`, `blockedLensOverread?`, `BridgeRefSet?`, `CausalUseDisposition?`, `AssuranceUseDisposition?`, `ExportPolicyRef?` | States what the reader may do, when to stop or return, and which governing FPF patterns define or constrain neighboring claims. |

```text
MathLensUse.FullCard base fields:
MathLensUse.Card@Context := {
  TargetPhenomenon,
  entityOfConcernRef?,
  BoundedContext,
  CandidateMathObject,
  LensMappingMode,
  PreservedStructure,  // Name a relation or operation in the work. Explain how it is represented and justify the direction of inference.
  LostStructure,       // Identify distinctions or operations unavailable here, their effect on this use, or the grounds for recovering all you need.
  MathematicalResult,
  LensBoundedPredictionOrDistinction?,
  LensUseBoundaryValue,
  declaredLensUse,
  StopCondition,
  blockedLensOverread?
}
```

Conditional fields apply only when the corresponding neighboring claim, claim-bearing use, or publication use is being made:

```text
MathLensUse.FullCard conditional fields := {
  DynamicsRef?,
  TransitionLawRef?,
  ObservationMapRef?,
  ScaleWindow?,
  CoarseGrainingRule?,
  SourceReturnCondition?,
  PublicationUseClassification?,
  PrincipalRivalLens?,
  RivalLensSet?,
  RivalLensRelation?,
  ValidationUseOverlayRef?,
  LearnedLensOverlayRef?,
  BridgeRefSet?,
  CausalUseDisposition?,
  AssuranceUseDisposition?,
  ExportPolicyRef?
}
```

**Plain card gloss.** Read the account as an argument for why this representation supports this consequence for the intended use, and which changed condition would defeat that use.

#### C.29:4.5a - Conditional overlays

Apply overlays for the reliance selected in :4.4. A conditional calculation states and checks its mathematical assumptions. A claim that a model is adequate for the phenomenon additionally requires the relevant validation. For a fitted or learned representation, recover its data, mapping and approximation conditions; generalization and validation claims require the corresponding grounds when they are made.

```text
MathLensUse.ValidationUseOverlay@Context :=
⟨
  ClaimUse,
  ValidationRegime,
  EvaluationSlice,
  ApproximationOrUncertaintyNote,
  KnownFailureCaseOrCounterexample?,
  SensitivityOrRobustnessNote?,
  DomainOfApplicability,
  OutputChangeCondition?
⟩
```

Use the validation overlay for the FullCard reliance in :4.4: prediction about the phenomenon, an operational or consequential decision, adoption of a model, benchmark/assurance input, Bridge-dependent model reliance, or transfer as a reusable phenomenon model. This includes a scientific claim of model adequacy. A published explanation of a conditional derivation needs its derivation and assumptions; it does not require a claim of empirical adequacy. `LensUseBoundaryValue` alone is insufficient for the stronger reliance.

Use the evidence appropriate to the claim. Verification checks whether the equations, algorithm or implementation deliver the specified mathematical behavior. A proof can cover an input class. A comparison with a known solution can expose an implementation error or establish an error estimate for the conditions tested. Validation examines whether the model represents the phenomenon well enough for the proposed use. Calibration estimates parameters or aligns a readout using observations. Agreement on the observations used for calibration can establish that fit. For a prediction under changed conditions, examine evidence for predictive accuracy there. An explanation shows how the representation makes a distinction intelligible. [NASA-STD-7009B, §§4.2.3–4.2.6](https://standards.nasa.gov/sites/default/files/standards/NASA/B/1/NASA-STD-7009B-Final-3-5-2024.pdf).

Recover known failures and counterexamples relevant to the proposed use, and perform the failure or robustness examination that use requires. Where no counterexample is known, do not manufacture one or treat its absence as validation.

**What outcome was the forecast about?** Identify the plan and the response to the forecast assumed in the prediction. Compare forecasts for the same target against observations that represent that target. Choose a proper scoring rule to reward honest probability assessments in expectation under a fixed outcome law. State which direction is better. [Gneiting and Raftery (2007)](https://sites.stat.washington.edu/raftery/Research/PDF/Gneiting2007jasa.pdf) cover logarithmic scores for predictive densities and quadratic scores for probabilities.

For a binary event with probability `q`, the expected Brier loss for a report `p` is `q(1 − p)² + (1 − q)p² = (p − q)² + q(1 − q)`. A smaller loss is better. At fixed `q`, reporting `q` minimizes it. When the report can change what happens, identify who or what responds to it. Use the probability `q(p)` of the event under that response in place of `q`. Now even the second term can change with the report. At an interior point where `p = q(p)` and the response is differentiable, the slope of expected loss is `(1 − 2p)q′(p)`. If it is nonzero and nearby reports on both sides are allowed, one of them has lower expected loss. See [Oesterheld et al. (2023), §§2–3](https://proceedings.mlr.press/v216/oesterheld23a/oesterheld23a.pdf#page=2) for the distinction between a self-consistent forecast and a score-maximizing one.

A warning about the original plan may lead to its revision ([C.43 §4.1.1](https://fpf.tools/C.43:4.1.1)). To check that forecast, look for comparable work carried out under the original conditions. If only certain plans survive a warning, account for that selection or bound the missing outcomes (C.28 §4.4). The revised plan supplies observations under different conditions. To evaluate the warning as a way of managing work, compare the consequences of the two ways of planning, including proposals dropped before execution ([C.28 §4.3](https://fpf.tools/C.28:4.3)).

```text
MathLensUse.LearnedLensOverlay@Context :=
⟨
  DataOrTrainingRegime,
  ObservationMapRef,
  GeneralizationClaim?,
  DiscretizationOrResolutionPolicy?,
  ValidationRegime?,
  ApproximationOrUncertaintyNote,
  StopCondition
⟩
```

Use the learned-lens overlay when the mathematical object is fitted, learned, latent, simulation-trained or otherwise derived from data. Identify what the representation is being used to obtain. A description of the fitted data can remain at that scope with grounds for its claimed fit; an assertion about new cases needs its stated generalization claim and supporting validation. Making these fields conditional does not reduce the validation required for the phenomenon-model reliance in :4.4.

For `DataOrTrainingRegime`, identify the data's origin, what the collection includes and omits, how observations were collected and transformed, and the relevant use limitations. Use those facts to qualify the result and any proposed generalization. [Datasheets for Datasets](https://arxiv.org/abs/1803.09010v8) supplies questions for recovering these conditions; select those relevant to the present use.

Use the following learned-lens stop variants when the declared use reaches the corresponding boundary. Include a separate guard only when it passes F.19's plausible-reader test:

| Tempting overread | Stop condition form |
|---|---|
| out-of-distribution generalization | no generalization outside the declared validation regime |
| causal mechanism | no causal mechanism claim without `C.28` and evidence relation |
| latent dimension ontology | latent coordinate or factor is not an entity kind without separate ontology and evidence |
| unobserved-variable recovery | no recovery of hidden variables beyond the declared observation map and validation slice |
| benchmark superiority | no benchmark or selector superiority outside the declared evaluation slice and relevant `G.*` record |
| assurance or release use | require the corresponding assurance, release, or reliability result under its direct subject pattern; use `A.10` for evidence reliance, `B.3` only for a named assurance claim, and relevant G patterns for their claims |

```text
MathLensUse.CausalAbstractionCheck@Context :=
⟨
  LensMappingMode,
  InterventionStructureStatus ∈ {preserved, approximated, notPreserved, unresolved, notClaimed},
  CounterfactualUseStatus ∈ {preserved, approximated, notPreserved, unresolved, notClaimed},
  C28ApplicationRef?
⟩
```

This is not a first-class causal abstraction card. It is a lightweight check: when `LensMappingMode` is abstraction, quotient, coarse-graining, macro-model, or simulation, and `declaredLensUse` would include intervention, policy, counterfactual, or causal explanation, apply `C.28` for causal-use question and verdict.

For causal explanation through a learned representation, state which variables and interventions correspond between the models, then compare their results under those interventions. For approximate agreement, specify the similarity measure, the distribution of evaluated interventions and the way similarities are aggregated. Decoding a variable from an activation shows that the decoder can recover it; a claim that the variable affects the model's behavior needs the intervention comparison. [Geiger et al. (2025), §§2.4, 3.2 and 3.6.3](https://jmlr.org/papers/v26/23-0058.html) develop these distinctions.

#### C.29:4.5b - Repair decision table

| Failed or missing item | Required repair |
|---|---|
| no `CandidateMathObject` | If the work needs a lens, try expressing a dependence that would let you take the missing step (§4.2b) and name the `ProblemStructureCue`, a promising family and a next step that could discriminate (`MathLensUse.LensCandidateNote`). Where none would help, use the domain account directly. |
| no `LensMappingMode` | Recover how the representation was made (§4.1.4). If all you have is a resemblance, use it to suggest a construction. Justify that construction before relying on it. |
| no `PreservedStructure` | Go back to the step the inference relies on. Name the relation in the work and what represents it. Try the operation in both accounts and check the direction of inference (§4.1, C.29.1 §4.3). If the argument fails, narrow or withdraw the claim that depends on it. |
| no `LostStructure` account | Follow one entry or operation back to how it was produced. Try producing the same representation from different inputs or by different steps. Compare what the user can conclude, justify and still do. If every required distinction and operation remains available, show how to recover them throughout this use. C.29.1 supplies the comparison. |
| no invariant, obstruction, distinction, or payoff | Try the step the reader needs to take (§4.1). If the phrase helps identify a relation to investigate, retain it for that purpose. Otherwise omit it. |
| no `LensBoundedPredictionOrDistinction` where decision, prediction, or model selection is being claimed | Suspend the dependent prediction, choice, adoption or assurance use; downgrade to analogy-only if no declared lens-use consequence is named. |
| evidence is analogy-only | Block decision, publication-as-established-model, assurance, release, and causal use until the evidence, validation and any other grounds required for that use have been established (§§4.4.6, 4.5a). |
| no `LensUseBoundaryValue` | State the supported use and its boundary in ordinary wording or the field. Suspend only reliance whose boundary remains unresolved. |
| causal, intervention, policy, or counterfactual overread | Apply `C.28` or block causal use. |
| cross-context meaning, export, or substitution overread | Apply `F.9` when the export or substitution needs semantic correspondence between local senses; otherwise use the direct subject pattern. Block unsupported export or substitution. |
| scale, universality, knee, exponent, or scale-advantage claim | Apply `C.18.1` for scale-law adequacy, `C.19.1` for general method scale preference, or `C.31.ASAP` for architecture scale preference when that claim is made; otherwise keep the lens local and bounded by stop condition. |
| assurance or release use | Apply the direct release pattern, `A.10` for evidence reliance, `B.3` only for a named assurance claim, or relevant G patterns for their claims; block unsupported assurance or release use. |
| `StopCondition` is generic | Name the condition for narrowing or stopping, a no-lens exit, or source-return trigger. Include a blocked overread only when it passes F.19's plausible-reader test. |

#### C.29:4.5c - Reopen a used result

**What changed since the last use?** Follow each affected inference to its next use. Retain independent results.

| Change | What to reopen |
|---|---|
| Validation fails, weakens or leaves the intended regime | Update `LensUseBoundaryValue` and the failure case. Keep predictions within the revised limit. Narrow or stop use where the grounds no longer suffice. |
| A rival changes the next action | Add `PrincipalRivalLens?` and `RivalLensRelation?` or replace the lens for that use. |
| New purpose or reliance | Reapply :4.4. Keep unchanged conditional explanations small. For a phenomenon model or consequential reliance use FullCard with the relevant validation or receiving result. |
| A source changes the choice of lens, limitation, validation or use | Under :4.5d mark superseded or contradicted uses. Update `SourceUseRelation`, `LensUseBoundaryValue` and `OutputChangeCondition?`. Replace, narrow, demote or retire claims that lost their basis. |
| Compression loses a needed distinction or you can no longer recover what survived from the variables, cases, observations, mechanism or episteme | Block the unsupported use. Where possible recover the missing basis (`SourceReturnCondition?`) and restate `PreservedStructure` and `LostStructure`, or narrow the use or lower the output class. |
| A new or changed claim or basis in measurement, time, causation, bridging, scale law, evidence, assurance, selection, benchmarking, decision, release or work | Name the governing subject pattern (:4.4.6) before giving any C.29 result. Apply it for that claim. Otherwise return just the mathematical prediction under its conditions, distinction, obstruction, diagnostic limit or stop. |

Given only a term such as *field-like*, *quantum-like*, *category-like*, *manifold*, *entropy*, *RG*, *graph* or *embedding*, an AI assistant should first recover the intended use. When the object remains open, try expressing a dependence in that work and derive a consequence the user can check (§4.2b). For an actual inference give the object, correspondence, preservation, any relevant loss, consequence and limit (§4.4). Use an adequate subject calculation directly.

C.29 edge-case boundary results:

| Edge case | Required result |
|---|---|
| mechanized proof of a model property | State assumptions and proven property; empirical evidence or assurance use stays with `A.10`, `B.3`, or relevant G patterns. |
| simulation-calibrated lens | Scenario exploration is allowed; prediction, decision, or counterfactual reliance needs validation and the neighboring-pattern result named by value. |
| latent-space visualization | Use learned-lens overlay and stop latent ontology, causal mechanism, or unobserved-variable recovery unless separately governed by the neighboring pattern governing that claim. |
| isomorphism or equivalence claim named by value | Justify the claimed relation under its actual definition or narrow the claim and revise `LensMappingMode`. For an isomorphism give a map and its inverse. For each relation that matters, show that related elements still stand in that relation after applying either map. For each required operation, compare mapping its result with performing the corresponding operation on the mapped inputs. Verify all the requirements in the definition being used. A weaker relation may still justify some conclusions. |
| several representations contribute to one result | Identify what each supplies and how its result can be used with the others. Where they describe the same case, match its configuration, time or other shared condition. Where one supplies an input to another, establish that the receiving operation accepts its meaning and range. Derive the conclusion using those connections. A proof about one representation can suffice when its correspondence already settles the question. C.37.MM:4.1.1 and MMP.18:4 develop these connections. |
| lens becomes accepted domain theory | Keep local domain theory with the domain pattern; durable FPF naming or kind change needs `F.18`, `C.3`, `F.8`, and `E.9`. |
| mathematical notation shift only | Use `A.6.3.RT` unless mathematical-lens use changes the declared use. |
| coarsened explanation | Use `A.6.3.CSC` for source-bearing return, narrowed use, and coarsened rendering; cite C.29 only for abstraction adequacy. |


#### C.29:4.5d - When a source changes the used result

`C.29` separates source-use relations from source-use disposition. `Adopt`, `Adapt`, `Reject`, and candidate-stress-test disposition say what FPF does with the source; `SourceUseRelation` says what work the source may perform inside a C.29 application.

Local `SourceUseRelation` slot discipline:

- source material reference or locator;
- declared C.29 output, lens-use boundary, or `LensUseBoundaryValue` affected by that source;
- source-use disposition for the substantive use: adopt, adapt, reject, candidate stress test or recognition cue;
- currentness, supersession, contradiction, narrowing, or demotion condition;
- output-change condition for the C.29 result;
- stop or return condition, and any blocked overread that passes F.19's plausible-reader test.

| `SourceUseRelation` | Declared `C.29` use | Use boundary or return |
|---|---|---|
| `recognitionCue` | Help the reader notice an invariant, obstruction, symmetry, duality, state variable, scale cue, or comparison cue. | For evidence, truth, ontology, a causal-use verdict, assurance, or release confidence, establish that separate claim and its basis through its subject pattern. |
| `candidateLensPrompt` | Suggest a first candidate lens family or mathematical object to test against the problem cue being repaired. | Test a candidate cheaply when it could change the next lens-use action; require use of that lens only after its contribution is established. |
| `adequacyControlSource` | Justify using a relation through the representation, identify what it leaves out, set limits, design a validation or decide when to use another pattern. | Satisfy C.29's field requirements and the applicable subject pattern for the resulting claim. |
| `validationBoundarySource` | Constrain the declared validation regime, evaluation slice, uncertainty, failure case, or domain of applicability. | An evidence relation, assurance claim, benchmark result, or release confidence requires its own basis and subject-pattern result. |
| `acceptedDomainTheory` | Permit local use inside a domain where the theory is already the governing local formalism. | For cross-context ontology import or broader transfer, establish the needed evidence relation and a stop condition; apply `F.9` when semantic correspondence between local senses is needed. |
| `proofUnderAssumptions` | Justify a formal property under stated assumptions. | A formal proof can support a real-world-adequacy claim only when its assumptions, observations, and evidence relation are also established, together with any needed semantic Bridge. |
| `negativeExample` | Expose failure, obstruction, non-transfer, counterexample, or stop condition. | Scope the result to the demonstrated failure and its return condition. |
| `rivalLensSource` | Name a principal rival lens or relation that changes the bounded lens-use action being made. | Keep the principal-rival choice bounded to the current lens-use action. Undertake a literature review, or establish a selector or benchmark result, only for that separately current question. |


#### C.29:4.6 - Field meanings

| Field | Meaning selected for `C.29` | Boundary guard |
|---|---|---|
| `TargetPhenomenon` | Plain entry prompt naming the phenomenon or situation to be understood. | |
| `entityOfConcernRef?` | Reference identifying the subject of the lens use when the receiving claim or operation needs that identity. | An ordinary account may name the subject directly; supply the reference when the receiving episteme or operation requires it. |
| `BoundedContext` | Context in which the lens is claimed to work. | Cite `F.9` when the use needs semantic correspondence between local senses. |
| `CandidateMathObject` | Concrete mathematical object, structure, formal position, learned representation, or local formalism. | Broad family labels are prompts until narrowed. |
| `LensMappingMode` | How the representation was constructed (§4.4.1), including the link between what it contains and the subject. | Cross-context transfer uses `F.9` when bridge semantics are being claimed. |
| `PreservedStructure` | Name the relation in the work and show how to read or use it in the representation. For a start that depends on several prerequisites see §4.1.4 and its application in §7.6. | Establish why that calculation or other operation works in the required direction (§4.1). An additional prerequisite can turn a predicted start into a lower bound. |
| `LostStructure` | Trace the account back to the work. Try changing what happened while keeping the account the same. Name differences the reader cannot detect or operations they can no longer perform. State what remains uncertain. | If the user can still make every required distinction and perform every required operation, show how. A mathematical domain may contain additional objects. Use C.29.1 to establish what you can take back to the work. |
| `MathematicalResult` | The bound, obstruction, fixed point, symmetry, conservation law, distinction or other result derived and the assumptions it needs. For an invariant, say what changes are allowed, which quantity or property you compare and why it stays the same. | In accounts using the field `InvariantsExposed`, read that field as `MathematicalResult`. Check the actual claim before treating anything as invariant. With no result yet, use the idea as a cue. |
| `ObservableOrControllableCue?` | Cheap cue naming what can be observed, read out, assigned, varied, or validated before a candidate lens can change action. Examples include arrivals, work in progress, service time, wait time, edge meaning, intervention assignment, outcome readout, observation map, validation slice, scale variable, or scale point. | When making a measurement, evidence, causal or dynamics claim, apply its corresponding pattern in :4.4.6. |
| `ObservationOrReadoutNeeded?` | Optional one-line note naming the observable, readout, assignment, outcome, validation slice, or scale point still needed before the stated bounded lens-use action is justified. | If the account of this missing item makes a measurement, evidence, causal, dynamics, or validation claim, apply the neighboring pattern that governs that claim. |
| `LensBoundedPredictionOrDistinction?` | The derived consequence used for a conditional comparison, prediction, choice or model claim. | Required when the prediction, distinction or result drives the use. State whether the consequence holds inside stipulated premises or is relied on for the phenomenon; apply :4.4 and :4.5a accordingly. |
| `DynamicsRef?`, `TransitionLawRef?` | References to dynamics defined by `A.3.3` when dynamics semantics are being claimed. | `C.29` does not define dynamics. |
| `ObservationMapRef?` | Probe, readout, or observation map when observation makes the declared lens use bounded enough for the stated claim. | Required when learned or measurement-dependent lens use is being made. |
| `ScaleWindow?`, `CoarseGrainingRule?` | Scale range and coarse-graining or compression rule when scale behavior, macro description or effective description, universality, coarse behavior, latent compression, or renormalized description is being claimed. | `C.18.1` and `C.19.1` govern scale-law and BLP evidence; the C.29 output states only how the lens remains adequate inside the declared window. |
| `SourceReturnCondition?` | Condition under which the reader must return from the compressed or coarse description to the source-domain variables, observations, cases, or mechanisms. | Required only when abstraction, coarse-graining, compression, latent representation, or macro-modeling drops source-domain distinctions that could matter to the stated use. |
| `PublicationUseClassification?` | Optional note for publication-facing use: `orientationOnly`, `explanationFacing`, `comparisonInput`, `decisionInputCandidate`, `benchmarkInput`, `assuranceInputCandidate`, or `reusableModelPublication`. | Apply :4.4 and :4.4.6 for the stated use. |
| `OutputChangeCondition?` | Condition under which this C.29 output must be narrowed, demoted, replaced, retired from claim-bearing use, or handed to a neighboring FPF pattern. |  |
| `OrdinaryRivalOrFallback?` | Available ordinary prose, local theory, measurement or simpler construction that can answer the working question. | Compare it when the choice or claimed advantage depends on that alternative; an adequate conditional result need not invent a rival. |
| `PrincipalRivalLens?` | The relevant alternative lens for the current comparison. | Start with the consequential alternative; widen the search only if the remaining question warrants it. |
| `RivalLensSet?` | Broader comparison set when a selection or superiority question requires more than the principal rival. | Publication alone does not create a selector or benchmark question; use its receiving pattern when that result is needed. |
| `RivalLensRelation?` | Declared relation between the lens in this use and the principal rival or rival set being compared. Allowed local relation values include `ordinaryFallback`, `complementary`, `sameUseLowerCost`, `morePreservedStructureHigherCost`, `lowerErrorOnDeclaredEvaluationCriterion`, `clearerExplanationForDeclaredReader`, `bridgeNeedsF9`, `causalUseNeedsC28`, `differentScaleWindow`, `differentLossProfile`, `incomparableForCurrentUse`, `blockedByStopCondition`, and `unresolved`. Examples: a queueing lens and a causal lens can be complementary for different lens-use actions; a latent manifold and a causal graph can conflict when latent axes are read causally; an RG-like lens and a micro-dynamics lens can have different scale windows. | Any superiority claim names the evaluation criterion, reader, cost, scale window, or subject pattern that makes the comparison bounded for use. For clarity, fix the inference and the preparation assumed. Trace how to derive it from each account and where either leaves a step to supply. If the claim concerns actual understanding, look for evidence in readers’ work. |
| `LensUseBoundaryValue` | Local finite lens-use boundary field. |  |
| `BridgeRefSet?` | Reference to `F.9` Bridge material when semantic correspondence between local senses is needed. | Bridge semantics stay with `F.9`. |
| `CausalUseDisposition?` | One of `noCausalUseClaim`, `causalUseBlocked`, `C28ApplicationRef`, or `CausalUseSupportResultRef`. | No causal-reference shortcut; no causal verdict from `C.29`. |
| `AssuranceUseDisposition?` | One of `noAssuranceUseClaim`, `assuranceUseBlocked`, `evidenceInputOnly`, `A10Ref`, or `B3ApplicationRef`. | No assurance verdict from mathematical elegance. |
| `declaredLensUse` | Declared lens use in this C.29 application. | Matches evidence and validation regime. |
| `blockedLensOverread?` | Optional tempting neighboring use that is blocked or governed by another subject pattern; include it only when it passes F.19's plausible-reader test. | Names the neighboring pattern when that neighboring claim is being made. `groundedLensOverread?` is an alias for this same optional value. |
| `StopCondition` | Condition for narrowing, stopping, returning to source material, or applying the direct pattern for a neighboring claim. | States the concrete boundary of the declared lens use. |
| `ExportPolicyRef?` | Reference to an applicable policy governing the intended reuse or export. | Supply it when that use is subject to the policy; publication or repetition alone creates no policy requirement. |

