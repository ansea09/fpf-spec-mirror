---
chunk_kind: "child"
pattern_id: "E.21"
pattern_title: "FPF Pattern-Quality Evaluation CharacteristicSpace"
section_id: "E.21:5"
section_title: "Archetypal Grounding - worked slices"
source_path: "FPF-Spec.md"
output_path: "by_section/E.21/E.21__006_archetypal-grounding-worked-slices.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "E.21 — FPF Pattern-Quality Evaluation CharacteristicSpace"
  - "E.21:5 — Archetypal Grounding - worked slices"
line_start: 127999
line_end: 128126
dependencies:
  - "A.17-A.19"
  - "A.19.ECS"
  - "A.6.1"
  - "A.6.P"
  - "C.16"
  - "C.2.P"
  - "C.25"
  - "E.10"
  - "E.11"
  - "E.19"
  - "E.2.DA"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.8"
  - "E.9.DA"
  - "F.18"
  - "F.19"
keywords:
---

### E.21:5 - Archetypal Grounding - worked slices

#### E.21:5.0 - Complete compact evaluation

**Exact example edition `EX.1@source-pin-1`.** The quotation gives the entire edition evaluated here. Campaign notes and unstated appendices are outside it.

> **EX.1 - Pin a reused rule to its source edition.**
>
> Use this when a team relies on a rule from a source that can change.
>
> First move: beside the decision, record the source title, exact edition or date, the exact rule used, and what that rule changes in the decision.
>
> If the edition or rule cannot be recovered, stop that reuse and retrieve it.
>
> Not this pattern when the source is background reading and no claim or decision relies on it.
>
> The pin lets a reader recover which source rule changed the decision.
>
> Example: a team records `Cooling Guide, edition 3, rule 7` beside the chosen inspection interval and notes that rule 7 sets the maximum interval; a mention of the guide in a reading list is outside this use.
>
> Reopen the decision whenever the source publishes any new edition.


The final sentence is deliberately defective: an unrelated editorial revision would trigger the same reopen as a change to rule 7. The evaluation below uses that text with the defect in place.

**Configuration and evidence basis.**

- `PatternOfConcernRef`: the complete quoted `EX.1@source-pin-1` edition.
- `ClaimScope`: first use of the quoted instruction to pin a source rule to one decision and determine whether a new edition requires reopening it. The instructor sets a floor of `3 sufficientlyExpressedForDeclaredUse` for judging that use in this exercise.
- `WorkingReaderScope`: the evaluator has E.21 and the quoted text. The person using EX.1 has the inspection decision and the cited edition of the rule.
- `IntendedUse`: decide whether a person relying on rule 7 could follow EX.1 through a change of edition. The instructor gives the quotation with its defect intact so a new evaluator can learn how to locate and justify a repair.
- `QualificationWindow`: until the quoted edition, E.21 scale, or named comparison evidence changes.
- `EvaluationEvidenceBasis`: all seven sentences of the quoted edition; its filled `Cooling Guide` case; its background-reading non-use boundary; the absent material-change test in the last sentence; E.2.DA's pinned source-use discipline and G.11's bounded currentness contribution as mature comparators; no README, ToC, retrieval, external SoTA, observed-use, or corpus-projection evidence.
- Ordinary path only: the evaluator reads and judges the text; this diagnostic use needs no additional reliance-bearing identity or receiving decision.

```text
PrecisionRestorationProfile:
  overallEffect: clean
  checkedLoci: all seven quoted sentences, the filled case, the grounded background-reading boundary, the pin's traceability use, and the last-sentence reopen rule
  affectedCoordinates: none — the overbroad refresh rule is evaluated in the coordinate table and finding, not through a precision-restoration layer
```

