---
chunk_kind: "child"
pattern_id: "A.6.CO.FIX"
pattern_title: "Make Local Corrections Work Together"
section_id: "A.6.CO.FIX:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.CO.FIX/A.6.CO.FIX__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.6.CO.FIX — Make Local Corrections Work Together"
  - "A.6.CO.FIX:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 19059
line_end: 19064
dependencies:
  - "A.3.3.TR"
  - "A.6.CO"
  - "C.31"
  - "C.39"
  - "C.43"
keywords:
  - "convergence"
  - "fairness"
  - "idempotence"
  - "potential games"
  - "self-stabilisation"
---

### A.6.CO.FIX:8 - Common Anti-Patterns and How to Avoid Them

**Mistake: test each repair twice and accept the combination.** Try the repairs between one another’s readings and changes.

**Mistake: rely on a turn to ensure an opportunity.** Find out whether the reason to intervene will still be there when that turn comes.

