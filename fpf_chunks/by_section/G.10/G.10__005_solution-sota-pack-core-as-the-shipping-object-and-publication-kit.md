---
chunk_kind: "child"
pattern_id: "G.10"
pattern_title: "SoTA Pack Shipping"
section_id: "G.10:4"
section_title: "Solution — SoTA‑Pack(Core) as the shipping object and publication kit"
source_path: "FPF-Spec.md"
output_path: "by_section/G.10/G.10__005_solution-sota-pack-core-as-the-shipping-object-and-publication-kit.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "G.10 — SoTA Pack Shipping"
  - "G.10:4 — Solution — SoTA‑Pack(Core) as the shipping object and publication kit"
line_start: 163307
line_end: 163596
dependencies:
  - "A.10"
  - "A.15.3"
  - "C.18"
  - "C.21"
  - "E.18"
  - "E.5.2"
  - "F.17-F.18"
  - "G.11"
  - "G.12"
  - "G.12-G.13"
  - "G.13"
  - "G.2"
  - "G.2-G.9"
  - "G.3"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.8"
  - "G.9"
  - "G.Core"
keywords:
  - "AuditPins"
  - "CrossingBundle"
  - "MOOManifest"
  - "PathId/PathSliceId"
  - "PortfolioRosterId"
  - "RSCR wiring"
  - "SoTA-Pack(Core)"
  - "UTS publication"
  - "edition pins"
  - "no semantic respecification"
  - "notation-independent pack"
  - "pack-boundary governing definition"
  - "parity pins"
  - "selector-ready publication surface"
  - "shipping"
  - "telemetry pins"
---

### G.10:4 - Solution — `SoTA‑Pack(Core)` as the shipping object and publication kit

A `SoTA‑Pack(Core)` cites each upstream artefact it includes by stable ID or reference. The pack is independent of notation. It supplies the minimum pins its receiving uses need for selection, audit or refresh. These include applicable path citations and crossing bundles for audit and typed RSCR triggers for refresh.

#### G.10:4.1 - G.Core linkage (normative)

**Builds on:** `G.Core` (Part‑G core invariants; Default Governing Definition Index citation)

**GCoreLinkageManifest (G.10)** *(normative; expands per `G.Core:4.2`; `Nil‑elision` applies)*
Under `Nil‑elision`, compute the effective obligations, pins and triggers as `union(expand(sets), explicit deltas)`.

* `CoreConformanceProfileIds` := `{GCoreConformanceProfileId.PartG.AuthoringBase, GCoreConformanceProfileId.PartG.TriStateGuard, GCoreConformanceProfileId.PartG.UTSWhenPublicIdsMinted, GCoreConformanceProfileId.PartG.ShippingBoundary}`

* `RSCRTriggerSetIds` := `{ GCoreTriggerSetId.RefreshOrchestration }`
  *(payload pins as applicable: `PackId(UTS)`, `PackRef.edition`, `publicationScopeId`, `CNSpecRef.edition`, `CGSpecRef.edition`, `PlanItemRefs := ⟨WorkPlanRef, planLocalContentLocator⟩[]`, `AuditPins`, `UTSRowId[]`, `PathId/PathSliceId`, crossing policy pins, `TelemetryPinIds`, relevant upstream artefact ids)*

* `DefaultsConsumed` := `{ DefaultId.PortfolioMode, DefaultId.DominanceRegime, DefaultId.GammaFoldForR_eff }`
  *Resolve their definitions through `G.Core.DefaultGoverningDefinitionIndex`.*

* `CorePinSetIds` := `{ GCorePinSetId.PartG.AuthoringMinimal, GCorePinSetId.PartG.CrossingVisibilityPins }`

