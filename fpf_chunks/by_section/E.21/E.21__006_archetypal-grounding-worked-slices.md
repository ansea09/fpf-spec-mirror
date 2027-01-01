---
chunk_kind: "child"
pattern_id: "E.21"
pattern_title: "FPF Pattern-Quality Evaluation CharacteristicSpace"
section_id: "E.21:5"
section_title: "Archetypal Grounding - worked slices"
source_path: "FPF-Spec.md"
output_path: "by_section/E.21/E.21__006_archetypal-grounding-worked-slices.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.21 — FPF Pattern-Quality Evaluation CharacteristicSpace"
  - "E.21:5 — Archetypal Grounding - worked slices"
line_start: 142495
line_end: 142622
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

**Exact example edition `EX.1@source-pin-1`.** The quotation gives the entire edition evaluated here. Campaign notes and unstated appendices are outside it. To assess independent diagnosis, give the evaluator the quotation, the task, conditions and permitted sources before showing the commentary below. Obtain the judgement before disclosing where a defect lies (§5.0, closing comparison).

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
- `WorkingReaderScope`: the evaluator has E.21, the quoted text and the comparison passages below. The practitioner has the inspection decision and both editions, including their terms of application. The decision rests on the applicable interval limit. No separate duty requires reconsideration at every issue.
- `IntendedUse`: decide whether a person relying on rule 7 could follow EX.1 through a change of edition. The instructor gives the quotation with its defect intact so a new evaluator can learn how to locate and justify a repair.
- `QualificationWindow`: until the quoted edition, E.21 scale, or named comparison evidence changes.
- `EvaluationEvidenceBasis`: all seven sentences of EX.1, including its filled case and its background-reading boundary. The user could identify a rule yet reopen a decision for an irrelevant change. A.10:4.4 traces the chosen rule and edition to the relying decision. G.11:4.3.2 follows a changed premise to uses that can be affected. These are the two operations to compare. Apply the charter’s call to expose the reasoning (E.1 §4) and the principle of State Explicitness (P‑9 in E.2 §4) to the decision the reader must make. There is no external SoTA comparison, observation of use or separate entry to inspect.
- Ordinary path only: the evaluator reads and judges the text; this diagnostic use needs no additional reliance-bearing identity or receiving decision.

```text
PrecisionRestorationProfile:
  overallEffect: clean
  checkedLoci: all seven quoted sentences, the filled case, the grounded background-reading boundary, the pin's traceability use, and the last-sentence reopen rule
  affectedCoordinates: none — the overbroad refresh rule is evaluated in the coordinate table and finding, not through a precision-restoration layer
```

