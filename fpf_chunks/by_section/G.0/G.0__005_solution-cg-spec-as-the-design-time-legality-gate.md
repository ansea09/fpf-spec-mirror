---
chunk_kind: "child"
pattern_id: "G.0"
pattern_title: "Define Admissible Comparison and Aggregation for a Frame (CG-Spec)"
section_id: "G.0:4"
section_title: "Solution — CG‑Spec as the design-time legality gate"
source_path: "FPF-Spec.md"
output_path: "by_section/G.0/G.0__005_solution-cg-spec-as-the-design-time-legality-gate.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.0 — Define Admissible Comparison and Aggregation for a Frame (CG-Spec)"
  - "G.0:4 — Solution — CG‑Spec as the design-time legality gate"
line_start: 157027
line_end: 157262
dependencies:
  - "A.10"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.CN"
  - "B.3"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.23"
  - "E.10"
  - "E.5"
  - "E.5.2"
  - "F.9"
  - "G.1"
  - "G.2"
  - "G.3"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.Core"
keywords:
  - "CG-Frame"
  - "CG-Spec"
  - "CL-routing"
  - "ComparatorSet"
  - "MinimalEvidence"
  - "RSCRTriggerKindId"
  - "ReferencePlane"
  - "ScaleComplianceProfile (SCP)"
  - "admissible comparison and aggregation"
  - "edition pins"
  - "evidence requirements"
  - "Γ-fold"
  - "Φ(CL)"
  - "Φ_plane"
---

### G.0:4 - Solution — CG‑Spec as the design-time legality gate

`CG‑Spec` is a **notation-independent** UTS-published object that, for a given `CG‑Frame`, defines:

* the **ComparatorSet** (explicit, finite, typed) permitted in this frame,
* the **ScaleComplianceProfile** (SCP) that constrains lawful operations per characteristic,
* **MinimalEvidence** requirements per characteristic and across the inputs to a comparator (lanes, carriers, any applicable freshness windows or crossing conditions, and failure behavior),
* the frame’s **penalty and trust folding wiring** (by explicit policy ids and edition pins),
* **AcceptanceStubs** as design-time templates (thresholds remain governed by CAL, not by CG‑Spec),
* optional method-family hooks (e.g., illumination/QD or explore↔exploit guards) *as wiring only*, with semantics governed by the corresponding patterns.

`CG‑Spec` constrains downstream gate checks by being *referenced and pinned*; it is not itself an admissibility mechanism.

#### G.0:4.1 - G.Core linkage (normative)

**Builds on:** `G.Core` (Part-G core invariants; governing-pattern citation)

**GCoreLinkageManifest (normative).**

Effective obligations/pins/triggers are computed by union expansion of the referenced ids (per `G.Core:4.2`).
Profiles/sets + explicit deltas; `Nil‑elision` applies.

* `CoreConformanceProfileIds :=`
  * `GCoreConformanceProfileId.PartG.AuthoringBase`
  * `GCoreConformanceProfileId.PartG.TriStateGuard`
  * `GCoreConformanceProfileId.PartG.UTSWhenPublicIdsMinted`
* `CorePinSetIds :=`
  * `GCorePinSetId.PartG.AuthoringMinimal`
  * `GCorePinSetId.PartG.CrossingVisibilityPins`
* `CorePinsRequired :=` *(delta over PinSets)*
  * `UTSRowId[]`
  * `ReferenceMap`
  * `ComparatorSetRef.edition`
  * `SCPRef.edition`
  * `ΓFoldRef.edition?`
  * `MinimalEvidenceRef.edition?`
  * `FailureBehaviorPolicyId?`
* `DefaultsConsumed := {DefaultId.GammaFoldForR_eff}` *(governing definition: `CC‑G5.4` per `G.Core.DefaultGoverningDefinitionIndex`)*
* `RSCRTriggerSetIds := {GCoreTriggerSetId.CGSpecGate}`
* `RSCRTriggerKindIds :=` *(delta over TriggerSets)*
  * `RSCRTriggerKindId.EvidenceSurfaceEdit`
  * `RSCRTriggerKindId.PenaltyPolicyEdit`
  * `RSCRTriggerKindId.TelemetryDelta`
  * `RSCRTriggerKindId.TokenizationOrNameChange`
  * `RSCRTriggerKindId.DefaultGoverningDefinitionChange`