| Coordinate | Value | ShortRationale |
|---|---:|---|
| `WorkingSituationAndUseBoundaryRecognizability` | `3` | The edition states the rule-reuse situation, first move, stop, and grounded background-reading boundary, so `2` understates recognition; `4` would require the missed harm and practical payoff to be early and explicit rather than inferred from the later case. |
| `EntityOfConcernAndClaimScopeStability` | `4` | Every sentence stays on a source rule reused by one decision, so `3` understates stability; `5` would overstate one simple case that does not exercise a changed or competing source. |
| `PatternApplicationGuidance` | `2` | The reader can pin the edition and recover rule 7, so `1` would miss a usable operation. When an editorial update leaves rule 7 untouched, the final instruction still reopens the schedule. Following it cannot yield the required choice in that case, which rules out `3`. |
| `ClosureAndBoundedNonUseRecoverability` | `3` | Stop, return, the grounded background-reading boundary, and reopen are explicit, so `2` is too low; `4` would hide that the reopen condition is materially overbroad. |
| `SemanticKindAndNameRecoverability` | `4` | The terms consistently distinguish source, edition, rule, decision and pin, so `3` understates their clarity. The evidence covers one unambiguous use and gives no grounds for exceptional clarity at `5`. |
| `NeighborAuthorityAndBoundedUseFit` | `4` | The pin supplies a recoverable source return for the relying decision; the text asks the reader to record reliance and keeps the decision itself separate, so `3` understates the boundary; `5` lacks a replay of these boundaries when the relied-on edition or rule changes. |
| `EntityOfConcernPrimacyAndSemioBiasResistance` | `4` | The pattern opens with the working rule-reuse problem and action, not source apparatus, so `3` is too low; `5` would overstate primacy shown in one simple case without a competing source or publication claim. |
| `PracticalUseDeltaAndHarmPrevention` | `4` | The case shows how a decision stays traceable to rule 7 and the stop prevents unsupported reuse, so `3` understates the gain; `5` lacks a worked change showing how recovering the used rule changes the relying decision. |
| `UseAffordabilityAndApparatusProportionality` | `4` | First use asks for four nearby facts and opens no optional apparatus, so `3` understates affordability; `5` would overstate affordability demonstrated only for an already available citation, without exercising recovery of a missing edition or detection of a material change. |
| `RepairLocalityAndChangeImpactPredictability` | `4` | The last sentence gives a clear repair location and a single relying decision, enough to predict the effect. The evidence here covers the original instruction. To support `5`, show why changing only that sentence suffices. Trace the response to an editorial update and to a tighter limit that invalidates the chosen interval, keeping access to the rule. |
| `ProxyForValueSubstitutionResistance` | `3` | The pin identifies which rule to check when a new edition signals a possible change, so `2` understates its use. EX.1 treats that signal as sufficient to reopen the decision even when only the title changes. The needless review rules out `4`. |
| `ClaimJustificationTraceabilityCurrentnessAndReplayability` | `4` | Title, edition, rule, effect, decision, and stop are recoverable, so `3` understates replayability; `5` lacks a worked replay across two source editions. |
| `CaseCountercaseAndTransferCoverage` | `3` | The schedule and background-reading contrast make a genuine boundary of source reuse recoverable, so `2` would miss what the cases explain. For `4` the rule would also have to distinguish a change in the decision’s grounds from a purely editorial change. |
| `MaturePatternParityAndSelectedContentSufficiency` | `3` | `comparator=E.2.DA and G.11; selectedIngredient=pinned source use plus bounded currentness; currentLocus=sentences 2-3 and 7; missingOrLowering=sentence 7 lacks a material-change test`; this makes `2` too low, while the missing selected ingredient prevents `4`. |
| `SoTABindingAndCurrentness` | `0` | EX.1 makes no claim about the best known answer. Even `1` would imply such a claim is at least suggested. The pin locates an inspection rule. To reassess, obtain a comparison of ways to keep decisions current and show what that comparison warrants in the instruction. |
| `FormalClaimAdmissibilityAndLensFit` | `4` | The pin identifies a source and makes no measurement, scalar, causal or formal-model claim. Its precise scope warrants more than `3`. There is no comparison of formal claims in this use from which to infer an exceptional contribution at `5`. |
| `FalsifiabilityAndLoweringCondition` | `3` | Edition publication is an observable reopen trigger, so `2` is too low; `4` would overstate a trigger that does not distinguish material from irrelevant change. |
| `CorpusEntryProjectionAndEcologyFit` | `4` | The whole quoted edition is the entry for this diagnostic rehearsal, and the evaluation keeps its source and neighboring-pattern grounds outside the checked text. These inspected conditions support a clear bounded fit, so `3` understates it. Only this supplied expression is examined; no reinforcing in-scope projection or changed-edition case supports `5`. A later corpus-facing use needs its own evidence. |
| `EvolutionFrontAndRefreshDiscipline` | `2` | The edition states a refresh trigger, so `1` understates it; any new edition triggers refresh without testing whether the used rule changed, so `3` would overstate usable evolution discipline. |