| Coordinate | Value | ShortRationale |
|---|---:|---|
| `WorkingSituationAndUseBoundaryRecognizability` | `3` | The edition gives the occasion for reuse, first move, stop and background-reading boundary. These support more than `2`. It states the gain in traceability before the example. Only the last sentence introduces the decision about reopening. Readers have to infer how the pin helps them make that decision, which falls short of `4`. |
| `EntityOfConcernAndClaimScopeStability` | `4` | Every sentence stays on a source rule reused by one decision, so `3` understates stability; `5` would overstate one simple case that does not exercise a changed or competing source. |
| `PatternApplicationGuidance` | `2` | The reader can pin the edition and recover rule 7, so `1` would miss a usable operation. When an editorial update leaves rule 7 untouched, the final instruction still reopens the schedule. Following it cannot yield the required choice in that case, which rules out `3`. |
| `ClosureAndBoundedNonUseRecoverability` | `2` | EX.1 gives an actual stop for a missing edition and excludes mere background reading, which exceeds `1`. Its return rule cannot identify when to leave a valid decision in force, so `3` would overstate it. |
| `SemanticKindAndNameRecoverability` | `4` | The terms consistently distinguish source, edition, rule, decision and pin, so `3` understates their clarity. The evidence covers one unambiguous use and gives no grounds for exceptional clarity at `5`. |
| `NeighborAuthorityAndBoundedUseFit` | `2` | Naming the rule, edition and reliance makes the decision traceable (E.1 §4, A.10 §4.4), more than `1`. Under P‑9, which change affects reliance? The instruction sends both a correction to unrelated prose and a change to the applicable limit straight to reconsideration. The reader cannot tell when the schedule needs it (G.11 §4.3.2). No separate duty justifies reopening every time here. That gap defeats the declared use, ruling out `3`. |
| `EntityOfConcernPrimacyAndSemioBiasResistance` | `4` | The pattern opens with the working rule-reuse problem and action, not source apparatus, so `3` is too low; `5` would overstate primacy shown in one simple case without a competing source or publication claim. |
| `PracticalUseDeltaAndHarmPrevention` | `2` | The pin lets a later reader recover the rule and its effect on the interval. That gain exceeds `1`. The instruction still requires needless work on an editorial change, so the promised ability to decide whether to reopen falls short of `3`. |
| `UseAffordabilityAndApparatusProportionality` | `3` | The four facts come from the decision and the available rule. A user can record them directly, which exceeds `2`. Reopening even for an irrelevant edit imposes avoidable work, so `4` is too high. |
| `RepairLocalityAndChangeImpactPredictability` | `4` | The last sentence gives a clear repair location and a single relying decision, enough to predict the effect. The evidence here covers the original instruction. To support `5`, show why changing only that sentence suffices. Trace the response to an editorial update and to a tighter limit that invalidates the chosen interval, keeping access to the rule. |
| `ProxyForValueSubstitutionResistance` | `2` | EX.1 identifies the rule that matters, a basis beyond `1` for looking behind the edition signal. Its final instruction then relies on that signal alone. It fails to protect the choice, which excludes `3`. |
| `ClaimJustificationTraceabilityCurrentnessAndReplayability` | `2` | The pin lets the reader trace the chosen interval to the applicable limit in rule 7, beyond `1`. What warrants reopening the decision on every new edition? The limit and its conditions can remain unchanged, and no separate duty applies here. EX.1 supplies no grounds for that step in the declared use, ruling out `3`. |
| `CaseCountercaseAndTransferCoverage` | `2` | The instruction explains when a citation is background, more than `1`. It gives the same answer for a change in the applicable maximum and an editorial change. The missing distinction precludes `3`. |
| `MaturePatternParityAndSelectedContentSufficiency` | `2` | The pin in sentences 2–3 links a rule to its use as in A.10:4.4, so `1` is too low. Sentence 7 lacks the step in G.11:4.3.2 that would identify which uses a change could affect. Nothing else in EX.1 resolves it, ruling out `3`. |
| `SoTABindingAndCurrentness` | `0` | EX.1 makes no claim about the best known answer. Even `1` would imply such a claim is at least suggested. The pin locates an inspection rule. To reassess, obtain a comparison of ways to keep decisions current and show what that comparison warrants in the instruction. |
| `FormalClaimAdmissibilityAndLensFit` | `4` | The pin identifies a source and makes no measurement, scalar, causal or formal-model claim. Its precise scope warrants more than `3`. There is no comparison of formal claims in this use from which to infer an exceptional contribution at `5`. |
| `FalsifiabilityAndLoweringCondition` | `3` | With both editions and the relying decision, the evaluator can test the last sentence against a change that leaves rule 7 and all its conditions intact. Nothing in this use requires reopening then. The evaluator can thus identify a reason to lower the judgement, beyond `2`. EX.1 leaves that test implicit, short of `4`. |
| `CorpusEntryProjectionAndEcologyFit` | `4` | The whole quoted edition is the entry for this diagnostic rehearsal, and the evaluation keeps its source and neighboring-pattern grounds outside the checked text. These inspected conditions support a clear bounded fit, so `3` understates it. Only this supplied expression is examined; no reinforcing in-scope projection or changed-edition case supports `5`. A later corpus-facing use needs its own evidence. |
| `EvolutionFrontAndRefreshDiscipline` | `2` | The edition states a refresh trigger, so `1` understates it; any new edition triggers refresh without testing whether the used rule changed, so `3` would overstate usable evolution discipline. |

Nine values fall below the rehearsal floor because EX.1 offers no way to distinguish changes that matter to the decision. They describe consequences of one defect. The missing SoTA account raises a separate question. Repairing the trigger alone leaves that coordinate at zero. The quotation, profile, table, status and limits below form the non-arithmetic `PatternQualityQBundle`.

```text
E.21 result:
  Pattern of concern: EX.1@source-pin-1, exactly as quoted
  Declared scope, use, reader, and window: follow a pinned rule into the decision about reopening one inspection schedule. A new evaluator judges that use from the quoted edition at the rehearsal floor of 3. Reassess if the edition, scale or evidence changes.
  Evidence basis checked: the quotation, the boundary and missing distinction identified above, the comparison with A.10:4.4 and G.11:4.3.2, the effects of the instruction under E.1 §4 and E.2 §4 (P‑9), and the stated limits of the evidence
  Status: repairBeforeUse

First repair for operational use: narrow the final sentence to a change in the used rule, its applicability or a stated limitation that could affect the relying decision.
Receiving use: the instructor can use the original quotation and these findings for diagnosis. For a schedule, repair the trigger. For a passing evaluation at the declared floor, develop the missing substantive comparison as well and reassess. Admission and publication require their own decisions.
Reopen if: EX.1's exact text, E.21's scale, the stated floor, or any named evidence locus changes.
BoundedNonUse: EX.1's evaluated use excludes background reading on which no claim or decision relies.
```

