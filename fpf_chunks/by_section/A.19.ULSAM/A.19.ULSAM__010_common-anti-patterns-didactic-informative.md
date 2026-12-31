---
chunk_kind: "child"
pattern_id: "A.19.ULSAM"
pattern_title: "Unified Lawful Scale Aggregation Mechanism"
section_id: "A.19.ULSAM:8"
section_title: "Common anti-patterns (didactic, informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.ULSAM/A.19.ULSAM__010_common-anti-patterns-didactic-informative.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.19.ULSAM — Unified Lawful Scale Aggregation Mechanism"
  - "A.19.ULSAM:8 — Common anti-patterns (didactic, informative)"
line_start: 44550
line_end: 44560
dependencies:
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.19.UINDM"
  - "A.19.ULSAM"
  - "A.19.USCM"
keywords:
  - "CG-Spec.SCP"
  - "CG-Spec.Γ_fold"
  - "MinimalEvidence"
  - "fold_Γ?"
  - "lawful aggregation"
  - "scale-lawful fold"
  - "tri-state guard (pass\\"
  - "ΓFoldRef"
---

### A.19.ULSAM:8 - Common anti-patterns (didactic, informative)

| Anti-pattern | Symptom | Why it fails in FPF | How to avoid |
|---|---|---|---|
| Hidden rollup inside scoring | “Our score already averages everything.” | Violates the “no hidden aggregation” law and hides Γ‑fold identity. | Keep `USCM.Score` scoring-only; use `ULSAM.Fold_Γ` as a stage. |
| Averaging ordinals | Means on ranks/levels | Illegal under CSLC/SCP unless explicitly allowed. | Try changing the numerical spacing while retaining the order (A.18 §4.2). A change of verdict would defeat an order-only justification. Use CPM if comparison suffices. For a required fold, use a declared Γ_fold lawful for the scale. |
| Implementation default Γ‑fold | "If not specified, we use X." | Breaks replayability and violates Γ‑fold admissibility. | Require `GammaFoldSlot` to resolve to `CGSpecSlot.Γ_fold` or pinned override. |
| Coercing unknown to a number | “Missing metric becomes 0.” | Violates tri-state guard discipline; silently changes meaning. | Use `FoldEligibility_Γ` with `{pass`\|`degrade`\|`abstain}` and record the effective evidence policy. |
| Folding after the admitted set or basis changed | Measures with different bearers, membership rules, scales, scopes or windows, comparison bases, or planes are folded “as-is” | The result no longer follows from one declared set and lawful fold; relation labels cannot repair that gap. | Re-establish the admitted set and eligibility. Cite an obtaining relation and supported loss only when the fold or receiving use relies on it. If a required relation is absent or unresolved, keep independently supported folds separate or abstain from the dependent fold. |
| Treating fold_Γ as mandatory | Always folding even when not needed | Unnecessary aggregation can hide distinctions needed by the receiving use. | Keep `fold_Γ?` optional in protocols; retain separate measures when sufficient, and use `CPM` or `SelectorMechanism` for a needed comparison or selection. |

