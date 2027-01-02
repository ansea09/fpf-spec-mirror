---
chunk_kind: "child"
pattern_id: "A.3.3.TR"
pattern_title: "Construct a Rule for State Change"
section_id: "A.3.3.TR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.3.TR/A.3.3.TR__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.3.3.TR — Construct a Rule for State Change"
  - "A.3.3.TR:4 — Solution"
line_start: 14917
line_end: 15020
dependencies:
  - "A.22.CGUS"
  - "A.3.3"
  - "A.3.3.CC"
  - "B.5.FM"
  - "B.5.MPC"
  - "B.5.MPC.R"
  - "C.11.DUA"
  - "C.29.1"
  - "C.29.2"
keywords:
---

### A.3.3.TR:4 - Solution

Which effects have to fit together in one change, and which could occur instead of one another? Write the contributions separately. Identify where two relations use the same quantity at the same instant. Where the instants differ, work out what can change in between. Solve for the missing values. The same relations can give the next state from the inputs or tell us which inputs and intermediate changes could account for a result.

#### A.3.3.TR:4.1 - Choose the state, step and inputs

Name what changes and the result needed from that change. Recover the admitted states, using A.3.3.CC when their compatibility is unresolved. Separate changing values, parameters held fixed and inputs supplied from outside the model.

