---
chunk_kind: "child"
pattern_id: "E.10.MOVE"
pattern_title: "Clarify Wording About Moves, Readiness and Trajectories"
section_id: "E.10.MOVE:5"
section_title: "Archetypal Grounding - Worked Slices"
source_path: "FPF-Spec.md"
output_path: "by_section/E.10.MOVE/E.10.MOVE__006_archetypal-grounding-worked-slices.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.10.MOVE — Clarify Wording About Moves, Readiness and Trajectories"
  - "E.10.MOVE:5 — Archetypal Grounding - Worked Slices"
line_start: 129053
line_end: 129159
dependencies:
  - "A.1.STM"
  - "A.10"
  - "A.15"
  - "A.15.2"
  - "A.15.5"
  - "A.16.0"
  - "A.21"
  - "A.22.CGUS"
  - "A.3.3"
  - "A.3.4"
  - "A.3.4.P"
  - "B.4"
  - "C.11"
  - "C.17"
  - "C.19"
  - "C.22.2"
  - "C.24"
  - "C.27.TA"
  - "C.29"
  - "C.30"
  - "C.36"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.DEV"
  - "E.11.PUA"
  - "E.11.PUR"
  - "E.17"
  - "E.18"
  - "E.18.1"
  - "E.23"
  - "E.24"
  - "F.17"
  - "F.18"
  - "F.19"
  - "G.11"
keywords:
---

### E.10.MOVE:5 - Archetypal Grounding - Worked Slices

#### E.10.MOVE:5.1 - Bounded `mantra move`

Source sentence: "The next mantra move is to compare the two patterns."

**What justifies that wording?** From the sentence alone you cannot tell what is being compared or why. The speaker might be comparing two public entries to find a pattern to try (E.11). Or the group may already have examined both proposed uses and need to decide what to recommend (E.11.PUR). Find the question that is still open before you interpret “next”.

**Example of the second reading.** In a seminar on architecture, suppose the group has already qualified the wider structure under A.22.CGUS. Its demonstration shows one way to proceed when an account of a system fails to explain how the parts work together. The group has examined two candidate uses. C.39.GA would restore an omitted inference. C.39.WA would help develop an account of how the parts jointly produce the result. The seminar asks which use, if any, to recommend first, given what the author already knows about those connections.

In this demonstration the comparison is one continuation described under E.11.PUA. The group will use **E.11.PUR, Pattern-Use Applicability, Recommendation, and Coordination**. Suppose the authors intend to cite the recommendation in their revision plan. The expected result is an addressable recommendation about a candidate use (`PatternUseRecommendation@Context`). The group can still conclude that neither is worth recommending and give its reason. With both candidates examined and the choice still open, the disposition in the demonstration is `continue`. “Next” locates this comparison within the demonstration.

