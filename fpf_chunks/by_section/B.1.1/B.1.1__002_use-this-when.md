---
chunk_kind: "child"
pattern_id: "B.1.1"
pattern_title: "Dependency Structure and Relation Grounding"
section_id: "B.1.1:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.1/B.1.1__002_use-this-when.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.1.1 — Dependency Structure and Relation Grounding"
  - "B.1.1:0 — Use This When"
line_start: 47285
line_end: 47300
dependencies:
  - "A.1"
  - "A.10"
  - "A.14"
  - "A.15.1"
  - "A.22"
  - "B.1"
  - "B.1.4"
  - "B.3.5"
  - "C.13"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.AD.BA"
keywords:
---

### B.1.1:0 - Use This When

Use this pattern when a claim about an assembly, its architecture or its assurance depends on connections among parts, members, phases, portions or outside suppliers. A single arrow can stand for order, mapping, parthood, supply of a resource or several relations at once.

**First useful move.** Take the conclusion or decision at issue. In the design, records or argument, follow a step needed to reach that conclusion. What connects it to earlier work or to another part? Try changing what the connection carries or when it holds. For a supply, trace the input back to its source and try dropping or delaying it. Follow the consequences for the result and its grounds. Check which relations could carry the effect (§§4.2–4.3). For instance, if a supplier stops approving releases, will the team also lose an input it needs to test them?

**What this buys.** You can tell which dependency a change removes and what the remaining arrangement can still supply. Use §4.4 to check a handover, find missing inputs or test whether new operations can replace the old ones.

**Not this pattern when.**

- If the current relation word is a mereology question, use `A.14`.
- If the current part-whole claim needs constructional grounding, use `C.13`.
- For an architectural claim about a selected structure, use `A.22` and `C.30`.
- To choose a mathematical representation, use `C.29`.
- If the current question is performed work, use `A.15.1`.

