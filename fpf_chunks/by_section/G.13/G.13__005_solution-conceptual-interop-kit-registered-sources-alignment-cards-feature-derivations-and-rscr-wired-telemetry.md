---
chunk_kind: "child"
pattern_id: "G.13"
pattern_title: "External Interop Hooks for SoTA Discipline Packs (conceptual)"
section_id: "G.13:4"
section_title: "Solution — Conceptual interop kit: registered sources, alignment cards, feature derivations, and RSCR‑wired telemetry"
source_path: "FPF-Spec.md"
output_path: "by_section/G.13/G.13__005_solution-conceptual-interop-kit-registered-sources-alignment-cards-feature-derivations-and-rscr-wired-telemetry.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "G.13 — External Interop Hooks for SoTA Discipline Packs (conceptual)"
  - "G.13:4 — Solution — Conceptual interop kit: registered sources, alignment cards, feature derivations, and RSCR‑wired telemetry"
line_start: 162263
line_end: 162410
dependencies:
  - "A.18"
  - "A.19"
  - "E.10"
  - "E.18"
  - "E.5.2"
  - "F.17"
  - "F.18"
  - "G.0"
  - "G.12"
  - "G.13"
  - "G.2"
  - "G.7"
  - "G.8"
  - "G.9"
  - "G.Core"
keywords:
  - "CHR-typed SoS features"
  - "ClaimMapperCard@Context"
  - "ExternalIndexCard@Context"
  - "InteropSurface@Context"
  - "RSCRTriggerKindId"
  - "UTS twins"
  - "claim mapper"
  - "edition pins"
  - "embedding spec"
  - "external index"
  - "interop"
  - "mapping policy"
  - "plane map"
  - "telemetry pin"
---

### G.13:4 - Solution — Conceptual interop kit: registered sources, alignment cards, feature derivations, and RSCR‑wired telemetry

#### G.13:4.1 - G.Core linkage (normative)

**Builds on:** `G.Core`.

**GCoreLinkageManifest (normative).**
*(Canonical form, Nil‑elision, and Expansion rule are defined in `G.Core`.)*

```text
GCoreLinkageManifest := ⟨
  CoreConformanceProfileIds := {
    GCoreConformanceProfileId.PartG.AuthoringBase,
    GCoreConformanceProfileId.PartG.UTSWhenPublicIdsMinted,
    GCoreConformanceProfileId.PartG.ShippingBoundary
  },
  RSCRTriggerSetIds := {GCoreTriggerSetId.SoTAHarvestSynthesis},
  RSCRTriggerKindIds := {RSCRTriggerKindId.BaselineBindingEdit},   // delta: planned‑baseline linkage edits can be interop‑relevant

  CorePinSetIds := {
    GCorePinSetId.PartG.AuthoringMinimal,
    GCorePinSetId.PartG.CrossingVisibilityPins
  },

  CorePinsRequired := {
    // Interop pins (G.13‑specific; avoid duplicating `GCorePinSetId.PartG.CrossingVisibilityPins`)
    ExternalIndexRef.edition,
    ClaimMapperRef.edition?,
    MappingPolicyRef?, SoSFeatureTransformRef.edition?,
    PlaneMapRef.edition?,
    ScaleEmbeddingSpecRef.edition?,

    EvidenceGraphId?,
    InteropSurfaceId?
  },

  DefaultsConsumed := {DefaultId.PortfolioMode, DefaultId.DominanceRegime}
⟩
```

**Payload‑pin note (informative).** When emitting RSCR triggers for interop‑driven changes, payload pins should include the edited edition/policy identifiers, the impacted scope, and the applicable crossing‑visibility pins (per `GCorePinSetId.PartG.CrossingVisibilityPins`) when crossings/UTS/paths are involved.

#### G.13:4.2 - Interop kit objects & surfaces (pattern-governed; notation‑independent)

All objects below are **conceptual**. Any concrete serialisation belongs to Annex/Interop or tooling notes and is not normative for Part‑G conformance.

* **`ExternalIndexCard@Context`** — registration of an external source and its snapshot.

  **Shape (conceptual):**
  `⟨ ExternalIndexId, ExternalIndexRef.edition, ProviderName?, ExternalIndexType, CoverageScope, Licence?, ExternalEdition, FreshnessWindow?, entityOfConcern, GroundingHolon?, ReferencePlane, Notes? ⟩`

  **Intent.** Register the provider snapshot as `ExternalEdition` on a stable, citable source card. Downstream artefacts cite the card edition through `ExternalIndexRef.edition`; they do not copy the provider snapshot id into other cards.

