---
chunk_kind: "child"
pattern_id: "G.8"
pattern_title: "Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
section_id: "G.8:4"
section_title: "Solution — Publish the rules and their evidence for selector use"
source_path: "FPF-Spec.md"
output_path: "by_section/G.8/G.8__005_solution-publish-the-rules-and-their-evidence-for-selector-use.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "G.8 — Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
  - "G.8:4 — Solution — Publish the rules and their evidence for selector use"
line_start: 162198
line_end: 162425
dependencies:
  - "A.10"
  - "A.21"
  - "B.3"
  - "C.18"
  - "C.19"
  - "C.22"
  - "C.23"
  - "E.10"
  - "E.17"
  - "E.18"
  - "E.5.2"
  - "F.17"
  - "F.8"
  - "F.9"
  - "G.10"
  - "G.11"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.Core"
keywords:
  - "SoS-LOG"
  - "admissibility ledger"
  - "evidence"
  - "rule ids"
  - "selector-facing bundle"
---

### G.8:4 - Solution — Publish the rules and their evidence for selector use

#### G.8:4.1 - G.Core linkage (normative)

**Builds on:** `G.Core` (Part-G core invariants)

**GCoreLinkageManifest (normative).**
*(Canonical shape, Nil‑elision, and Expansion rule are per `G.Core:4.2`.)*

**Method- and generator-specific pins.** Specify method- or generator-specific pins, editions and policies only in the `GPatternExtension` modules of `G.8:5`. The bundle and ledger schemas may list these as optional fields activated by the relevant extension. The core manifest lists only base-kit pins and Part-G-wide links.

```text
GCoreLinkageManifest := ⟨
CoreConformanceProfileIds := {
GCoreConformanceProfileId.PartG.AuthoringBase,
GCoreConformanceProfileId.PartG.TriStateGuard,
GCoreConformanceProfileId.PartG.UTSWhenPublicIdsMinted,
GCoreConformanceProfileId.PartG.ShippingBoundary
},

RSCRTriggerSetIds := { GCoreTriggerSetId.EvidenceGraphKit },

CorePinSetIds := {
GCorePinSetId.PartG.AuthoringMinimal,
},

CorePinsRequired := {
  // Public ids governed by this pattern (strengthen conditional pins where G.8 publishes UTS publication units)
  UTSRowId[],                    // bundle, ledger and any separately published evidence + any referenced UTS rows
  SoS‑LOGBundleRef,
  SoSLogRuleId[],
  MethodFamilyRowRef,             // exact G.5 <MethodFamilyId, rowEdition>
  RegistrationContext,

  // Closed values for permitted narrower-use modes
  DegradeModeEnum,

  // Sources and separately published findings used by this package
  DirectEvidenceRefs[]?,          // source, locator and supported premise as in §4.4
  AdmissionEvidenceRef[]?,       // editioned; included when the package or decision relies on them

  // Evidence / provenance pins
  A10EvidenceGraphRef?[],        // packaging-time A.10 carriers (when PathId/PathSliceId not yet available)
  EvidenceGraphId?,              // iff resolvable to G.6 EvidenceGraph
  PathId[]/PathSliceId[]?,       // run-time ledgers typically have them

  // Authoring traceability (SoTA-of-description)
  AuthoringMethodDescriptionRefs?[],  // edition-pinned method-description refs
},

DefaultsConsumed := {
DefaultId.PortfolioMode,
DefaultId.DominanceRegime,
DefaultId.GammaFoldForR_eff
},
⟩
```

*(RSCR payload pins typically include: `SoS‑LOGBundleRef`, `SoSLogRuleId[]`, `DirectEvidenceRefs[]?`, `AdmissionEvidenceRef[]?`, and `EvidenceGraphId/PathId/PathSliceId?`.
Crossing payload pins follow the actual sense, kind or plane correspondence and receiving use under G.Core:4.2.3; F.9 sense reuse uses `G.8:Ext.BridgeReuseWiring`. Keep the CL and loss-policy pins required for the actual calibration, receiving rule, loss calculation or named assurance use.
Method-/generator‑specific payload pins are listed only inside the relevant `GPatternExtension` blocks in `G.8:5`.)*

Include `DefaultId.GammaFoldForR_eff` in `DefaultsConsumed` **only if** the bundle or ledger exports aggregated `R_eff` summaries. Otherwise apply nil-elision.

#### G.8:4.2 - Kit: objects and naming discipline (LEX heads; twin‑register safe)

**Objects / surfaces (pattern-governed).**

