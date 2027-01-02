---
chunk_kind: "child"
pattern_id: "G.2"
pattern_title: "Harvest and Synthesize SoTA for a CG-Frame"
section_id: "G.2:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/G.2/G.2__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "G.2 — Harvest and Synthesize SoTA for a CG-Frame"
  - "G.2:4 — Solution"
line_start: 159171
line_end: 159494
dependencies:
  - "A.10"
  - "A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW"
  - "A.6.P"
  - "B.3"
  - "C.18"
  - "C.19"
  - "C.21"
  - "E.10"
  - "E.19"
  - "E.8"
  - "F.17"
  - "F.9"
  - "G.0"
  - "G.1"
  - "G.10"
  - "G.11"
  - "G.13"
  - "G.3-G.5"
  - "G.6"
  - "G.7"
  - "G.Core"
keywords:
  - "BridgeMatrix"
  - "DeclaredSubstrateAtlasView"
  - "FlowRecord"
  - "GammaEpistSynthId"
  - "SoTA Synthesis Pack@CG-Frame"
  - "SoTA harvest"
  - "SoTAPaletteDescription"
  - "Tradition"
  - "TraditionAtlasView"
  - "TypedSetViews"
  - "palette-first"
  - "state of the art"
  - "synthesis"
---

### G.2:4 - Solution

#### G.2:4.1 - G.Core linkage (normative)

**Builds on:** `G.Core` (Part‑G core invariants; citation/delegation hub)

**GCoreLinkageManifest (normative).**
*(Canonical form, Nil‑elision, and Expansion rule are defined in `G.Core`.)*

```text
GCoreLinkageManifest := ⟨
  CoreConformanceProfileIds := {
    GCoreConformanceProfileId.PartG.AuthoringBase,
    GCoreConformanceProfileId.PartG.UTSWhenPublicIdsMinted
  },
  RSCRTriggerSetIds := {GCoreTriggerSetId.SoTAHarvestSynthesis},
  CorePinSetIds := {GCorePinSetId.PartG.CrossingVisibilityPins}, // expands only for actual channel/receiving-use conditions under G.Core:4.2.3

  CorePinsRequired := {
    // Scope pins (G.2‑specific)
    CGFrameId, // identifies the exact CG-frame, which is the declared framing episteme; its cited ClaimGraph keeps source and edition, claim regions, EntityOfConcern, comparison basis, and intended use recoverable
    Tradition[],
    entityOfConcern, GroundingHolon?, ReferencePlane, // claim subject, empirical ground when used, and plane
    SoTA_SetId,
    SoTAPaletteDescriptionId,

    // Evidence / provenance pins (G.2‑specific)
    CorpusLedgerId,
    FlowRecordId,
    EvidenceAnchorRef[],
    EvidenceGraphId?,

    // Crossing / synthesis pins (delta beyond CorePinSetIds; only when used)
    GammaEpistSynthId[]?,

    // Edition / policy pins (only when used)
    HarvestPolicyRef?, // required when a coverage judgement is made
    CoverageJudgementRef?, // the pack judgement, required for a relied-on coverage result
    DistanceDefRef.edition?,
    InclusionCriteriaId?,
    ScreeningRubricId?
  },

  DefaultsConsumed := ∅,
  TriggerAliasMapRef := ∅
⟩
```

*(RSCR payload pins: `ClaimSheetId[]`, `SoTA_SetId`, `SoTAPaletteDescriptionId`, `BridgeMatrixId?`, `GammaEpistSynthId[]?`, `UTSRowId[]?`, `DistanceDefRef.edition?`, `HarvestPolicyRef?`, `InclusionCriteriaId?`, `ScreeningRubricId?`, `PathId/PathSliceId?` when path‑citable evidence or a stable freshness window is pinned.)*

**Pattern‑local default.** `G.2` defines this coverage threshold outside the Part‑G-wide `DefaultId` set.

