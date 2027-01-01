---
chunk_kind: "child"
pattern_id: "A.19.USCM"
pattern_title: "Scoring Mechanism"
section_id: "A.19.USCM:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.USCM/A.19.USCM__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.19.USCM — Scoring Mechanism"
  - "A.19.USCM:4 — Solution"
line_start: 44315
line_end: 44433
dependencies:
keywords:
  - "CG-Spec.MinimalEvidence"
  - "CSLC-lawful transforms"
  - "ScaleComplianceProfile (SCP)"
  - "ScoringMethodDescription"
  - "score profile"
  - "scoring"
  - "tri-state admissibility (pass\\"
---

### A.19.USCM:4 - Solution

For the evaluated bearer and intended comparison, recover the input profile, criteria, evidence and applicable editions (§4.1, Audit). Check `ScoreEligibility` against `CG-Spec.SCP`, CSLC and the effective evidence policy. Apply the declared `Score` rule on the admitted branch. Keep normalization explicit. Gate decisions, publication and telemetry remain separate.

Scoring-method semantics remain outside the suite core. To propose a rule, compare outcomes the recipient could get under the stated conditions. Apply any agreed rules for judging them. Where those rules leave the order open, trace what each outcome would enable or cost. If the use needs a trade-off, find whose preferences govern it. Show them the consequences and ask which they prefer and why if their priorities are unclear. Where no trade-off is justified, retain the separate dimensions. For a target on a scale with meaningful differences, try equal misses on opposite sides. If equal misses always cause the same loss and loss increases strictly with the size of the miss, try the absolute deviation from target, preferring smaller values. This represents the order of losses. To estimate their amounts or allow for different costs in the two directions, find the loss rule or leave those costs open and keep the direction explicit. Test the order even on changes that must occur together (A.17, A17-R7).

**Can we build scores for that order?** Suppose the possible profiles are finite and we know, for every pair, whether the first is at least as good as the second. Check that each is at least as good as itself and that the relation is transitive. Both properties are necessary for an exact representation by scores compared component by component. To see why they suffice, use each possible profile in turn as a benchmark. At design time give a profile a mark for each benchmark it meets or exceeds. If A is at least as good as B, transitivity gives A every mark B has. Conversely B has its own mark, so any profile with all B’s marks is at least as good as B. With an admissible table of these scores, look up one profile at a time. Compare the resulting vectors under the declared rule (A.19.CPM §4.2). If all pairs are comparable, the sets of marks are nested and the number of marks gives an ordinal score. An incomparable pair rules out an exact representation by ordinary numerical order on one score. A missing judgement leaves the premise open.

The selected `ScoringMethodDescription` supplies the rule; `G.2` packs can provide method choices, while wiring-only `GPatternExtension` modules cite the corresponding governing content and required pins.

#### A.19.USCM:4.1 - Operation declaration

`USCM.IntensionRef` cites the A.6.1 U.Mechanism declaration episteme here. The CHR score stage resolves to its local Score operation. Selecting a changed argument, scoring law or guard requires selecting that changed declaration explicitly; another realizer of the same declaration changes no suite member.

* **Scope note:** A.6.1 governs the operation and its argument/result bindings below. The planned baseline selects method and specification editions; independently declared receiving positions may use A.15.3 typed filling. Score returns a score profile, while eligibility and Audit retain their own meanings. GateDecision/GateLog remain outside this declaration.

* **IntensionHeader:** `id = USCM`, `version = 1.0.0`, `status = stable`.

* **IntensionRef:** `USCM.IntensionRef` (canonical target for the suite member named in `A.19.CHR:4.2`).

* **SignatureManifest (optional; importability):** if a USCM publication is intended to be imported/reused, it SHOULD publish a `SignatureManifest` (A.6.0:4.5 and A.6.1; A.6.0 checklist item 10 with `SM-1` through `SM-4`) consistent with `IntensionHeader`/`Imports`, exposing the stable SlotKind surface (including `ScoringMethodDescriptionSlot`) and any declared scalarization commitment.

* **Purpose:** **SCP‑first** scoring: produce score measures from admitted profiles without violating CSLC / scale lawfulness.

* **Imports:** `G.0 (CG‑Spec.SCP, CG‑Spec.MinimalEvidence)`, `A.18 (CSLC)`, `C.16 (measurement constitution and scale-lawful operations when measurement is claimed)`, `A.19.CN (comparability.mode + normalization routing)`, `A.19.CHR:4.2.1 (CHR SlotKind Lexicon)`.

