---
chunk_kind: "child"
pattern_id: "B.1.2"
pattern_title: "Coordinate Decisions About System Aggregation and Delimitation"
section_id: "B.1.2:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.2/B.1.2__002_use-this-when.md"
commit_sha: "ec1bd0cc4847a8e611ef8a69feb65b2bb674d0ec"
heading_path:
  - "B.1.2 — Coordinate Decisions About System Aggregation and Delimitation"
  - "B.1.2:0 — Use This When"
line_start: 44348
line_end: 44367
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

### B.1.2:0 - Use This When

Use this pattern when you need several relations to decide what belongs to a system, where its boundary lies or what the assembly can do. Use A.1 if the machine, building or organization still needs recognition as a `U.System`.

**First useful move.** Start from the decision and the system or proposed assembly it concerns. Follow its use outward when the enclosing arrangement can change that decision, and inward when two possible internal arrangements give different answers. For example, could a change in who selects what a supplier delivers change what the receiving team can guarantee, even with the same equipment and staff?

**What goes wrong if missed.** A reader may infer components from placement in a diagram, treat a function as a physical part or attribute the supplier's contribution to the team.

**What this buys.** Decide which constituents form the assembly, which relations cross its boundary and which conclusions about the whole their combination supports.

**Not this pattern when.**

- If the only open question is whether an entity qualifies as a `U.System`, use `A.1`.
- If one part-whole relation is the question, use `A.14` and its specialization.
- If constructive assembly grounding is the question, use `C.13`.
- If the question is a functional claim, use its behavior or realization predicate; use `A.6.F` when the function wording is unresolved and `C.30.ASV` when architecture-view conformance is needed.
- If bearer allocation or parthood is the question, use the allocation or part-relation pattern; use `A.6.M` only when module or interface wording needs repair.
- If a mathematical aggregation lens is the question, use `C.29`.
- For the system-of-interest role in an extended enterprise or the system-in-hand for local investigation or change, use `A.1.STM` and `A.1.SCR`. For a technical system-role assignment, Work, transformation, service or access, evidence, description, or publication, use its subject pattern.

