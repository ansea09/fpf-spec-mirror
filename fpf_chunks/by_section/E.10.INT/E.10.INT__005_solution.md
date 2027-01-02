---
chunk_kind: "child"
pattern_id: "E.10.INT"
pattern_title: "Recovering What Interest or Curiosity Means Here"
section_id: "E.10.INT:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.10.INT/E.10.INT__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.10.INT — Recovering What Interest or Curiosity Means Here"
  - "E.10.INT:4 — Solution"
line_start: 128469
line_end: 128528
dependencies:
  - "C.11"
  - "C.16"
  - "C.17"
  - "C.18"
  - "C.19"
  - "C.40"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.LRN"
keywords:
---

### E.10.INT:4 - Solution

Recover the relied-on meaning, then continue the work that gives it value.

1. **Locate the claim that matters.** Take the sentence together with the decision or activity it is meant to guide. Ask what would change if the object were judged interesting. If nothing depends on that judgement, keep the expression as it stands.
2. **Name the participant and relation.** Identify who is engaged, affected, learning or choosing. Identify what draws attention, what might change, or what the participant stands to gain or lose. Use the distinctions in §4.1 only where they resolve the sentence.
3. **Preserve combined meanings.** If a participant enjoys an experiment and the experiment could distinguish two models, say both. Let the corresponding motivation and inquiry methods supply their different contributions.
4. **Restore a needed comparison.** When a score or optimization rule is proposed, name what it compares and under which model, experience or resources. Use §4.2 to resolve ambiguous appeals to surprise, progress or a Goldilocks region.
5. **Return to the action.** Rewrite the claim so its recipient can choose, inquire, practise, retain a result or explain a concern. Continue once that meaning is sufficient. A shared decision can keep the clarification in its existing account. An ordinary sentence needs no additional form.

#### E.10.INT:4.1 - Recover the contribution being claimed

These are recurring uses of the wording. Select the ones needed for the sentence; several can apply together.

| What the wording is doing | What to recover | Example of the resulting claim |
|---|---|---|
| Expressing a participant's stake | The participant, affected outcome and consequence | “The maintenance team wants the inspection window because it can then replace the worn coupling.” |
| Describing a conflict of interest | The same participant’s entrusted duty, another interest or duty, the decision each bears on, and how their pull could affect that participant’s work. Where a participant selects the comparison, check its scope against the intended use and any agreed scope separately | “The engineer receives a bonus if this technology is selected and has undertaken to assess all proposals impartially. The engineer sets the range of operating conditions used to score the proposals.” |
| Expressing attraction or engagement | The person or group, activity and response | “These listeners want to keep moving to this rhythm.” |
| Selecting information-seeking action | The agent's uncertainty, available observation and use of the resulting information | “The controller samples input 1 to distinguish the two candidate relations before choosing its command.” |
| Describing learning progress | The learner or model, what changes and the comparison | “After training, the compressor describes the same material in fewer bits.” |
| Explaining active-inference policy selection | The generative model, candidate actions, information expected from them and preferences over outcomes | “The agent first observes the cue to learn which action is likely to produce its preferred outcome.” |
| Recognizing a promising continuation | The present clue, available variation or combination, and what is worth trying or retaining | “This construction permits a new family of transformations; keep it available for exploration.” |

**Whose interest could affect the choice?** What does each participant stand to gain or lose? What does the role require (A.2, A.2.1)? If the assignment changes, which outcomes must the successor still protect? Which decisions can the successor affect, with what means and authority (A.2.2)? The assignment alone cannot tell you what its holder wants. A conflict of interest arises when someone entrusted with a contribution has another interest or obligation that could influence how they discharge it. Find where the participant can affect the outcome. They may choose what gets investigated, which options reach others, or what counts as satisfactory. Professional disagreement, competing design objectives and evidence that someone actually interfered each need their own description. Use B.3:4.1 when reliance on an independent assessment depends on that distinction.