* `CorePinsRequired` *(pattern delta; pin names only; id‑valued unless noted)* := \{
  `PackId(UTS)`, `PackRef.edition`,
  `publicationScopeId`,
  `contextSliceId?`,
  `PlanItemRefs := ⟨WorkPlanRef, planLocalContentLocator⟩[]?` *(WorkPlanning planned baseline refs)*,
  `AuditPins` *(pack‑level pin bundle: edition pins (only on `…Ref.edition`), policy‑ids, UTS/Path pins; ids only)*,
  `UTSRowId[]`,
  `PathId[]?`, `PathSliceId[]?`,
  `CrossingBundleIds := CrossingBundleId[]?`,
  `TelemetryPinIds := TelemetryPinId[]?`,
  `PortfolioRosterId?`,
  `MOOManifestId?` *(method‑of‑obtaining‑output disclosure; conceptual object id)*
  \}


* `TriggerAliasMapRef` := `∅` *(canonical trigger ids are used without aliases)*

> **Mode-specific definition pins.** Use the applicable `GPatternExtension` blocks in `G.10:4.6` for additional QD/OEE/interop pins.

#### G.10:4.2 - `SoTA‑Pack(Core)` object model (normative; notation‑independent)

Identify the shipment by `PackId(UTS)` and `PackRef.edition`. Changing the shipment can leave every cited UTS row unchanged. Preserve the editions of the cited rows separately.

```
SoTA‑Pack(Core) :=
⟨
  PackId(UTS), PackRef.edition,
  publicationScopeId,
  contextSliceId?,
  CG-FrameContext?,           // when a CG frame governs the shipment or cited use
  entityOfConcern, GroundingHolon?, ReferencePlane, // subject of the pack-level claim, empirical ground when used, and plane

  // Governing spec refs (refs + edition pins; semantics governed by their patterns)
  CNSpecRef? := ⟨A.19 ref, CNSpecRef.edition⟩,
  CGSpecRef? := ⟨G.0 ref,  CGSpecRef.edition⟩,

  // Selector-facing selection/parity roster token (conceptual; no formats mandated)
  PortfolioRosterId?,        // produced by `G.10‑1` as part of composition; may cite ε and the applicable pinned regime/mode refs

  // Cited payload packs/kits: resolve each claim’s subject through its own reference. One pack may carry a report on a pump and a comparison of inspection methods tested there.
  SoTAHarvestPackId?          // e.g., G.2 output id
  CHRPackId?                  // G.3 output id
  CALPackId?                  // G.4 output id
  EvidenceGraphId?            // G.6 output id
  BridgeMatrixId?             // G.2/G.7 cited id
  BridgeCalibrationTableId?   // G.7 output id
  SoSLOGBundleId?             // G.8 output id
  ParityReportId?             // G.9 output id
  DashboardSliceId?           // G.12 output id (optional)
  InteropSurfaceId?           // G.13 output id (optional)

  // Path citation surface (ids only; semantics governed by A.10/G.6)
  PathIds := PathId[]?,
  PathSliceIds := PathSliceId[]?,

  // Planned baseline + audit pins (P2W-aware; ids only)
  PlanItemRefs := ⟨WorkPlanRef, planLocalContentLocator⟩[]?,
  AuditPins := { id pins… },                 // includes pack and source editions on `…Ref.edition`; includes policies, UTS/Path pins, crossing pins

  // Crossing visibility surface (per GateCrossing; ids only)
  CrossingBundleIds := CrossingBundleId[]?,

  // Telemetry hooks for refresh planning (ids only; PathSlice-keyed; policy-id pinned)
  TelemetryPinIds := TelemetryPinId[]?,

  // Method-of-obtaining-output (MOO) disclosure (conceptual; ids only)
  MOOManifestId?,

  Notes?
⟩
```

`PlanItemRefs`, when present, resolve the exact U.WorkPlan episteme and locate the baseline content inside it. For A.15.3 content, the locator uses that WorkPlan's `planItemDesignator` and any needed `rowDesignator`; it gives the item or row no independent identity or edition. An A.15.2 baseline stays plan content when it reuses no declaration member. A changed plan must not silently replace the earlier reference carried by the shipped pack.

##### G.10:4.2.1 - Portfolio roster (normative; pack-governed; governing-definition delegating)

`PortfolioRosterId` identifies the **selector-facing** roster. `PortfolioRoster@Context` records its citations and bindings inside the shipped publication form. It is not a kind of publication face, publication form, interop publication form or carrier.

