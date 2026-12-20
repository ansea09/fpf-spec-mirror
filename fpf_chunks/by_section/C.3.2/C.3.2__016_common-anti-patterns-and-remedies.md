---
chunk_kind: "child"
pattern_id: "C.3.2"
pattern_title: "Kind Intent, Membership Judgment, and Extension"
section_id: "C.3.2:14"
section_title: "Common Anti-Patterns and Remedies"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.2/C.3.2__016_common-anti-patterns-and-remedies.md"
commit_sha: "2786c31a715796ffa75f147e62516624684f0c21"
heading_path:
  - "C.3.2 — Kind Intent, Membership Judgment, and Extension"
  - "C.3.2:14 — Common Anti-Patterns and Remedies"
line_start: 59355
line_end: 59368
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

### C.3.2:14 - Common Anti-Patterns and Remedies

| Anti-pattern | Remedy |
| --- | --- |
| Treating a kind and its `KindSignature` as one object | Identify the kind and declaration episteme separately. |
| Returning `unknown` for a candidate outside ValueKind or applicability | Return `not-applicable` and form no judgment. |
| Returning `false` for missing support | Use what still settles the criterion. If neither answer follows for an admissible case, retain `unknown`. |
| Treating any evidence item or record as membership | Ask whether the criterion directly concerns that governed episteme, relation, status, or publication occurrence. If not, keep it only as support. |
| Reusing a world-side belongs-to predicate or minting a relation by notation | Keep the result as a classification judgment unless a direct relation pattern is justified. |
| Treating an extension or braces as ontology | Keep the candidate domain and extension as representations. Resolve a separate mathematical representation or transfer issue through C.29; an adequate local calculation needs no additional lens account. |
| Attaching scope or formality to the kind | Keep them on their declaration or assertion epistemes. |
| Editing an extension to hide a subkind counterexample | Repair the relation proposal, declaration alignment, or distinct-kind bridge. |
| Classifying a record as actual Work | Recover an independently grounded `W : U.Work`; keep its record separate. |

