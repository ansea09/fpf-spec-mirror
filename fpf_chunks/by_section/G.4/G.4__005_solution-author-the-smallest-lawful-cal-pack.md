---
chunk_kind: "child"
pattern_id: "G.4"
pattern_title: "CAL Authoring for a CG-Frame: Operators, Acceptance Clauses, Evidence Wiring"
section_id: "G.4:4"
section_title: "Solution — author the smallest lawful CAL pack"
source_path: "FPF-Spec.md"
output_path: "by_section/G.4/G.4__005_solution-author-the-smallest-lawful-cal-pack.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "G.4 — CAL Authoring for a CG-Frame: Operators, Acceptance Clauses, Evidence Wiring"
  - "G.4:4 — Solution — author the smallest lawful CAL pack"
line_start: 157126
line_end: 157390
dependencies:
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.18"
  - "A.19"
  - "A.2.1"
  - "A.2.6"
  - "A.21"
  - "A.6.1"
  - "B.3"
  - "B.3.4"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.23"
  - "E.17"
  - "E.18"
  - "E.8"
  - "F.17"
  - "F.6"
  - "F.9"
  - "G.0"
  - "G.1"
  - "G.10"
  - "G.11"
  - "G.2"
  - "G.3"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.8"
  - "G.9"
  - "G.Core"
  - "U.ClaimScope"
keywords:
  - "CAL Pack@CG-Frame"
  - "Context charter"
  - "acceptance clause"
  - "legal flow"
  - "pass \\"
  - "typed operator card"
---

### G.4:4 - Solution — author the smallest lawful CAL pack

#### G.4:4.0 - Practitioner authoring path C1–C9

Complete these actions in order. Extend a step only when the task needs the additional input named there.

