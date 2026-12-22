---
chunk_kind: "child"
pattern_id: "C.3.2"
pattern_title: "Kind Intent, Membership Judgment, and Extension"
section_id: "C.3.2:6"
section_title: "Admissibility and One Candidate Judgment"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.2/C.3.2__008_admissibility-and-one-candidate-judgment.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "C.3.2 — Kind Intent, Membership Judgment, and Extension"
  - "C.3.2:6 — Admissibility and One Candidate Judgment"
line_start: 59185
line_end: 59208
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

### C.3.2:6 - Admissibility and One Candidate Judgment

For exposition, this pattern uses:

`A(candidate, kind, signatureEdition, slice) ∈ {admissible, not-applicable}`

and, only when `A = admissible`:

`J(candidate, kind, signatureEdition, slice) ∈ {true, false, unknown}`

These symbols denote results. Unchanged governed conditions, available support and declared dependencies for the same four inputs yield the same answer. The slice resolves every declared selector, including time and version. For a relation occurrence see the end of this section.

1. **Recover the candidate first.** An entity is already individuated under its direct pattern. A non-entity value keeps the identity, unit, scale, and interpretation supplied by its governor.
2. **Pin the inputs.** Name candidate, kind, exact signature edition, and exact slice; avoid implicit `latest` or `current`.
3. **Check admissibility.** If the candidate does not satisfy the declared candidate `ValueKind` or interpretation, or the slice is outside declared applicability, return `not-applicable` and stop. Do not form `J`. When even applicability remains uncertain, recover the missing condition before assigning either value of `A`.
4. **Evaluate the governed condition.** For an admissible candidate, a satisfied criterion gives `true`; a known failed criterion gives `false`.
5. **Keep non-settlement visible.** Use the evaluation rule for the criterion. If it requires two conditions and one is known to fail, the conjunction is `false` even when the other is unmeasured. Return `unknown` when the available facts leave the criterion unsettled.
6. **Distinguish condition from evidence.** Does the signature require the measurement, source episteme, certification, registration, publication occurrence, status or record itself? If so establish it directly. Its evidentiary use alone creates neither the condition supported nor membership.
7. **Separate guard disposition.** A guard checks admissibility, scope coverage, and any judgment as separate predicates. It may decline use on `not-applicable` or `unknown` without converting either to `false`.

When a separate claim-bearing classification assertion is current, it is a C.2.1 episteme. Its content designates the candidate, kind, signature edition, slice, admissibility, any judgment, and relied-on support. Its `EntityOfConcern` is the governed entity about which classification matters; a value classification may stay in another claim's content rather than fabricating a value-shaped entity. The assertion creates neither candidate nor kind.

A domain that needs a durable classification-relation occurrence must supply a separate direct pattern with exact participants, obtaining condition, identity, and relation to these results. C.3.2 does not mint that occurrence.

