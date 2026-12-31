---
chunk_kind: "child"
pattern_id: "C.16.P"
pattern_title: "Restore Precision to Characteristic and Scale Wording"
section_id: "C.16.P:11"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.16.P/C.16.P__012_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.16.P — Restore Precision to Characteristic and Scale Wording"
  - "C.16.P:11 — Common Anti-Patterns and How to Avoid Them"
line_start: 67677
line_end: 67686
dependencies:
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.ECS"
  - "A.6.P"
  - "C.16"
  - "C.16.Q"
  - "C.25"
  - "C.29"
  - "E.10"
  - "E.10.ARCH"
  - "E.21"
  - "F.18"
keywords:
---

### C.16.P:11 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Symptom | Repair |
| --- | --- | --- |
| Metric-as-evidence | A metric is used to assert evidence, proof, gate passage or decision authority without the conditions that establish that relation. | Recover characteristic and scale construction, then apply `A.10` or the pattern governing the evidence, gate or decision claim, if that claim is being made. |
| Score-as-gate | A score is treated as gate passage, readiness, release, or decision. | Apply the rule to the score on its stated scale and comparison basis. Check which conditions this settles and whether a further decision is required (§7, C.16 §11). |
| Axis-as-ontology | Axis or dimension is treated as if it already named a characteristic or factor. | Trace what varies along the axis and what the author uses that difference to distinguish or predict (§5). Recover the `Characteristic`, coordinate, latent factor, mathematical representation, structural aspect or ordinary meaning that supports that use. |
| Strong-without-scale | Strong or weak asserts a degree of a characteristic without its scale or comparison reference or comparator set. | Recover the Characteristic and Scale. For a relative claim, establish what it is compared with and on what terms. If the degree lacks support, state the narrower result the evidence warrants. |
| Indicator-as-indicated-characteristic | Indicator wording hides the indicated characteristic or proxy relation. | Name the indicated characteristic or claim, direct relation, and proxy-distortion risk when a proxy is used; return `missing-governor` only when no governing rule can state or test that claim. Keep missing facts and failed positive tests distinct under `A.6.RCD:0.1`. |

