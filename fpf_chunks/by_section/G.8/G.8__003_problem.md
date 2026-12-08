---
chunk_kind: "child"
pattern_id: "G.8"
pattern_title: "Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
section_id: "G.8:2"
section_title: "Problem"
source_path: "FPF-Spec.md"
output_path: "by_section/G.8/G.8__003_problem.md"
commit_sha: "4d41bbdc142b072a3c0d57bd3ada09f3f6e63333"
heading_path:
  - "G.8 — Package Method-Family Admissibility Rules and Evidence (SoS-LOG)"
  - "G.8:2 — Problem"
line_start: 140499
line_end: 140506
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

### G.8:2 - Problem

1. **Selector needs a stable input artefact.** General readiness labels and scattered SoS‑LOG excerpts leave `G.5` to reconstruct the rules or guess their defaults.
2. **Thresholds leak into LOG.** Numeric gates embedded in rule text or evidence descriptions blur the boundary between LOG decisions (`C.23`) and Acceptance thresholds (`G.4`).
3. **Auditability is brittle.** Decisions (`pass/degrade/abstain`) lack stable, citable links to evidence paths (`G.6`) and crossing pins (Bridge/CL/Φ policy ids as required for the stated use), so later re‑checks and RSCR become ad‑hoc.
4. **Telemetry contaminates decision semantics.** Undeclared use of QD/OEE/illumination signals in dominance, or a changed definition edition, can alter outcomes without making the new basis visible.
5. **Refresh is under‑specified.** Bundle evolution (rules, evidence, pins, policies, editions) must be RSCR‑addressable via typed trigger kinds, not by free‑text “reasons”.

