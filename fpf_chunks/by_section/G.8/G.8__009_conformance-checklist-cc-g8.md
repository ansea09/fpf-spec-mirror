---
chunk_kind: "child"
pattern_id: "G.8"
pattern_title: "Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
section_id: "G.8:8"
section_title: "Conformance Checklist (CC‑G8)"
source_path: "FPF-Spec.md"
output_path: "by_section/G.8/G.8__009_conformance-checklist-cc-g8.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "G.8 — Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
  - "G.8:8 — Conformance Checklist (CC‑G8)"
line_start: 159034
line_end: 159075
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

### G.8:8 - Conformance Checklist (CC‑G8)

* **CC‑G8‑CoreRef (G.Core conformance bridge).**
  A conforming `G.8` SHALL satisfy the **effective** set of `CC‑GCORE‑*` obligations implied by `G.8:4.1` (expanded per `G.Core:4.2`), including required pins, trigger sets, and Default Governing Definition Index citation.

* **CC‑G8‑1 (No thresholds in LOG).**
  The applicable G.4 AcceptanceClause SHALL state the admission threshold or the requirement to meet a specified class under a named external scheme. For a measured value establish its C.16 basis. For an assigned class bind the scheme result under G.4 §4.2. The scheme’s authority defines the class and any comparison the scheme permits. The LOG bundle cites the clause and the external source it relies on.

* **CC‑G8‑2 (Tri‑state discipline; delegated).**
  Guard outcomes SHALL obey the tri‑state domain and unknown handling defined in `G.Core` (delegation to `CC‑GCORE‑GUARD‑1`).
  Any sandbox/probe‑only behaviour SHALL be represented as an explicit `C.23` branch and MUST pin (and record) the controlling policy id (typically an E/E‑LOG policy id via `C.19`), rather than inventing a fourth status or silently coercing unknowns.

* **CC‑G8‑3 (Path citation when evidence is path‑addressable).**
  For each recorded `pass/degrade/abstain` outcome whose evidence is path-addressable under `G.6`, the run-time `AdmissibilityLedger` MUST cite that `PathId/PathSliceId`. Directly cited evidence SHALL retain its source, locator and supported premise under §4.4, including the basis actually available for an early `abstain`. At packaging time, the bundle SHALL identify the evidence required by the rule and provide resolvable references for any findings already relied on. An untried rule supplies no result for a future run.

* **CC‑G8‑4 (Crossing visibility and penalty routing; delegated).**
  Any cross-Context or cross-plane reuse asserted by the bundle/ledger SHALL satisfy the core crossing visibility and penalty routing invariants (delegation to `CC‑GCORE‑CROSS‑1` and `CC‑GCORE‑PEN‑1`).

* **CC‑G8‑5 (PortfolioMode/dominance hygiene; delegated).**
  The bundle/ledger SHALL treat `PortfolioMode` and dominance fields as pinned inputs and SHALL cite the governing definition for each omitted default through `G.Core.DefaultGoverningDefinitionIndex` (delegation to `CC‑GCORE‑DEF‑1` and `CC‑GCORE‑SET‑1`; governing definitions include `CC-G5.23` for `DefaultId.PortfolioMode` and `CC‑G5.28` for `DefaultId.DominanceRegime`). It MUST NOT restate default values locally.
  If the bundle/ledger records telemetry that could influence dispatch (e.g., illumination/QD/OEE/open‑ended proxies), such telemetry SHALL remain report‑only unless explicitly promoted by a `G.4` governing-pattern policy id that is pinned and recorded in the run‑time trace.

* **CC‑G8‑6 (QD/OEE edition discipline).**
  When QD/OEE surfaces are declared, the bundle/ledger MUST pin the relevant editions and policies (`DescriptorMapRef.edition`, `DistanceDefRef.edition`, insertion/emitter policies, and `TransferRulesRef.edition` when applicable).
  The exact `CharacteristicSpaceRef` and separate `characteristicSpaceDescriptionRef: U.EpistemeRef` are **required iff** cell boundaries / de‑dup rules / parity depend on the space definition. Resolve the pair under A.19:5.1.1.1; neither substitutes for `DescriptorMapRef.edition`.

* **CC‑G8‑7 (Evidence for the admitted use).**
  The package SHALL bind the findings it relies on to their sources and covered use, directly or by editioned `AdmissionEvidenceRef`. An external class used by an AcceptanceClause retains its applicable input declaration, subject, scope, scheme edition, assessment basis and comparison rule.
  When a finding, its applicability or a governing rule changes, identify which uses depend on it. Recheck the affected premises for those uses, keeping earlier decisions on their original basis.

* **CC‑G8‑8 (Spaces ≠ Maps).**
  `CharacteristicSpace` and `DescriptorMap` SHALL remain distinct kinds; naming and twin‑register discipline must be respected.

* **CC‑G8‑9 (Notational independence).**
  The bundle, ledger, and any separate admission evidence description SHALL remain notation‑independent (per `E.5.2`); any serialization choice is non‑normative and belongs outside Part‑G core.

* **CC‑G8‑10 (MOO cross‑reference).**
  When a LOG bundle is used to drive or justify a produced selected-set outcome, the record of the producing Work, or the audit artefact, SHOULD cite the controlling mechanism ids (e.g., parity/shipping/refresh artefact ids) and relevant policy pins.

* **CC‑G8‑11 (SoTA‑of‑description trace).**
  If authoring methods (e.g., discovery, clustering, summarisation) materially shaped rule text or the published evidence description, its publisher SHOULD cite their method description refs (edition‑pinned) to support cross‑stance traceability.

