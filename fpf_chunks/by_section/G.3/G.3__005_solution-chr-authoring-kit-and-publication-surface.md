---
chunk_kind: "child"
pattern_id: "G.3"
pattern_title: "CHR Authoring for a CG‑Frame: Characteristics, Scales, Levels, Coordinates"
section_id: "G.3:4"
section_title: "Solution — CHR authoring kit and publication surface"
source_path: "FPF-Spec.md"
output_path: "by_section/G.3/G.3__005_solution-chr-authoring-kit-and-publication-surface.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.3 — CHR Authoring for a CG‑Frame: Characteristics, Scales, Levels, Coordinates"
  - "G.3:4 — Solution — CHR authoring kit and publication surface"
line_start: 158434
line_end: 158758
dependencies:
  - "A.10"
  - "A.15.2"
  - "A.15.3"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.CHR"
  - "B.3"
  - "B.3.4"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "E.10"
  - "E.5.1"
  - "E.5.3"
  - "F.0.1"
  - "F.1"
  - "F.17"
  - "F.18"
  - "F.9"
  - "G.0"
  - "G.1"
  - "G.10"
  - "G.11"
  - "G.2"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.Core"
keywords:
  - "CHR Pack@CG-Frame"
  - "CHR authoring"
  - "CSLC lawfulness"
  - "RSCRTriggerKindId"
  - "ReferencePlane"
  - "characteristics"
  - "coordinates"
  - "edition pins"
  - "levels"
  - "scales"
  - "typed measurement"
  - "Φ/CL policy pins"
---

### G.3:4 - Solution — CHR authoring kit and publication surface

#### G.3:4.1 - G.Core linkage (normative)

**Builds on:** `G.Core` (Part‑G core invariants; citation/delegation hub)

**GCoreLinkageManifest (normative).**

```text
GCoreLinkageManifest := ⟨
CoreConformanceProfileIds := {
GCoreConformanceProfileId.PartG.AuthoringBase,
GCoreConformanceProfileId.PartG.TriStateGuard,
GCoreConformanceProfileId.PartG.UTSWhenPublicIdsMinted
},
CorePinSetIds := {
GCorePinSetId.PartG.AuthoringMinimal,
GCorePinSetId.PartG.CrossingVisibilityPins
},

// Pins strengthened for CHR authoring (delta over PinSets)
CorePinsRequired := {
// NOTE: the frame pin inherited from `GCorePinSetId.PartG.AuthoringMinimal` denotes only the exact
// declared CG-frame, which is the framing episteme here; it supplies no universal setting, scope, or reuse authority.
// Identify each measured bearer as the `entityOfConcern`. Inherit `CNSpecRef.edition` and `CGSpecRef.edition` when the kit or receiving use requires them. Each card adds its use-specific pins.
UTSRowId[],                      // required: CHR terms are public ids (Name Cards plus public-id continuity records)
PathId[]?/PathSliceId[]?,        // when G.6 paths are used or required by the receiving contract
ReferencePlane,                  // required: definitional claims are plane-scoped
Φ/Ψ/Φ_plane policy-ids?,         // when the applied loss/assurance model uses them or an applicable rule for the receiving use requires them (G.Core:4.2.3)
ΓFoldRef.edition?                // iff an explicit Γ-fold artefact is pinned (use the DefaultId only in the case below)
// NOTE: method-/discipline-specific pins (e.g., DescriptorMapRef/DistanceDefRef/DHCMethodRef/InsertionPolicyRef)
// are declared only inside Extensions (e.g., `G.3:Ext.QD_OEE_Wiring`) to keep core linkage universal.
},

// consumed iff any published `CHR.AggregationSpec` relies on default Γ-fold (no explicit override pinned)
DefaultsConsumed := { DefaultId.GammaFoldForR_eff },

RSCRTriggerKindIds := {
RSCRTriggerKindId.EvidenceSurfaceEdit,
RSCRTriggerKindId.TokenizationOrNameChange,
RSCRTriggerKindId.CrossingBundleEdit,
RSCRTriggerKindId.ReferencePlaneEdit,
RSCRTriggerKindId.EditionPinChange,
RSCRTriggerKindId.PolicyPinChange,
RSCRTriggerKindId.DefaultGoverningDefinitionChange,
RSCRTriggerKindId.FreshnessOrDecayEvent,
RSCRTriggerKindId.LegalitySurfaceEdit,
RSCRTriggerKindId.BaselineBindingEdit
}
⟩
```

