---
chunk_kind: "child"
pattern_id: "C.31.RSA"
pattern_title: "Reusable Structure Accounting"
section_id: "C.31.RSA:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.31.RSA/C.31.RSA__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.31.RSA — Reusable Structure Accounting"
  - "C.31.RSA:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 87056
line_end: 87066
dependencies:
  - "A.10"
  - "A.19"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.31"
  - "C.31.ASAP"
  - "G.5"
  - "G.6"
keywords:
  - "accounting basis"
  - "bespoke residue"
  - "refactoring opportunity"
  - "report-only share"
  - "reusable share"
  - "reusable-structure accounting"
  - "source return"
---

### C.31.RSA:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Symptom | Repair |
| --- | --- | --- |
| `ArchitectureAmount` | A reusable share is treated as an amount of architecture. | Restate as report-only share under one declared accounting basis. |
| `ResidueIsWaste` | All bespoke residue is marked bad. | Trace the local work to the condition it serves (§4.0). If a change is at issue, compare keeping that exception with meeting the same need through a shared arrangement, including the costs and the work each would move elsewhere (§4.5). State where the exception remains warranted. |
| `HeterogeneousPseudoSum` | Templates, interface variants, work items, evidence packages, and exceptions are summed as if they shared one unit. | Establish additivity, recover overlap or keep the contributions separate (§4.4). |
| `EvidenceReuseAsAssurance` | Evidence reuse share is treated as assurance. | Establish what the reused evidence covers here. For replay, citation or assurance use the relevant rule in CC-C31.RSA-7. |
| `RSAAsC31Duplicate` | RSA repeats every modularity characteristic. | Keep RSA to reusable loci, bespoke residue, residual uncertainty, report-only shares, and source-return conditions. |
| `NoSourceReturn` | Accounting hides source distinctions used by downstream action. | Vary what the account leaves open (§4.5). Where that changes the action or its grounds, restore the distinction, arrange a timely return to the source (`sourceReturnCondition`) or narrow the use. |

