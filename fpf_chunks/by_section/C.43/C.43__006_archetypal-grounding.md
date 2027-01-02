---
chunk_kind: "child"
pattern_id: "C.43"
pattern_title: "Control a Process: Coordinate Planning and Correction"
section_id: "C.43:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43/C.43__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.43 — Control a Process: Coordinate Planning and Correction"
  - "C.43:5 — Archetypal Grounding"
line_start: 113329
line_end: 113511
dependencies:
  - "A.12"
  - "C.11"
  - "C.11.CRC"
  - "C.11.DBR"
  - "C.30.LCA"
  - "C.32.LCA"
  - "C.40.OD"
  - "C.43"
  - "C.43.CT"
  - "C.43.EX"
keywords:
---

### C.43:5 - Archetypal Grounding

#### C.43:5.1 - When is a measurement worth taking for a decision?

**Example of how the purpose of a choice changes the value of information.** A workshop can run a batch quickly or cautiously. Suppose the workshop uses these illustrative scores after operating costs and before any testing fee. It scores 100 for fast operation in a good material state, −20 for fast operation in a bad state, and 40 for cautious operation in either. The two material states initially have equal probability.

Suppose the operator wants to guarantee a net score of at least 40. Cautious operation secures it in both material states. The operator can choose it immediately. Now keep the same actions and material states and ask which plan gives the highest expected net score, with no minimum score to guarantee.

Without another observation, either action has expected score 40. A test costing 5 has accuracy 0.8 in each state and does not change the material or delay the decision. After a good report, the probability of good material is 0.8. Fast operation then has an expected score of 76 before the fee. After a bad test result, its expected score is 4, so cautious operation is preferable at 40. Each result has probability one half. Using the report to choose the operating method gives an expected net score of 0.5 × 76 + 0.5 × 40 − 5 = 53, a gain of 13.

Testing pays when the workshop chooses by expected score. For a guarantee, consider what can happen on bad material. Even after a good report the material can be bad. Running fast then scores −25 after the test fee. Cautious operation scores 35. With these two operating choices, paying for the test would put a guaranteed 40 out of reach.

**Return to expected scores. How can two different obstacles bring the expectation down to 35?** If the workshop must commit before seeing the report, either fixed choice gives `40 − 5 = 35` on average. If testing instead consumes the only fast-operation window, the operator has to run cautiously and earns 35 for certain.

