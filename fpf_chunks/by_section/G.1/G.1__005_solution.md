---
chunk_kind: "child"
pattern_id: "G.1"
pattern_title: "Author a Reusable CG-Frame Generator and Selector Kit"
section_id: "G.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/G.1/G.1__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "G.1 — Author a Reusable CG-Frame Generator and Selector Kit"
  - "G.1:4 — Solution"
line_start: 158706
line_end: 159034
dependencies:
  - "A.10"
  - "A.15.2"
  - "A.15.3"
  - "A.19.CN"
  - "C.17"
  - "C.18"
  - "C.19"
  - "C.23"
  - "E.10"
  - "E.19"
  - "E.8"
  - "G.0"
  - "G.10"
  - "G.11"
  - "G.2"
  - "G.3"
  - "G.4"
  - "G.5"
  - "G.Core"
keywords:
  - "CGFrameLibraryId"
  - "CGKitId manifest"
  - "RSCR linkage surfaces"
  - "RefreshReadinessCardId"
  - "ShortlistId"
  - "SoTA_SetId"
  - "UTS/Name Cards"
  - "VariantPoolId"
  - "and set-result scaffold"
  - "edition pins"
  - "generator"
  - "generator chassis"
  - "selector"
  - "set-result outcome"
  - "set-return selection"
  - "shipping and refresh boundaries"
  - "six-card kit (M1-M6)"
---

### G.1:4 - Solution

#### G.1:4.1 - G.Core linkage (normative)

```
// Canonical form: see G.Core (Nil‑elision + Expansion rule for profiles/sets/pin‑sets).
GCoreLinkageManifest := ⟨
  CoreConformanceProfileIds := {
    GCoreConformanceProfileId.PartG.AuthoringBase,
    GCoreConformanceProfileId.PartG.TriStateGuard,
    GCoreConformanceProfileId.PartG.UTSWhenPublicIdsMinted,
    GCoreConformanceProfileId.PartG.ShippingBoundary
  },

  CorePinSetIds := {
    GCorePinSetId.PartG.AuthoringMinimal,
    GCorePinSetId.PartG.CrossingVisibilityPins
  },

  // Prefer sets; use deltas for pattern‑specific additions.
  RSCRTriggerSetIds := { GCoreTriggerSetId.SoTAHarvestSynthesis },
  RSCRTriggerKindIds := { RSCRTriggerKindId.BaselineBindingEdit },

  // Kit identifiers governed by this pattern (the “six cards”).
  CorePinsRequired := {
    SoTAPaletteDescriptionId,
    SoTA_SetId,
    VariantPoolId,
    ShortlistId?,                        // only for a separately identified shortlist
    CGFrameLibraryId,
    RefreshReadinessCardId,
    CGKitId,

    // Local pointer-map surface for vocabulary + observables-to-CHR anchoring.
    // (May cite `G.0:CG‑Spec.ReferenceMap`; do not duplicate semantics.)
    ReferenceMap,

    // M6 identifies the regression tests (§4.2.6, CC‑G1‑07). Repeat the ids here only if needed.
    RSCRTestId[]?,

    // For a planned baseline, identify the A.15.2 WorkPlan and local locator; add declaration ref, member designator and plan-local filling-row locator when A.15.3 applies.
    WorkPlanRef[]?
  },

  // Consumed defaults (each default cites the governing definition listed in `G.Core.DefaultGoverningDefinitionIndex`).
  DefaultsConsumed := {
    DefaultId.GammaFoldForR_eff,   // governing definition: CC‑G5.4
    DefaultId.PortfolioMode,       // governing definition: CC-G5.23
    DefaultId.DominanceRegime      // governing definition: CC‑G5.28
  }
⟩
```

**Citation rule (normative):** `CC‑GCORE‑*`, `RSCRTriggerKindId.*`, and `DefaultId.*` semantics are governed by their canonical definitions: primarily `G.Core`, and for the defaults above the definitions listed in `G.Core.DefaultGoverningDefinitionIndex`. `G.1` MUST NOT restate or redefine those semantics.

#### G.1:4.2 - Six‑module generator chassis (normative)

