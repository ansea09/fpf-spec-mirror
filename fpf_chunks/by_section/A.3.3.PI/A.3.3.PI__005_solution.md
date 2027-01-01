---
chunk_kind: "child"
pattern_id: "A.3.3.PI"
pattern_title: "Retain the Information Needed for Prediction"
section_id: "A.3.3.PI:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.3.PI/A.3.3.PI__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.3.3.PI — Retain the Information Needed for Prediction"
  - "A.3.3.PI:4 — Solution"
line_start: 15043
line_end: 15138
dependencies:
  - "A.3.3"
  - "A.3.3.CC"
  - "A.3.3.TR"
  - "B.5.FM"
  - "B.5.MPC.R"
  - "C.11.DUA"
  - "C.16"
  - "C.29.1"
keywords:
---

### A.3.3.PI:4 - Solution

Begin with the future distinction needed in the work. Compare the situations merged by the proposed description, construct a description or uncertainty account that retains the consequential differences, and use it at the required horizon.

#### A.3.3.PI:4.1 - Specify the future question and the available account

Name the quantity, event or choice being predicted, the horizon and the inputs over that horizon. Specify the accuracy or decision boundary when it changes what information is needed. Predicting a total after one treatment cycle, determining whether it will be below a limit, and estimating a long-run average can require different information.

Recover the rule of change, observation meanings, sampling times and available initial information. Separate uncertainty about the state from uncertainty about the rule or future input. A longer observation history cannot replace an unspecified intervention.

State what the proposed description retains: present readings, model coordinates, past inputs and outputs, derived features or weights over possible states. When a controller will choose an action, identify the rule or family of rules the prediction must cover. Which reports can reach the controller by the time it commits? Include a missing report if that can happen.

#### A.3.3.PI:4.2 - Compare situations merged by the description

If you have yet to choose a summary, try retaining just the quantities or readings the immediate question names. Trace how those values are obtained, timed and combined in this or any proposed summary. Trace the requested result back through the rule of change. Try varying a quantity used in that calculation whose value the summary leaves open, keeping the summary and all known conditions fixed. Look for two admitted states or histories with the same retained description. Keep the rule, input conditions and future question fixed. Derive their relevant continuations. Different answers defeat exact recovery. If the law itself is in doubt, compare the predictions of the admissible models separately. They can agree on the frequency of every report but differ on what happens when a controller responds to it (§4.2.1, §5.4). With absolute error at most ε, intersect the intervals from each possible answer minus ε to that answer plus ε. Any admissible estimate in the intersection works throughout. For a real quantity take the supremum of the lower endpoints and the infimum of the upper ones, or use bounds that settle the choice.

For a deterministic discrete model, let x be its state, u its input, F(x,u) the next state and z = r(x) the retained description. For a given z and u, take the admitted states x with r(x) = z that allow u. With none, the model has no such transition. Otherwise the update z' = G(z,u) is well-defined if r(F(x,u)) has the same value for every state in that group. Before choosing that input from z alone, check that it is available in every case still possible. To compute G, recover any compatible x that admits u, apply F and retain r of the result, or derive the update directly in z and u. Check whether the available inputs and resources permit that calculation. C.29.1 supplies the general comparison of operations under a representation change.

A prediction of one selected output at a fixed horizon may need less information than an update of the entire retained state. Compare the output that the question asks for. If the result will be used repeatedly, also determine how to update the information from which the next prediction is made.

For a probabilistic model, compare the distributions of the relevant future result under the merged states or histories. The current readout can conceal different next-event probabilities even when the full model is Markov, as :5.2 shows.

For a guarantee, one retained description with incompatible answers suffices to refute it. To establish sufficiency, cover the stated range of situations.

##### A.3.3.PI:4.2.1 - Will the forecast survive a change in how we respond?

Suppose you know how often each action would succeed if chosen in advance. You also know how often each signal arrives. Could two models agree on all these figures yet give different forecasts for a controller that acts on the signal? Start with a response you might change. In which cases would the controller act differently? What would it gain or lose in those cases?

