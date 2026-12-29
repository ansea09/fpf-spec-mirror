---
chunk_kind: "child"
pattern_id: "C.3"
pattern_title: "Kinds, Intent and Extent, and Typed Reasoning"
section_id: "C.3:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3/C.3__002_use-this-when.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.3 — Kinds, Intent and Extent, and Typed Reasoning"
  - "C.3:0 — Use This When"
line_start: 62169
line_end: 62182
dependencies:
  - "A.1"
  - "A.11"
  - "A.2.6"
  - "A.22"
  - "A.22.CGUS"
  - "A.6.0"
  - "A.7.1"
  - "A.8"
  - "B.3.5"
  - "C.2.1"
  - "C.29"
  - "C.3.1"
  - "C.3.2"
  - "C.3.3"
  - "C.3.5"
  - "C.3.A"
  - "E.24.UK"
  - "F.18"
  - "F.8"
  - "F.9"
keywords:
  - "KindSignature"
  - "SubkindOf preorder"
  - "admissibility"
  - "admitted U.Kind individual"
  - "distinct-kind KindBridge"
  - "membership distinction"
  - "optional extension"
  - "true/false/unknown judgment"
---

### C.3:0 - Use This When

Use C.3 to classify a candidate, compare kinds or find all qualifying cases. A local kind needs no public `U.*` name. “Local” limits the use.

**What goes wrong if missed.** Two catalogues both say “customer”. Their criteria may differ. Even if the criteria agree, one catalogue may omit a qualifying customer.

**What this buys.** Establish who or what qualifies, or what a list or a count settles without identifying every member.

**Primary EntityOfConcern.** A `U.Kind` with its candidate domain and membership distinction, any required `U.SubkindOf` comparison and the candidate question under C.3.2. Recover the effective scheme from the `KindSignature` edition. Neither scheme nor source provenance identifies the kind.

**First useful move.** What would make this candidate qualify here? Work back from the criterion to the facts needed to settle it. If a record reports an effect, check which candidates could have produced it before attributing it to one of them. For instance, an operating report counts a pump if it circulated coolant through the exchanger during the interval. The meter established that flow during the interval. It required a pump, and only pump #14 could have driven it. This qualifies #14. Use a separate declaration or list when the recipient needs one.

**Other questions.** Use `E.24.UK` for public U-kind admission, the direct subject pattern for the condition that determines membership, `A.2.6` for scope and `C.29` for a separate mathematical representation or transfer issue.

