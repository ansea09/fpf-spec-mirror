---
chunk_kind: "child"
pattern_id: "G.11"
pattern_title: "Decide Whether and How to Refresh SoTA Packs and Related Results (Telemetry and Decay)"
section_id: "G.11:4"
section_title: "Solution — RSCR-driven refresh as a P2W-scoped orchestration kit"
source_path: "FPF-Spec.md"
output_path: "by_section/G.11/G.11__006_solution-rscr-driven-refresh-as-a-p2w-scoped-orchestration-kit.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.11 — Decide Whether and How to Refresh SoTA Packs and Related Results (Telemetry and Decay)"
  - "G.11:4 — Solution — RSCR-driven refresh as a P2W-scoped orchestration kit"
line_start: 162477
line_end: 162767
dependencies:
  - "A.10.1"
  - "A.6.RCD"
  - "B.3.4"
  - "C.11.DUA"
  - "C.18"
  - "C.19"
  - "C.23"
  - "C.28"
  - "C.32.P2S"
  - "E.18"
  - "F.15"
  - "G.10"
  - "G.12"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.8"
  - "G.9"
  - "G.Core"
  - "G.Core.TriggerAliasMap.G11"
keywords:
  - "Bridge Sentinels"
  - "PathSlice"
  - "RSCR"
  - "deprecation"
  - "edition-aware"
  - "epistemic debt"
  - "re-shipping"
  - "refresh"
  - "telemetry"
  - "use-qualified currentness"
---

### G.11:4 - Solution — RSCR-driven refresh as a P2W-scoped orchestration kit

#### G.11:4.1 - G.Core linkage (normative)

**GCoreLinkageManifest (normative; canonical shape per `G.Core`; Nil‑elision permitted).**

```text
GCoreLinkageManifest := ⟨
  CoreConformanceProfileIds := {
    GCoreConformanceProfileId.PartG.AuthoringBase,
    GCoreConformanceProfileId.PartG.TriStateGuard,
    GCoreConformanceProfileId.PartG.UTSWhenPublicIdsMinted,
    GCoreConformanceProfileId.PartG.ShippingBoundary
  },

  RSCRTriggerSetIds := {GCoreTriggerSetId.RefreshOrchestration},

  CorePinSetIds := {
    GCorePinSetId.PartG.AuthoringMinimal,
    GCorePinSetId.PartG.CrossingVisibilityPins
  },

  CorePinsRequired := {
    RSCRTriggerKindId,
    RSCRTriggerAliasId?,
    scope: PathSliceId[] | PatternScopeId, // per trigger; carry both forms on separate triggers where needed
    payloadPins{…},

    RefreshPlanId?,
    RefreshReportId?,
    DeprecationNoticeId?,
    EditionBumpLogId?,

    WorkPlanRef[]?
  },

  DefaultsConsumed := ∅,
  TriggerAliasMapRef := G.Core.TriggerAliasMap.G11
⟩
```

Expand the profiles, sets and pin sets in the manifest under the `G.Core` expansion rule. Combine the results with the deltas stated here to obtain the effective conformance ids, trigger kinds and required pins.

**TriggerAliasIds (visible; labels only).** `{G.11:T0…T7}` (resolved through `TriggerAliasMapRef`; `G.Core` defines the trigger meanings).

#### G.11:4.2 - Refresh orchestration kit (subject-qualified; conceptual artefacts)

Use the following artifacts for refresh planning and reporting. `RefreshPlanId` is required on a plan and `RefreshReportId` on a report. The linkage manifest applies to the triggers and actions that occur; retaining applicable support creates no trigger, plan or report merely to fill their pins.

1. **`RefreshQueue` (conceptual queue).**
   Key candidates by the actual dependencies (§4.3.2). One can cover several paths, uses outside the graph, or both.
   Ordering, prioritization and batching use declared policies; every queue item carries canonical trigger kind ids.