* **SubjectBlock:**

  * **SubjectKind:** `ReadingContent`, supplied by the reading contents in InputProfileSlot; each retains its bearer, Characteristic and Scale.
  * **RangedValueKind:** `ReadingContent`; Score transforms the admitted profile under the selected method, and ScoreEligibility assesses that proposed transformation.
  * **SliceBasis:** any declared `U.ClaimScope`, selected `U.ContextSlice` members or qualification window that qualify the scoring result or its intended use.
  * **Input qualification:** scoring ranges over the admitted indicator or NCV profile for the evaluated bearer, criteria, comparison or reference basis and intended result use, under any scope, slice or window conditions required by that use; `CN-Spec.comparability` routes comparison and `CG-Spec.SCP` constrains the permitted scoring transformations.
  * Results are declared per operation: the score-measure profile and the eligibility judgment.

**Reading range.** `ReadingContent` and profile interpretation come from C.16:5.5.1. Resolve each component's subject, Characteristic, Scale, attribution and conditions before using its values. A content member can be conditional or insufficiently supported; this operation's eligibility and evidence rules still decide whether it may be used. Profiles retain the positions or contributor identities, ordering and multiplicity required by their declared basis. An independently materialized result episteme is distinct from the calculated Coordinate and the bound reading content.

**Operation-local argument and result declarations**

Each input meaning is declared separately for Score and ScoreEligibility. ByRef inputs resolve to the stated value and edition. Cardinalities shown are for Score.

ScoreEligibility may assess an incomplete proposal: each required input then has cardinality 0..1, and an absent value has no binding and triggers the corresponding missing-input rule.

| Direction | Local designator | Meaning and ValueKind | Designation; cardinality |
| --- | --- | --- | --- |
| Argument | InputProfileSlot | Admitted profile of ReadingContent components to score; each UINDM-derived value retains its basis position, Characteristic and Scale | ByValue; 1 profile |
| Argument | CNSpecSlot | CN-Spec used for the bearer, basis, intended use and comparability routing, including any scope/slices or qualification window required by that use | CNSpecRef; 1 |
| Argument | CGSpecSlot | CG-Spec supplying the SCP restrictions and default evidence requirement for this scoring use | CGSpecRef; 1 |
| Argument | ScoringMethodDescriptionSlot | ScoringMethodDescription supplying the selected Coordinate→Score rule, domain, codomain, Scale, polarity and use-required properties | ScoringMethodDescriptionRef; 1 |
| Argument | MinimalEvidenceSlot | MinimalEvidence override used in place of CGSpecSlot.MinimalEvidence | MinimalEvidenceRef; 0..1 |
| Score result | ScoreProfileSlot | Profile of ReadingContent components returned by the declared scoring rule | ByValue; 1 profile on completed admitted scoring, 0 on abstain or termination without a result |
| ScoreEligibility result | GuardDecision | Eligibility judgment under the predicates below: pass, degrade or abstain | ByValue; 1 on completed evaluation |

An argument's **bindingPredicate** holds when this Score or ScoreEligibility application uses the resolved value for that row's purpose: the profile supplies the operands, the method supplies the transformation, CN-Spec delimits its use and routing, and CG-Spec plus any override supplies its admission and evidence conditions. Mere inclusion in an Audit record is insufficient.

The ScoreProfileSlot **bindingPredicate** holds when that Score application returns the profile obtained by applying the bound method lawfully to those operands, with the declared scalar/vector cardinality. The guard's result binding holds when that ScoreEligibility application returns its evaluated judgment. Each binding follows A.6.1 identity and continuous extent within the application; the result begins to bind at return.

**SlotIndex (derived projection).** Project this table's local designators, ValueKinds, designation modes and cardinalities. Its historical Slot names permit CHR lookup and introduce no separate meanings; A.6.5 relation SlotSpecs do not govern these operation positions. A repeated Characteristic name alone cannot select a profile value whose basis position and Scale matter.

* **OperationAlgebra** (suite stage = `score`, per `A.19.CHR:4.5`; canonical stage‑op = `Score`):

  * `Score(InputProfileSlot, CNSpecSlot, CGSpecSlot, ScoringMethodDescriptionSlot, MinimalEvidenceSlot?) → ScoreProfileSlot`; the cited inputs supply the evaluated bearer and use qualifications.

**ApplicationPredicate.** Score obtains when a calculation applies the bound scoring method to the bound input profile under the CN-Spec/CG-Spec conditions. It proceeds on pass or on an explicitly permitted degrade branch and returns the lawful score profile; abstain starts no Score calculation. ScoreEligibility obtains when an evaluation assesses the proposal under the eligibility predicates and returns the corresponding judgment. A passing guard or a cached compatible profile does not establish a new Score calculation.