* **`SoS‑LOG.Rule`**
  An executable tri‑state decision schema `{pass | degrade(mode) | abstain}` for `(TaskSignature, MethodFamily)`, cited by a rule id. *(“pass” may be described as “admit” in prose, but the normative tri‑state vocabulary is `G.Core`’s `{pass|degrade|abstain}`.)*
  `C.23` defines the rule. `G.8` packages its ID and the pins that bind it.

* **`SoS‑LOGBundle@Context`**
  A selector‑facing, notation‑independent packaging object published to UTS.

* **`AdmissibilityLedger@Context`**
  A run‑time ledger view that records admissibility outcomes, cited evidence paths, branch tokens, and the pins required for audit/refresh.

* **`MethodFamily.AdmissionEvidenceDescription@Context`**
  An editioned, citable account of what the evidence establishes for the exact family row, claim, conditions and intended use (C.23:4.3). Use `AdmissionEvidenceRef` to cite an account that the recipient needs as a unit. A rule or ledger can cite its sources directly.

**Naming discipline (E.10 + “Spaces ≠ Maps”).**

* Technical heads are normative; Plain twins are didactic only and MUST NOT cross kinds.
* To distinguish `CharacteristicSpace` from `DescriptorMap`, first identify the characteristics used to describe candidates and the scales on which an evaluator reports them. Then trace how a candidate gets its particular description. The same space of possible values can serve several mapping rules. Name the space and the map separately. Before comparing coverage, check that the records cover the same kind of population and identify which entries would qualify under the receiving assignment rule (§6).

  * `DescriptorMapRef` is a **map‑reference** (typically used with QD archives).
  * `CharacteristicSpaceRef` is a **space‑reference** (grid/cell semantics, if used).
* A `CharacteristicSpaceRef` identifies the exact space. When the use depends on its defining episteme, carry `characteristicSpaceDescriptionRef: U.EpistemeRef` separately and resolve the pair under A.19:5.1.1.1. Other required edition pins follow their direct reference patterns; informal names supply no pin.

#### G.8:4.3 - `SoS‑LOGBundle@Context` schema (conceptual; notation‑independent)

A conforming bundle is published to UTS. Its field meanings are fixed, and its internal representation may vary:

```
SoS-LOGBundle@Context :=
⟨
  UTS.id := SoS‑LOGBundleRef,
  Edition,

  // Scope + spec pins (from GCorePinSetId.PartG.AuthoringMinimal)
  CG-FrameContext,
  entityOfConcern, GroundingHolon?, ReferencePlane, // subject of the LOG claim, empirical ground when used, and plane
  CNSpecRef.edition,
  CGSpecRef.edition,

  MethodFamilyRowRef,             // exact G.5 <MethodFamilyId, rowEdition>
  RegistrationContext,

  SoSLogRuleId[],                 // resolve each to the C.23 rule edition used
  ClosedEnums: {DegradeModeEnum},  // UTS-registered set of permitted narrower-use modes
  A10EvidenceGraphRef?[] ,        // packaging-time evidence carriers (A.10 anchors) when paths are not yet stable
  DirectEvidenceRefs[]? ,          // direct sources for findings already relied on (§4.4)
  AdmissionEvidenceRef[]? ,       // separately citable findings relied on by this package, if used

  // Optional: Acceptance wiring (thresholds remain governed by G.4)
  AcceptanceClauseId[]? ,

  // Optional: Evidence wiring (for audit and reconsideration of the decision)
  EvidenceGraphId? ,
  PathId[]/PathSliceId[]? ,

  // Optional: correspondence wiring, under the actual channel/use conditions of G.Core:4.2.3
  BridgeId/BridgeCardId? ,
  CL/CL^k/CL^plane? ,
  Φ/Ψ/Φ_plane policy-ids? ,

  // Optional: selector semantics pins (explicit value or resolved via DefaultGoverningDefinitionIndex)
  PortfolioMode? ,
  DominanceRegime? ,

  // Optional: QD / OEE pins (only when those surfaces are declared)
  CharacteristicSpaceRef? ,
  characteristicSpaceDescriptionRef? , // U.EpistemeRef; exact definition under A.19:5.1.1.1
  DescriptorMapRef.edition? ,
  DistanceDefRef.edition? ,
  EmitterPolicyRef? ,
  InsertionPolicyRef? ,
  // Whenever a generator row is used
  GeneratorFamilyRowRef? ,       // exact G.5 <GeneratorFamilyId, rowEdition>
  // For open-ended use
  EnvironmentValidityRegionId? ,
  CouplerPolicyId? ,
  TransferRulesRef.edition? ,

  // Optional: branch/failure wiring (policy-bound)
  FailureBehaviorPolicyId? ,
  SoSLogBranchId[]? ,

  // Optional: authoring traceability (SoTA-of-description)
  AuthoringMethodDescriptionRefs?[] ,

  Notes
⟩
```

