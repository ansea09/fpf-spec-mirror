---
chunk_kind: "child"
pattern_id: "G.5"
pattern_title: "Method-Family Registry, Dispatch and Selected-Set Result Declaration"
section_id: "G.5:0"
section_title: "Use this when"
source_path: "FPF-Spec.md"
output_path: "by_section/G.5/G.5__002_use-this-when.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "G.5 — Method-Family Registry, Dispatch and Selected-Set Result Declaration"
  - "G.5:0 — Use this when"
line_start: 160618
line_end: 160731
dependencies:
  - "A.19.SelectorMechanism"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.22"
  - "C.23"
  - "C.24"
  - "C.32.P2S"
  - "C.35"
  - "E.17"
  - "E.24.PUB"
  - "E.4.PFR"
  - "G.0"
  - "G.11"
  - "G.2"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.9-G.11"
  - "G.Core"
keywords:
  - "JointUseSet"
  - "RankedShortlist"
  - "SelectorOutcomeKind"
  - "Shortlist"
  - "ShortlistId"
  - "SpecialistHandoff"
  - "abstain/escalation result"
  - "are forbidden in registry"
  - "assurance"
  - "basis pins"
  - "dispatcher"
  - "eligibility"
  - "generator-family registry"
  - "in core registry and eligibility fields"
  - "method-family registry"
  - "no hidden scalar winner"
  - "or selector‑kernel obligations (E.5.*)"
  - "selected-set result declaration"
  - "set-result outcome"
  - "tool choices are outside the core"
---