Choose the extent of a step. For a discrete operation, try placing another permitted operation between its parts. Could it use an intermediate effect, change a value still needed or affect an observation? If so, expose those parts unless the system prevents the interference or you can show that treating the operation as indivisible preserves the answer ([§5.1](https://fpf.tools/A.3.3.TR:5.1)). For continuous evolution, find where the law or its domain can change ([§4.3.1](https://fpf.tools/A.3.3.TR:4.3.1)).

Retain what determines the continuations you need. Compare cases with the same proposed state and inputs. If their possible answers differ, restore the missing distinction or carry the alternatives forward ([A.3.3.PI §4.2](https://fpf.tools/A.3.3.PI:4.2)). Check the progress of each operation and any values saved for later use. For a law involving higher derivatives, establish which initial values of lower derivatives are needed. When measurements refer to different times, use [§4.3.2](https://fpf.tools/A.3.3.TR:4.3.2).

For evolution over an interval, establish what information about the inputs suffices for the requested observable. Predicting a full trajectory may require an input law together with the initial state. An end value can depend only on an accumulated input, and a bound can settle a threshold. One initial input value suffices over the interval when a justified condition such as a held input makes it sufficient.

#### A.3.3.TR:4.2 - Write each contribution as a relation

For a discrete action, write its enabling condition and its relation between the values before and after the action. Write x for a value before the action and x′ for its value afterwards. Distinguish a saved value from the current one. Name what stays unchanged when the action affects only part of the state.

An action may leave several after-values possible. Keep the relation broad enough to represent them. An expression x' = f(x,u) is appropriate when the supplied state and input u determine that after-value; a relation R(x,x',u) can retain several possibilities.

For continuous evolution, state what governs each changing quantity over the interval. Use the subject law to relate its values or rates of change to the state, time and relevant inputs. Include the required initial and boundary conditions. For interacting physical parts, trace the connections ([B.5.MPC §4.2](https://fpf.tools/B.5.MPC:4.2)). At each connection establish which quantities have to agree, which are related by a constraint and what the parts exchange. For each part, relate what crosses its boundary to what changes inside it. Supply the law of the part, including any dependence on its state or rates of change.

Choose what to eliminate by asking what you need to find. In an additive balance, equal and opposite contributions cancel when you combine the parts ([C.29.BB §§4.2–4](https://fpf.tools/C.29.BB:4.2)). If you need an internal force, cut the system at that connection and retain the force in a component balance. For motion, derive which velocities and accelerations the active constraints permit. Can the connections together supply reactions consistent with that motion? Keep all solutions that satisfy their physical limits. Check other permitted modes by their own laws and conditions, especially when the assumed constraints cannot hold. Report any missing law or unresolved inconsistency ([§5.2](https://fpf.tools/A.3.3.TR:5.2)).

The form of an equation does not establish its physical applicability. Trace each term to the property, operation or interaction it represents. Under what conditions does the stated law apply? For a transfer, identify which side gains what and over which interval. Check the sign against that convention, and the magnitude and units against the rule for the amount or rate. If two couplings can yield the equation, inspect how the parts are joined and what they can transmit. Motion alone may leave this open (§5.2). When that account is missing, name the missing relation and return the conditional result already obtainable.

#### A.3.3.TR:4.3 - Combine jointly active relations and alternative actions

Impose together the relations that must hold during the same change. Use the same values for what they share, with consistent times, reference frames, signs and units. An interaction may enter two equations with opposite signs ([§5.2](https://fpf.tools/A.3.3.TR:5.2)).

When any one enabled action can take the next step, admit the successors of each. Requiring all their effects together would change the rule ([§5.1](https://fpf.tools/A.3.3.TR:5.1)).

Evaluate the conditions and effects of a local action in the shared state. For a joint step establish which version of each value the actions use and how their effects combine. Each allowed outcome must assign a consistent value to each shared variable. Carry unchanged the values untouched by the entire step. Distinguish “this action leaves the value alone” from “the value must stay fixed throughout the joint step”. The latter can exclude a change by another action.

Choose a computation that satisfies the coupled equations together. A solver can evaluate them in sequence even when the physical interactions are simultaneous. Include actual delays or sequential updates in the modeled rule when they affect the result.

For a choice among the resulting continuations, [A.22.CGUS](https://fpf.tools/A.22.CGUS) helps expose the alternatives and their conditions.

##### A.3.3.TR:4.3.1 - Combine continuous evolution with events

When the model mixes continuous evolution and discrete events, state the flow law in each mode, where that flow is permitted, each event's condition and timing, and its reset relation. A reset specifies which values change and which remain continuous.

Resolve any immediate events already due before advancing time. Follow the flow only while permitted, up to the first required event or the end of the prediction interval. For an optional event, retain every permitted time for it and the possibility of waiting as long as allowed. After each event check again for immediate events and restart from the resulting state under the applicable law ([§5.4](https://fpf.tools/A.3.3.TR:5.4)).

Resolve simultaneous events by the supplied joint rule, priority or allowed alternatives. Report inconsistent resets or missing rules. If a trigger would hold but has no first instant, or events accumulate within the horizon, establish how the model continues across the limit. Without such a rule, bound the prediction accordingly.

##### A.3.3.TR:4.3.2 - Can we use readings taken at different times to choose one action?

Two readings can arrive together even though the subject changed between measurements. An earlier reading that arrives in time for the choice can still settle it if you can work out what remains true when you act. Start from the condition the action needs and the instant when it must hold.

**Follow the subject and the record separately.** At each measurement, which states of the subject could give that reading? What could change before the next measurement? Which part of the record can the decision maker use by then?

1. Start with the possible states. From each, follow the permitted changes up to the first measurement. Keep the states compatible with the reading. Follow their possible successors to the next measurement and apply its constraint there. Continue to the time the action must work.
2. For a delayed reply, apply its constraint at the time of measurement. Follow the intervening changes again if needed. Allow the decision maker to use the reply only from the time it was available. If the request itself changes the subject, include that change. A later request can depend only on what its sender could tell at the time.
3. Carry forward every restriction from earlier steps that can still affect the outcome, including the remaining allowance for lost replies. Keep all timings consistent with the evidence. If no history fits, check the observations and the rule of change before using either.

**Could the same record call for incompatible actions?** Take everything the decision maker can tell at the choice. Bring together all the histories that would look the same then. To guarantee the result, find one action that works for every history in this group. Repeat for each group. Can the decision maker implement those choices together? If one setting governs several responses, try the available settings across all the groups they govern (C.43 §§4.2–4.3). If no single action works throughout a group, keep histories that together rule out every action. Before rejecting a real arrangement, check that these histories are possible under its actual timing, observations and constraints. Ask which step allowed the histories to diverge without the decision maker learning of it. Could another order of requests avoid that step? One way to exclude a family of schedules is to show how each can still produce a group with no common action (§5.5). Where only the combination fails, show why each schedule defeats every permitted way of linking the responses.

**Try losing the last reply.** Suppose one final choice remains. Fix everything the decision maker could learn by then apart from the last reply. In each situation still possible, could the decision maker face the same silence at the deadline? Suppose so, and suppose losing the reply leaves the available actions and their effects unchanged. Any rule that guarantees success must cope with that silence. The action it takes then would work even if the reply arrived. If there is no such action, you can rule out every last request for which the same argument holds. Check this condition again after a different sequence of replies. An earlier loss might guarantee the next delivery.

**What would a faster calculation change?** Check whether it would leave time to request another observation, choose which one to request after the first reply, or act before the subject can change again. Construct the corresponding steps and check what happens with each possible reply, including a late or missing one. Compare with using the same rule as before and obtaining the same forecast sooner. C.39 §4.3.4.1 helps choose the next question from the answer just received.

#### A.3.3.TR:4.4 - Derive a change and test the required property

**Derive a consequence.** Work from an admitted start to a successor, a rate, a short trajectory or an obstruction. Substitute what you obtain back into all the relations that must hold together. Check the inputs, initial and boundary conditions and the domain of each law. A possible step requires a predecessor, input and successor satisfying the step rule. To place it on a run, show how that predecessor can be reached and the step taken on that run.

**What could have produced the observed result?** Establish which modeled change each record can reveal. An operation can leave the recorded quantities unchanged. A pair of samples can span several changes. Check whether values taken to describe one instant could have coexisted. Apply [§4.3.2](https://fpf.tools/A.3.3.TR:4.3.2) up to the change in question and [work back from the later evidence](https://fpf.tools/A.3.4:4.1.1). The two parts must be possible on the same run.

One such run establishes compatibility. For a conclusion about what happened, justify the model and observations for this occurrence and [check whether all surviving histories give the same answer to the question asked](https://fpf.tools/C.16.IR:4.4). Two histories with the same evidence and different answers show what is still open. Ask what other observation could distinguish them ([§5.1](https://fpf.tools/A.3.3.TR:5.1), [§5.2](https://fpf.tools/A.3.3.TR:5.2), [§5.4](https://fpf.tools/A.3.3.TR:5.4)). An unfinished search finding no match leaves compatibility open. If every history fails, check the law, the observations and their correspondence.

**Must a property P hold throughout?** For an inductive proof, establish P at every admitted start and show that every permitted step from any admitted state satisfying P preserves P. For continuous evolution establish P over each permitted flow segment by the law of motion and its domain. At events check the incoming state and every allowed reset, including successive resets at the same time. Include limiting states whenever the claim covers them.

If preservation fails, determine whether the failing step can be reached. A step from an unreachable state can defeat this argument without violating the property on any permitted run. Look for a condition true initially that excludes the offending states. Strengthen P with it and prove preservation of the combination. More generally, an assertion I suffices if all admitted starts satisfy I, every permitted step preserves I and I implies P. Keep the transition rule intact while repairing the argument.

**How can we find such an assertion in a finite model?** When the state contains all that determines the possible next steps, start with all admitted starts. Add each new successor of a state already included and keep a predecessor for each addition. If a state violates P, trace its predecessors back to a start. Otherwise continue until no step adds a state. Each addition uses a previously absent state, so with finitely many states and an effective way to obtain all successors this stops. Every state added is reachable by construction. Membership in the final set supplies I because the set contains the starts, is closed under every step and contains no violation.

This construction tests a property of states ([§5.3](https://fpf.tools/A.3.3.TR:5.3)). For a restriction on transitions, check every edge, including those ending in states already visited. For a restriction involving earlier events, [retain the relevant history](https://fpf.tools/A.6:4.7) when deciding which states can be treated as identical. A single stored predecessor can exhibit a path. To recover all ways of reaching a result, keep the alternatives as well.

Even a partial search can refute a guarantee if it finds a violation on an admissible run. Check any restrictions on the whole run, including whether a proposed prefix has a required continuation. An unsuccessful search leaves the obligation open unless you can show that every possible failure would have been detected.

Keep the intended property separate from the transition rule. If an action might cross a limit, model what happens there. Exclude that step only on the strength of an enforced constraint or a justified restriction on the conditions in scope ([§5.1](https://fpf.tools/A.3.3.TR:5.1)).

When no successor is found, determine what that result establishes. A contradictory set of equations, a terminal state, a disabled action, a deadlock and an unsuccessful incomplete search call for different next moves. Return the missing conditions or demonstrated obstruction that matters to the present use.

#### A.3.3.TR:4.5 - Add selection, progress or probability only when needed

State what selects among remaining continuations: an input, a scheduler, a control choice, an unresolved environmental condition or a stochastic mechanism. If the current use needs only possibility or a counterexample, the alternative set may be sufficient.

**Must the goal be reached?** A buffer can stay within capacity forever while one job waits in it. A proof that each allowed step respects the capacity limit leaves that possibility open. For a goal tested at discrete steps, first show that another step must occur whenever the goal is still ahead. To find a measure of progress, look at what remains to be processed or which options still have to be tried. Could a permitted step leave that amount unchanged, add more work or reopen a rejected option? One sufficient argument then assigns a nonnegative integer to every reachable state before the goal and proves that every step staying short strictly decreases it. An infinite descent is impossible ([§5.3](https://fpf.tools/A.3.3.TR:5.3)).

For a complete finite graph with unrestricted scheduling, [check in the full graph for a reachable stop before the goal and look for a reachable cycle that avoids the goal](https://fpf.tools/A.6:4.7). Follow paths only up to their first arrival at the goal. Include permitted steps that leave the state unchanged. If no premature stop or such cycle is possible, [the longest remaining path to the goal](https://fpf.tools/C.39:4.3.4.17) gives a decreasing count of steps. A deadline also needs bounds on elapsed time.

With scheduling restrictions, establish which infinite postponements are still possible. Weak fairness requires an action that stays enabled to occur eventually. If it is enabled infinitely often and disabled infinitely often, weak fairness alone allows it to be missed every time. Strong fairness for that action rules this out. Identify the action that would make progress and what enforces the needed condition.

For a likelihood, establish how the choices are made. In a finite tree, multiply conditional probabilities along each path and add the probabilities of disjoint paths giving the outcome. Equal weights at successive choices need not give equal weights to complete histories ([§5.1](https://fpf.tools/A.3.3.TR:5.1) and [A.3.3 §5.9](https://fpf.tools/A.3.3:5.9)).

For a numerical calculation, name the approximation or update method used to obtain the model's consequence. Check the result at the resolution and accuracy the question needs. A numerical step can introduce behavior absent from the subject law; C.29.2 supplies the broader construction and comparison of computations.

#### A.3.3.TR:4.6 - Return the usable rule or the missing contribution

Return the rule with the state meanings, applicable inputs and conditions of use. If the rule is incomplete, what can the calculation, design or explanation still use? State the missing contribution and which conclusions depend on it.

If a changed question requires previously hidden steps, forces, state information or observations, reopen those contributions and retain the unaffected ones. B.5.MPC.R coordinates revision across the physical, mathematical and computational accounts. C.11.DUA helps decide whether resolving a remaining uncertainty can improve the choice enough to justify the work.

