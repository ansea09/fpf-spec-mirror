---
chunk_kind: "child"
pattern_id: "G.8"
pattern_title: "Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
section_id: "G.8:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/G.8/G.8__001_intro.md"
commit_sha: "67094a75d46fb290a7b23d79f1748c6966346309"
heading_path:
  - "G.8 — Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
  - "G.8:intro — Intro"
line_start: 140436
line_end: 140449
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

## G.8 - Package Method-Family Admissibility Rules and Evidence (SoS-LOG)


> **Status:** Stable

**Use this when** the people or software selecting methods need to cite the same C.23 admission rules for a G.5 registry entry that already identifies the methods belonging to the family. State what work the rules cover, which rule editions apply, which G.4 conditions they test and what evidence they require. Cite any findings you have already used. You can publish the bundle before anyone has applied the rule. When the selector does apply it, record the outcome and the evidence used in the ledger.

**Boundary.** Use C.23 to define the rule itself. An ordinary G.5 selection can use the established registry rows directly. Create a G.8 bundle when the selector needs this package of rules and evidence.




**Policy references.** The kit may cite the IDs of policies such as `Φ/Ψ/Φ_plane`, `FailureBehaviorPolicyId`, illumination promotion and E/E‑LOG. Cite the policies by ID only; their definitions stay with their governing sources. Under `F.8:8.1`, each must resolve, and a newly minted ID needs a resolvable `PolicySpecRef` and `MintDecisionRef`. G.8 MUST NOT silently mint policy IDs.

