---
chunk_kind: "child"
pattern_id: "C.3.2"
pattern_title: "Kind Intent, Membership Judgment, and Extension"
section_id: "C.3.2:4"
section_title: "Four Objects and One Applicability Result"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.2/C.3.2__006_four-objects-and-one-applicability-result.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "C.3.2 — Kind Intent, Membership Judgment, and Extension"
  - "C.3.2:4 — Four Objects and One Applicability Result"
line_start: 59174
line_end: 59186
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

### C.3.2:4 - Four Objects and One Applicability Result

| Object | Meaning | Identity and governor |
| --- | --- | --- |
| `U.Kind` and its order | Membership distinction and obtaining `U.SubkindOf` facts | C.3 and C.3.1 |
| `KindSignature` | A `U.Signature` declaration episteme about the kind | A.6.0 and C.2.1 |
| Judgment | Evaluation of one admissible candidate under one edition and slice | §6, separate from a relation occurrence and guard result |
| `KindExtension(k, slice)` | Optional set of confirmed members | §7, with C.29 for a separate transfer problem |

First evaluate `ClassificationAdmissibility(candidate, kind, signatureEdition, slice)`. Only `admissible` permits a judgment. A candidate outside the declared `ValueKind` or interpretation, or a slice outside applicability, gives `not-applicable`. If admissibility cannot yet be established or ruled out, leave this examination open. Neither a classification judgement nor exclusion follows.

Claim scopes belong to declaration and assertion epistemes. The slice is an evaluation input.

