---
chunk_kind: "child"
pattern_id: "C.32.ACS"
pattern_title: "Architecture Characteristic Criteria Set"
section_id: "C.32.ACS:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ACS/C.32.ACS__002_problem-frame.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.32.ACS — Architecture Characteristic Criteria Set"
  - "C.32.ACS:1 — Problem frame"
line_start: 89664
line_end: 89750
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.CPM"
  - "A.2.6"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.25"
  - "C.30"
  - "C.30.P"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.HCS"
  - "C.32.PAD"
  - "E.13"
  - "E.22"
  - "E.23"
  - "G.5"
keywords:
  - "Q-Bundle"
  - "architecture criteria"
  - "attainable observation"
  - "protected qualities"
  - "proxy risk"
  - "required result"
  - "structural alternatives"
---

### C.32.ACS:1 - Problem frame

Use this pattern to decide which characteristics can rule out a proposed architecture, which distinguish the qualifying designs and which other uses or properties an improvement could put at risk. Identify the limits the work must still meet. An architect can start with a broad quality name or a specific difficulty in use.

* “Can we replace each unit on its own and still lose the service?” ([§5](https://fpf.tools/C.32.ACS:5))
* “Maintainability matters. Whose work would change if we moved this interface?”
* “We can optimise only a few indicators. Which losses do we still have to watch for?”
* “Does teachability concern the Method or its description? What do the results of a particular class tell us?”
* “Can I trust the answer from this AI workflow? Which properties must hold together?”
* “Can a change of assignment leave the same role in place but break continuity?”

**First move.** Name the subject of each criterion and [work back from the result needed](https://fpf.tools/C.32.ACS:4.2). What must hold for one part? What depends on how the parts work together? If only the part is in question, keep that scope. Identify the conditions, scale or comparison, what a proxy could miss and when to return to the source. Use C.31.ASAP for a preference about scaling over a defined range.

These criteria can guide construction of alternatives in C.32, work on residuals in C.32.MLAO and evaluation in C.32.ACE. The set and its rows are local records. They refer to the characteristics and their uses. Each starter pack, Q-Bundle, measurement, evaluation, candidate set and subsequent choice or decision retains its own meaning and grounds.

How will you use each value? Violating a binding limit rules out the design. Meeting it can leave other conditions open. A preference can use the same quantity to rank admitted candidates. [Separate the two uses](https://fpf.tools/C.32.ACS:4.3).

The first useful result is a set of criteria with their meanings, use classes and necessary bindings. Use `ArchitectureCharacteristicCriteriaSet@Project` when a record helps:

For a first pass, identify the described holon, architecture use, a small set of draft criteria and their possible bearers. Keep missing bindings as explicit questions. Before admitting a criterion for its receiving use, establish its bearer or selected structure, claim scope and relevant context slices, reference scheme, applicable plane, scale form and use class, with the temporal qualification, protected losses and reopen condition needed by that use. An incomplete draft does not yet support that use. Add readings, target bands, and eval-program references only when the current receiving use needs them; add a selected `BoundedModelUseStructure` only when it independently changes interpretation of the row use.

```text
ArchitectureCharacteristicCriteriaSet@Project:
  projectWorkOccurrenceRef?: U.EntityRef constrained to U.Work
  architectureCriteriaProjectUseRelationRef?: U.RelationRef governed by the exact criteria-use or work-use pattern
  describedHolonRef:
  architectureUseRef:
  holonFamilyStarterPackRef?:
  sourceCatalogueRefs?:
  draftProjectCriteriaRows:
    - architectureCharacteristicRef:
      sourceHeadOrStarterPackRef?:
      bearerOrSelectedStructureRefs:
      rowClaimScopeRef: U.EntityRef referencing one U.ClaimScope
      selectedContextSliceRefs:
      modelUseStructureRef?:
      effectiveReferenceScheme:
      referencePlane?:
      qualificationOrEvaluationWindow?: when the criterion or its use depends on time
      endpointShape: singleCharacteristic | qBundle | qBundleSlot | sourceVocabularyOnly
      qBundleRef?:
      architectureQuestion:
      scaleFormRef:
      polarity:
      useClass: optimizationIndicator | monitoredGuardrail | contextOnly
      currentReadingRef?:
      targetBandOrStopCondition?:
      readingMethodRefOrNoReadingReason:
      evalProgramRefs?:
      proxyRisk: relevant risk, unresolved risk, or reason no material proxy risk was identified
      protectedCounterCharacteristicRefs?: when a loss needs protection
      receivingUseRef:
      sourceReturnCondition?: when source return can change the receiving use
  optimizationIndicatorRowRefs:
  monitoredGuardrailRowRefs:
  contextOnlyRowRefs?:
  improvementCycleRef?:
  reopenCondition:
```

For `ArchitectureCharacteristicCriteriaSet@Project` and `ArchitectureCharacteristicImprovementRow@Project`, `@Project` is a compatibility and retrieval cue only; it establishes no project entity, composite-work identity, context, authority, viewpoint, or parthood. A criteria set or improvement row local to one project names both the exact composite `U.Work` in `projectWorkOccurrenceRef` and the obtaining direct use relation for that exact record in `architectureCriteriaProjectUseRelationRef`; either field alone is insufficient, and a relation occurrence about the set is not reused for a distinct row. Otherwise the record remains retrieval-only and no project locality is asserted.

If precise Work is asserted, establish the A.13 basis for the System or Systems credited with performance at the stated scale. Independently admit the dated occurrence under A.15.1 from its performance history, Method followed, temporal extent and required containing-System relation. Add F.6 only when the receiving use consumes precise assignment-bound attribution through the same obtaining A.13 assignment and its declared species. F.6 identifies neither assignment nor performer; missing or failed F.6 attribution alone leaves the Work intact while its independent A.13/A.15.1 grounds hold.

`draftProjectCriteriaRows` are draft project criteria rows. They are not candidate architectures, selected architectures, or a selected set returned by `A.19.SelectorMechanism`.

What goes wrong if C.32.ACS is missed: the team says that the architecture should be more maintainable, scalable, modular, safe, or evolvable, but no one can say which selected structures carry the characteristic, which few rows are criteria for the next optimization, which rows only guard against loss, which C.25 Q-Bundle is involved, or which eval result can reopen synthesis.

The practitioner can narrow catalogue or starter material to criteria that matter to the assessment or choice, with optimization indicators distinguished from binding constraints and safeguards against proxy loss.

**Can the project use the criteria?** Identify what would disqualify a design. Apply the binding limits first. Trace which differences would guide an improvement or affect the preference among qualifying designs (§§4.2–4.3). Identify which rows protect against loss and which only help interpret a result. For each row in use, identify the bearer, scale, proxy risk, receiving use and reason to reopen it.

Not this pattern when the current work is choosing the holon-family starter pack, modeling a Q-Bundle, validating a measurement method, designing an eval program, synthesizing candidates, comparing or selecting candidates, choosing locally, declaring a selected-set result, publishing it to an audience, or deciding the project architecture.

Common exits by claim kind:

- `C.32.HCS` for holon-family starter packs.
- `C.25` for Q-Bundles and composite quality families.
- `C.16` for measurement templates, readings, units, thresholds, or comparability claims.
- `C.32.ACE` for eval-program framing and typed-result classification over declared rows; obtain each result separately under the pattern that defines and tests its kind and exact predicate or constraint.
- `E.13` when an indicator, score, or dashboard starts replacing the declared architecture concern.
- `E.22` and `E.23` for improvement-question framing and repeated improvement method.
- `C.32` for candidate synthesis and `C.32.MLAO` for residual-reducing candidates.
- `A.19.CPM` for explicit comparison, `A.19.SelectorMechanism` for set-returning selection, `C.11` for local choice, and `G.5` for selected-set result declaration. For publication, use `E.24.PUB` for the publication occurrence and audience availability, and E.17 when a source-backed face and source return are needed.
- `A.10` for source recovery and bounded reliance, `G.6` when an addressable provenance path is needed, and `B.3` for a named assurance claim; use the pattern that defines or tests any additional evidence or validity claim.
- `C.32.PAD` for project decision.

