---
chunk_kind: "child"
pattern_id: "G.7"
pattern_title: "Cross‑Tradition Bridge Calibration Kit (BridgeMatrix → BridgeCards + BCT/Sentinels)"
section_id: "G.7:5"
section_title: "Archetypal Grounding (System / Episteme)"
source_path: "FPF-Spec.md"
output_path: "by_section/G.7/G.7__006_archetypal-grounding-system-episteme.md"
commit_sha: "67094a75d46fb290a7b23d79f1748c6966346309"
heading_path:
  - "G.7 — Cross‑Tradition Bridge Calibration Kit (BridgeMatrix → BridgeCards + BCT/Sentinels)"
  - "G.7:5 — Archetypal Grounding (System / Episteme)"
line_start: 140353
line_end: 140362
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

### G.7:5 - Archetypal Grounding (System / Episteme)

**System case:** *Cross-standard comparison of safety claims about one physical system.*
A team must compare a safety assurance claim across two regulatory Traditions (e.g., a “functional safety case” tradition and an “ML system testing” tradition) for the *same physical system scope*. Where “hazard”, “evidence carrier” or “pass criterion” has distinct source-local meanings, the team establishes the corresponding F.9 relations and uses G.7 to calibrate them. It records losses and any plane relation used in the comparison, then watches the affected uses so a protocol-edition change reopens their dependent claims under G.11.

Consider two local test rules for the same station and time window. Rule A asks whether pump P17 ran. Rule B requires P17 to run and the station to deliver the stipulated outlet flow. For the pump question, the reviewer can use a supported pass under B as evidence that A's condition held because B requires that very pump to run in that window. A pass under A leaves the station flow open. If a later B edition permits the standby pump to supply the flow while P17 is idle, its pass no longer settles the P17 question. Whether the receiving authority accepts this evidence remains governed by its own rule.

**Episteme case:** *Benchmark protocol pluralism.*
An archive researcher wants to compare transcription results from two evaluation Traditions. Both score each complete line as correct or incorrect and test the same 50 printed lines. The second protocol also tests 50 handwritten lines and reports only its combined total of 90 correct lines. Can the researcher use 90% as the result **on the printed lines**? The second result is consistent with 50 printed lines and 40 handwritten lines correct, or with 40 printed lines and all 50 handwritten lines correct. The printed-line score therefore lies between 80% and 100%. That settles an 80% acceptance threshold. To rank the protocols, first compare that range with the first protocol's printed-line score under a common scoring rule. If the range leaves the ranking open, the second protocol's printed-line count would resolve it. For the mixed collection its published score is 90%. G.7 records the scope of each supported correspondence, the distinctions lost and the protocol editions used. Cite the BridgeCard for each F.9 relation. If a scoring rule changes, G.11 reopens its dependent uses.