**Predict the result for one rule.** Group the possible histories by what the controller can distinguish when it has to choose. If one state can produce different readings, keep each possible combination with the state (A.3.3.CC §4.3.1). If the subject can change between readings, use A.3.3.TR §4.3.2. In each group, apply the prescribed action to the situations still possible there. Derive the consequences under the model (A.3.3.TR §4). If there is a later choice, form the next groups using the observations that can follow those actions.

For a finite expected result with finitely many groups, take each group of positive probability, multiply its conditional mean by that probability and add the products. Include cases with no signal. Groups of probability zero contribute nothing to this mean. For a guarantee, include every possible case. Ask whether the action works for the entire group and leaves a way to finish in time (C.43 §§4.2–4.3).

**How much must we keep to predict the effects of other rules?** Consider one decision with finitely many possible reports and actions. The controller chooses an action on the basis of a single report. Treat silence by the deadline as a possible report when it can occur. The developer wants to forecast the mean outcome for any new assignment of actions to those reports.

1. Choose a reference rule. Calculate its expected result over all cases.
2. Change the response to just one report. Calculate the gain or loss in the overall expectation. If you start from the difference in means within the group, multiply by the probability of the report. Keep this change, with its sign, for each alternative at each report.
3. To evaluate another rule, start with the reference result. For each response that differs, add its signed change.

Why can we add the changes? Each case contributes through just one report. Changing the rule must leave the distribution of circumstances and reports up to the decision unchanged. Given the circumstances, report and selected action, the outcome distribution must be the same whatever actions the rule specifies for other reports. Under these conditions, one reference calculation and three single changes suffice for all eight rules with three reports and two actions each (§5.4).

**How far could two forecasts differ?** Use the same reference rule, reports, available responses, outcome measure and horizon in both models. Subtract the first model’s reference result from the second’s. For each alternative response to a report, take the difference between the two signed changes in the same order. Include zero for keeping the reference response. Add the largest difference at each report to the reference difference. If responses can be chosen separately, these choices define a rule that maximizes the second forecast minus the first. Choosing the smallest differences gives the other extreme. Each report contributes its own term. If both extremes lie within the allowed discrepancy, so does the forecast difference for every rule in this family. For exact agreement both extremes must be zero.

If only some combinations are allowed, these extremes still bound the difference whenever the individual effects are defined and add as above. Check that a rule attaining an extreme is allowed before claiming it can occur. When several responses must share a resource, their combination can change the effects themselves. In that case evaluate the combined arrangement.

**What if the controller can no longer tell some reports apart?** Suppose a new display merges reports and changes nothing else. A controller using only that display must respond alike throughout each merged group. Start with a reference rule it can still use. For each available alternative, add its signed changes over the old reports in the group before comparing alternatives. Taking the best response for each old report separately can give a rule the controller can no longer use.

**When should we return to the observations?** A new rule may change which observations the controller requests, when it commits or which cases reach it. Rebuild the affected histories. Even at the same frequency, a signal can now arrive in different circumstances. Reconsider what you can predict when a new action becomes available. The old calculation covers only the responses whose effects it includes.

Use consequences justified by the model or a suitable comparison. A recorded success rate can reflect which cases were selected for an action (C.28.CM §§4.5–4.6). If a needed effect is unknown, bound it or identify the comparison that could establish it. To check what happened, start from all occasions when a choice fell due. A log triggered by incoming signals can omit every occasion when the controller had to act on silence. Trace what reached the controller in time, what it chose and who, if anyone, changed that choice before execution (A.3.3 §5.1).

#### A.3.3.PI:4.3 - Choose a useful repair by its contribution and cost

Use the missing distinction to choose a repair.

- **Retain additional state values.** Keep component amounts, velocity, operating mode, pending input or another variable whose difference changes the result. Include a way to obtain or estimate it in the intended use.
- **Retain relevant history.** Use observations and intervening actions to infer the missing state or construct a direct recurrence. Derive the needed history length from the rule and observation account where possible.
- **Retain an uncertainty account.** Carry the admitted state set or a distribution over possible states and propagate it through the rule. Use probability weights when a probability model is supplied.
- **Answer a weaker question that still serves the work.** A range, threshold decision or shorter-horizon result can be sufficient even when a unique future value remains unresolved.

Compare the available repairs by what they change in the decision and by their cost. C.11.DUA helps decide whether another measurement or calculation is worth obtaining. Use an already adequate bound directly.