`FamilyCoverageFloorK := 3` *(unless explicitly overridden by `HarvestPolicyRef` and recorded in `FlowRecord`)*. This threshold supplies no counted population or same-family rule; those must be explicit before a coverage judgement. An undefined basis is unassessable, not a measured failure. Whenever coverage is judged, `HarvestPolicyRef` is required even when k uses this fallback; its applicability, receiving question, counted population/scope, grouping and same-family equivalence must be fixed before counting. An override changes k, not the unit or the independent pluralism duties.

**Counted-family basis.** The HarvestPolicy defines which candidates enter the counted population and when two entries represent the same family for this receiving question. Count equivalence classes under that rule. Repeated cards, aliases and source references for one family add zero. A combined method/generator population needs one receiving purpose and an overlap rule: a generator that is also a method is not counted twice unless the policy deliberately defines separate role-qualified units and justifies that interpretation. Freeze this basis before inspecting the count; changing it to turn a failure into three is not a repair of coverage.

The pack's coverage judgement carries the policy/edition, counted units, deduplication basis, the count or supported bounds, k and whether the threshold is met, missed or still open. If assessment is impossible, name the missing basis. Give this existing pack component a local `CoverageJudgementRef` for citation. Meeting k settles the count threshold for this basis. A bound that settles the threshold can leave an exact count still due (§4.3). To conclude that nothing qualifies or that nothing better is available, show why omissions could not change the answer. Evaluate lineage and materially distinct entry plurality separately. Cards and downstream consumers cite this same judgement instead of choosing their own unit. Compare counts across packs only when their bases match, or after an explicitly justified common-basis recount.

#### G.2:4.2 - Kit: `SoTA Synthesis Pack@CG‑Frame` (surface governed by this pattern)

A conforming `G.2` publication produces a **notation‑independent pack** whose internal organisation is free, but whose exported **named components and views** are stable and citable:

Each named component is addressable via a stable **pack‑local identifier** (e.g., `CorpusLedgerId`, `ClaimSheetId`, `FlowRecordId`) for citation and RSCR scoping. If any component is minted/evolved as a **public id**, it is published and cited via `UTSRowId[]` per `CC‑GCORE‑UTS‑1` (delegation).