To justify this reading elsewhere, recover the enclosing structure, the boundary of the demonstration and the proposed use, result and kind, pattern identifier and name, current condition and disposition from the description. Where these are missing, the phrase alone cannot establish them. If the comparison leaves open which pattern to try, take up that selection question under E.11. For a local teaching phrase see [§5.9](https://fpf.tools/E.10.MOVE:5.9).

Here is part of an optional note for the seminar example. Suppose a participant took “next” to mean that every project must perform the comparison. This gives grounds to include `BlockedOverread`.

```text
WordingUseDispositionValue: boundedDemonstratedContinuation
SubjectPatternLocator: E.11.PUA
RecoveredGovernedValueRef: PatternUsePracticeContinuationDescription@SeminarArchitectureUse
RecoveredGovernedValueKindRef: PatternUsePracticeContinuationDescription@Context
RetainedPlainWording: mantra move, only in the bounded CGUS-demonstrative context
BlockedOverread: the participant assumed that the order shown in the seminar was compulsory in every project
RemainingReaderUse: inspect the shown candidate, Solution, expected result, and condition
QualificationWindow: the current E.11.PUA continuation description and the named A.22.CGUS demonstrative slice
CurrentnessBasis: the enclosing structure qualifies under A.22.CGUS, the slice shows this E.11.PUA description, and E.10.MOVE admits the bounded Plain wording
ReopenCondition: the enclosing structure or slice boundary changes, the E.11.PUA description changes, or readers use the phrase as Work, recommendation, or universal sequence
```

#### E.10.MOVE:5.2 - Expected evaluation-result change

Source sentence: "The repair should create an upward evaluation movement."

If the claim predicts a later evaluation result, restore the evaluation pattern, coordinate, scale, current result, one expected scale value, range, or closed direction, candidate proposal basis, and protected tradeoffs. Keep an ordinary prediction description when it is sufficient; use `ExpectedEvaluationResultChange@Context` only when E.23's conditional account is needed for the receiving use.

If those positions are unavailable, keep a provisional prediction description or use E.22 and E.23 to obtain the missing prediction basis.

#### E.10.MOVE:5.3 - Next FPF use

Source sentence: "The next FPF move is to check architecture."

If this is a project-local recommendation, recover its applicability, expected result, worth and boundary under E.11.PUR, and identify the architecture pattern being recommended. Materialize PatternUseRecommendation@Context only when a named later use needs the recommendation addressable.

With this sentence alone, the architecture, check question, and expected result remain unspecified. Look for a request to establish a fact, a decision the check should inform or a difficulty that prompted it. Trace the requested property or result to the parts and connections it depends on. Try varying one such connection. Distinguish the check that would help from the one actually requested. If the intended check is still unclear, ask: "Specify which architecture is to be checked, which question the check must answer, and which result is required."

Once those are known, the recommendation may say "next useful pattern use" and name the operation on that architecture and its expected result.

#### E.10.MOVE:5.4 - TameFlow `MOVE`

Source sentence: "The MOVE is full-kitted and ready."

Preserve `MOVE` as imported source wording. What outcome or value is sought? How much work would suffice? What did the team arrange to keep the work going through delivery? If the record covers only the next operation, say so. For a claim about a planned start, restore the exact WorkPlan and PlanItem for the intended performance. If the claim is that the work is ready to start, recover the applicable [full-kit criterion](https://fpf.tools/A.15.5:4.2) and the A.15.5 work-entry readiness result. Establish any claimed gate decision separately. Do not claim target Work occurred unless a dated A.15.1 occurrence is current.

#### E.10.MOVE:5.5 - Workflow diagram

Source sentence: "This workflow is the next move after problem framing."

If the diagram describes a transformation-flow structure or method description, use `A.3.4.P`, `E.18`, or `A.3.2`. If the sentence recommends the next pattern use, use `E.11.PUR`. If it demonstrates one continuation through a wider CGUS, use A.22.CGUS. Split the sentence when more than one claim is current.

For example, if the surrounding text identifies an admitted MethodDescription for heat-treating a shaft, the descriptive clause becomes: "This diagram describes the method for heat-treating the shaft." State any recommended next pattern use separately, with its object and expected result; return a blocker while those remain unspecified.

#### E.10.MOVE:5.6 - Evidence path

Source sentence: "Follow the evidence path to approval."

Use A.10 to recover the selected claim, exact sources, independently established evidence or provenance relations, currentness and bounded reliance. Identify separately the decision meant by *approval*: A.21 governs an applicable gate result; any authorization or commitment uses the pattern governing that exact relation.

#### E.10.MOVE:5.7 - Manufacturing operation

Source sentence: "The next move is to heat-treat the shaft."

If this names the reusable way of changing the shaft, recover the Method under A.3.1; use A.3.2 only if the claim depends on a particular episteme's MethodDescription membership. For a recommendation, say why and when to heat-treat. If it has entered a plan, recover its WorkPlan or PlanItem under A.15.2.

If heat treatment has occurred, recover the dated A.15.1 Work occurrence, affected shaft, method enactment, and result. If the question is whether that intended work can start, recover A.15.5 work-entry readiness.

If the receiving context does not select among them, return the blocker: "Specify whether this describes the heat-treatment method, recommends it, plans the work, reports completed heat treatment, or asks whether the planned work can start."

#### E.10.MOVE:5.8 - Clinical readiness

Source sentence: "The patient is ready for discharge."

When `ready` hides a patient-state claim, use A.19.SPR to recover the patient as bearer, the clinical state frame or subject pattern, the current value or classification, its evidence and qualification window, and the practical discharge use. A discharge recommendation, accountable decision, work-entry condition, and completed discharge remain different claims under their direct clinical and FPF patterns.

#### E.10.MOVE:5.9 - Reopen when a local mantra is not CGUS

Initial sentence: "The next mantra move is: name the thing."

An initial repair classified the phrase as `boundedDemonstratedContinuation`. Inspection then shows that the enclosing text is A.6.P's local RPR mantra: a short rendering of the A.6.P Solution. It has no qualifying wider `ConstraintGovernedUnfoldingStructure@Context`, no post-qualification slice of an independently qualified CGUS, and no E.11.PUA practice-continuation description with the required proposed use, expected result, pattern, condition, and disposition.

The source offers a reminder. Withdraw the claim about a demonstrated continuation and use A.6.P for the full explanation. The local RPR mantra starts by recovering the referents. For a rule, say who or what qualifies. In a case, establish identity where the claim names a participant or the answer depends on which one took part. Then state the relation or comparison with its participants and use the pattern that defines it.

The `A.6.P` locator and Solution establish neither a `U.Method` nor a `U.MethodDescription`. Establish a separate `U.Method`, a qualifying `U.MethodDescription` episteme, and any Method-use relation only if A.3.1 and A.3.2 independently admit them and the receiving claim depends on those identities.

Reopen the demonstrative-slice question only if a later qualified structure and slice actually show a complete E.11.PUA practice-continuation description.

#### E.10.MOVE:5.10 - Trajectory under changing constraints

Constructed wording for repair: `Our architecture follows a trajectory under changing constraints.`

Read the sentence through `F.19` first. If it means only that the team expects to revise the architecture as constraints change, state that proposed action directly.

When an FPF inference relies on the trajectory claim, recover the exact architecture or system subject, the changing constraints and reference window, whether the sentence concerns actual changes to the architecture, editions of its description, a proposed evolution policy, or a modelled sequence, and the direct architecture, transformation, or model owner.

For a C.29 curve or ordered rendering, show which features and times each point represents, how the points are ordered and which differences between arrangements or times matter for the intended use. Check whether you can recover those differences from the points. Suppose the points count available links. Replace the only link to the reserve unit with a second link to the main unit, with all other links unchanged. The counts before and after agree. They leave open a temporary drop between readings. To establish reachability from a given unit at a given time, one working path to the reserve suffices. Check what each link on that path could carry and in which direction at that time. To rule out reachability, show what blocks every possible path. Establish transformation and evidence claims under their direct rules.

Overlap example: `The development trajectory improved.` Start with `E.10.DEV` to recover the developed subject and the basis of *improved*. Open this branch only when a separately relied-on ordered path, model, plan, or representation remains. Stop when the recovered direct claim answers the question.

