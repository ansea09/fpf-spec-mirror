---
chunk_kind: "child"
pattern_id: "A.20"
pattern_title: "Constraint Validity for Transformation Steps"
section_id: "A.20:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.20/A.20__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.20 — Constraint Validity for Transformation Steps"
  - "A.20:4 — Solution"
line_start: 45584
line_end: 45699
dependencies:
  - "A.10"
  - "A.15"
  - "A.21"
  - "A.6.1"
  - "A.6.4"
  - "B.3"
  - "C.2.1"
  - "C.27"
  - "E.17"
  - "E.18"
  - "E.20"
  - "F.9"
  - "G.11"
keywords:
---

### A.20:4 - Solution

#### A.20:4.1 - Result ontology

`ConstraintValidityResult` is a C.2.1 result episteme. It is not a new U-kind and not a world-side relation. Its EntityOfConcern is the constrained subject. Its ClaimGraph states one application of one named constraint to one case.

The constrained subject is normally:

1. one independently identified `U.Transformation` used at an E.18 transformation position;
2. one A.6.1 operation application whose internal law is being tested; or
3. the proposition carried by one A.6.4 bounded-use assertion q, only when that proposition is the named internal constraint. q remains a C.2.1 episteme about arrow r; its ClaimGraph and the separate current-case judgement remain under A.6.4, and any operation application remains separate.

Another subject is admissible only when its own pattern defines a named internal constraint and states why this result form applies. An E.18 locus label alone supplies neither the subject nor the constraint.

If applicability depends on a missing fact, state the question and the deciding rule. Once applicability is established, retain the constraint for this case. Use the result below for a supported evaluation state. If a past evaluation was required but its occurrence is unestablished, identify the check that was due and the evidence still missing without claiming a result from that occasion. A new assessment has its own occasion and can answer a question about the constraint now.

Minimum result content:

```text
ConstraintValidityResult:
  resultRef: C.2.1 episteme
  constrainedSubjectRef:
  constraintRef:
  constraintEdition:
  applicabilityValue: required | optional | notApplicable
  applicabilityBasis:
  caseFacts:
  referenceSchemeAndScope:
  evaluationWindow:
  evaluationState: evaluated | notRun
  outcome?: satisfied | violated | unknown | error
  witnessOrReason:
  effectiveUseWindow?:
  evaluationWorkRef?:
```

`outcome` belongs to an evaluated applicable constraint. For `notApplicable`, state the reason the constraint is outside the case. Use `notRun` when there is a basis for saying that the named evaluation did not take place. A missing report can leave both earlier performance and nonperformance possible. It then supplies no past evaluation state or outcome. An assessment that actually took place can itself return `unknown` under the constraint’s rule. The missing or inconclusive result does not support satisfaction.

If a dated evaluation Work occurrence is asserted, first establish its A.13 core: the performing System, local agential-role kind and membership criterion, and an obtaining assignment of its declared direct species for the relevant scope and time. A.15.1 independently admits that performance; F.6 applies afterward only for assignment-bound attribution. The optional `evaluationWorkRef` cites that Work separately from the result episteme.

The legacy label `FlowConstraintValidity` may be retained only as a locator for this result family. It does not name a relation, gate status, publication record, or flow-wide property.

#### A.20:4.2 - Applicability, required set, and summary

For the current subject and use, distinguish `required`, `optional` and `notApplicable` constraints on stated grounds. Match each condition in the applicable specification to the actual inputs, operation and use. If facts are missing, check whether the same classification follows across all cases still possible together. A common bound may suffice. Where classifications differ, look for evidence that distinguishes the cases that matter. Leave the classification open until those differences are resolved. Keep the required set open until all dependencies are covered and no unresolved question could change it. Even before the set is complete, a violation of an established requirement rules out full satisfaction.

For one evaluated applicable constraint:

- `satisfied` means the test established the named constraint for the stated case and window;
- `violated` means the test established a counterexample or failed condition;
- `unknown` means the available grounds leave both satisfaction and violation possible, or lack a basis for deciding between them, after the constraint’s applicability has been established; unresolved applicability remains the preliminary question in section 4.1;
- `error` means the selected evaluation could not complete correctly.

When a consumer needs one local summary over the complete required set, use:

`ConstraintValiditySummary ∈ {satisfied, violated, unresolved, notApplicable}`.

The summary rule is:

1. `notApplicable` only when the declared required set is empty because no required A.20 internal constraint applies to this subject and use; any optional results remain separately available;
2. `violated` when at least one required result is `violated`;
3. `unresolved` when no required result is known to violate the constraint but a required result is missing, `notRun`, `unknown`, or `error`; and
4. `satisfied` only when the required set is nonempty and every member has an evaluated `satisfied` result.

Optional results do not change the summary unless a separately accepted use decision moves their constraints into the required set. A missing required result can therefore never disappear beside a satisfied result.

#### A.20:4.3 - Constraint families and outcome rules

Use these families as prompts. For each applicable constraint establish the edition, assumptions and case facts under its own rule. A counterexample gives `violated`. If the evaluation succeeds but the facts together leave the answer open, use `unknown`. Missing evidence counts as a violation only if the constraint makes it one. A bound may settle a threshold. If the evaluator cannot complete the test correctly, report `error` (§4.2).