2. **`RefreshPlan@Context` (one `U.WorkPlan`).**
   The plan for a refresh is a `U.WorkPlan` episteme under A.15.2. It declares intended Work and establishes no performed occurrence. Keep gate decisions outside the plan. `RefreshPlan@Context` is this pattern's name for that plan. The plan declares:

   * `RefreshPlanId` (UTS-published id; editioned)
   * `EntityOfConcernRef` and `ReferencePlane` pins (by ref; no implicit widening)
   * `TargetScope := (PathSliceId | PatternScopeId)[]`
   * `PlannedTriggers := RSCRTrigger[]` (canonical trigger kind ids, scope, and payload pins)
   * `PlannedActions := RefreshAction[]` (each action delegates to a subject pattern)
   * `RequiredPins`: exact affected source and result editions, policy pins and scope for replayability; UTS pins for public identities used; graph Path pins when the selected scope is graph-expressed or an independently applicable receiving contract requires them.
   * `PlannedFillingRows[]?` as ClaimGraph content kept inside the WorkPlan under A.15.3 when a value must be pinned against a declaration member defined by its own pattern. A row is addressed only through the WorkPlan and has no separate reference or identity.
3. **`RefreshReport@Context` (record of refresh Work or its audit).**
   An execution or audit report that records:

   * `RefreshReportId` (UTS-published id; editioned)
   * `ExecutedActions[]` citing the A.15.1 Work occurrences and the resulting artifacts under their subject patterns, such as a new parity report or pack id. Use A.13 for the System or Systems credited at the scale claimed. Add F.6 when the receiving use attributes a contribution under a particular obtaining assignment.
   * `ObservedDeltas` (telemetry deltas, admissibility changes, evidence-relation or source-relation changes) as refs and pins, not as untyped prose
   * `RSCRRefs[]` (any RSCR or regression harness artefacts invoked)
   * `EmittedNotices[] := DeprecationNoticeId[]` and `EditionBumpLogId[]`
   * the canonical trigger kinds applied, even when an alias was used
4. **`DeprecationNotice@Context` and `EditionBumpLog@Context`.**
   Controlled evolution artefacts that preserve ID-continuity:

   * **DeprecationNotice** explains scope, reason class (canonical trigger kind ids), and which successor applies, or that none is current.
   * **EditionBumpLog** records edition increments and the pins that justify them.

   > `G.Core` governs ID continuity and the use of aliases.

#### G.11:4.2a - Selected-set, archive, and cultural-variant currentness

Use this line when a recipient needs a structured currentness result concerning a selected set, front, Q-front, archive, portfolio lineage, cultural-variant lineage, style or tradition term bridge, path slice, reused `A.6.RCD` predicate definition, or admitted derived relation kind.

```text
RefreshCurrentnessLine@Context:
  governedObjectRef:
  currentnessObjectKind:
  sourceRecordRef:
  editionOrLineagePins:
  affectedPathSliceOrScope:
  subjectPatternLocator:
  receivingUseAndApplicableConditions:
  currentnessConclusion:
  plannedRefreshAction?:
  refreshReportRef?:
```

`currentnessObjectKind` may name, for example, a selected set, `Front`, `Q-front`, `ExplorationArchive`, `Archive`, a cultural lineage, a term bridge, or a reused predicate definition.

Use the line only when its recipient needs this structured currentness result; identify the temporal reference and relevant window within its conditions and pins. `plannedRefreshAction?` is absent when no refresh is selected, and `refreshReportRef?` is absent when no such report exists.

The line states applicability for a use, not that the subject claim is true or adequately supported. Use `G.5` for selected-set declaration, `E.17` and `E.24.PUB` for publication, `C.18` for archive and front relations, `C.19` for pool treatment, `C.36` for cultural-evolution claims, `F.17` for exact local `SchemeSenseCell`s, `F.18` for name settlement, `F.9` for obtaining Bridges, and `A.6.RCD` for a derived relation kind.

Use the existing result or publication for a needed currentness conclusion or limitation. Use `RefreshPlan@Context`, `RefreshReport@Context`, `DeprecationNotice@Context` or `EditionBumpLog@Context` when the corresponding plan, performed work, deprecation or edition change occurs; do not add an empty ticket or notice for unchanged applicability.

Establish the links used together on the substrate and editions the derivation permits. Links valid separately can fail that joint test (A.6.RCD §5.3). For a reusable `A.6.RCD` predicate definition or an admitted derived relation kind, the currentness line pins the exact base definitions, named substrate and edition, authorized derivation operation, and applicability scope. A change to any of them reopens the affected derivation and its dependent uses under `A.6.RCD`; G.11 schedules the bounded refresh but does not redefine the relation or derivation.

#### G.11:4.3 - Orchestration semantics (conceptual; delegating to governing definitions)



Identify what changed (G.11:4.3.1). Follow each change to the conclusions, grounds, actions and required checks it could affect (G.11:4.3.2). Plan the work still needed (G.11:4.3.3), then check what was done and what the results support (G.11:4.3.4). Use the applicable subject method for each action.