**Core artefact:** `CGFrameReadyGeneratorKit := ⟨M1, M2, M3, M4, M5, M6⟩`, where each `Mi` is a **card** with an explicit I/O surface and stable identifiers.
`CGKitId` identifies the versioned **kit manifest** (`CG‑Kit@CG‑Frame`) that lists the six card ids and the minimal wiring pins needed to treat the chassis as a reusable unit (this is **not** a shipping pack; shipping remains governed by `G.10`).

Start with the result users must obtain on successive uses. For a shortlist, work back to what makes a candidate eligible, which source, transformation or generator can supply each needed alternative, and which source claims establish those properties. If the receiving work is only to declare agreed members, use G.5:4.4b to trace their inclusion to the agreement. An agreement can supply the members without generating or shortlisting candidates. In a reusable kit, describe separately any future choice its users will actually make. To find what the kit can fix across jobs, take an input to the inclusion rule, selection or comparison and vary it within the agreed scope. Try a change that could reverse a verdict or undermine its grounds. Repeat for inputs that can change together. Trace each consequential difference to the source that could establish it. A rule or bound for the whole range can let you dispense with a local observation. Identify what has to be supplied afresh and any choice left to the user. Group the jobs by what that user can tell when they must commit. In each group, compare what would qualify on each job. If one alternative suffices, look for one they may use in all those jobs. If the kit must give the exact set, check for a difference in membership. Now go back to when candidates have to be prepared. Which requests can still arrive after that preparation? For a short complete inventory, list for each group the candidates that work throughout it. Use what the selector will be able to distinguish at that later choice. If preparing a different pool can change what the selector learns or what still qualifies, work out the groups and lists for each proposed preparation. To supply one answer when only the prepared pool is available, prepare a pool containing at least one candidate from every such list. A missed list leaves the selector without an answer. If the selector can identify the right list and find a prepared member in time, that member works for the group. If the selections are linked, check that one permitted selection rule can supply a suitable member in every group. To leave the selector every eligible choice, prepare every option due on any request still possible. At the later choice, can the selector tell for each option whether it is eligible? If two jobs still look alike but differ on this point, having the option ready cannot by itself supply that distinction. In either case, check that the same generation plan can supply the pool in time and that preparing it leaves the promised options usable. Where a distinction is needed, show who can obtain it in time, which card carries it and how it affects selection. If it cannot be made, state what the kit can still deliver. When the intended result depends on a combination, identify the candidate at that scale and the conditions under which its parts can work together. Constituents that qualify separately can still form an ineligible combination.

The chassis inventories the cards and their connections so readers can view them together. The specifications it cites define CN, CG, CHR, CAL and selection semantics.

**What M4 records.** A kit can describe this card before anyone selects candidates. M4 carries the outcome of `G.5` under its own kind. For G.5-3 selection, identify the grounded method or generator rows behind the candidates. Other proposals can enter a pool without qualifying for that operation. Distinguish a returned set, a handoff, abstention and a justified escalation (G.5 §4.4b). When the recipient needs a declaration of members already agreed for joint use, retain the `JointUseSet` designation and its inclusion basis.

Give the M4 card a stable identity in the kit. Add `ShortlistId` when a delivered shortlist needs its own identity. Preserve the rationale and the audit references required for the receiving use (`SCRId` for a G.5 audit, `DRRId` or `PathId/PathSliceId` when applicable). Add assurance records for a named assurance claim. When reproducibility depends on a front or an archive, retain the applicable ε-front parameters or archive snapshot (C.18) with the G.5 result. Cite any C.19 policy it relies on. Section G.1:4.2.4 describes the shortlist branch.



##### G.1:4.2.1 - M1 — CG‑FrameContext Card (scope anchor)


**Governs (kit surface):**

* `CG‑FrameContext` and its **binding pins**:

  * `entityOfConcern`, the entity or targets judged, with the `GroundingHolon` and `ReferencePlane` required by the frame (`PartG.AuthoringMinimal`); a test site can ground claims about different targets.
  * `CNSpecRef.edition`, `CGSpecRef.edition` *(pin set: `PartG.AuthoringMinimal`)*
  * `ReferenceMap` *(cite `G.0:CG‑Spec.ReferenceMap`; do not duplicate semantics)*
  * any declared crossing/policy pins *(pin set: `PartG.CrossingVisibilityPins`)*

