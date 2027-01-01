---
chunk_kind: "child"
pattern_id: "C.32.ACE"
pattern_title: "Architecture Characteristic Eval Programs"
section_id: "C.32.ACE:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ACE/C.32.ACE__002_problem-frame.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.32.ACE — Architecture Characteristic Eval Programs"
  - "C.32.ACE:1 — Problem frame"
line_start: 90457
line_end: 90538
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.19"
  - "A.19.CPM"
  - "A.2.6"
  - "A.3.1"
  - "A.3.2"
  - "A.6.1"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.25"
  - "C.32"
  - "C.32.ACS"
  - "C.32.HCS"
  - "C.32.MLAO"
  - "C.32.PAD"
  - "E.13"
  - "E.22"
  - "E.23"
  - "G.5"
keywords:
  - "architectural fitness functions"
  - "architecture-characteristic eval program"
  - "comparison input"
  - "current-architecture evaluation"
  - "eval result"
  - "measurement boundary"
  - "missing-data policy"
  - "monitoring"
  - "parity frame"
  - "proxy risk"
---

### C.32.ACE:1 - Problem frame

Use this pattern to work out what to observe or derive to assess an architectural characteristic, support a comparison or detect deterioration. Start with the difference the evaluation must reveal. A system still gives the right answers. Why has its response time changed? Does the design still have room for the next change?