##### G.11:4.3.1 - Identify the changes behind each signal
Consume RSCR triggers from:

* telemetry hooks (e.g., `G.8`, `G.10`, `G.12`),
* freshness and decay events (`B.3.4`),
* evidence, bridge, policy, edition, relied-on base-definition, named-substrate-edition, or derivation-applicability edits (from the respective subject patterns' publication faces, forms, or units).

Follow the signal back through the rule that raised it to the recorded condition or source. Compare what you find with what the earlier result relied on. Check for changes in the work, the way it was observed, the rules for using the result and the alert itself. If a summary leaves the change unclear, compare the possibilities it still allows (A.10.1 §4.4). Record an `RSCRTrigger` with canonical kind, scope and payload pins for each applicable cause and scope. Retain any alias used. A joint change of crossing bundle and penalty policy (`G.11:T4`) requires both kinds.

##### G.11:4.3.2 - Trace the affected uses and their dependencies
Start from the changed premise and the receiving question. At each use try applying the new premise in the earlier reasoning. Include any use whose conclusion, grounds, action or required check can change. Then do the same for the results of those uses. Continue until you can account for every such consequence in scope. Leave out unrelated uses. When all the dependencies in scope are accounted for, this gives the minimal dependency closure. A smaller node count or the first slice found can leave a dependent use out. Follow:

* cited evidence and source relations, using G.6 `PathId` and `PathSliceId` refs where those dependencies are graph-expressed;
* declared crossings, including G.7 sentinels and required `CrossingBundle` visibility; and
* pinned editions and policies consumed by the receiving result.

Recover the exact direct use at each step. A common evidence item, causal assumption, calibration or policy can feed several paths and a result that combines them. Include those branches and the combining use before choosing actions. Check their joint effect even if each change alone would leave enough support. If the changed rule could bring back an excluded candidate or study, check what you can recover from the retained evidence. Seek the earlier screening inputs where you need them (A.10.1 §4.4). Check who could now take part and what work could now start (A.10.1 §4.4). See §5 for a shared qualification with different effects on two measurements and a choice that uses both.

Repeated citations to one basis do not make it independent support. G.6 provides the representation and indexes; A.10.1 supplies source-change discovery, direct-use tests and coverage limits when the existing account is insufficient.

Graph reachability alone establishes no dependence. Keep an unresolved branch explicit and continue independently resolved branches.

For a nongraph use, identify the source, receiving use and dependency under `PatternScopeId`. Supply `PathSliceId` where graph-expressed or independently required. When a result combines both, keep both contributions in scope.

Reconsider the dependent conclusions. Some may still hold. If a required check can run only on a larger unit, justify that execution scope separately and evaluate any new evidence before reusing the conclusions it affects.

Apply the subject rules with available evidence. An affected branch may retain the same supported conclusion, acquire a narrower use, need refresh or require suspension; an independent result remains reusable on its own qualified basis.

Use B.3.4 to identify what the trigger changes. When available evidence settles the claim, record the supported answer. Which work, if any, remains due? A date can mark a review, the end of a permission or the last day covered by an assessment. Follow the terms that set the date. Keep any limitation or reason a later recipient needs. If the subject judgement exposes another dependency that can change the conclusion, required grounds, action or check, include it before planning the work.

##### G.11:4.3.3 - Plan the refresh (P2W boundary)
**What changed since we identified the front?** A new edition of a source can leave the solution and the comparison intact. An old source can disclose a limitation we missed. Did we discover another alternative, revise our estimate of a known one or change what the user needs? Follow the answer through eligibility and comparison (E.8 §11, C.18 §4.4.1). A different front can leave the user’s preferred method unchanged. A change of priorities can change the choice even on the same front.

For a scheduled review or rerun, establish who is responsible, which work counts and when it is due. Check what the applicable rule itself permits and whether any separate exception needed for this case has taken effect. For discretionary inquiries, use C.11.DUA to compare the answer already available with what further work can change, including cost, delay and displaced work. C.11 and C.19.2 support that choice. Keep the applicable evidence and authority conditions in force. Produce `RefreshPlan@Context` only for selected refresh work that needs planning. Select the actions that serve the affected use.

* `RerunHarvest` (delegates to the selected harvesting or SoTA method, such as `G.2`; use `G.1` additionally only when its generator-kit cards or wiring must change)
* `RerunParity` (delegates to `G.9`)
* `RecomputeSelectionOrSetResult` (delegates to `G.5`)
* `RebindBridgeOrCrossing` (delegates changes to the obtaining Bridge to `F.9`, calibration-record changes to `G.7`, and crossing visibility to `E.18` and the applicable visibility harnesses)
* `UpdateEvidenceBindings` (updates the provenance representation under G.6 after any changed direct relation or subject result has been established under its own governor)
* `ReshipPack` (delegates to `G.10`)
* `UpdateBundle` (delegates to `G.8`)
* `UpdateDashboardSlice` (delegates to `G.12`)
* `EmitDeprecationNotice` or `EmitEditionBumpLog` (publication units governed by this pattern)

##### G.11:4.3.4 - Execution and audit
When the commission calls for an account of the refresh, record the actual Work or Work-bound audit in `RefreshReport@Context`, with the results and the attribution required for that use. If publication is due, a party authorized to issue the report makes it available to the intended audience under the applicable publication conditions.

Assess the returned subject results for each receiving use, including any result that combines refreshed and retained branches. Reuse sufficient existing observations where applicable; a plan supplies no new observation or performance.

For an admissibility or eligibility guard, record its `G.Core` outcome (`pass`, `degrade` or `abstain`), policy IDs and evidence or source relations. When an A.21 gate applies, establish its separate `GateDecisionResult` under the profile, including any `block` and what it prevents.

#### G.11:4.3a - Causal-use refresh sentinels

When a shipped result consumes C.28, inspect the following changes when they can alter supported or unsupported use, a support-result verdict, its limits or a downstream decision basis:

| Sentinel | Affected result | Refresh pins |
| --- | --- | --- |
| sampling-realizability shift | `CounterfactualSamplingRealizabilityResult` | target distribution, decision Method and any derivation, physical, ethical, operational, and history constraints, required sampling construction or obstruction, unresolved questions, status, supported use, and unsupported use |
| performed sampling or resulting-data shift | dated sampling Work for a performance claim, comparable observations for a data-change claim, A.10 evidence path and empirical data regime | To establish what changed in the data, compare the observations under compatible conditions and identify their provenance and currentness. For a claim that sampling took place, establish the dated Work under A.15.1, with its enacted Method and the time relevant to the claim. Establish which units were sampled and what data resulted when the receiving claim uses those facts. An adequate record may establish that sampling took place even if the sample needed for reanalysis has been lost. Cite the WorkPlan if used. Use A.13 for the performer at the scale credited and F.6 for attribution under a particular obtaining assignment. A finding about the data can stand when the sampler remains unknown. Reassess a dependent conclusion when a premise it uses fails. Feasibility of sampling alone establishes neither its execution nor its resulting data. |
| identification or bound shift | `CausalIdentificationResult` | data-regime refs, assumptions, identifying derivation, bound or failure witness, sensitivity |
| estimate shift | `CausalEstimateResult` | identification or design basis, data, estimator Method, diagnostics, uncertainty, sensitivity, and any live estimation-consistency result |
| target-trial practice shift | protocol and mapping results | question/estimand, protocol-to-data mapping, assumptions, estimate/precision, sensitivity and reporting source edition |
| causal-fairness shift | C.28 support result plus D.5 `BiasAuditReport@Context` | fairness estimand, extra counterfactual-identification assumptions, estimate and consistency result when used, support components and result, affected population, audit limits, and decision |
| causal-representation shift | `CausalVariableRepresentationRecord` | intervention validity, invariance, abstraction fidelity, query preservation, shift and use limits. For each claim relied on, check the actions the variables represent and the outcomes they let the recipient infer. Hold the recorded value fixed and vary what it could stand for, for example the allocation of the same total staff time across shifts (C.28 §4.6). Reopen the affected use if that difference could prevent the intervention, change the answer or undermine its grounds. |
| off-policy or causal-RL shift | `OffPolicyCausalEvaluationResult` | behaviour/evaluation policies, horizon/history, confounding, overlap, endpoints, estimator and uncertainty |
| simulation-validation shift | `simulationResultRef` in `CausalSupportComponentRefs` | model assumptions, validation, sensitivity, supported model use and unsupported realized/interventional use |
| transport-endpoint shift | `CausalTransportabilityResult` | source/target population, domain, environment and data-generating regime, assumptions, windows, formula and unresolved limits |

These are payload distinctions under existing G.Core trigger kinds. Apply §4.3.2 to every result and receiving use that consumes the changed causal basis, including several results sharing an assumption or data source.

#### G.11:4.4 - Extensions (pattern-scoped; non-core)

Discipline-specific refresh strategies and generator-specific wiring use `GPatternExtension` blocks. Queue scheduling uses the policy pins on `RefreshQueue` and `RefreshPlan@Context` described in §4.4a. A.15.2 and A.15.3 keep the WorkPlan and its local content separate from dated Work.



##### G.11:4.4.1 - GPatternExtension — G.11:Ext.TriggerAliases


- **PatternScopeId:** `G.11:Ext.TriggerAliases`
- **GPatternExtensionId:** `TriggerAliases`
- **GPatternExtensionKind:** `InteropSpecific` (alias docking)
- **GoverningPatternId:** `G.Core`
- **Uses:** `{G.Core}` (cites `G.Core.TriggerAliasMap.G11`)
- **`⊑` and `⊑⁺`:** `∅`

**Required pins, edition pins, and policy pins (minimum):**

* `RSCRTriggerKindId[]` (canonical ids recorded on triggers)
* `RSCRTriggerAliasId?` (e.g., `G.11:T0…T7` as labels only)
* `scope: PathSliceId[] | PatternScopeId` per trigger. Combine them in `TargetScope` where both apply.

**RSCRTriggerKindIds:** `{RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.TelemetryDelta, RSCRTriggerKindId.FreshnessOrDecayEvent, RSCRTriggerKindId.CrossingBundleEdit, RSCRTriggerKindId.PenaltyPolicyEdit, RSCRTriggerKindId.EvidenceSurfaceEdit}`

**Notes (wiring-only):** Keep the labels `T0…T7` and resolve them through `G.Core.TriggerAliasMap.G11`.



##### G.11:4.4.2 - GPatternExtension — G.11:Ext.DecayAndDebt


- **PatternScopeId:** `G.11:Ext.DecayAndDebt`
- **GPatternExtensionId:** `DecayAndDebt`
- **GPatternExtensionKind:** `DisciplineSpecific`
- **GoverningPatternId:** `B.3.4` (use-qualified currentness and interpreted planning debt)
- **Uses:** `{B.3.4, G.6}`
- **`⊑` and `⊑⁺`:** `∅`

**Required pins, edition pins, and policy pins (minimum):**

* The receiving claim/use and the changed premise or applicable review condition, with source references where published.
* `FreshnessWindowDeclRef?`, `DecayPolicyIdRef?` or `EpistemicDebtBudgetRef?` only when the adopted window, deterioration model or planning measure is used. Their source supplies the meaning; no default expiry or debt budget is required.
* Scope under §4.3.2, retaining every required path and any nongraph dependencies. Carrier age alone leaves the affected uses open.

**RSCRTriggerKindIds:** `{RSCRTriggerKindId.FreshnessOrDecayEvent, RSCRTriggerKindId.EvidenceSurfaceEdit, RSCRTriggerKindId.BaselineBindingEdit}`

**Notes (wiring-only):** B.3.4 determines what the trigger means for the use. Depending on the grounds, continue, narrow or suspend the use, refresh the affected result, or apply an authorized exception. The trigger neither imposes a Refresh/Deprecate/Waive triad nor automatically downgrades the result. Currentness is not assurance of the underlying claim. Budget and priority logic apply only when their interpreted policies are used.



##### G.11:4.4.3 - GPatternExtension — G.11:Ext.QDRefreshWiring


- **PatternScopeId:** `G.11:Ext.QDRefreshWiring`
- **GPatternExtensionId:** `QDRefreshWiring`
- **GPatternExtensionKind:** `MethodSpecific`
- **GoverningPatternId:** `C.18` (QD semantics; descriptor, distance, and insertion)
- **Uses:** `{C.18, C.19, G.5, G.8}`
- **`⊑` and `⊑⁺`:** `∅`

**Required pins, edition pins, and policy pins (minimum):**

* `DescriptorMapRef.edition`, `DistanceDefRef.edition`
* `CharacteristicSpaceRef` with separate `characteristicSpaceDescriptionRef: U.EpistemeRef` (required when a domain-family coordinate is declared by the QD governing definition; resolve the same-space pair under A.19:5.1.1.1)
* `InsertionPolicyRef`, `EmitterPolicyRef` (policy-bound)
* Archive or illumination scope and `policy-id` for each emitted telemetry trigger: `PatternScopeId` for nongraph scope; `PathSliceId` when graph-expressed or required by an independently applicable parity, evidence or shipping contract.

**RSCRTriggerKindIds:** `{RSCRTriggerKindId.TelemetryDelta, RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.PolicyPinChange}`

**Notes (wiring-only):** Pin the QD inputs so the reruns can be compared. `C.18` governs their QD meaning.



##### G.11:4.4.4 - GPatternExtension — G.11:Ext.OEERefreshWiring


- **PatternScopeId:** `G.11:Ext.OEERefreshWiring`
- **GPatternExtensionId:** `OEERefreshWiring`
- **GPatternExtensionKind:** `MethodSpecific`
- **GoverningPatternId:** `C.19` (open-ended exploration and exploration-exploitation logistics)
- **Uses:** `{C.19, G.5, G.8, G.9}`
- **`⊑` and `⊑⁺`:** `∅`

**Required pins, edition pins, and policy pins (minimum):**

* `TransferRulesRef.edition`, `EnvironmentValidityRegion` (when OEE is declared by the subject patterns)
* `GeneratorFamilyRowRef = <GeneratorFamilyId, rowEdition>` and `TransferRulesRef` wiring pins (as published by G.5 and the governing definitions); resolve the row edition used by the affected result
* telemetry scope and `policy-id` for each emitted trigger: `PatternScopeId` for nongraph scope; `PathSliceId` when graph-expressed or required by an independently applicable parity, evidence or shipping contract.

**RSCRTriggerKindIds:** `{RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.TelemetryDelta, RSCRTriggerKindId.PolicyPinChange}`

**Notes (wiring-only):** This module connects OEE refresh triggers to comparable reruns. The governing definition supplies OEE method semantics.

##### G.11:4.4a - Scheduling and priority policy pins

Scheduling strategies (bandit-style allocation, queueing, cadence policies, early stopping, or manual priority rules) may influence the order and budget of refresh work, but they do not define trigger meaning, action semantics, parity semantics, shipping semantics, or Part-G-wide defaults.

`G.11` therefore treats scheduling as policy-bound refresh planning:

* `RefreshPriorityPolicyIdRef` names the policy used to order or prioritize queue items.
* `BudgetDeclRef` names the time, compute, cost, risk, or cadence boundary for the planned refresh.
* `RSCRTriggerKindId[]` comes from `G.Core`; scheduling policy does not mint trigger kinds.
* the plan for refresh is the `U.WorkPlan` locally called `RefreshPlan@Context`; executed refresh is recorded in `RefreshReport@Context` or Work-bound audit.

Use an applicable ordinary queue-order rule when it already settles the scheduling choice. Where the order is still open, work back from when each affected result is needed. Allow time for review, correction and delivery. A shared step may serve several uses. Try a step that is ready to start. Allow for the resources it would use and check which obligations can still be met. With a short list of possible next steps, try each in turn, including waiting when it can help. For a guarantee, choose one move for all cases the scheduler cannot yet distinguish. Apply the same test after each possible report or delay. Suppose one scheduler remembers all prior choices and observations, the possible moves, reports and delays form complete finite lists, and the number of steps is bounded. Establish what can follow each move and which endings meet the obligations in time. If a policy restricts how responses to different reports can be combined, compare permitted plans as wholes. The following backward construction applies when, after each move, you can combine the continuations for different observations freely. Start with the endings that meet all obligations in time. Work back one choice at a time. Only consider moves available on the information then in hand. Reject any that could stall past the deadline or end the work with an obligation unmet before there is another chance to act. For each move left, group the continuing cases by what the scheduler can tell at the next decision, even if no new report arrives. Keep the move exactly when every such group has a continuation that works throughout that group. Save these continuations with the move. If a move fails, try the others, revisiting earlier choices as needed. Include simultaneous starts when available. For separate schedulers or limited memory, check the rules together on all histories that each scheduler still treats alike (C.32.LCA §4.4). A short list at each step alone leaves open whether repeated waiting can prevent completion. Check that every permitted course under the proposed schedule finishes the required work in time (A.10.1 §4.4, C.44 §4.5). If a needed priority or budget rule is missing, resolve that choice under its governing authority before the plan relies on it. Missing required policy pins remain a blocker. A heuristic supplies no policy merely by appearing in a queue.