**ApplicationIdentityRule.** One application is one scoring calculation or eligibility evaluation at its calculation locus, from taking up the chosen operands/rules until return or termination. Reidentifying that same invocation preserves identity. A second invocation with identical profile, method, specifications, qualification point and output is a distinct application; changing those arguments for another calculation also makes another application. A record identifier designates an established invocation and cannot create it.

**ApplicationExtentRule.** Score extends from use of the input profile under the selected method to the return of its score profile or termination; ScoreEligibility extends from proposal assessment to judgment or termination. An unfinished invocation has an open extent and no unreturned result binding. The qualification point or input window identifies what is scored, not when the scoring occurs. Ordinary use of a scoring function does not by itself assert dated U.Work.



* **LawSet** (minimum; admissibility‑first, no hidden scalarization):

  1. **SCP+CSLC lawfulness:** any numeric transform used to produce `ScoreProfileSlot` MUST be admissible under `CGSpecSlot.SCP` and CSLC‑lawful (cites `G.0` + `A.18`).
  2. **ScoringMethod is explicit (no hidden defaults):** `Score` MUST cite `ScoringMethodDescriptionSlot` (with its edition resolved for this use and recorded in the P2W baseline when applicable; see `A.19.CHR:4.7.2`). Disclose the scoring method **𝒢** (Coordinate→Score), its domain, codomain, Scale, polarity and the properties required by the declared scoring use. Apply C.16 when measurement is claimed and enforce the SCP/CSLC restrictions. Boundedness or monotonicity is required only when the selected method or use requires it. USCM MUST NOT rely on an implicit default scoring method.
  3. **No implicit normalization:** `Score` MUST NOT silently perform UNM; if `CNSpecSlot.comparability` requires normalization‑based comparability, the normalization step MUST be explicit in choreography (Uses/pins), not hidden in `Score`.
  4. **Declare scalarization.** One `ScoreProfileSlot` binding can carry a vector. A scalar score requires one scalar component and a declared lawful transform. Preserve partial orders unless the use warrants an explicit reduction.
  5. **Unknown is not coerced:** unknown / insufficient evidence MUST NOT be mapped to `0`/`false`; use tri‑state guards and explicit failure behavior.

* **AdmissibilityConditions** (tri‑state guard; fail‑closed on missing admissibility/evidence):

  * `ScoreEligibility(InputProfileSlot, CNSpecSlot, CGSpecSlot, ScoringMethodDescriptionSlot, MinimalEvidenceSlot?) → GuardDecision ∈ {pass|degrade|abstain}`.
  * `pass` requires: (i) `CGSpecSlot.SCP` is present, (ii) the scoring method and edition are explicit, (iii) the input profile is admitted for the bearer and criteria, (iv) the cited specs apply to the comparison or reference basis and intended result use, including any required claim-scope, slice or window qualifications, (v) the evidence supporting the admitted profile passes the effective minimum, (vi) `CN-Spec.comparability` routing is satisfied, including explicit UNM when needed, and (vii) the declared transformation is defined on the input profile and satisfies the applicable SCP/CSLC restrictions.
  * If `MinimalEvidenceSlot` is absent, the guard MUST evaluate evidence against `CGSpecSlot.MinimalEvidence`, and MUST NOT return `pass` when evidence is missing/unknown.
  * If `ScoringMethodDescriptionSlot` is missing or unresolved or ambiguous under the selected use baseline, the guard MUST return `abstain` (fail‑closed), not “assume a default”.
  * `degrade` requires every non-evidence condition above and an effective failure policy that permits the stated degraded result when evidence is insufficient. `abstain` applies otherwise, including an undefined transformation or missing required input. A degrade policy supplies no undefined value.

* **Applicability:**

  * Score is intended to be used after indicatorization (when indicator profiles are used) and before comparison/selection.
  * Score is applicable only when admissibility/evidence surfaces are present via `CGSpecSlot` (fail-closed otherwise).
  * Score is applicable only when a scoring method is declared via `ScoringMethodDescriptionSlot` (edition-pinned when reproducibility matters). A “do nothing / identity scoring” intent (if needed) MUST still be declared as a scoring method description, not as an implicit default.