* `TriggerAliasMapRef := ∅`

#### G.0:4.2 - CG‑Spec object model (normative)

`CG‑Spec` is authored per `CG‑Frame`. It SHALL:

* be **published to UTS** as a notation-independent object,
* reference CHR characteristics by id (measurement semantics remain governed by CHR packs),
* constrain what comparisons and aggregations are lawful in this frame via explicit comparator specs and SCP bindings,
* declare minimal evidence gates per characteristic and joint requirements in the comparator, including explicit failure behavior wiring,
* cite `CN‑Spec` for normalization/comparability policies (no duplication and no shadow specs),
* publish edition pins and policy ids so downstream selection, parity, shipping, and refresh can be reproducible and RSCR-aware.

#### G.0:4.3 - CG‑Spec conceptual model (normative)

Read the notation below as a description of the information the author has to supply. For example, `SCP` points from a characteristic to the operations its scale permits. Find the entry for the characteristic you want to compare. If the observations are ordered grades, a higher grade can indicate a better outcome without telling you how much better. Check what the receiving question needs before proposing an operation. A field marked `?` can still be required by the conditions of use. See G.Core §4.2.3 for conditional references.

The `Scope` entry groups two declarations. The claim scope answers whether the intended comparison applies under the conditions of a particular use. The task and object kinds specify what may enter the comparison. Test the proposed context slice against the former and the proposed task and object against the latter. C.22 calls the claim-scope field in its TaskSignature `ScopeSlice(G)`.

```
CG‑Spec :=
⟨
  UTS.id, Edition,
  Context, Purpose, Audience,

  Scope := ⟨ClaimScope: U.ClaimScope, Boundary: {TaskKinds, ObjectKinds}⟩,

  entityOfConcern,                     // entity judged, or the identified targets required by the comparison
  GroundingHolon?, ReferencePlane ∈ {world|concept|episteme}, // empirical ground when used, and the reference plane
  WorldRegime? ∈ {prep|live},          // refines ReferencePlane=world only

  ReferenceMap := minimal map{term/id → UTS|CHR|SoTA-pack refs},

  CNSpecRef := ⟨CN‑Spec ref, CNSpecRef.edition⟩,          // A.19.CN supplies the sole definition of the CN‑Spec governance card

  Characteristics := [CHR.Characteristic.id…],          // pointers only; authored in G.3 CHR pack

  // Edition-addressable segments (pins MUST be exposed)
  ComparatorSet := ⟨ComparatorSetId, ComparatorSetRef.edition, [ComparatorSpec…]⟩,
  SCP := ⟨SCPId, SCPRef.edition, map Characteristic.id → SCPEntry⟩,
  MinimalEvidence := ⟨MinEvId, MinimalEvidenceRef.edition?, map Characteristic.id → MinEvidenceEntry⟩,  // min pin: CGSpecRef.edition

  Γ‑fold := ⟨GammaFoldId, ΓFoldRef.edition?,   // pin the actual model/policy when a numerical fold is used
             defaultRef := DefaultId.GammaFoldForR_eff,
             override? := ⟨overrideRef, proof_refs, boundary_notes⟩
           ⟩,

  // Penalty routing and plane policies are by explicit policy ids.
  // For semantics (tri-state, receiving-use loss, model-bound assurance penalties, crossing visibility, comparison and selection results), cite G.Core and its governing definitions. The policy fields below are conditional; supply every reference required by the selected use or model.
  CL‑Routing? := ⟨policy_id, map Bridge.CL → penalty_spec⟩, // when the selected use or model maps Bridge.CL to a penalty
  Φ? := ⟨phi_policy_id?, phi_table_ref?, psi_policy_id?, phi_plane_policy_id?⟩, // when any of these policies is used

  AcceptanceStubs := [AcceptanceStubId…],     // templates only; thresholds remain governed by CAL (G.4)

  // These optional hooks specify wiring. The referenced method patterns define their semantics.
  E/E‑LOG Guard? := ⟨policy_id, pins…⟩,
  Illumination? := ⟨
    Q_refs ⊆ Characteristics, D_refs ⊆ Characteristics,
    DescriptorMapRef.edition?, DistanceDefRef.edition?, DHCMethodRef.edition?,
    InsertionPolicyRef?, PromotionPolicyId?
  ⟩,

  RSCR := ⟨
  RSCRTestId[]?,             // include tests or identify them by reference (CC‑G0‑09). SHOULD cover illegal_op_refusals, unit and scale legality checks, freshness windows, partial-order scalarisation refusals; threshold semantics; declared-model penalty calculations when used (including a selected CL→R_eff model);
                            // and refusal of degrade.order on unit mismatches (MM‑CHR).
    RSCRTriggerKindId[]
  ⟩,

  Naming := UTS Name Cards (designations under F.17/F.18 plus bridge notes),
  PublicIdContinuity := ⟨governing definition, DRR link, applicable refresh triggers, refresh cadence?, decay and aging policy?, deprecations⟩,
  Provenance := ⟨carrier types, SoTA-pack refs, DRR/SCR linkage⟩
⟩
```

