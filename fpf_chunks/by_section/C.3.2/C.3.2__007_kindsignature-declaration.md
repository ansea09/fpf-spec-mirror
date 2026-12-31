---
chunk_kind: "child"
pattern_id: "C.3.2"
pattern_title: "Kind Intent, Membership Judgment, and Extension"
section_id: "C.3.2:5"
section_title: "KindSignature Declaration"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.2/C.3.2__007_kindsignature-declaration.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.3.2 — Kind Intent, Membership Judgment, and Extension"
  - "C.3.2:5 — KindSignature Declaration"
line_start: 63052
line_end: 63068
dependencies:
  - "A.14"
  - "A.2.6"
  - "A.6.0"
  - "C.2.1"
  - "C.2.3"
  - "C.29"
  - "C.3"
  - "C.3.1"
  - "C.3.3"
  - "C.3.4"
  - "E.24.UK"
keywords:
---

### C.3.2:5 - KindSignature Declaration

Author a reusable `KindSignature` when needed for reuse or reliance and no suitable declaration is available. If the distinction is yours to devise, start with what the recipient must learn or do. Group cases the recipient cannot yet tell apart. For a list or count, try varying which candidates qualify and see whether the required names or total would change (§7). For an action, try the permitted choices on each group. Where no common action works, use the conditions that rule out the alternatives to propose a distinction the recipient can apply (C.3 §5). When an existing rule governs, recover that rule and its range. The declaration specifies:

- the exact kind that is its `EntityOfConcern`;
- the candidate `ValueKind` or exact value interpretation admitted as input;
- the membership condition in terms of directly governed candidate qualities, relations, constructive grounding, epistemes, registrations, certifications, publications, legal statuses, or other conditions;
- the exact `U.ContextSlice` applicability in which the evaluation may be formed;
- the effective reference scheme: designation and interpretation rules for reading that declaration;
- the assumptions and dependencies on which the criterion relies, including any required standards, versions, units, or temporal policy;
- the expression properties needed for its intended use under C.2.3; and
- an optional `ExtentRule` for a named extension-consuming use.

In A.6.0 terms, `SubjectKind` is the broad candidate kind and `RangedValueKind` is `{true, false, unknown}`. `not-applicable` is returned before this ranged evaluation. `ExtentRule` is declaration content, not a new ontic relation. Formality characterizes the declaration episteme, not the kind, candidate, truth, or extension.

A changed membership condition, candidate-domain declaration, `EntityOfConcern`, applicability, or effective scheme identifies another episteme. Recheck its signature membership under A.6.0 and its `KindSignature` content under this section; claim an edition relation under C.2.1 only when that relation obtains. C.3.1 separately decides kind continuity.

