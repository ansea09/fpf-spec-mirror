---
chunk_kind: "child"
pattern_id: "C.30.ILC"
pattern_title: "Cross-Scope Architecture Residual Triage"
section_id: "C.30.ILC:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.ILC/C.30.ILC__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.30.ILC — Cross-Scope Architecture Residual Triage"
  - "C.30.ILC:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 85664
line_end: 85679
dependencies:
  - "A.10"
  - "A.22"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.MLAO"
  - "C.32.PAD"
  - "D.3"
  - "D.4"
  - "G.5"
  - "G.6"
keywords:
  - "conflict across holon scales"
  - "cross-scope residual"
  - "declared scope"
  - "first architecture move"
  - "frustration"
  - "interlevel conflict"
  - "local repair"
  - "residual-bearing locus"
  - "structure kind"
---

### C.30.ILC:8 - Common Anti-Patterns and How to Avoid Them

Work back from the results of each affected use. Look for a dependency they share (§4). Test whether the arrangement still permits the results together. If it does, say how. If it does not, identify what prevents every available local remedy. If all you know is that one attempt failed, keep the other possibilities open.

| Anti-pattern | Symptom | Repair |
|---|---|---|
| Generic complexity bucket | Everything becomes `complexity` or `interlevel conflict`. | Name declared composition scales or declared scopes, structure carrying the affected parts or scopes, residual, and first architecture move. |
| Assuming that two structures occupy different scales | Two structures are in tension, but the relevant declared composition scales or scopes and their relation are unrecovered. | Use `C.30`, `C.30.ASV`, `D.3`, `D.4`, `C.28`, evidence, assurance, or decision patterns as applicable; use C.30.ILC only when the conflict is across declared composition scales or scopes. |
| Frustration-as-ontology | `Frustration` is treated as a new FPF kind, psychological state, physics kind, biology kind, assurance score, or proof. | Keep frustration as an entry label; recover `FrustrationResidual`, conflict carriers, residual-bearing locus, and subject patterns for `C.29`, evidence, assurance, causal, mediation, or synthesis claims when those claim kinds are being made. |
| Optimization-as-global-proof | A local optimization claim is treated as proof that the whole architecture optimizes one global objective. | Test the claim for the whole (§6, Global-optimizer bias). Retain the relevant level or scale mapping and apply the mathematical, comparison and selection rules in §4 where needed. |
| Measurement-first conflict | An unspecified measurement is treated as the architectural conflict. | Recover the measured characteristic, bearer and comparison under `C.16` or its domain rule, then establish which declared scopes and relations make any observed loss architectural. Useful measurements need not wait for completed ILC triage. |
| Risk color as cross-scope decision | A red, yellow, or green risk cell, risk matrix, or maturity score decides the cross-scope architecture move or resource-allocation priority. | Recover the affected scopes, structure, residual and the loss or threat and measurement basis used. Establish an allocation or gate conclusion under its own applicable rule. A color alone supplies neither that rule nor its supporting facts. |
| Mediation-only conflict | A structural residual is treated as ethical mediation with no architecture move. | Use `D.3` only when an ethical conflict needs a description and `D.4` only when that description is being mediated or used in a decision. |
| Hidden candidate generation | The residual immediately spawns many designs. | State the first admissible move; apply `C.32.MLAO` and `C.32` only when residual-reducing candidate work is being claimed, and apply `G.5` only when selected-set result declaration is current. |
| Scope word without recoverable scope | The text relies on `level`, `layer`, `scale`, or `scope` without making its meaning recoverable. | Name the part and whole, scope or mapping in ordinary wording or the record. Keep an already clear local term; word shape alone establishes no scope relation. |