**Local typing notes (normative, non-exhaustive).**

* `ComparatorSpec` MUST be typed against SCP/CHR constraints. The frame author records the comparators permitted by the governing arrangement. If it leaves a choice open, the party entrusted with that choice can select a comparator. An author commissioned to propose one can return a recommendation for adoption. Examples include dominance where lawful, lexicographic comparison over typed traits, an admissible median for ordinal data, a medoid given justified dissimilarities and a rule for combining them, and explicit weighted sums only when legality is proven and units are aligned.
* `MinimalEvidenceEntry` MUST declare: lane requirements, evidence carriers, freshness window (if any), and explicit failure behavior wiring. The semantics of `{pass|degrade|abstain}` and `degrade(mode=…)` are delegated to `G.Core`.

#### G.0:4.4 - Interfaces (normative)

| Interface          | Consumes                             | Produces / constrains                                                      |
| ------------------ | ------------------------------------ | -------------------------------------------------------------------------- |
| **G.0‑1 Charter**  | CG‑Frame brief, USM scope signals    | `CG‑Spec.Scope`, `entityOfConcern`, `ReferenceMap`                         |
| **G.0‑2 SCP**      | CHR pack refs (G.3), legality proofs | `CG‑Spec.SCP` + bindings to lawful operators/aggregators                   |
| **G.0‑3 Evidence** | SoTA inputs (G.2), source and carrier provenance account (A.10)   | `CG‑Spec.MinimalEvidence`, `Γ‑fold` segment pins, and any `CL‑Routing` or `Φ` ids required by the selected use or model    |
| **G.0‑4 Publish**  | All above                            | Versioned `CG‑Spec@UTS` plus Name Cards, public-id continuity records, and RSCR tests and trigger kinds  |
| **G.0‑5 Expose_CrossingHooks** | `CG‑Spec` + pins required by an applicable E.18 flow crossing or A.21 gate | Inputs for that crossing’s `GateChecks`: the required plane, intent, lane and lexical SD checks |
| **→ G.1**          | `CG‑Spec`                            | Generator guardrails (Comparator/SCP/MinEv pins); degrade/abstain wiring   |
| **→ G.2**          | `CG‑Spec`                            | Harvesting inclusion/exclusion and crossing policy constraints             |
| **→ G.3**          | `CG‑Spec`                            | Required CHR characteristics/scales/operators to exist                     |
| **→ G.4**          | `CG‑Spec`                            | Acceptance templates; evidence minima; Γ‑fold override proof hooks         |
| **→ G.5**          | `CG‑Spec`                            | Eligibility gates and explainability pins (Path/UTS/policy ids)            |
| **→ G.6**          | `CG‑Spec`                            | EvidenceGraph/SCR pinning surface (policy ids + Path/PathSlice discipline) |

#### G.0:4.5 - CG‑Spec authoring chassis (informative)

Begin with the receiving question. Gather what is available about the task, the things to compare, their operating circumstances, what users need from them, any limits set by rules, agreements or authorised allocations, candidate methods and earlier observations. Reuse an adequate frame. If the criteria are still open, work them out below before filling the specification. A first inquiry can tell you which characteristics need developing (G.3) and where to look for evidence (G.2). Use those results to finish the comparison rules. Then check the source selection and measurements against the rules adopted for this use. If a change could admit work left out earlier, reopen the search where it could have been excluded (C.37 §4.5). A later change can reopen either (§4.4).

##### G.0:4.5.1 - Obtain the comparison basis

