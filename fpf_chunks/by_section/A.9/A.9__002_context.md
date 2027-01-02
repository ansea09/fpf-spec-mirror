---
chunk_kind: "child"
pattern_id: "A.9"
pattern_title: "Choose and Check an Aggregation Law for the Intended Result"
section_id: "A.9:1"
section_title: "Context"
source_path: "FPF-Spec.md"
output_path: "by_section/A.9/A.9__002_context.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.9 — Choose and Check an Aggregation Law for the Intended Result"
  - "A.9:1 — Context"
line_start: 31981
line_end: 31988
dependencies:
  - "A.19.CN"
  - "A.19.ULSAM"
  - "B.1"
  - "B.2"
  - "C.29"
keywords:
  - "aggregation law"
  - "bounds"
  - "cross-scale consistency"
  - "dependency model"
  - "intended result"
  - "ordered composition"
  - "singleton identity"
---

### A.9:1 - Context

**Use this when** you need to combine inputs, choose what to send for a later combination or check a proposed change to the calculation. Which law gives the intended result under the conditions of use? Which property must the calculation preserve? The same input values can support different operations: component success probabilities combine differently for “both succeed” and “at least one succeeds”. Reordering functions can change their result even when the notation looks like an ordinary fold.

The first useful result is a justified combining law with its applicable conditions, a supported limited result or bound, retained separate inputs, or the missing premise. Reuse an adequate domain law and its current applicability result without creating another A.9 record.

**Non-use boundary.** B.1 governs whole/part construction, C.29 governs mathematical representation and correspondence, and ULSAM performs an explicitly selected CHR fold over admitted measures. None supplies one universal aggregation algebra. Use their results when they already answer the question; A.9 supplies only the unresolved law-selection or property check. Composition of functions or Methods does not require a measured quantity merely to enter this pattern.

