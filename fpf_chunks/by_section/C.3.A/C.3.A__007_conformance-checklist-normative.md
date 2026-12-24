---
chunk_kind: "child"
pattern_id: "C.3.A"
pattern_title: "Typed Guard Macros for Kinds + USM (Annex)"
section_id: "C.3.A:6"
section_title: "Conformance checklist (normative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.A/C.3.A__007_conformance-checklist-normative.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "C.3.A — Typed Guard Macros for Kinds + USM (Annex)"
  - "C.3.A:6 — Conformance checklist (normative)"
line_start: 60135
line_end: 60155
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

### C.3.A:6 - Conformance checklist (normative)

| ID | Requirement |
| --- | --- |
| **GC-01** | Pin both kind declarations. For a universal claim establish coverage and preservation of the inference (§4.1). For outputs check towards the consumer over the claimed domain (§4.3). Neither declaration check needs an invented candidate. |
| **GC-02** | For each claim application recover candidate, claim and receiving kinds, signature editions, slice and the §4.2 result. |
| **GC-03** | Preserve `not-applicable` without judgment, `unknown`, known `false` and the separate disposition. |
| **GC-04** | Recover RoleMask and any distinct MaskAdapter. For candidate use apply §4.4. |
| **GC-05** | For cross-context use apply §4.6, with each required bridge and the target declaration. Route justified effects only to R. |
| **GC-06** | Keep E-06 distinctions and check `Gamma_time` separately from freshness. |
| **GC-07** | Preserve one claim, independent lines and per-candidate results in SpanUnion. |
| **GC-08** | Exclude KindAT from guards. Plans, rows, cards, logs and slices cannot stand in for candidates or Work. |

#### C.3.A:6.1 - Proven-equivalent aliases

A context-specific guard alias is equivalent only when all required objects, inputs, classification values, bridge distinctions, and disposition boundaries can be recovered. Similar wording or the same final allow/refuse bit is insufficient.

#### C.3.A:6.2 - Bridge consequences

When a receiving R model uses penalties `Phi(CL_scope)` and `Psi(CL_kind)`, each penalty is monotone non-increasing in its own governing congruence scale. The model must justify that numerical consequence for the receiving use. This Annex prescribes no numeric form and performs no arithmetic on F or G.