1. **C1 — Charter the scope.** Name the exact `CG‑Frame`, `EntityOfConcern`, `ReferencePlane`, task, `CNSpecRef.edition`, and `CGSpecRef.edition`. State the assumptions and their range in ordinary language. Work back from the result the recipient needs to assess. If the same observations about the parts could accompany different decisions about the whole, trace how the parts work together. Look for a handover, a shared dependency or an effect on the whole that the separate observations miss. Check whether an applicable rule or agreement settles what counts as acceptable and for whom. Reuse a governing criterion that already resolves the question.

   **If you must construct the criterion**, follow each result into the work it should enable ([A.19.ECS §4.2, step 9](https://fpf.tools/A.19.ECS:4.2)). Vary what is delivered and when. Identify which combinations let the recipient continue and which choices the recipient needs to retain. Compare these combinations with what any applicable terms of delivery promise. Keep a proposed criterion distinct from an agreed one. Try withdrawing one way of supplying the result. What can the recipient still do? Check proposed withdrawals together as well. If any one way will suffice, work out which differences the recipient can detect before choosing. Group the cases the recipient cannot yet distinguish. Rule out a choice if it leaves any case in the group without a feasible continuation. A guarantee requires at least one common choice for each group. At each later choice, regroup all histories still possible by what that person or system can tell then. Check that the choices together secure a continuation in every such history (C.43 §4.2). For the intended use keep the combinations that support it. Check separately which satisfy all simultaneous obligations. Where the work or the obligations depend on the same subject, occasion or resource, use that same one throughout. Check that the readings determine the answer.

   **Will one upper limit do?** For readings with a justified total order, apply the lower-limit test in A.19.ECS §4.2, step 9 with the order reversed. A rejected reading at or below an accepted one rules out an upper limit. For a finite list with both outcomes established and no undecided cases, the highest acceptance gives an inclusive limit if all rejections lie above it. If all attainable readings pass or all fail, state that result directly. On a real interval, first check that the same reading always gives the same decision. When both passes and failures occur, find the readings C1 accepts. For each option described by inequalities, solve them together. Keep the readings common to all the tests that must pass together. Where C1 allows any one of several ways to qualify, take the union of their accepted ranges. If accepted values extend arbitrarily far upwards, no upper limit can admit all of them and exclude any rejection. Otherwise try their least upper bound. Show that every attainable reading below it passes and every one above it fails. If equality is attainable, apply C1 at the boundary and include it exactly when C1 accepts it. If an unresolved case could change the conclusion, withhold that conclusion. With unordered categories, state the admissible categories directly.
2. **C2 — Declare one typed operator.** Start from what C1 requires you to establish. For each distinction in C1, find the measurement or classification results that could establish it. Look for a pair of cases that agree on those inputs and require different answers. If you find one, recover the missing distinction before proposing an operation (G.0 §4.5.1). For an existing proposal, trace the comparison or calculation back to the results it uses. Check the units, scale and permitted operations (G.3 §4.3 S4–S7). Give the operator a stable id, CHR-typed signature, preconditions, postconditions, result kind and a reference to the failure rule in this card or a shared policy. The card declares the operation under `A.6.1`. Evidence for an application comes from its execution (§4.4a).
3. **C3 — Declare one acceptance clause.** Name the exact Characteristic and the A.6.1 argument declaration for the relevant C.16 measurement result or scheme classification (§4.2). Use C1 to identify which combinations the recipient can accept. Before writing a test on the measurements or classifications, check that identical inputs cannot call for different verdicts. If they can, recover the missing distinction or limit the claim. For a finite list, assign each possible input the verdict that C1 gives all cases with that input. For a numerical scale, try the limit derived above. For a more general condition, [express each way to qualify](https://fpf.tools/A.19:0) in terms of the available results and specify how the alternatives combine. Try cases just inside and outside a proposed limit where the scale allows them. Across the declared scope, check for a case the test admits but C1 excludes and one C1 admits but the test excludes. Compare the verdict with what the available evidence warrants in each case, including when that evidence leaves the answer open. Rule out both reversals and discrepancies involving `unknown` before claiming agreement. State the test (predicate or threshold), `ClaimScope`, any evaluation window required by the predicate or receiving use, any separate qualification window that limits use, unknown handling, and the stated stop, degrade, or abstain behavior. Keep the exact current result episteme for the later application. If the clause claims statistical risk or coverage control, also name the loss, target, calibration population and window, sampling or exchangeability assumptions, declared treatment of shift, and the exact policy that states the guarantee.
4. **C4 — Compose only a legal flow.** Cite the operators and gating clauses. Start with the kind of result each operation returns. Check what the next operation can accept. If it needs only part of the result, show how to obtain that part and keep the original result available. For each possible return, work out what the gating clauses would report and which action the policy calls for on that verdict. Where the flow continues, check that what reaches the next operation meets its preconditions and suffices for the use it makes of that input. Account for any stop or change of operation under the applicable rule. An admitted CPM comparison gives a set of relation tokens. If the next step needs one winner, show what authorises that selection and how it is made. Report the comparison and any selector’s own declared outcome separately. A directed acyclic graph (DAG) can describe a possible composition. Evidence of execution establishes which work ran.
5. **C5 — Name the minimum evidence/currentness need.** Cite the exact A.10 sources and provenance and the currentness conditions needed to judge the clause (B.3.4, with G.11 for refresh). Do not turn an evidence profile, citation, or graph membership into a verdict or actual reliance.
6. **C6 — Add an extension only when the task needs one.** Select its current subject pattern first, then pin only the descriptor, distance, insertion, exploration, branch, or path records that change the present CAL action. Otherwise omit the extension.
7. **C7 — Record proof or an explicit gap.** For every operator, flow, or clause, cite each required justification for legality, monotonicity or boundedness. If any required justification is missing, publish the gap and the consequent degrade/abstain behavior.
8. **C8 — Exercise declaration behavior.** Provide one worked authoring example and focused conformance tests for illegal operations, `pass | fail | unknown`, currentness conditions when they are part of admissibility, and failure behavior. The example and test remain declarations/test records unless separately grounded dated work is named.
9. **C9 — Publish and hand off.** Mint stable ids and continuity notes. When G.5 selection uses these gates, publish an immutable `TaskMap` edition. It cites the exact charter edition, the already constituted C.22 `TaskSignatureRef`, the task, and edition-bearing operator, flow, gating-clause, and evidence-profile refs; the cited evidence profiles carry the needed currentness pins. It neither constructs the TaskSignature nor copies clause thresholds. Use G.11 for change refs; G.4 defines no refresh rule or runtime occurrence or result.

To check completeness, start with the pack, its accessible references and the evaluator’s stated preparation. Without relying on private knowledge of the author’s work, recover the receiver’s criterion and derive which inputs and checks each application needs. Apply C3 in both directions, including cases where the evidence leaves the answer open. Check a plausible result that would satisfy the component clauses yet fail a joint obligation, and a satisfactory result the proposed rule could exclude, when such cases are possible. If composition exposes a missing input or a mistaken scope, return to the affected declaration. The manifests, schemas, interfaces and optional extensions below make the same pack citable.

#### G.4:4.1 - G.Core linkage (normative)

**Builds on:** `G.Core` (Part-G core invariants)

**GCoreLinkageManifest (normative).** Canonical shape, Nil‑elision, and the Expansion rule are defined in `G.Core`.

```text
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

CorePinsRequired := {
UTSRowId[],                 // CAL artefacts are public ids (Name Cards plus public-id continuity notes)
ΓFoldRef.edition?            // pin an actual numerical composition model/policy when used; otherwise cite the governing rule
},

// consumed iff no explicit `ΓFoldRef.edition` override is pinned
DefaultsConsumed := { DefaultId.GammaFoldForR_eff },

RSCRTriggerSetIds := { GCoreTriggerSetId.SoTAHarvestSynthesis },
RSCRTriggerKindIds := {      // deltas (Expansion rule applies)
  RSCRTriggerKindId.PenaltyPolicyEdit,
  RSCRTriggerKindId.DefaultGoverningDefinitionChange,
  RSCRTriggerKindId.BaselineBindingEdit
}
⟩
```

By the `G.Core` Expansion rule, the effective conformance ids / trigger kinds / pin obligations for `G.4` are the expansions of the referenced profiles/sets/pin‑sets plus the explicit deltas above.

Notes (normative intent, delegated semantics):

* Distinguish the clause verdict (`pass`, `fail`, `unknown`) from a guard decision (`pass`, `degrade`, `abstain`). Apply `G.Core` for the guard, penalty routing, set-return discipline, crossing visibility, the P2W split and typed RSCR causes. Its Default Governing Definition Index identifies the rule for each default.
* EvidenceGraph/Path pins, when used, are declared only via **`G.4:Ext.EvidenceGraphWiring`** in **G.4:4.5**.
* Method‑specific pins (e.g., QD descriptor/distance/insert policy pins; open‑ended transfer rules pins) MUST appear only in **Extensions** blocks (see **G.4:4.5**) and MUST NOT introduce competing defaults.

#### G.4:4.2 - `CAL Pack@CG-Frame` surface (kit governed by this pattern)

`CAL Pack@CG-Frame` is the CG‑Frame’s published CAL Pack. Minimally, it provides:

* `CAL.Charter` — identification and assumption basis for this CAL pack:

  * cites the exact `CGFrameId`, `EntityOfConcernRef`, and `ReferencePlane`,
  * cites the governance and legality records (`CNSpecRef`, `CGSpecRef`) by edition,
  * records the assumption envelope on which the acceptance predicates rely without minting another governance or legality record.
* `TaskMap` — the conditional G.4 handoff record to `G.5` when CAL gates are current; one exact edition names the task, cites the already constituted C.22 `TaskSignatureRef` and exact charter edition, and cites the acceptance-clause, operator, flow, and evidence-profile refs that selection consumes. It does not constitute the TaskSignature or contain threshold values.
* `CAL.Operator[]` — UTS‑published typed operation declarations governed by `A.6.1`; a card declares possible arguments, result kinds, and conditions but does not assert that an operation ran:

  * declared signature over CHR types,
  * declared preconditions and postconditions, including references to legality guard macros, a reference to the applicable failure rule,
  * provenance and evidence hooks identified by ids or pins independently of tool behavior.
* `CAL.Acceptance[]` — typed predicate declarations whose use is bounded by the declared `ClaimScope`, any evaluation window required by the predicate or receiving use, and any separate qualification window that limits use; a clause declares how an actual application is judged but is not itself a verdict:

  * binds to CHR characteristic ids and to exact A.6.1 argument declarations for admissible result epistemes (and, when inducing numeric comparison or aggregation, to `CG‑Spec.characteristic` ids),
  * keeps the exact current result episteme in the later application binding rather than in the reusable clause,
  * exposes unknown handling and failure behavior via policy pins.

Each `resultInputDeclarationRef` resolves an A.6.1 `ArgumentDeclaration`. For a measurement, require the C.16 result episteme. For a classification required by contract (C.23), name the classification Characteristic and bind the assigned class as its value. Identify the scheme, edition, authority, subject, class meanings and validity. For “at least” use the scheme’s order. Known incomparability fails that test. An unresolved comparison follows the clause’s uncertainty rule. Admit the episteme stating that assignment only for the inference it supports. Establish a measurement separately if the clause also requires one. The declaration states the ValueKind and binding designation rule and requires a result for the named Characteristic with the admissible shape. A one-off clause may also cite an already existing episteme in `fixedResultEpistemeRefs[]?`; mark that clause one-off instead of presenting it as reusable.
* `CAL.Flow[]` — legality‑checked declarations of possible operator composition; a declared DAG is not performed work:

  * declares the operator’s result kind, including a set of relation tokens for an admitted CPM comparison or the selected candidates for a set-returning selection. A scalar result requires a lawful operator,
  * records which acceptance clauses gate which flows.
* `CAL.EvidenceProfiles` — evidence wiring surface:

  * lane tags under their declared regime / provenance anchors / policy pins needed for `SCR` and audit surfaces,
  * currentness conditions needed by the receiving use, with freshness-window and decay/Γ_time policy refs pinned only when those mechanisms are used.
  * explicit `ReferencePlane` and any used penalty-policy refs (`Φ(CL)`, `Ψ(CL^k)`, `Φ_plane`); the ProofLedger supplies the receiving quantity, scale, input meanings, assumptions, and derivation or calibration. Monotonicity and boundedness alone do not justify a numerical loss.
* **Optional** `CAL.NQD[]` — QD/OEE‑related calculus surfaces when declared:

  * descriptor/distance/insertion artifacts are pinned by ids/editions,
  * method-specific patterns such as `C.18` and `C.19` define the semantics used by CAL.

A CAL clause that consumes G.7 calibration states its exact receiving use and premises. A locally justified CL threshold is an additional policy condition; the ProofLedger and named authority must support that condition. It does not replace the bounded-use claim, target classification or reliance result. A policy waiver changes only the authorized policy condition.

* `CAL.ProofLedger` — a proof/justification ledger:

  * links operator/flow/clause ids to their needed legality and soundness results; a numerical support fold includes the B.3/C.2.2 receiving model, compatible scales and inputs, dependence assumptions, and boundary behavior.
* Publication artifacts:

  * UTS Name Cards under F.17/F.18 for all public ids,
  * ids for RSCR tests and worked examples,
  * deprecation notices and edition bump notes as public-id continuity records.

Boundary discipline (normative):

* **No shadow specs**: CAL artefacts cite `CN‑Spec`/`CG‑Spec` and do not introduce competing “local specs” (delegated; see `CC‑GCORE‑CN‑CG‑1` via **CC‑G4‑CoreRef**).
* **Shipping boundary:** `G.10` governs shipping; see `CC‑GCORE‑SKP‑1` via **CC‑G4‑CoreRef**.
* **Refresh boundary:** CAL publishes pins/payload for refresh; `G.11` governs refresh orchestration.

**Minimal schema fragments (notation‑independent; fields for citation, not an implementation schema):**

```
CAL.Charter :=
  ⟨ charterId, charterEdition, cgFrameId, entityOfConcernRef, referencePlaneRef,
    CNSpecRef.edition, CGSpecRef.edition, assumptionEnvelope ⟩
CALCharterRef := <charterId, charterEdition>

TaskMap :=
  ⟨ taskMapId, taskMapEdition, charterRef := CALCharterRef,
    taskRef, taskSignatureRef := TaskSignatureRef,
    acceptanceClauseRefs[], operatorRefs[], flowRefs[], evidenceProfileRefs[] ⟩
TaskMapRef := <taskMapId, taskMapEdition>

CAL.Pack@CG-Frame :=
 ⟨ calPackId, charterRef, taskMapRef?, operatorIds[], acceptanceClauseIds[], flowIds[],
 evidenceProfileIds[], proofLedgerId, nqdIds[]?,
    utsRowIds[], workedExampleIds[], rscrTestIds[], publicIdContinuityNoteIds[] ⟩

CAL.Operator :=
  ⟨ operatorId(UTS), signature(CHR-typed), preconditions[], postconditions[],
  evidenceProfileRefs[]?, failureBehaviorRef, crossingRefs[]? ⟩

CAL.Acceptance :=
  ⟨ clauseId(UTS), characteristicRefs[], resultInputDeclarationRefs[],
    fixedResultEpistemeRefs[]?,              // deliberately one-off clause only
    cgSpecCharacteristicRefs[]?, predicateRef, claimScopeRef,
    evaluationWindow?, qualificationWindow?, unknownHandlingRef,
    failureBehaviorRef, evidenceProfileRefs[]?, crossingRefs[]? ⟩

CAL.Flow :=
  ⟨ flowId(UTS), dag(operatorIds, edges), gateClauses(acceptanceClauseIds),
    resultKind, decisionAidPolicyRef? ⟩

CAL.EvidenceProfile :=
  ⟨ evidenceProfileId(UTS), lanes(declared tags), anchors(A.10)[],
    freshnessPolicyPins[]?, penaltyPolicyPins[]?, ΓFoldRef.edition? ⟩
```

`lanes` carries the tags and meanings of the declared evidence-lane regime; when a CHR charter supplies that regime, retain its tags and meanings. The assurance claim, receiving use and selected contributions follow `B.3`/`B.3.3`. Keep any consumed `C.2.2:4.1` tuple, with its exact claim and `F`, `G` and `R_eff` values, separately recoverable from the lane tags.

`CALCharterRef` and `TaskMapRef` each resolve one immutable edition. A changed charter, task, TaskSignature edition, clause, operator, flow, evidence profile, or edition-bearing cited list creates a new `taskMapEdition`; an old `TaskMapRef` continues to resolve its old values. The C.22 TaskSignature remains a separately constituted episteme. The map relates that exact signature to the CAL declarations used by selection but neither derives the signature nor duplicates their thresholds.

When CAL authoring relies on SoTA coverage, consume G.2's pack `CoverageJudgementRef` with its HarvestPolicy basis and receiving question. Preserve the distinction between family coverage and lineage/material-entry plurality. A CAL clause does not turn a combined method/generator count into method-only coverage.

#### G.4:4.4 - Interfaces (minimal I/O surface)

| Interface                 | Consumes                                            | Produces                                                                                  |
| ------------------------- | --------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `G.4-1 Charter`           | exact `CGFrameId`, `EntityOfConcernRef`, `ReferencePlane`, `CNSpecRef.edition`, `CGSpecRef.edition`, assumption envelope, SoTA inputs, `CHR Pack@CG-Frame` | one immutable `CAL.Charter` edition and its `CALCharterRef` |
| `G.4-2 Operators`         | CHR typing + SoTA operator inventory                | `CAL.Operator[]` (UTS ids; typed signatures; refs to evidence profiles, guards and failure behavior)  |
| `G.4-3 Acceptance`        | task intent, exact Characteristic and A.6.1 result-input argument declarations, `ClaimScope`, any evaluation window required by the predicate or receiving use, any separate qualification window that limits use, policy pins, and CHR characteristics; exact result-episteme refs only for a clause explicitly marked one-off | `CAL.Acceptance[]` (typed predicate or threshold; admissible result-input declarations; scope; applicable evaluation and qualification windows; currentness pins when used; unknown and failure behavior refs) |
| `G.4-4 Flows`             | Operator cards + admissible aggregators             | `CAL.Flow[]` (legality‑checked compositions; declared result kind)                        |
| `G.4-5 NQD Surface`       | Task intent + policy pins + (optional) QD/OEE inputs | `CAL.NQD[]` (descriptor/distance/insertion refs + edition pins; optional)  |
| `G.4-6 Publish` | The declarations, proofs or explicit gaps, tests and examples. For selector gates include the task and matching C.22 `TaskSignatureRef`. | Versioned `CAL Pack@CG-Frame`, exact `CALCharterRef`, UTS entries, RSCR tests, Worked-Examples and public-id continuity notes. For selector gates include `TaskMap` and `TaskMapRef` as in C9. |

#### G.4:4.4a - Declaration-to-runtime evaluation boundary (normative)

A CAL pack declares reusable operations and clauses. Its stored references describe how to evaluate. For a question about an existing verdict, first establish whether the verdict covers the subject, clause, inputs and use in question. Follow the account back to what the evaluator received, the rule in force and the result they returned. An authoritative record can establish the earlier verdict even when the inputs cannot be recovered. A fresh test supplies its own verdict. To report what happened earlier, retain only what the records or other evidence support. A commission for a fresh application calls for that work even if the earlier verdict is known. To establish or perform an application, recover the following runtime chain:

1. Name one exact `EvaluationMethod` (`U.Method`). Its `U.MethodDescription` may state generic participants, parameters, effects, and evaluation conditions, but it carries no actual-participant slots and no intrinsic claim that a test, proof, or acceptance event occurred.
2. Cite the exact `CAL.Operator`, `CAL.Flow`, and `CAL.Acceptance` declarations as `A.6.1` operation semantics. Resolve the clause's `resultInputDeclarationRef`, then bind the exact current result episteme for the measurement or classification required in this application and test it against the declaration's Characteristic and admissible result shape. Use the exact `A.6.1` declaration and application bindings; do not infer them from a compatible signature, `TaskMap`, or stored reference.
3. For an actual application, use A.15.1 to establish the dated evaluation Work or Work occurrences on which the verdict depends, including the enacted Method, temporal extent, performance history and containing-System relation. When results of separate evaluations jointly support the verdict, explain that connection. Apply A.13 at the scale of each performance claim. A service can have evaluated a batch while the operator of a particular instrument remains unknown. To attribute a contribution under a particular assignment, establish that contribution and the obtaining assignment under F.6. Recover the relevant subject, resources, direct participation and A.6.1 application bindings. Retain the grounds consumed by the receiving claim. This Work account applies when evaluation is claimed as `U.Work`.
4. State the local result under its direct predicate and pattern. A `CAL.Acceptance` application yields its exact `pass | fail | unknown` verdict; use A.19 for comparison and selection results, C.16 for measurement results, and C.11 for a decision result. No generic evaluation-result or work-result field substitutes for these objects.

   **What follows with incomplete readings?** For a claim that must hold across the admitted possibilities, first establish that at least one combination fits the evidence. If none fits, revisit the assumptions and the readings. Use one value of each common unknown throughout a combination. For two events in the same probability model, start with the overlap bounds from the two marginal probabilities (B.1.3 §4.3). Check which values remain possible under any further conditions on their dependence. Establish whether their joint occurrence is itself the criterion or only necessary for it (see §5). Can any such combination violate the criterion? Can any meet it? Excluding violations establishes satisfaction. Excluding satisfaction establishes a shortfall. With both possible, the evidence leaves the underlying outcome open. A loose bound crossing the threshold alone establishes neither possibility. Apply the declared policy for this state of knowledge. The policy can require withholding approval even when no violation has been established.
5. When a durable assertion is needed, constitute one `C.2.1` result episteme whose ClaimGraph states that local result, evaluated subject, interpretation basis, polarity or domain status, and uncertainty when current. The episteme is not the domain result and does not create it.
6. Use A.10 for source recovery and provenance, adding G.6 for a shared or required path. Check currentness for this use under B.3.4 and apply G.11 for refresh. State the A.10 evidence-provenance account and local `RelianceDisposition` for the bounded use, citing the direct rule for any reliance relation. Enter B.3 when an actual named assurance claim is current; a consequential use without one retains its direct governing rule. A citation, ledger edge, evidence profile, disposition, or assurance record does not establish the work, participant, application, or local result it describes.
7. A later selector, acceptance action, or decision is another governed occurrence. It relies on the result episteme through an exact premise, reference, decision-use, or operation-argument relation; mere storage, citation, or graph membership does not establish actual use.

This chain keeps declaration, execution, local result, result episteme, provenance, bounded reliance, currentness, acceptance, and decision independently recoverable.

#### G.4:4.5 - Extensions (pattern‑scoped; non‑core)

`G.4` supports method‑family and discipline‑specific calculus variations exclusively via pattern‑scoped extensions.

**GPatternExtension block: `G.4:Ext.EvidenceGraphWiring`**
- **PatternScopeId:** `G.4:Ext.EvidenceGraphWiring`
- **GPatternExtensionId:** `EvidenceGraphWiring`
- **GPatternExtensionKind:** `InteropSpecific`
- **GoverningPatternId:** `G.6`
- **Entry:** use when this CAL pack needs to cite an addressable G.6 path or slice, whether one receiving use requires it or several consumers share it.
- **Stop:** omit the block when a local A.10 source-to-use account is sufficient; remove it when no current clause, proof, or example cites the path.
- **Uses:** `{G.6}`
- **⊑/⊑⁺:** `∅`
- **RequiredPins/EditionPins/PolicyPins (minimum):**
  - `EvidenceGraphId?`
  - `PathId[]/PathSliceId[]`
  - `UTSRowId[]` (for cited artifacts)
- **RSCRTriggerSetIds:** `∅`
- **RSCRTriggerKindIds:** `{RSCRTriggerKindId.EvidenceSurfaceEdit, RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.PolicyPinChange}`
- **Notes:** CAL proofs and examples may cite G.6 evidence paths by these ids.

**GPatternExtension block: `G.4:Ext.NQD`**
- **PatternScopeId:** `G.4:Ext.NQD`
- **GPatternExtensionId:** `NQD`
- **GPatternExtensionKind:** `MethodSpecific`
- **GoverningPatternId:** `C.18`
- **Entry:** use only when the current task applies a C.18 quality-diversity/archive method and its descriptor, distance, insertion, or archive policy must be pinned for CAL use.
- **Stop:** omit or retire the block when the task has no current archive/QD clause or when those refs no longer change a CAL action.
- **Uses:** `{C.18}`
- **⊑/⊑⁺:** `∅`
- **RequiredPins/EditionPins/PolicyPins (minimum):**
  - `DescriptorMapRef.edition`
  - `DistanceDefRef.edition`
  - `InsertionPolicyRef`
  - `ArchiveRef?`
  - `TaskSignatureRef?` (if activation is TaskSignature‑bound)
- **RSCRTriggerSetIds:** `∅`
- **RSCRTriggerKindIds:** `{RSCRTriggerKindId.EditionPinChange, RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.TelemetryDelta, RSCRTriggerKindId.FreshnessOrDecayEvent}`
- **Notes:** C.18 defines QD semantics. CAL pins the descriptor, distance and insertion records needed to reproduce archive behavior. Any archive/illumination summaries (e.g., coverage / QD‑score / occupancyEntropy / filledCells) are published as report‑only outputs unless an explicit CAL acceptance clause/policy authorizes promotion.

**GPatternExtension block: `G.4:Ext.EELog`**
- **PatternScopeId:** `G.4:Ext.EELog`
- **GPatternExtensionId:** `EELog`
- **GPatternExtensionKind:** `MethodSpecific`
- **GoverningPatternId:** `C.19`
- **Entry:** use only when the current task has a C.19-governed exploration/exploitation budget or probe-accounting rule that changes a CAL clause or failure branch.
- **Stop:** omit or retire the block when no current CAL action consumes those C.19 refs.
- **Uses:** `{C.19}`
- **⊑/⊑⁺:** `∅`
- **RequiredPins/EditionPins/PolicyPins (minimum):**
  - `ExploreExploitBudgetPolicyRef`
  - `ProbeAccountingRef?`
  - `FailureBehaviorRef?` (if probe/sandbox is policy‑bound)
- **RSCRTriggerSetIds:** `∅`
- **RSCRTriggerKindIds:** `{RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.TelemetryDelta, RSCRTriggerKindId.FreshnessOrDecayEvent}`

**GPatternExtension block: `G.4:Ext.SoSLogBranches`**
- **PatternScopeId:** `G.4:Ext.SoSLogBranches`
- **GPatternExtensionId:** `SoSLogBranches`
- **GPatternExtensionKind:** `MethodSpecific`
- **GoverningPatternId:** `C.23`
- **Entry:** use only when C.23-governed SoS-LOG branches currently explain a CAL degrade/abstain path.
- **Stop:** omit or retire the block when those branch/rule ids no longer change a current CAL clause, flow, or explanation.
- **Uses:** `{C.23}`
- **⊑/⊑⁺:** `∅`
- **RequiredPins/EditionPins/PolicyPins (minimum):**
  - `SoSLogRuleId[]`
  - `SoSLogBranchId[]`
  - `FailureBehaviorPolicyId`
- **RSCRTriggerSetIds:** `∅`
- **RSCRTriggerKindIds:** `{RSCRTriggerKindId.PolicyPinChange, RSCRTriggerKindId.EvidenceSurfaceEdit, RSCRTriggerKindId.TelemetryDelta}`
- **Notes:** The pinned C.23 branches and rules explain the clause's degrade/abstain behavior.