* **Relation boundary:** scoring creates no transfer relation. If the input profile or receiving use relies on an F.9 Bridge, kind relation, or plane relation, cite that obtaining relation, its direction and loss. Establish the bounded-use and reliance grounds required for that proposed use, and assess loss against its receiving rule and tolerance. Apply a numerical assurance penalty only when a named assurance use consumes it and an applicable B.3 domain model warrants it under its declared assumptions.

* **Γ_timePolicy:** when a temporal qualification is needed, `point` by default (no implicit “latest”).

* **PlaneRegime:** each admitted input and score keeps its declared reference plane; USCM introduces no plane crossing. When a conclusion depends on a relation between planes, cite that relation, its direction and loss, and keep the receiving use separate.

* **Audit:** Make the application basis below recoverable from the specifications, inputs, evidence and results used. For ScoreEligibility, identify missing or unresolved required inputs and policies, and apply the following requirements to the values supplied or resolved. Retain a separate record when the receiving use requires one.

  * MUST make recoverable: the evaluated bearer, input profile and its admission status; `CNSpecRef.edition`, `CGSpecRef.edition`, and `ScoringMethodDescriptionRef.edition`; criteria, comparison or reference basis and intended result use; and any claim scope, selected slices or qualification window that qualify that use.
  * MUST make recoverable the evidence refs used for input admission or the `ScoreEligibility` evaluation.
  * MUST make the **effective evidence policy** recoverable:
    * if `MinimalEvidenceSlot?` is present → identify `MinimalEvidenceRef` as effective;
    * otherwise → identify `CGSpecSlot.MinimalEvidence` as effective.
  * SHOULD make recoverable the realized `GuardDecision` for `ScoreEligibility`, and (when `degrade`/`abstain`) the referenced failure behavior / downstream handling policy id (e.g., SoS-LOG branch id) when such a policy is in scope.
  * SHOULD make recoverable: a stable description of `ScoreProfileSlot`; any F.9 Bridge, kind relation, or plane relation only when the score or receiving use relies on it; and, when normalization-based comparability was required, the upstream UNM ref or pin.

#### A.19.USCM:4.2 - Interpretation notes — informative

* **Selected-input basis.** Consume the UINDM S and space declaration when an indicator profile is used. Before reusing scores, identify the comparison or choice now required and the evidence it calls for. Hold the scores fixed. Work back through the scoring rule and any earlier selection or conversion. Which sets of original observations could have produced those scores? If none fit, recheck the inputs and rules. For a choice, first check which options would work in each case. A possible case with no feasible option defeats a guarantee over that range. Check whether the case can arise here. If it occurs, the available options cannot meet the task. If one workable option now suffices, look for one that works in every case the chooser still cannot distinguish. If the recipient needs all eligible options, compare the full sets instead (A.19.SelectorMechanism §5.3). If the required comparison or set can differ, or each case permits a choice but none works in all cases, [look for the missing distinction](https://fpf.tools/A.19.CN:4.1). Obtain any missing evidence the use requires even when the result is unchanged. Check which position and Scale the rule accepts. The same Characteristic may occur at several positions (A.19.UINDM §5.4). After a basis change, resolve the selected positions and find out again which inputs the scoring method uses. Keep any projection in the original basis order.

* **A score profile retains its component meanings.** `ScoreProfileSlot` is a declared profile of `ReadingContent` components, with each component's score Characteristic and Scale recoverable. An ordered vector rendering retains the correspondence between positions and those components. Several score dimensions are different from uncertainty expressed by an interval or set for one component. A scalar score, or an interval-valued result, requires its own declared meaning and admissible operations. For an input known only to lie in `[L,U]`, a nondecreasing score `g` defined throughout that interval lies in `[g(L),g(U)]`. Returning that bound requires a method that accepts the available input and permits such a result. Check its use in the receiving comparison separately (§5.2).

* **Who orders the results?** Use CPM and SelectorMechanism for comparison and selection. Make any fold explicit in ULSAM. A score alone supplies no decision.
* **ScoringMethod is explicit (no hidden defaults).** USCM requires `ScoringMethodDescriptionSlot` with its selected edition. A formal A.3.2 U.MethodDescription claim requires an independently admitted A.3.1 Method as EntityOfConcern and substantive content about that Method as a way of doing. This keeps “how we score” evolvable (wired via method packs) without making it implicit or accidental.
* **Check what reached the scorer.** Recover any required upstream UNM result and the effective evidence policy under §4.1. Follow its failure rule.
* **Check what changed.** A changed bearer, scope, method, basis or use needs a new eligibility decision (§7 item 9). By itself it establishes no crossing. Use §4.1 for the actual relation and loss.