Derive the required outcome from the constraint. To check what happened, look for independent evidence such as a recorded output or an observed effect. If it leaves alternatives open, work back from each observation to the inputs and outcomes that could have produced it. Combine these conditions with what is independently known about the operation. Use the same value for a shared unknown wherever it enters those conditions (for measurements, C.16.IR §§4.2–4.4). Retain the outcomes that fit all the conditions together, without assuming compliance with the constraint under test. Establish that at least one account fits. If none can fit, recheck the observations and assumptions. For a claim about the actual outcome, test whether any compatible account permits a violation and whether any permits satisfaction. A mix leaves the actual verdict open. For a guarantee over a declared domain, one established admissible violation defeats the guarantee even if it never occurred in this run. An outer bound that extends beyond a limit need not contain an attainable violation.

| Constraint family | When to ask | What establishes satisfaction here? |
| --- | --- | --- |
| Type, domain, range | The subject consumes or produces typed values. | Each input and result used in the claim belongs to its declared type, domain and range. |
| Admissibility | The operation or transformation declares guards or conditions on admissible cases. | Every required guard holds for this case and window. |
| Law or invariant | The claim relies on one. | It holds for this case under the stated assumptions. |
| Quantities and units | The operation combines quantities or units. | The case meets the declared quantity, unit and reference-scheme rules. Use the applicable domain rules for any translation. |
| Sensitivity or stability | A robustness, continuity, perturbation, safety-envelope or stability claim needs a bound. | The bound covers the stated domain, assumptions, distance or norm and case. |
| Return shape | The use needs a set, archive, order or other non-scalar shape. | The transformation preserves the required structure here. Substituting a single score for a required set violates it. |
| A.6.4 retargeting | The proposition in bounded-use assertion q is itself the constraint. | Case facts establish that proposition for the indicated use of arrow r, with its invariant, visible loss, conditions and polarity (§4.5). |

An outcome here can support ranking, selection or a current-case judgement. Each still calls for its own method.

#### A.20:4.4 - Gate and policy boundary

An A.21 gate may consume an A.20 result or summary as one declared input. A.20 does not translate `satisfied`, `violated`, or `unresolved` into `pass`, `degrade`, `block`, or `abstain`; A.21 applies the current gate rule to its complete check set.

Every other applicable gate-fit check keeps its own result. A failed or unresolved internal constraint may prevent the aggregate gate decision from passing, but it does not make freshness, system-role fit, channel fit, regulatory conformance, reference-plane crossing, or another independent fact undefined or not applicable.

A performer may defer an expensive required check after a blocking result if the evaluation policy permits. The deferred check remains required and `notRun`. Before deferring a check or losing access to the evidence, identify the checks and reports still owed. Include what the recipient will need to establish a fact later or to make a decision (A.21 §4.6). Check when qualified performers can obtain the evidence while they have access, complete the checks and deliver the reports in time (A.21 §4.4).

#### A.20:4.5 - Retargeting boundary

For a `StructuralReinterpretation` use, receive the A.6.4 arrow r and q, a C.2.1 bounded-use assertion about r. q's ClaimGraph states the invariant, visible loss, named receiving use, conditions, and affirmative or negative polarity. A.20 opens only when that proposition is the named internal constraint. The separate A.6.4 current-case judgement compares current facts with q and returns `satisfies`, `fails`, or `cannot decide`; it is not the A.20 result. If an operation application is also current, identify and test it separately.

A.20 returns only a `ConstraintValidityResult` for that named internal constraint. That result may enter the case basis for the separate A.6.4 current-case judgement; the current facts remain separate, and the result reidentifies neither r nor q and records no application. It leaves `EntityOfConcernRef` as an entity reference and adds no `KindBridge` or UTS row. An isomorphism or lens, including reverse `put` and Put-Get or Get-Put laws, enters only as a separately current reversibility claim under its own governor.

When several inputs receive one description, first find the answers each input allows. For a choice of action, an input with no acceptable action defeats a guarantee over the range. If you can identify that input as the actual one, you have established infeasibility here. Even without identifying it, you can conclude infeasibility here if at least one case still fits the evidence and none of the cases that fit admits an acceptable action. More detail alone cannot then supply an action. If you must act, resolve the conflict or supply the missing means. If each admits an answer but none works throughout the group, the description alone loses a distinction the use requires. If an answer is common to the group, can the recipient obtain it in time? For a guarantee based on the description alone, find a way of using the receiving operation that returns an answer in the common set on every required occasion. A possible correct return still allows failure. If the recipient can choose a reliable way already, correct the use of the operation. Otherwise reconsider the operation, the available means or the information it can use. For a finding about one actual return, compare it with what that case requires, applying §4.3 if the case is uncertain. If the job also calls for reconstructing the source, check which further distinctions that takes.

Use F.9 separately only when the current claim also needs an obtaining semantic correspondence between two F.17 local senses. Keep its bounded-use claim, optional `CL`, evidence, and reliance separate; A.20 creates none of them.

#### A.20:4.6 - Neighboring claims

A.20 keeps only the result content needed to reuse the internal-constraint finding. When another claim is current:

- `E.17` defines publication relations and faces;
- `E.18` defines structure positions, transfers, paths, crossings, and `PathSlice` identity;
- `G.11` defines refresh planning and performed refresh work;
- `C.27` defines temporal-claim adequacy;
- `A.21` defines check applications, profile use, gate aggregation, and decision consequences;
- `A.10` recovers provenance and bounded reliance; the support pattern defines each evidence relation and `B.3` governs assurance; and
- `A.15.2` defines WorkPlans; an asserted dated Work uses the admission grounds in §4.1.

Citing an A.20 result in one of those claims does not copy that consumer's identity, scheduling, publication, or policy fields into A.20.