**Bundle requirements**

* `SoS‑LOGBundle@Context` **does not introduce** new legality or normalization rules; it cites the pinned references above.
* Thresholds and numeric gates are cited by id from `G.4` Acceptance (no embedding inside the bundle).
* Cite the actual correspondence and receiving-use grounds under G.Core:4.2.3, with F.9 wiring through `G.8:Ext.BridgeReuseWiring` when applicable. Evidence paths are citable when available.

**Binding obligations B1–B5**

* **B1 — Evidence wiring.** At packaging time follow each branch of the rule. Work back from its admission decision to the findings it requires, including evidence needed to stop early or limit use (C.23 §§4.2–4.3). Identify the evidence the rule calls for. Cite direct sources or published evidence accounts for findings already used. At run time retain the source and scope of the premise for the branch reached. Cite `PathId/PathSliceId` when that evidence is addressable under G.6. A direct A.10 source remains usable without constructing a graph.
* **B2 — CL/plane routing pins.** When reuse depends on a sense, kind or plane correspondence, the bundle/ledger MUST cite its obtaining relation and receiving-use grounds under G.Core:4.2.3. An F.9 use keeps its separate bounded-use claim and reliance basis through `G.8:Ext.BridgeReuseWiring`; kind and plane uses retain their direct governing conditions. The bundle/ledger MUST pin the Bridge/CL/Φ/Ψ/Φ_plane references required by that use (reference-only; policy ids resolvable per `F.8:8.1`). Include the pins required by the actual calibration, receiving rule, loss calculation or named assurance account. Any numerical assurance penalty MUST satisfy `CC‑GCORE‑PEN‑1`, including its model applicability and declared-result conditions.
* **B3 — Retention policy and QD fields.** Record `PortfolioMode` and dominance inputs under CC‑G8‑5 and their G.5 definitions. When the bundle or ledger binds a QD or QD-using generator branch, pin the descriptor, distance, insertion and emitter definitions required for that use under CC‑G8‑6. `PortfolioMode=Archive` alone preserves evidence and requires no QD definitions. Any illumination telemetry remains report-only unless a `G.4` governing-pattern policy authorises its dominance contribution and that policy id is recorded in the run-time trace.
* **B4 — Generators.** Bind `GeneratorFamilyRowRef` whenever used. For open-ended use add `TransferRulesRef.edition`, the applicable validity region and any coupler policy. With transfer validity unknown, apply C.23 R0, any applicable R0.QD and R7. Allow `degrade(scope-narrow)` only when the governing rule chooses one declared branch meeting its prerequisites and all restrictions together. Recheck the gates and eligibility for the changed use under R2. Abstain under R3 if none qualifies or the choice remains unresolved. Record the unknown and the grounds for the branch.
* **B5 — Telemetry hooks.** On any material telemetry event (illumination increase, archive insertion, probe accounting update, open‑ended coverage/regret proxy update), the emitted telemetry pins SHOULD include the controlling policy ids plus the relevant edition pins (e.g., `DescriptorMapRef.edition`, `DistanceDefRef.edition`, `TransferRulesRef.edition`) and, when available, `PathSliceId` to keep RSCR planning auditable.

#### G.8:4.4 - `AdmissibilityLedger@Context` (run‑time view; selector‑facing)

A conforming ledger is a UTS-published view (or a view-projection of a Work/Audit artefact) of the branch reached in the run. Its row positions are:

`⟨ MethodFamilyRowRef, GeneratorFamilyRowRef?, TaskSignatureRef, SoSLogRuleId, RuleEdition, EvidenceProfileRef?, ClaimScope?, QualificationWindow?, IntendedAdmissionUse, EligibilityVerdict?, CGSpecVerdict?, AcceptanceVerdictRefs?, PolicyEditionRefs[], GuardDecision ∈ {pass|degrade|abstain}, DegradeMode?/SoSLogBranchId[]?, DirectEvidenceRefs[]?, AdmissionEvidenceRef[]?, AcceptanceClauseId[]?, EvidencePathRefs?, ReportQualifications[]?, CrossingPins?, PortfolioMode?, DominanceRegime?, Edition ⟩`

The bundle, ledger and any separate admission evidence description bind one exact G.5 `MethodFamilyRowRef = <MethodFamilyId, rowEdition>`; a use of a generator row also binds `GeneratorFamilyRowRef = <GeneratorFamilyId, rowEdition>`. Their publication `Edition` does not replace a registry-row edition. Resolve an earlier result against the row edition it cites.