Two consequences of the final sentence fall below the floor. One concerns the choice on receiving a new edition, the other maintenance of the refresh rule. The missing SoTA account is independent. Repairing the trigger alone leaves it at zero. The quotation, profile, table, status and limits below form the non-arithmetic `PatternQualityQBundle`.

```text
E.21 result:
  Pattern of concern: EX.1@source-pin-1, exactly as quoted
  Declared scope, use, reader, and window: follow a pinned rule into the decision about reopening one inspection schedule. A new evaluator judges that use from the quoted edition at the rehearsal floor of 3. Reassess if the edition, scale or evidence changes.
  Evidence basis checked: seven quoted sentences, filled case, background-reading near-miss, absent material-change test, E.2.DA and G.11 comparators, and the explicitly absent corpus, observed-use, and external-source evidence
  Status: repairBeforeUse

First repair for operational use: narrow the final sentence to a change in the used rule, its applicability or a stated limitation that could affect the relying decision.
Receiving use: the instructor can use the original quotation and these findings for diagnosis. For a schedule, repair the trigger. For a passing evaluation at the declared floor, develop the missing substantive comparison as well and reassess. Admission and publication require their own decisions.
Reopen if: EX.1's exact text, E.21's scale, the stated floor, or any named evidence locus changes.
BoundedNonUse: EX.1's evaluated use excludes background reading on which no claim or decision relies.
```

```text
E.21 finding:
  Pattern of concern: EX.1@source-pin-1
  Coordinate or status affected: PatternApplicationGuidance, EvolutionFrontAndRefreshDiscipline (both 2), ClosureAndBoundedNonUseRecoverability, ProxyForValueSubstitutionResistance, CaseCountercaseAndTransferCoverage, MaturePatternParityAndSelectedContentSufficiency, FalsifiabilityAndLoweringCondition (all 3), repairBeforeUse
  Pattern locus: final sentence
  Value or status effect: two affected coordinates fall below the floor of 3. See the separate grounds in the table.
  Correction direction: check whether a change in the used rule, its applicability or its stated limits can affect the chosen inspection interval
  Closure test: An editorial amendment or a change confined to another equipment class does not reopen this decision. Recheck a lower applicable maximum. Keep the interval if it meets the new limit and all other requirements still hold. Revise it if it exceeds that limit.

E.21 finding:
  Pattern of concern: EX.1@source-pin-1
  Coordinate or status affected: SoTABindingAndCurrentness, repairBeforeUse
  Pattern locus: entire quotation, especially the trigger in the last sentence
  Value or status effect: 0 at a floor of 3
  Correction direction: compare the trigger with a current alternative for maintaining relying decisions.
  Closure test: Which alternative did the author check, on what current grounds, and what instruction does the comparison justify keeping or changing?
```

The worked evaluation establishes what must change before someone follows EX.1 to decide whether to reopen an inspection schedule. Its deliberate defect serves the instructor’s exercise. To find out what a new evaluator has learned, examine that evaluator’s own judgement on the assigned material.

**Precise names without a first move.** A pattern has precise Tech names and current source rows but no first user-facing action. Lower `PatternApplicationGuidance` for the missing action. Check separately whether readers can still recognise the situation and establish the practical gain. Current source rows cannot establish ordinary usability.

**Short architecture pattern.** A compact triage form can serve as a local expert reference. If no comparison with a mature pattern was made, that comparison cannot support an exceptional `MaturePatternParity...` judgement. For `CaseCountercase...` inspect the form itself. It may show which change of conditions calls for a different decision, or it may leave the reader to invent that distinction. The evidence for that coordinate comes from the choices its explanation covers.

