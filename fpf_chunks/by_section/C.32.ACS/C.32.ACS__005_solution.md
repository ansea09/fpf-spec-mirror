---
chunk_kind: "child"
pattern_id: "C.32.ACS"
pattern_title: "Architecture Characteristic Criteria Set"
section_id: "C.32.ACS:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.ACS/C.32.ACS__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32.ACS — Architecture Characteristic Criteria Set"
  - "C.32.ACS:4 — Solution"
line_start: 90729
line_end: 90801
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

### C.32.ACS:4 - Solution

Construct or reuse criteria from the project improvement question, architecture constraints and relevant starter or source contributions. Use the criteria-set record when it helps keep their bindings and use classes recoverable.

#### C.32.ACS:4.1 - Kind settlement

`ArchitectureCharacteristicCriteriaSet@Project` is a C.32.ACS-local project working record: it holds criteria-row references and use classifications for improvement work. Each `draftProjectCriteriaRows` entry is another local record form, not the referenced `U.Characteristic`, Q-Bundle slot, scale, predicate, measurement result, eval program, or eval result. The set and rows create no new `U.*` kind and replace none of those objects.

A criterion can exclude a design, distinguish eligible designs or protect a result at risk. It can still matter when every candidate fails or when other constraints leave only one design to check. Identify the bearer, conditions and architectural dependence. How could changing the arrangement affect this characteristic? What else might the same change affect? Follow the consequences into use before claiming an improvement ([§5](https://fpf.tools/C.32.ACS:5)).

A C.25 Q-Bundle is the structured form for a composite quality family. A scale row binds one characteristic or Q-Bundle slot to a bearer, scale form, use class, and receiving use. A row whose scale form exposes exception growth, interface variation, or another scale-sensitive characteristic remains a criterion row; a preference between architecture alternatives over a declared scale window is a separate `C.31.ASAP` claim. An architecture-characteristic eval program belongs to `C.32.ACE`; it frames evaluation of one declared row, coupled rows, Q-Bundle slots, or C.32 candidate palettes while each typed result remains under the pattern that defines and tests that result.

#### C.32.ACS:4.2 - Criteria-set construction

Work in this order:

1. Name the described holon, architecture use, and improvement cycle or one-pass eval use. Connect the receiving role and situation to a needed result, the quality that matters, the structures or binding constraints that determine it, and an observation, justified bound or existing result that can answer the criterion. Keep a Method, its description, a performed Work occurrence and the performing System distinct when choosing that bearer. For every admitted row, bind the claim scope and relevant context slices, effective reference scheme and applicable plane, with any qualification or evaluation window required by the criterion or receiving use. Preserve every declared slice selector. A proposed row can retain a missing binding as an explicit question until admission. Designate a selected A.1.1 `BoundedModelUseStructure` only when it independently changes that row's interpretation.

   **Where does the limit come from?** For a limit imposed by a rule or agreement, establish which designs and uses it covers. To derive a limit from the work, identify the result the recipient must still be able to obtain. Vary what the proposed design contributes to it, keeping dependencies intact. Which values still allow that result with the other contributions? For a guarantee cover the promised range. Use a limiting combination only when it bounds the others. If the boundary depends on another property, keep that [relation](https://fpf.tools/C.25:4.4) in the criterion. Test both properties when a change that helps one could harm the other.
2. Use C.32.HCS when a family starting point is needed. Directly recoverable project pressure or adequate existing criteria can supply the starting point. Source catalogues supply possible heads whose project bindings need examination.
3. Build draft project criteria rows. There may be dozens of draft rows when broad scanning is needed, but each row must have a possible bearer, use reason, and pattern for the next question.
4. For each source or starter head, decide whether it is one architecture characteristic, one C.25 Q-Bundle, one Q-Bundle slot, or only source vocabulary.
5. Try shortening the list of indicators that guide improvement. For the same eligible alternatives, establish what the full preference implies. Try to recover that comparison from the shorter list. If you cannot apply the rule directly, check whether the remaining values determine the missing contribution or bound it closely enough. Look for a reversal, a new tie or a lost option, including alternatives that look identical on the shorter list. If you have no designs yet, vary a property you propose to leave out, respecting the other design constraints. Keep an indicator if losing it could change the guidance or ranking you need. Check the reported grounds too. Keep all binding constraints and necessary guardrails. Test all omissions together.
6. Classify remaining admitted rows as `monitoredGuardrail` or `contextOnly`. A guardrail protects a binding condition or guards against a loss caused by optimizing another row; a context-only row helps interpretation but does not drive optimization now.
7. Bind each admitted row to its bearer or selected structure, scale form, applicable polarity, current reading or no-reading reason and receiving use. Examine material proxy risk and protect the characteristics or constraints it could compromise. Add a source-return condition when returning to omitted source detail can change that use.
8. What does the intended use call for? Which criteria follow from it, which come from agreements or rules, and which express something a participant would like to achieve? What does the design with the evidence at hand already establish? To assess whether a method covers the work, derive what the work requires independently of what the method happens to find. Compare that with what its rules ensure under the stated conditions. Could one observation settle several of the remaining questions? Include any required independent assessment and evidence of actual performance. Compare the effort of obtaining and renewing the evidence for the set, allowing for shared data. Keep an unanswered criterion visible if the affordable observations miss the distinction it needs. Use [C.32.ACE](https://fpf.tools/C.32.ACE:4) to develop an evaluation for the declared rows, including inputs to `A.19.SelectorMechanism`.
9. Reopen the affected criteria when the recipients change what they want to achieve or how they value the outcomes, when a rule or commitment changes, or when a change in the work or its environment could make an old limit inadequate. Reopen the set also when the holon family changes, a B.2 whole reidentification changes the bearer, a guardrail degrades, an eval program no longer fits its use conditions, including a parity frame when the inference relies on one, or the source-currentness relation changes the acceptable trade-off.

**Did the performer improve, or did someone take over the difficult choices?** A dispatcher used to pick out which changes deserved a call. Now a colleague or a monitoring service flags those changes. The dispatcher makes every call and a larger share of the remaining choices is correct. Start from the work that might call for service. When the requests are fixed, take the same requests before either selection. If the new help can change who asks, trace that change too, including needs nobody reports. Which choices did each still have to make? Include choices that disappeared, moved or arose under the new arrangement. A call made in time can count for the service even when the dispatcher never got a chance to recognise the need independently. Keep the extent of those opportunities beside the success rate. If the choice is whether to withdraw help after a lapse, compare who noticed the lapse and redirected attention, even when the call went out on time. [Assess attentional reliability](https://fpf.tools/C.44.AR:4) on the chosen bearer. [Test the required combination](https://fpf.tools/C.25:4.4) on each occasion the criterion covers. Where several conditions concern one request, check them on that same request. For a claim about meeting needs, include occasions when nobody asked.

#### C.32.ACS:4.3 - Row use classes

Use `optimizationIndicator` when the quantity guides a proposed change or distinguishes eligible alternatives under the current preference (§4.2, step 5).

Use `monitoredGuardrail` when the row protects a binding condition or guards against a loss caused by optimizing another row. Guardrails can have readings and eval results, but they do not define the cycle's optimization direction.

When one quantity serves both purposes, give the binding condition and the preference separate rows. Apply the limit to the unit it governs. Does it concern every use, a specified proportion of uses or an aggregate? For selection, apply the preference among qualifying designs ([§5](https://fpf.tools/C.32.ACS:5)).

Use `contextOnly` when the row helps interpretation but should not drive improvement, comparison, or selection in the current cycle.

**Stop condition.** Stop C.32.ACS when the criteria needed for the receiving question have their use class, bearer or selected structure, scale form, relevant scope and conditions, material proxy risk and protected losses, plus any ACE, Q-Bundle or source-return contribution that the use needs. A precise unresolved draft can finish a question about what remains missing; it cannot stand in for a usable criterion.

**Lowering condition.** Remove optimization use when the quantity neither guides a change nor distinguishes eligible alternatives under the current preference. Also stop relying on it for optimization if a material proxy risk remains uncontrolled. Classify it as a guardrail or context only when it can support that use; otherwise retain the unresolved question and stop reliance on it. A missing scale or other binding can remain in a draft for repair. Keep a term as source vocabulary only when its project concern or use cannot be recovered. Use C.32.HCS for a missing family starting point and C.25 for a composite quality; measurement, evaluation, comparison and decision uses retain their own conditions.

#### C.32.ACS:4.4 - Improvement-cycle use

When a row is used inside an improvement cycle, add:

```text
ArchitectureCharacteristicImprovementRow@Project:
  projectWorkOccurrenceRef?: U.EntityRef constrained to U.Work
  architectureCriteriaProjectUseRelationRef?: U.RelationRef governed by the exact improvement-row-use or work-use pattern
  criteriaRowRef:
  rowClaimScopeRef: U.EntityRef referencing one U.ClaimScope
  selectedContextSliceRefs:
  modelUseStructureRef?:
  effectiveReferenceScheme:
  referencePlane?:
  qualificationOrEvaluationWindow?: when the criterion or its use depends on time
  useClass:
  currentArchitectureReadingRefOrQualitativeState:
  evalResultRefs?:
  intendedArchitectureChangeDirection?: where this row guides a change
  candidateSelectedStructureChangeRefs?:
  expectedGain?: for a proposed improvement
  protectedLosses:
  observedReadingAfterChange?:
  nextSynthesisTrigger?:
  stopContinueOrSourceReturnCondition:
```

The row prepares improvement work. It does not carry a claim outside its declared scale and use. A reading or other typed eval result over a declared row retains its result kind and conditions; another pattern may use it as source material for bounded claim reliance under A.10, improvement feedback, comparison input, selection input, or decision input only when that pattern for the next question is named by value. It does not become the characteristic, the declared architecture concern, the architecture choice, or the optimization direction.

