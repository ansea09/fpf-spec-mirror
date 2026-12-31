---
chunk_kind: "child"
pattern_id: "A.6.1"
pattern_title: "U.Mechanism - Reusable Law-Governed Operation Declaration"
section_id: "A.6.1:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.1/A.6.1__006_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.6.1 — U.Mechanism - Reusable Law-Governed Operation Declaration"
  - "A.6.1:5 — Archetypal Grounding"
line_start: 20872
line_end: 21002
dependencies:
  - "A.1"
  - "A.1.1"
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.19"
  - "A.2.6"
  - "A.22"
  - "A.22.CGUS"
  - "A.3.1"
  - "A.3.2"
  - "A.6.0"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "C.3"
  - "E.10"
  - "E.10.ARCH"
  - "E.20"
  - "E.24.PUB"
  - "F.18"
  - "F.9"
  - "G.11"
keywords:
  - "AdmissibilityConditions"
  - "LawSet"
  - "OperationAlgebra"
  - "U.Mechanism"
  - "application binding"
  - "operation application"
  - "operation declaration"
  - "realization"
---

### A.6.1:5 - Archetypal Grounding

#### A.6.1:5.1 - Physical modeling: thermal connector operations

A physical-modeling team repeatedly uses a thermal connector operation family. The mechanism episteme declares named temperature and heat-flow argument and result meanings with their ValueKinds, connection operations, equality and conservation laws, application identity and extent rules, and admission conditions for unit compatibility and steady-state conduction. Applicability names a `U.ClaimScope` over the modeled systems, the use interval, selected `CHR:ReferencePlane = conceptual` for these model-side connector claims, and the steady-state conduction condition; a component port is a modeled participant or locus, not a `CHR:ReferencePlane` value.

