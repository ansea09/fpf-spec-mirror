---
chunk_kind: "child"
pattern_id: "G.7"
pattern_title: "Cross‑Tradition Bridge Calibration Kit (BridgeMatrix → BridgeCards + BCT/Sentinels)"
section_id: "G.7:4"
section_title: "Solution — Bridge calibration kit (BCT + BridgeCards + RegressionSet/Sentinels)"
source_path: "FPF-Spec.md"
output_path: "by_section/G.7/G.7__005_solution-bridge-calibration-kit-bct-bridgecards-regressionset-sentinels.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "G.7 — Cross‑Tradition Bridge Calibration Kit (BridgeMatrix → BridgeCards + BCT/Sentinels)"
  - "G.7:4 — Solution — Bridge calibration kit (BCT + BridgeCards + RegressionSet/Sentinels)"
line_start: 161788
line_end: 162029
dependencies:
  - "A.21"
  - "B.3"
  - "C.18"
  - "C.19"
  - "C.21"
  - "C.23"
  - "C.3.3"
  - "E.10"
  - "E.18"
  - "F.17"
  - "F.3"
  - "F.7"
  - "F.9"
  - "G.10"
  - "G.11"
  - "G.12"
  - "G.2"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.9"
  - "G.Core"
keywords:
  - "BridgeCalibrationTable (BCT)"
  - "BridgeCard"
  - "BridgeSentinel"
  - "Congruence Level (CL/CL^k/CL^plane)"
  - "GateCrossing"
  - "PathSliceId"
  - "RSCRTriggerKindId"
  - "ReferencePlane"
  - "RegressionSet"
  - "SentinelSet"
  - "UTS"
  - "bridge calibration"
  - "loss notes"
  - "waivers"
  - "Φ(CL)/Ψ(CL^k)/Φ_plane policy pins"
---

### G.7:4 - Solution — Bridge calibration kit (BCT + BridgeCards + RegressionSet/Sentinels)

#### G.7:4.1 - G.Core linkage (normative)

**Builds on:** `G.Core` (Part-G core invariants)

**GCoreLinkageManifest (normative).**

`GCoreLinkageManifest := ⟨
  CoreConformanceProfileIds := {
    GCoreConformanceProfileId.PartG.AuthoringBase,
    GCoreConformanceProfileId.PartG.TriStateGuard,
    GCoreConformanceProfileId.PartG.UTSWhenPublicIdsMinted
  },
  RSCRTriggerSetIds := { GCoreTriggerSetId.BridgeCalibrationKit },
  CorePinSetIds := { GCorePinSetId.PartG.CrossingVisibilityPins },
  CorePinsRequired := {
    BridgeCalibrationTableId (BCT.id),
    RegressionSetId,
    SentinelSetId,
    FreshnessWindowRef,
    CalibrationLedgerId,
    RowScopeId,
    ReferencePlane(src)?,
    ReferencePlane(tgt)?,
    UTSRowId[]?,
    PathId[]?/PathSliceId[]?
  },
  DefaultsConsumed := ∅,
  TriggerAliasMapRef := ∅
⟩`

* **Expansion rule.** Expand the cited profile and set IDs, then take their union with the IDs listed above to obtain the effective `CoreConformanceIds`, `RSCRTriggerKindIds` and `CorePinsRequired`. Apply the `G.Core` nil‑elision and expansion rule.
* **Conditional pins.**
  * Relation, calibration and policy pins follow the channel/use conditions in G.Core:4.2.3. Source/target planes are required for an actual plane claim or another rule that consumes them; UTS and Path pins follow actual public-name and path uses.
  * `BridgeCardRef.edition` is required iff an F.9 BridgeCard is published as an editioned artefact.
  * When no path references are available, list the watched pattern scopes (`PatternScopeId[]`) in the sentinel. Emit a trigger for each established cause and affected pattern scope, with its `PatternScopeId` (G.Core §4.3).
