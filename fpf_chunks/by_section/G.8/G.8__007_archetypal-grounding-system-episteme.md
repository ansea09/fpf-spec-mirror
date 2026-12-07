---
chunk_kind: "child"
pattern_id: "G.8"
pattern_title: "Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
section_id: "G.8:6"
section_title: "Archetypal Grounding (System / Episteme)"
source_path: "FPF-Spec.md"
output_path: "by_section/G.8/G.8__007_archetypal-grounding-system-episteme.md"
commit_sha: "67094a75d46fb290a7b23d79f1748c6966346309"
heading_path:
  - "G.8 — Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
  - "G.8:6 — Archetypal Grounding (System / Episteme)"
line_start: 140817
line_end: 140835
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

### G.8:6 - Archetypal Grounding (System / Episteme)

**Show‑A — Tri‑state admissibility with set‑valued selection (multi‑criteria).**
Suppose two admitted policy families pass the required safety test on the same workload. One misses four designated cases and runs in ten minutes; the other misses six and runs in five. If both missed cases and running time are to be minimized, neither dominates the other. A receiving team that needs one family must add its actual decision criterion. A CG‑Frame carries multiple offline/robust decision families (for example, conservative offline RL and transformer-based policy models). The bundle cites `SoSLogRuleId[]` (SoS‑LOG semantics in `C.23`) and cites `AcceptanceClauseId[]` for any floors (governed by `G.4`). The run‑time `AdmissibilityLedger` cites `PathSliceId` (when available) for each `pass/degrade/abstain`. `G.5` uses the ledger to return a **selected set** under the declared partial order. A scalar winner would discard alternatives that order leaves unresolved.

**Show-B — QD archive dispatch with edition-pinned descriptors.**
A workshop is selecting among generators of handle designs. Its policy admits a run if it produced a handle within the dimensional tolerance and the measured load limit specified for this job. The archive for run A fills more shape cells than B's archive. Load tests and dimensional records identify a handle in B that meets both requirements. The workshop can admit B now. A's coverage tells the designer where to look for other shapes. To admit A under the same policy, a measurement record for one handle meeting both requirements is enough.

A method family uses a QD archive, for example one driven by CMA-ES or a differentiable QD method. The bundle pins `DescriptorMapRef.edition` and `DistanceDefRef.edition`, plus insertion/emitter policies. Illumination metrics are logged as telemetry; any promotion into dominance is only via explicit CAL policy pins (recorded in the admissibility trace).

**Show-C — Open-ended environment–method co-evolution.**
A puzzle generator has supplied two evaluation mazes. Assume the fixed solver has been tested successfully on the doorless one; the new maze adds a locked door and has not been tested. For a demonstration on the tested layout, use the successful run if the demonstration rule permits it. For an order that specifies the locked-door layout, report the result for that layout as unevaluated. Offer the doorless demonstration if the narrower use is available under the order.

A generator family operates in an open-ended setting (e.g., POET-style or PAIRED-style regimes). The bundle carries `TransferRulesRef.edition` and validity-region pins. If transfer validity is unknown, a declared narrower-use branch may return `degrade` after C.23’s prerequisites pass; without that permitted branch, the result is `abstain`.

If the evidence profile is missing at R0, report that missing prerequisite. Record the later Acceptance judgement as not reached; assigning it `false` would invent a result. Retain any previously established finding that is applicable and was actually reused. Coverage/regret telemetry remains report-only unless its governing policy promotes it into dominance.

Suppose the rule for using a tune-up method at press P4 requires a profile of trials on that press. The run can use Tuesday's signed trial sheet as the required profile if it identifies P4, the settings tested, the measured results and the applicable tolerance limits. If the sheet is missing, an admissible trial log with the same required grounds can still supply the profile. Acceptance remains unassessed at R0 when no admissible profile is available. If those prerequisites were met and the trials show an out-of-tolerance result at the proposed setting, the declared test can return a failure for that use. A supported setting within a narrower range is available for selection only if the rule provides that branch and its own conditions hold.

