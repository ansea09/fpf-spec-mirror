---
chunk_kind: "child"
pattern_id: "C.32.MLAO"
pattern_title: "Architecture Candidates to Reduce Cross-Scope Residuals"
section_id: "C.32.MLAO:6"
section_title: "Residual And Trade-Off Failure Modes"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.MLAO/C.32.MLAO__007_residual-and-trade-off-failure-modes.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.32.MLAO — Architecture Candidates to Reduce Cross-Scope Residuals"
  - "C.32.MLAO:6 — Residual And Trade-Off Failure Modes"
line_start: 90856
line_end: 90872
dependencies:
  - "A.10"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.6.M"
  - "B.2"
  - "B.2.P"
  - "B.3"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.19.1"
  - "C.29"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.PAD"
  - "E.10"
  - "E.10.ARCH"
  - "G.5"
keywords:
  - "Pareto front"
  - "conflict between local and whole outcomes"
  - "declared scope"
  - "former search term “multilevel architecture residual optimization”"
  - "holon scale"
  - "ideality pressure"
  - "residual-reducing candidate frame"
  - "scale amenability"
  - "stepping stone"
---

### C.32.MLAO:6 - Residual And Trade-Off Failure Modes

| Failure mode | C.32.MLAO repair action |
|---|---|
| **Local improvement shifts the residual elsewhere** | Record the scope and selected structure that improved, the scope and selected structure that worsened, and the new burden created. |
| **Universal optimizer is assumed** | Treat optimization as bounded residual reduction over the identified composition scales or scopes, with comparison inputs, pattern for the next question, and stop condition. |
| **Proxy result substitutes for comparison or choice claim** | When a score, vector, graph partition, front, DSM, or C.29 lens output is used to prefer a candidate, follow the affected connections back into use (§4). Identify the structures involved. State which dependencies the design would keep or change, which the model omits, the characteristic at stake and which pattern covers the proposed comparison or choice. |
| **Level or scale wording leaves the relevant distinction unclear** | Use `E.10.ARCH`, `C.30.STRAT` or `C.16.P` for the unresolved meaning, and `E.10`/`B.2.P` for an unresolved whole-reidentification claim. Keep adequate ordinary wording and supply exact refs only where the receiving claim needs them. |
| **Software-source overfit** | Find the dependency that limited the software change. Does a corresponding connection limit the work here? Check what the affected uses need together and which structures could change. Reuse the proposal only as far as its grounds carry over (§4). |
| **Lossless repair is assumed** | Inspect possible new burdens in the affected scopes. Name any expected burden or loss; if none is identified, state the inspected structures, criteria, and evolution window without claiming universal losslessness. |
| **Front member is treated as durable optimum** | A front member has archive or front membership under an evolution window; membership does not establish a durable architecture optimum. |
| **Stepping stone is erased too early** | Keep retained stepping stones visible through `C.18` or `C.19` when they preserve future residual-reduction reach. |
| **Architecture-influence residual is hidden** | A residual between one typed influence-side architecture source and transformed-side architecture content must open `C.32.CONWAY`; keep the changed referent and any actual transformation separate, and use C.32.CONWAY:4.1.1 to construct the applicable source-side, transformed-side, joint or bounded-mismatch candidates, preserving what the recipient needs to do. |
| **Ideality is used as optimum** | Treat ideality as direction for candidate generation, not as an adequacy claim that a bearer may be removed. |
| **Universal bearer admitted by name** | Establish the declared criteria, safety and admissibility boundaries required for the intended use, with an eval result when the claim depends on it. A scale-advantage claim or applicable policy selects C.19.1 and its scale window. |
| **Functional graph has no feasible bearer** | Do not claim feasible residual reduction. Distinguish an unresolved feasibility question from demonstrated infeasibility; revise the candidate or retain it for an appropriate exploratory use. |