Take three ports at one ideal junction, with compatible units and positive flow into the junction. In the model the three temperatures must agree and the signed heat flows must sum to zero. With no other constraints and one temperature supplied, all three temperatures are determined. A flow of 12 W into the junction fixes the sum of the other two flows at −12 W. It leaves their split open. If the second flow is −5 W, the third must be −7 W. If the third is also fixed, at −8 W, no assignment fits. Return to the [result the operation has to supply](https://fpf.tools/A.6.1:4.2) before choosing a solver.

One equation-based model can realize that declaration for simulation use. Compare a second model against the same operations and junction laws even if its equations appear in another order or it uses another solver. The model remains distinct from the physical heater and pipe systems it represents. Solver Work, validation measurements and a connection diagram retain their own Work, measurement, evidence-use and representation relations.

For sizing at equilibrium, a steady heat balance can suffice. To predict how long warming will take, check whether the component descriptions include energy storage and whether initial conditions and inputs are available. Two bodies can have the same heat loss at the target temperature and store different amounts of energy on the way there. Which junction laws still apply during warm-up? An ideal junction with no storage may still satisfy both laws while the connected bodies store heat. Revise the steady-state restriction before using the declaration for that interval. What evidence would justify relying on the prediction? If that calls for a heating test on the assembly, compare the predicted and measured times under matching conditions.

#### A.6.1:5.2 - Clinical work: dose-adjustment operations

A clinical team declares a dose-adjustment mechanism over one common patient subject and one common dose-value domain. The headline fields and the heterogeneous operation positions connect as follows; every named ValueKind must already resolve under the effective reference scheme.

| Declaration locus | Filled value and connection |
|---|---|
| `SubjectKind` | `Patient`; required argument `patient` has `ValueKind = Patient` and identifies the patient for whom one calculation is proposed. |
| `RangedValueKind` | `DoseValue`; required argument `currentDose` has `ValueKind = DoseValue`, and the LawSet states the dose bounds and unit-preserving rules over that domain. |
| optional `ResultKind` | `DoseRange`; result `proposedDoseRange` has `ValueKind = DoseRange`. This field is present because the returned range is not one `DoseValue`. If the operation instead returned one `DoseValue`, omit the separate `ResultKind`; if several operations returned unrelated local kinds, keep those kinds in their own result declarations rather than forming a union. |
| other operation-local arguments | `drug : Drug`, `patientMass : MassValue`, and `renalFunction : RenalFunctionMeasure`; these ValueKinds constrain this operation but do not replace or widen the family-level subject and range. |

Admission conditions state which measurements and qualification intervals make one calculation admissible. Applicability names the patient-population `U.ClaimScope`, qualification interval, selected `CHR:ReferencePlane` (normally `world` for the patient-side use claim), and clinical conditions under which the declaration is used.

A claim-bearing clinical-protocol episteme is a `U.MethodDescription` only when it describes one admitted `U.Method` and satisfies A.3.2; its publication form and carrier remain separate.

One clinician's treatment occurrence is work only when the A.15.1 occurrence basis obtains. Laboratory measurement values may be bound as arguments of one admitted calculation application, while the measurement and evidence relations that warrant their use remain separate.

The dose-range result binding relates the application to the range it returned. A prescription and any materialized result episteme require their own governing claims.

Let `BridgeDoseTerms-7` be the obtaining F.9 Bridge between cells `WardDoseValueCell` and `ProtocolDoseValueCell` under its `BridgePredicateProfile`. The separate C.2.1 claim for reusing the protocol mechanism in the ward-to-protocol prescribing direction is negative because the use rule cannot meet the ward's zero tolerance for changing the dose unit or scale. That reuse stops before reliance ([§4.3](https://fpf.tools/A.6.1:4.3)).

Practical payoff: protocol presentation, one treatment occurrence, and the declared calculation laws can change independently.

#### A.6.1:5.3 - Manufacturing: fixture selection

A machining team declares a fixture-selection mechanism. Its operations filter candidate fixtures, compare admissible loading envelopes, and return a non-dominated candidate set. Laws preserve units and the partial order over constraints. The admission predicate evaluates true only when current workpiece geometry, machine envelope, and measurement qualification interval are available.

The machinist's setup method and the dated setup work remain separate. A fixture is a system. A selector implementation may realize the mechanism for a stated scope and interval.

**Positive realization in plain terms.** `FixtureSelectorRuntime-12-E3` realizes mechanism episteme `FixtureSelectionMechanism-E3` for `Cell7FixtureSelection-Q3` during `[2026-07-01T08:00Z, 2026-07-19T14:32Z)`. During that interval the independently identified runtime provided `filterCandidates`, `compareLoadingEnvelopes`, and `returnNonDominatedSet`. It admitted exactly the proposals satisfying the declared entry rule, checking current workpiece geometry, machine envelope and measurement qualification. Its results preserved the declared unit and constraint-partial-order laws.

| Realization position or test | Filled value |
|---|---|
| declared mechanism | `FixtureSelectionMechanism-E3 : U.Mechanism`, the mechanism episteme containing those operations, laws, admission conditions, and Applicability |
| realizing entity | `FixtureSelectorRuntime-12-E3 : U.System`; the runtime keeps its system kind |
| realization scope | `Cell7FixtureSelection-Q3 : U.ClaimScope`, covering fixture selection for machining cell 7 including proposals with expired measurement qualifications |
| realization predicate | the runtime provides all three declared operations, enforces `GeometryCurrent`, `MachineEnvelopeCurrent`, and `MeasurementQualificationCurrent` before an application is admitted, and preserves `UnitPreservationLaw` and `ConstraintPartialOrderLaw` in returned candidate sets |
| derived extent | the maximal continuous interval `[2026-07-01T08:00Z, 2026-07-19T14:32Z)` over which those facts obtain |

If a later claim needs this positive realization occurrence, its identity is `<FixtureSelectionMechanism-E3, FixtureSelectorRuntime-12-E3, Cell7FixtureSelection-Q3, [2026-07-01T08:00Z, 2026-07-19T14:32Z)>`. The interval is derived, not a fourth writable participant.

**Runtime contrast.** `FixtureSelectorRuntime-12-FastPath-E4 : U.System` exposes the same three operation names but accepts a loading-envelope comparison when `MeasurementQualificationCurrent` is false. It therefore bypasses one declared admission condition and does not realize `FixtureSelectionMechanism-E3` for that scope, even if its returned candidate set happens to match E3 in one run.

A missing audit-log segment for E3 instead reopens evidence and warrant under A.10. Without demonstrated cessation or bypass, that gap does not make the world-side realization predicate false or split its occurrence, although the project may have to withhold its positive assertion until warrant recovers. If the runtime ceased to realize the mechanism and later resumed, the second interval would belong to a new realization occurrence.

**Did the team compare every proposed fixture?** Suppose the cell needs to accommodate several load cases. Among otherwise eligible fixtures, one dominates another if it accommodates every case the other does and at least one more. The team requests every nondominated fixture among three eligible proposals. X covers cases a, b and c. Y covers b, c and d. Z covers a and b. The service reports X and Y.

X dominates Z. The same return would follow if the service received only X and Y. To establish whether the team compared Z, check which fixtures entered each comparison. The filter could have removed Z from an initial list of three. If a previous comparison of X and Z was available for reuse, did this calculation use it? Distinguish using that result again from comparing the fixtures again. A failed call might even have left the previous result on display. [Check the input and return bindings](https://fpf.tools/A.6.1:4.5.1).

Now suppose X becomes unavailable. Y and Z each cover a case the other cannot, so both belong on the revised front. Rerunning the calculation on the former result alone would lose Z. C.18 §4.4.1 shows which exclusions to reconsider. If the planning service displays only Y, the machinist can accept Y without ever seeing the choice between Y and Z. Who set that display rule? To learn who decided what to install, compare the instructions with what each participant saw and did.

**What if the selector defers comparison?** Suppose measurement qualification must hold when the selector compares loading envelopes. One selector checks qualification on submission, returns a request identifier and postpones comparison until the machinist asks for the result. Submit before expiry and ask after it, with no renewal. Proceeding on the original check fails [§4.6](https://fpf.tools/A.6.1:4.6). A selector that compares before expiry and later displays its answer meets this timing condition. Whether the result may still guide setup is a further question.

For n eligible fixtures, comparing every pair once takes n(n−1)/2 comparisons. Each fixture has n−1 partners and we counted each pair twice. At most two seconds per comparison means at most six seconds of sequential comparison for X, Y and Z, two for Y and Z. To promise completion before expiry allow for other work and waiting too. An unrestricted wait defeats the promise even for one pair ([§4.2](https://fpf.tools/A.6.1:4.2)).

**Which request can the machinist make?** A new service accepts one request naming two fixtures. At evaluation it omits unavailable ones and certifies all nondominated members of the remaining set. The machinist needs certification of the entire front for the three proposals and no other fixtures. Only X may be unavailable. Assume all other conditions for timely comparison hold. With X available only {X, Y} works. Without X only {Y, Z} works. No single pair works before the news arrives. If the machinist learns about X in time to submit and finish setup, choosing the pair then restores this use. The earlier three-fixture call remains unavailable ([§4.8](https://fpf.tools/A.6.1:4.8)).

**Is this an edition?** Suppose the team changes `FixtureSelectionMechanism-R1` to allow only a pair. The revised declaration `FixtureSelectionMechanism-R2` is another episteme. Suppose the continuity rule permits this change while requiring the same operation family, constraint order and interpretation of loading envelopes. Recover the source use and revision work. If all the rule’s conditions hold, `EpistemeEditionRelation(FixtureSelectionMechanism-R1, FixtureSelectionMechanism-R2)` lets G.11 follow the lineage. Keep earlier evaluations tied to R1. Test proposals and realizations against R2 on its own terms.

An independent `FixtureSelectionMechanism-Alt1` that fails the continuity rule can still serve the machinist who knows about X in time. Check its own admission rule and certification conditions. For an unresolved history, leave continuity open ([§4.11](https://fpf.tools/A.6.1:4.11)).

**Back to the declaration.** The team can replace the implementation while preserving the partial-order law. It can reject an implementation that bypasses admission even when the returned set looks right. Establishing coverage of the proposals in one run also requires the link from those proposals to the inputs used in that run.

#### A.6.1:5.4 - FPF scope and normalization declarations

A.2.6 scope operations and A.19 normalization operations may use the `U.Mechanism` declaration shape when their direct patterns need reusable operations, laws, admission conditions, and typed results. A.2.6 and A.19 retain their domain semantics. A.6.1 supplies the declaration and realization distinctions; it does not redefine scope or comparison.

Practical payoff: A.2.6 and A.19 remain the governing loci for scope and normalization meaning while reusing the mechanism declaration form.

#### A.6.1:5.5 - Publication operations

E.24.PUB may cite a mechanism declaration for operations that assemble, validate, and expose a publication package. The mechanism episteme declares those operations, laws, and admission conditions. The dated publication work, resulting publication use, information carrier, evidence, and currentness relations remain with their direct patterns.

Practical payoff: the declaration captures reusable publication-operation semantics while the released package and carrier retain their direct kinds.

#### A.6.1:5.6 - Reduced ordinary use

An engineer states, "this conversion is admitted only for values in the calibrated interval." No later claim reuses an operation family, compares declarations, identifies an actual application, or refers to a realization occurrence. The direct sentence and its governing characteristic and measurement patterns are enough. No mechanism episteme is opened.

#### A.6.1:5.7 - Recognition evaluation: Pump #37

An engineer calls Pump #37 a mechanism. The assembly is the candidate for recognition as a `U.System`. The reusable `U.Mechanism` declares the operation used for the evaluation. [What will a different evaluation use again?](https://fpf.tools/A.6.1:4.1) Here one bounded act applies the selected A.1 holon-recognition criterion to Pump #37, returning `true`, `false` or `unknown`.

For this replay, resolving `HolonRecognitionMechanism-E1_Ref` under its effective reference scheme returns mechanism episteme `HolonRecognitionMechanism-E1`; neither label nor suffix establishes an edition relation. That episteme has `SubjectKind = U.Entity`, `RangedValueKind = RecognitionJudgmentValue`, no separate `ResultKind`, and operation `recognizeAdmittedHolonCandidate`.

`RecognitionJudgmentValue` is one local finite `U.Kind` under C.3, used here as the operation's `RangedValueKind`; its membership rule admits exactly `true`, `false`, and `unknown`. It is an operation-local kind, not a public U-kind or universal claim-status algebra. Candidate facts, evidence status, episteme-currentness values, and receiving-work dispositions use their direct kinds. The argument and result rows are A.6.1 declarations, not A.6.5 SlotSpecs.

For this mechanism episteme, the declaration-local designation, cardinality, and binding predicates are:

| Member | ValueKind and designation rule | Cardinality | Declaration-local binding predicate |
|---|---|---:|---|
| `candidate` | `U.Entity`; a `U.EntityRef` must resolve to the entity | exactly one | `recognitionCandidateBound(P, E)` holds only when application `P` evaluates `E` as its candidate |
| `admittedHolonKind` | one already identified C.3 `U.Kind` value for an admitted holon kind, carried by value; that holon kind's direct pattern supplies any kind-specific condition | exactly one | `recognitionKindBound(P, K)` holds only when `P` evaluates the candidate against admitted kind `K` |
| `recognitionCriterion` | `U.Episteme`; a `U.EpistemeRef` must resolve to the selected criterion-bearing episteme | exactly one | `recognitionCriterionBound(P, C)` holds only when `P` applies the claims in `C` as its recognition criterion |
| `criterionParameter[constructionFacts]` | `U.Episteme` (the ValueKind of this separately declared `criterionParameter` argument); a `U.EpistemeRef` resolves to the candidate-facts episteme used by the evaluation | exactly one | `recognitionParameterBound(P, constructionFacts, V)` holds only when `P` uses `V` under that meaning |
| `criterionParameter[reidentificationRule]` | `U.Episteme` (the ValueKind of this separately declared `criterionParameter` argument); a `U.EpistemeRef` resolves to the reidentification-rule episteme used by the evaluation | exactly one | `recognitionParameterBound(P, reidentificationRule, V)` holds only when `P` uses `V` under that meaning |
| `interpretationBasis` | `U.Episteme`; a `U.EpistemeRef` must resolve to the selected basis episteme | exactly one | `recognitionBasisBound(P, B)` holds only when `P` uses `B` as its interpretation basis |
| `recognitionJudgment` | `RecognitionJudgmentValue`, carried by value | exactly one | `recognitionJudgmentReturned(P, J)` holds only when `P` returns `J` under this result meaning |

These predicate names are local to `HolonRecognitionMechanism-E1`; they do not admit public binding relation kinds. `Pump_37_Ref` can be type-correct without a binding: the candidate predicate is current only when the application uses its resolved referent under the `candidate` meaning. The same rule applies to each argument, and a result predicate is current only after the application returns that value.

For this mechanism episteme, `ApplicationPredicate(P)` holds only when bounded evaluation act `P` fixes exactly one value for every required argument above, applies `recognizeAdmittedHolonCandidate` from `HolonRecognitionMechanism-E1`, and returns exactly one `RecognitionJudgmentValue`. Its `ApplicationExtentRule` sets the maximal extent from the moment all required argument bindings are fixed and evaluation begins through the terminal judgment return.

Its `ApplicationIdentityRule` reidentifies one application by `<HolonRecognitionMechanism-E1, recognizeAdmittedHolonCandidate, independently grounded evaluation-act locus, maximal application extent>`. A later invocation is another application even with the same bound values. A trace token or reused work label can designate an act but cannot merge the two.

For the worked case, `Pump37RecognitionApplication-2026-07-21T100000Z` designates the evaluation act that began at 10:00:00 and returned at 10:00:04. It used `Pump_37_Ref -> Pump_37 : U.Entity`, admitted kind `U.System`, `A1-Holons-Criterion-E1_Ref`, `Pump37-Construction-Facts-E1_Ref`, `Pump37-Reidentification-Rule-E1_Ref`, and `Pump37-Interpretation-Basis-E1_Ref`. The six argument-binding predicates have maximal continuous extents from 10:00:00 through the terminal return.

Suppose the criterion here requires a particular fastening for the claimed assembly, with no other way to meet that condition. Unlike the full account in A.1 §5.1, the inputs to this evaluation establish the other conditions for recognising the assembly but leave both a qualifying and a disqualifying fastening possible. The bound values therefore determined neither satisfaction nor failure. The act returned `unknown`; the extent of `recognitionJudgmentReturned(Pump37RecognitionApplication-2026-07-21T100000Z, unknown)` is the terminal return event at 10:00:04 and does not begin earlier.

The evaluation record establishes that the application returned `unknown` at 10:00:04. To settle Pump #37’s classification for the required time, recover the fastening facts at that time and apply the recognition criterion. A work-admission decision can then use that result under its own rule.

If the project also claims dated classification Work, recover each performer under A.13 and establish Work admission under A.15.1. Use F.6 through the same obtaining A.13 assignment only when this claim or its receiving use needs precise assignment-bound attribution. Missing or failed F.6 alone leaves independently admitted Work intact; recheck an admission premise only when the same finding questions it.

The candidate application binding above can establish Pump #37's participation in the application; add a separate work-to-candidate or resource-use claim only when its declared predicate obtains, and add `workContinuityPolicyRef` only when an identity or segmentation question needs it.

Any materialized classification-assertion or evaluation-result episteme remains under C.2.1. Evidence and assurance support or warrant its claim content through their own relations, and G.11 tests edition currentness. The result binding relates this application to the judgment it returned. Work and episteme identity, evidence and warrant, world-side criterion satisfaction, and B.2 whole reidentification each remain independently governed.

The team can reuse the operation with a different candidate or evidence. An evaluation that lacks a decisive fact may return `unknown` even when a previous evaluation settled the question. Losing the record after an evaluation can instead leave the team unsure what it returned. In this example the first evaluation returned `unknown` at 10:00:04, whatever the team discovers later.

