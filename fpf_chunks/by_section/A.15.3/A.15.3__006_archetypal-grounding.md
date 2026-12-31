---
chunk_kind: "child"
pattern_id: "A.15.3"
pattern_title: "SlotFillingsPlanItem: Plan a Value for an Existing Declaration Member"
section_id: "A.15.3:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.3/A.15.3__006_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.15.3 — SlotFillingsPlanItem: Plan a Value for an Existing Declaration Member"
  - "A.15.3:5 — Archetypal Grounding"
line_start: 35674
line_end: 35751
dependencies:
  - "A.15.1"
  - "A.15.2"
  - "A.15.5"
  - "A.6.1"
  - "A.6.5"
  - "A.6.RCD"
  - "C.2.1"
  - "E.17"
  - "E.24.PUB"
  - "U.WorkPlan"
keywords:
  - "WorkPlan claim content"
  - "actual-use predicate"
  - "baseline replay"
  - "concrete RefKind and policy"
  - "direct owner"
  - "edition pin"
  - "exact declaration member"
  - "intended-performance designator"
  - "no actuality by plan"
  - "open-world omission"
  - "participant/argument/result meaning"
  - "positive planned designation"
  - "semantic cardinality"
---

### A.15.3:5 - Archetypal Grounding

These constructed cases supply illustrative planning facts; they do not report observed executions.

#### A.15.3:5.1 - Planned holder designation against one direct system-role-assignment species

An inspection team plans a future assignment of `Robot_8`. It proposes `InspectionRobotSystemRoleAssignment` as the species and `Robot_8_Ref` as the intended holder; `Robot_8_Ref : U.EntityRef` resolves to admitted `Robot_8 : U.System`. The proposed `InspectionRobotSystemRoleAssignmentSignature` names `HolderSystemSlot`, `InspectionRobotSystemRoleKindDomain` as the domain of its local assigned-kind slot, and `InspectionRobotSystemRole` as the required value. The enclosing A.15.2 WorkPlan separately states `InspectionRobotSystemRole` as the intended local system-role-kind condition.

**Planning result:** these inputs preserve the intended holder choice, but supply no resolving species declaration with its specific assignment predicate. A.2.1 states what each species must declare and the common occurrence-identity discipline; A.6.5 governs its declaration-local SlotKinds, ValueKinds and reference modes. Return `missing-governor` for the typed holder row until the domain declaration supplies the participant meanings, predicate, applicability and occurrence rule. The team can retain the intended holder as ordinary A.15.2 plan content.

With that declaration available, the typed row points to its `HolderSystemSlot` and records the planned holder designation under §4.3. A later affirmative assignment assertion requires the direct species predicate to hold for its complete real participant set and its occurrence law to be satisfied. Preserve the planned holder choice as the baseline when that predicate fails under a stated negative criterion or its satisfaction remains unresolved.