1. **Find out what the comparison must settle.** Use C.39.RQ:4.1 to work backward from what the recipient must decide or explain using this comparison, and forward from what each proposed way can supply. If the decision affects work performed elsewhere, follow it to the result its recipients need and what has to be in place for them to use it. Inspect any request, relevant commitments or rules and available accounts of actual use. If you lack an earlier success or failure, try the proposed use on paper. Omit a step or delay a delivery. Trace who would first be unable to continue or would have to do extra work. For each difference that matters, find which property of the subject could account for it and what evidence could check that explanation. Trace a binding limit to the applicable rule, agreement or authorised allocation. Check which options that limit excludes. Read each observation against the task and circumstances it actually covered before relying on it here. Use the terms in force to establish any duty of the recipient to accept a result. Where the comparison applies in different circumstances for two uses, retain distinct scope slices.

   **Choose what to compare.** Locate the property that could settle the question. Compare the products for what their users can do with them, the work performed for the effort actually spent, or the methods for what their permitted executions could deliver. Establish which work used which method and produced which product wherever the conclusion relies on those links. A commission that already establishes the subjects and an applicable comparison rule can proceed directly to comparing them.

   **Choose the whole and model for the question.** What could change the required finding, decision or grounds? Keep the properties of the chosen parts fixed and vary how they depend on other parts or on a larger whole. If the answer changes, include the missing participant or account for its effect at the boundary. Trace that dependency separately for the system, its method, the performed work or another kind on which the answer relies. Within a fixed whole, could two admissible arrangements look alike in this model but require different answers? Determine what the model must then distinguish.

   Stop when the grounds suffice for each requested finding and decision over the promised range. A property of each member, a dependency between members and a property of their joint operation have different grounds. In the model, show which activities draw on the same resources, depend on the same conditions or hand work to one another whenever these links could change the answer. Check when they would have to do so. Distinguish the facts and modelling assumptions from the criterion the receiver wants to test. For a bound on actual behaviour, at least one configuration must fit the evidence and assumptions. A bound that settles the decision throughout that range can suffice. See C.37.MM:4.1.1 for choosing and connecting the ranges. For a limit on simultaneous use, combine the demands that can occur together at each instant before taking a bound over time (§5, backup jobs).

   **Set the feasibility criterion for the Method at the scale being judged.** One permitted way of carrying it out that achieves the required result establishes feasibility. To rule out the Method under the stated conditions, show that every way it admits fails, possibly because all need the same missing contribution. B.1.5:4.1 identifies what the whole Method requires and where it allows substitutes. If every successful execution would need a contribution that none of those ways can supply, success of the whole would contradict its own construction. A jointly workable substitute that delivers the required result settles feasibility positively. Separate successes of the constituents still need compatible handovers, resources and operating conditions to establish a way of carrying out the whole. This reasoning applies at each scale where its premises hold. A plan for two jobs describes proposed work. Their number and duration alone do not identify two constituent Methods. To establish that the result is present or was received, use evidence of that result for the subject and time in question. If the commission also specifies a Method, performer or occasion, establish those facts about the execution. An existing report may establish one or more of them. A separately commissioned new execution still has to take place.

   **Which conclusions still follow after a change of model?** Test the argument again. A revised model might rule out a case the original work still permits, admit one that could never occur or give the same answers throughout the intended range. If every success under the concrete conditions would also count as success in the abstract model, ruling out every abstract success rules out every concrete success. To establish concrete feasibility, justify that at least one admissible execution meets the concrete criterion. The abstract model can admit a combination its concrete counterpart rules out. B.5.MR:4.2 tests a claim of model refinement. For actual operating conditions, one genuinely admissible execution that meets the criterion establishes possibility. To rule out feasibility, cover the ways the practitioner is permitted to obtain the result. For instance, if success would force the same quantity to lie above one bound and below a smaller one, no execution can succeed. For a guarantee, establish who chooses the actions and what they can know in time. A promise that every permitted execution succeeds covers each such execution. A promise the operator can fulfil by an authorized policy needs one such policy that succeeds under every condition the other parties or the environment may present. G.5:4.4b develops that distinction for selection. If two defensible readings of a record give different answers, resolve the discrepancy or give the conditional answers. If at least one reading fits and every reading that fits gives the same answer to a question about the facts, report that answer even with the input unresolved. For a promise to act, take the chooser’s point of view. If several readings still fit at the time of choice, look for one action with a suitable continuation on all of them. Repeat with what the next chooser can tell. If you find a different plan for each reading, the information that would let you choose between them may arrive too late. A supported negative answer can complete an order to determine feasibility. An order to deliver the result or develop an alternative calls for further work.
