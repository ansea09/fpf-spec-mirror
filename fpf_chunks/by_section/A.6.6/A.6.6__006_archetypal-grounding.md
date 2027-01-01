---
chunk_kind: "child"
pattern_id: "A.6.6"
pattern_title: "Base Declaration Discipline: Say What Something Depends On"
section_id: "A.6.6:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.6/A.6.6__006_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.6 — Base Declaration Discipline: Say What Something Depends On"
  - "A.6.6:5 — Archetypal Grounding"
line_start: 28967
line_end: 29016
dependencies:
  - "A.10"
  - "A.14"
  - "A.2.4"
  - "A.2.6"
  - "A.6.0"
  - "A.6.3"
  - "A.6.4"
  - "A.6.5"
  - "A.6.6"
  - "A.6.REL"
  - "A.7"
  - "C.2.1"
  - "C.3.3"
  - "E.10"
  - "E.18"
  - "E.24.UK"
  - "E.8"
  - "F.0.1"
  - "F.15"
  - "F.17"
  - "F.18"
  - "F.9"
keywords:
---

### A.6.6:5 - Archetypal Grounding

#### A.6.6:5.1 - System archetype: calibration to a standard

A lab instrument channel `TC‑17` is described as “anchored to ITS‑90”. Later, the reference standard is swapped, the phrase “still anchored” is kept, and the applicability window silently expands. Downstream work disagrees and nobody can reconstruct what changed.

Which reference was used? Match the channel and calibration event to the recorded comparison with a particular standard, including the range and conditions. For calibration in the sense of §11, check the uncertainties on both sides of the comparison and how it gives a rule for obtaining a measurement result from an indication. Suppose this establishes the following. `TC-17 was calibrated against CalStd-2025-09 on ITS-90 for rig R3 over 0–200 °C during the stated calibration interval.` Apply the rule in that scope. Stop if it answers the question. For an assertion edition used again, retain the same qualifications.

```
BD#Calib_TC17_v5 :=
〈 dependent    = ThermocoupleChannelRef(TC-17),
base         = StandardRef(CalStd-2025-09),
directRelationKind = calibratedTo,
assertionPolarity  = affirmative,
scope        = ClaimScope{rig=R3, scale=ITS-90, range=[0..200]°C},
gammaTime          = interval[2025-09-01, 2026-03-01] 〉
```

When a later decision relies on this assertion, identify the calibration-certificate episteme and its A.2.4 evidence-use relation to the assertion. Use A.10 when the decision needs a bounded-reliance judgment or the producing Work, operation result, carrier, provenance or currentness path. Distinguish changes by what changed:

* Replacing the standard in the lab leaves the earlier calibration unchanged. To claim calibration against the replacement, recover a comparison with it and the resulting calibration rule (§11). Establish the evidence use for the new assertion. If the receiver needs the change history, classify the change of base from the earlier assertion as **rebase** (§4.6). Keep the historical claim. The same scale preserves only a condition here. A separate claim whose base is the scale can retain that base. Check the evidence for the new calibration.
* Suppose the certificate too expires on 1 March. To use TC-17 in April, establish which calibration covers the new date. If the later use instead calls for 250 °C, look for evidence covering that temperature. Extending the dates keeps the original 0–200 °C range.
* Relation-kind change (“not calibration, just normalisation”) ⇒ **changeDirectRelationKind** is not an edit; mint a new assertion or declaration. Claim continuity with the prior episteme only when that history is needed and C.2.1:4.5's rule and case facts establish it.

#### A.6.6:5.2 - Episteme archetype: an evaluation result used as evidence

A report says that model M improved accuracy by 4%. The team points to `EvalRun-2025-10-12`, but that Work occurrence is neither the claim nor an evidence relation, and its log carrier does not become evidence merely by being attached.

First recover the accuracy measure, comparator, populations or conditions compared and whether 4% means a relative gain or four percentage points from the reported comparison. When the two rates are available, compare their difference in percentage points and, for a nonzero baseline, their difference divided by that baseline as a percentage. Allow for rounding. If both readings fit, find the intended convention or keep both open. If neither fits, check the figures and comparison basis. Without the meaning of the comparison, stop before relying on the 4% figure. Once that meaning is clear, even if the rates needed for an independent calculation are missing, identify the result episteme that states the measured comparison and the target claim about the 4% improvement. State the A.2.4 evidence-use relation between that episteme and claim, including the ClaimScope, polarity, window, and receiving use. If the decision also needs replayable source, carrier, provenance, currentness, or bounded-reliance information, use A.10 to cite the evaluation Work, its operation-result binding, the result episteme, the log carrier, and their independently obtaining direct relations.

Stop with the short evidence-use statement when it answers the question. No `validatedBy(claim, Work)` edge or scoped base-declaration record is required. If a project later needs a reusable evidence-relation declaration, that direct relation must first have its own participant meanings, predicate, applicability, and occurrence-identity rule.

#### A.6.6:5.3 - Structural archetype: constructive grounding of a model edge

Suppose the publication agreement applies B.3.5 to the assertion “A componentOf B”. The diagram records just the part, the whole and the edge. Different constructions can give that same edge. Without a rule or a link selecting the actual trace, the diagram alone leaves it open. A direct assertion of parthood can suffice for another use. Here the agreement also calls for the trace.

Follow the assertion about the edge to its `tv:groundedBy` link or search the assembly records for the stated part and whole. Check that the current trace describes their construction in the form required for this assertion (B.3.5 §4, S‑3). If the trace remains unavailable, retain that gap and stop the dependent assurance claim. For illustration, suppose `ComposeCAL#c17` is recovered and the case facts satisfy the grounding predicate for `Edge:componentOf#17`. Here `Edge:componentOf#17` names the assertion. Under B.3.5 link this assertion through `tv:groundedBy` to the current C.2.1 construction account (`sum` or `slice` as applicable) and declare `tv:validationMode=axiomatic`. A short statement can record the link. For a stable edition of the grounding assertion with its qualifiers, a publisher can use the following form.

```
BD#EdgeGrounding_ComponentOf_17 :=
〈 dependent    = WMEdgeRef(Edge:componentOf#17),
base         = TraceRef(Γ_m:ComposeCAL#c17),
directRelationKind = tv:groundedBy,
assertionPolarity  = affirmative,
scope        = ClaimScope{view=WMCardLite, system=S, line=L3},
gammaTime          = snapshot(2025-11-02) 〉
```

State any restriction on publication separately from the scope of the grounding claim. The printed trace reference names the intended constructor trace; its presence does not establish the trace or the grounding relation. If another use relies on the assertion that the grounding relation obtains, cite its evidence-use and provenance relations separately. This example shows why “grounding” must be disambiguated: here it is a declared constructive relation with an explicit base (trace).