A finite history can close some models, including the two-substance example. Other projections need a longer history, an approximate memory account or retained uncertainty. Choose the repair from the dynamics and the intended error, rather than assuming a fixed number of observations always reconstructs the state.

#### A.3.3.PI:4.4 - Construct the prediction and its update

For an algebraic reconstruction, combine the observations with the change equations. Check that they admit at least one solution in the domain. Can you eliminate the hidden values from the forecast itself? For a finite system of linear equations in finitely many real unknowns, solve for one unknown from an equation with a nonzero coefficient. Substitute in the other equations and in the forecast. Repeat until the equations leave only free values. If these too drop out of the forecast, you can calculate it directly. If a free value remains with a nonzero coefficient in a linear forecast, try changing it and recovering the other values by substitution. Two permitted solutions giving different forecasts rule out exact recovery. Check all other restrictions before using the pair. Recover the hidden values themselves if the question calls for them. Derive a recurrence if the next prediction will use a rolling history. Include how to discard old information and incorporate the next reading.

For a set of possible states, apply the change rule to that set under the admitted inputs, then use the observation relation to obtain possible outputs. A simpler enclosing interval can be enough for a threshold question. Keep the direction of the bound that makes the decision valid.

For a finite hidden state, suppose the present state and action determine the transition probabilities `Pij` independently of earlier history. Given the new state and relevant action, let the observation likelihood also be independent of the previous state and history. If observing the action itself reveals state information, include that evidence in the current weights `pi` along with the previous observations and actions. Predict

    predicted_pj = sum_i(pi * Pij)

For the action taken, multiply each predicted weight by `Lj(y)`, the probability of the new report y in state j (or its density for a continuous observation). Divide by the sum of the products. For a specified next action the updated weights suffice to predict the next state distribution. For a response rule retain also the history it uses to choose that action.

Supply the initial weights and observation likelihoods from the selected model. If the normalizing sum is zero, this update cannot supply posterior weights. Check the observation account, initial possibilities and numerical calculation before proceeding. The weights describe the current uncertainty about the modeled state.

For example, two equally weighted hidden states have Gaussian observation densities with means 0 and 1 and variance 1. An observation y=0 gives likelihoods proportional to 1 and exp(-1/2), so the first state's updated probability is 1/(1+exp(-1/2)), about 0.622. Using the probability of a single value would give zero for both continuous distributions and prevent this valid update.
A learned predictor offers another construction. Train or select it for the output, horizon, inputs and error that matter. A direct prediction several steps ahead and repeated application of an approximate one-step model can behave differently. Evaluate the intended use, including how the predictor receives the information available at each step.

#### A.3.3.PI:4.5 - Test the horizon, error and changing conditions

Work a case through to the requested future result. Include a pair merged by the simpler description when one motivated the repair. Identify which retained information now changes the calculation.

When readings are imperfect, propagate their stated uncertainty far enough to determine whether it changes the result. For bounded errors, keep the values jointly compatible with the readings, error limits and law. Bound the requested output over those possibilities (§4.4). Even if the hidden values vary widely, the output may be precise enough (§5.1). A reconstruction can amplify observation error even when the underlying equations have a unique solution. Parameter and input uncertainty require their own treatment; changing a sampling interval can change the update rule.

Check repeated use at its claimed horizon. A universally valid closed update can be iterated while its domain and input assumptions hold. A good fit over one observed step does not provide that result for an approximate predictor. Check the errors or bounds relevant to its use and shorten the horizon or change the account when needed.

Keep forecast performance and aggregate statistics tied to their questions. A model can reproduce a long-run average yet lose the history that changes the next-event probability. Conversely, a useful short-horizon predictor may not reproduce long-run behavior.

#### A.3.3.PI:4.6 - Return the prediction with the information needed to reuse it

Return the prediction, bound or unresolved distinction in the work where it is needed. Keep its observation meanings, inputs, horizon and consequential assumptions available in the calculation or explanation.

If additional information is worthwhile, identify the measurement, state distinction or model contribution that would change the answer. A result can be useful while the actual hidden state remains unknown. Reopen the affected comparison when the input policy, law, observation scheme or question changes, using B.5.MPC.R where several accounts must change together.