Retain every premise established or validly reused for the branch, with its applicable evidence profile, claim scope, qualification window, intended use and policy editions. Use `ReportQualifications` (C.23:4.2.1) when a basis is missing or a judgement was not reached. Identify the affected premise or judgement, the required reference if known, the reason and the stopping rule. Cite any available basis for that conclusion. Leave the dependent result unfilled. Identify an applicable earlier result as reused. Before reusing a decision check that it answers the present question, its conditions still hold and no fresh decision is required (G.5 §4.4d, `G.5:Ext.SoSLOG`). A finding can still supply a premise for a new decision.

These report qualifications add no guard status. `pass` requires the complete admission basis, and `degrade` requires the permitted branch and its prerequisites.

A `DirectEvidenceRefs` entry binds a branch premise to its A.10 source: identify the observation record, calculation, study or other source, its edition or dated occurrence as applicable, the location of the finding, what that source establishes and the conditions under which the branch uses it. The row’s scope and window can supply shared conditions. When the whole source states the one finding, its reference suffices as the locator. With an editioned, separately published account use `AdmissionEvidenceRef`. Neither form requires a G.6 graph.

For example, a calculation in test report R, revision 2, table 4 bounds latency at 23 ms over the specified load range. For a clause requiring at most 25 ms over that range, retain the report and table, the upper bound and its load range. This settles the latency premise. If a different run stops at R0 because a required evidence profile cannot be resolved, a dated registry lookup can support *that* finding. Record the unresolved profile and “Acceptance not reached after R0” under `ReportQualifications`. The lookup establishes no performance result.

Use `EvidencePathRefs` to cite the relevant `PathId[]` or `PathSliceId[]` when the outcome’s evidence is addressable through a G.6 path or slice. `CrossingPins` retain the correspondence and receiving-use grounds required by G.Core:4.2.3. For `G.8:Ext.BridgeReuseWiring`, these include the F.9 bounded-use claim, reliance basis and applicable Bridge/CL/Φ pins.


#### G.8:4.5 - Publish the evidence used by the rule

Start with the work for which the family might be used. Follow a proposed use of the rule. At each step ask what finding a recipient would need to look up, verify or reuse. For example, where would they otherwise have to repeat a calculation, inspection or search? Identify the finding and its evidence. If the rule has yet to be tried, specify the evidence it calls for and cite only findings already available. Include any finding they are required to report even when it leaves the admission decision unchanged. A `MethodFamily.AdmissionEvidenceDescription@Context` identifies the exact `MethodFamilyRowRef`, any `GeneratorFamilyRowRef` used, evidence profile, claim scope and selected slices, qualification window, reference plane, intended use, finding and its resolvable sources. Cite its edition using `AdmissionEvidenceRef`. Several findings can apply together. The rule and ledger may also cite a sufficient study, observation or calculation directly. The applicable G.4 AcceptanceClause sets the threshold and says how to handle uncertainty.

