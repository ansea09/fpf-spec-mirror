---
chunk_kind: "child"
pattern_id: "E.8.ECSPF"
pattern_title: "Author an FPF Pattern from an Accepted Evaluation CharacteristicSpace Specification"
section_id: "E.8.ECSPF:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.8.ECSPF/E.8.ECSPF__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.8.ECSPF — Author an FPF Pattern from an Accepted Evaluation CharacteristicSpace Specification"
  - "E.8.ECSPF:4 — Solution"
line_start: 125348
line_end: 125410
dependencies:
  - "A.19.ECS"
  - "C.25"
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

### E.8.ECSPF:4 - Solution

When an accepted `A.19.ECS` specification is selected for durable FPF publication, use `E.8` to write a pattern that teaches the specified evaluation, with these additional placement rules:

1. **Keep the objects separate.** The accepted specification says what the evaluation requires. The publication form arranges the pattern. The authored content teaches a later practitioner how to evaluate an object. That later evaluation produces a result. The specification, its `CharacteristicSpace`, the evaluation, the evaluated object and the result each remain distinct from the pattern.
2. **Put recognition before coordinates.** The opening text names evaluated object kind, declared use, working reader, qualification window, first evaluation use, FPF-publication boundary, what goes wrong, and what the pattern buys before any dense table.
3. **Carry the complete accepted specification by value.** Put every required value, and every optional value whose trigger holds, where a practitioner needs it. Do not discharge this move by citing `A.19.ECS`, copying field names, or pointing to an author-only record. The `Solution` and its nearby practitioner-use sections carry the selected values from the accepted specification.
4. **Publish the grounds for the distinctions.** Explain the rule the evaluator can use throughout the intended range, including kind fit and the floor where they can vary. Where the evaluator must change how a decision is reached, work through that change and its grounds. One derivation may establish the decision for a whole range of values. Add a contrasting case where readers need it to recognize another way of deciding. If the accepted specification excludes an outcome, explain what excludes it and how the evaluator can recognize those conditions. Report an empty domain or unresolved attainability under A.19.ECS §4.4.
5. **Keep ordinal coordinates separate and protect against proxy improvement.** Do not create an undeclared total, average, or “overall score” from ordinal coordinates. Whenever a visible value improves, ask whether any intended value or protected trade-off became worse. If the published guidance would reward that loss, stop the comparison and reopen the specification. Even with all the same scores, try changing who chose the material, supplied a judgement or made a correction. Would the result still warrant the same conclusion? A correct result can support an evaluation of the finished work while leaving open who made the discovery. For each use, show what the evaluation establishes and [what the evidence leaves open](https://fpf.tools/E.22:4.3). If the scale promises to distinguish those contributions and cannot, return to the specification.

   If a bounded use needs scalarization, name the method, its use, any information loss, and its applicability and stop or return conditions; do not present that scalar as “the evaluation”.
6. **Keep checklist rows secondary.** Conformance checks verify that the evaluation is recoverable and usable. They do not become the user's method.
7. **State the concrete contribution used for each outside claim.** When `Relations` or a grounded local boundary makes a claim about, for example, evidence, assurance, work, naming, measurement, or improvement, cite the applicable `PatternID` and say in ordinary terms what its content contributes here. It may supply an evidence-use boundary, an assurance calculus, a gate decision rule, a measurement test, repair guidance, or something else; these are examples, not a closed vocabulary.

   The `PatternID` is enough for ordinary use. Identify an assertion, episteme edition, or `ClaimGraph` only when interpretation, migration, conflict, publication, or reuse depends on that identity. Treat guidance as a `U.Method`, a qualifying `U.MethodDescription`, or a Method use only after its own admission test passes and the current claim needs that identity.

   Use `F.19` for ordinary wording repair. When a repair can change an FPF-governed meaning, confirm that the evaluated object and its kind, relation or claim kind, live ontic slot, relation position, use relation, admissible use, and scope remain recoverable before and after the repair, as applicable to the changed claim.
8. **Keep pattern-quality evaluation separate.** For a pattern-quality conclusion, use an adequate `E.21` result for the exact pattern version, declared use and relevant conditions. Assess what remains open. If the commission asks for a new assessment, carry it out under the specified conditions, including any required independence. A later evaluator uses the guidance published in the pattern to evaluate the declared object kind.

   The `E.21` result, corpus-projection evidence, README/ToC/E.11 alignment, retrieval or cold-reader evidence, monolith parity, landing evidence, and developer/reviewer/executor correspondence stay in the quality, review, projection, or release carriers unless the pattern's own `EntityOfConcern` and user-facing action are that evaluation or projection work.

The authoring flow and the quality-improvement flow are different. First an author carries an accepted specification into a pattern. Later a practitioner may use that pattern's guidance to evaluate an object and record a result. `E.22` and `E.23` provide guidance for framing or repeating that work.

A reviewer's later `E.21` evaluation of this pattern is evidence about the authored pattern, not part of the object evaluation that the pattern teaches. That evidence may cause edits to recognition text, coordinates, cases, or boundaries, but it remains outside the pattern unless rewritten as user-facing evaluation guidance.

#### E.8.ECSPF:4.1 - Canonical placement table

| E.8 section | Evaluation-specific content |
|---|---|
| `Problem frame` | Evaluated object kind, declared use, working reader, qualification window, first useful evaluation use, FPF-publication boundary, what goes wrong without this evaluation, and what practical move the evaluation enables. |
| `Problem` | Failure modes that the evaluation prevents: wrong-kind scoring, hidden value drift, proxy value, one-score collapse, missingness confusion, or neighbour theft. |
| `Forces` | Tensions among reuse, coordinate count, readability, measurement admissibility, trade-off protection, local stop, and open-ended improvement. |
| `Solution` | Every required accepted-specification value and every triggered optional value: object and use, reader and qualification limits, cases and kind-fit, coordinate and scale bindings, value meanings and preferred movement, evidence and missingness, result form and calibration, coordinate-specific evidence, trade-offs and comparison, statuses, exits, and stop or reopen conditions. |
| `Archetypal Grounding` | A worked account of how the rule leads to decisions over its intended range and how to handle an input outside the declared kind when one can occur. Give the grounds for an excluded outcome where these matter for the use. |
| `Bias-Annotation` | Known skew in source examples, reader family, domain tradition, measurement preference, benchmark preference, or FPF-internal reuse. |
| `Conformance Checklist` | Checks that the specification is recoverable, not that a reviewer likes the evaluated object. |
| `Common Anti-Patterns` | Score-sheet pattern, checklist-as-solution, table-first recognition failure, neighbour theft, one total score, hidden value drift. |
| `Consequences` | What changes in practice after a conforming evaluation use, its scope, next action, stop or reopen, and the concrete contribution supplied by neighbouring content for any outside claim. Add a denied consequence only when a plausible intended reader has an independent reason to infer it. |
| `Rationale` | Why this coordinate set and publication form are selected, including relation to `A.19.ECS` and existing evaluations named by value. |
| `SoTA-Echoing` | Current practice that changes evaluated-object selection, coordinate choice, value meaning, missingness, comparison, or stop discipline. |
| `Relations` | `A.19.ECS`, `E.8`, `E.21`, `E.22`, `E.23`, and the domain or neighbour patterns that supply the outside claims. |

#### E.8.ECSPF:4.2 - Local names and kind settlement

A later practitioner uses the authored guidance to evaluate an object and obtain a result. Establish the identity of a `MethodDescription`, `Method`, assignment, or dated `Work` only when it matters to the receiving claim. The specification, its `CharacteristicSpace`, the authored pattern, that evaluation, and its result remain distinct.

#### E.8.ECSPF:4.3 - By-value carry-through

Carry the accepted specification through the pattern in practitioner order. “By value” means that the reader can find the selected value and use it; a field name, an `A.19.ECS` citation, or an author-only attachment is not enough.

| Practitioner need | Accepted values that must be present |
|---|---|
| Recognize whether to enter | `EvaluatedObjectKindRef`, `DeclaredUseScope`, `WorkingReaderScope`, `QualificationWindow`, and `ObjectVersionUnderImprovementRef` when the evaluation is tied to one object version. |
| Test the boundary | `DiscriminatingCaseSet` and `ObjectKindFitRule`, including which outcomes are possible under the domain and floor, and how outside-kind inputs are handled. |
| Judge the object | `CharacteristicSlotSet`, `ScaleBindingSet`, `PolarityAndPreferredMovement`, and `FloorAndExceptionalMeaningSet`, with the coordinate and value meanings rather than their field labels. |
| Justify and record a result | `EvaluationEvidenceBasisRule`, `EvidenceAndMissingnessRule`, `ResultRowShape`, `AdjacentValueRationaleRule`, `CalibrationPointSet`, and `CoordinateSpecificEvidencePayloadRule` whenever a coordinate triggers such a payload. |
| Protect a useful result from false improvement | `ProtectedTradeoffSet`. Include `DominanceOrComparisonRule` whenever the accepted specification declares a comparison rule. |
| Continue, stop, or leave this evaluation | `StatusValueSet`, `StopOrReopenCondition`, `NeighborPatternExitSet`, `E22QuestionFrameUse` when selected, and `E23StartCondition`. |

Express the fields in the Solution in prose or tables. Preserve the accepted `ResultRowShape` and any serialization required by the receiving use. Show how to get from the evidence to a value under the specified rule. For a discrete ordered scale, compare adjacent descriptions. For categories, compare the alternatives that may be confused. Which condition distinguishes them? Trace it to what the evaluator can inspect, derive or observe. For a continuous scale justify a value or interval at the stated resolution and uncertainty. In a trial, account for the help given. Where several answers still fit, apply the status rule with its provisions for missing evidence. Could any combination still consistent with that evidence change the decision? If the rule already settles it, explain why and report any undetermined values separately. Where a distinction is still needed, show what could settle it or when to leave it open. Preserve every assessment or observation the specification separately requires.

Place each rule where it affects the practitioner’s judgement. Where evaluators might disagree, use a worked comparison at the scale’s own resolution to make the distinguishing evidence easier to recognise.

