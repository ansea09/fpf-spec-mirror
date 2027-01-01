---
chunk_kind: "child"
pattern_id: "B.1.2"
pattern_title: "Coordinate Decisions About System Aggregation and Delimitation"
section_id: "B.1.2:7"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.2/B.1.2__010_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.1.2 — Coordinate Decisions About System Aggregation and Delimitation"
  - "B.1.2:7 — Common Anti-Patterns and How to Avoid Them"
line_start: 47667
line_end: 47676
dependencies:
  - "A.1"
  - "A.10"
  - "A.12"
  - "A.14"
  - "A.19"
  - "A.22"
  - "A.3.4"
  - "A.6.F"
  - "A.6.M"
  - "B.1"
  - "B.2"
  - "B.3"
  - "C.11"
  - "C.13"
  - "C.16"
  - "C.2.1"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.AD.BA"
  - "C.32.PAD"
  - "E.17"
keywords:
---

### B.1.2:7 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Symptom | Repair |
| --- | --- | --- |
| Box as boundary | A diagram rectangle determines system membership. | Follow the identity, part and crossing questions in §4.1. An account of the decision can cite its grounds. |
| Supplier as component | External supplier or grid is treated as part of the system. | Recover the supply, commitment, evidence, source-use, or other crossing relation under its subject pattern; infer no parthood. |
| Function block as module | A functional block is treated as a physical component. | Recover the functional element, proposed bearer, allocation or correspondence, and any obtaining part relation separately. |
| Digital twin as part | A model or dashboard counts as a part solely because it represents the system. | Recover the description relation; add parthood only if its predicate independently obtains. Follow :4.1 for a further question about relying on or publishing the description. |
| Redundancy as arithmetic | Redundancy is averaged into a better system score. | Which failures together can disable all alternatives? Include loss of a shared supply. Can the operator identify and activate a working reserve before the function is lost? Check the scale and applicable existing-whole explanations and use B.2 when the decision still depends on whether the existing whole is sufficient. |