**Purpose:** give every downstream card the same scope anchor. If the receiving criteria or comparison basis are not yet established, obtain them through `G.0:4.5.1` before binding M1; reuse an adequate existing frame.

**Notes:** any spec-legality content is **cited** via `A.19.CN (CN‑Spec)` and `G.0 (CG‑Spec)` (delegation target: `CC‑GCORE‑CN‑CG‑1` via `CC‑G1‑CoreRef`); this card does not introduce a local “mini‑spec”.



##### G.1:4.2.2 - M2 — SoTA_Set@CG‑Frame (harvester output card)


**Governs (kit surface):**

* `SoTAPaletteDescriptionId` and `SoTA_SetId` bound to `CG‑FrameContext`
* explicit provenance anchors for the set (via `A.10`), and any published UTS stubs/rows when applicable

**Governing pattern.** `G.2` defines the harvesting discipline and the SoTA-pack payload.
M2 binds the harvested set to the chassis. When a use relies on coverage, cite G.2's `CoverageJudgementRef` with its HarvestPolicy basis, counted units and receiving question. M2 supplies no alternative family count.



##### G.1:4.2.3 - M3 — VariantPool (candidate inventory + emitter trace)

**Where could a first candidate come from?** Choose a task the kit must cover. Work back from a required result to an operation that would supply it. Look in the accounts from M2 for a practice that already supplies this or part of it. Trace the proposed way forward through the local conditions of use. If a step is missing, look for another contributor or change where the work passes from one participant to the next (C.38 §4.1). For a missing operation use C.39.INV §4.1. Try the whole proposal on the original task and any earlier uses the change could disrupt. Check the terms still in force. Describe the way of generating candidates separately from the inventory below (§4.4).