*Apply `G.Core:4.2` for conformance profiles, pins, nil-elision and expansion. The manifest names the applicable trigger kinds (`G.Core:4.3`) and uses `G.Core:4.4` to locate the governing definition of each default it consumes.*

#### G.3:4.2 - Output surface: `CHR Pack@CG‑Frame` (normative)

`CHR Pack@CG‑Frame` is the CHR kit payload that downstream patterns cite and pin. Its CN/CG references identify the governing specifications.

**Minimum exported objects (kit surface):**

* `CHR.Characteristic[]`
* `CHR.Scale[]`
* `CHR.Level[]` *(when the scale type requires explicit level sets / order structure)*
* `CHR.Coordinate[]` *(encodings + legality annotations; never an implicit “upgrade” of measurement structure)*
* `CHR.Guards` *(guard macro surface; semantics governed by cited definitions; see `G.Core` and `A.18`)*
* `CHR.LegalityMatrix` *(admissible operations per scale type / unit / polarity regimes)*
* `CHR.AggregationSpecs` *(when published, with typed aggregators or comparators, proof references and applicable editions, §4.3 S7)*
* `UTS` publication bundle: Name Cards with designations under F.17/F.18, public-id continuity notes, and (when applicable) bridge and loss notes
* RSCR artefacts: `RSCRTestId[]`, worked checks, any illustrative examples and their source/proof/measurement provenance, with applicable plane, path and policy pins

**Mandatory provenance pins (conceptual, notation‑independent):**

* `ReferencePlane`
* source/carrier references for worked examples and tests, including `PathId/PathSliceId` when G.6 is used or a receiving contract requires them
* R-anchors to the supporting evidence under A.10. For evidence tagged under KD-CAL, retain its lane under `C.2.2:4.6`. Use G.6 paths when shared path citation or the receiving contract requires them.
* policy pins used by crossings or plane moves (when exercised)
* edition pins for any referenced method or metric definitions that affect interpretation

#### G.3:4.3 - CHR authoring chassis (S1–S8)

**S1 — Charter the measurement scope (scope anchor).**
If the needed characteristics are not established, use `A.19.ECS:4.2` to derive them from the receiving use and consequential success/failure cases. `G.0:4.5.1` connects that construction to the frame’s comparison and evidence requirements.