**First move.** Take a use the design must support and the question the assessment should answer. Trace what it takes to provide that use. Compare what could fail, vary in cost or take longer, including differences between two working designs or between past and present performance. Check the project criterion and any result that might settle the question. To detect deterioration, turn the criterion into a [fitness function](https://fpf.tools/C.32.ACE:4) and see whether it would expose this loss.

Typical entry phrases:

```text
"How can we tell if a change has introduced a forbidden dependency when the number of violations stayed the same?"
"The monitor is useful, but is this a reading, a test failure, or a decision input?"
"Two methods, roles, system variants, or AI workflows need fair comparison against the same architecture characteristics."
```

**First useful result.** Explain which observation or argument will settle the question, what could escape the check and who could act on the result. A bound can settle a limit for one design. For a comparison, find which differences still matter given what is known. Work back to an observation or argument that could distinguish them (§4, step 6). Check the conditions the comparison needs ([§5](https://fpf.tools/C.32.ACE:5)).

Start with the criterion from the project criteria set (C.32.ACS) or the relevant part of a quality claim (C.25). A reading under that criterion can support a comparison, a decision or the next design attempt. Establish what follows under the rule for that use.

Define the operation, what will trigger it, which configurations and conditions it covers and how to interpret its output. For a comparison, establish parity where the inference depends on it. Include the purpose, scope, selectors, scheme of reference and the result the recipient needs.

An ordinary account can suffice. Use `ArchitectureCharacteristicEvalProgram@Project` below when preserving the connections in one record helps. It is a local form. The reusable evaluation Method (A.3.1), its MethodDescription (A.3.2), a WorkPlan (A.15.2), actual Work (A.15.1) and a result each need their own grounds.

A laboratory may be the evaluating System. To credit a particular operator, establish the contribution of that operator. A performed measurement keeps its C.16 time stance. The Work has its own extent.

```text
ArchitectureCharacteristicEvalProgram@Project:
  projectWorkOccurrenceRef?: U.EntityRef constrained to U.Work
  architectureEvalProgramProjectUseRelationRef?: U.RelationRef governed by the exact eval-program-use or work-use pattern
  claimScopeRef: U.EntityRef referencing one U.ClaimScope
  selectedContextSliceRefs:
  effectiveReferenceScheme:
  referencePlane?: when interpretation depends on it
  evaluationWindow?: when the evaluation or receiving use depends on time
  inputProjectionRefs?: when selected projections are used
  evaluatedCriteriaSetRef?: when evaluating a row from this set
  evaluatedCriteriaRowRefs?: the evaluated rows from that set
  evaluatedQBundleSlotRefs?: the evaluated slots from C.25
  evaluatedCandidateRefs?:
  evaluatedBearerOrSelectedStructureRefs:
  evalPurpose: characterizeCurrentArchitecture | compareCandidates | monitorEvolution | prepareSelection | triggerNextSynthesis
  evalQuestion:
  parityFrameRef?: when the receiving inference depends on comparable conditions
  evalScope: singleCriterion | coupledCriteria | qBundleSlice | variantPortfolio | holisticUseSlice
  evalOperation: measurement | simulation | benchmark | scenarioWalkthrough | test | monitor | expertReview | evidenceAudit | analyticalDerivation
  triggerMode: onePass | batchComparison | continual | onChange | manualOnDemand
  resultForm: reading | band | rank | dominanceRelation | tradeoffFront | qualitativeState | evidenceFinding
  runContext: designTime | laboratory | pipeline | production | workReview | decisionPrep
  measurementOrObservationMethodRefs?: when the evaluation relies on measurement or observation
  methodDescriptionRefs?:
  evaluationWorkRefs?: FinSet(U.EntityRef constrained to U.Work)
  evaluationWorkAttributionRefs?: FinSet(U.RelationRef constrained to obtaining performedUnderAssignment relations)
  evaluationOperationApplicationRefs?: subject-pattern relation or A.6.1 application references
  evaluationResultRefs?: typed result references accepted under the definition and test for each result
  uncertaintyAndMissingDataPolicy:
  proxyRisk: material risk, unresolved risk, or reason no material proxy risk was identified
  protectedCounterCharacteristicRefs?: when a loss needs protection
  comparisonPolicyRef?:
  receivingUseRef:
  refreshOrRetireCondition:
```

Here `@Project` is a compatibility and retrieval cue only. It supplies no project entity, composite-work identity, context, authority, viewpoint, or parthood. A program local to one project names both the composite `U.Work` in `projectWorkOccurrenceRef` and the obtaining program-use relation in `architectureEvalProgramProjectUseRelationRef`; either field alone is insufficient. `evalOperation` states the intended operation family in the program record, not a run or application. Each `evaluationWorkRef` names one independently identified `U.Work` occurrence whose performers have A.13 cores and which A.15.1 admits independently. `evaluationWorkAttributionRefs` are optional and appear only when the record or receiving use represents precise assignment-bound attribution; any present ref resolves through F.6 to the same obtaining A.13 assignment, and its absence or failure alone leaves independently admitted Work intact. If that same finding questions a premise consumed by Work admission, recheck the premise and dependent conclusions. Any A.6.1 application binding and each typed result remain under the applicable patterns. A program, Method, MethodDescription, Work occurrence, operation application, assignment, attribution, and result never substitute for one another.

An available measurement can displace the criterion it was meant to assess. The team may lose a useful alternative or keep improving an indicator while performance in use declines.

A comparison can tell you where a candidate loses and what to try next. For a suspected error, compare what was promised or predicted with what happened under the stated conditions. If they differ, use §4, step 9 to investigate why. A worse score alone can leave both the design and the prediction sound. Establish any resulting unplanned rework separately.

The result identifies the candidates, bearers or structures, the conditions of evaluation, the intended result form and its receiving use. A comparative inference retains its parity conditions. An actual result is established separately under the rule for its result kind.

If neither an applicable C.32.ACS criterion nor a declared C.25 slot supplies what is to be evaluated, establish that criterion first. For measurement validity, composite-quality modeling, explicit comparison, selection, publication, evidence, assurance or an architecture decision, use the pattern governing that result.

Common exits by claim kind:

- `C.32.HCS` and `C.32.ACS` when the evaluation still needs a criterion. A declared `C.25` Q-Bundle slot can already supply it.
- `C.16` for measurement validity, readings, units, uncertainty, or comparability claims.
- `C.25` for Q-Bundles and composite quality families.
- `E.13` when an eval result or dashboard starts replacing the declared architecture concern.
- `C.32` for candidate synthesis, `C.32.MLAO` for residual input, and `E.23` for repeated improvement feedback.
- `A.19.CPM` for explicit comparison, `A.19.SelectorMechanism` for set-returning selection, `C.11` for local choice, and `G.5` for selected-set result declaration. For publication, use E.24.PUB for the occurrence and audience availability, and E.17 when a source-backed face and source return are needed.
- The subject rule for an evidence claim's required support; `A.10` when its source-to-use account needs recovery or replay, and `B.3` for a named assurance claim.
- `C.32.PAD` for project decision.

