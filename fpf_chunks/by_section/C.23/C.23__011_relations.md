---
chunk_kind: "child"
pattern_id: "C.23"
pattern_title: "Use Evidence to Admit a Method Family for a Task (Method‑SoS‑LOG)"
section_id: "C.23:10"
section_title: "Relations"
source_path: "FPF-Spec.md"
output_path: "by_section/C.23/C.23__011_relations.md"
commit_sha: "0ddb71c2e35f03633dfeccb6be32635bbc7c81ad"
heading_path:
  - "C.23 — Use Evidence to Admit a Method Family for a Task (Method‑SoS‑LOG)"
  - "C.23:10 — Relations"
line_start: 67893
line_end: 67902
dependencies:
  - "A.10"
  - "B.3"
  - "C.18"
  - "C.19"
  - "C.22"
  - "E.10"
  - "E.18"
  - "G.11"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.8"
  - "G.9"
keywords:
  - "MethodFamily"
  - "abstain"
  - "admission rules"
  - "admit"
  - "degrade"
  - "evidence"
  - "selector"
---

### C.23:10 - Relations

**Builds on:** **G.5** (selector consumes these rules), **G.4** (Acceptance & EvidenceProfiles), **C.22** (S2 typing), **C.18 NQD‑CAL**, **C.19 E/E‑LOG**, **B.3** (named assurance claims and declared aggregation, including WLNK only when applicable), **A.10** (evidence basis) and **E.10** (naming). **G.6** supplies EvidenceGraph paths when used; **E.18** applies when a selected structural crossing is current.

**Publishes to:** **UTS** (rule ids and any separately published admission evidence), **SCR/RSCR** (branch coverage; parity hooks).

**Constrains:** **G.8** (package the rules and evidence used), **G.9** (justify the chosen baselines), **G.11** (refresh affected claims when their sources or applicability change), **G.5** (Open‑Ended Family mode for GeneratorFamily).

**Outcome.** For a registered method family and a particular task, the selector can report which use it admits, restricts or declines and why. The SoS-LOG branch uses the applicable CG-Spec conditions, CHR guards and CAL acceptance clauses. Its record identifies the evidence and any restriction, including a permitted `Degrade` mode.

