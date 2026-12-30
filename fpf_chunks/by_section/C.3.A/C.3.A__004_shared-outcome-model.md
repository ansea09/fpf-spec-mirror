---
chunk_kind: "child"
pattern_id: "C.3.A"
pattern_title: "Typed Guard Macros for Kinds + USM (Annex)"
section_id: "C.3.A:3"
section_title: "Shared outcome model"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.A/C.3.A__004_shared-outcome-model.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.3.A — Typed Guard Macros for Kinds + USM (Annex)"
  - "C.3.A:3 — Shared outcome model"
line_start: 63556
line_end: 63569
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

### C.3.A:3 - Shared outcome model

All guards obey these invariants.

1. **Declarations.** Identify the exact `KindSignature` editions behind the kind names.
2. **Candidate.** A quantified claim can be checked without a wildcard candidate. To apply it, attach a test or rely on a capability input or output, identify the actual candidate.
3. **Admissibility.** Before classification check the candidate and slice under the pinned declarations (E-01). Outside applicability return `not-applicable`, without a judgment. If applicability itself is unsettled, withhold judgement. For admissible cases evaluate C.3.2 or C.3.4. Return `true` if the grounds establish the criterion, `false` if they exclude it and `unknown` if they leave it open. Even an unavailable dependency need not prevent a conclusion (§9, E3).
4. **Disposition.** Preserve the result used. When membership is required, refuse on unresolved admissibility or `not-applicable`, `false` or `unknown` (E-04). A refusal supplies no classification.
5. **Scope.** Check coverage of the exact slice under USM. This can neither classify the candidate nor repair kind compatibility. Translate scope when the local senses require it under A.2.6. A locality or scheme change alone is insufficient.

   The Scope Bridge shorthand below denotes the obtaining F.9 Bridge, while a separate affirmative C.2.1 claim states this translation's direction, rule, and permitted loss. Reliance uses the current A.10 disposition or, when a named assurance claim is current, a B.3 result supporting this same use.
6. **Kind correspondence.** Compare kind identity first. For the same kind select the receiving edition and, for a named candidate, use C.3.3 KB-04. For distinct kinds, recover any required `KindBridge` and assertion as in §4.1. Neither creates the target kind, signature or judgment.
7. **Consequences.** Justified scope and kind bridge effects concern R alone. They change neither F, G nor classification truth.

