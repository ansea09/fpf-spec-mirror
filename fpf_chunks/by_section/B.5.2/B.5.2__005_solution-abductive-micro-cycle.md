---
chunk_kind: "child"
pattern_id: "B.5.2"
pattern_title: "Generate and Compare Candidate Explanations (Abductive Loop)"
section_id: "B.5.2:4"
section_title: "Solution - Abductive micro-cycle"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.2/B.5.2__005_solution-abductive-micro-cycle.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "B.5.2 — Generate and Compare Candidate Explanations (Abductive Loop)"
  - "B.5.2:4 — Solution - Abductive micro-cycle"
line_start: 56830
line_end: 56911
dependencies:
  - "A.10"
  - "A.16"
  - "A.22.CGUS"
  - "A.6.P"
  - "B.3.3"
  - "B.4.1"
  - "B.5"
  - "B.5.2.0"
  - "C.28.CM"
keywords:
---

### B.5.2:4 - Solution - Abductive micro-cycle

For a check of a supplied explanation, use its implications first (§1). To generate or compare explanations, start from the question admitted under `B.5.2.0` (§4.3). Use the four steps below. Preserve enough of the comparison for another investigator to reopen it (§14.3). Abduction alone assigns no `AssuranceLevel`.

#### B.5.2:4.1 - Nature of abduction in FPF

Abduction develops candidate explanations, models or conjectures for a declared explanatory prompt and compares their plausibility. Prefer a candidate only to the extent that the comparison warrants that preference. A conjecture's plausibility may justify keeping or using it for a bounded purpose; it does not establish its causal mechanism or a stronger empirical claim. Deduction, evidence synthesis and action choice keep their questions.

#### B.5.2:4.2 - Four-step micro-cycle

| Step | Core activity | Required publication outcome |
|---|---|---|
| **1. Frame the prompt** | State the initiating explanatory question precisely enough that the finding, difficulty or expected effect to be explained is explicit. | A prompt account with its open question, species, scope and motivating grounds under `B.5.2.0`; reuse an adequate existing account. |
| **2. Generate candidate hypotheses** | Develop candidates that could explain the prompt and look for serious rivals. | The candidates considered, including any limit from not identifying a serious rival. |
| **3. Apply plausibility filters** | Compare candidates against explicit plausibility criteria. | A short rationale stating why each considered candidate remains live, is deferred or is rejected, and what comparison those grounds support. |
| **4. Return the supported result** | Select a conjecture when the comparison warrants it; otherwise return the applicable outcome in §14.2. | A hypothesis-bearing `U.Episteme` with its prompt, selection rationale, any live rivals, supports, fragilities and allowed use when a conjecture is selected; otherwise the justified abort, defer or split outcome. |

