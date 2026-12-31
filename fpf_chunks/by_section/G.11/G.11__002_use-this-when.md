---
chunk_kind: "child"
pattern_id: "G.11"
pattern_title: "Decide Whether and How to Refresh SoTA Packs and Related Results (Telemetry and Decay)"
section_id: "G.11:0"
section_title: "Use this when"
source_path: "FPF-Spec.md"
output_path: "by_section/G.11/G.11__002_use-this-when.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "G.11 — Decide Whether and How to Refresh SoTA Packs and Related Results (Telemetry and Decay)"
  - "G.11:0 — Use this when"
line_start: 160625
line_end: 160654
dependencies:
  - "A.10.1"
  - "A.6.RCD"
  - "B.3.4"
  - "C.11.DUA"
  - "C.18"
  - "C.19"
  - "C.23"
  - "C.28"
  - "C.32.P2S"
  - "E.18"
  - "F.15"
  - "G.10"
  - "G.12"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.8"
  - "G.9"
  - "G.Core"
  - "G.Core.TriggerAliasMap.G11"
keywords:
  - "Bridge Sentinels"
  - "PathSlice"
  - "RSCR"
  - "deprecation"
  - "edition-aware"
  - "epistemic debt"
  - "re-shipping"
  - "refresh"
  - "telemetry"
  - "use-qualified currentness"
---

### G.11:0 - Use this when

Use this pattern when a changed premise or condition may alter whether a shipped pack or related result supports its receiving use. To check what earlier evidence still supports, start with [B.3.4 §4.1](https://fpf.tools/B.3.4:4.1), even if no update is planned. For the dates that matter and how long the support holds, see [B.3.4 §4.2](https://fpf.tools/B.3.4:4.2). The change can concern evidence, source currentness, telemetry, an edition or policy, bridge calibration, a relied-on base relation definition, the named substrate edition or derivation applicability. The affected result can be an evidence set, dashboard, selected set, archive, front, Q-front, term bridge, descriptor set, parity result or use of an `A.6.RCD` definition.

#### G.11:0.1 - What goes wrong if missed

A team may repeat unrelated work, keep using an unsupported result or report a change without correcting the affected use. Trace which conclusions relied on the changed premise. Check what the team can still use and what review, if any, remains due.

#### G.11:0.2 - What this buys

The practitioner first decides what the available support permits for the receiving use. A shared premise can reopen several dependent results while leaving independent results usable. When upkeep is justified, the refresh plan names that scope, its source and policy basis, and the selected actions. The resulting report records the work performed.

When a source or a condition of reliance changes and you need to find or revalidate its uses, start with `A.10.1` for the bounded search frame, discovery coverage and gaps, exact-use test, the extent of the claims or actions that may need revision, application of the direct subject guidance, and the independently obtained subject result.

Use `B.3.4` to check what earlier evidence still supports. Use `G.11` to decide what needs refreshing and to plan and report that work. A separately established currentness result or subject result can inform that plan.

#### G.11:0.3 - First output

Start with what the recipient wants to rely on now. Trace the grounds for that reliance back to the work, rules or sources that supplied them. If you know only what changed, start there and look for affected uses (§4.3.2). Compare the conditions there with the conditions of the intended use (B.3.4 §4.1). Identify the object whose currentness matters. For example, a change to a benchmark can affect a comparison while leaving a source pack intact. The object may be a source pack, evaluator, benchmark, harness or workflow edition, pattern seed, PFAD/PFR dependency, selected set, archive, front or publication carrier. When a loop, harness, workflow store or DPF seed uses a structured line, it can state currentness, source decay, edition change, telemetry and scoped refresh refs. The subject pattern determines whether the artifact improved.

Check whether the available evidence supports the claim for its intended use. If it does, retain the result. Check separately whether the terms call for another review or a new run. If nothing else is due, reuse by itself calls for no new currentness line, WorkPlan, waiver or certificate explaining why work was skipped.

When a later recipient needs a changed limit or retained reason, keep the minimum useful content with the existing result or publication; a `RefreshCurrentnessLine@Context` can express it when a structured line is useful. Produce a `RefreshPlan@Context` only for selected planned refresh.

For an underlying claim about a selected set, archive, culture, bridge, evidence, dashboard or shipping, obtain that subject pattern's result; currentness does not establish its adequacy.

When a currentness record is needed, include the applicable framework edition pins, source packs, publication-carrier currentness, deprecation, supersession and source-decay conditions.

For a framework currentness record, cite the applicable sources, including `E.4` for the affected framework, `E.4.PFR` for a framework relation, `E.4.PFAD` for the framework architecture decision, the exact source contribution and bounded use, including the `G.2` pack when that route was used, and `E.11` for discovery. For publication, cite `E.17` for a source-backed face and return to source and `E.24.PUB` for the occurrence, form, carrier, audience, bounded use, and availability.

