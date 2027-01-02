---
chunk_kind: "child"
pattern_id: "C.29.1"
pattern_title: "Mathematical Result Transfer"
section_id: "C.29.1:9"
section_title: "Consequences"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29.1/C.29.1__010_consequences.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.29.1 — Mathematical Result Transfer"
  - "C.29.1:9 — Consequences"
line_start: 81582
line_end: 81591
dependencies:
  - "A.3.3"
  - "A.6.3.RT"
  - "B.5"
  - "B.5.MPC"
  - "C.29"
keywords:
---

### C.29.1:9 - Consequences

**Useful consequences.** A transferred result comes with the correspondence that makes it usable. A failed transfer becomes a mathematical finding: two merged cases disagree, an operation lacks a counterpart, a domain is uncovered, or a bound is insufficient. Each finding suggests a repair that is narrower than discarding the whole account.

You can simplify the calculation once you know what has to survive. A summary can retain just the distinctions needed to answer the promised questions after the permitted changes (§§4.4, 5.1). If an exact answer costs too much, a bound covering every possible result can still settle a decision (§§4.5, 5.2–5.3). A change of coordinates can also simplify the update while retaining the entire state (§5.3).

**Costs.** Recovering operation conditions and proving a comparison can take more effort than repeating a calculation in the source account. For a small one-off calculation, direct derivation may be cheaper. A useful summary can also require richer state than expected when later operations depend on history.

**Remaining limits.** The pattern does not supply the domain theorem, physical law, numerical algorithm or implementation correctness that a transfer uses. It can expose a missing premise and make that next contribution precise.