* **`ClaimMapperCard@Context`** — a declaration of the recipe whose application maps an external source into FPF-native inputs.

  **Shape (conceptual):**
  `⟨ MapperId, ClaimMapperRef.edition, ExternalIndexId, ExternalIndexRef.edition, MappingPolicyRef, MappingRule, Applicability, Targets{ClaimSheet|BridgeHints|SoSFeatureSet|UTSProposals}, PlaneMapRef?, ScaleEmbeddingSpecRef?, EvidenceGraphId?, CSLCProofStubs? ⟩`

  **Notes.**

  * The mapper cites the governing definitions (`A.19`, `G.0`, `G.3`, `G.4`) and publishes the pins needed for audit and refresh. It supplies no separate legality gate.
  * When cross-plane or cross-context reuse is implicated, alignment outputs must cite the actual relation and the receiving-use and reliance grounds required by its governor. Carry bundle or gate anchors when an independently applicable `E.18` flow crossing or `A.21` gate consumes the alignment, as required by `CC‑GCORE‑CROSS‑1`.
  * Locate the exact records used in the edition. Cite `ExternalIndexRef.edition`, `ClaimMapperRef.edition`, plus `SoSFeatureTransformRef.edition`, `PlaneMapRef.edition` and `ScaleEmbeddingSpecRef.edition` where used. Keep the source passages, applied transformation and limits recoverable in each result.

* **`SoSFeatureTransform@Context`** — declares how external signals become **CHR‑typed** SoS features (for DHC/dashboard usage and/or SoS‑LOG rule evaluation).

  **Shape (conceptual):**
  `⟨ SoSFeatureTransformId, SoSFeatureTransformRef.edition, Transformation, Applicability, Inputs{ClaimSheetId[] | ExternalSignalsRef}, SoSFeatureSetId, FeatureTypingRefs{CharacteristicId/ScaleId/CoordinateId}, ReferencePlane, EvidenceGraphId?, PathSliceId[]?, ProofHooks? ⟩`

  **Notes.**

  * The derivation records **typing + provenance**; comparator and legality definitions remain with the cited governing patterns. When features are used as DHC measurements, establish or reuse C.16 measurement results. Make the active C.21 `DHCReplayBasis` recoverable for every persisted, compared, aggregated, or published coordinate.

* **`ScaleEmbeddingSpec@Context`** — optional constraints for representation/space alignment used inside an alignment recipe.

  **Shape (conceptual):**
  `⟨ ScaleEmbeddingSpecId, IntendedUse, AllowedTransformFamily, RequiredPins{NormalizationMethodRef.edition?}, ProhibitedCoercions ⟩`

  **Design intent.** State the constraints and pin the edition for each representation alignment. If the transformation introduces a new scale, establish its lawfulness under the applicable scale rules.

  **LEX/UTS note (informative).** `ScaleEmbeddingSpec` is a LEX head. When you mint a public id for one, settle its name under F.18 and publish its F.17 row with the Tech designation and any Plain designation needed for the stated didactic use.

* **`IndexTelemetryPin`** — an emitted refresh input that makes interop changes RSCR‑visible.

  **Shape (conceptual; RSCR‑typed):**
  `⟨ triggerKindId: RSCRTriggerKindId, scope: PathSliceId[] | PathId[] | PatternScopeId, payloadPins{ExternalIndexId, ExternalIndexRef.edition, ClaimMapperRef.edition?, MappingPolicyRef?, SoSFeatureTransformRef.edition?, PlaneMapRef.edition?, ScaleEmbeddingSpecRef.edition?, PathId[]?, PathSliceId[]?, UTSRowId[]?, …} ⟩`

  **Publication.** Emitted to `G.11` as refresh input; recorded with canonical `RSCRTriggerKindId` causes.

* **`InteropSurface@Context`** — a selector-facing or dashboard-facing summary of what interop publications and records exist and how they are pinned.

  **Shape (conceptual):**
  `⟨ InteropSurfaceId, ExternalIndexId, ExternalIndexRef.edition, MapperId?, ClaimMapperRef.edition?, MappingPolicyRef?, SoSFeatureSetId?, SoSFeatureTransformRef.edition?, EvidenceGraphId?, PathSliceId[]?, PlaneMapRef.edition?, ScaleEmbeddingSpecRef.edition?, UTSRowId[] ⟩`

  **Publication.** Published to UTS with twin labels as applicable.