2. **Turn the differences into characteristics.** Apply A.19.ECS:4.2. Start from the difference the recipient needs to establish. Vary a property of the object or its use and trace what changes in the comparison. For an acceptance test, try a case that passes, one that fails and one outside its scope. Account for any outcome that cannot occur. Separate independently required judgements, different object kinds and incompatible scales. Establish each characteristic’s subject, meaning, scale, applicable units and observation procedure through G.3/C.16. Could the retained readings together hide a difference needed for the comparison or its explanation? Restore it or limit the result. Reuse suitable domain definitions and validated procedures. For a missing characteristic or procedure, state what it must establish. If its development is part of the commission, develop it or obtain it from a qualified practitioner. To devise an observation, trace where the cases to be distinguished differ in the work or its results. Identify a signal the difference could produce there or later. Follow it through sampling, measurement and reporting. Could the same reading still result in both cases? Check whether the receiver can tell them apart as accurately and as soon as the use requires (C.16 §5.3.1).
3. **Choose the comparisons the question needs.** For each proposed comparison, state which relation between results the recipient must establish or use. Match that relation to the characteristics’ lawful operations: equality of categories, an order where justified, or a numerical operation whose scale, units and assumptions permit it. Retain separate coordinates when trade-offs have not been resolved. A weighted total requires a justified aggregation and the receiving preference basis. G.0 then enumerates this finite set of comparators and its legality conditions.

   Choose what will count once for that question. A comparison of two procedures on the same jobs and a comparison of the total workloads those procedures would generate answer different questions if either procedure changes which jobs arise. For results from several sources, establish which observations concern the same unit, population and period. Count shared cases as the chosen unit requires. Where matching is incomplete, a bound on the overlap may already settle a threshold. Preserve separate results when the requested comparison still depends on the unknown matches.
4. **Obtain the evidence minima from the claim.** Follow each required characteristic and comparator back to what would establish its inputs and applicability: for example, a traceable observation under the relevant operating conditions, an exact proof for a formal claim, or a justified transfer from a different population. Reuse the applicable domain qualification, measurement or acceptance method. If observations must come from one run or cover the same population, bind that joint condition to the comparator. Specify the carriers, conditions and checks it requires, and the consequence when they are missing or fail. G.2 can recover missing source support; G.4 carries the acceptance policy. A currentness window is needed when the claim’s use depends on it; a numerical support fold needs its actual model under B.3/C.2.2.
5. **Return the supported frame and its limit.** The available material may establish all required criteria, disqualify an operation, or leave a particular criterion, authority, measurement procedure or transfer premise unresolved. Keep those outcomes separate. Identify the source, responsible authority, observation or method construction that could settle an unresolved premise, and which comparison must wait for it. A descriptive comparison can remain useful when a required acceptance judgement is unavailable; it must retain that receiving-use limit.

For a construction from a request, a deadline and a resource allowance, see the backup jobs in §5. There a guarantee and a possible schedule need different grounds.

##### G.0:4.5.2 - Bind and publish the established basis

1. **Charter the frame.** Declare `Context`, `Scope`, `entityOfConcern`, boundary examples/non-examples and `ReferenceMap` from the receiving question and established conditions. For an earlier kit use G.Core:4.2.3 to recover the subject. A test stand can supply data about a component on it or the method used to inspect that component.
2. **Bind ComparatorSet, SCP and characteristics.** Enumerate the permitted comparator forms obtained above. Bind each to the CHR characteristics it uses and their scale, unit, polarity and other legality conditions. Include required links between observations. Identify each guard bound to a comparator by its reference or pin. Cite existing characteristic ids or publish new ones under UTS discipline.
3. **Declare MinimalEvidence.** For each characteristic, bind the required lanes/carriers, any applicable freshness window or crossing allowance, and explicit failure behavior (tri-state semantics delegated to `G.Core`). Keep unresolved prerequisites visible with the operations they prevent.
4. **Pin the support-composition basis.** Cite `DefaultId.GammaFoldForR_eff` for the model-qualified rule. When using a numerical fold or loss, pin its receiving model, compatible inputs, dependency assumptions and references that justify it; monotonicity and boundedness alone are insufficient. When no common aggregate is justified, the referenced rule retains separate support and a bounded synthesis. Publish any actually used Φ/CL policy ids; keep acceptance thresholds in G.4.
5. **Publish and register regression tests.** Publish `CG‑Spec@UTS` with edition-pinned segments; register RSCR tests for the frame’s legality surfaces and evidence minima. Preserve public-id continuity and deprecation notes. State the refresh triggers and any cadence justified by the frame’s use; emit canonical trigger ids when their conditions obtain.