**Suppose both difficulties occur together.** Restoring the report alone still leaves only cautious operation. Restoring the window alone still forces a choice without the report. Restore both and the expected score rises by `53 − 35 = 18` before paying for the repairs. If we can skip the test, however, we can already earn 40. The two repairs together must cost less than 13 to make testing strictly preferable to that course. [Compare the two changes together](https://fpf.tools/C.11:4.2.2) before rejecting either for its performance on its own.

**Can the trial itself pay?** Go back to committing before the report, with no outsourcing. Suppose that making the test piece also completes a separate job worth 6 on the same scale. It adds no further cost, uses no extra operating time and can earn that amount without the report. Without the trial the job goes undone. Testing and choosing in advance now earns 35 + 6 = 41 on average. It beats 40 even though the report still cannot guide this choice (§4.3).

Return to the case where both operating choices remain open when the report arrives. Now suppose outsourcing the batch is feasible, gives 55 under the same basis, and remains available after the test. Without testing, outsourcing is the best available continuation. With testing, choose fast operation after a good result and outsource after a bad one. The expected net score is 0.5 × 76 + 0.5 × 55 − 5 = 60.5. The net informational gain is now 5.5 because the workshop could already earn 55 by outsourcing. Comparing 60.5 with the 40 from cautious operation would wrongly attribute the benefit of outsourcing to the test. Adding a feasible alternative changes both the conditional policy and the value of testing.

If the outsourcing offer instead expires before the test returns, that combined policy is unavailable. Compare its immediate 55 with the original test-based 53.

**Would the test still count as informative if we had to decide first?** Set aside outsourcing and any use of the test piece. To isolate the comparison in §4.7, score only the next observation. This is a different objective from scoring the completed job. Without testing we get a blank. With testing we get one of the two readings at a cost of 5. Include the instrument mode, off or on, alongside the material state. One observation law now gives a blank when off and the specified test accuracy when on. Under each policy the mode is fixed, so the gain in information concerns the material alone. Assign the three outcomes costs of 0, 5 and 5 in the common preference model. The readings concern the original material, with no other evidence. Given either reading, the probability of the state it names rises from 0.5 to 0.8. The expected gain in information is therefore *0.8 ln(1.6) + 0.2 ln(0.4)*, about 0.193 nats. The blank gives zero.

At a weight of 0.03 per cost unit the extra cost contributes 0.15. The information term outweighs it even if the operator had to commit before the result arrived. Above about 0.03855 per unit the cost outweighs the information term. To improve the actual operating choice, the result must reach the operator before commitment and the operator must still be able to use it. With both methods open, compare 53 with 40. With a binding choice before the result and no other gain, compare 35 with 40.

The value of the test depends on the aim and the choices still open when the result arrives. During use, the operator checks the assumption that test delay leaves both actions available and that the observed test characteristics apply to this material. If either premise changes, revise the dependent comparison. The result does not require redesigning the workshop's control architecture.

**Would the more accurate instrument earn more?** Return to the two operating methods. Neither test does another job. Both report in time. We leave the same fee out of both scores. Among twenty equally probable cases, ten have good material and ten bad. The old test is right in eight cases of each kind. A replacement is right in nine of each kind. Without other evidence the best expected score rises from 58 to 64. After a good reading we would run fast. The new instrument gives an expected score then of 0.9 × 100 − 0.1 × 20 = 88. After a bad reading we would run cautiously for 40.

The workshop also has a material certificate. It tells the operator the state in eighteen of the cases. In the other two it says “undetermined”. One of these two batches is good and one is bad. The new test calls both good. The old test reports each correctly. This is consistent with both accuracy figures. With the old test the operator can always earn 100 on good material and 40 on bad, averaging 70. With the new test the two uncertified batches leave the operator with an expected 40 under either method. The overall average falls to (9 × 100 + 9 × 40 + 2 × 40)/20 = 67.

For this decision, one extra distinction in the uncertified pair would repair the loss. Can the test station recognise that a certificate is inconclusive? If only the operator sees the certificate, the station needs another basis for choosing when to add detail. For the wider promise in §4.4, suppose the station can also read the old result. Sending that result alongside the new one suffices for **any** accompanying evidence. One constant mark cannot suffice, as the two batches show. Two marks therefore attain the minimum here.

#### C.43:5.2 - A feasible local correction can defeat the next commitment

**Example of distinguishing a shortage of capacity from a delay in learning which action to take.** A service team has one qualified specialist available from 09:00 to 15:00. Under the stated conditions the repair takes four hours and the team’s other accepted obligation takes three. Each is ready to start and can be completed on its own in that window. If their work is distinct and the specialist is needed throughout, seven hours are required. The team cannot deliver both by 15:00.

Now suppose both durations include the same one-hour inspection. Its result meets both recipients’ acceptance conditions, and the remaining work is distinct. The specialist can inspect from 09:00 to 10:00, complete the repair from 10:00 to 13:00 and use the last two hours for the other obligation. If material for those last two hours arrives only at 14:00, six hours of capacity in total no longer secures both deliveries. If four and three hours are only lower bounds, subtracting the shared hour gives a lower bound of six hours. For a promise covering uncertain durations, establish how the deadline can be met throughout the promised range. With the stipulated durations and the material ready by 13:00, the exhibited schedule works.

Suppose the repair must start at 10:00. By 10:00 the specialist can receive and interpret the inspection report and choose the right one of two procedures. The specialist can carry out either in the three hours reserved. With these timings, an authorized team can promise both deliveries before the inspection.

Now suppose the two procedures need incompatible first operations at 10:00 and only the lab’s reading of the inspection data can tell the specialist which to use. The specialist can collect the data but needs the lab report to interpret them. Either procedure fits the three hours from 10:00 to 13:00. If the report arrives at 10:15, the specialist cannot choose reliably at 10:00. Waiting for the report leaves only two hours and forty-five minutes, even before allowing time to interpret it. The team could arrange for the specialist to receive and interpret the finding before starting. Alternatively, try revising the procedures. Look for preparation both need that could begin before either irreversible step. Check whether doing that work first would allow time to receive the finding at 10:15, interpret it and choose while still leaving enough time to finish either repair by 13:00. The useful deadline for the finding depends on when the work has to diverge and how long the specialist needs to act on the information.

When the distinct work requires seven hours, possible changes include obtaining another qualified hour usable on the work in time, agreeing with the affected recipient on a different scope or deadline, or asking the authorized participant to choose which consequence to accept.

If another qualified specialist becomes available in time, the team may be able to keep the original promise. If the client can release the team from one of the obligations and does so, reconsider the goal even if the forecast was correct. If neither remedy can take effect in time, reconsider the standing allocation of work or the authority to change it.

**Which decision can wait for the weekly meeting?** Return to the six-hour plan with the shared inspection. The workshop sets next week's staffing on Friday. Each station reports progress every quarter hour. At 09:05 on Monday the inspector learns that the other order now needs its own one-hour inspection before work on it can start at 13:00. A second inspector could do that check from 10:00 to 11:00 while the repair proceeds, but the only substitute must be called by 09:10. The next report at 09:15 misses the choice. The inspector can stop work at this station immediately. That would leave even less time. Who can commit the substitute in time to protect both orders? Arrange a direct call and a timely decision, or reserve cover on Friday (§4.1.5).

**Would a report every ten minutes do?** Two teams release different revisions at 09:10 and 09:16. Both can use the inspector’s reading of spare capacity. Each team allows for the other’s load. At release the teams accept readings up to six and nine minutes old respectively. The first team needs two minutes to act on a reading, the second only one. A reading from 09:04 through 09:08 serves the first team. One from 09:07 through 09:15 serves the second (§4.5.1). At 09:07 a single reading covers both. Taking readings every ten minutes starting at 08:57 works here. Shift that reading to 09:09 and the first team misses out. To cover both releases at any phase, the interval can be at most four minutes.

Now one team changes its estimate of the load. Which conclusion depended on it? Which decision is still open? A team that already acted may need to recall the release. Count that work too. Copying the finding did not occupy the inspector twice. Its two uses can now need different responses ([§4.6](https://fpf.tools/C.43:4.6)).

#### C.43:5.3 - Comparing explanations of an organism's response

**Example of distinguishing a control response from its proposed internal organization.** A researcher observes rapid corrections of a person's hand movement. Does the correction depend on the displayed hand position alone? If recent motor commands also matter, how could information about them reach the mechanism selecting the next correction? Use **C.28.CM:4.3–4.6** to derive contrasting predictions and identify the evidence each question needs.

Consider two simplified hypotheses for a hand moving along one axis toward a target at zero. Positive positions and commands are rightward. The display supplies an earlier position `y`; let `c` be the net displacement that the second model predicts from the motor commands issued since that displayed position was sampled.

The hypotheses share a corrective gain `k = 0.5` and a next command expressed as displacement over the same short interval. Their command-to-movement model, observation delay and absence of other corrective inputs are stipulated conditions of this comparison, to be qualified before interpreting an experiment.

| Hypothesized mechanism | How it constructs the next command | With displayed position `y = 2 cm` and predicted intervening displacement `c = -3 cm` |
| --- | --- | --- |
| Response to the delayed visual position alone | Use the displayed deviation: `u = -k*y` | Request `-1 cm`, a further leftward correction. |
| Prediction using the visual position and recent commands | Estimate current position as `x_hat = y + c`, then use `u = -k*x_hat` | Estimate `-1 cm` and request `+0.5 cm`, a rightward correction. |

The display is the same in both accounts. The second model uses the history of motor commands to predict how far the hand has moved since the displayed sample. Here the predicted motion would carry the hand past the target, reversing the sign of the correction. With no predicted intervening displacement, both command `-1 cm`.

To distinguish these response rules, look for a command history large enough to reverse the predicted sign at the same displayed position. Establish that history and the prediction of `c` independently of the correction being explained. Solving `c = -u/k - y` from the observed correction would fit any command. If the history is unknown, the prediction remains conditional. Relate each proposed command to the direction and timing of a measurable correction. Account for motion already under way. A hand can keep moving left while the new command acts to turn it back.

Suppose the measured correction indicates a rightward command under these assumptions. The first rule predicted a leftward command. The second predicted the observed sign.

**Which information was used?** A third explanation is that the person sensed the position of the limb through proprioception. If that information already places the hand left of the target, it too can explain a rightward correction. Look for a case where actual displacement and the displacement predicted from command history differ. For example, suppose an unexpected force leaves the hand to the right of the target while the command history alone still predicts a crossing. A proprioceptive estimate that tracks the actual position would put the hand on the right. The two pure accounts would then predict opposite corrections. Check when the effects of the force could reach the correcting mechanism and allow for a response combining sensory and predictive information. A failure of the assumed movement model calls for reconsidering that prediction.

**Where would internal feedback enter?** Suppose information about previous commands returns to the process that estimates position. This is a proposed path inside the controller. The observation of the moving hand supplies a different return through the controlled limb. The prediction model separates estimating position from using the estimate to correct the movement. Yet a rule that combines the two contributions directly, `u = -k*y - k*c`, gives exactly the same command for every `y` and `c` in this comparison. The calculation of the command alone cannot locate a separate position estimate.

To test the proposed division, seek a position estimate available before the correction. Ask whether it changes with command history at fixed sensory input and whether the correcting process actually uses that change. Compare the predictions of a mechanism in which the two contributions meet only in the command. When several mechanisms still fit, report which influences on the response the evidence supports and which internal connections remain open. This is the return from an observed response to the mechanism in §4.1.

#### C.43:5.4 - Develop a capability rather than repeat a successful delivery

A team takes punctual deliveries as evidence that its regular schedule works unaided. An expert who sees the original schedule notices repeated changes. Could the team make that judgement after the expert leaves?

If the service overwrites the schedule on every revision, the final record alone can fit both uninterrupted execution and repeated rescue. [Compare the orders at revision](https://fpf.tools/C.39.INV:4.3) and retain the differences needed for review. A change itself leaves open whether it was necessary. Recover when the work could have been ready under the old order. Would it still have met the deadline (§4.6)?

With that evidence available, compare buying diagnosis, practising the judgement and reserving help for exceptions. An expert can detect the need for revision today. Would the team learn to do it while the expert was doing all the comparisons? A change of order can be visible before the reason is known. If it is the only available sign, can the service cover every change that could call for review (§4.2)? If every job would qualify, compare reviewing them all with improving the evidence.

Suppose the team can reserve two practice periods a week and expert feedback for six weeks while keeping existing commitments. It values the expected gain in independent judgement above other uses of the time. Before recommending practice, the adviser looks for evidence of what the team noticed and checked in ordinary cases before anyone suggested comparing schedules. Without such evidence, it remains unclear whether the team noticed the need on its own.

The adviser recommends keeping delivery support and practising the comparison. The team accepts and reserves the time. In practice, let the team decide which cases call for comparison before the expert gives feedback. Leave that choice open again on later occasions. Check on fresh work under the support conditions expected later. An AI assistant can supply contrasts or perform calculations. Establish who selected the relevant assumption, what distinguished its failure from an error in calculation and which judgement the receiving work confirmed.

**Can the team choose both times?** For the last two periods the adviser undertakes to get the team to practise both reconstructing the original order and judging whether it could have met the deadline. One exercise gives practice only in reconstruction, the other only in judging feasibility. Either exercise can be repeated. The team will choose and finish one offered exercise per period. In the last period only the missing exercise will do. If the adviser will learn which one the team completed first, both can be offered initially (§4.8).

Suppose the adviser sees only attendance, must make the second offer on that evidence and must allow any exercise offered to be taken. After a free first choice neither exercise works for both histories. Offering both again allows repetition. Obtain a reliable answer about the first exercise in time to offer the other, or agree on an order before starting. Completing both still leaves the team to show that it can notice when a schedule needs examining.

During practice a recommender can examine a new exercise at little cost. If it finds no expected improvement and discussion would interrupt useful work, retain the exercise in use. The comparison can have been worth making even though there is no reason to present the alternative. If instead a new exercise would enable independent work before support ends, bring that possibility to the team while it can still change the programme.

Suppose the team still needs a short expert review. The capability established includes that review. The expert is now leaving before the next planned review of the programme. Waiting for that meeting would also lose the last chance to book a replacement. Tell the team now so it can secure a qualified replacement, limit work to an independently supported scope or stop the unsupported work. Reconsider what the adviser uses as evidence if it prescribes more practice where even the expert could no longer tell which schedule had been followed (§4.8).

#### C.43:5.5 - Explain both effective and ineffective feedback in the same account

Consider a stipulated discrete-time model `x_(t+1) = x_t + u_t`. Its controlled quantity is deviation from zero, and its available input is `u_t = -k*x_t`. Assume current state observations and immediate execution, without saturation. The resulting update is `x_(t+1) = (1-k)*x_t`.

At `k = 0.5`, successive deviations are one half and one quarter of the initial deviation. At `k = 2.5`, they are `-1.5*x_0` and `2.25*x_0`: the sign alternates and the magnitude grows. Both settings realize observation-dependent feedback in this model. The second is unsuitable for reducing the deviation, even though the description contains a sensor, rule and actuator.

At `k = 0`, the input is zero and this correcting dependence disappears. The equation describes that limit; whether holding a zero input is a useful chosen action is a separate question about the situation.

Suppose an updating component and parameter memory are distinct parts of the controller assembly. The component selects a new gain from observed behavior and writes it to the memory used by the acting controller. A.12 can expose this internal action.

If the update changes the gain from 0.5 to 2.5, its being controlled and traceable does not make the result an improvement. The changed rule must be compared through its consequences for the subsequent operation. A recovery to an earlier qualified setting is available only if the implementation retains and can restore it under the current conditions.

Now change the observation condition: the rule receives a delayed state. The original immediate-observation update no longer describes the joined operation. Recover the delayed information and the implemented rule, then evaluate that model or change the arrangement. Do not fix the explanation by declaring the missing timely observation a zero state. These returns preserve the common control relations while changing the subject calculation needed.

**Why should the planner care about a small tracking error?** Use the same plant with unit steps. A planner specifies a constant advance *s* per step for four steps. The regulator can change the input at each step. Let *e* be position minus reference. Then the next error is *e + u − s*. To remove the error in one step, command *u = s − e*. With input between −1 and 1 and a starting error known to the regulator anywhere from −0.2 to 0.2, advances from −0.8 to 0.8 allow that correction. A plan for 0.9 can require 1.1 at the very first step. This rules out that promise of recovery, not every way of advancing by 0.9.

If the regulator only knows the range of the initial error, the two extremes require inputs differing by 0.4 for exact recovery. No single input works even at zero advance. Allow an error of 0.2 either way after the step and the regulator can use *u = s* for every advance from −1 to 1. For exact recovery **after two steps** at 0.9 per step, with the error known at each step, work back from zero (§4.1.5). Before the second step the error must lie in [−0.1, 1.9]. Before the first it must lie in [−0.2, 3.8]. With no intervening position limit this covers the initial range. At its lower end both steps require the full input.

At the first step let *s* be 0.9 and *e* be −0.2. Suppose the drive limits the request to 1. The error at the next step is −0.1. If position reports lag by one step, a controller that knows the limiter can use **internal feedback** of the limited command to request 1 next. Using the original request as if it took effect would predict zero error and lead to a command of 0.9. Here the applied input is known from the rule and the assumptions of the model. With uncertain actuation the copy alone cannot settle the error. The regulator can also return the missed recovery to the planner. Does the next move allow that extra step?

A report from the drive could establish what input it applied. If the drive lies outside the controller, its report crosses the boundary even when it arrives immediately. A measurement of position would tell us about the motion. Predicting the motion from 1.1 could make the missing 0.1 look like an external disturbance (§4.1.1).

**Do we have to identify the plant before setting the gain?** Now allow an unknown coefficient on the previous position. Remove the limit on input. Use the convention in §4.7, *u = kx*, with the sign included in *k*. At zero, feedback alone would keep giving zero and reveal nothing about *a*. Before switching to feedback, suppose we can apply a separate test input of one at zero. The position then becomes one whatever the coefficient *a* is. If *a* could be 1 or −1, the intervals (−2, 0) and (0, 2) do not meet. Waiting for that first reading cannot settle the choice. A further step from position one with known input would reveal the coefficient by subtraction, if that step is allowed, the readings are exact and the result arrives before the gain must be chosen. If independent evidence instead places *a* between 1 and 2 inclusive, *k = −1.5* gives a magnitude factor of at most 0.5 throughout. We can set it without that extra step.

If instead *−1 < a < 1* with no further restriction, *k = 0* allows convergence for every coefficient. From position one, can we promise to halve the magnitude within *n* steps? Whatever positive integer we choose, a coefficient between `2^(−1/n)` and 1 defeats the deadline. With *1 ≤ a ≤ 2* and *k = −1.5*, a single step suffices. The deadline asks more of the evidence than eventual convergence (§4.7).

**Could we choose a rule even without a bound on the input effect?** Take a separate two-coordinate process with the exact linear dynamics of §4.7. With input 1 it goes from (1, 0) to (0, 1). With input 0 it then goes to (0, 0). These two starting states are the coordinate vectors. To act at *(x, y)* multiply the first recorded input by *x* and the second by *y*, giving input *x*. The same combination of next states is *(0, x)*. Applying the rule again gives zero. So two steps suffice for every plant consistent with these records.

The first transition tells us only the sum of the first column of *A* and the input column *B*. They can vary in opposite directions without changing either record. A command other than *x* can therefore have very different effects across the plants. The guarantee attaches to the chosen rule. Check it again if the drive can limit that command.

**How long will a correction help?** In the additive process of §4.5.1, suppose the correlation between disturbances halves every step from an initial value of one. A correction based on this reading takes effect one step later and lasts two steps. The decision depends on the mean of ½ and ¼, or ⅜. Subtracting the entire observed error from the current setting gives a mean squared error of 1¼ times the uncorrected value. Setting the input to minus ⅜ of the recovered disturbance gives 55/64 of it. A further step of delay halves the useful fraction again.

#### C.43:5.6 - Obtain a decisive check before a difficult-to-reverse change

Consider a constructed archive migration. Removing the old service would also remove the team's ordinary recovery route. The responsible operator has authorized removal only after compatibility of the required formats and operations is established. A qualified ten-minute check on an isolated copy can settle that compatibility question under the stipulated migration conditions; it finishes while both migration and retaining the old service remain available.

The present uncertainty distinguishes continuations with different consequences. A compatible result allows the operator to consider migration under the remaining established conditions. An incompatible result keeps the old service in use while the migration Method is repaired. Running the check preserves that conditional choice at a burden the team accepts.

The completed advice is: "Perform the compatibility check before removing the old service. Continue the migration only after compatibility has been established and the other conditions are satisfied. If incompatibility is found, retain the old service and repair the migration Method. If compatibility has not been established in time, retain the old service." This advice selects inquiry and a conditional continuation. The check and migration remain to be performed.

If the selected check is unavailable, other qualified evidence may establish the same compatibility in time. Under an agreement that also prescribes this particular test before removal, other evidence can establish compatibility while the test remains due unless a substitute or exception is authorized (**C.11.DUA:4.2–4.3**). If compatibility has not been established in time, removal remains unavailable under the authorization. Difficulty obtaining evidence does not establish compatibility. The team can retain the service or pursue a feasible revision through the responsible authority. The qualified check supports its stated compatibility conclusion; other migration properties require a basis.

Change the receiving use. The team now needs only an explanation of the formats' conceptual differences and makes no migration commitment. Suppose the available specifications suffice for that explanation and the check's possible outcomes would leave it unchanged. Give the supported explanation with its scope. A later migration reopens the compatibility question. The worthwhile inquiry changed with its receiving use, while the requirement governing removal retained its force.

**When can the adviser offer help without giving away the diagnosis?** In a separate exercise the archive operator must diagnose a migration problem unaided. A colleague must make one standard offer of assistance with the subsequent work. The contact can secure help only at specific times, depending on how much preparation and time for recovery each case requires. There are three opportunities, at minutes 1, 2 and 3. In case A only 1 and 2 work, in B only 2 and 3, and in C only 3. The operator sees the offer immediately. It must give no clue to the difference between A and B through minute 2. Assume the contact has the same form and no other consequences for the attempt.

The colleague recognises A from the start but cannot distinguish B from C until minute 3. Without the restriction, offering at 2 in A and at 3 otherwise would work. With the restriction, offering at 1 or 2 in A requires the same timing in B. This in turn requires it in C, where neither time works. Simply telling the colleague that the deadline in A is near cannot help. The colleague already knows it (§4.6).

Suppose the colleague can privately learn by minute 2 whether the last transfer is complete. It is complete in B and incomplete in C. The colleague can now offer at 2 in A and B and at 3 in C. The operator still has to make the distinction between A and B independently. Whether the operator actually does so requires evidence of the attempt.

#### C.43:5.7 - What does the station control?

A pump’s pressure rises while a bypass returns all the extra flow. Station delivery stays unchanged. The pressure and outlet flow can guide two choices in a single controller. To establish that the delivery method includes adjusting pump pressure, find when that method calls for the adjustment. To attribute a command to a changed display, establish that the operator used it in making the choice (§4.1.1).

**How much power is left for the next run?** Two drives account for all the station’s demand. The limit is 11 kW averaged over one specified ten-minute period. At the midpoint we can set the total power for the remaining five minutes. One display shows 6 kW averaged over the preceding ten minutes, the other shows 4 kW over the preceding five. These are time means. Could we run at 9 kW for the rest of the period?

The first drive can draw anything from 0 to 10 kW. Its means over the two successive five-minute intervals add to 12 kW. Its mean during the five minutes that count could be as low as 2 or as high as 10. It could have run first at 10 and then at 2, or in the reverse order. Suppose both histories of the first drive are compatible with the second drive’s reported mean and the station’s operating limits. The combined mean in the first half then lies between 6 and 14 kW, and both extremes are possible. At the upper end we can still use **8 kW** for the second half, since (14 + 8)/2 = 11 (§4.1.1).

To use 9 we need the first half’s combined mean to be at most 13. The first drive’s contribution must then be at most 9. Was its mean in the five minutes **before** the period at least 3? That single answer would settle the choice. Adding the two displayed values would have allowed 9 whatever the answer.

An inspection report headed *контроль* can record a pressure check. In this use the Russian word means checking or monitoring. A description of *управление* can cover the wider arrangement for controlling delivery. To translate either into English, trace who sees the pressure reading and what they can change (§4.1.4). The inspection could end with a recorded reading even if no one can slow the drive.

**Can the drive respond within 250 ms?** Measure the delay from crossing the pressure limit to the start of deceleration. Sample a sustained excess every 100 ms and issue commands every 200 ms. Retain the request to slow until the drive acts. With both starting at zero, immediate processing, a sample usable in the same slot and no further delay before slowing starts, each excess reaches a command slot within 200 ms. Shift only the command slots to 80, 280, … ms. An excess starting at 1 ms is seen at 100 ms and acted on at 280 ms. The delay of 279 ms breaks the limit at the same two rates. For changes starting just after zero, the delay approaches 280 ms (§4.5).

To place the slots, *g* is 100 ms. The worst delay approaches 200 ms plus the slot offset reduced modulo 100 ms. We may place the first slot from 0 to 50 ms or from 100 to 150 ms inclusive and repeat every 200 ms. If an observation cannot be used in a coincident slot, exclude 0 and 100. Missing that slot could make the delay approach 300 ms.

What if the first sample above the limit can trigger a command immediately? With no lockout, transmission delay or further wait for the drive, the delay is at most 100 ms. A link that guarantees 20 ms from dispatch to receipt would not give us a 120 ms bound if it could postpone dispatch (§4.5.1).

#### C.43:5.8 - Which production decision needs a better report?

“The operating team changes job release using queue information, due dates, capacity and existing commitments.” That gives the team a place to look for the control decision (§4.1.4). Which change of release would keep the commitment?

**What can we add?** The workshop owes ten parts by noon. Its customer can accept at most eleven in all. Depending on how far a previous order has progressed, it will supply seven parts by noon and eight in all, or eight by noon and nine in all. A separate line can supply any whole addition up to three by noon. Its crew has one chance to start the run.

In the first case they need at least three to reach ten and can add at most three to stay within eleven. In the second the two bounds both give two. The crew needs to distinguish the cases before starting. If the customer agrees to take up to twelve in all, adding three works either way. If the old order can supply seven by noon and **nine** in all, adding three to meet the deadline would exceed eleven. Even a perfect report cannot save the original promise. Could someone stop one late delivery (§4.2)?

**Would a faster message suffice?** One operator routes a load to one of two lines according to a local reading. Another must start just the receiving line. A “ready” signal arrives in both cases. The second operator cannot choose from that signal. Naming the line can suffice if the message arrives before the choice and still refers to the right load. If two stations report more often but drop the time stamps the operator used to match reports to loads, check that association again (§4.3).

Now the receiving operator must choose just one of three lines. Exactly one is blocked and any unblocked line will do. Only the sender can see the blockage. Any pair of possible blockages leaves a line free. If all three remain possible, every choice can fail. With [one report](https://fpf.tools/C.32.LCA:4.4) the sender need only tell the operator whether the first line is blocked. If so, use the second. Otherwise use the first. One undifferentiated reply fails, so two replies are enough and necessary.

To let the operator choose freely among **all** the free lines and keep the blocked one off the list, the sender must distinguish all three blockages. Each changes the list. Naming the blocked line suffices. The plant and the requirement to route the load are unchanged. What changed was the freedom the operator had to keep (§§4.2–4.3).

**Who could choose the rule?** Now let the sender and the operator both know which pair of lines the order allows. Only the sender sees the blockage. Every combination of pair and blockage is possible. The two can agree in advance to apply the same plan to each allowed pair. The sender reports whether the lower-numbered line is blocked. The operator uses it unless it is blocked. With a free choice among all unblocked lines in the pair, the operator would also need to distinguish “both free” from “only the lower-numbered one free”. Suppose instead that only the operator sees the allowed pair. Can the sender still use just two messages to secure one free line? If two blockages give the same message, take precisely those two lines as the allowed pair. The operator then needs different answers. Naming the blocked line works for every pair. The change in what they know in common raises the minimum from two to three messages (§4.3).

