---
chunk_kind: "child"
pattern_id: "C.28"
pattern_title: "CausalUse-CAL: Causal-Use Questions, Identification, and Realizability"
section_id: "C.28:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.28/C.28__007_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.28 — CausalUse-CAL: Causal-Use Questions, Identification, and Realizability"
  - "C.28:5 — Archetypal Grounding"
line_start: 77814
line_end: 77929
dependencies:
  - "A.10"
  - "A.15"
  - "A.2.4"
  - "A.3.2"
  - "A.6"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.19"
  - "C.24"
  - "C.26"
  - "C.27"
  - "D.5"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
  - "CausalUseSupportResult"
  - "Pearl Causal Hierarchy"
  - "Structural Causal Model"
  - "association"
  - "causal diagram"
  - "causal estimand"
  - "causal fairness"
  - "causal support components"
  - "causal-RL evaluation"
  - "causal-use question"
  - "causality ladder"
  - "counterfactual"
  - "counterfactual sampling realizability"
  - "identification"
  - "intervention"
  - "natural choice"
  - "off-policy causal evaluation"
  - "target trial"
---

### C.28:5 - Archetypal Grounding

**System.** Higher completion among recipients of X than other eligible users in the same period gives a group difference. With recipients alone use :4.16. Before relying on the difference for deployment, compare the proposed use with the study. Check who would get X instead of what alternative, how it would be delivered and what would count as completion. Check what warrants attributing the difference to X (§§4.4, 4.9).

**Counterfactual fairness.** For this claim after a policy change, recover the rung, estimand and extra identification assumptions. If using an estimate, check consistency too. Missing grounds reduce support even with more data. D.5 makes the audit judgement in `BiasAuditReport@Context`.

**Policy.** For a new rule evaluated on logs use :4.6 and :4.16. State the horizon, changed endpoints, estimate, uncertainty and limits on optimality. Whoever is authorised to choose can use C.11 to compare the alternatives (§4.9).

**Causal RL.** An online learner combines logs, interventions and a proposed counterfactual source. Can it obtain samples? Did it? What do they establish? Replay reward alone cannot settle optimality.

**Evidence Work.** A lab's `CounterfactualSamplingRealizabilityResult` gives its Method and construction. The WorkPlan still looks ahead. Apply :4.8 to dated Work, resulting samples and any relied-on assignment before claiming `realizedCounterfactualSamplingData`. Identification remains separate.

**Simulation.** Assumptions and validation may support rehearsal or sensitivity analysis only. See :0 for pure output reports.

**Transport.** Care environment and measurement can change for the same population. Give both environments and data-generating regimes, assumptions and transfer formula.

**Benchmark.** Comparing an observational predictor, intervention optimizer and counterfactual policy in G.9 can establish a comparison, leave only a narrower question answerable or require abstention after :4.16. Use G.5 if selection is also required.

#### C.28:5.1 - Who would finish under either course?

**Ordinary first result.** Suppose teams choosing method A completed more tasks than other teams. Report the association. Could task difficulty or prior capability explain both uptake and success? Find a design or evidence distinguishing those accounts before crediting A. Comparing teams that finished after method A with teams that finished without it could change who enters the comparison (§4.3).

**When could a warning change the work?** One choice is whether to make a forecast available during planning. Another is what to do on receiving it. A person already expecting a warning may have changed the proposal. For the first question recover the work eligible before that expectation, including proposals later withdrawn. For the second, establish what still lay within the recipient’s power when the warning arrived. If a forecast may have prompted revision, keep the earlier proposal, the grounds for the forecast, what reached the chooser, their reasons and the revision when the question requires them. These can establish that the warning informed the choice. To establish its effect, derive or bound the outcome under the alternative procedure (§4.8).

**Can the apparent advantage reverse?** Suppose we know what each of two procedures A and B would achieve for a population of ten equally weighted jobs. Eight would finish under each. Seven would succeed under A and six under B. Of those that finish, A has the higher fraction of successes. What about the jobs that would finish either way?