**What if all the proposals fail for the same reason?** Take a use the kit must serve. Where would the work first stop without the rejected means? [Look for another source of the effect needed there](https://fpf.tools/C.40.NU:4.2). Can the user capture it where an earlier step already produces it? Could [one action serve across all the situations](https://fpf.tools/C.39.INV:4.1) that the blocked step was meant to distinguish? Check whether the distinction itself is owed. Check the alternative together with the rest of the work. For repeated use, show how the kit can supply such an option and how the user can recognise when it applies. One option can cover several requests that the user cannot tell apart in time. A promise to return every eligible option requires recovering the differences in membership too.


**Governs (kit surface):**

* `VariantPoolId` bound to `CG‑FrameContext`
* source, applicable edition and grounds for including each candidate in the pool. For a candidate generated for this pool, also retain the actual emitter, `EmitterPolicyRef` and applicable method or generator references. To replay a selection retain the exact pool or enough to regenerate it, including inputs, consequential ordering and random choices. Recover the selection rule and its other inputs separately (§4.4.2). For an imported proposal, distinguish its origin, where known, from the work of selecting it for this pool. Attribute a choice to a particular participant on evidence of that participant’s contribution.
* optional, per‑candidate **assurance preview pointers** (e.g., `PathSliceId?` and/or `SCRId?` when early assurance is recorded) and optional **QD/Open‑Ended scaffolding stubs** (only when introduced by explicit `GPatternExtension` blocks)

**Guardrails (via G.Core):**

* tri‑state eligibility handling, penalties routing, crossing visibility, and set‑return constraints are not defined here; they are enforced via `G.Core` conformance.

**Governing pattern for method payload:** method‑specific emitter semantics remain in their governing definitions, cited through `Extensions` (e.g., the relevant `C.17`, `C.18`, and `C.19` definitions).
The M3 core MUST remain a method‑agnostic inventory.




##### G.1:4.2.4 - M4 — Shortlist (selector output)

Use this branch of M4 when the recipient needs a shortlist. A completed selection may return an empty shortlist under its criteria. If an entry gate or another required condition blocks selection itself, report the grounds for abstention with no selection result. If authorized to narrow the task, check all grounds still needed for that use and retain the restriction (G.5 §4.2, S3). One or several candidates may also qualify. Pin `ShortlistId` when the delivered shortlist is independently identified. For another selector outcome or a declaration for joint use, use the M4 conditions in G.1:4.2.



##### G.1:4.2.5 - M5 — CG‑FrameLibrary (published bindings index)


**Governs (kit surface):**

* `CGFrameLibraryId` bound to `CG‑FrameContext`
* an index of referenced CG‑Frame artefacts ready for reuse:

  * CHR/CAL/LOG bundles (by their ids; semantics governed by `G.3`, `G.4`, `G.8`)
  * published identifiers (UTS rows, Name Cards) per Part‑F governing definitions
  * additional Part‑F binding surfaces (e.g., RoleDescription templates, Concept‑Set rows) by ids locating those surfaces under their governing definitions
  * RSCR test identifiers (e.g., from `F.15`) and worked examples (where applicable)

**Boundary:** M5 is a **kit/library surface**, not shipping. If a shipped pack is needed, governing-definition assignment is `G.10`.



##### G.1:4.2.6 - M6 — RefreshReadiness Card (telemetry hooks + wiring)


**Governs (kit surface):**

* `RefreshReadinessCardId` bound to `CGFrameLibraryId` (and thus to `CG‑FrameContext`)
* `CGKitId` identifies the versioned kit manifest that binds `M1…M6` into a single reusable unit. The manifest MUST enumerate the card ids and MAY cite deprecations or edition changes issued under the governing definitions.
* declared telemetry hooks (what signals are observed, with what pins)
* the changes to watch and the checks they could reopen. Start from a rule, finding or input a selection, generation step or declaration could depend on. Include what might have kept a candidate out of the pool. Try a revision that could alter the result or its grounds. Trace it to the affected uses. Record the corresponding `RSCRTriggerKindId` values under G.Core §4.3 with the minimum required payload pins. For a planned baseline, include the `A.15.2` WorkPlan reference and its local baseline locator; filling an independently declared position under `A.15.3` also requires the governing declaration reference, member designator and plan-local filling-row locator.

**Boundary:** orchestration semantics are governed by `G.11`.
M6 prepares *refresh‑readiness metadata* and wiring stubs; it does not define scheduling/priority heuristics.

#### G.1:4.3 - Minimal I/O surface (normative)

| Module | Consumes                                                                    | Produces                                                                               |
| ------ | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| M1     | CG‑Frame brief + `entityOfConcern` + `CNSpecRef/CGSpecRef` (edition‑pinned) | `CG‑FrameContext` + context pins                                                       |
| M2     | discovery inputs + inclusion criteria *(via G.2)*                           | `SoTA_SetId` (+ provenance anchors; optional UTS stubs/rows)                           |
| M3 | `SoTA_SetId`, local constraints, sources of imported candidates and generating methods, inputs and policy pins for generated candidates *(via Extensions)* | `VariantPoolId` with candidate provenance and, where applicable, method payload via Extensions |
| M4 | For selection, the grounded pool and other S3 inputs (§4.4.2). For a declaration, the established members and their inclusion basis | G.5 outcome in its own kind with the applicable references. Include `ShortlistId` for an identified shortlist. |
| M5 | References to reusable cards, applicable CHR/CAL/LOG bundles and UTS names. For a reported run, link the actual result | `CGFrameLibraryId` for the published bindings. |
| M6     | M1–M5 references, including the library id, telemetry hooks, applicable freshness and decay policies, and RSCR tests                 | `CGKitId` + `RefreshReadinessCardId` (wiring to `G.11`; no orchestration governance)    |

#### G.1:4.4 - Extensions (pattern‑scoped; non‑core)

All method/discipline/generator specifics MUST be expressed as `GPatternExtension` blocks.

> Guard: `G.1:Ext.*` are **PatternScopeId** values (internal, pattern‑scoped), not new patterns and not new `PatternId`.



##### G.1:4.4.1 - GPatternExtension — `G.1:Ext.HarvesterWiring`


**PatternScopeId:** `G.1:Ext.HarvesterWiring`
**GPatternExtensionId:** `HarvesterWiring`
**GPatternExtensionKind:** `GeneratorSpecific`
**GoverningPatternId:** `G.2`
**Uses:** `{G.2}`
**⊑/⊑⁺:** `∅`
**RequiredPins/EditionPins/PolicyPins (minimum):**

* `SoTAPaletteDescriptionId`
* `SoTA_SetId`
* `CoverageJudgementRef` and its `HarvestPolicyRef` when coverage is consumed
* `ClaimSheetId[]` / `BridgeMatrixId` *(as referenced by the chosen G.2 pack form)*
* `CNSpecRef.edition`, `CGSpecRef.edition` *(required here by M1 under `GCorePinSetId.PartG.AuthoringMinimal`)*

**RSCRTriggerSetIds:** `{GCoreTriggerSetId.SoTAHarvestSynthesis}`
**Notes (wiring‑only).** `G.2` defines harvesting semantics, including living-review funnels, inclusion policy families and SoS indicator families.



##### G.1:4.4.2 - GPatternExtension — `G.1:Ext.ShortlistWiring`


**PatternScopeId:** `G.1:Ext.ShortlistWiring`
**GPatternExtensionId:** `ShortlistWiring`
**GPatternExtensionKind:** `MethodSpecific`
**GoverningPatternId:** `G.5`
**Uses:** `{G.5, G.4}`
**⊑/⊑⁺:** `∅`

**RequiredPins/EditionPins/PolicyPins (minimum):**

* `ShortlistId` for an identified shortlist. On abstention preserve the reason in the audit instead.
* `SCRId` for a G.5 audit. Include assurance only for a named assurance claim under B.3.
* `DRRId?` *(only when a decision‑rationale artefact is minted)*
* for `G.5-3 Select`, the exact `TaskSignatureRef`, candidate row refs and effective S3 inputs for replay (G.5 §4.2)
* for that selection with G.4 gates, the matching `TaskMapRef` and its clause references. For an already established set use `G.5-6` with its own inclusion basis.
* any explicit selector policy pins *(policy‑id/ref; defined by the governing pattern)* when not defaulted (the omitted default cites its governing definition through `G.Core.DefaultGoverningDefinitionIndex`)

**Notes (wiring‑only).** M4 binds its output to the `G.5` selector/dispatcher kernel.



##### G.1:4.4.3 - GPatternExtension — `G.1:Ext.CreativityCHR`


**PatternScopeId:** `G.1:Ext.CreativityCHR`
**GPatternExtensionId:** `CreativityCHR`
**GPatternExtensionKind:** `DisciplineSpecific`
**GoverningPatternId:** `C.17`
**Uses:** `{C.17, G.3}`
**⊑/⊑⁺:** `∅`
**RequiredPins/EditionPins/PolicyPins (minimum):**

* `CHRPackId?` *(if creativity characteristics are published/typed)*
* edition/policy pins required by the chosen creativity characteristic set (governed by `C.17`)

**Notes (wiring‑only):** `G.1` only records which creativity characteristics are used for M3/M4 wiring; legality/typing lives in the CHR governing definitions.



##### G.1:4.4.4 - GPatternExtension — `G.1:Ext.NQD`


**PatternScopeId:** `G.1:Ext.NQD`
**GPatternExtensionId:** `NQD`
**GPatternExtensionKind:** `MethodSpecific`
**GoverningPatternId:** `C.18`
**Uses:** `{C.18, C.19}`
**⊑/⊑⁺:** `∅`
**RequiredPins/EditionPins/PolicyPins (minimum):**

* `DescriptorMapRef.edition`
* `DistanceDefRef.edition`
* `InsertionPolicyRef` *(policy id / ref, as defined by the governing definition)*
* `TaskSignatureRef?` *(when QD is enabled via TaskSignature flags/traits rather than by an external switch)*
* `DHCMethodRef.edition?` *(when illumination/coverage summaries are pinned to a method)*
* `EmitterPolicyRef` *(policy‑id/ref; identifies the chosen emitter policy under its governing definition, e.g., `C.19` when E/E‑LOG is used)*

**RSCRTriggerKindIds:** `{RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.TelemetryDelta, RSCRTriggerKindId.FreshnessOrDecayEvent}`

**Notes (wiring only).** For quality-diversity search, use `C.18` for the generation account, archive and front and `C.19` for the live pool policy. Use the generator’s own method to produce variants. Recover the actual candidates and grounds for the shortlist. Repeating generation itself requires the operative inputs and choices, including any dependence on order.



##### G.1:4.4.5 - GPatternExtension — `G.1:Ext.OpenEndedFamilyWiring`


**PatternScopeId:** `G.1:Ext.OpenEndedFamilyWiring`
**GPatternExtensionId:** `OpenEndedFamilyWiring`
**GPatternExtensionKind:** `GeneratorSpecific`
**GoverningPatternId:** `G.2` *(family semantics are governed by SoTA cards; this block only wires pins; selector-side wiring is governed by `G.5`.)*
**Uses:** `{G.2, G.5, C.19, C.23}`
**⊑/⊑⁺:** `∅`
**RequiredPins/EditionPins/PolicyPins (minimum):**

* `GeneratorFamilyId[]`, with exact `GeneratorFamilyRowRef[]` for G.5 selection
* `TransferRulesRef.edition` *(mandatory when Open‑Ended is enabled)*
* `EnvironmentValidityRegionRef?`
* `CoEvoCouplerRef[]?`
* `SoSLogBranchId[]?` *(when validity of generated tasks is gated by explicit branches)*

**RSCRTriggerKindIds:** `{RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.TelemetryDelta, RSCRTriggerKindId.FreshnessOrDecayEvent}`

**Notes (wiring‑only).** Open-ended selection concerns `{environment, method}` pairs. Bind each environment to the method actually supported there. Preserve the family rows (`G.5:Ext.OpenEndedFamilyWiring`).



##### G.1:4.4.6 - GPatternExtension — `G.1:Ext.RefreshWiring`


**PatternScopeId:** `G.1:Ext.RefreshWiring`
**GPatternExtensionId:** `RefreshWiring`
**GPatternExtensionKind:** `GeneratorSpecific`
**GoverningPatternId:** `G.11`
**Uses:** `{G.11}`
**⊑/⊑⁺:** `∅`
**RequiredPins/EditionPins/PolicyPins (minimum):**

* `RefreshReadinessCardId`
* `RSCRTestId[]`
* canonical `RSCRTriggerKindId[]` to watch. For an actual event record the established causes and their scope and pins (G.Core §§4.2–4.3). Keep aliases as labels.

**RSCRTriggerSetIds:** `{GCoreTriggerSetId.RefreshOrchestration}`
**Notes (wiring‑only):** M6 declares readiness and wiring; orchestration semantics (queueing, prioritisation, cadence) are governed by `G.11`.



##### G.1:4.4.7 - GPatternExtension — `G.1:Ext.ShippingWiring`


**PatternScopeId:** `G.1:Ext.ShippingWiring`
**GPatternExtensionId:** `ShippingWiring`
**GPatternExtensionKind:** `GeneratorSpecific`
**GoverningPatternId:** `G.10`
**Uses:** `{G.10}`
**⊑/⊑⁺:** `∅`
**RequiredPins/EditionPins/PolicyPins (minimum):**

* `CGFrameLibraryId`
* `SoTAPaletteDescriptionId`, `SoTA_SetId`
* `CHRPackId?`, `CALPackId?`, `SoS‑LOGBundleId?`, `ParityReportId?` *(as present in the library index)*
* `EvidenceGraphId?`, `BridgeMatrixId?`, `BridgeCalibrationTableId?` *(when cited by the shipped artefacts)*
* `UTSRowId[]?` *(when any public ids are minted/published)*
* `WorkPlanRef[]?` with local baseline locators *(when a planned baseline is cited by the shipment surface under `A.15.2`)*; include the governing declaration reference, member designator and plan-local filling-row locator when `A.15.3` applies

**Notes (wiring‑only).** When shipping any of the kit’s artefacts, record the minimum wiring from the chassis/library index to `G.10` for that shipment.