The roster MUST NOT redefine selection or selected-set semantics (`G.5`) or parity semantics (`G.9`). Mode-specific definition pins for QD, OEE or interop come only from `G.10:Ext.*` blocks.

```
PortfolioRoster@Context :=
⟨
  PortfolioRosterId,
  PackId(UTS), PackRef.edition,
  CG-FrameContext?,          // for a roster under a CG frame
  entityOfConcern,

  // Selector operation and default-resolution support
  portfolioMode?,
  dominanceRegime?,
  ε?,

  // For a shipped selector outcome give the declaration or its exact reference
  selectorOutcomeRef?,         // G.5 §4.4c, including the basis and next use
  selectorOutcomeKind?,
  setResultFamily?,
  handoffKind?,
  subjectKind?,
  sourceSetFamily?,
  derivedViewKind?,
  sourceSetComposition?,
  basePaletteRef?,
  lensId?,
  shortlistId?,
  promotionPolicyRef?,
  retentionIntent?,

  // Selector-facing roster + provenance hooks (ids only)
  MethodFamilyRowRefs := MethodFamilyRowRef[]?,
  GeneratorFamilyRowRefs := GeneratorFamilyRowRef[]?,
  ParityReportId?,
  SCRId[]?, DRRId[]?,

  // Pin reuse: prefer referencing the enclosing pack’s AuditPins bundle
  AuditPins?,
  Notes?
⟩
```

For family rows, cite G.5 `MethodFamilyRowRef = <MethodFamilyId, rowEdition>` and `GeneratorFamilyRowRef = <GeneratorFamilyId, rowEdition>` values. A lineage id alone cannot replay the selected membership or grouping basis; each row ref resolves its immutable source edition.

Shipping these references neither admits the members nor creates their grouping. Preserve the row's G.5 local or public registry-identity contract. A visible project-local row is not automatically a public registry entry; intentional public registration adds S1/S1′ naming and UTS duties. G.10's independently applicable pack-shipping requirements and E.24.PUB availability conditions still apply.

*Presence rule:* Provide `PortfolioRosterId` for a selection or parity result offered for selector use. An inputs-only or audit-only shipment may omit the roster. Supply the records needed for the claimed audit (§8).

The `selectorOutcomeKind`, `setResultFamily`, `handoffKind`, `sourceSetFamily`, `sourceSetComposition`, `derivedViewKind`, `basePaletteRef`, `lensId`, and `shortlistId` fields carry payload metadata or references inside the shipped publication form. They do not define publication face kinds, publication form kinds, interop publication form kinds, or carrier kinds, and the rules of `G.5`, `C.18`, `C.19` and `G.2` remain with those patterns.

**Interpretation constraints (normative by delegation).** `G.Core` conformance requires the applicable CN or CG governing specification and its edition to be cited under its own rule. Preserve each specification and frame required by the shipment or any included use. A purely local declaration outside those conditions needs none merely because it is shipped. It also enforces the shared invariants for crossing visibility and penalty routing, tri-state guards, set returns, the P2W split, defaults and RSCR trigger types (`CC‑G10‑CoreRef`).

#### G.10:4.3 - Shipping procedure (normative)

Work backwards from what the recipient has to do with the shipment. To replay a selection, recover the candidates, the information and rules the selector used and the choices actually made, including any draw that broke a tie (G.5 §4.4a). Take the recipient’s route back through the references. Check that the versions they can obtain supply these inputs. A link to the latest edition can leave an earlier selection impossible to reconstruct. To decide a new case using the same method, the recipient needs the rule, its conditions and a way to obtain the inputs that can change in the new case. A past shortlist with the records needed to reconstruct its selection can meet the first commission while leaving the second open. Reuse one source for both when it supplies both.

