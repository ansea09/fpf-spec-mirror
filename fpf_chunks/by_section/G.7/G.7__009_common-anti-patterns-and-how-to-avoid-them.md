---
chunk_kind: "child"
pattern_id: "G.7"
pattern_title: "Cross‑Tradition Bridge Calibration Kit (BridgeMatrix → BridgeCards + BCT/Sentinels)"
section_id: "G.7:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/G.7/G.7__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "G.7 — Cross‑Tradition Bridge Calibration Kit (BridgeMatrix → BridgeCards + BCT/Sentinels)"
  - "G.7:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 159039
line_end: 159053
dependencies:
  - "A.21"
  - "B.3"
  - "C.18"
  - "C.19"
  - "C.21"
  - "C.23"
  - "C.3.3"
  - "E.10"
  - "E.18"
  - "F.17"
  - "F.3"
  - "F.7"
  - "F.9"
  - "G.10"
  - "G.11"
  - "G.12"
  - "G.2"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.9"
  - "G.Core"
keywords:
  - "BridgeCalibrationTable (BCT)"
  - "BridgeCard"
  - "BridgeSentinel"
  - "Congruence Level (CL/CL^k/CL^plane)"
  - "GateCrossing"
  - "PathSliceId"
  - "RSCRTriggerKindId"
  - "ReferencePlane"
  - "RegressionSet"
  - "SentinelSet"
  - "UTS"
  - "bridge calibration"
  - "loss notes"
  - "waivers"
  - "Φ(CL)/Ψ(CL^k)/Φ_plane policy pins"
---

### G.7:8 - Common Anti-Patterns and How to Avoid Them

* **Bridge‑by‑prose (“they have the same sense”).**
  **Repair.** Establish the exact sense relation and its endpoints, then cite its calibration basis and row scope. Publish BridgeCards and UTS rows under their applicable kit and naming rules.
* **Scope or sense relation used as a kind bridge.**
  **Repair.** State the channel in `RowScopeId` and use its direct governor. A C.3.3 correspondence needs its ordered kind endpoints. Check receiving admissibility and classification when applying it to classify a candidate. Cite CL^k and any loss policy only when that calibration or reliance account uses them.
* **Plane blindness (“concept = world”).**
  **Repair.** For a claim about a system made from its description, show how the description was checked against that system. For any move between planes identify the actual relation, rule and evidence. Record any policy pins the use needs. Keep plane effects separate from CL and CL^k.
* **CL smoothing / averaging.**
  **Repair.** Take a minimum only for a nonempty set with a common scale and calibration question when the report needs the weakest level. Retain the counterexamples and losses, and keep the receiving decision separate.
* **Pack‑wide refresh on a local bridge edit.**
  **Repair.** Register sentinels for the watched path or pattern scopes and emit typed RSCR triggers with the changed basis and affected-use scope. G.11 follows the actual dependencies.
* **QD metric drift by unpinned artefacts.**
  **Repair.** Enable `G.7:Ext.QDParityPins` only when needed and require edition/policy pins when enabled.