```text
E.21 finding:
  Pattern of concern: EX.1@source-pin-1
  Coordinate or status affected: PatternApplicationGuidance, ClosureAndBoundedNonUseRecoverability, NeighborAuthorityAndBoundedUseFit, PracticalUseDeltaAndHarmPrevention, ProxyForValueSubstitutionResistance, ClaimJustificationTraceabilityCurrentnessAndReplayability, CaseCountercaseAndTransferCoverage, MaturePatternParityAndSelectedContentSufficiency and EvolutionFrontAndRefreshDiscipline (all 2), UseAffordabilityAndApparatusProportionality and FalsifiabilityAndLoweringCondition (both 3), repairBeforeUse
  Pattern locus: final sentence
  Value or status effect: nine affected coordinates fall below the floor of 3. See the separate grounds in the table.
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

The worked evaluation establishes what must change before someone follows EX.1 to decide whether to reopen an inspection schedule. Its deliberate defect serves the instructor’s exercise. To examine the new evaluator’s judgement, obtain it before revealing the defect or the worked evaluation. To assess learning, compare earlier work with the evaluator’s own judgement on a comparable task, accounting for prior exposure and help.

**Precise names without a first move.** A pattern has precise Tech names and current source rows but no first user-facing action. Lower `PatternApplicationGuidance` for the missing action. Check separately whether readers can still recognise the situation and establish the practical gain. Current source rows cannot establish ordinary usability.

**Short architecture pattern.** A compact triage form can serve as a local expert reference. Without a checked comparison the maturity value remains open (§4.3). For `CaseCountercase...` inspect the form itself. Does it show which change of conditions calls for a different decision and why? The explanation may settle that question even while the comparison remains open.

**Precision-restoration profile in a non-semio pattern.** A pattern tries to introduce a non-semio `EntityOfConcern` through a catalog of other claim kinds or objects outside its own subject. Its membership rule—outside this pattern's subject—does not explain which distinctions the reader needs. If the catalogue displaces the opening explanation, cap `EntityOfConcernPrimacyAndSemioBiasResistance` at `2` (§4.4a). If it only obstructs the later return to the action across sections, cap it at `3`.

Lead with this pattern's own subject, first useful move, practitioner action, practical delta, and positive guidance. Explain how to make and justify the first choice and when to stop. For an explicit caution or non-use boundary apply F.19:4’s test of independent grounds, reader plausibility, contribution and smallest clear correction. Replace other copied doctrine with the relevant pattern ID and its concrete contribution. If the doctrine is distributed across sections, repair that distribution rather than only its sentences.

**Reference apparatus before Solution content.** A Solution can send a reader to the right pattern yet leave the subject or first action obscure. Apply §4.4a to the displacement. For application guidance and practical gain, identify what the reader can still do. Judge the use of the neighbouring pattern on the relation it actually supplies.

Move discoverability to README, ToC, `E.11`, or retrieval loci; put compact pattern references and their concrete contributions in `Relations` or a late boundary row; put architecture-placement rationale in a `DRR` or architecture document; and make the Solution answer “what do I do with this pattern's EoC?” first.

**Overformalized precision.** A reader must audit slots and references to recover the first useful move. Assess this burden under `UseAffordabilityAndApparatusProportionality`. What can the intended reader recognise and do after that effort? Use those answers to judge recognition and application separately.

Try the reader’s task in a different setting. If the operative reasoning is already available, use ordinary names for the relevant participants, retain technical designations where the claim needs them, and move the editor’s restoration evidence to the evaluation result or DRR. A short recognition sentence may then give sufficient access. If the example supplied the decisive objects or relations and the Solution gives the reader no grounds for finding their counterparts, repair the reasoning itself. From the question the reader receives, show which relation would settle it, how to find and examine its possible participants, and how the findings change the answer. Follow that use into the next decision that relies on it.

**QualityEvidenceLeakage in the pattern.** The pattern says that corpus projection, README, ToC, `E.11` alignment, retrieval or cold-reader evidence, monolith parity, external-review readiness, landing evidence, `PatternQualityStatus`, all-`4` or all-`5` result framing, or another quality-result locus is what the user should do with the pattern's `EntityOfConcern`, or records developer, reviewer, or executor correspondence as if it were pattern content.

The defect is not limited to `Problem frame`, `Solution`, examples, or checklist; notes, appendices, `Relations`, `Rationale`, `SoTA-Echoing`, tables, and conformance rows are also parts of the pattern in hosts and the monolith.

Keep evidence about development of the pattern itself with the work that needs it (CC-E21-6a). Where it intrudes, lower `EntityOfConcernPrimacyAndSemioBiasResistance` and `CorpusEntryProjectionAndEcologyFit`. Check which reader actions it actually impairs before lowering application or affordability.

Repair by moving the evidence to the `E.21` result, `E.19` run record, README, ToC, `E.11`, card, retrieval, projection, or release or landing evidence locus, and keeping in the pattern only the user-facing move or boundary that follows from that evidence.


**Quality table without rationale.** A result gives values but no adjacent-value rationale. Recover or perform the judgement and supply `ShortRationale` under §4.3. Keep the evaluation in draft until the dependent value is established. Retain independently supported coordinate values. Lower the affected value only for an established weakness under its declared anchor; lowering an unsupported number does not supply the missing judgement.

**Goodharted improvement.** A rewrite improves source refs and proof sketches but becomes hard to use, or treats every non-`5` coordinate as a defect to be fixed with more apparatus. Re-evaluate affordability, repair locality, proxy-for-value, and corpus ecology before stopping. When exceptional improvement is requested, look for a substantive improvement to the pattern. Credit a proof that lets the intended reader justify a claim or establish a limit they could not establish before. More evidence of editorial diligence alone leaves that task unchanged. Bound a no-proposal conclusion by the comparison in §4.7.