**When does the evidence cover the combination?** [Trace each handover](https://fpf.tools/B.1.5.CM:4.1) in the range of uses claimed. Where several findings must hold for a particular member, check what puts that member within the scope of every finding. A result covering all members applies to any established member. Separate reports of success somewhere in the group may concern different members. What if the rule only asks whether at least one member passes both tests? For a common finite group, count distinct members who passed the first test, then do the same for the second. If the two counts add up to more than the size of the group, at least that excess passed both, since each member contributes at most one to the sum unless it passed both tests. Otherwise the counts alone allow disjoint groups of passes. To choose a qualifying member you still need a way to identify one. Retain any evidence of identity the rule itself requires (§6). Do the operations concern the required subjects, and can the next operation use what the previous one actually supplies under the same conditions? Include the effect of joint demands on shared means. Separate findings can support the whole when the grounds for these connections complete the inference. If the rule requires independent replication of the complete method, locate evidence of that performance. Replicating each part with independently prepared inputs can leave the actual handovers untested.

An existing study covering the whole method can establish the replication if its conditions meet the rule. Evidence for just one operation may suffice for that narrower inquiry.

A purchaser may require a certificate at or above a named class. Resolve the G.4 clause, its classification input and the relevant scheme edition. Check that this assignment covers the subject and period in question. Apply the scheme’s ordering in the required direction. If the classes are incomparable, an “at least” requirement fails. If their ordering is unknown, follow the clause’s rule for uncertainty. If the purchaser needs a particular performance, establish whether the certificate or other evidence supports it. A new input, an expired certificate or a changed test can require reconsidering a decision that relied on it.

##### G.8:4.5.1 - Read an earlier bundle or ledger

Resolve an earlier citation against its published edition, retaining its original field names, values, source references and decision. An earlier `MaturityCardRef` can point to a `MaturityCard` or `MethodFamily.MaturityCardDescription@Context` (interface `Publish_MaturityCard`). Read its `MaturityRungs` and the selected `MaturityRung` or `MaturityRungId` within that edition. The old `G.12:Ext.MaturityLadderPanel` presents those recorded values. A historical `RSCRTriggerKindId.MaturityRungChange` or `G.11:T6` identifies a change to examine under `RSCRTriggerKindId.EvidenceSurfaceEdit`. Retain the original trigger and determine which uses actually relied on the changed assertion.

For a new decision, recover the particular assertion, its sources and its scope. In the published L0–L4 scheme, L0 recorded anecdotal claims, L1 multiple worked examples, L2 independent replication under stated conditions, and L3 repeated wins or parity on severe tests or community baselines. The optional L4 had different grounds for a QD archive and an open-ended generator. Use the grounds for the branch that was evaluated. A larger number supplies neither independent replication nor wider applicability. A missing finding stays open. A historical card may establish the classification a contract calls for if the contract accepts that edition and assessment. Cite an applicable recovered finding directly or with `AdmissionEvidenceRef`. Keep the historical decision available on its original basis.

**Earlier published headings.** The following titles open the edition that defined the older records. Use the interpretation above for a record made under that edition.

> #### [“C.23 - MethodFamily Evidence & Maturity (Method‑SoS‑LOG)”](https://github.com/ailev/FPF/blob/eb8dcbf12ca49afacd000b5917c6d939c0e41ea2/FPF-Spec.md#c23---methodfamily-evidence--maturity-methodsoslog)
>
> #### [“C.23:4.3 - Maturity ladder (poset, not a scalar; Description, not Spec)”](https://github.com/ailev/FPF/blob/eb8dcbf12ca49afacd000b5917c6d939c0e41ea2/FPF-Spec.md#c2343---maturity-ladder-poset-not-a-scalar-description-not-spec)
>
> #### [“G.8 - Package Method-Family Admissibility Rules and Maturity Ladders (SoS-LOG)”](https://github.com/ailev/FPF/blob/eb8dcbf12ca49afacd000b5917c6d939c0e41ea2/FPF-Spec.md#g8---package-method-family-admissibility-rules-and-maturity-ladders-sos-log)
>
> #### [“G.8:4 - Solution — Publish SoS‑LOG bundles and maturity cards as UTS‑citable kit”](https://github.com/ailev/FPF/blob/eb8dcbf12ca49afacd000b5917c6d939c0e41ea2/FPF-Spec.md#g84---solution--publish-soslog-bundles-and-maturity-cards-as-utscitable-kit)
>
> #### [“G.8:4.5 - Maturity ladder as a citable poset (published card)”](https://github.com/ailev/FPF/blob/eb8dcbf12ca49afacd000b5917c6d939c0e41ea2/FPF-Spec.md#g845---maturity-ladder-as-a-citable-poset-published-card)
>
> #### [“G.12:4.9.5 - `G.12:Ext.MaturityLadderPanel` — maturity view”](https://github.com/ailev/FPF/blob/eb8dcbf12ca49afacd000b5917c6d939c0e41ea2/FPF-Spec.md#g12495---g12extmaturityladderpanel--maturity-view)

#### G.8:4.6 - Interfaces (minimal I/O standard; conceptual)

| Interface                               | Consumes                                                                                   | Produces                                                                              |
| --------------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| **G.8‑1 `Publish_LOGBundle`**           | `MethodFamilyRowRef`, `GeneratorFamilyRowRef` if used, `SoSLogRuleId[]` with rule editions (C.23), pins to Acceptance/Evidence/Crossings (as applicable) | `SoS‑LOGBundle@Context` (UTS row)                                                     |
| **G.8‑2 `Publish_AdmissibilityLedger`** | Bundle and run-time branch, including direct sources and their locators or separately cited findings as used, G.6 paths when addressable, and grounds for an early stop when applicable | `AdmissibilityLedger@Context` (UTS row or UTS‑citable view) |
| **G.8‑3 `Publish_AdmissionEvidence`** | A claim for the specified use, findings, conditions and source or path references | `MethodFamily.AdmissionEvidenceDescription@Context` (optional editioned UTS row) |
| **G.8‑4 `Expose_TelemetryHooks`**       | QD/OEE/archive/open‑ended telemetry signals (when declared)                                | telemetry pins for refresh (`…Ref.edition`, policy‑ids, `PathSliceId` when available) |