**Precision-restoration profile in a non-semio pattern.** A pattern tries to introduce a non-semio `EntityOfConcern` through a catalog of other claim kinds or objects outside its own subject. Its membership rule—outside this pattern's subject—does not explain which distinctions the reader needs. If the catalogue displaces the opening explanation, cap `EntityOfConcernPrimacyAndSemioBiasResistance` at `2` (§4.4a). If it only obstructs the later return to the action across sections, cap it at `3`.

Lead with this pattern's own subject, first useful move, practitioner action, practical delta, and positive guidance. Add one local explanation, stop, or non-use boundary only when it passes F.19:4's full independent-ground, plausible-reader, contribution, and smallest-clear-correction test. Replace other copied doctrine with the relevant pattern ID and its concrete contribution. If the doctrine is distributed across sections, repair that distribution rather than only its sentences.

**Reference apparatus before Solution content.** A Solution can send a reader to the right pattern yet leave the subject or first action obscure. Apply §4.4a to the displacement. For application guidance and practical gain, identify what the reader can still do. Judge the use of the neighbouring pattern on the relation it actually supplies.

Move discoverability to README, ToC, `E.11`, or retrieval loci; put compact pattern references and their concrete contributions in `Relations` or a late boundary row; put architecture-placement rationale in a `DRR` or architecture document; and make the Solution answer “what do I do with this pattern's EoC?” first.

**Overformalized precision.** A reader must audit slots and references to recover the first useful move. Assess this burden under `UseAffordabilityAndApparatusProportionality`. What can the intended reader recognise and do after that effort? Use those answers to judge recognition and application separately.

Try the reader’s task in a different setting. If the operative reasoning is already available, use ordinary names for the relevant participants, retain technical designations where the claim needs them, and move the editor’s restoration evidence to the evaluation result or DRR. A short recognition sentence may then give sufficient access. If the example supplied the decisive objects or relations and the Solution gives the reader no grounds for finding their counterparts, repair the reasoning itself. From the question the reader receives, show which relation would settle it, how to find and examine its possible participants, and how the findings change the answer. Follow that use into the next decision that relies on it.

**QualityEvidenceLeakage in the pattern.** The pattern says that corpus projection, README, ToC, `E.11` alignment, retrieval or cold-reader evidence, monolith parity, external-review readiness, landing evidence, `PatternQualityStatus`, all-`4` or all-`5` result framing, or another quality-result locus is what the user should do with the pattern's `EntityOfConcern`, or records developer, reviewer, or executor correspondence as if it were pattern content.

The defect is not limited to `Problem frame`, `Solution`, examples, or checklist; notes, appendices, `Relations`, `Rationale`, `SoTA-Echoing`, tables, and conformance rows are also parts of the pattern in hosts and the monolith.

Keep evidence about development of the pattern itself with the work that needs it (CC-E21-6a). Where it intrudes, lower `EntityOfConcernPrimacyAndSemioBiasResistance` and `CorpusEntryProjectionAndEcologyFit`. Check which reader actions it actually impairs before lowering application or affordability.

Repair by moving the evidence to the `E.21` result, `E.19` run record, README, ToC, `E.11`, card, retrieval, projection, or release or landing evidence locus, and keeping in the pattern only the user-facing move or boundary that follows from that evidence.


**Quality table without rationale.** A result gives values but no adjacent-value rationale. Recover or perform the judgement and supply `ShortRationale` under §4.3. Keep the evaluation in draft until the dependent value is established. Retain independently supported coordinate values. Lower the affected value only for an established weakness under its declared anchor; lowering an unsupported number does not supply the missing judgement.

**Goodharted improvement.** A rewrite improves source refs and proof sketches but becomes hard to use, or treats every non-`5` coordinate as a defect to be fixed with more apparatus. Re-evaluate affordability, repair locality, proxy-for-value, and corpus ecology before stopping. When exceptional improvement is requested, look for a substantive improvement to the pattern. Additional proof alone does not provide it. Bound a no-proposal conclusion by the comparison in §4.7.

