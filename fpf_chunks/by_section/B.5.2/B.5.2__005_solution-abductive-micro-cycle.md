---
chunk_kind: "child"
pattern_id: "B.5.2"
pattern_title: "Generate and Compare Candidate Explanations (Abductive Loop)"
section_id: "B.5.2:4"
section_title: "Solution - Abductive micro-cycle"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.2/B.5.2__005_solution-abductive-micro-cycle.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "B.5.2 — Generate and Compare Candidate Explanations (Abductive Loop)"
  - "B.5.2:4 — Solution - Abductive micro-cycle"
line_start: 53179
line_end: 53250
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

Start from the question admitted under `B.5.2.0` (§4.3). Use the four steps below. Preserve enough of the comparison for another investigator to reopen it (§14.3). Abduction alone assigns no `AssuranceLevel`.

#### B.5.2:4.1 - Nature of abduction in FPF

Abduction develops candidate explanations, models or conjectures for a declared explanatory prompt and compares their plausibility. Prefer a candidate only to the extent that the comparison warrants that preference. A conjecture's plausibility may justify keeping or using it for a bounded purpose; it does not establish its causal mechanism or a stronger empirical claim. Deduction, evidence synthesis and action choice keep their questions.

#### B.5.2:4.2 - Four-step micro-cycle

| Step | Core activity | Required publication outcome |
|---|---|---|
| **1. Frame the prompt** | State the initiating explanatory question precisely enough that the unexplained contrast, opportunity, or probe pressure is explicit. | A prompt account with its open question, species, scope and motivating grounds under `B.5.2.0`; reuse an adequate existing account. |
| **2. Generate candidate hypotheses** | Develop candidates that could explain the prompt and look for serious rivals. | The candidates considered, including any limit from not identifying a serious rival. |
| **3. Apply plausibility filters** | Compare candidates against explicit plausibility criteria. | A short rationale stating why each considered candidate remains live, is deferred or is rejected, and what comparison those grounds support. |
| **4. Return the supported result** | Select a conjecture when the comparison warrants it; otherwise return the applicable outcome in §14.2. | A hypothesis-bearing `U.Episteme` with its prompt, selection rationale, any live rivals, supports, fragilities and allowed use when a conjecture is selected; otherwise the justified abort, defer or split outcome. |

**Where would a rival explanation come from?** Work back from the contrast. What could produce the observed outcome under one condition and the comparison outcome under the other? Hold that factor fixed. Could an interaction, the way we observed, or an assumption produce the contrast instead? For an apparent theoretical conflict, recover each result’s premises. Vary one that could change what follows.

What do even my rivals assume? Can I explain the contrast without that assumption? Could the [choice of evidence](https://fpf.tools/Library.Reference:9.3.2.2.1) account for the agreement? If so, model the observer’s choice too. Would I still expect the contrast with material selected another way? Keep a candidate when I can show what follows for the prompt. A rival strengthened by deduction, evidence or a probe may lead me to replace, narrow or reopen the prime hypothesis (§14.3).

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

**Can two observations settle what each leaves open?** What can you adjust in each model to fit one observation? Would the *same* adjustment have to fit a second? Vary a condition under which the rivals predict different changes. Derive the pairs of readings each allows, then the reports the investigator would receive. If the reports can coincide, exhibit how. Guaranteed separation requires disjoint sets of reports.

For example, suppose the rivals predict known responses `f(x)` and `g(x)`, each up to an arbitrary additive constant fixed throughout a series. Each reading can err by any amount from `−e` to `e`, in any combination. There are no other constraints. A single reading fits either account. For a series, subtract `f(x)` from each reading at its setting `x`. One constant fits exactly when the largest and smallest residuals differ by at most `2e`. Their midpoint then works. Repeat for `g`. If neither fits, reopen the assumptions.

**Which settings should we request?** First check that we can produce both settings in one series with the offset unchanged and receive the signed change at the assumed precision. Subtraction cancels the constant. The two predicted changes differ by the absolute difference between the values of `f − g` at our settings. Each change can err by `2e`. Stop as soon as a feasible pair gives a difference greater than `4e` (§15.1).

If any two settings in an explicit finite menu can be combined, keep the smallest and largest values seen and their settings in one pass. Their final spread is `D`. For a monotone difference on a closed interval use its endpoints if attainable. To exclude separation, an upper bound of `4e` on the spread suffices. A search cut short without such a bound may leave the question open.

If `D ≤ 4e`, add the midpoint of those extremes to `g`. These curves differ by at most `2e` everywhere. At every setting their halfway reading fits both. Even choosing each new setting from earlier readings cannot guarantee separation. For `0 < D ≤ 4e` a particular change can still fit just one account. Recalculate for a constrained offset, a different error relation or a coarser report.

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

