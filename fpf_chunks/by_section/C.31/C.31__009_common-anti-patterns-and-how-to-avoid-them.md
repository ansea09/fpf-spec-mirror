---
chunk_kind: "child"
pattern_id: "C.31"
pattern_title: "Modularity and Reusable Structure Characteristics"
section_id: "C.31:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.31/C.31__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.31 — Modularity and Reusable Structure Characteristics"
  - "C.31:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 86617
line_end: 86627
dependencies:
  - "A.10"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.31"
  - "C.31.ASAP"
  - "C.31.IA"
  - "C.31.RSA"
  - "C.32"
  - "C.32.P2S"
  - "G.5"
keywords:
  - "ModularityVectorLite"
  - "bespoke residue"
  - "cohesion"
  - "coupling"
  - "evidence reuse"
  - "interface variation"
  - "modularity characteristics"
  - "reusable-structure characteristics"
  - "substitutability"
---

### C.31:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Symptom | Repair |
| --- | --- | --- |
| `ScalarModularityScore` | A single score claims architecture quality. | Recover the properties that could change the answer (§§4.1–4.1a). State them directly or use `ModularityVectorLite`. To rely on the score itself, justify it under its subject pattern. Without that basis, report only who gave which score. |
| `UntypedMeasureList` | A table of heads appears without characteristic, scale, declared measurement basis, or repair action. | Classify heads and create C.16-compatible cards only where the recovered claim needs them. |
| `MeasurementBeforeRepair` | The practitioner is asked for full measurement before one useful move exists. | Follow a required change or use to the step that could fail or impose extra work. What must be available or changed elsewhere for that step to succeed? Compare changing that dependency with leaving it in place (§§4.1, 4.5). Measure the relevant properties when the task requires it. |
| `OpenInterfaceEqualsModular` | Interface publication is treated as modularity. | For substitution, check whether the replacement can do the required work over the conditions of use, including the changeover (§4.1.1). To assess openness, establish who can obtain and implement the specification (§4.5). Use A.6.M for a disputed interface relation. |
| `ComplexityAsOneCharacteristic` | Algorithmic cost, graph-connectivity cost, policy and approval cost, evidence-maintenance cost, and cognitive cost are averaged. | Keep residual heads claim-scoped and apply lens or measurement patterns when those uses are being made. |
| `ProxyBecomesValue` | A report-only proxy becomes a beyond-local-repair claim. | Try improving the reported value while leaving the work unchanged (§4.7). Check for that divergence against evidence the indicator could miss. Keep the bounded report and justify any stronger claim under its own rule. |

