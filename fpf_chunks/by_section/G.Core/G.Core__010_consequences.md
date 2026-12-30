---
chunk_kind: "child"
pattern_id: "G.Core"
pattern_title: "Discipline SoTA Kit Invariants, Defaults and Refresh Triggers (Part G)"
section_id: "G.Core:9"
section_title: "Consequences"
source_path: "FPF-Spec.md"
output_path: "by_section/G.Core/G.Core__010_consequences.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "G.Core — Discipline SoTA Kit Invariants, Defaults and Refresh Triggers (Part G)"
  - "G.Core:9 — Consequences"
line_start: 154685
line_end: 154692
dependencies:
  - "A.15.3"
  - "A.19"
  - "A.19.CHR"
  - "A.6.7"
  - "E.10"
  - "E.19"
  - "E.8"
  - "G.0"
  - "G.13"
  - "G.Core"
keywords:
  - "Default Governing Definition Index"
  - "ID continuity"
  - "Part‑G invariants"
  - "RSCR trigger kinds"
  - "core linkage"
  - "delegation-first core"
---

### G.Core:9 - Consequences

* **Positive:** Part‑G patterns cite `G.Core` to find the governing definitions of shared invariants; refactors become safer and easier to audit.
* **Positive:** A shared reason code lets reviewers trace where a change matters. They still need the scope and facts behind each recorded cause.
* **Positive:** When two instructions give different defaults, the reference under `DefaultId` shows where to check which rule applies. Resolving an actual disagreement can still require a ruling or a correction.
* **Negative:** Authors must identify the core conditions their `G.x` uses. A dedicated linkage section adds work when that form is chosen. Moving shared norms into `G.Core` entails the checklist changes in §4.5.
* **Negative:** Requires careful governance of the trigger catalogue to avoid excessive fragmentation.

