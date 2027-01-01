---
chunk_kind: "child"
pattern_id: "E.16"
pattern_title: "RoC‑Autonomy Budget & Enforcement"
section_id: "E.16:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/E.16/E.16__001_intro.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.16 — RoC‑Autonomy Budget & Enforcement"
  - "E.16:intro — Intro"
line_start: 133365
line_end: 133375
dependencies:
  - "A.10"
  - "A.13"
  - "A.15"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.2"
  - "A.2.1"
  - "A.2.5"
  - "A.2.7"
  - "A.21"
  - "B.3"
  - "C.16"
  - "C.24"
  - "E.10"
  - "E.18"
  - "E.8"
  - "F.15"
  - "F.17"
  - "F.4"
  - "F.6"
  - "F.8"
  - "G.10"
  - "G.4"
  - "G.5"
  - "G.8"
  - "G.9"
keywords:
  - "autonomy budget"
  - "autonomy ledger"
  - "guarded enactment"
  - "override speech act"
  - "scout/probe/commit checkpoint"
---

## E.16 - RoC‑Autonomy Budget & Enforcement

> **Status:** Stable

**Use this when.** A claim about a local system-role kind, Method or Service gives a System discretion to decide or act within a delegated remit. For a proposed remit, determine which kind of System may receive it, which choices it covers, its limits and who can independently override it. Publish the claim and its limits in an `AutonomyBudgetDecl` as prospective, action-bound or enactment-bound. To answer what an existing declaration allows, use its applicable edition. For permission to perform a particular action, identify the actual holders and test their assignments and authority under that declaration. The rules below govern permission, override, actual Work accounting and publication.

A tool can propose a time while a person or a separate authorized scheduling service decides whether to allocate it. In a design, allocate the budget to the kind of holder entrusted with the choice. In an application, establish which System holds that discretion. Preserve personal confirmation at every point where the governing terms require it.

**Builds on:** A.2 / A.2.1 / A.2.5 / A.2.7 / A.15 / A.21; B.3; C.16; E.8; E.10; E.18; F.4; F.6; F.8; F.15; F.17.
**Coordinates with:** A.13 (Agential Role, §4.3 for the agency profile) and A.17/A.18/A.19/C.16/A.10 for current agency characterization, measurement, and evidence. Use C.24 for call planning. For method authoring, selection and publication see G.4, G.5, G.8, G.9 and G.10.

