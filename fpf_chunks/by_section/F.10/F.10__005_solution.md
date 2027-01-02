---
chunk_kind: "child"
pattern_id: "F.10"
pattern_title: "Apply and Interpret Evidence, Standard and Clause Statuses"
section_id: "F.10:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/F.10/F.10__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.10 — Apply and Interpret Evidence, Standard and Clause Statuses"
  - "F.10:4 — Solution"
line_start: 152564
line_end: 152736
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.2.4"
  - "A.6.1"
  - "B.3"
  - "B.3.4"
  - "C.2.1"
  - "C.28"
  - "C.29"
  - "E.17"
  - "E.24.PUB"
  - "F.17"
  - "F.18"
  - "F.9"
  - "G.11"
  - "G.6"
keywords:
  - "ClauseStatus"
  - "EvidenceStatus"
  - "StandardStatus"
  - "direct result"
  - "governed target"
  - "interpretation rule"
  - "scope"
  - "status families"
  - "status value"
  - "window"
---

### F.10:4 - Solution

**What must the recipient establish or decide?** Look for the rule that would give the status its effect here, for example in the accepted terms or the procedure for the decision. Check whether it specifies the subject, the cases to include, the period and the result to use. What could change the answer or its grounds while the displayed value stayed the same? Follow the displayed entry to its source and the procedure for assigning it. Compare that procedure with the rule the recipient must use. If you start with the rule, trace its required inputs to the results for this subject.

