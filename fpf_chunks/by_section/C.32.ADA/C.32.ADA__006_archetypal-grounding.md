---
chunk_kind: "child"
pattern_id: "C.32.ADA"
pattern_title: "Architecture Decision Adequacy Scales"
section_id: "C.32.ADA:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ADA/C.32.ADA__006_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.32.ADA — Architecture Decision Adequacy Scales"
  - "C.32.ADA:5 — Archetypal Grounding"
line_start: 93649
line_end: 93714
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.19"
  - "A.2.1"
  - "A.2.6"
  - "A.21"
  - "B.3"
  - "C.16"
  - "C.2.1"
  - "C.25"
  - "C.29"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.ADR"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.MLAO"
  - "C.32.P2S"
  - "C.32.PAD"
  - "E.13"
  - "E.17"
  - "E.21"
  - "E.22"
  - "E.24.PUB"
keywords:
  - "ArchitectureDecisionAdequacyEvaluation@Project"
  - "E.21 labels"
  - "architecture decision adequacy"
  - "complete coordinate set"
  - "declared use"
  - "method docking"
  - "no average"
  - "publication projection"
  - "repair target"
---

### C.32.ADA:5 - Archetypal Grounding

**Example of a complete evaluation with attribution.**

This slice additionally records a dated evaluation and precise assignment-bound attribution. `ArchitectureReviewService-4` has the A.13 performer basis for decision-adequacy evaluation. A.15.1 independently admits `DecisionAdequacyEvaluationWork-12`, performed from 10:00 to 10:20 on 2026-08-12, enacting `DecisionAdequacyEvaluationMethod-2` within `ArchitectureReviewService-4 : U.System`. The obtaining `ArchitectureReviewerAssignment-6` is of the declared species `ArchitectureReviewerAssignment`, has that recovered performer as holder and covers the Work. The separate F.6 relation uses that same obtaining A.13 assignment. These are the grounds for the Work and attribution fields below; the coordinate result is a separate episteme.

```text
ArchitectureDecisionAdequacyEvaluation@OrderFlow:
  declaredUse: readyForDeveloperWork
  claimScopeRef: OrderFlow developer-work readiness for the named decision and release slice
  selectedContextSliceRefs: OrderFlow service, named product-family release, and current developer-work window slices
  effectiveReferenceScheme: OrderFlow architecture decision scheme edition 4
  referencePlane: selected architecture and developer-work commitment
  evaluationWindow: review session 2026-08-12, 10:00–10:20
  decisionQuestionInputProjectionRef: PAD decision relation plus its declared-use and source-return fields
  evaluatorSystemRef: ArchitectureReviewService-4
  evaluatorAssignmentSpeciesRef: ArchitectureReviewerAssignment
  evaluatorAssignmentOccurrenceRef: ArchitectureReviewerAssignment-6
  evaluationWorkRef: DecisionAdequacyEvaluationWork-12
  evaluationPerformedUnderAssignmentRef: performedUnderAssignment(DecisionAdequacyEvaluationWork-12, ArchitectureReviewerAssignment-6)
  adequacyResultEpistemeRef: DecisionAdequacyResult-12
  architectureDecisionRelationRef: PAD:order-flow-event-integration
  architectureDecisionRecordProjectionRef: ADR:order-flow-event-integration
  noAveragePolicy: true
  stopCondition: every triggered coordinate >= 4 wellExpressedForDeclaredUse and joint usability under §4.3
  strongestBlockingCoordinates:
    - MethodAndWorkDockingAdequacy
    - ArchitectureCharacteristicTradeoffAdequacy
    - ArchitectDeveloperSplitAdequacy
    - EvidenceEvalAndGateExitAdequacy
  result: repairBeforeUse
```

