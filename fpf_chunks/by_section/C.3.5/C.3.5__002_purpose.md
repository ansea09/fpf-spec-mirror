---
chunk_kind: "child"
pattern_id: "C.3.5"
pattern_title: "KindAT — Intentional Abstraction Facet for Kinds (K0…K3)"
section_id: "C.3.5:1"
section_title: "Purpose"
source_path: "FPF-Spec.md"
output_path: "by_section/C.3.5/C.3.5__002_purpose.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.3.5 — KindAT — Intentional Abstraction Facet for Kinds (K0…K3)"
  - "C.3.5:1 — Purpose"
line_start: 63719
line_end: 63724
dependencies:
  - "A.2.6"
  - "C.2.2"
  - "C.2.3"
  - "C.3"
  - "C.3.1"
  - "C.3.2"
  - "C.3.3"
  - "C.3.4"
  - "C.3.A"
keywords:
  - "K0-K3"
  - "KindAT"
  - "assurance planning"
  - "declaration planning"
  - "editorial facet"
---

### C.3.5:1 - Purpose

Teams need a quick answer to a planning question: is this local kind intended as a curated instance-like cohort, a behavioral pattern, a formal invariant-bearing kind, or a kind considered up to structural equivalence? The answer can guide where declaration rigor and assurance effort are likely to pay off. An ordinary description of those planning needs is sufficient when a shared tag adds no useful distinction. If a structural match must survive further edits, check what the recipient can still choose (§3.4).

**K0–K3 describe the intended treatment of a kind.** For L0–L4, compare what the models let you conclude about a fixed question under a shared interpretation ([B.5.MR §4.3](https://fpf.tools/B.5.MR:4.3)). A consistent revision that retains all earlier constraints and excludes a previously admissible answer narrows the possible answers. The same kind with the same K tag may occur in both models. When the test changes, check which answers it admits and excludes in both directions. To establish strict refinement, show that the revised model has a completion, that every completion under the shared interpretation satisfies the earlier constraints and that at least one earlier answer is now excluded (§9, K0). Use C.2.3 to assess what the notation lets the user express or compute.

