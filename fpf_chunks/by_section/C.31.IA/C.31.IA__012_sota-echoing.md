---
chunk_kind: "child"
pattern_id: "C.31.IA"
pattern_title: "Group Changes for Independent Adoption"
section_id: "C.31.IA:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.31.IA/C.31.IA__012_sota-echoing.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "C.31.IA — Group Changes for Independent Adoption"
  - "C.31.IA:11 — SoTA-Echoing"
line_start: 86643
line_end: 86650
dependencies:
  - "C.31"
  - "C.32"
  - "C.32.CONWAY"
  - "C.32.MWA"
  - "C.36.RP"
  - "E.8.ML"
keywords:
---

### C.31.IA:11 - SoTA-Echoing

**Can a single division retain all the freedom?** [Olteanu, Koch and Antova, §6.1, Proposition 10](https://www.cs.cornell.edu/~lantova/papers/icdt2007_long.pdf#page=26) establish unique prime factorization of a relation. When the table is complete and every acceptable row must remain available, use that result or the forced joins of §4.4.1. Factoring just the promised rows would forbid mixtures outside them, even acceptable ones. Factoring all acceptable rows could force us to preserve choices we never promised. Section 4.4 keeps the two requirements separate.

**How much search is worth doing?** [Vouillon, Dogguy and Di Cosmo, §6.1](https://www.dicosmo.org/Articles/2014-DiCosmoMehdiVouillon-ICSE.pdf#page=8) group software migrations so that packages can still be installed together, giving a sufficient rule for migration in any order. A conservative grouping can settle the job. If joining two teams would give up an important choice, try §4.3 before undertaking a full search. In §4.4 the marks for one failure give a [minimal hitting set problem as defined by Kenig and Mizrahi](https://doi.org/10.4230/LIPIcs.ICDT.2025.8): choose groups meeting every list of marks. Even that part of the search can have many answers. A minimal set for one failure need not yield the most independent division across failures.

**Can we change what will work together?** [Danilo Sato's Parallel Change](https://martinfowler.com/bliki/ParallelChange.html) lets existing and revised uses coexist before the old support is withdrawn. That can remove a failure altogether. For §4.5 establish who can provide both, how long older work needs support and what lets us end it. Repeat the comparison with the new provision and its cost.