**Example of assessing instructions for implementation.** Consider a variant of the OrderFlow decision from [C.32.PAD §5](https://fpf.tools/C.32.PAD:5). This variant omits both the joint review rule and the condition for referring a field change back to the architecture decision. The team evaluating `PAD:order-flow-event-integration` has the governing decision and the record for this release. The decision fixes the use of events between specified modules and leaves storage within each module to its developers. The work instructions say nothing about how the teams will handle changes while different versions are running together. The evaluators can recover the grounds for the choice of events by following the comparison reference. For the ratings of `4` below, revision links preserve the answer through likely changes but developers must repeat the indicated matches by hand after revisions.

| Coordinate | Value | Label | Short rationale and repair |
|---|---:|---|---|
| `BoundedDecisionQuestionRecoverability` | `4` | `wellExpressedForDeclaredUse` | The decision identifies the question and affected modules. Its status history identifies the effective window even after a postponement. The reader still has to match the release to that history. |
| `CandidateBasisAndSelectionTraceability` | `4` | `wellExpressedForDeclaredUse` | The choice was confined to the listed options. The comparison identifies the selection and which alternatives to revisit if the latency limit changes. To recover why this option was chosen for this release, the reader follows the palette reference and matches the selected comparison row. |
| `AffectedStructureAndDescriptionAdequacy` | `4` | `wellExpressedForDeclaredUse` | A versioned correspondence identifies which module and information views must change together for an interface revision. The reader must match their scope references to find where they concern the same interface in this release. |
| `ArchitectureCharacteristicTradeoffAdequacy` | `3` | `sufficientlyExpressedForDeclaredUse` | At the present load the measured delay meets the agreed latency limit. The decision accepts that cost for independent replacement. It omits how to reassess delay at the proposed higher load. Supply that evaluation path (C.32.ACE). |
| `MethodAndWorkDockingAdequacy` | `2` | `partiallyExpressedForDeclaredUse` | The specified messages let developers start designing the receiving interface. To plan deployment they still need to know which versions can run together, who can coordinate the change and what capabilities and preparations it needs. That prevents `3`. Recover those limits from PAD, including any prescribed method. The record also attributes past implementation Work to `ServiceTeamAssignment`. Recover the Work and its A.13/A.15.1 grounds. For that further claim establish the species, obtaining assignment and F.6 attribution. A future instruction can name the assignment still to be secured. |
| `ArchitectDeveloperSplitAdequacy` | `3` | `sufficientlyExpressedForDeclaredUse` | The service teams can decide on local storage while keeping the agreed event boundary. This supports an actual design choice beyond `2`. For a later proposal to change the schema they still need to know when to return to the architect, which prevents `4`. Repair that boundary in PAD. If responsibility is claimed, cite its direct predicate, participants, applicability, and identity or return the missing governor; use B.2.P or B.2 only when the corresponding level or whole question is current. |
| `PublicationProjectionAdequacy` | `5` | `exceptionallyExpressedForDeclaredUse` | The ADR opens the effective decision directly even after a revision. It shows status, unresolved deployment conditions and exactly where to look for each answer or amendment. A link that made them choose among several editions would call for a lower rating. The separate judgement about whether the decision gives enough guidance for deployment remains at `2`. |
| `EvidenceEvalAndGateExitAdequacy` | `3` | `sufficientlyExpressedForDeclaredUse` | Developers can run the current interface checks and submit their results to the named reviewer. No rule identifies which checks to repeat if either module changes. Recover that rule through C.32.ACE or the applicable gate (A.21). |
| `EvolutionAndReopenConditionAdequacy` | `4` | `wellExpressedForDeclaredUse` | The record identifies latency and schema-version pressure as reasons to reopen. The guardrail lists triggers and the review procedure by revision. The reader must match the order-flow release and discard the superseded threshold to recover the applicable trigger. |
| `TransformerTransformedCorrespondenceAdequacy` | `notTriggered` | — | The OrderFlow decision in this slice does not rely on the locally mentioned toolchain/product-structure correspondence. Keep that observation as a cue; reopen this coordinate and use `C.32.CONWAY` if the correspondence becomes decision-relevant. |
| `NonOverreadAndSubjectAssertionAdequacy` | `4` | `wellExpressedForDeclaredUse` | Scope and revision links let implementers distinguish an evaluation result from a release approval even after re-evaluation. The implementer must match a decision entry to a separately indexed gate entry to establish which governs the next implementation step. |
| `ConsequenceAndRepairGuidanceAdequacy` | `4` | `wellExpressedForDeclaredUse` | The repair instructions identify the choices affected by a revision, the consequences and the source to update. The reader uses the coordinate table and linked instructions together to locate the applicable action. |

**PAD adequate, ADR weak.** A fixture architecture decision relation can reach `4 wellExpressedForDeclaredUse` on every triggered PAD, Method, work-split, trade-off, and reopen coordinate while the trade-study memo omits status and supersession. When the effective decision supplies both, restore access in the memo under `C.32.ADR` and retain the supported PAD findings.

**ADR readable, PAD weak.** A Markdown ADR can have clear headings, status, context, decision, and consequences while the project relation lacks candidate basis, affected selected structures, and Method/Work docking. ADA identifies those missing assertions and cites `C.32.PAD`, `C.32`, and `A.15` as their subject-pattern locators; template completeness does not make the architecture decision adequate.

**Finding a lost restriction.** Take a different record that tells developers only to use events. Trace acceptance of an order before payment authorization arrives. The instruction alone fails to rule that out. The governing decision in [C.32.PAD §5](https://fpf.tools/C.32.PAD:5) requires confirmation first. If no other timely source supplies that restriction, restore it where developers decide when the service can accept the order (§4.4).

**How much work does the instruction enable?** If all developers can recover is “teams should use events”, the `MethodAndWorkDockingAdequacy` rating may reach only `1 namedOnly`. Identifying the messages and their consumers lets developers start designing the receiving interface. If they still cannot tell which versions can run together during deployment, this step can justify `2 partiallyExpressedForDeclaredUse` for implementation.

Now suppose the decision identifies the boundary, the range of messages each party agrees to handle and who can authorize an exception. If developers can use those limits to choose compatible implementations, leaving the method to them is a supported choice. If the decision prescribes a procedure, check that the team can recover it and its basis. For either arrangement, distinguish instructions for a future shift from readiness to start now. A future assignment may still be open. Starting now depends on who can and may do the work. For a report of actual Work or its performance under a particular assignment, establish those occurrences under A.13/A.15.1 and F.6 as applicable. Any claim of responsibility has its own domain predicate.

**ADR-publication readiness.** The manufacturing trade-study memo omits status and supersession, so its readers cannot establish which instruction is in force from this copy. They can still use the options and rationale to identify which design to check. That warrants `2 partiallyExpressedForDeclaredUse`, short of support for acting on the memo. Open the decision or another authoritative record if the task also asks how adequately the underlying decision sets out its reopen conditions. A complete decision with an incomplete memo and a decision that itself lacks those conditions require different repairs. Until the relevant decision content is available, leave its coordinate unresolved. When it is available, assess that content and repair the memo through C.32.ADR.

**Architecture review.** A method-family architecture decision requires a trade-off between review effort and error detection. The evaluators can inspect the full decision. It names the options and gives Method instructions but omits the characteristics and the required comparison. ADA gives `ArchitectureCharacteristicTradeoffAdequacy = 0 absent`. Recover the criteria (C.32.ACS or C.25), obtain comparable readings (C.32.ACE), compare the options under the applicable rule (A.19.CPM) and identify which loss the decision accepts (C.32.PAD).

**Governance enforcement.** Suppose a project proposes to constrain a team’s method because of how the team’s organization affects the product. Which relation between the team’s structure and the product’s structure would justify that constraint? Assess what the decision establishes about that relation under `TransformerTransformedCorrespondenceAdequacy`. Show why the organizational arrangement constrains the product and why this calls for the proposed restriction. An existing analysis can supply that explanation. If the relation itself is missing, recover its grounds under C.32.CONWAY. Authority to impose the constraint also depends on the applicable governance rule.