0. **`SoTA_Set@CG‑Frame`** *(export view; “M2 output” consumed downstream)*
   A read‑optimised view of the harvested candidate set for downstream generators and selectors. The name identifies the harvest. To establish which of these candidates belong on the current front, compare their solutions for the intended use under [E.8 §11](https://fpf.tools/E.8:11). Keep the comparison separate from the harvest (§4.6). Check what an omitted rival could change before extending the claim beyond this set.
   **Constraint (normative):** `SoTA_Set@CG‑Frame` **MUST** be reconstructible from pack components by id. Its coverage result cites the pack's `CoverageJudgementRef`, including its fixed HarvestPolicy basis; the export view does not redefine family membership.

1. **`G.2a CorpusLedger`**
   Ledger of candidate sources. Each row names the exact source and edition, claim region used, triage status (for example, include, park, or retire), evidence locator, and rationale for this CG-frame and receiving use.

2. **`G.2b ClaimSheets[Tradition]`**
   Typed Claim Sheets per `Tradition`, each with:

   * exact source and edition, claim region, effective ReferenceScheme where meaning matters, EntityOfConcern, and comparison basis for the stated use,
   * explicit evidence anchors/citations (A.10 and/or EvidenceGraph refs when available),
   * the currentness basis relevant to the claim’s use, including any applicable freshness window and risk/trust cues (cite `B.3` when using trust/decay claims).

3. **`G.2c OperatorAndObjectInventory`**
   Inventory of candidate CHR terms (characteristics, scales and coordinates) and CAL operators or flows for downstream authoring. Cite the governing artefact and typing grounds for an entry already established as lawful. Mark the other candidates as stubs.

4. **`G.2d BridgeMatrix`**
   A citable alignment/divergence surface across `Tradition`×`Tradition`, with explicit losses and row scopes.
   If any row asserts substitution or fusion across sources or across `Tradition` records, the pack **MUST** attach a `GammaEpistSynthId` record (alias: **`G.2‑F`**) per `G.2:Ext.GammaEpistSynthesis` (no silent fusion).

5. **`G.2e MicroExamples`**
   Short accounts showing how each load-bearing result follows and how far it applies (§4.3, step 7). One passage can serve several claim families if readers can identify the source and grounds for each claim. Each account names the exact source and edition, claim region, EntityOfConcern, comparison basis, and intended use; cites its evidence carrier or A.10 evidence-provenance path; and annotates the assurance contributions selected for that claim and use under `B.3`/`B.3.3`. When evidence-lane tags are used, cite their declared regime; `C.2.2:4.6` defines the KD-CAL `TA`, `VA`, and `LA` lanes. The example card is only a publication form for those claims.

6. **`G.2f UTSProposals`**
   Draft Name Cards + Minimal Definitional Sheets (MDS) + alias proposals (incl. concept‑set linkage where applicable), with the required publication pins.

7. **`G.2g entityOfConcern Map`**
   Map each key term, claim or public id to the entity or related targets its source claim concerns. Identify the empirical grounding holon when applicable, the reference plane and the cues needed to recover the claim for CHR/CAL authoring.

8. **`G.2h PRISMA Flow Record`**
   A screening/eligibility trail for how sources entered the pack (method‑profile is allowed; see Extensions).
   *(Name is historical; the artefact remains notation‑independent.)* The pack coverage judgement and its policy basis are recoverable here, separately from the lineage and material-entry pluralism results.

9. **`G.2i SoSIndicatorFamilies`**
   Indicator *families* as variants (windows/constraints/assumptions) **with explicit Acceptance branches per variant** (branch ids/labels only; threshold semantics belong to CAL governing definitions).

10. **`G.2j MethodFamilyCards`**
    Candidate method families with a shared signature and a plurality of implementations, each with validity regions, cost/complexity notes, and known failure modes.
    When the pack targets downstream registry/dispatch, MethodFamily cards **SHOULD** include the declared refs and pins `G.5` needs (eligibility predicate refs, assurance profile cues, and the pack ids that justify the family).

11. **`G.2k GeneratorFamilyCards`** *(if applicable)*
    Candidate generator families for environment/task generation with declared validity regions and transfer hooks.

12. **`G.2l Annexes`** *(optional; governing-definition-cited; see Extensions)*
    For example: QD/NQD annexes, discipline‑specific indicator annexes, interop forms.

**SoTAPaletteDescription** *(export view; required downstream)*
Its pack-local `SoTAPaletteDescriptionId` identifies the view that binds these components.

* the `SoTA_Set@CG‑Frame` view,
* `ClaimSheetId[]`, `OperatorAndObjectInventory`, `BridgeMatrixId?`,
* `SoSIndicatorFamilies` (with variant/branch structure),
* `MethodFamilyCards` / `GeneratorFamilyCards?`,
* `MicroExamples`, `UTSProposals`,
* and the `entityOfConcern Map` for citation and later CHR/CAL authoring.

`G.3/G.4/G.5` use this export view to find and cite the pack components.

**Editorial template: 1‑page “SoTA Sheet” per Tradition (informative).**
A one-page `ClaimSheets[Tradition]` template can collect the scope, claims, evidence anchors, validity region, failure modes, any applicable freshness window, cross‑Tradition reuse notes and pointers to micro‑examples.

#### G.2:4.3 - Harvester loop (conceptual choreography; pattern-governed)

Apply the following operations to the declared source population. A conforming pack satisfies its declared gates. When the available basis does not satisfy them, return the supported bounded result and the unmet condition. Perform any required further search or repair. For optional work, weigh the attainable contribution against the burden of obtaining and using it.

1. **Declare scope and plurality.**
   If the schools or comparison terms are still open, start with the receiving question below and the search in step 2. Use the sources you find to propose the lineages and develop the frame as needed (G.0 §4.5). Before judging coverage, identify the exact CG-frame (the declared framing episteme), the initial `Tradition` set, each intended claim region and its subject (`EntityOfConcern`), the comparison basis and the receiving use. Record the cited CG-frame and source editions and evidence anchors in the pack pins rather than hiding them in a generic context field. Before counting, fix the HarvestPolicy's receiving question, counted population, grouping and same-family equivalence, including overlap handling for a combined population.

   Derive the search boundary from what the receiving practitioner needs to find out or compare. Work back from the possible answers to the claims that could distinguish them. If you have only an account of a success, try doing the work under the conditions it describes. Follow one step to what made it possible. Pick a choice you had to make yourself, or one the account had settled for you. Look for a source that explains how someone made it, one that supplies the answer in advance or one that gets by without it. This gives you a first comparison even before you know which schools to look for. If one source describes a method, another reports an occasion when it was used and a third describes its result, identify what connects those claims in this use. To move from a constituent to the whole, look for evidence about how it was used in the encompassing arrangement. To draw on a more general model, establish which of its conclusions carries into the receiving conditions. These needs determine which source regions to seek and which can be omitted. Evidence already qualified for the whole question can settle a bounded inquiry. If a rival explanation would put an achievement outside these selection rules, examine what that exclusion costs the synthesis. [C.39.SMS](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c39sms---build-and-revise-a-methodological-synthesis-across-schools-and-practices) explains how an achievement in use can reopen the initial choice of traditions. Record a revised search boundary when it changes the work of this inquiry.

2. **Discover and triage sources (ledger‑first).**
   Identify the supplied or previously qualified corpus in `CorpusLedger` and use it when its coverage meets the commission. When the practitioner must discover the sources, [search from what the work requires](https://fpf.tools/F.1:4.4). If the starting vocabulary could exclude an achievement, [look for it where practitioners have to obtain the same effect](https://fpf.tools/C.39.SMS:4.2.1). When the search is part of the commission, record the work actually done:

   * record the seed sources and whether they were supplied or chosen by the searcher,
   * extend the search through citation chaining or related terms where needed within its authorized boundary,
   * apply the relevance criteria of the declared CG‑Frame when selecting the sources to retain. A synthesis restricted to a closed corpus can use that corpus directly. A separately commissioned fresh search requires a search on its specified occasion.

3. **Distill claims per `Tradition`.**
   For each `Tradition`, write a Claim Sheet. Give the reasoning as its practitioners use it, including what they take as given, where it applies and the evidence they rely on. Cite the evidence anchors. For a method show what the practitioner can obtain from that start, how and why. Distinguish what the source actually says from your reconstruction. Keep the claims of different `Tradition` lineages separate at this stage.

4. **Inventory operators/objects for downstream authoring.**
   Identify candidate measurement terms and operators for downstream CHR/CAL authoring. Mark proposals as stubs. Cite an already governed CHR/CAL artefact and its grounds when reusing it. The inventory does not decide legality or set acceptance thresholds.

5. **Build alignment/divergence surfaces.**
   To reuse a result across `Tradition` lineages, follow a claim to the step that uses it. Recover whom or what it concerns in each practice from the work and the evidence cited. Try using the first result in the second practice. A change in who did the work, what they could observe or what they were given can invalidate the inference (§5.2). Record each established correspondence and its exact basis in `BridgeMatrix`: F.9 for sense correspondence, C.3.3 for kind correspondence, or the direct rule for a plane relation, as actually used. State preserved distinctions and losses for the receiving question. Consolidation requires explicit alignment proof. Add bundle or gate anchors only for an independently applicable E.18 flow crossing or A.21 gate, under `CC‑GCORE‑CROSS‑1`.

6. **(Alias: G.2‑F) Construct a needed synthesis and record asserted fusion/substitution.**
   Use B.1.3:4.4 to construct a joint conclusion from the source claims when the receiving question needs one. Recover their support and conflict relations, shared dependencies, subject and applicability before composing. A joint conclusion with separately stated support can suffice when no common numerical model is justified. When the commission concerns authorship or independence, distinguish the source observations, the selection of the corpus and the inference that relates its claims. Establish the contribution of the participant credited with each. A bibliography can identify the source material even when the identity of its selector is unknown.

   **Is a common method needed?** If one action will suffice, start with an action a source recommends. If none suggests one, work back from the effect sought to something the recipient could change (C.38 §4.1). Try to account for the evidence together. For instance, check that the reports can concern the same version and conditions if your proposal relies on this. If no account fits, locate the conflict (C.37 §4.6) and keep only independently supported grounds. Otherwise, for a choice due now, try the same proposal on paper under every account the recipient’s evidence still allows. If the choice can wait, what could the recipient learn in time? Try a common action for each group of accounts the recipient would still be unable to tell apart. Check that one permitted policy can supply those actions (G.0 §4.5.1). If an account rules out the action proposed for it, use the reason to revise the proposal or look for another. Check permission and feasibility for the whole range. Where the premises conflict, state what the recipient can still decide. Supply any explanation, comparison or choice also required.

   **To develop a method across schools**, try to continue the intended work with their results, even where the schools agree. A dispute can point to a difficulty. So can a step you have to invent yourself. In a [problem card](https://fpf.tools/C.39.SMS:4.1.1) say where you get stuck, what you want to accomplish there, why it matters and how you could tell that you had succeeded.

   Work back from a step that succeeds in one practice. Trace what the practitioner uses to the work that supplied it. Imagine supplying it in another practice or withdrawing it from the first. Trace who now has to obtain what, from whom or by what means. Use this dependence to propose a common explanation. Where you claim to replace part of the schools’ reasoning, set aside all the parts you propose to replace, including conclusions obtained only from them. Start again with the remaining knowledge and means of each practice. Show how the common explanation and these resources let practitioners derive and carry out their own operations (C.39.SMS §§4.3.2 and 4.4). Where the results must work together, keep each result fixed and vary how they are connected. What link do practitioners still have to establish, and how can they find it (F.0.2 §4.6)? Where one school settles a choice in advance and another leaves it to the practitioner, show how to make that choice. Try a change that could separate the recommendations. Keep differences that affect the work or its grounds. For an additional gain, show how to accomplish something the separate accounts left open. If the explanation fails, keep the supported claims and identify the missing step.

   If a `G.2` pack publication asserts fusion or substitution across sources or across `Tradition` records (beyond mere “parallel divergent claims”), it **MUST** emit `GammaEpistSynthId` records per `G.2:Ext.GammaEpistSynthesis` (provenance union + explicit object alignment refs + assurance tuple refs), and it **MUST** apply `CC‑GCORE‑PEN‑1` to its loss assessment and any numerical assurance penalty.

7. **Ground the reasoning.**
   For each load-bearing claim family give the premises and the inference that yields the result. For a method, show how to obtain the premises in use. Which changes, alone or together, could alter the choice or its grounds? Where the advice holds throughout, show why. Keep this reasoning available independently of the illustration. For a singular finding, show where its support ends. Give the source and edition, claim region, EntityOfConcern, comparison basis, intended use and evidence carrier or A.10 evidence-provenance path. One passage can serve several claims. Give a worked illustration where it helps a reader recognise or carry out the inference (E.7 §4). A stated limit with its grounds can suffice for a singular finding.

8. **Apply gates and record repairs.**
   Apply the fixed HarvestPolicy basis and count its distinct units before comparing coverage with `FamilyCoverageFloorK` (and apply any optional diversity-by-distance gate under its own basis). Missing count semantics returns an unassessable result and the exact missing basis. If the counting rule is fixed but the evidence leaves membership or overlap unresolved, bound the count across the combinations consistent with that evidence. For a finite list, try each permissible choice of members. Group entries known to be the same, then try joining groups or keeping them separate wherever identity is open. Reject combinations that violate a known difference, the counting rule or the evidence. The smallest and largest surviving counts give the limits. If none fit, check the premises. Report a threshold result when the bounds settle it. State any remaining uncertainty and keep a required exact count open. If a defined gate fails:

   * record the failed criterion, relevant count, bound or distance result and basis in `FlowRecord`, with the relevant corpus entries recoverable;
   * ask whether a missing lineage, venue, source region or unresolved fact could change the result. To look for an overlooked source, return to steps 1–2. Who else needs the same effect? If the declared population rules out meeting the criterion, give those grounds. For optional inquiry, compare what it could add for this use with its cost and delay (C.11.DUA).
   * perform any required search or repair and any optional one justified and authorized for this use. Reapply the affected tests under the declared policy. If only a coverage report is due, identify any useful further search and the gap it could resolve. Record what was done and the new result in `FlowRecord`, citing any affected `CorpusLedger` entries. Pin the new references for any justified change to the policy or criteria and keep the earlier judgement with its original basis;
   * otherwise return the scoped claims and failed or incomplete pack judgement, its receiving-use limit and any precise remaining inquiry. Preserve the failed gate rather than treating the partial result as a conforming pack.

   For the effect of changing the counting policy see [§5.1](https://fpf.tools/G.2:5.1).

9. **Emit hand‑off manifests and export views.**
   Produce explicit manifests to:

   * `G.3` (CHR authoring),
   * `G.4` (CAL authoring),
   * `G.5` (registry/dispatch),

   so that downstream work can cite pack components by id rather than re‑authoring them. Each relied-on coverage result carries the same `CoverageJudgementRef` and its policy basis; a downstream method-selection use cannot treat a combined method/generator count as a method-only count.
   The pack **MUST** also export `SoTA_Set@CG‑Frame` and `SoTAPaletteDescription` as the default downstream consumption surfaces (ids pinned).

#### G.2:4.4 - Interfaces (minimal I/O Standard)

| Interface         | Consumes                                                      | Produces                                                                    |
| ----------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------- |
| **G.2-1 Harvest** | exact CG-frame (the declared framing episteme) identified by `CGFrameId`, initial `Tradition[]`, source edition and claim-region boundary, EntityOfConcern, comparison basis, receiving use, `HarvestPolicyRef` whenever coverage is judged | A conforming `SoTA Synthesis Pack@CG-Frame` (G.2a-G.2l as applicable) or the supported claims and unmet conditions (§4.3) |
| **G.2‑2 Extend**  | existing Pack + new sources/anchors + the applicable policy pins, updated if the policy changed     | The updated pack or the bounded result under §4.3, with all applicable canonical trigger kinds            |
| **G.2‑3 HandOff** | Pack                                                          | `CHR‑handoff` (to G.3), `CAL‑handoff` (to G.4), `Registry‑handoff` (to G.5) |

*Note:* Orchestration of re‑runs is governed by `G.11`; this pattern only defines what a conforming (re)harvest produces and what pins it must expose.

#### G.2:4.5 - Extensions (pattern‑scoped; non‑core)

`Extensions` are pattern‑scoped annexes. They do not introduce Part‑G‑wide norms; they declare the additional pins required when those semantics are active and cite the corresponding governing patterns.

##### G.2:4.5.1 - GPatternExtension: GammaEpistSynthesis

**PatternScopeId:** `G.2:Ext.GammaEpistSynthesis`
**GPatternExtensionId:** `GammaEpistSynthesis`
**GPatternExtensionKind:** `GeneratorSpecific`
**GoverningPatternId:** `G.2`
**Uses:** `{G.Core, B.3, F.9, G.6}` *(penalty routing + trust/decay cues + bridges/CL + evidence path citation when used)*
**⊑/⊑⁺:** `∅`
**RequiredPins/EditionPins/PolicyPins (minimum):**

* `GammaEpistSynthId[]` *(pack‑local ids of synthesis records; emitted iff fusion/substitution is asserted)*
* `EvidenceAnchorRef[]` *(provenance union; evidence carriers cited by A.10 evidence-provenance paths)*
* `BridgeMatrixId` and the applicable correspondence references when a sense, kind or plane relation is used; include `BridgeCardId[]` for an F.9 semantic bridge
* `CL/CL^k/CL^plane` and `Φ/Ψ/Φ_plane policy-ids` when required by the cited crossing or actually used loss model *(semantics and penalties → `R_eff` remain governed by the cited definitions)*
* `PathId/PathSliceId?` *(only when citing via `G.6`)*

**RSCRTriggerKindIds:** `{RSCRTriggerKindId.EvidenceSurfaceEdit, RSCRTriggerKindId.CrossingBundleEdit, RSCRTriggerKindId.ReferencePlaneEdit, RSCRTriggerKindId.PenaltyPolicyEdit, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.EditionPinChange}`

**Synthesis and its record (normative):**
* For each asserted fusion/substitution, the auditable synthesis record identified by `GammaEpistSynthId` binds: (i) provenance union, (ii) explicit object alignment refs, and (iii) assurance tuple refs under `C.2.2:4.1`, each tied to its exact assessed claim. A B.1.3 `Γ_epist^synth` application and its returned episteme remain separate from this record.
* This extension cites the `Γ‑fold`, `Φ`, and penalty rules through `G.Core` and exposes the pins needed for replay. When B.3/C.2.2 supplies no justified common numerical score or loss calculation, retain the separate support, actual mapping limitations and bounded assurance conclusion; a synthesis record does not supply the missing model.

##### G.2:4.5.2 - GPatternExtension: HarvestProtocols

**PatternScopeId:** `G.2:Ext.HarvestProtocols`
**GPatternExtensionId:** `HarvestProtocols`
**GPatternExtensionKind:** `MethodSpecific`
**GoverningPatternId:** `G.2`
**Uses:** `{B.3, A.10}` *(for freshness/decay and provenance anchors, when protocol requires them explicitly)*
**⊑/⊑⁺:** `∅`
**RequiredPins/EditionPins/PolicyPins (minimum):**

* `HarvestPolicyRef` *(declares the chosen protocol family and its parameters)*
* `FlowRecordId` *(protocol‑specific profile id or rubric id may be attached here)*
* `InclusionCriteriaId` / `ScreeningRubricId` *(ids only; semantics remain local to the protocol family)*

**RSCRTriggerKindIds:** `{RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.FreshnessOrDecayEvent}`

**Notes (extension discipline):**
* This extension binds a declared protocol profile to the pack’s `FlowRecord` without redefining evidence semantics.

##### G.2:4.5.3 - GPatternExtension: DHCAlignmentHooks

**PatternScopeId:** `G.2:Ext.DHCAlignmentHooks`
**GPatternExtensionId:** `DHCAlignmentHooks`
**GPatternExtensionKind:** `DisciplineSpecific`
**GoverningPatternId:** `C.21` *(DHC semantics)*
**Uses:** `{C.21, G.6, G.7}` *(DHC series + evidence path citations + bridge/CL regimes when alignment density is claimed)*
**⊑/⊑⁺:** `∅`
**RequiredPins/EditionPins/PolicyPins (minimum):**

* `DHCMethodRef.edition`
* `WindowRef?` *(if the DHC series is windowed)*
* exact F.17 `SchemeSenseCell` refs used by the DHC comparison set (use `SenseCellAddressRef` where a durable address is needed; cite `UTSRowId[]` only for independently public ids)
* `UTSRowId[]?` *(only if a cited cell or series id is independently minted or evolved as a public id)*
* `PathId[]` / `PathSliceId[]` *(when alignment summaries cite evidence paths via G.6)*

**RSCRTriggerKindIds:** `{RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.EvidenceSurfaceEdit, RSCRTriggerKindId.TelemetryDelta}`

**Notes (extension discipline):**
* If DHC alignment summaries are emitted, this extension ensures the DHC method edition and the cited evidence paths are visible.
* AlignmentDensity uses C.21's Unit `obtaining_relations/100_compared_cells`: for a nonempty set of `c` compared F.17 cells report `100r/c`. Count each of the `r` distinct obtaining directed F.9 relations in that set once, retaining each relation's orientation and admitted-use qualifier. Keep observed loss in its evidence account. A CL calibration label does not include or exclude a relation by itself. Any independently justified receiving-use filter must name its own policy and resulting population; it is not a C.21 CL threshold.
* Check what actually changed when a calibration is revised. Recompute the density if the counted relations or compared cells changed ([§5.1](https://fpf.tools/G.2:5.1)).

##### G.2:4.5.4 - GPatternExtension: NQDAnnex

**PatternScopeId:** `G.2:Ext.NQDAnnex`
**GPatternExtensionId:** `NQDAnnex`
**GPatternExtensionKind:** `MethodSpecific`
**GoverningPatternId:** `C.18` *(NQD-CAL semantics)*. `C.19` governs explore/exploit logging when used.
**Uses:** `{C.18, C.19}`
**⊑/⊑⁺:** `∅`
**RequiredPins/EditionPins/PolicyPins (minimum):**

* `DescriptorMapRef.edition`
* `DistanceDefRef.edition`
* `InsertionPolicyRef` *(policy‑id/ref)*
* `EmitterPolicyRef` *(policy‑id/ref)*
* `TaskSignatureRef?` *(when QD mode is trait‑gated)*

**RSCRTriggerKindIds:** `{RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.TelemetryDelta, RSCRTriggerKindId.FreshnessOrDecayEvent}`

**Notes (extension discipline):**
* This extension only pins the required references for replayability; it does not redefine QD semantics, dominance, or acceptance rules.

##### G.2:4.5.5 - GPatternExtension: InteropForms

**PatternScopeId:** `G.2:Ext.InteropForms`
**GPatternExtensionId:** `InteropForms`
**GPatternExtensionKind:** `InteropSpecific`
**GoverningPatternId:** `G.13`
**Uses:** `{G.13}`
**⊑/⊑⁺:** `∅`
**RequiredPins/EditionPins/PolicyPins (minimum):**

* `ExternalIndexRef.edition`
* `ClaimMapperRef.edition`
* `MappingPolicyRef` *(policy‑id/ref)*
* `UTSRowId[]` *(for published external ids/aliases where relevant)*

**RSCRTriggerKindIds:** `{RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.TokenizationOrNameChange, RSCRTriggerKindId.EvidenceSurfaceEdit}`

**Notes (extension discipline):**
* Interop affects only representation and citation routes; it must not introduce alternate legality gates or acceptance semantics.

#### G.2:4.6 - Palette first

`SoTAPaletteDescription` is the base, plurality-preserving palette. Keep it recoverable while displaying a derived front, archive or shortlist. A derived view declares its own comparison, retention or choice semantics; it does not replace the base palette or silently remove its members.

When the palette's members are traditions, `TraditionPalette` is the reader-facing name for that same palette declaration. For methods, hypotheses or other members, use `SoTAPaletteDescription` or `Palette + SubjectKind`.

A `TraditionFront` is derived under a declared `Q`. What is being compared? If a tradition offers several methods, trace each claimed combination of benefits to what its practitioners could achieve together under the comparison conditions. The best value on each objective can come from a different method. Would one of them achieve that combination? For a choice of one method, compare feasible alternatives and keep their source traditions identifiable. To compare the traditions themselves, compare what each could support with the means available. Which combinations of jobs could its practitioners take on under one commitment? Derive the front for that question (C.18 §4.4).

A `TraditionArchive` is derived under a declared reachability or coverage rule. What could a practitioner develop with a method set aside in the first comparison? Follow the next construction with and without it before discarding the last means to make that attempt (C.18 §4.4.3). Pin each view's governing basis separately; neither view renames `Tradition` or changes the base palette's meaning.

Use richer geometry or atlas language when the comparison or retention question needs it to explain the derivation. Keep that interpretation separate from the palette's default meaning.

#### G.2:4.7 - Optional atlas interpretation of a declared palette

Use `TraditionAtlasView` only when the reader needs several derived views or interpretive qualifiers together to understand a grouping, omission risk or comparison boundary. Otherwise use the palette and its declared front, archive or shortlist, or the thinner `DeclaredSubstrateInterpretiveView`. A naming-only question belongs to F.18.

`TraditionAtlasView` specializes `DeclaredSubstrateAtlasView` under A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW and retains that declaration by value: the base palette, active source set or result, `TypedSetViews` when several declared views are combined, the space/map references and interpretive qualifiers actually used, and the connections needed to answer the inspection question. Cite `SearchSpaceRef` or `OutcomeSpaceRef` for the corresponding declared spaces. Add `SpaceMetricRef`, `TransitionRelationRef` and `BridgeDistortionNote` only for the comparison, reachability, transition or cross-scale claim that needs them. An `OutcomeMapRef` identifies a mapping from the stated result into an outcome/effect space; it does not turn the palette or result into that space. Their formal claims retain their own governing definitions.

If the interpretation changes the base source-to-outcome relation or its distortion, reopen the substrate declaration. Different atlas views may use different spaces, metrics, relations or mathematical traditions; one view does not settle those choices for every other view.