An information-seeking policy can be attributed to a human, an AI agent or a collective whose members obtain and use the information. For a claim about a person's experience, preserve that experiencer. A policy description alone leaves the question of subjective experience open.

A prospective continuation can be supported by a hunch, a newly available operation or a promising variation. Say how strongly that basis supports the continuation. Where its future destination is unknown, the next action can be to explore or retain the construction. C.18 supplies retention in an exploration archive; C.19 helps choose which directions in an active search pool to continue, retain or stop; C.40 helps develop problems and ways together.

#### E.10.INT:4.2 - Recover the model behind the comparison

For **surprise**, identify the quantity first. For a discrete observation, use its probability under the chosen model. Its surprisal in bits is `-log₂ p(observation)`. If the model assigns that event zero probability, the surprisal is infinite by convention. For a continuous quantity, specify the resolution and use the probability of the observed range, or give the measure and conventions for a density comparison (C.17 §6.1). Bayesian surprise concerns the change from prior to posterior beliefs about chosen variables. For expected information gain about a finite set of hypotheses, start with the entropy of their current probabilities, `−Σ p log₂ p` bits, with zero terms contributing zero. Take hypotheses that cover the possibilities without overlap. Fix the agent, the information already available to it and the proposed query. Group observations by what that agent could distinguish from the reports received in time. Compute the chance of each such report under each hypothesis, adding the probabilities of mutually exclusive ways it could arise. For finitely many possible reports, consider each report in turn. For each hypothesis with positive current probability multiply that probability by the chance of this report under that hypothesis and the proposed query. The sum is the predicted probability of the report. Skip a report with zero predicted probability. Otherwise divide the products by the sum to obtain the updated probabilities. A hypothesis with zero prior probability retains zero. Multiply the resulting entropy by the predicted probability of that report. Subtract the sum of these products from the initial entropy. Include silence if it is observable and possible. To find what the query adds by a deadline, compare the expected entropy then with and without the query. Use the joint distribution of the timely reports and any other information the agent can use by then under each arrangement. For other models, use the corresponding expectation of the information gained about the variables of interest.