**What should count as one observation?** Trace one request, attempt or exposure from the point at which it qualifies for the measurement. Follow it even if no one can yet judge the result. Check when the result can be judged. Match the events to the same occasion under the counting rule, even if one order produces several attempts or one operation serves several orders. Trace who or what would record it and how, including a possible interruption or retry. This can reveal both missing occasions and duplicate records. Recover the population from the work, the period and the inclusion rule. For a time to completion, trace the interval from the required start to readiness, including waits and allowing for overlap. For total staff time, add the time each person spent on the work. Count that time once even when their work serves several requests. Changing the time unit leaves both questions intact. [Derive what to observe](https://fpf.tools/C.16:5.3.1) for the chosen quantity.

Identify the exact declared CG-frame (the framing episteme). For this CHR work, state the bearer or bearers and identify each as an `entityOfConcern`. Also state the scope, any applicable qualification and evaluation windows, `ReferencePlane`, evidence basis, intended downstream use, currentness conditions relevant to that use, and any contested expression whose reuse may require an actual `F.9` relation. Output a design-time `MeasurementCharter` and `KindMap`.
When the receiving use depends on currentness, apply B.3.4 to the exact claim and use. Retain any binding calibration, regulatory or qualification window; use `G.3:Ext.DecayWiring` when pinning a currentness or decay model or policy.
If evidence-lane tags are used, declare the lane regime and its meanings here so downstream evidence discipline can remain lane-pure. `B.3` and `B.3.3` govern the assurance claim, receiving use and selected contributions; `C.2.2:4.6` defines the KD-CAL `TA`/`VA`/`LA` lanes when that regime is selected. Evidence-path representation and audit remain governed by `G.6`; this pattern records wiring.
**Lane docking (wiring‑only; normative).**
If `EvidenceLanes` are used, the charter MUST:
* enumerate the lane tags used and cite the definitions of the selected regime, plus the upstream provenance for their use when available (e.g., `SoTAPaletteDescriptionId` via `G.3:Ext.SoTAPackInputs`);
* expose any lane‑dependent tolerances / proof requirements via explicit pins (policy‑id and/or edition‑pinned refs), not prose;
* treat lane tags as provenance metadata (not Contexts): they MUST NOT be “bridged away” or silently mixed;
* for a cross-lane comparison or aggregation, cite the governing policy that permits this use (typically `G.4`) and the grounds for the operation on these measurements. Retain G.6 paths when used or required.

*If a crossing applies, use `G.Core` for its crossing rules and penalty routing.*

**S2 — Mint or reuse terms (UTS‑first).**
For each candidate characteristic, scale, level, or coordinate term: attempt reuse; otherwise mint via UTS Name Cards under F.17/F.18, with public-id continuity notes. When importing a term across contexts, identify its source-local meaning and the correspondence the receiving use relies on. Cite any required bridge and loss account.

**S3 — Define `CharacteristicCard` (the per-characteristic publication unit).**
A CharacteristicCard is the minimum unit CHR publishes for downstream legality. It SHOULD include (field names are indicative; semantics governed by cited definitions):

```text
CharacteristicCard := ⟨
  UTSRowId,
  CharacteristicRef.edition,
  entityOfConcern,
  ClaimScope,
  ApplicableSliceRef[],
  QualificationWindow?,
  EvaluationWindow?,
  MeasurementMethodRef.edition?,
  MeasurementModelRef.edition?,
  EvidenceRef[],
  IntendedDownstreamUse,
  ReferencePlane,
  ObjectKind,
  Intent,
  Definition (typed),
  ObservableOf := ⟨instrument or determination protocol (cite its source or carrier under A.10), uncertainty treatment when it affects interpretation or use, temporal basis when consumed by the definition or receiving use⟩,
  EvidenceLanes? (tags under the declared regime; supporting evidence refs; G.6 paths when used; cross-lane use under its cited acceptance/evidence policy),
  ScaleRef.edition,
  Polarity ∈ {↑, ↓, ⊥},
  Domain/Range,
  UnitSet,
  Bounds / zero semantics (as applicable),
  CurrentnessBasis? (for a use that depends on currentness; applicable window or decay model/policy under B.3.4),
  Missingness semantics (typed; include a classification/mapping when non‑trivial; downstream tri‑state handling is per G.Core),
  Stability/Reliability notes,
  RoleDecls? := RoleDecl[] (wiring‑only; each role declaration names its governing pattern + required pins; see `G.3:4.5`),
  QD.Role? ∈ {Q, D, QD-score} (interop alias for `RoleDecl` with `GoverningPatternId = C.18`; see `G.3:Ext.QD_OEE_Wiring`),
  Worked checks or references to shared checks, with illustrations as needed (source/proof/measurement anchors; G.6 paths and lane tags when applicable)
⟩
```

Actual C.16 measurement results retain the time stance, measurement Work and interpretation basis required by C.16:5.2–5.5.

`Polarity` gives the preferred direction for `IntendedDownstreamUse`: ↑ means higher-is-better, ↓ lower-is-better, and ⊥ no preferred direction assigned. Use ⊥ for a descriptive measurement. For a target, a range or another preference with no single direction, cite the rule for judging a value in that use (the evaluation predicate) and the Method for applying it. Keep acceptance thresholds in G.4 (CC‑G3‑12); the Scale retains its measurement meaning under A.17/A.18.

Where `RoleDecl := ⟨ roleLabel, GoverningPatternId, EditionPins?, PolicyPins? ⟩` (wiring-only; the value of `GoverningPatternId` names the FPF pattern that governs the role declaration semantics).

Rules (CHR‑governed intent, semantics governed by cited definitions where indicated):

* Scale/unit/polarity legality obligations cite MM‑CHR governing definitions (`A.18` and `C.16`) and must be *checkable* by downstream patterns.
* Missingness must be typed so downstream can apply tri‑state outcomes without silent coercion (tri‑state semantics are governed by `G.Core`).
* When recording `EvidenceLanes`, use the lane tags defined by the selected regime. Cite `G.6` for evidence-path audits and the governing acceptance or evidence policy (typically `G.4`) for any permitted cross-lane use.
* If `RoleDecls` are used, each declaration MUST cite the FPF pattern that governs the declaration, for example `C.18` or `C.19`, and surface the edition and policy pins required by that governing pattern; CHR does not define role semantics locally.
* **Role docking (normative, wiring-only):** if any `RoleDecl` is present with `GoverningPatternId = X`,
  then `G.3` MUST include (or explicitly cite) a corresponding `GPatternExtension` block whose governing definition is `X`
  (or whose `Uses` includes `X`) and that surfaces the required pins for that role family. Otherwise the role
  declaration is non-conformant (it is an undocked semantic fragment).
* **Freshness docking (normative, wiring-only):** if a characteristic’s freshness/half-life is defined via a named
  decay model or policy, the relevant policy or reference MUST be pinned and cited through `B.3.4`
  via `G.3:Ext.DecayWiring`.
* If a characteristic is intended to be *promoted into* `CG‑Spec`, the linkage is explicit and edition‑pinned (wiring lives in an Extension; semantics governed by `G.0`).

**S4 — Define `ScaleCard` and `LevelCard` (lawful measurement).**
Publish the scale type and admissible transforms, plus levels or orders when applicable. Take a comparison someone will actually make. Re-express the readings in another allowed code or unit and convert each threshold on the scale of what it limits. Try to reverse the comparison. One reversal defeats a claim that the scale alone settles the order. To establish such a claim, work out the comparison for an arbitrary allowed change (A.18 §4.2 and S5 below). Cite the MM‑CHR definitions that justify those operations for the frame’s characteristics.

Represent the distinctions needed by the measurement. A scale type may be combined with counting, exposure or cyclic constraints:

* **Nominal / categorical:** equality + counting; transforms are permutations.
* **Ordinal:** use a strictly increasing recoding of totally ordered grades. For a partial order also respect incomparability. Only the order, including ties, is given. Differences between codes alone cannot measure the gaps between grades.
* **Interval:** differences are meaningful. Under x′ = ax + b with a > 0 a difference and its limit scale by a alone. Ratios of differences with nonzero denominator persist. Justify a mean separately.
* **Ratio:** changing the common unit by a positive factor preserves ratios with nonzero denominator. Check units for products and sums. For sums establish additivity and account for overlap.
* **Counts and rates:** define what counts and the exposure or time base. Convert to comparable units. Divide only by positive exposure. Combine counts and exposure on the same basis before computing a pooled rate.

  **Could a change of mix explain a change of rate?** Divide the exposure into disjoint groups covering the population. Each group contributes its rate times its exposure to the total count. Dividing by total exposure gives a sum of group rates weighted by their shares of exposure. Keep the rates fixed and change the shares. Moving a share `s` from group A to group B changes the total rate by `s × (rate B − rate A)`. To compare rates at a common mix, apply the same agreed shares to both sets of group rates. Establish that each rate applies at that mix before predicting the effect of changing the work. Use the actual mix for the rate experienced across the whole population. A group with no observed exposure supplies no rate. It contributes nothing at zero target share. At a positive target share, bound its contribution using any justified limits on the rate. Check whether the comparison holds throughout the remaining possibilities (for proportions, see Library.Reference §1.1.9). If several rates or shares are uncertain, keep their joint constraints, including that the shares sum to one.
* **Cyclic:** state the period and principal interval. Recover from the use whether the direction matters and whether complete turns count. For two readings in the same half-open principal interval and a forward move of less than one turn, subtract the start from the finish and add one period if the difference is negative. To measure a reverse move of less than one turn, exchange the readings and use the same calculation for its length. For shortest separation take the smaller of the forward distance and its complement to one period. The end readings alone leave any extra turns unknown.

**S5 — Define `CoordinatePolicy` (encodings without hidden cardinalization).**
First identify the relation the practitioner can establish in the work. Trace how the measurement represents it and how a program encodes that value. If distinct objects have the same reading, identify what the observation still lets you distinguish about them. Distinct identifiers alone cannot restore a distinction the measurement lost. To use their order, establish how they were assigned. When a numeric encoding or embedding is used for convenience or tooling, CHR MUST publish the following information.

* Which relations the encoding lets a user recover and under what changes (the invariants), such as order alone, ratios, neighbourhoods in a topology or the cyclic order across the end of a period.
* Which operations the user cannot justify with these codes.
* Which proof the user must supply to justify stronger claims about the scale and where to check it.

Use the codes only for operations justified by those relations. A claim to stronger measurement structure needs the proof specified by the governing MM‑CHR definitions.

**Can we still compare two groups on an ordinal scale?** Take two nonempty groups graded by the same rule on a finite, totally ordered scale. Suppose any common strictly increasing numerical coding is allowed. At each grade above the lowest, compare the fractions of each group reaching at least that grade. If A’s fraction is never smaller and is larger for at least one mark, A has the higher mean code under every allowed coding. This is first-order stochastic dominance. If all fractions agree, the distributions agree. If the leads change sides, the ranking by mean code depends on the coding.

**Why these counts suffice.** Give every graded item the lowest code to start with. At each step up, add the gap between successive codes to the running value for every item that reached that step. In the mean this contributes the gap times the fraction of items that reached it. Every gap is positive. This proves the first comparison. Where the leads change sides, keep the other gaps fixed and increase the gap at a mark favouring A until A leads overall. Do the same from the original coding at a mark favouring B. Both rankings are possible. With further restrictions on the gaps, use only the permitted changes. None of these comparisons measures the size of a quality difference. To report this ordinal comparison, give the fractions reaching the marks and the ordering they support. Here we varied hypothetical codes to find out whether the order can change. To report an actual score, establish a scoring rule with its own grounds (A.18 §4.2, E.17 CC-MVPK-4).

**S6 — Publish legality + guard surfaces (Guard Macros + LegalityMatrix).**
CHR publishes a `CHR.LegalityMatrix` and a `CHR.Guards` surface that downstream operators can reference.

Authors may give a guard macro a convenient name. Its definition MUST cite the governing rule for the check. The examples pair illustrative macro names with their governing sources:

* `CSLC_PROOF_REQUIRED(x)` (MM‑CHR legality governing definitions: `A.18/C.16`)
* `UNKNOWN_TRI_STATE(x)` (tri‑state semantics governed by `G.Core`)
* `UNIT_CHECK(x)` (MM‑CHR legality governing definitions)
* `RETURN_SET_FOR_PARTIAL_ORDERS()` follows CC‑GCORE‑SET‑1. For A.19.CPM, retain the returned set of relation or poset tokens. A frontier under C.18:4.4 requires applying dominance to the stated candidate domain. A G.5 selection has its own outcome.
* `METRIC_EDITION_REF(...)` (edition‑pin discipline governed by `G.Core`; metric semantics governed by `C.18`/`C.21` as applicable)

**S7 — Publish `AggregationSpecs` (typed, admissible, reproducible).**
CHR may publish typed aggregation/comparison specs whose admissibility follows from their declared scales, constraints and proof basis, for use by `G.4` and `G.5`. When deriving a characteristic of the whole from measurements of its parts, show that they concern compatible conditions and resolve overlap, justify any addition and identify the joint dependency or bound supporting the aggregate (G.0:4.5.1). A direct measurement of the whole can supply the characteristic on its own measurement basis. For any published spec:

* The legality regime is explicit (scale/unit/polarity constraints + required proof hooks).
* If a contributor folding policy (Γ‑fold) is used and not explicitly overridden, cite `DefaultId.GammaFoldForR_eff` through `G.Core.DefaultGoverningDefinitionIndex`; do not restate the default here.
* If method‑role declarations imply metric‑driven comparisons (e.g., QD roles), the relevant edition/policy pins are surfaced (wiring lives in an Extension; semantics governed by the referenced patterns).

**S8 — Publish, test, and evolve (UTS + RSCR readiness).**
Publish the CHR pack and associated Name Cards to UTS. Attach:

* RSCR tests that check legality and guard coverage and reject illegal ops,
* worked checks and any illustrative examples with recoverable source, proof or measurement grounds; G.6 paths when used or required,
* applicable currentness and refresh conditions, plus deprecations with lexical continuity.

The pack supplies tests, their worked checks, any illustrations and refresh conditions to the RSCR loop. `G.11` governs its orchestration.

#### G.3:4.4 - Interfaces (normative)

| Interface                           | Consumes                                          | Produces                                                         |
| ----------------------------------- | ------------------------------------------------- | ---------------------------------------------------------------- |
| **G.3-1 Charter_CHR** | exact declared CG-frame (the framing episteme), bearer or bearers identified as EntitiesOfConcern, scope and applicable windows, `ReferencePlane`, evidence basis, intended downstream use, and SoTA inputs (`G.2`) | `MeasurementCharter`, `KindMap` |
| **G.3-2 MintOrReuse_Terms** | candidate characteristic, scale, level, or coordinate expressions; their effective scheme, source-local sense, and intended CHR use; UTS registry | reused or minted ids and Name Cards where public ids are needed; exact `F.17` cell refs and `F.9` relation refs only when an actual relation between local meanings is required for the stated reuse and obtains |
| **G.3‑3 Define_Characteristic**     | `MeasurementCharter`, candidate semantics         | `CHR.Characteristic[]` (CharacteristicCards)                     |
| **G.3‑4 Define_ScaleLevel**         | CharacteristicCard + MM‑CHR rules                 | `CHR.Scale[]`, `CHR.Level[]`                                     |
| **G.3‑5 Define_CoordinatePolicy**   | Scale/Level + use‑case constraints                | `CHR.Coordinate[]` + legality annotations                        |
| **G.3‑6 Publish_GuardsAndLegality** | Scale/Level/Coordinate set                        | `CHR.Guards`, `CHR.LegalityMatrix`                               |
| **G.3‑7 Publish_AggregationSpecs**  | CHR set + legality hooks + (optional) metric refs | `CHR.AggregationSpecs` (+ proofs/refs + pins)                    |
| **G.3‑8 Publish_CHRPack**           | all CHR artefacts + tests, worked checks and any illustrations                | `CHR Pack@CG‑Frame` + UTS rows + RSCR tests                      |

#### G.3:4.5 - Extensions (pattern‑scoped; non‑core)

All blocks below are `GPatternExtension` modules (PatternScopeId-scoped; **not** new PatternIds). They store wiring only and cite governing patterns.

**GPatternExtension: SuiteBoundaryLinkage**

* **PatternScopeId:** `G.3:Ext.SuiteBoundaryLinkage`
* **GPatternExtensionId:** `SuiteBoundaryLinkage`
* **GPatternExtensionKind:** `InteropSpecific`
* **GoverningPatternId:** `A.19.CHR`
* **Uses:** `{A.19.CHR, A.15.2, A.15.3}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum):**

  * `CHRMechanismSuiteDescriptionRef.edition?` *(when the suite description is cited as a reproducibility baseline)*
  * `WorkPlanRef` and local baseline locator *(when a planned baseline binds CHR artefacts into WorkPlanning under `A.15.2`)*
  * `CHRMechanismSuiteSlotFillingsPlanItem` in that WorkPlan *(when the plan fills an independently declared operation argument or relation position under `A.15.3`; cite the governing declaration and member designator, and locate the filling row within the plan)*
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.BaselineBindingEdit, RSCRTriggerKindId.EditionPinChange}`
* **Notes (wiring-only):** `A.19.CHR` governs suite semantics and membership; `A.19.CHR:4.1.2` distinguishes ordinary planned baselines from typed filling.

**GPatternExtension: SoTAPackInputs**

* **PatternScopeId:** `G.3:Ext.SoTAPackInputs`
* **GPatternExtensionId:** `SoTAPackInputs`
* **GPatternExtensionKind:** `DisciplineSpecific`
* **GoverningPatternId:** `G.2`
* **Uses:** `{G.2}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum):**

  * `ClaimSheetId[]` / operator & object inventory refs (as cited inputs)
  * `SoTAPaletteDescriptionId?` (when palette/traces are cited; used to dock contested‑term inventory and (if present) lane tags/tolerances)
  * `BridgeMatrixId?` (when terms/constructs are imported across traditions)
  * `UTSRowId[]` drafts/aliases from synthesis
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.EvidenceSurfaceEdit, RSCRTriggerKindId.TokenizationOrNameChange, RSCRTriggerKindId.CrossingBundleEdit}`
* **Notes (wiring‑only):** SoTA pluralism inputs are governed by `G.2`; this module only specifies which synthesis artefacts are cited while authoring CHR. When CHR authoring relies on pack coverage, cite the same `CoverageJudgementRef` and HarvestPolicy basis, retaining the counted population and receiving question. CHR terms or cards do not redefine the counted family unit; lineage plurality remains a separate result.

**GPatternExtension: CGSpecPromotionWiring**

* **PatternScopeId:** `G.3:Ext.CGSpecPromotionWiring`
* **GPatternExtensionId:** `CGSpecPromotionWiring`
* **GPatternExtensionKind:** `InteropSpecific`
* **GoverningPatternId:** `G.0`
* **Uses:** `{G.0}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum):**

  * `CGSpecRef.edition` *(when a characteristic is promoted/linked into `CG‑Spec`)*
  * `CHR.Characteristic.id` pointers included in `CG‑Spec.Characteristics := [...]` *(no shadow ids; CG‑Spec stores pointers, see `G.0`)*
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.LegalitySurfaceEdit, RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.PolicyPinChange}`
* **Notes (wiring‑only):** `G.0` governs promotion semantics and the legality gate; CHR only pins and cites.

**GPatternExtension: MMCHRLegalityWiring**

* **PatternScopeId:** `G.3:Ext.MMCHRLegalityWiring`
* **GPatternExtensionId:** `MMCHRLegalityWiring`
* **GPatternExtensionKind:** `DisciplineSpecific`
* **GoverningPatternId:** `A.18`
* **Uses:** `{A.17, A.18, C.16}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum):**

  * CSLC legality proof anchors/carriers (ids/refs as defined by MM‑CHR governing definitions; cite `A.18/C.16`)
  * Unit coherence references (where units exist)
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.LegalitySurfaceEdit, RSCRTriggerKindId.ReferencePlaneEdit}`
* **Notes (wiring‑only):** This module wires CHR artefacts to MM‑CHR legality proof obligations; legality semantics are governed by the referenced patterns.

**GPatternExtension: DecayWiring**

* **PatternScopeId:** `G.3:Ext.DecayWiring`
* **GPatternExtensionId:** `DecayWiring`
* **GPatternExtensionKind:** `DisciplineSpecific`
* **GoverningPatternId:** `B.3.4` *(freshness/decay semantics)*
* **Uses:** `{B.3.4, G.6}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum):**

  * the currentness claim and receiving use, with any applicable `FreshnessWindowDeclRef` or equivalent window pin
  * `DecayPolicyIdRef?` *(policy-bound; if decay model is referenced by id)*
  * references to affected sources, carriers and any worked examples used to show drift. Include `PathSliceId[]` when G.6 paths are used or required.
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.FreshnessOrDecayEvent, RSCRTriggerKindId.EvidenceSurfaceEdit, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.BaselineBindingEdit}`
* **Notes (wiring-only):** Cite the B.3.4 currentness basis and any window/model actually used. A change in relied-on conditions or support can trigger refresh without assigning an expiry time or half-life.

**GPatternExtension: QD_OEE_Wiring**

* **PatternScopeId:** `G.3:Ext.QD_OEE_Wiring`
* **GPatternExtensionId:** `QD_OEE_Wiring`
* **GPatternExtensionKind:** `MethodSpecific`
* **GoverningPatternId:** `C.18`
* **Uses:** `{C.18, C.19}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum):**

  * `DescriptorMapRef.edition` *(if any Characteristic declares descriptor roles)*
  * `DistanceDefRef.edition` *(if any Characteristic declares distance roles)*
  * `DHCMethodRef.edition?` *(when a C.21 discipline-health measurement definition is actually used; a Q / QD-score role alone does not select it)*
  * `InsertionPolicyRef?` *(when archive insertion semantics are declared for reproducibility)*
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.TelemetryDelta, RSCRTriggerKindId.FreshnessOrDecayEvent}`
* **Notes (wiring‑only):** QD/OEE semantics are governed by `C.18 and C.19`. CHR only surfaces method‑role declarations
  (via `RoleDecls` or the interop alias `QD.Role`) and the edition/policy pins required for reproducible archive/front interpretation.

