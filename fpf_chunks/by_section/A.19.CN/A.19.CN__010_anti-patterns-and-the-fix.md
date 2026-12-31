---
chunk_kind: "child"
pattern_id: "A.19.CN"
pattern_title: "CN-frame: Specify and Maintain Comparability and Normalization"
section_id: "A.19.CN:9"
section_title: "Anti‑patterns (and the fix)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.CN/A.19.CN__010_anti-patterns-and-the-fix.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.19.CN — CN-frame: Specify and Maintain Comparability and Normalization"
  - "A.19.CN:9 — Anti‑patterns (and the fix)"
line_start: 42644
line_end: 42654
dependencies:
  - "A.10"
  - "A.19"
  - "A.6.1"
  - "C.16"
  - "F.9"
  - "G.0"
keywords:
  - "CN-Spec"
  - "CN-frame"
  - "RSG admission hooks"
  - "SCR/RSCR harness"
  - "WLNK discipline"
  - "chart"
  - "comparability modes"
  - "conformance checklist"
  - "indicator policy refs"
  - "loss evidence"
  - "maintained editions"
  - "normalization refs"
  - "optional CL"
  - "semantic relations"
  - "separate use claims"
  - "Γ-fold governance"
---

### A.19.CN:9 - Anti‑patterns (and the fix)

| Anti‑pattern            | Symptom                                   | Why it hurts                 | Fix (CN‑Spec slot)                           |
| ----------------------- | ----------------------------------------- | ---------------------------- | --------------------------------------- |
| **Chartless number**    | “Latency = 120”                           | No unit/vantage → untestable | Recover the subject and the procedure or assessment rule that produced the value (§4.1). For latency, trace the events timed, clock, unit and, for a percentile, the requests and calculation (§8.2). Fill `cs_basis` and `chart` from that evidence or leave the comparison open.                          |
| **Normalization smuggling**     | Quiet “per‑unit” normalisation mid‑stream | An apparent trend can reflect a change of basis | Identify the normalization (`NormalizationMethodId` / `NormalizationMethodInstanceId`) and what it preserves (A.19.UNM). Check whether the earlier readings still establish the trend (§4.1).        |
| **Bridge-by-name** | Reusing equal labels under different schemes | False comparability | Test the needed F.9 predicate; cite a Bridge only when it obtains, then ground the separate receiving-use claim and reliance. An unsupported required correspondence blocks that use. |
| **Free-hand averaging** | An arithmetic mean is used without a model for the intended risk result | The number can answer the wrong question | Use A.9 to select a justified law, bound or separate-input result; declare a `Γ_fold` only for the selected fold |
| **CN‑frame sprawl** | Overlapping definitions obscure which comparison basis to use | Avoidable reconstruction and maintenance | Reuse a sufficient basis and retain differences that change the use. A registry supports maintained editions; use E.9 when a consequential decision needs a DRR. |
| **Self-certification hidden by assignments** | A holder authors the basis and later certifies it under a new role | A required independent check still examines that holder's own basis | Apply §4.2 to participation in the edition; separate authority and examination, and keep uncertified use explicit when certification is not required |

