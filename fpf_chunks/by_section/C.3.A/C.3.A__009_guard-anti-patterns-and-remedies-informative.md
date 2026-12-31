---
chunk_kind: "child"
pattern_id: "C.3.A"
pattern_title: "Typed Guard Macros for Kinds + USM (Annex)"
section_id: "C.3.A:8"
section_title: "Guard anti-patterns and remedies (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.A/C.3.A__009_guard-anti-patterns-and-remedies-informative.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.3.A — Typed Guard Macros for Kinds + USM (Annex)"
  - "C.3.A:8 — Guard anti-patterns and remedies (informative)"
line_start: 64065
line_end: 64076
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.2.6"
  - "C.2.2"
  - "C.2.3"
  - "C.3"
  - "C.3.1-C.3.5"
keywords:
  - "ESG"
  - "Method-Work"
  - "assurance"
  - "declaration compatibility"
  - "exact candidate judgment"
  - "guard refusal"
  - "regulatory"
  - "true/false/unknown"
---

### C.3.A:8 - Guard anti-patterns and remedies (informative)

| Anti-pattern | Why it is wrong | Remedy |
| --- | --- | --- |
| Widening G to repair kind mismatch | applicability is not typed compatibility | repair the order/bridge/adapter or refuse |
| Asking whether an unnamed candidate “counts” | hides candidate identity and signature edition | stay at declaration level or pin the candidate, kind, signature edition and slice. For a tailored use pin the local declaration edition too (§4.4) |
| Treating unavailable support as `false` | loss of one reading need not settle the result | Keep a result established on other grounds. Use `unknown` only for an admissible candidate whose classification is unsettled (EA-3). If applicability is uncertain, withhold judgement (§3). Decide admission separately. |
| Treating a local use label as a kind | hides the declaration and constraints | identify the exact declaration edition and check applicability before evaluating `J_kindUse` (§4.4) |
| Copying source classification through a bridge | bridge evidence is not target truth | establish what the source result warrants under the target declaration for this candidate and slice |
| Gating on KindAT | the facet is not a guard Characteristic | use the declaration, judgment, scope, evidence, and policy predicates |
| Calling a plan, row, or JobSlice “the work” | erases the world/episteme boundary | identify the independently grounded dated Work occurrence when Work is current |