**When does information gain measure the improvement in prediction?** Keep the same finite set of hypotheses, the same starting probabilities and the same prediction task. The query can add a report without changing which hypothesis is true. Score a forecast by its loss in bits, the negative base-two logarithm of the probability assigned to the true hypothesis. Suppose the forecaster can use the full conditional distribution in each case. Among all probability forecasts this minimises expected loss under the model ([C.2.8 §4.6](https://fpf.tools/C.2.8:4.6)). Average the loss using those same probabilities. With just the starting evidence this gives the current entropy. After each report with positive probability it gives the updated entropy. Average again, weighting each report by its chance. The reduction in expected loss is exactly the expected information gain. Account separately for the cost of asking.

What else would the forecaster learn by that deadline anyway? If the report simply adds to that evidence, work out its gain given each possible body of that evidence, then average with the chances of obtaining it. If asking displaces other information, compare the losses for the two actual arrangements. If only certain forecasts are available, compare what can be achieved with those forecasts. For a decision about what to do, work out the consequences of the actions the recipient could choose with and without the report ([C.11 §4.2.2](https://fpf.tools/C.11:4.2.2)). A report can improve a prediction while leaving the same action best throughout.

**What did the learner gain?** For progress under given support, compare earlier and later performance on comparable tasks with that support and the same scoring rule. For growing independence, identify what the learner now has to recognise, choose or perform on comparable work. Which of those steps did the earlier help supply? Compare the help required for the same result. If the forms of help cannot be ordered, say where the learner gained independence and where the comparison stays open. To distinguish help offered from help needed, look for comparable attempts with less help, including what the learner did before the first hint. Gains in prediction or compression can guide practice while leaving unaided performance open.

**What could a learner gain by trying again?** For prediction, distinguish errors against what happened from disagreement among forecasts on the same input. All the forecasters could agree and be wrong. For compression progress on a fixed block (§5.2), compare total lengths under the same coding convention. Count any changes to the dictionary or model the recipient needs to decode it. When the instructions grow, the encoded data must shrink by more than that increase to save space. To choose what to practise next, estimate how much another update could save on the intended material with the resources still available. To judge transfer to unseen material, keep the comparison material out of training and selection. Section 5.1 distinguishes surprisal from information about a relation.

To find a query that will distinguish hypotheses, try allowed inputs and compare what the investigator could observe in time under each hypothesis. A reading identifies the hypothesis if only one remaining hypothesis admits it. Identify what the investigator can tell when choosing the query. At decision time group the cases by what the agent who must act can distinguish. Two different queries can belong in one group if that agent cannot tell which was used. For a guarantee with a single decision, show how to choose and carry out a response that works throughout each group. Account for all possible outcomes, including no reading if that can occur ([C.43 §4.2](https://fpf.tools/C.43:4.2)). Keep the value of information about the hypotheses separate.

In **active inference**, distinguish updating beliefs from selecting actions. Predictive coding uses prediction errors to update beliefs about hidden states and, in learning formulations, model parameters. Policy selection also depends on the information and outcomes expected from action. Recover the prior preferences when a source explains avoiding an outcome through its expected surprise. The source's account may couple epistemic and pragmatic value. Preserve that coupling together with the quantities and assumptions that give it meaning.

For a **Goldilocks region**, recover what varies, for which agent and use, and over which range. It might concern an attainable learning challenge, a listener's response to syncopation or a combination of rhythmic properties. Use the applicable account of the relation between those characteristics and the desired result. For practice, what could the learner still gain on each task? How much could they gain with the time and help available ([HCD.10 §4.6](https://fpf.tools/HCD.10:4.6))? If reaching a target gives a fixed gain for that task and every other outcome gives zero, multiply the gain by the chance of reaching the target. A harder task may offer more gain and less chance of success. Which effect dominates? Compare the products. On a finite list in order of difficulty, if any interior task beats both ends, every maximiser of expected gain lies inside. The two trends alone do not imply this. Count partial progress or a new option when those matter. The useful region can move as the learner, the help or the tasks change. In a search algorithm, a difficulty screen can select candidates for learning while novelty and transfer still govern which possibilities are retained.

C.17 distinguishes novelty, usefulness and sample surprise. Keep a qualitative comparison when it answers the question. For a value, identify the measurement (C.16) or rule and inputs that establish it (C.17 §6.1).

#### E.10.INT:4.3 - Combine contributions in a development project

A project can use information-seeking to distinguish alternatives, learning progress to choose a promising practice opportunity, and novelty or diversity to retain further possibilities. State the contribution of each rule to that project.

For each use of *interesting*, which choice does the stated ground support? Hold the other grounds fixed where possible. If the same trial provides practice and the only chance to observe unaided performance, let the learner try before giving the hint if the conditions permit. Otherwise say what you can still learn about assisted performance. Would the work still be worth doing if the question under investigation had been answered, or if the opportunity for practice disappeared? Keep the uses that remain justified. To combine them, work back from the last choice each result can affect. Can the participants obtain and use the results, meet their other commitments and restore what the inquiry interrupts in the time available?

**Which use survives a change?** Suppose one line of inquiry has its answer. What can the others still gain from the proposed trial? Can you preserve the way of constructing it for another problem without running this trial? Check what the remaining work still requires ([§5.1](https://fpf.tools/E.10.INT:5.1)).

C.11 compares formed options when a choice is needed. C.19 helps decide which directions in an active search pool to continue, retain or stop. A single agent's information-seeking policy uses the applicable subject method; choosing among formed queries can use C.11. C.40 supports the development of problems and ways. The field's methods supply the experiment, training activity or construction itself.