**Could the team have chosen another robot (§4.2)?** Suppose the assignment requires one holder. The first plan expressly requires `Robot_8` and rules out substitution. The second lets the team choose between `Robot_7` and `Robot_8` just before inspection. It requires one choice, with a row for each robot effective only if selected. Suppose both qualify, the team names `Robot_8` and the assignment is independently confirmed. The match is the same. If `Robot_8` becomes unavailable before selection, only the second plan allows `Robot_7` without revision. Can the inspection start with `Robot_7`? [Check that robot against the entry conditions for this inspection](https://fpf.tools/A.15.5:4.1). Check permission to start separately.

**What if the declaration is missing?** On the [maintenance form in A.6.5 §5.2](https://fpf.tools/A.6.5:5.2), both the installed bearing B and the spare C fit the field. The connections to pump P establish `ComponentOf(B,P)` under [A.14 §6](https://fpf.tools/A.14:6). We can plan to install C in P under A.15.2. Typed planning would require a `RelationSignature` with the proposed `PartHolonSlot` and `WholeHolonSlot` and a relation pattern defining their meanings, predicate, applicability and occurrence identity. The form supplies none. With only these materials, return `missing-governor` for those rows. [Counting installation episodes](https://fpf.tools/A.6.REL:5.2) requires the plant’s own rule.

#### A.15.3:5.2 - Planned argument and expected result against A.6.1

A team intends to test Pump #37. **Only the expected result is conditional.** The team expects `true` if the criterion, construction facts, reidentification rule, interpretation basis and required fastening fact are available at evaluation and establish satisfaction. `Pump37-Classification-Plan-E1_Ref` identifies the WorkPlan, `HolonRecognitionMechanism-E1_Ref` the A.6.1:5.7 mechanism episteme and `Pump37-ExpectedTrue-Conditions-E1_Ref` the separate conditions.

The WorkPlan concerns Pump #37, already identified as a `U.Entity`. Under `PumpMaintenanceEvaluationScheme-E1` the team plans `HolonRecognitionEvaluation@FPF` for 10:00–10:15 UTC on 2026-07-21 with intended performer `RecognitionEvaluator_A`. The later application has its own grounds.

The WorkPlan carries this copyable planning content:

```text
SlotFillingsPlanItem:
  planItemDesignator: pump37-recognition-baseline
  workPlanRef: Pump37-Classification-Plan-E1_Ref

  intendedPerformanceDesignator: planned-pump37-recognition-use-01
  plannedFillingRows:
    - rowDesignator: candidate-pump37
      targetDeclarationRef: HolonRecognitionMechanism-E1_Ref
      targetOperationDesignator: recognizeAdmittedHolonCandidate
      targetMemberDesignator: candidate
      targetMemberFamily: OperationArgumentDeclaration
      memberDefinitionPattern: A.6.1
      plannedValueOrDesignation: Pump_37_Ref
      declarationEditionPin: HolonRecognitionMechanism-E1
    - rowDesignator: expected-recognition-true
      targetDeclarationRef: HolonRecognitionMechanism-E1_Ref
      targetOperationDesignator: recognizeAdmittedHolonCandidate
      targetMemberDesignator: recognitionJudgment
      targetMemberFamily: OperationResultDeclaration
      memberDefinitionPattern: A.6.1
      plannedValueOrDesignation: true
      planningConditions: Pump37-ExpectedTrue-Conditions-E1_Ref
      declarationEditionPin: HolonRecognitionMechanism-E1
```

In that operation declaration, `candidate` accepts exactly one `U.Entity` through a `U.EntityRef`; `recognitionJudgment` returns exactly one carried-by-value member of `RecognitionJudgmentValue = {true, false, unknown}`. The rows cite those rules instead of redeclaring them.

Later, `Pump37RecognitionApplication-2026-07-21T100000Z` binds Pump #37 as `candidate`. The required fastening fact is unavailable during evaluation, so the application returns `unknown` (A.6.1:5.7). The argument matches because plan and binding designate the same entity, Pump #37. The expectation does not apply. Record the two bindings and the failed condition separately from the plan (A.6.RCD disposition 2).

Making the input depend on this evaluation would leave the team unable to choose which pump to test. A prior independent check could govern a conditional input.

**Which facts does the reader need (§4.5)?** With the declaration and plan identified, the candidate row tells us which pump to present. To assess the expectation we need its condition and evidence of what was available at evaluation. Recovering the fastening facts later may let us settle the classification for the relevant time under A.1. The [earlier application](https://fpf.tools/A.6.1:5.7) still returned `unknown` at 10:00:04. Use C.2.1 for a separate result episteme when needed. Evidence and assurance keep their own grounds.

#### A.15.3:5.3 - Hardware-acceptance pseudo-slots rejected

A hardware acceptance method says to use a calibrated instrument, selected reference plane, calibration record or certificate, and threshold. That sentence describes a method; it declares no A.6.5 SlotSpecs. Keep those choices as ordinary A.15.2 plan content, each under the pattern that defines the plane, calibration or evidence reference, and threshold.

For a typed choice, suppose instead that a measurement operation has a declared instrument argument. The plan specifies meter M for that argument. A separate constraint excludes substitutes. A valid calibration certificate for N leaves the restriction in force. A record that M was issued from stores still leaves open which meter supplied the reading. Apply [§4.5](https://fpf.tools/A.15.3:4.5) to that measurement.

If typed reuse is required but the member or its actual-use rule is missing, return `missing-governor`. Neither a method description nor an equipment card declares that argument merely by mentioning the meter. Measurement, evidence sufficiency, readiness and acceptance keep their own criteria.

#### A.15.3:5.4 - Edition-sensitive selector or archive planning

A selector or archive plan may need to preserve a comparator, descriptor definition, distance definition, evidence policy, or another edition-sensitive choice. A suite description, archive card, or generated view does not make those labels declaration members.

For each planned filling, including each alternative, use a row if the declaration supplies a member meeting [§4.1](https://fpf.tools/A.15.3:4.1) and the applicable cardinality is defined. Otherwise keep the choice as ordinary A.15.2 content or return `missing-governor` for required typed reuse. Pin only editions that affect the plan. A card can convey the plan. The application, dated work, selection or archive result, evidence and any variance each need their own grounds.

**Which comparator does the plan call for ([§4.6](https://fpf.tools/A.15.3:4.6))?** For the two workloads in [A.19.CPM §5.1](https://fpf.tools/A.19.CPM:5.1), suppose the CG-Spec admits both Pareto and weighted mean comparisons. My plan names one edition of each by `ComparatorSpecRef`. Both conditional rows target the [`ComparatorSpecSlot` argument of `Compare`](https://fpf.tools/A.19.CPM:4.1). Each run must use the most recently approved comparator available at its start. Both are available on Monday, when the project has approved only Pareto. Before Tuesday’s run the project approves the mean as well. Both remain available. The same instruction now selects the mean. To require Pareto again on Tuesday I must revise the instruction.

**Which did I use ([§4.5](https://fpf.tools/A.15.3:4.5))?** Suppose Monday’s completed `Compare` used one of those two specifications on the times (2, 2) and (4, 1). Each method is faster on one workload, so under Pareto they are incomparable. The weighted means tie when the second workload occurs twice as often. If the comparison returned a tie, it used the mean. Record the departure from Monday’s plan. Tuesday’s approval leaves that finding intact.

Now change (4, 1) to (4, 3). The first method is faster on both workloads and has the lower mean. The same preference fits either comparator. Look for evidence of the rule applied in that invocation. A `pass` from `CompareEligibility` alone would leave open even whether `Compare` ran.