At least six jobs belong to both groups (§4.4). Suppose exactly six do. A can put two successes outside the six and five inside. B can put all six successes inside. On those same six jobs A would then do worse by one success. At the opposite extreme A puts six successes inside and B only four. With no further constraints the difference in success rates within the common group ranges from a loss of one sixth to a gain of one third. A larger overlap cannot widen the bounds. If all eight finishers are the same, A gains one success in eight. Which grounds would let us use that last comparison?

**What supports the comparison?** For `treatment_effect_in_population_P`, a study using `AdjustmentSet_Z` records the data regime, adjustment argument and conditions for reconsidering confounding and overlap in `backdoor_adjustment_derivation_7` (§4.4).

**Ordinary effect case.** A randomized treatment study records `interventionWellDefinedOrConsistency=clear`, `temporalOrdering=clear`, `positivityOrOverlap=clear`, `interferenceOrSpillover=notApplicable`, `selectionCensoringOrMissingness=clear`, and `measurementErrorOrConstructShift=clear` for its declared target and window. The screen points to the trial and estimate results; it does not repeat them.

**Countercase.** An observational cohort has the right rung label and a plausible estimand, but records `exchangeabilityOrConfounding=liveThreat` and `positivityOrOverlap=liveThreat` because severity is unmeasured and one treatment region has no comparator. The claimed effect remains `unsupported` until a suitable design or new evidence closes those threats; a suitable bound can instead support a correspondingly bounded claim. “Observational data” was classified correctly; that label does not establish validity.

#### C.28:5.2 - Which change would separate the explanations?

**Replayable nonidentified case.** In a constructed binary treatment/outcome example, the observed law is `P(X=0,Y=0)=0.5` and `P(X=1,Y=1)=0.5`. Two models allowed by the stated assumptions reproduce that same law:

- Model M0 has an unobserved fair binary input U, `X=U` and `Y=U`. Replacing X by either constant leaves `P(Y=1)=0.5`, so the average intervention contrast is 0.
- Model M1 has the same U and `X=U`, but `Y=X`. Replacing X by 1 gives Y=1; replacing X by 0 gives Y=0, so that contrast is 1.

The two compatible models give different values of `E[Y|do(X=1)]-E[Y|do(X=0)]`. An exact value therefore cannot be identified in a class admitting both. More observations of that same joint law cannot settle which effect is correct.

For this stipulated population law with consistency and binary outcomes, every observed 0 under action 0 gives the interval `[0,1]`. So does every observed 1 under action 1. The mean gain therefore lies in `[0,1]`, with M0 and M1 attaining the endpoints. This rules out a negative mean effect but leaves open whether the mean improves by at least 0.25.

Set X to 1 throughout the same target population. M0 predicts a probability for Y = 1 of 0.5 and M1 predicts 1. Merely replacing X with an independent fair draw would leave the marginal probability of Y = 1 at 0.5 in both models. In that experiment, compare outcomes by assigned value. To establish what evidence we could obtain, check assignment, measurement and whether the intervention would preserve the other mechanisms (§§4.3–4.4).

**Replayable sensor case: observation and intervention.** Let `H` denote binary high load and `S` a binary alarm. Stipulate `P(H=1)=0.5`, `P(S=1|H=1)=0.9` and `P(S=1|H=0)=0.1`. Bayes' rule gives `P(H=1|S=1)=0.9` and `P(H=1|S=0)=0.1`. These are observational questions about the stated joint distribution.

