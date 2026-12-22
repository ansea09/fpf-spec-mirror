---
chunk_kind: "child"
pattern_id: "C.43"
pattern_title: "Connect Observation, Choice and Action in Control"
section_id: "C.43:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.43/C.43__006_archetypal-grounding.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "C.43 — Connect Observation, Choice and Action in Control"
  - "C.43:5 — Archetypal Grounding"
line_start: 100007
line_end: 100125
dependencies:
  - "A.12"
  - "C.11"
  - "C.11.CRC"
  - "C.11.DBR"
  - "C.30.LCA"
  - "C.32.LCA"
  - "C.40.OD"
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

Return to the case where both operating choices remain open when the report arrives. Now suppose outsourcing the batch is feasible, gives 55 under the same basis, and remains available after the test. Without testing, outsourcing is the best available continuation. With testing, choose fast operation after a good result and outsource after a bad one. The expected net score is 0.5 × 76 + 0.5 × 55 − 5 = 60.5. The net informational gain is now 5.5 because the workshop could already earn 55 by outsourcing. Comparing 60.5 with the 40 from cautious operation would wrongly attribute the benefit of outsourcing to the test. Adding a feasible alternative changes both the conditional policy and the value of testing.

If the outsourcing offer instead expires before the test returns, that combined policy is unavailable. Compare its immediate 55 with the original test-based 53.

The value of the test depends on the aim and the choices still open when the result arrives. During use, the operator checks the assumption that test delay leaves both actions available and that the observed test characteristics apply to this material. If either premise changes, revise the dependent comparison. The result does not require redesigning the workshop's control architecture.

#### C.43:5.2 - A feasible local correction can defeat the next commitment

**Example of distinguishing a shortage of capacity from a delay in learning which action to take.** A service team has one qualified specialist available from 09:00 to 15:00. Under the stated conditions the repair takes four hours and the team’s other accepted obligation takes three. Each is ready to start and can be completed on its own in that window. If their work is distinct and the specialist is needed throughout, seven hours are required. The team cannot deliver both by 15:00.

Now suppose both durations include the same one-hour inspection. Its result meets both recipients’ acceptance conditions, and the remaining work is distinct. The specialist can inspect from 09:00 to 10:00, complete the repair from 10:00 to 13:00 and use the last two hours for the other obligation. If material for those last two hours arrives only at 14:00, six hours of capacity in total no longer secures both deliveries. If four and three hours are only lower bounds, subtracting the shared hour gives a lower bound of six hours. For a promise covering uncertain durations, establish how the deadline can be met throughout the promised range. With the stipulated durations and the material ready by 13:00, the exhibited schedule works.

Suppose the repair must start at 10:00. By 10:00 the specialist can receive and interpret the inspection report and choose the right one of two procedures. The specialist can carry out either in the three hours reserved. With these timings, an authorized team can promise both deliveries before the inspection.

Now suppose the two procedures need incompatible first operations at 10:00 and only the inspection report can tell the specialist which to use. If the report arrives at 10:15, the specialist has time for either procedure and no reliable way to choose at 10:00. The team could arrange for the specialist to receive and interpret the finding before starting. Alternatively, could both procedures begin with the same work? Check whether that work would allow time to receive the finding at 10:15, interpret it and choose while still leaving enough time to finish either repair by 13:00. The useful deadline for the finding depends on when the work has to diverge and how long the specialist needs to act on the information.

When the distinct work requires seven hours, possible changes include obtaining another qualified hour usable on the work in time, agreeing with the affected recipient on a different scope or deadline, or asking the authorized participant to choose which consequence to accept.

If another qualified specialist becomes available in time, the team may be able to keep the original promise. If the client can release the team from one of the obligations and does so, reconsider the goal even if the forecast was correct. If neither remedy can take effect in time, reconsider the standing allocation of work or the authority to change it.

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

Consider a constructed case. A team produces sound diagnoses with one expert's help. Its other members can calculate candidate explanations, but cannot yet recognize when an important modeling assumption has failed. The current work is successful; the wanted development is the team's ability to handle that judgement when the expert is unavailable.

The recommender recovers the connection: the team can calculate and can obtain a judgement about a failed assumption from the expert today. To secure that judgement after the expert leaves, establish who must then make it and what help will still be available. It constructs three proposals to examine against the team’s aims and commitments. Continue buying qualified diagnosis as a service; practise contrasting cases and receive feedback on the missing judgement; or change the working Method so ordinary cases are handled locally and exceptional cases obtain a reserved expert contribution.

Continuing the service can secure delivery if another qualified contributor will be available when needed. Under the practice proposal the team tries contrasting cases and receives feedback. For a claim about its resulting capability, examine a judgement it makes with the support permitted after the expert leaves. For an exception service to work, the team must recognise when to ask. If that takes the very diagnosis the expert supplies, arrange earlier review or develop a cue the team can use (§4.2). A combination can protect current delivery while development proceeds.

For the practice proposal, begin with expert feedback on the distinction the team has missed. Later give the team a new request among ordinary cases at a time when help would usually be available, then on a later occasion under the support conditions expected after the expert leaves. Leave the need to examine an assumption for them to recognize. Observe which relation they expect to hold, which observations could distinguish its failure from an error in calculation, and which conclusion follows from the findings. A case announced as “find the failed assumption” can show how the team investigates a named difficulty.

Compare the alternatives from the team's present repertoire and commitments. Practice consumes time that could deliver existing work; the expert must have time to give the proposed feedback; continuing external help remains part of the result where required. Choose the combination only if its additional attainable capability and future uses warrant that burden. An AI assistant can supply contrasts or perform calculation, but the comparison asks which consequential judgement the resulting team can obtain and under what continuing help.

