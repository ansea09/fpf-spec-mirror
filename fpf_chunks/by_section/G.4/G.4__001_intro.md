---
chunk_kind: "child"
pattern_id: "G.4"
pattern_title: "CAL Authoring for a CG-Frame: Operators, Acceptance Clauses, Evidence Wiring"
section_id: "G.4:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/G.4/G.4__001_intro.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "G.4 — CAL Authoring for a CG-Frame: Operators, Acceptance Clauses, Evidence Wiring"
  - "G.4:intro — Intro"
line_start: 157078
line_end: 157091
dependencies:
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.18"
  - "A.19"
  - "A.2.1"
  - "A.2.6"
  - "A.21"
  - "A.6.1"
  - "B.3"
  - "B.3.4"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.23"
  - "E.17"
  - "E.18"
  - "E.8"
  - "F.17"
  - "F.6"
  - "F.9"
  - "G.0"
  - "G.1"
  - "G.10"
  - "G.11"
  - "G.2"
  - "G.3"
  - "G.4"
  - "G.5"
  - "G.6"
  - "G.8"
  - "G.9"
  - "G.Core"
  - "U.ClaimScope"
keywords:
  - "CAL Pack@CG-Frame"
  - "Context charter"
  - "acceptance clause"
  - "legal flow"
  - "pass \\"
  - "typed operator card"
---

## G.4 - CAL Authoring for a CG-Frame: Operators, Acceptance Clauses, Evidence Wiring

> **Status:** Stable

**Use this when.** Typed characteristics are available, and you need to publish reusable operators, acceptance clauses, and legal compositions before applying them to candidates. The working object is one design-time `CAL Pack@CG-Frame`, not an evaluation run, verdict, selector outcome, assurance case, or decision.

**First move.** Start with what the recipient needs to accomplish and any agreed terms of acceptance. When several results contribute, trace what has to pass between them and what they draw on together. Consider what one result must supply, apart from its use with the others. Try a replacement that still supplies that much and passes any checks on that result alone. Can the recipient still use it with the others? Distinguish a test on one named result, a test each result must pass and a test of what they deliver together (§4.0 C1). For each, declare the applicable subjects, scope, timing, operator and admissible inputs. Does the rule call for a measured property or a class assigned by a particular authority (§4.2)? Bind the actual results at use. The clause gives `pass | fail | unknown` under the stated rule and currentness conditions.

**Smallest viable CAL pack.** For the exact CG frame publish a charter, typed operator, acceptance clause with scope, applicable windows and behavior on failure or missing grounds, legal flow, evidence and currentness profile and proof or explicit gap. Include a worked declaration and the tests in C8. Add an editioned `TaskMap` when selection uses these gates (C9). Stop when the pack answers the task. Add extensions and policy pins as needed.

**What changes in practice.** Thresholds and failure behavior become inspectable, illegal arithmetic becomes an authoring defect, and runtime workers can cite stable declarations when applying an operator or clause.

**Not this pattern.** Use C.16 for the measurement result, A.19 for comparison or selection, A.13 to identify each performer, A.15.1 for independent admission of dated evaluation Work, and F.6 when the receiving claim needs to establish that this Work was performed under the same assignment, A.6.1 for actual bindings, C.2.1 for the verdict episteme, A.10 for provenance and G.6 for shared or required evidence paths, B.3.4 for currentness and G.11 for refresh, B.3 for assurance, and C.11 for a decision. If the immediate question is whether the clause was applied and what verdict that application returned, use §4.4a to distinguish the declaration from its execution.