### G.5:0 - Use this when
Start with what the recipient needs to find out or do. If at least one member is listed, try leaving it out of the proposed use. Check what the rule or agreement requires. Does it leave a choice, include every member in that use or require you to report the full list of eligible alternatives? If you only have a problem and need a method, [look for one](https://fpf.tools/E.11.FIND:4) or [develop one](https://fpf.tools/C.39:4) first. Use `G.5` to tell the recipient which candidates remain for later choice, which members are all included for one named use, or why selection stopped (§4.4b). Identify the members of any set returned. The criteria can leave just one candidate, or even none. The members may be method candidates or other identified objects, such as framework editions; the applicable branch below preserves that distinction. State the outcome kind, ordering status, applicable use, basis pins and next use. Give the details for that outcome (§4.4c). The declaration does not prove that any member improved, that work occurred, that a local choice has been made, or that the result is available to an audience.

Use `Shortlist` or `RankedShortlist` for alternatives retained for later choice. Use `JointUseSet` only when every named member is included for one bounded use. This joint-use branch consumes exact member identities under their own rules; it does not require `MethodRef`, a method-family registry row, or Method classification for framework editions or other non-Method values.

When an earlier choice or another current inclusion basis has fixed the members, use `G.5-6 DeclareSetResult`. Supply their exact refs, named use for `JointUseSet`, inclusion or selection conditions, ordering, next use and sufficient basis pins. Declaring the set neither registers method families nor runs `G.5-3 Select`. For a `JointUseSet` over non-Method members, it is the required branch (CC-G5.46).

For ordinary method-family dispatch, open `G.5` when two or more already admitted Methods are live under grounded selector rows for the same declared task and the current question is the selector-facing set result: which candidates remain admissible, whether the admitted comparison orders them, and whether the result must be a shortlist, narrowed handoff, abstention, or escalation. For one local choice among available options, first identify the chooser and apply the choice rule (C.11 §4.2). State what that rule warrants, including what remains open if it cannot settle a single choice. Reuse existing grounded method-family rows. Create a new reusable row only when the grouping itself must recur, carry family-level policy, be versioned, or be published. Use the crossing, evidence/reliance, assurance, stable public identity and publication branches when their conditions apply.

**What does a failed setting exclude?** Recover the unit of selection. If it is a particular configuration, apply the criterion to that configuration. If the Method admits other settings, determine which the task requires it to support. Failure of one can defeat a promise covering them all while leaving a usable choice. Where eligibility depends on what can be provided for this job, [find which settings and allocations work together](https://fpf.tools/C.39.MWP:4.4). Apply the selector's criteria with those grounds. Keep an unresolved qualification distinct from an exclusion.


For Method dispatch, resolve each exact A.3.1 Method and the row's independent grouping basis under S1 (§4.2). For generator dispatch, resolve each generator under its subject pattern and the row's grouping basis and signature under S1′. An unresolved member or grouping basis blocks its row. For actual selection, use S3 to recover the application and its bindings. Apply its Work-admission conditions when the account asserts dated Work or the receiving contract requires it. A result declaration alone establishes neither occurrence. S5 governs any separately needed result episteme, public identity and publication claim.



#### G.5:0.1 - What goes wrong if missed

- rival families are compared under silent comparator drift, hidden baseline changes, or unspoken crossing costs
- the selector hides its choice of a single winner even when only a partial order is admissible
- an upstream record in `C.11`, `C.19`, or `C.24` leaves the selector result implicit: downstream users cannot tell which upstream choice, pool treatment, or call plan or checkpoint result G.5 consumes or which set it declares
- a selector adopts an exploration, open-ended, or specialization policy for architectural convenience without declaring that choice

#### G.5:0.2 - What this buys

- one registry that keeps rival method families distinguishable and dispatchable
- one selector result form that uses the closed `SelectorOutcomeKind` rules in §4.4b and the closed `SetResultFamily` set when the result is set-shaped
- a trace with basis pins that DRR and SCR records can address, making the selection rationale recoverable
- one declared selector outcome with its kind, applicable public label, ordering, next use and basis pins. Give the members or keyed entries for a set, the named use for joint inclusion, the content of a handoff, or the condition for abstention or escalation.

Registry and dispatch remain the primary concern. A set declaration can communicate their outcome or identify already established members for downstream use. The declaration neither registers families nor dispatches them.

#### G.5:0.3 - First-minute questions

- Start with the work the grouping will serve. Check any request or prior decision. Identify which members, if any, are already fixed for this use and what establishes their inclusion.
- Check what each recipient may still decide under the applicable rule or agreement. Are the listed members alternatives for a later choice, or are all designated for one named use?
- Locate the comparisons that warrant putting one alternative ahead of another. Leave pairs unordered where no such comparison warrants a ranking.
- For a new selection apply the eligibility and evidence rules for the task (§4.2 S3). For an established set check the basis for its membership (§4.4b). For a promised menu or combination, try the choices the recipients can make together against the resources and time they share (§4.4b).
- Use §4.4c to state the result you can hand over. Compare what the recipient can recover with what §4.4c calls for in this outcome. Supply any omitted content already established. For a conclusion or choice still open, trace it back to the comparison, evidence or permission it needs.
- Does the current question additionally claim actual selection, composition, a relation between meanings, public identity or publication? Open only the applicable branch in §4.2.

#### G.5:0.4 - First output

State the outcome and next use under §4.4b. Use the quick card in §4.4c. When declaring an established set, identify the members and what settles their inclusion and ordering. If selecting, carry the actual inputs and audit basis of S3 (§4.2).

A prior C.11 choice, C.19 pool-policy result, C.24 call plan or checkpoint return or another governed inclusion basis can supply the inputs. G.5 states the resulting membership or handoff. Exact framework editions retain their own identities and use `G.5-6 DeclareSetResult`; E.4.PFR governs their dependency or compatibility claims. Add a stable public identity only when needed. For audience availability, use E.17's source-backed face and E.24.PUB's publication conditions through S5.

#### G.5:0.5 - Minimum ordinary slice and bounded non-use

**Situation.** The pump team has established which vibration reviews meet `PumpVibrationTriage-T1`. Its current `PumpTriageEligibility-E1` decision covers both rows below under the same reference scheme. Each Method can review the specified 24-hour series within 30 minutes. The decision retains both alternatives and supplies no preference. The planner needs the result of that decision. Use `G.5-6 DeclareSetResult`. To decide eligibility afresh under a CG-Frame, use S3 with the inputs of §4.4.


The existing rows identify the admitted A.3.1 Methods. The declaration cites those exact editions and the decision.

```text
GroundedCandidateRows = [
  { methodFamilyRowRef = <ThresholdTrendReview-local, R3>,
    MethodRef = [ThresholdTrendReviewMethod-E2],
    groupingBasis = PumpTriageCandidateGrouping-E1 },
  { methodFamilyRowRef = <SpectralResidualReview-local, R2>,
    MethodRef = [SpectralResidualReviewMethod-E1],
    groupingBasis = PumpTriageCandidateGrouping-E1 }
]

SelectorOutcome(

  selectorOutcomeKind = SetResultOutcome,
  setResultFamily = Shortlist,
  members = [<ThresholdTrendReview-local, R3>, <SpectralResidualReview-local, R2>],
  ordering = unordered,
  task = PumpVibrationTriage-T1,
  inclusionConditions = [24_hour_input, review_within_30_minutes],
  basisPins = [<ThresholdTrendReview-local, R3>,
               <SpectralResidualReview-local, R2>,
               PumpTriageEligibility-E1],
  auditRefs = [DRR-PumpTriage-01, SCR-PumpTriage-01],

  nextUse = maintenance_method_handoff

)
```

**What changes in practice.** The planner can recover the two alternatives and their conditions. Choosing between them still needs a criterion. If the input or deadline changes, recheck the decision for the changed task (S2–S3 for a new selection). Revise a registry row under S1 if its own basis changes.


**Near misses and non-use.** Do not use `G.5` merely because several names appear in one list.

- If the Method-dispatch candidates are only labels, descriptions, cards, or unresolved references, require A.3.1 and C.2.1 before dispatch.
- If the current question is one local choice among already available options, use `C.11`; if it is the policy for retaining or retiring live candidate lines, use `C.19`; use A.15.2 for intended work, `C.24` for planning tool or service calls once the action is fixed and the applicable A.15/A.6 patterns for actual Work and operation applications.
- If the current object is only a composition sketch, keep the S4 template; use B.1.5 only for a qualified composite Method and A.22 only for an independently selected Structure.
- Use `G.5` for a registry, dispatch, composition template, selection telemetry or result declaration (§4.4). A list of names alone needs none of these.
- For a relation between local senses, use F.9. Use A.10 for evidence relied on, B.3 for assurance, S1 or S1′ for a registry, F.17 for UTS identity and E.24.PUB for actual availability. A same-scheme declaration can use existing identities and the agreed membership directly.

#### G.5:0.6 - Reuse a local grouping, then register it publicly when needed

A handoff can name the retained alternatives using their existing rows. Define a grouping of its own when later selections need to reuse that membership or its selection basis. The pump team in §0.5 can hand over R3 and R2 as an unordered shortlist. For recurring triage runs it can define:

```text
MethodFamilyRowRef = <PumpReviewCandidates-local, R1>
MethodRef[] = [ThresholdTrendReviewMethod-E2, SpectralResidualReviewMethod-E1]
GroupingBasis = PumpTriageCandidateGrouping-E1
EligibilityBasis = PumpTriageEligibility-E1
TaskSignatureRef = PumpVibrationTriage-T1
ComparisonBasis = no admitted ordering; retain admissible alternatives unordered
```

The grouping criterion is “these admitted review Methods are candidates for pump vibration triage using the stated 24-hour input and 30-minute budget.” This project-local row fixes those exact members and basis; changed membership or a policy change affecting selection or the comparison basis makes R2 here. It requires neither a UTS row nor an AssuranceProfile when this ordinary use has no assurance gate. A later real gate still consumes its required evidence and follows its unknown/fail behavior.

If the team instead intends a stable public registry entry, its proposed public continuation can be `<PumpReviewCandidates, P1>`, linked by an explicit naming/continuity mapping to the local R1 grouping. P1 retains the same exact Method refs and grouping criterion, adds the typed `EligibilityStandardRef` for the pump task and an `AssuranceProfileRef` stating expectations for its declared uses, and satisfies UTS naming/publication requirements under S1 and CC‑G5.6. Registration is complete only when those public-contract obligations are met. For this P1 example, `PumpTriageEligibilityStandard-E1` states the two Methods' required 24-hour series and 30-minute budget, with unknown when a required input cannot be determined. `PumpTriageAssuranceProfile-E1` names the evidence expectations and failure behavior for the declared triage uses; `UTS-PumpReviewCandidates-P1` supplies the public name and continuity mapping to R1. P1 registration consumes these completed declarations and that UTS entry alongside the unchanged exact member/grouping basis. A missing one leaves public registration incomplete. The assurance profile supplies no B.3 result.

R1 itself completes through RegisterFamily with the six values shown above: neither AuthoringBase nor AuthoringMinimal is activated because this local grouping has no CG-Frame use. P1 adds the three public references just described and activates UTSWhenPublicIdsMinted. Now suppose a later G.5-3 Select use is governed by `PumpTriage-CG-E1`, whose MinimalEvidence clause requires a valid sensor calibration for the cited vibration series. Its CN/CG editions and frame pins are required. If the calibration input is missing, the evidence predicate is unknown and this example's gate rule returns abstain; neither successful local R1 registration nor completed public P1 registration makes that selection pass.

Making local R1 available to the project audience may itself be an E.24.PUB publication occurrence when that pattern's conditions obtain. Conversely, the intention or declaration of P1 establishes no availability. Neither branch creates a Method or an ontic family relation. Non-Method joint-use members continue through `DeclareSetResult` with their existing identities and inclusion basis.