#### G.13:4.3 - Use external sources to construct the needed input

Start with the input required by the receiving method and records from the external source. Reuse an adequate mapping recipe. To construct or revise one, establish the transformation and its limits before publishing its card and routing its outputs.

##### G.13:4.3.1 - Construct and check the mapping

1. **Recover the required output meaning.** Read the receiving operation’s input definition and conditions. For a G.2 ClaimSheet, this includes the claim, its subject, scope and source support; for a CHR feature, the subject, characteristic, scale, units and observation basis come from G.3/C.16. For a Bridge hint, preserve the two local meanings and the proposed relation for F.9 to examine. Select only the outputs needed by the receiving question.
2. **Recover what the available source fields denote.** Inspect actual records together with the provider’s definitions for that edition: the counted or described object, population, inclusion rules, units, dates/windows, missing-value conventions and identifiers. Follow a record’s citation to the underlying source when its metadata does not contain the claim or conditions needed. Use the definition to interpret the field. Check how the provider applies it. If more than one reading is supported, determine whether the difference changes the required output. Resolve it through the provider or the source passage when it does. If every supported reading gives the required answer, give that answer with its grounds. A separately commissioned account of exactly what the field means still requires the distinction to be settled.
3. **Connect each required output to its basis.** Take a value, passage or combination of records from the source. State in words what the provider says about which subject and try using that statement at the receiving step. If the entry you need is absent, check what the provider would have recorded had the condition held (§4.3.1, step 4). Check the definition, units and scope. For a conversion use the lawful scale operation. For a Bridge hint, state what suggests the relation. To rely on it, establish the correspondence, the bounded use and its grounds separately under F.9. If the result relies on correspondence between kinds, apply C.3.3. A plane relation needs its own basis (G.Core §4.2.3). For a measurement use C.16 and G.3. A claim extraction keeps the subject, conditions and contrary evidence under G.2. For a category change, compare the membership rules over the same domain. Establish each inclusion you need, using the union of the new categories if the source split a class. A broader source class can supply candidates. To assign one to a narrower class, establish its additional property. Where membership requires a step in every successful path, check for success and then for success avoiding that step (A.6.RCD §4.2 and §6 below).

   **For a count, what does one record tell you about one eligible object?** Define the unit, scope and inclusion rule. Check how the source identifies objects, including equivalent ones where the rule groups them. Several records can describe the same object and one record can describe several. What could have entered by another path or left no record? Compare the source’s inclusion process with the population definition. Use an independent enumeration, a coverage argument or a bound on omissions. If identity, eligibility or coverage is uncertain, count distinct qualifying objects in each account consistent with the evidence, or derive bounds that cover them all. Give an exact count when at least one account is possible and all such accounts give that count. They can disagree about which records go together. Establish individual identities where the task needs them. A threshold may be settled sooner (G.12:4.2).

   If no conversion is known, hold the supplied fields fixed and vary the source facts they leave open. Different required outputs identify a distinction to recover from another field or source. If the output is determined but its construction is missing, work back from its definition to the terms an available operation can supply (C.39:4.3). If you can develop the missing operation within your remit, justify it from the subject matter. Otherwise identify the contribution you need and seek a supplier. Check each correspondence at the next operation.
4. **Check the transformation at the reach claimed for it.** Use actual records to establish how the published definition applies and to notice conditions the recipe might have omitted. Vary a condition on which the derivation depends. For an answer about a single record, its source and the obtaining mapping can suffice. For a repeatable recipe, establish which records, editions and cases the rule covers and how to obtain the requested fact, quantity or other input from those records and why the derivation works across that range. A disagreement on one in-scope record can expose a fault. A matching value can illustrate the derivation. Give the derivation for the class of records separately so the next user can apply it to a new input. When a recipient must replay a delivered result, retain the source passage, record and relevant value or a reference that retrieves them, together with the derivation actually applied. Missing values support zero, false or a negative claim only where the source meaning and derivation warrant that result.
5. **Return the input or identify what prevents obtaining it.** A mapped result carries its source edition, applicable scope and transformation basis. When several sources contribute, identify the edition and contribution of each. Show why their inputs can be combined, accounting for overlap and shared evidence (G.2 §4.3). A failed compatibility condition supports rejection of that mapping. An unresolved field definition, relation, measurement procedure or source claim prevents only the outputs that depend on it. Identify what source, observation or method construction could settle the gap and what can already be used. When the receiving contract requires a complete bundle, retain that unmet condition rather than treating a partial mapping as the bundle.

