---
chunk_kind: "child"
pattern_id: "C.31"
pattern_title: "Modularity and Reusable Structure Characteristics"
section_id: "C.31:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.31/C.31__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.31 — Modularity and Reusable Structure Characteristics"
  - "C.31:1 — Problem frame"
line_start: 87095
line_end: 87129
dependencies:
  - "A.10"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.6.M"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.ASV"
  - "C.31"
  - "C.31.ASAP"
  - "C.31.IA"
  - "C.31.RSA"
  - "C.32"
  - "C.32.P2S"
  - "G.5"
keywords:
  - "ModularityVectorLite"
  - "bespoke residue"
  - "cohesion"
  - "coupling"
  - "evidence reuse"
  - "interface variation"
  - "modularity characteristics"
  - "reusable-structure characteristics"
  - "substitutability"
---

### C.31:1 - Problem frame

Use this pattern when modularity or reusable-structure language is doing work in an architecture discussion and the practitioner needs to know which few characteristics matter, what they explain, which changes might help, and whether any measurement or comparison is admissible.

**Which decisions can I leave to separate designers?** Start with a change that one designer might want to make. Follow its effect to what others will have to supply. Find which choices they each need to make for themselves and what the parts must do together. Look especially at decisions that are still open or have already changed. Trace who can propose a different division of the work (§4.1.1). A [combination that defeats that function](https://fpf.tools/C.31:4.1.1) can reveal a missing interface or force a common decision. Section 4.1 gives the optional `ModularityVectorLite` form.

For a problem in service, locate a step where work stops, waits or has to be repeated. Compare what that step needs with what each supplier provides. If a dependence on another part could explain the problem, try changing that dependence (§4.1). A difference in what you would need to check, change or do again suggests a characteristic worth investigating. A local indicator with its limits can suffice for a report.

Claim-use boundary: before relying on a characteristic for comparison, causal explanation, assurance, selection or another further use, establish the grounds required by that claim. Making a qualified local account available to an audience preserves its limits; publication alone does not turn it into a measurement or a selection result. Add only the information on which the receiving use depends.

What goes wrong if C.31 is missed:

- "modular" becomes a binary label;
- a single modularity score hides incompatible characteristics;
- interface publication is confused with substitutability;
- internal cohesion is improved while evidence reuse gets worse;
- bespoke residue moves from templates into work or assurance; and
- complexity language becomes a commensurable score without a declared characteristic, scale, measurement basis, comparison basis, or admissible-use boundary.

What C.31 buys in practice: the practitioner can choose the modularity characteristic that matters, identify a warranted repair, and determine what further measurement, evidence, causal, scale, selection or accounting grounds the intended use requires.

For a question limited to one of the following, use the indicated pattern instead of C.31:

| Question | Pattern |
| --- | --- |
| Source-label recovery | `C.30.STRAT` |
| Module-interface relation repair | `A.6.M` |
| Reusable-structure accounting | `C.31.RSA` |
| General measurement admissibility | `C.16` |
| Quality-family claim | `C.25` |
| Architecture scale-preference claim | `C.31.ASAP` |
| Mathematical-lens use | `C.29` |
| Candidate architecture synthesis | `C.32` |
| Selection | `G.5` for selected-set result declaration; `C.11` for local choice |