**Must the recipient be able to develop the method further?** What did selection settle before they saw the material? Take a step you could skip once the result was secure. What could they revise there? What could prompt them to reconsider it? From what you plan to send, could they find a relevant alternative, devise a comparison and still try it? Follow an earlier rejection back to what it prevented anyone from proposing next. Before access ends, keep a way to [resume that search](https://fpf.tools/C.39.SMS:4.6) where the commission requires it. A way to recover the contribution in time may suffice.

When the result depends on several contributions, trace how the recipient needs to combine them. Include the relations and grounds that allow that combination (§8). For an existence claim, show that at least one member satisfies all the required conditions together. A bound on the overlap can suffice. When the recipient also needs to identify or verify a particular member, supply the evidence linking all those findings to it. To establish absence, cover the whole claimed range or give a reason that rules out every possible witness. A retained subset may suffice for one direction alone (§7 and G.8 §6). Deliver a separate source directly when that is all the recipient needs. For a pack, preserve the cited definitions as follows:

1. **S‑1 — Gather & pin.** Collect upstream artefact ids and verify the **required pins** implied by the linkage manifest (edition pins, policy pins, UTS/Path pins).
2. **S‑2 — Compose `SoTA‑Pack(Core)` + MOO disclosure.** Assemble the pack object. For shipped outcomes intended for downstream use, attach a **`MOOManifest`** with the applicable method, mechanism and policy ids and editions supported by the record. For an agreed set, cite the basis on which its members were included. A decision can establish the membership even when its proposer is unknown. Identify any missing execution or policy evidence that the recipient needs for a requested replay. Keep semantics with the governing definitions.
3. **S‑3 — Give the selector a roster.** For a selection or parity result offered for selector use supply `PortfolioRosterId` with the applicable selection and parity references and pins (§4.2.1). Give or link the complete result. No format is prescribed.
4. **S‑4 — Anchor and publish citations.** Preserve the A.10 source and finding needed for downstream use, including the direct references in a C.23 `AdmissibilityLedger`. Publish or record the `PathId/PathSliceId` when that relied-on finding is addressable under G.6. The same distinction applies when a changed finding reopens a dependent decision.
5. **S‑5 — Expose CrossingBundle.** For each GateCrossing relevant to the shipped artefacts, expose the required `CrossingBundle` references (fail fast on missing or non‑conformant bundles when required).
6. **S‑6 — Emit telemetry pins for refresh planning.** Whenever illumination increases or archive/OEE pin state changes, emit PathSlice‑keyed telemetry with policy‑id and the active `…Ref.edition` pins (and QD `EmitterPolicyRef`/`InsertionPolicyRef` when applicable).
7. **S‑7 — Publish to UTS (twin labels).** Complete S‑8 first where applicable. Mint/refresh UTS Name Cards needed to cite the pack and shipped heads (Tech/Plain twins when required); a claimed cross-context semantic correspondence cites its F.9 relation, separate bounded-use claim and reliance. Retain the loss notes and any G.7 calibration used. Apply E.16-S6 to rows carrying an autonomy claim. A commission to prepare the pack can finish with the prepared edition. To issue it, establish who may release it, make the edition available under E.24.PUB and check access with the intended audience’s permissions. Open the delivered form and follow the references required for that use. Check the content reached against the intended edition. Receipt or use by a particular partner needs evidence for that further claim.
8. **S‑8 — Optional interop citation.** Include the required `G.13` annotations before issue. Pin the external index editions used and cite `InteropSurface@Context`.

#### G.10:4.4 - Interfaces & hooks (selector‑ and audit‑facing)

| ID         | Interface (conceptual)     | Consumes                                                          | Produces                                                |
| ---------- | -------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------- |
| **G.10‑1** | `Compose_SoTA_Pack`        | `G.*` outputs, ComparatorSet, Bridges, editions, SCR/DRR deltas     | `SoTA‑Pack(Core)` (UTS row + surfaces) + `AuditPins` (+ `MOOManifestId?`) (+ `PortfolioRosterId?`) |
| **G.10‑2** | `Publish_UTS`              | `PackId(UTS)`, `PackRef.edition`, `UTSRowId[]`, deprecation/edition‑bump notes       | UTS rows/Name Cards for the pack and shipped heads (incl. twins when required) |
| **G.10‑3** | `Expose_CrossingHooks`     | GateCrossings, lanes/planes/contexts                              | **CrossingBundle** (**E.18:CrossingBundle**) per GateCrossing; **fail** on missing/non‑conformant bundles |
| **G.10‑4** | `Pack_MOO`                 | referenced method/mechanism/policy/edition ids                           | `MOOManifestId` (ids only; governing-definition delegating) |
| **G.10‑5** | `Emit_TelemetryPins`       | Illumination/archive/OEE events                                   | PathSlice‑keyed telemetry: `policy‑id`, `…Ref.edition` (+ QD/OEE pins when applicable) |
| **G.10‑6** | `Publish_PathCitations` | A.10 source with its locator and finding, plus the relevant `PathId` or `PathSliceId` when that finding is addressable under G.6 | The source and finding for the receiving use, with any applicable path or slice citation. This includes a C.23 admission decision or its reconsideration. |
| **G.10‑7** | `Ingest_InteropSurface?`   | (optional) `G.13 InteropSurface@Context`                          | Annotated pack notes citing external‑index editions     |

*Surfaces remain **conceptual** per **E.5.2**; RO‑Crate/ORKG/OpenAlex mappings belong to **Annex/Interop** and do not affect Core conformance.*

> Concrete exports and serialisations fall outside this interface set. Their definitions belong to Annex/Interop. Check conformance against G.10’s notation-independent shipping requirements and the applicable G.Core obligations.

#### G.10:4.5 - Consequence of governing-definition assignment (normative boundary statement)

`G.10` alone defines Part G shipping, by delegation to `CC‑GCORE‑SKP‑1`.
Other `G.x` patterns may produce artefacts that are shipped, but they must not embed shipping obligations; they cite `G.10` shipping surfaces instead.

#### G.10:4.6 - Extensions (pattern‑scoped; non‑core)

All method‑/generator‑/interop‑specific shipping extension declarations live here as `GPatternExtension` blocks.



##### G.10:4.6.1 - GPatternExtension — `G.10:Ext.QDArchiveShippingPins`


- **PatternScopeId:** `G.10:Ext.QDArchiveShippingPins`
- **GPatternExtensionId:** `QDArchiveShippingPins`
- **GPatternExtensionKind:** `MethodSpecific`
- **GoverningPatternId:** `C.18`
- **Uses:** `{C.18, C.21, G.5, G.8, G.11}`
- **⊑/⊑⁺:** `∅`

**RequiredPins/EditionPins/PolicyPins (minimum):**

* `DescriptorMapRef.edition`
* `DistanceDefRef.edition`
* active fields from C.21's DHC replay basis *(only when shipped archive telemetry consumes a C.21 DHC coordinate; carry exactly the fields used rather than a generic method-spec or metric-edition pin)*
* `EmitterPolicyRef` *(policy‑id / ref)*
* `InsertionPolicyRef` *(policy‑id / ref)*
* `CharacteristicSpaceRef` *(for declared partitioning or any other use that depends on the space, including de-duplication or comparison)*
* `characteristicSpaceDescriptionRef: U.EpistemeRef` *(when the shipped use depends on the exact space definition, resolved with `CharacteristicSpaceRef` under A.19:5.1.1.1)*
* `PathSliceId[]` *(to bind telemetry/refresh scope when archive behaviour is present)*

**RSCRTriggerSetIds:** `∅` *(covered by `G.10` core linkage via `GCoreTriggerSetId.RefreshOrchestration`)*

**Notes (shipping-pin discipline):**
* When QD archive fields are shipped, this block specifies their required pins. `C.18` defines the QD archive semantics used here.



##### G.10:4.6.2 - GPatternExtension — `G.10:Ext.OEEShippingPins`


- **PatternScopeId:** `G.10:Ext.OEEShippingPins`
- **GPatternExtensionId:** `OEEShippingPins`
- **GPatternExtensionKind:** `GeneratorSpecific`
- **GoverningPatternId:** `G.5`
- **Uses:** `{G.5, G.11}`
- **⊑/⊑⁺:** `∅`

**RequiredPins/EditionPins/PolicyPins (minimum):**

* `TransferRulesRef.edition`
* `EnvironmentValidityRegion?` *(id/ref; iff a region is declared as part of generator-family support)*
* `PathSliceId[]` *(scope key for refreshable generator telemetry when present)*

**RSCRTriggerSetIds:** `∅` *(covered by the core trigger set)*

**Notes (shipping-pin discipline):**
* `G.5` identifies the generator-family row and its cited open-ended mode. The cited family and transfer rules define that use. The pack carries the pins needed to replay and audit the shipped claim.



##### G.10:4.6.3 - GPatternExtension — `G.10:Ext.InteropCitation`


- **PatternScopeId:** `G.10:Ext.InteropCitation`
- **GPatternExtensionId:** `InteropCitation`
- **GPatternExtensionKind:** `InteropSpecific`
- **GoverningPatternId:** `G.13`
- **Uses:** `{G.13}`
- **⊑/⊑⁺:** `∅`

**RequiredPins/EditionPins/PolicyPins (minimum):**

* `InteropSurfaceId`
* `ExternalIndexRef.edition`
* `ClaimMapperRef.edition`
* `PlaneMapRef.edition?`
* `MappingPolicyRef`

**RSCRTriggerSetIds:** `∅` *(covered by the core trigger set)*

**Notes (shipping-pin discipline):**
* Record the interop surface that contributed to the pack’s provenance. `G.13` governs the crosswalk semantics.

#### G.10:4.7 - Metadata for shipped results and source views

For a shipped selection carry or cite the complete G.5 §4.4c outcome. Recover the members and any grounded order, the keyed entries, named use and conditions for joint inclusion, the handoff content or the actual grounds for abstention or escalation, as applicable. A `shortlistId` alone names the shortlist. Identify the subject, any source set, any operative policies and the grounds and limits of use.

For a derived tradition view, retain `derivedViewKind`, `basePaletteRef` and its declared `qId` or reachability/coverage rule. `portfolioMode` describes selector operation; the declared result kind and source set supply the public label. These fields carry the governing palette, front, archive or selected-set meaning inside the publication. They neither redefine it nor name publication-face, publication-form, interop-form or carrier kinds.


##### G.10:4.7.1 - Worked publication slice

For a selection alongside other results, distinguish the members actually included from the rest of the shipment (§7).

- If the visible surface is one tradition front under the declared `Q`, publish `sourceSetFamily=Front`, `derivedViewKind=TraditionFront`, and identify the palette it was derived from with `basePaletteRef=SoTAPaletteDescriptionId`. Publish `selectorOutcomeKind` only when a G.5 selector outcome is also shipped, and `setResultFamily` only for its `SetResultOutcome` branch.
- If an unordered shortlist is emitted from that derived tradition front, publish `selectorOutcomeKind=SetResultOutcome`, `setResultFamily=Shortlist`, `sourceSetFamily=Front`, `derivedViewKind=TraditionFront`, `basePaletteRef=SoTAPaletteDescriptionId`, and the named `lensId` together.
- If that same shortlisted surface is emitted as one stable public object, also publish `shortlistId=<...>` so a receiver can identify the shortlist by that token.
- If one retained tradition archive view is shown, publish `sourceSetFamily=Archive`, `derivedViewKind=TraditionArchive`, and keep the same `basePaletteRef` recoverable. A G.5 selector outcome, when also shipped, carries its admitted outcome kind and, only for a `SetResultOutcome`, its set-result kind.
- Display order alone leaves a shortlist unranked. For an actual preference order on a shortlist publish `setResultFamily=RankedShortlist`, its basis and any source set used.
- Use `ChoiceSet` only as a mathematical gloss when the shipped object is explicitly one mathematical analysis artifact rather than the public selected set; it is not a `setResultFamily` value.
- Do not publish `sourceSetFamily=TraditionPalette` alone when the visible object is already one derived tradition view; readers need to know which view is on the surface and which base palette it depends on.
- Do not publish `TraditionFront` or `TraditionArchive` as if they were the default meaning of `Tradition`.
- Do not ask `portfolioMode` to tell the reader whether they are seeing one palette, one front, one archive, or one shortlist.