#### G.0:4.6 - Extensions (pattern-scoped; non-core)

All blocks below are `GPatternExtension` modules (PatternScopeId; not new PatternIds). They store wiring only and cite governing patterns.

**GPatternExtension: SpecRefSurfaces**

* **PatternScopeId:** `G.0:Ext.SpecRefSurfaces`
* **GPatternExtensionId:** `SpecRefSurfaces`
* **GPatternExtensionKind:** `InteropSpecific`
* **GoverningPatternId:** `A.19.CN`
* **Uses:** `{A.19.CN}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum):**

  * `CNSpecRef.edition` (and any CN-side policy ids referenced by `CG‑Spec` fields)
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.LegalitySurfaceEdit}`
* **Notes (wiring-only):** `CG‑Spec` SHALL cite CN‑Spec; it SHALL NOT restate normalization/comparability semantics.

**GPatternExtension: BridgeAndCLWiring**

* **PatternScopeId:** `G.0:Ext.BridgeAndCLWiring`
* **GPatternExtensionId:** `BridgeAndCLWiring`
* **GPatternExtensionKind:** `InteropSpecific`
* **GoverningPatternId:** `F.9`
* **Uses:** `{F.9, G.7}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum):**

  * `BridgeCardId/BridgeId` (when the use relies on the corresponding semantic bridge)
  * the references for each actual correspondence and plane relation under G.Core §4.2.3, including `CL`, `CL^k` or `CL^plane` where used and the policy ids used by the loss model (`Φ`, `Ψ` or `Φ_plane`)
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.CrossingBundleEdit, RSCRTriggerKindId.PenaltyPolicyEdit, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.ReferencePlaneEdit}`
* **Notes (wiring-only):** Crossing semantics and penalty routing are delegated to `G.Core`; this module only lists the required pins used by `CG‑Spec` entries.

**GPatternExtension: SoTAPaletteInputs**

* **PatternScopeId:** `G.0:Ext.SoTAPaletteInputs`
* **GPatternExtensionId:** `SoTAPaletteInputs`
* **GPatternExtensionKind:** `DisciplineSpecific`
* **GoverningPatternId:** `G.2`
* **Uses:** `{G.2}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum):**

  * `SoTA-Pack@CG‑Frame` refs used to justify comparator admissibility, evidence minima, and crossing allowances (e.g., claim sheets, operator inventory, bridge matrix ids)
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.EvidenceSurfaceEdit, RSCRTriggerKindId.CrossingBundleEdit, RSCRTriggerKindId.FreshnessOrDecayEvent}`
* **Notes (wiring-only):** Any SoTA palette/tradition semantics are governed by `G.2`. `G.0` only requires that `CG‑Spec` entries cite the needed SoTA artefacts for auditability.

**GPatternExtension: QDAndExplorationHooks**

* **PatternScopeId:** `G.0:Ext.QDAndExplorationHooks`
* **GPatternExtensionId:** `QDAndExplorationHooks`
* **GPatternExtensionKind:** `MethodSpecific`
* **GoverningPatternId:** `C.18`
* **Uses:** `{C.18, C.19, C.23}`
* **⊑/⊑⁺:** `∅`
* **RequiredPins/EditionPins/PolicyPins (minimum):**

  * `DescriptorMapRef.edition?`, `DistanceDefRef.edition?`, `InsertionPolicyRef?`
  * `FailureBehaviorPolicyId` / SoS‑LOG branch policy id when `degrade(mode=…)` is used
* **RSCRTriggerKindIds:** `{RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.PenaltyPolicyEdit, RSCRTriggerKindId.TelemetryDelta, RSCRTriggerKindId.FreshnessOrDecayEvent}`
* **Notes (wiring-only):** `CG‑Spec` may declare QD/exploration hooks. The referenced method patterns define their semantics.

