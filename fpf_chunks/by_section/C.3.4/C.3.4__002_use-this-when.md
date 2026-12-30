---
chunk_kind: "child"
pattern_id: "C.3.4"
pattern_title: "KindUseAdaptationDeclaration — Tailor the Use of an Existing Kind"
section_id: "C.3.4:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.4/C.3.4__002_use-this-when.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.3.4 — KindUseAdaptationDeclaration — Tailor the Use of an Existing Kind"
  - "C.3.4:0 — Use This When"
line_start: 63158
line_end: 63175
dependencies:
  - "A.2.6"
  - "C.2.1"
  - "C.3.1"
  - "C.3.2"
  - "C.3.3"
  - "C.3.A"
  - "F.9"
keywords:
---

### C.3.4:0 - Use This When

Use C.3.4 when a procedure needs a named local way of using an existing kind without claiming another kind. To reconsider an earlier refusal, recover its grounds. To assess a change that drops an extra condition, check whether the remaining conditions hold (§5). New evidence can also settle a condition left open under the same rule. Typical cases include accepting `Vehicle` candidates only when they have ABS, requiring each participant to use the same declared binding of `X-Auth` to `AuthHeader`, or combining a candidate constraint with vocabulary bindings.

Pin the base `KindSignature` and name the local constraints or bindings. For a candidate, establish admissibility under both declarations before evaluating the conditions. Stop when that gives the required result. For a new stable kind use C.3.1.

A free change of spelling needs no adaptation declaration. A procedure that must reproduce a particular binding needs the declaration above. Do not use C.3.4 merely to represent a catalog row, narrow claim scope, or avoid deciding whether another kind is needed. A vocabulary-only change adds no candidate predicate. `not-applicable`, `unknown`, and a guard refusal are different results.

**Depends on.**

- **C.3.1 — U.Kind and U.SubkindOf:** kind identity follows the membership distinction; `U.SubkindOf` facts form a preorder and kinds carry no Scope.
- **C.3.2 — Kind intent, admissibility, judgment, and extension:** `KindSignature` is a declaration episteme; admissibility precedes the three-valued judgment.
- **C.3.3 — KindBridge and CL^k:** a directional correspondence only between independently identified distinct kinds, plus R-only bridge consequences.
- **A.2.6 — Context slices and Scopes:** Claim and Work scope over `U.ContextSlice`.
- **C.2.2 and C.2.3:** F–G–R and formality characterize the episteme being assessed.

**Use boundary.** The declaration specifies a use of the base kind. Kind identity, kind correspondence and claim scope retain their own rules.