* **CN/CG note.** `CC‑GCORE‑CN‑CG‑1` is included via `GCoreConformanceProfileId.PartG.AuthoringBase` and applies when a specification governs the use. Cite each applicable edition (`CNSpecRef.edition`, `CGSpecRef.edition`). The penalty/guard policy ids (`Φ(CL)`, `Ψ(CL^k)`, `Φ_plane`) are policy pins, not governance cards or legality gates.

*(payload pins, minimum: affected members of the effective `CorePinsRequired` (after expansion) plus any pins introduced by active extensions (e.g., QD parity pins), scoped to the watched `PathSliceId[]`/`PathId[]`/`PatternScopeId[]`.)*

#### G.7:4.2 - Kit objects (surface governed by this pattern)

When a calibration kit is needed, G.7 defines its records, references and links for publication, regression checks and sentinel triggers. **F.9** governs `BridgeCard` and CL. When the kind channel is used, **C.3.3** governs `KindBridge` and `CL^k`.

**(A) BridgeCalibrationTable (BCT) — object.**
A `BridgeCalibrationTable` is a per‑Tradition‑pair registry of calibrated bridge entries.

Minimal fields (conceptual):

`BridgeCalibrationTable := ⟨
BCT.id, TradPairId, FreshnessWindowRef,
RowEntries[]
⟩`

**Provenance of G.2 rows.** For a BCT derived from a G.2 BridgeMatrix, publish the `BridgeMatrixId` and the row references through `G.7:Ext.MatrixIntake`. Include `BridgeMatrixRef.edition` when the matrix is editioned. G.2 defines the source rows.

Where each `RowEntry` minimally binds:

`RowEntry := ⟨
RowEntryId, ComparableConstructId, RowScopeId,
BridgeCardId[]?, KindBridgeAssertionRef[]?, PlaneRelationRef[]?,
RowCL_min?, RowCL_k_min?, RowCL_plane_min?, CalibrationBasisRef,
LossNoteRef[]?, CounterExampleRef[]?, CounterExampleAbsenceRef?, ReceivingUseClaimRef[]?, ReceivingPolicyRef[]?, WaiverRef[]?,
RegressionSetId, SentinelSetId,
PolicyPins?: { Φ(CL)?, Ψ(CL^k)?, Φ_plane? },
PlanePins?: { ReferencePlane(src), ReferencePlane(tgt) },
ExtensionPins?: { [GPatternExtensionId]: { …ids… } }
⟩`

**(B) CalibrationLedger — object.**
For each calibrated row, the `CalibrationLedger` identifies the calibration, its losses and the artefact or policy references a reader can check.

Minimal fields:

`CalibrationLedger := ⟨
LedgerId, TradPairId,
Entries[]  // cite RowEntryId, relation/card refs, calibration basis and supported summaries, losses, counterexamples or search disclosure, UTS rows and any regression-run/delta refs; keep receiving-use/policy claims and a policy exception distinct
⟩`

**(C) RegressionSet — object.**
A `RegressionSet` contains a small set of checks that can run against BCT entries. The checks can reveal calibration drift after changes in bridges, policies, planes or edition pins and supply evidence for RSCR triggers.

Minimal fields:

`RegressionSet := ⟨ RegressionSetId, TradPairId, TestCaseId[], ExpectedOutcomesRef?, RegressionRunRef? ⟩`

##### G.7:4.2.1 - Interpret calibration and assess a receiving use separately

**Calibration question.** State which correspondence, direction, scope, source editions and evidence the row assesses. Keep an F.9 sense correspondence, a C.3.3 kind correspondence and an applicable plane relation under their separate predicates. A record or favourable summary makes none of them obtain.