Suppose qualified expert support remains available for six weeks. Two practice periods each week and the expert's feedback time can be reserved without displacing the team's existing delivery commitments. For its planned work after those six weeks, the team values the expected gain in independent judgement more than the other available uses of that time.

The completed recommendation is: "Retain expert-supported delivery and undertake the bounded practice programme. Use unseen cases to establish what judgement becomes dependable and what help must remain." The responsible team chooses that combination and reserves the means. Capability has to be established through the ensuing work.

During practice, a new observation makes an exercise variation a plausible way to improve the next session. An AI recommender can compare it at low cost within its available means. Suppose the available comparison supports no improvement in attainable learning or later use over the selected exercise, while discussing the change would interrupt the team's work.

Retain the selected programme. The comparison was worth making if its expected benefit justified the effort before the result was known. Its result gives no reason to present this variation or require the team to investigate it. Reuse that comparison while its basis holds. A newly feasible exercise that develops the missing judgement sooner could instead justify advice even while delivery remains successful.

During implementation, team members examine previously unseen cases, decide which assumption matters and explain the resulting change of diagnosis. The receiving work then checks those judgements with appropriate subject evidence.

Suppose they become dependable with a short independent review supplied by the expert, but not without it. The achieved configuration now includes that review. The next choice can retain it, reduce its burden through further development, or use the supported capability in a new family of diagnoses.

Now suppose the expert announces an earlier departure and the retained review will become unavailable before the next planned reconsideration. Waiting to present this change would leave the team relying on unavailable support.

The recommender raises it in time for the responsible chooser to obtain a qualified replacement, restrict the work to an independently supported scope, or stop the unsupported work. The earlier decision to limit routine advice does not govern this changed continuation. A proposed replacement becomes available only when its required capability, agreement and time are established.

A new family of diagnoses may expose a limit shared by all performers. The next useful intervention can then be development of the diagnostic Method rather than more repetitions of the same exercises.

If the recommender repeatedly prescribes exercises for this shared methodological gap, its diagnostic distinction becomes a candidate for repair. The observed limitation can therefore redirect development to the team's capability, the diagnostic Method, or the recommender's diagnostic distinction. A change to the recommender earns its place through better subsequent development and its full burden, including any additional observations or human interpretation it needs.

#### C.43:5.5 - Explain both effective and ineffective feedback in the same account

Consider a stipulated discrete-time model `x_(t+1) = x_t + u_t`. Its controlled quantity is deviation from zero, and its available input is `u_t = -k*x_t`. Assume current state observations and immediate execution, without saturation. The resulting update is `x_(t+1) = (1-k)*x_t`.

At `k = 0.5`, successive deviations are one half and one quarter of the initial deviation. At `k = 2.5`, they are `-1.5*x_0` and `2.25*x_0`: the sign alternates and the magnitude grows. Both settings realize observation-dependent feedback in this model. The second is unsuitable for reducing the deviation, even though the description contains a sensor, rule and actuator.

At `k = 0`, the input is zero and this correcting dependence disappears. The equation describes that limit; whether holding a zero input is a useful chosen action is a separate question about the situation.

Suppose an updating component and parameter memory are distinct parts of the controller assembly. The component selects a new gain from observed behavior and writes it to the memory used by the acting controller. A.12 can expose this internal action.

If the update changes the gain from 0.5 to 2.5, its being controlled and traceable does not make the result an improvement. The changed rule must be compared through its consequences for the subsequent operation. A recovery to an earlier qualified setting is available only if the implementation retains and can restore it under the current conditions.

Now change the observation condition: the rule receives a delayed state. The original immediate-observation update no longer describes the joined operation. Recover the delayed information and the implemented rule, then evaluate that model or change the arrangement. Do not fix the explanation by declaring the missing timely observation a zero state. These returns preserve the common control relations while changing the subject calculation needed.

#### C.43:5.6 - Obtain a decisive check before a difficult-to-reverse change

Consider a constructed archive migration. Removing the old service would also remove the team's ordinary recovery route. The responsible operator has authorized removal only after compatibility of the required formats and operations is established. A qualified ten-minute check on an isolated copy can settle that compatibility question under the stipulated migration conditions; it finishes while both migration and retaining the old service remain available.

The present uncertainty distinguishes continuations with different consequences. A compatible result allows the operator to consider migration under the remaining established conditions. An incompatible result keeps the old service in use while the migration Method is repaired. Running the check preserves that conditional choice at a burden the team accepts.

The completed advice is: "Perform the compatibility check before removing the old service. Continue the migration only after compatibility has been established and the other conditions are satisfied. If incompatibility is found, retain the old service and repair the migration Method. If compatibility has not been established in time, retain the old service." This advice selects inquiry and a conditional continuation. The check and migration remain to be performed.

If the selected check is unavailable, other qualified evidence may establish the same compatibility in time. Under an agreement that also prescribes this particular test before removal, other evidence can establish compatibility while the test remains due unless a substitute or exception is authorized (**C.11.DUA:4.2–4.3**). If compatibility has not been established in time, removal remains unavailable under the authorization. Difficulty obtaining evidence does not establish compatibility. The team can retain the service or pursue a feasible revision through the responsible authority. The qualified check supports its stated compatibility conclusion; other migration properties require a basis.

Change the receiving use. The team now needs only an explanation of the formats' conceptual differences and makes no migration commitment. Suppose the available specifications suffice for that explanation and the check's possible outcomes would leave it unchanged. Give the supported explanation with its scope. A later migration reopens the compatibility question. The worthwhile inquiry changed with its receiving use, while the requirement governing removal retained its force.

