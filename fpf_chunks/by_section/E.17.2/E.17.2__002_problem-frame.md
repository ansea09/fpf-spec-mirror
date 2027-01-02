---
chunk_kind: "child"
pattern_id: "E.17.2"
pattern_title: "TEVB - Project-local Typical Engineering Viewpoint Bundle Template for Holons"
section_id: "E.17.2:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.2/E.17.2__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.17.2 — TEVB - Project-local Typical Engineering Viewpoint Bundle Template for Holons"
  - "E.17.2:1 — Problem frame"
line_start: 135989
line_end: 135999
dependencies:
  - "A.22"
  - "A.6.3"
  - "A.6.6"
  - "C.13"
  - "C.2.1"
  - "E.17"
  - "E.17.0"
  - "E.17.1"
  - "E.18"
  - "E.24.PUB"
  - "U.View"
  - "U.Viewpoint"
  - "U.ViewpointRef"
keywords:
---

### E.17.2:1 - Problem frame

Engineering descriptions repeatedly ask four different questions about one holon:

1. **Functional:** what effect does this holon or its use have, or what effect is sought? Which transformations or capabilities, if any, support the claim, and to what do they belong?
2. **Procedural:** what methods, orders, states, concurrency, failures, and recovery rules characterize how relevant behavior unfolds?
3. **Allocation-responsibility:** which Systems are involved in the proposed or actual work, and how does each relate to the holon? Distinguish intended, possible and actual action where it matters. Which local system-role kinds, current C.3.2 judgments, obtaining assignments, capabilities, transformations and separately governed responsibility relations or selected structures apply? Each such C.3.2 judgment says that one System counts under a kind for one `KindSignature` edition and context slice.
4. **Module-interface:** what constituent holons, interfaces, dependency structures, substitutability conditions, and change rules characterize its construction?

The questions recur across hardware, software, organizations, and mixed systems. The holon may itself be a method or an episteme. Then distinguish what its operations or claims contribute from what the systems using it can do (§4.3). Their answers may appear as prose, models, diagrams, cards, or publications, but those forms do not identify the viewpoints or make an episteme a view.