[Follow the article count and claim extraction in §6](https://fpf.tools/G.13:6).

##### G.13:4.3.2 - Publish and use the established recipe

1. **Resolve the source editions.** Use the `ExternalIndexCard@Context` for each relevant external source snapshot, including its `ExternalEdition` and `entityOfConcern` plane anchor. Author or revise the card when the necessary source account is missing or has changed, or a new edition is commissioned.
2. **Resolve the mapping recipe.** Use the applicable `ClaimMapperCard@Context` for the transformation and its limits. When authoring or revising it, identify the produced artefacts and applicable policy/spec references. Include `PlaneMapRef` or `ScaleEmbeddingSpecRef` when the transformation uses them.
3. **Supply FPF-native inputs.** Reuse a mapped result whose source edition, scope and transformation answer the question. Apply the recipe when a new mapping is needed or its execution is separately commissioned. Route the resulting inputs to the receiving operation, for example:

   * `G.2` harvesting (ClaimSheets / operator & object inventories / candidate bridge hints),
   * `G.3` CHR typing (when numeric signals are formalized as CHR characteristics/scales/coordinates),
   * `G.4` acceptance/threshold policies (when a downstream decision requires explicit CAL policy rather than telemetry),
   * `G.12` dashboards (when derived SoS features support DHC readings; measurement claims consume C.16 results with the C.21 replay basis required by their use).
4. **Use the resulting inputs under the receiving rules.** Open only the applicable branch:

   * When selection or a selector-facing declaration is needed, `G.5` consumes the applicable grounded inputs and returns its declared outcome: a set result, narrowed handoff, abstain or escalation.
   * When a reproducible parity report is needed, `G.9` consumes the pinned editions and windows under its comparison plan.
   * A `G.10` pack can cite an interop surface. When shipping it, include the mapper edition and policy alongside the source edition and the other references required by `G.10:Ext.InteropCitation`. If a required mapping is missing, identify the gap before issue.
5. **Emit telemetry and refresh causes.** For each source, mapper, feature transform, policy, plane map or embedding specification change subject to monitoring or notification, emit each applicable cause and scope. Keep earlier results tied to their source editions and conditions. State whether the earlier source can still be consulted when replay matters. Where continued access is due, establish who can provide it with the necessary rights and means. Report an unavailable prerequisite if it prevents delivery. Include:

   * a canonical `RSCRTriggerKindId` (per `G.Core`),
   * the affected scope (`PathSliceId[]`, `PathId[]` or `PatternScopeId`). Resolve paths to the affected slices for G.11. Retain any related nongraph uses as well,
   * payload pins (editions, policies and UTS rows).

   With these pins, `G.11` can identify dependent uses and decide whether their changed basis calls for further work.

#### G.13:4.4 - Interfaces — minimal I/O standard (conceptual; kit‑only)

| ID   | Interface   | Consumes  | Produces   |
| ---- | ----------- | --------- | ---------- |
| **G.13‑1 `Register_ExternalIndex`**  | Register `ExternalIndexCard@Context` | Provider metadata, scope, **ExternalEdition**, freshness, entityOfConcern anchor   | `ExternalIndexCard@Context` (+ UTS row when published)   |
| **G.13‑2 `Map_ClaimsToFPF`**   | Apply `ClaimMapperCard@Context`   | Source records and passages, exact index and mapper card editions, `MappingPolicyRef`, optional `PlaneMapRef`/`ScaleEmbeddingSpecRef`, optional EvidenceGraph hooks | Requested outputs among `ClaimSheet@Context`, `BridgeHints`, `SoSFeatureSet@Context` and UTS proposals |
| **G.13‑3 `Derive_SoSFeatures`**  | Produce CHR‑typed SoS features  | ClaimSheets / external signals refs, exact transform and limits, CHR typing refs, legality proof hooks | `SoSFeatureSet@Context` (CHR‑typed; provenance pinned)   |
| **G.13‑4 `Publish_InteropSurface`**  | Publish interop summary | outputs of G.13‑2/‑3, UTS refs | `InteropSurface@Context` (+ UTS rows/twins) |
| **G.13‑5 `Emit_IndexTelemetryPin`** | Emit refresh input  | edition/policy changes + scope + payload pins  | telemetry to `G.11` (typed causes + payload pins)   |
| **G.13‑6 `Wire_To_SoTA_Pack`** | Provide shipping hook  | `InteropSurface@Context` + citations to upstream artefacts  | `G.10` pack hooks (as cited payload; no serialisation mandated)  |

