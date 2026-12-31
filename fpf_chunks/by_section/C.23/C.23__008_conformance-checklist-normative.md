---
chunk_kind: "child"
pattern_id: "C.23"
pattern_title: "Use Evidence to Admit a Method Family for a Task (Method‑SoS‑LOG)"
section_id: "C.23:7"
section_title: "Conformance Checklist (normative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.23/C.23__008_conformance-checklist-normative.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.23 — Use Evidence to Admit a Method Family for a Task (Method‑SoS‑LOG)"
  - "C.23:7 — Conformance Checklist (normative)"
line_start: 73326
line_end: 73345
dependencies:
  - "A.10"
  - "B.3"
  - "C.18"
  - "C.19"
  - "C.22"
  - "E.10"
  - "E.18"
  - "G.11"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.8"
  - "G.9"
keywords:
  - "MethodFamily"
  - "abstain"
  - "admission rules"
  - "admit"
  - "degrade"
  - "evidence"
  - "selector"
---

### C.23:7 - Conformance Checklist (normative)

| ID           | Requirement                                                                                                                                                                                | Purpose                                       |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------- |
| **CC-C23.1** | Each established or reused finding on which a decision relies SHALL identify its claim, family and registry edition, evidence profile, scope, qualification window, intended use, A.10 sources and applicable freshness conditions. These can be cited directly or through an editioned `AdmissionEvidenceRef`. An early stop SHALL report missing or unevaluated grounds under §4.2.1. Cite a relation and loss note only when the admission claim relies on it. | Makes the actual grounds of the decision auditable. |
| **CC-C23.2** | Each `AdmissibilityLedger` row MUST identify the exact MethodFamilyId and registry edition, S2, rule edition, intended use, claim scope, qualification window, decisive branch, and decision result. It MUST retain the consulted policy editions, established or applicable reused Eligibility, CG-Spec, evidence-profile and Acceptance results, and Γ-fold contributors where used; required missing bases and unperformed judgements are reported under §4.2.1. The A.10 source basis and any G.6 path ids follow R5; relation and loss-policy ids appear only when relied on. | Keeps the premises of each actual branch reconstructable, including early refusal. |
| **CC‑C23.3** | The rule's **Degrade(mode)** values **SHALL** form a closed UTS-registered enumeration with twin labels. | Preserves branch meanings across consumers. |
| **CC‑C23.4** | **Unknowns** in live S2 fields **SHALL** map to `Degrade(mode)` (including `sandbox`) or `Abstain` with explicit **branch‑ids**; no `unknown→0/false` coercions.                                                          | Tri‑state discipline.                          |
| **CC-C23.5** | If a branch relies on an F.9 Bridge, kind relation, or plane relation, it MUST cite that exact obtaining relation, direction, what meaning is preserved and what is lost, receiving use, and applicable loss policy; loss assessment and any assurance penalty follow R4. A changed family, evidence profile, claim scope, qualification window, or use is not by itself a crossing. | Keeps relation, loss, assurance and admission claims separate. |
| **CC‑C23.6** | Admission thresholds **SHALL** be defined in **AcceptanceClauses** (G.4). | Keeps an observation or classification separate from the policy that uses it. |
| **CC‑C23.7** | A comparison **SHALL** use the comparison rule applicable to its evidence or external classification. Different evidence findings can be jointly relevant without a common order. | Preserves admissible comparisons. |
| **CC‑C23.8** | Publish to **UTS** with twin labels. Run **GateCrossing visibility checks** only for a cited crossing of a selected **E.18** transformation-flow structure. Require **CrossingBundle** attestation only when the named receiving use needs it; apply **E.18/F.9/F.17/E.17** under their respective current uses. Apply **LanePurity** and **Lexical SD** (**E.10**); use GateChecks/GateProfile (**A.21**) only when a named gate decision is current. | Publication & crossing visibility. |
| **CC‑C23.9** | Any classification consumed by a rule **SHALL** retain its value meanings, applicable scale and defining edition. | Permits valid reuse of a source-local class. |
| **CC‑C23.10** | **RSCR tests** cover negative/refusal paths (illegal CHR ops; CG‑Spec gate fail; Bridge missing when relied on; **Φ table/policy‑id missing** when that penalty policy is used; **Lexical SD violations (E.10)**); ensure **branch coverage** (Admit/Degrade/Abstain, unknown) and resolve the overlaps the task permits. | |
| **CC‑C23.11** | For an active QD use, **R0.QD MUST** pass: lawful **CharacteristicSpaceRef** (coordinates typed, dimension sufficient for the declared descriptor and comparison rules, planes declared where interpretation or the receiving contract requires them), **ArchiveConfig** (topology, resolution, K, `InsertionPolicyRef`, editioned `DistanceDef`) and **EmitterPolicyRef**. Evidence retention or set-valued selection alone does not activate this gate. | QD requirements apply to the actual QD use. |
| **CC‑C23.12** | **DominanceRegime** **SHALL** default to `ParetoOnly`; switching to `ParetoPlusIllumination` **MUST** be authorised by **CAL** and cited by id in SCR.                                    | Prevents implicit scalarisation.              |
| **CC‑C23.13** | Resolve `PortfolioMode` through G.5 `CC-G5.23`. An archive remains a source; G.5 outcomes follow G.5:4.4b–4.4e after the applicable admission result. When illumination telemetry is used, it remains report-only unless CAL authorises its dominance contribution. | Separates retention, QD construction and selector outcome. |
| **CC‑C23.14** | If `GeneratorIntent` is present, **R7 MUST** verify **EnvironmentValidityRegion** and **TransferRulesRef**. G.5 declares its outcome over **{environment, method}** pairs under G.5:4.4b–4.4e; coverage and regret remain report-only unless their governing policy promotes them under R6. | OEE legality and telemetry. |
| **CC‑C23.15** | For the active QD or generator branch, illumination increases or search-archive changes retain the current definitions, actual edition increments and applicable policy ids under R8. Ordinary evidence retention does not activate QD telemetry fields. | Reproducibility and refresh of the actual use. |

