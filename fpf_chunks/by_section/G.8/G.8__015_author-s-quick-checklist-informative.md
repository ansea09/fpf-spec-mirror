---
chunk_kind: "child"
pattern_id: "G.8"
pattern_title: "Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
section_id: "G.8:14"
section_title: "Author’s quick checklist (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/G.8/G.8__015_author-s-quick-checklist-informative.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.8 — Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
  - "G.8:14 — Author’s quick checklist (informative)"
line_start: 161374
line_end: 161387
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

### G.8:14 - Author’s quick checklist (informative)

* [ ] Can the selector recover which task and family the evidence covers, and the C.23 rule editions applicable to that admission? Resolve each ID in `SoSLogRuleId[]` to the edition used.
* [ ] Any numeric gates/thresholds are `G.4` Acceptance artefacts cited by id (no thresholds embedded in LOG or evidence descriptions).
* [ ] Evidence is citable: at run time use `PathId/PathSliceId` when available; at packaging time identify required evidence and provide resolvable references for the findings already used.
* [ ] Every actual sense, kind or plane correspondence retains its relation and receiving-use grounds under G.Core:4.2.3. For F.9 reuse, `G.8:Ext.BridgeReuseWiring` keeps the Bridge, separate bounded-use claim and reliance basis citable. `CL/CL^k/CL^plane` and `Φ/Ψ/Φ_plane` ids and editions are pinned when required by the calibration, receiving rule, loss calculation or named assurance account. Policy ids resolve under `F.8:8.1`.
* [ ] `PortfolioMode` and dominance defaults are not restated: cite each default's governing definition through `G.Core.DefaultGoverningDefinitionIndex` (governing definitions live outside `G.8`, typically `G.5`).
* [ ] When the bundle binds a QD use, its required descriptor, distance, insertion and emitter definitions are edition/policy pinned (`DescriptorMapRef.edition`, `DistanceDefRef.edition`, insertion/emitter policies); the exact space and its separate description-episteme reference are pinned iff cell boundaries/de-dup/parity depend on the space definition. Distinguish the space of possible values from the rule for assigning values (§4.2). Where you rely on an entry, check how it got its values. `PortfolioMode=Archive` alone does not activate these QD fields.
* [ ] Pin any `GeneratorFamilyRowRef` used. For open-ended use add `TransferRulesRef.edition`, the applicable validity region and coupler policies. With transfer unresolved, use B4 to select and recheck a jointly feasible restriction or abstain. Report unavailable grounds and skipped judgements under C.23:4.2.1.
* [ ] The findings address the work the rule can admit. For a required class resolve the G.4 input declaration, scheme edition, subject, validity and permitted comparison.
* [ ] RSCR triggers are emitted as canonical `RSCRTriggerKindId` values (no prose-only “reasons”).
* [ ] Notation independence (`E.5.2`) and twin‑register discipline (`E.10`) are respected for all published heads/ids.
* [ ] If authoring tools materially shaped the rule or evidence description, cite `AuthoringMethodDescriptionRefs?[]` (edition‑pinned) for cross‑stance traceability.