For the query `P(H=1|do(S=0))`, additionally specify a structural model: H is determined by an exogenous random input; S is a noisy measurement of H with separate independent noise; S has no influence on H. Replacing the S mechanism by the constant zero preserves the H mechanism and its input distribution, giving `P(H=1|do(S=0))=0.5`. This derivation is an identified model-based result under those assumptions. The [corrected Pearl, Glymour and Jewell primer, p.55](https://bayes.cs.ucla.edu/PRIMER/mueller-edits-questions-pearl-etal-2016-primer-errata-pages-august2019.pdf) explains the mechanism-replacement operation.

If the alarm controls cooling, specify the intervention time and the subsequent load mechanism before answering a later-load question. [F.0.2:5.5][fpf-f0-2-5-5-ref] uses this distinction when comparing source theories for an explanation.

For the same past episode, conditioning on the alarm that actually sounded and then considering forced silence leaves a high-load probability of 0.9 under these mechanisms ([C.28.MR §5.1](https://fpf.tools/C.28.MR:5.1)). That comparison adds a condition about this episode to the question in §4.1.

#### C.28:5.3 - What do the records establish?

**Constructed target-trial mapping.** `HypertensionEmulationMap-2025` maps `HypertensionTargetTrial-1` to `ClinicRecords-2022-2024`: age and diagnosis fields implement eligibility; prescription records distinguish the two treatment strategies; the prescription date supplies assignment and time zero; encounter records map the twelve-month follow-up; and the recorded systolic-pressure field maps the outcome. `GapRecord-17` states that adherence after prescription is not observed, `ResidualConfoundingAssessment-17` retains unmeasured severity as a live threat, and `SensitivityMap-17` points to the negative-control and quantitative-bias analyses. The result supports construction and review of this emulation. It does not by itself establish identification, low bias, or a transportable effect; new severity or adherence data reopen it (§4.6).

**Constructed non-DML estimate.** A randomized trial cites `random_assignment_identification_4`, `trial_data_8`, `DifferenceInMeansMethod_2`, `standard_error_result_5`, and its attrition sensitivity check. It needs no orthogonal-score, nuisance-model, or cross-fitting fields. The estimate supports only the declared population, outcome, assignment, and follow-up window.

**Testing a proposed representation.** A staffing record gives the hours available each day. Move some hours from the early shift to the late one without changing the total. Can the early shift still carry out the proposed intervention? If the answer changes, retain the timing or restrict the claim to what holds across the permitted allocations (§4.6). Even when both shifts can act, follow the change through later work. If a later answer changes, a representation adequate for the first decision may still fail for the longer horizon. For performance under a policy establish identification and evidence for the target. Check the correspondence again for another site, measurement scheme or family of interventions.

An authenticated meter log can establish a reading when calibration, configuration and time match the question, even if the operator is unnamed. Two reports copied from that reading share one observation. Which additional fact would we need to attribute the reading to a named operator (§4.8)?

#### C.28:5.4 - Which change of policy can we evaluate and carry out?

| Class | What selects the action? | Example for X° = 0, 1 |
| --- | --- | --- |
| `naturalBehaviorPolicy` | The ordinary mechanism | Follow it → 0, 1 |
| `interventionalPolicy` | Replace it with `X = g(Z)`, possibly randomized | Always use 0 → 0, 0 |
| `counterfactualPolicy` | May observe X° and use `X = g(Z, X°)` | Reverse it (`1 - X°`) → 1, 0 |
| `mixedPolicy` | Both the natural and interventional alternatives are available | May follow the ordinary choice or use a specified replacement |

An independent fair coin might choose between following and always using 0. A choice based on the value of X° would require checking the rule against the distinctions in §4.10.

**Reversal (§4.10.1).** Two repair routes each work for half the jobs if always used. With ordinary routing a quarter succeed. Reversing would give three quarters. To achieve that rate in expectation, the dispatcher needs each ordinary proposal in time to send the job the other way. [C.28.CM §5.3](https://fpf.tools/C.28.CM:5.3) illustrates how eliciting a proposal can change the answer. Stopping the work to ask could itself alter the outcome.

**Example. Why does the draw matter?** With three routes, suppose equal shares initially take each route, none succeed and always using any one route would succeed on a third of all jobs. Arrange the routes in a circle. Each job might succeed only on the next route, or only on the preceding one. The same totals allow moving everyone one place forward to succeed on all jobs or none. Yet switching uniformly to one of the other two gives one half for every compatible account. Assigning the next route within one known group and observing success or failure would separate the two proposed accounts under these exact outcomes. Other accounts may remain (§4.10.2).

In the rule that moves one place forward, route A gets probability one after one of the other proposals and zero after the other. That is the column that fails the test. With uniform switching every route gets probability one half whenever another is proposed. Here each `cₐ = 1/2` and `d = −1/2`. Subtracting half the ordinary mean from half the sum of the three fixed means recovers one half. Suppose the alternative rule instead gives equal chances to moving forward and to following the proposal. The gain of moving forward over this alternative would be half the unknown gain over following. In each column the two remaining groups have coefficients ½ and 0. Each can hold all the successes in that column. Filling the higher coefficient first gives a gain of ½ across the three columns, and filling the lower first gives zero. To compare two rules whose difference *is* determined, keep the same chance of moving forward in both and spend the remaining chance on following in one and on always using A in the other. With equal chances, the first minus the second gives `(n − m_A)/2 = −1/6` in both accounts.

**Unequal weights (§4.10.2).** Jobs weigh 1, 2, 3 and 4. The proposal groups A, B and C weigh 3, 3 and 4. Ordinary routing and fixed routes A and B have no successes. Fixed C succeeds on weight 1. Moving only group A to C gains 1/10 if A contains the first job and zero otherwise. Look for that job’s original proposal in the dispatch record. If it is still missing and the alternatives still matter, ask for evidence of what was proposed then.

* Change just the weight of successes under B to 1. Only the lightest job can supply either success. Its proposal cannot be B or C since all ordinary outcomes were failures. It must be A. The extra margin settles the gain without asking the dispatcher.
* Instead keep B at zero and let fixed C succeed on weight 3. Even knowing A contains the first two jobs leaves gains of both 3/10 and zero possible. The successes could be the first pair or the job weighing 3. Evidence of success or failure under C on any of those three would distinguish the accounts. A new trial supplies it only if its result transfers to that job.

To switch A to C the dispatcher need only know whether B was proposed. Both other proposals lead to C. To retain the option of following the original proposal too, distinguish A from C as well.

#### C.28:5.5 - How far can the conclusion travel?

**What could we report now (§4.13)?**

| Case | Plain bounded result |
| --- | --- |
| association only | “Association established. Effect open.” |
| temporal change only | “Change recorded. Cause open.” |
| non-causal simulation | “The simulator produced these traces.” |
| simulation used causally | “The validated model supports this conditional comparison. We have no field or intervention evidence from it.” |
| metric-only fairness | “Disparity measured. Causal fairness open.” |
| logged policy | “Evaluation covers these policies and overlap. Optimality open.” |
| cross-rung benchmark | “Trace each comparison to its question. State the grounds for carrying any part of the result across, and what remains open. Qualify parity or abstain.” |

**What would it take to defend the stronger claim (§4.16)?**

| Case | Result |
| --- | --- |
| “Users who received X improved, so X works.” | Comparable before and after observations permit within-group change. Comparing by receipt requires variation in receipt. Attribution also needs a warranted alternative. |
| “We changed X once, so the policy works everywhere.” | Separate the action, what followed and what would otherwise have happened. For transfer, follow each changed condition in the new setting to the inference that relied on the old one (§4.6). |
| “The simulator shows what would have happened.” | Exit to model reporting or supply the validation, assumptions and limits in :0 and :4.13. |
| “The trial was randomized, therefore the estimate is valid.” | What was assigned? Check the intended contrast, interference, attrition, measurement, adherence and analysis (§4.4). |
| “The observational estimand is identified.” | For `identified` give the expression or derivation, for `bounded` the bound, for `nonidentified` the obstruction or witness. |
| “The fairness metric improved, therefore the intervention is fair.” | Report the metric. For counterfactual fairness apply :4.6 before D.5. |
| “Logged replay says this policy is optimal.” | Follow the new rule to histories it could reach. Check what the logs support there (§4.6). Allow for confounding, transfer and uncertainty. Optimality still needs a comparison with the alternatives. |
| “Method A beats Method B causally.” | Compare rungs, estimands, support components, endpoints and windows in G.9. Apply :4.13 to mismatches. |