**How could I get a first explanation or a rival?** With one finding, trace what could produce it and how it came to be reported. Try varying an input or a condition of the work in your account to predict a contrast. Try varying only how cases reach the report, or how the observations are recorded ([B.5 §4.1.2](https://fpf.tools/B.5:4.1.2)). With a contrast, work back from it. Which change in the work, in its surroundings or in how we observed it could produce both outcomes under their respective conditions? For a theoretical conflict, recover each result’s premises. Vary one that could change what follows.

**Keep the observation and move the effect.** If several contributions add to the reported result, increase one and decrease another by the same amount. Follow the change through all other observations and constraints ([B.5.QD §4.2](https://fpf.tools/B.5.QD:4.2)). What mechanism could make that redistribution possible? Where could we observe the difference before it cancels? Check whether observing it would change the mechanism.

**Has the mix changed?** For a change in a mean, keep the earlier mean within each class and apply the later shares. The difference from the earlier overall mean is what changing the shares alone would produce on that basis. The remaining difference is the sum of within-class changes weighted by the later shares. Opposite changes can cancel. Use comparable classes and an earlier mean for each class with positive later share. Where that is missing, identify the unassessed contribution. The calculation alone does not tell us why the mix or the class means changed.

What do even my rivals assume? Can I explain the contrast without that assumption? Could the [choice of evidence](https://fpf.tools/Library.Reference:9.3.2.2.1) account for the agreement? If so, model the observer’s choice too. Would I still expect the contrast with material selected another way? Keep a candidate when I can show what follows for the prompt. A rival strengthened by deduction, evidence or a probe may lead me to replace, narrow or reopen the prime hypothesis (§14.3).

If the inquiry needs a deliberate search across different kinds of explanations, [choose what differences to preserve and how to generate them](https://fpf.tools/B.5.2.1:4). If the next question is what to do, [turn the competing accounts into changes you could make](https://fpf.tools/C.39:4.3). Sometimes the same change works under all of them. If no intervention comes to mind, [start with the next action you want to enable](https://fpf.tools/C.39.INV:4).

#### B.5.2:4.3 - Entry discipline via `U.AbductivePrompt`

`AnomalyStatement` remains a prompt species, but it is not the only one. `B.5.2` also accepts the broader prompt species governed by `B.5.2.0`, such as `ProblemCuePrompt`, `OpportunityCuePrompt`, and `ProbeCuePrompt`.

#### B.5.2:4.4 - Plausibility filters

The filtering step is local and context-sensitive, but the criteria used **SHALL** be explicit. Typical filters include:

- **Parsimony.** Does the candidate introduce only the additional structure that the prompt requires?
- **Explanatory reach.** How much of the prompt does the candidate account for?
- **Consistency with established constraints.** Does the candidate avoid collision with trusted pillars, mechanisms, or scope declarations?
- **Falsifiability / probeability.** What implication, deduction or possible observation could discriminate the candidate from its rivals? Keep that question separate from whether a check is obtainable and worth performing now.
- **Scope fit.** Is the candidate framed for the declared prompt scope rather than for an inflated or shifted target?

Choose the filters for the explanatory question and intended use. Give their grounds, any decisive comparison and unresolved trade-offs. If a causal conjecture lacks a testable implication because the mechanisms are unclear, construct comparable accounts with C.28.CM and bring their conditional consequences back here.

**Can two observations settle what each leaves open?** What can you adjust in each model to fit one observation? Would the *same* adjustment have to fit a second? Trace each predicted response back to what you can vary or observe. Try a condition that enters the two accounts differently. Keep each adjustment fixed for as long as its model requires. Derive the pairs of readings each allows, then the reports the investigator would receive. If the reports can coincide, exhibit how. Guaranteed separation requires disjoint sets of reports.

**A fixed offset.** Suppose two accounts predict known responses `f(x)` and `g(x)`, each up to an arbitrary additive constant fixed throughout a series. Each reading can err by any amount from `−e` to `e`, in any combination. A single reading fits either account. For a series subtract the predicted value at each setting from the reading. The unknown constant must lie within `e` of every residual. This is possible exactly when the extreme residuals are at most `2e` apart. Their midpoint then works. If neither account fits, reopen the assumptions.

**Which settings should we request?** Choose two settings attainable in one series with the same offset and establish whether the report preserves the signed change at the assumed precision. Subtraction cancels the constant. Each predicted change allows errors up to `2e` either way. The intervals are disjoint exactly when the predictions differ by more than `4e`. Their difference is the change in `f − g`. For one guaranteed distinction, stop when a feasible pair clears that margin (§15.1).

If any two settings in an explicit finite menu can be combined, keep the smallest and largest values seen and their settings in one pass. Their final spread is `D`. For a monotone difference on a closed interval use its endpoints if attainable. To rule out guaranteed separation, an upper bound of `4e` on the spread suffices. A search cut short without such a bound may leave the question open.

If `D ≤ 4e`, add the midpoint of those extremes to `g`. These curves differ by at most `2e` everywhere. At every setting their halfway reading fits both. Even choosing each new setting from earlier readings cannot guarantee separation. For `0 < D ≤ 4e` a particular change can still fit just one account. Recalculate for a constrained offset, a different error relation or a coarser report.

**Will a later rival still be testable?** For a test on that pair alone, derive the change each rival predicts. With observed change `d`, a prediction `p` fits exactly when `|p − d| ≤ 2e`. Keep the signed change and its conditions or, for an agreed list, [encode which intervals contain it](https://fpf.tools/C.29.1:4.4). For arbitrary real predictions, every two possible changes `d₁ < d₂` are distinguished by `p = d₁ − 2e`, which fits only the first. No finite list of messages will do for a continuous range.

For a test of the whole series, subtract the same reference reading in the series from every reading. Retain all settings, relative readings and measurement conditions, including the reference setting with relative reading zero. Subtract each rival’s predictions at those settings and check the spread of the residuals against `2e`. Subtracting the reference value shifts every residual by the same amount, leaving the spread unchanged. A change between the endpoints alone can hide an incompatible reading in the middle. For a pair where only a range of possible changes survives, a prediction fits throughout when its interval contains the range. It fits nowhere when the two are disjoint. Otherwise identify which possible readings would change the answer. Revisit the comparison if the probe, the warning or the proposed response itself changed what could be observed ([C.43 §4.1.1](https://fpf.tools/C.43:4.1.1)).

#### B.5.2:4.5 - Abductive Unfolding Structure Block

When the question concerns possible continuations of abductive work and their conditions, use A.22.CGUS's ordinary branch. Open its formal branch only when the receiving use depends on the unfolding organization's CGUS identity or membership; reuse of a hypothesis note alone does not require that branch.

```text
AbductiveUnfoldingStructureBlock:
  unfoldingStructureRef: one independently identified A.22.CGUS structure
  abductivePromptRef:
  cueSetWithDownstreamPatternAlternativesRef:
  rivalHypothesisSetRef:
  hypothesisGenerationLoci[]:
  plausibilityConstraintRefs[]:
  evidenceReturnLoci[]:
  languageStateMoveRefs[]:
  poolPolicyOrSelectionRef?:
```

Use `unfoldingStructureRef` to designate the selected structure. Recover its constituents, obtaining relation occurrences, applied constraints and selection-use frame under A.22; qualify its loci and potential continuations under A.22.CGUS. Keep the describing record separate from that identity.

Use `cueSetWithDownstreamPatternAlternativesRef` when the prompt still carries several possible patterns for the next question. Use `rivalHypothesisSetRef` for the candidates compared and preserve the comparison limit when no serious rival was identified.

Use `evidenceReturnLoci[]` to say where later evidence, deduction, probe design, or assurance work can return; do not use those loci as evidence. Abductive plausibility comparison remains here. When a distinct result is needed, use C.18 for archive or front claims, C.19 for live-pool policy, G.5 for a selector's selected-set declaration, or the method for the required comparison.

`AbductiveSearchUnfoldingStructure` is a local designation for an A.22.CGUS structure selected for an abductive-search question; it supplies no additional identity rule.