For a stated F.9 correspondence, optional CL shorthand means: `0` contradicted, `1` weakly comparable, `2` bounded support with explicit counterexamples, and `3` matched stated invariants with no current material counterexample. Read the definition of the proposed relation (F.9 §§6.1–6.2). Identify what the definition says must hold across the admitted cases and which cases it says must exist. Test each part under the stated interpretation of both senses. Check any inference that the relation warrants from one practice to the other throughout its scope. For an inclusion, give the direction in which membership on one side implies membership on the other. For strict inclusion also establish a case admitted only on the broader side. It defeats the unrestricted reverse implication on that domain ([F.9 §12.0](https://fpf.tools/F.9:12.0)). Cite the actual calibration basis. A kind-channel value follows C.3.3; a plane-channel value requires its own declared calibration rule. One channel cannot raise or replace another.

**Summary meaning.** Use `RowCL_min` only when a non-empty set of cells shares the declared ordinal scale and calibration question and the receiving report needs its weakest calibrated level. Cite that cell set and keep each loss recoverable. Apply the same condition independently to kind or plane summaries. An empty set has no minimum. Report mixed bases separately. If some levels on the same basis remain open, distinguish a missing rating from an unresolved minimum. An established rating at the bottom of the scale settles the minimum for a fixed set even when other ratings are unknown. Retain the gaps for the other cells. A minimum is a calibration summary, not an admissibility result, and ordinal values are not averaged.

**Counterexamples and search evidence.** Preserve actual counterexamples and losses. If a counterexample defeats a condition defining the correspondence, record that failure. Do not rely on the failed correspondence. If it defeats only the proposed use, preserve the correspondence and reject that use. Level 2 needs a cited counterexample to extending the supported comparison; level 0 identifies the contradiction. When evidence is weak or incomplete, disclose that limitation instead of reporting it as a discovered counterexample. At level 3, when none is cited, supply a citable search/absence account stating what was examined and that none was found or is currently known. This reports the search basis, not universal absence. A loss-noted row cannot be presented as free substitution.

**Receiving use.** For an F.9 use, check whether the Bridge suits that use in the proposed direction under the correspondence rule and loss tolerance. If the comparison leaves suitability open, identify the missing ground and withhold reliance on that use. For a supported affirmative or negative judgement, state the claim separately. To rely on it, recover the A.10 evidence-provenance path and direct-relation basis for that same bounded use. Apply the ordinary `RelianceDisposition` or, for an actual named assurance claim, the matching B.3 `AssuranceResult` under F.9:4.2, retaining the supported use, narrowing or stop that the applicable result warrants. For a C.3.3 use that also classifies a candidate, check admissibility under the receiving rule. For an admissible candidate, report `unknown` if the available grounds do not settle the classification. Authorization, when required, follows its own rule. No CL level supplies these results.

A receiving policy may impose an additional threshold for one named use. Cite that use, the policy's justification and authority, and its other necessary premises. The threshold is an additional policy condition, not F.9's general law. A `WaiverRef` identifies an authorized exception to that policy only: it supplies no missing correspondence, target fact, suitable-use claim or evidence. Preserve any narrower allowed use and its independently supported conditions.

**Plane and loss policies.** When a receiving use relies on a plane relation, name the source and target planes, its predicate, calibration basis and applicable policy. Missing required plane information leaves that use unresolved. Keep any downstream `abstain` or policy-bound `degrade` under its receiving guard. Plane evidence does not rewrite CL or CL^k; a numerical loss requires its own receiving model and policy.

**(D) SentinelSet & BridgeSentinel — object.**
A `SentinelSet` identifies downstream uses to watch and links calibration changes to RSCR triggers for those uses.

Minimal fields:

`BridgeSentinel := ⟨
SentinelId,
watchedRowEntryIds: RowEntryId[],
watchedRelationRefs: exact references to the correspondences assessed by those rows,
watchedScope: PathSliceId[] | PathId[] | PatternScopeId[],
payloadPins: { BCT.id, RegressionSetId, FreshnessWindowRef, affected RowEntryId[], watchedRelationRefs, PolicyPins?, PlanePins?, UTSRowId[]? }
⟩`

`SentinelSet := ⟨ SentinelSetId, BridgeSentinel[] ⟩`

#### G.7:4.3 - Minimal calibration procedure

When a practitioner must choose what to calibrate for a particular comparison, start at the receiving end. Take a result the recipient needs to justify. Trace it back through the rule or calculation they use. Vary the inputs and conditions within their allowed ranges, including combinations. Which changes could alter the result or its grounds? A common conclusion can suffice if it holds throughout the range. To find a candidate correspondence, follow each practice from what it observes to what it reports about the same subject or the analogous work. Apply each practice’s own definitions and rules to what its practitioners have in time. Which distinctions follow, and which cases could still produce the same report? To say which distinction someone actually used, look for evidence in their work. A rule about every member of a collection and a summary of the collection may concern the same members yet support different conclusions. For a known total equal to the sum over disjoint groups covering the population, subtract an upper bound on the other groups’ combined contribution to get a lower bound for this group. Subtract a lower bound to get an upper one. Before calling either limit attainable, check that the contributions can occur together (§5). Look for cases the proposed source description treats alike. If the target question requires different answers or grounds, look for a finer distinction, combine the report with another established premise or limit the transfer to what all cases covered by that description support. For a choice, group cases by everything the recipient can tell in time. Could the same action work in every case in the group? If it could, show how to find it. For a promise to keep several options open, check each promised option from the same preparation (G.5 §4.4b). Show which source conclusions warrant which target conclusions. Reverse use needs grounds in that direction. A correspondence commissioned for calibration in its own right can start at its given endpoints.

For each selected correspondence, grouped by Tradition pair and comparable construct:

1. **Recover the correspondence being calibrated.** For an F.9 row, resolve the exact F.17 sense cells and profile. Use the BridgeCard mode matching the finding (`actual`, `candidate` or `negative`). Only `actual` cites an obtaining Bridge. A kind-channel row cites the C.3.3 kind endpoints and assertion; a plane row cites its own relation and rule. A coarser source label must be resolved to those actual endpoints before calibration.
2. **Record row scope and losses.** Assign a `RowScopeId` and give each loss a citable reference, such as a `LossNoteRef`.
   Record the calibration basis and any meaningful channel summary under §4.2.1. For a proposed or rejected correspondence, state any intended use conditionally. Assess actual reuse only after establishing the relation. For that use cite its separate suitability or classification and reliance results. Cite a waiver only for its exact authorized policy exception; it does not repair missing evidence.
3. **Resolve any plane claim.** If the row or receiving use consumes a plane relation, record its exact reference, source and target planes, governing rule and any plane policy applied. A kind-only or sense-only row creates no plane claim.
4. **Identify the policies used.** Record policy and model references for a named threshold, exception, numerical loss or assurance calculation. Calibration without such a receiving use needs no invented Φ/Ψ/Φ_plane policy. Apply the loss and model-qualified assurance conditions of `CC‑GCORE‑PEN‑1` to the actual use.
5. **Summarize only a common calibration basis.** Use the minimum only under §4.2.1's conditions for a non-empty cell set, shared scale, shared calibration question and a report that needs the weakest level. If those conditions do not hold, report the separate cell results or the unresolved basis. In either case retain each loss and counterexample.
6. **Regression and sentinel wiring.** For the `RegressionSet`, start with the calibration question (§4.2.1). Try changing a condition in a source case. Derive from the definitions and evidence what should still follow and what remains open. For a proposed use, try varying the conditions in the receiving rule as in the opening of §4.3. Follow the descriptions on both sides. If the recipient needs to detect a difference, look for an omission, a merged category or a changed rule that would hide it. Where possible, pair a use that can proceed without that difference with one that needs it. Derive the expected answer for each from the source and the receiving rule. For the `SentinelSet`, vary one basis of the calibration or one condition of use at a time, and consider changes that can matter only together. Which conclusions, grounds for reliance, required checks or decisions could change? Link those uses to the changes that warrant reassessment. Any calibration change that can affect downstream audit (CL/CL^k/plane pins, relevant policy ids, edition pins for involved telemetry surfaces, freshness window) emits typed RSCR triggers (canonical ids; scope + payload pins).
   If the regression harness is run, record a citable `RegressionRunRef` (or equivalent run/delta reference) and attach it to the relevant ledger entries (pin‑first; no narrative-only deltas).

#### G.7:4.4 - Publication surfaces (UTS + GateCrossing harness)

A conformant G.7 publication:

* publishes the exact correspondence references for each row, including BridgeCards for F.9 rows and UTS identifiers when the naming/publication rule requires them,
* makes an independently governed E.18 crossing or A.21 gate checkable through its applicable harness, preserving lexical, lane and required-pin constraints,
* emits RSCR triggers using canonical `RSCRTriggerKindId` and attaches the minimum payload pins listed in §4.1.
* keeps SCR/Evidence citations complete for the use they support: include the row locator, exact correspondence basis and `{BCT.id, RegressionSetId}`, plus the policy/model pins consumed by the reliance or assurance claim. Representation follows G.6/SCR when that surface is used.

#### G.7:4.5 - Worked mini-examples (row scopes and loss notes)

Where two receiving questions depend on different distinctions, keep the calibration of the same correspondence fixed and apply §4.3 to each use. In [§5](https://fpf.tools/G.7:5), compare the two uses of `VehicleTransportOrder` and the records needed for each channel.

#### G.7:4.6 - Extensions (pattern‑scoped; non‑core)

> Extensions carry *wiring only* (pins/editions/policy‑ids + which governing patterns are applied). They MUST NOT redefine core invariants or defaults.

**GPatternExtension: MatrixIntake**

* **PatternScopeId:** `G.7:Ext.MatrixIntake`
* **GPatternExtensionId:** `MatrixIntake`
* **GPatternExtensionKind:** `InteropSpecific`
* **GoverningPatternId:** `G.2` *(BridgeMatrix semantics and comparable-construct inventory)*
* **Uses:** `{G.2, F.9}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum):**

  * `BridgeMatrixId` (and, if editioned: `BridgeMatrixRef.edition`)
  * `BridgeMatrixRowRef[]` *(row‑level anchors for intake; defined by the governing pattern; e.g., `PatternScopeId` / `UTSRowId` / row ids)*
  * `ComparableConstructId[]` *(row keys; if the source does not supply a stable id, `G.7` mints one while preserving `BridgeMatrixRowRef` as the provenance anchor)*
  * `LossNoteRef[]?` *(if exported by `G.2`; otherwise authored in `G.7` and cited from the `CalibrationLedger`)*
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.CrossingBundleEdit, RSCRTriggerKindId.EvidenceSurfaceEdit, RSCRTriggerKindId.EditionPinChange}`
* **Notes (wiring‑only):** This module binds “row candidates” from G.2 to the BCT/Ledger intake without copying G.2 semantics into G.7.

**GPatternExtension: DHCAccounting**

* **PatternScopeId:** `G.7:Ext.DHCAccounting`
* **GPatternExtensionId:** `DHCAccounting`
* **GPatternExtensionKind:** `DisciplineSpecific`
* **GoverningPatternId:** `C.21` *(DHC metric semantics, including AlignmentDensity)*
* **Uses:** `{C.21}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum; conditional on use):**

  * `AlignmentDensityMethodRef.edition?`
  * `DeclaredUnitsRef?` *(the C.21 Unit for the reported quantity; AlignmentDensity uses `obtaining_relations/100_compared_cells`)*
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.TelemetryDelta, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.EditionPinChange}`
* **Notes (wiring‑only):**
  * G.7 records the counts and their declared units. C.21 defines what the counts mean and which operations are admissible.
  * When reporting AlignmentDensity, follow C.21's declared F.17 cell set and count only exact obtaining directed F.9 relations. Preserve each counted relation's orientation and admitted-use qualifier, and keep observed loss in its evidence account. CL values neither change that count definition nor grant substitution; `CC‑G7‑DHC‑Units‑1` checks the report's units and cited method.

**GPatternExtension: QDParityPins**

* **PatternScopeId:** `G.7:Ext.QDParityPins`
* **GPatternExtensionId:** `QDParityPins`
* **GPatternExtensionKind:** `InteropSpecific`
* **GoverningPatternId:** `C.18` *(QD artefact semantics; uses C.19 for exploration/logging pins as needed)*
* **Uses:** `{C.18, C.19}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum; conditional on use):**

  * `DescriptorMapRef.edition`
  * `DistanceDefRef.edition`
  * `InsertionPolicyRef` *(policy id or pinned policy ref, per governing definition semantics)*
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.TelemetryDelta, RSCRTriggerKindId.FreshnessOrDecayEvent}`
* **Notes (wiring‑only):** These pins identify the editions and policies needed to reproduce cross‑Context archive or illumination comparisons. C.18 governs the QD artefacts and C.19 supplies exploration or logging rules when needed.
  The pins from this module should be attached via `RowEntry.ExtensionPins[QDParityPins]` (or an equivalent extension‑pin map) and included in `BridgeSentinel.payloadPins` whenever the watched scope consumes QD telemetry.

**GPatternExtension: SoSLogClauses**

* **PatternScopeId:** `G.7:Ext.SoSLogClauses`
* **GPatternExtensionId:** `SoSLogClauses`
* **GPatternExtensionKind:** `InteropSpecific`
* **GoverningPatternId:** `C.23` *(SoS‑LOG rule and branch semantics)*
* **Uses:** `{C.23, G.6}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum; conditional on use):**
  * `SoSLogRuleId[]` *(or governing definition‑equivalent ids)*
  * `FailureBehaviorPolicyId?` *(policy id, when degrade behavior is bound)*
  * `PathId/PathSliceId` for a cited or required G.6 path
  * `BridgeCardId[]` for F.9 reuse, the relevant assertion or relation refs for kind and plane uses
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.EvidenceSurfaceEdit, RSCRTriggerKindId.CrossingBundleEdit}`
* **Notes (wiring‑only):** For a cross‑Tradition reuse decision cite the applicable C.23 SoS‑LOG clauses and their sources, including any cited or required G.6 paths.

**GPatternExtension: AcceptanceHooks**

* **PatternScopeId:** `G.7:Ext.AcceptanceHooks`
* **GPatternExtensionId:** `AcceptanceHooks`
* **GPatternExtensionKind:** `MethodSpecific`
* **GoverningPatternId:** `G.4` *(Acceptance/threshold/unknown handling; G.7 does not define thresholds)*
* **Uses:** `{G.4}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum; conditional on use):**
  * `AcceptanceClauseId[]` *(or governing definition‑equivalent ids)*
  * `AcceptancePolicyId?` *(policy id when acceptance behavior is pinned)*
  * `BridgeCardId[]` for an F.9 input, the applicable kind or plane references for other calibration inputs
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.BaselineBindingEdit, RSCRTriggerKindId.LegalitySurfaceEdit}`
* **Notes (wiring‑only):** When bridges are used as selector gates, thresholds and unknown-handling remain governed by Acceptance; this module only pins the linkage and refresh relevance.

**GPatternExtension: AdvancedCalibrationProcedures**

* **PatternScopeId:** `G.7:Ext.AdvancedCalibrationProcedures`
* **GPatternExtensionId:** `AdvancedCalibrationProcedures`
* **GPatternExtensionKind:** `MethodSpecific`
* **GoverningPatternId:** `G.7` (calibration-result interface)
* **RequiredPins/EditionPins/PolicyPins:** the selected domain calibration method and edition, its required inputs, and any policy used in the returned calibration.
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.CrossingBundleEdit, RSCRTriggerKindId.PenaltyPolicyEdit, RSCRTriggerKindId.ReferencePlaneEdit}`
* **Use.** When the minimal procedure cannot establish the calibration needed by the receiving question, select a domain procedure that supplies that inference, such as an uncertainty estimate under its stated model. Apply its prerequisites and retain the returned limitations. Where the procedure or a required input is unavailable, identify what remains open and retain any conclusions the existing basis still supports.