**What would the proposed feature enable?** To establish the proposal’s status, find the rule for assigning that status and check what the relevant source or authority has actually proposed or decided (§4.1). For a claim about its usefulness, identify who would use the feature and what they are trying to achieve (E.10 §0.2b.1). Trace or sketch their work up to the point where the feature could help. Try the step on paper without it. Look for what would fail or cost more. Even if the user succeeds, trace who else would gain or lose from the change. Compare what the step needs with what other means could supply. Use the known steps and constraints to show what changes with the feature. For a claim about actual needs or effects, use available evidence first. Consult those affected where their answers could settle an outstanding question. If someone requested the feature, compare their request with that account. When designing behaviour, [express the intended use in a test programme](https://fpf.tools/SYSE.2:4). The test says how the system should respond in the situation you specify. Compare the situations and responses the test covers with those the use calls for. Could the system pass while failing the user, or fail despite meeting the stated need? Where the intended use is still conjectural, keep the conclusion conditional. Revisit the comparison when the users’ aims or the circumstances of use change (E.10:0.2b.1).

**What follows if the result falls short of what was specified?** Find the rule for the decision at hand. A selection rule can exclude an option. An agreement can use the same test to judge fulfilment. For a claim about a particular duty, establish who owes what, under which agreement or norm and for which cases (A.6.B, A.2.8). If a better design becomes available, check whether the parties agreed on an outcome, a particular way of obtaining it or both. Compare the new design with what they agreed. If adopting it would change the promise, take the proposal to those who can agree to the change.

**Choose evidence at the scope of the claim.** Use a result about the whole if it settles the question under the rule. To draw that conclusion from results about the constituents, first establish how they jointly produce the outcome. Could changing their arrangement while keeping each reported result fixed change the verdict? If so, establish the missing connection or obtain a direct result for the whole. Leave the dependent verdict open if neither is possible. Check separately for any required observation or record (§4.2). For a claim about one constituent its own result may suffice. Distinguish the result, the status assigned under the rule, the assertion and its display.

#### F.10:4.1 - Three status families

F.10 supplies three status families—`EvidenceStatus`, `StandardStatus`, and `ClauseStatus`—for common project use. A family classifies local status values; it is not a universal result kind and does not create its targets.

| Status family | Question | Typical exact target | What a status assertion tells the recipient |
| --- | --- | --- | --- |
| `EvidenceStatus` | How well supported? | A claim or a result stated in a claim | Its evidential standing for the stated scope, polarity, window and use. Recover the input results and the evidence used for the claim under A.2.4. |
| `StandardStatus` | Which edition or practice does the source endorse? | An edition, profile, method description or configuration | What the governing source proposes, endorses, discourages or supersedes for this use and period. Look to the applicable policy for the effect on selection. |
| `ClauseStatus` | Does the clause apply? Was it met? | A particular clause of a rule or agreement | Its applicability, the outcome of evaluating compliance, a waiver or a pending evaluation under the relevant rule. A clause can apply while its evaluation is pending. |

A project may define local sublevels or labels, but each label resolves under one effective ReferenceScheme to one exact local sense. Each label maps to one of the three F.10 families—`EvidenceStatus`, `StandardStatus`, or `ClauseStatus`—or to another status family defined by its own pattern. Adding a family row creates neither a system-role kind nor a global synonym.

For an earlier `RequirementStatus` entry, identify the subject, the period and the rule used at the time. Use `ClauseStatus` for a status assigned to an identified clause. If the entry reports what a device can do, keep that engineering result. Check whether anyone also used it to evaluate a clause.

A register headed *requirements* may mix requests, predictions, tests, physical limits and clauses. Ask separately what behaviour was expected, what anyone undertook to do and what happened. A measured limit can settle feasibility. To report a waiver, identify the clause and establish who could grant the exception, what put it into effect and what it covers. The physical limit still constrains the design.

#### F.10:4.2 - Status value, use occurrence, assertion, and display

A local status value is designated through an exact F.17 `SchemeSenseCell`:

```text
<EffectiveReferenceScheme, LocalExpression, LocalSenseClaim>
```

An F.18 NameCard may govern its selected public designation. An F.17 row may collect one or more cells for a named unification use; one-cell rows are valid. To assign the value to a bearer with respect to a target, recover the rule and the facts it requires. The designation and its place in a family or row alone cannot settle that judgement.

One `StatusUseRelation` candidate names:

```text
StatusUseRelation:
  StatusBearerRef:
  StatusTargetRef:
  DirectTargetAndResultGovernor:
  DirectResultRef:                 # when a domain result is consumed
  StatusValueCellRef:
  StatusFamilyRef:
  EffectiveReferenceScheme:
  StatusScope:
  StatusWindow:
  IntendedStatusUse:
  SourceClaimEpistemeRef:
  SourceRelationOrRegisterRef:
  EvaluationWorkRef:               # only when actual evaluation Work is claimed
  EvaluationRuleAndApplicationRef: # when a rule is applied
  EvaluationResultClaimRef:        # when a result is produced
  ProvenancePathRef:
  CurrentnessRef:
  NotCarried:
```

For an F.10-family status, `StatusUseRelation(B,T,V,G,W,U)` obtains only when: `B` and `T` resolve to admitted governed objects; exact cell `V` has the required F.10 family/local sense under its effective ReferenceScheme; the family-specific source and any direct result/evaluation basis support assigning `B` the status `V` with respect to `T` under the governing rule; `G` and `W` bound that application; and `U` is the named intended use without a stronger inference.

Apply the rule that assigns the value. If it states only prerequisites, find what else settles the assignment. When deciding facts are missing, withhold the verdict that depends on them. Report what is established and what remains to be checked. Use `Pending` or `Inconclusive` only when the rule for that value applies. If the rule makes submission of a record part of the promise, check delivery of that record separately from the event it was meant to document.

One F.10 occurrence is identified by the exact ordered tuple `<B,T,V,G,W,U>`. Repeated evaluations, assertions, displays, rows, records, or citations create no duplicates. A changed bearer, target, value cell, scope, window, or intended use identifies another candidate.

A changed source, evidence path, evaluation, or currentness fact can change whether the fixed candidate is warranted or obtains; it does not enter the relation identity. A status under another exact predicate keeps its own subject assertion and defining or constraining `ClaimGraph` instead of inheriting this predicate by family resemblance.

A distinct C.2.1 status-assertion episteme states affirmative or negative polarity for the exact `StatusUseRelation`. A separate display or publication form may render that assertion. The assertion does not perform evaluation, and the display does not become the assertion, source, or actual receiving use.

#### F.10:4.3 - Recover the target and result first

Use this order:

1. identify what the recipient must establish or decide and use the governing clause or question to select the target and the scope of the assertion;
2. identify the object whose status is at issue (the bearer) and what the status concerns (the target). When these differ, recover the rule and facts connecting this bearer to this target. Could a different bearer have another status for the same target? Identify the target’s own governing rule.
3. recover any measurement, formal, causal, conformance, diagnostic, comparison, acceptance, clause evaluation, gate, assurance, permission, or decision result under its own pattern;
4. identify the C.2.1 episteme that states that result;
5. resolve the local status expression to its exact F.17 cell and F.10 family;
6. recover the source, edition, scheme, scope, conditions, window, provenance, and currentness required by this status use;
7. recover the exact rule and any direct/A.6.1 application and evaluation-result claim needed by the use; identify dated evaluation Work and its enacted Method only when that history is current and independently admitted under A.13/A.15.1;
8. test the status-use relation under §4.2 and state the C.2.1 status assertion where warranted; then separately recover publication/display and any actual later premise, decision-use, status-use, gate-use, or operation-argument relation.

Status never defines or constitutes the target. A changed status may change a receiving disposition without changing target identity or the earlier domain result. Conversely, a changed target or direct result requires the status application to be re-evaluated; copying the old value is not continuation proof.

#### F.10:4.4 - A.2.4 status-use positions

When an A.2.4 first-use classification is current, retain its positions by value:

| Position | F.10 use |
| --- | --- |
| `StatusBearerSlot` | The object whose status is asserted or read. Identify it separately from the display (§4.2). This is not a system-role-holder position and does not by itself make the bearer an assignment holder. The same bearer may separately be admitted as a `U.System` and be the holder in an occurrence of a declared assignment species. |
| `StatusTargetSlot` | Exact governed target; required when different from the bearer. |
| `StatusScopeSlot` | Claim, clause, admission, or use scope; not a generic context object. |
| `StatusValueSlot` | Exact local status-value cell or value governed here or by another direct status pattern. |
| `StatusWindowSlot` | Validity, edition, freshness, or source window. |
| `StatusUseSlot` | Named intended use; any actual later use keeps the identity and basis defined by its subject pattern. Dated Work is separately admitted only when that occurrence is claimed. |
| `StatusProvenanceConstraintSlot` | Exact source order, authority source, publication, proof, verification, register, or provenance condition. |

These are relation positions, not system-role-kind qualifier slots, a record schema that applies status, or a new generic status ontic.

#### F.10:4.5 - Family value sets

**EvidenceStatus** local values:

1. `Observed` — seen or recorded once under declared observation conditions.
2. `Measured` — supported by a declared measurement method, model, calibration basis, value, and uncertainty.
3. `Corroborated` — supported by more than one independent line of evidence under the rule for the particular claim. Trace each conclusion back to the observations it uses. Establish independence at the point where the claim needs it (§5.2).
4. `Replicated` — repeated by independent work or under varied declared conditions, as the replication claim specifies. To claim independent observations, establish the distinct observation occurrences and the required independence.
5. `Refuted` — counter-evidence defeats positive evidential standing inside the same scope and window.
6. `Inconclusive` — available input results and evidence-use relations are insufficient to settle the claim under the applicable rule. Conflicting findings can still be conclusive when the rule resolves the conflict.

These values classify evidential standing; they do not replace the observation, measurement, proof, causal, or other direct result, and `Inconclusive` is not target falsity.

**StandardStatus** local values:

1. `Candidate` — proposed and not yet normative for the named scheme/use.
2. `Draft` — worked text or profile, not yet the governing edition.
3. `Approved` — sanctioned by the exact governing source for the named scheme, edition, scope, window, and use.
4. `Deprecated` — discouraged, being phased out or conditionally allowed under a rule that treats the restriction as deprecation.
5. `Superseded` — replaced by another named edition, profile, or governing source.

To report that someone approved the edition, identify the act and its authority under the applicable rule. Another rule may permit use of every edition that holds `Approved` in its scope. The established status and that rule can settle permission while actual enactment and runtime satisfaction have their own grounds.

**ClauseStatus** local values:

1. `Applicable` — this clause covers the case under its stated conditions and during the period in question.
2. `Inapplicable` — the case falls outside that scope.
3. `Satisfied` — the evaluation establishes that the applicable clause was met for the stated target, conditions and period, and the status rule assigns this value.
4. `Violated` — the evaluation establishes that the applicable clause was not met for that target and period, and the status rule treats this result as a violation.
5. `Waived` — an authorized exception changes the effect of the clause within its stated scope and period.
6. `Pending` — the status application awaits a needed source, input result, evaluation, decision, or currentness repair.

Use the local rule to determine which statuses can coexist and what follows from each. A waiver can allow delivery despite a shortfall. Report the measured result and the scope of the exception so the recipient can decide what remains due.

#### F.10:4.6 - Bridge and interpretation discipline

Status meanings do not travel by label. When a comparison needs semantic correspondence between different `<ReferenceScheme, LocalSenseClaim>` projections, resolve the exact F.17 cells and test the F.9 predicate. Cite an obtaining Bridge as the semantic premise alongside the separate bounded-use claim and current A.10 or B.3 reliance needed by that use.

A Bridge Card or description is separate and optional. F.9 offers `CL` as shorthand for evidence strength and sets no use threshold. Check any minimum imposed by the receiving policy (G.7 §4.2.1). The Bridge makes no status-use occurrence obtain and produces no target result.

When one status-use occurrence is used to explain or evaluate a status question of another family, scheme, or modality, recover an exact `StatusInterpretationRelation`:

```text
StatusInterpretationRelation:
  SourceStatusUseOccurrenceRef:
  TargetStatusQuestionRef:
  Direction:
  InterpretationRuleRef:
  EffectiveReferenceScheme:
  ClaimScopeAndWindow:
  BridgeRef:                    # only when the use needs an obtaining F.9 semantic relation between different local-sense projections
  IntendedUse:
```

Apply the named rule of interpretation, including any other prerequisites. The relation requires that the named interpretation rule admits that source occurrence for the exact target question, direction, scope, window, and use. Its occurrence identity is the exact ordered `<SourceStatusUseOccurrenceRef, TargetStatusQuestionRef, Direction, InterpretationRuleRef, ClaimScopeAndWindow, IntendedUse>` tuple; a Bridge ref is a separate qualifying premise when the use needs an obtaining F.9 semantic relation between different local-sense projections.

A family edge, shared word, Bridge, table row, or source order is not this relation. The rule application and its result claim remain separate. Identify dated evaluation Work only when its history is current and independently admitted under A.13/A.15.1. A positive interpretation relation alone does not produce `ClauseStatus=Satisfied`, `StandardStatus=Approved`, a gate result, permission, assurance, or actual later reliance.

#### F.10:4.7 - Design-run discipline

Keep three questions separate:

* What do exact observation, measurement, proof, causal, or other input results warrant as evidence standing for this target claim and window?
* What does an exact governing source sanction for this method description, profile, standard edition, or configuration and use?
* What does the direct clause evaluation result say about this exact clause, target, scope, conditions, and runtime/design window?

A standard-approved method description may be admissible for selection under that profile. It does not show that the method was enacted or that a runtime clause was satisfied.

Check which input the evaluation rule calls for. Use runtime measurements directly when they meet the rule. If the evaluator relies on a status, check its interpretation under §4.6.

**What can I infer back from a decision?** Find which results, omissions and exceptions could have led to it under the rule in force. For a claim about what happened, include possible departures from the rule. To suggest one, trace a required input back from the decision. Could the same decision have been made without it or with a result from another case? Look for a record or observation linking that input to this case. Keep only combinations consistent with each other and the evidence. If none fit, investigate the conflict. Otherwise report what follows in every remaining case. Where a required answer or its grounds still depend on the difference, identify the evidence that would distinguish the cases and secure it while available and permitted. For approval, passage through a gate or release, apply the rule governing that decision. To investigate the earlier occasion, check which facts a repeat could establish about it (§5.4). Carry out a separately required new test on its own terms (§8).

