---
chunk_kind: "child"
pattern_id: "C.30.ASV"
pattern_title: "Architecture Structural View Adequacy (ASV)"
section_id: "C.30.ASV:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.ASV/C.30.ASV__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.30.ASV — Architecture Structural View Adequacy (ASV)"
  - "C.30.ASV:1 — Problem frame"
line_start: 84916
line_end: 84935
dependencies:
  - "A.1"
  - "A.10"
  - "A.15"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.6.3"
  - "A.6.F"
  - "A.6.M"
  - "A.7"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.2.1"
  - "C.2.P"
  - "C.25"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.P"
  - "C.30.TFS-REL"
  - "C.32"
  - "C.32.ADA"
  - "C.32.ADR"
  - "C.32.P2S"
  - "C.32.PAD"
  - "C.33"
  - "C.34"
  - "C.35"
  - "E.10"
  - "E.10.D2"
  - "E.17.0"
  - "E.17.1"
  - "E.17.2"
  - "E.18"
  - "E.24.PUB"
  - "F.18"
  - "G.6"
keywords:
  - "ASV"
  - "architecture structural view"
  - "correspondence"
  - "hidden and lost structure"
  - "source return"
  - "structure kind"
  - "viewpoint conformance"
---

### C.30.ASV:1 - Problem frame

Use this pattern to decide what a structural description must distinguish for an architecture decision, or to establish whether a description of one selected architecture-relevant `U.Structure` is a `U.View` under a particular viewpoint.

Try the work the audience would do with the description. Follow a result they need back to an operation and to the connections it uses. Match these to what the description shows. This gives you structures to examine (§4.2). Name the described holon or `ArchitectureRelation` when known. A question about information lost in a diagram can end with the consequential omission. A grounded dependency map can answer an architecture question even if its author is unknown. To assess a designer’s own work, recover which relations were supplied by the brief or the extraction tool and which the designer selected, discovered or justified. To establish that the description conforms to a particular viewpoint, apply its coverage and omission rules under §4.1 and report the outcome.

An adequate sentence can identify the missing relation and the inquiry that could settle it ([§5.3](https://fpf.tools/C.30.ASV:5.3)). Retain, compare or pass on that sentence. Use `ArchitectureStructureKindTriage@Project` when its fields help that work.

**What change of arrangement could change the answer or its grounds?** Follow the effect through the structures involved (§§4.2–4.3). A module view may locate the component to isolate. To check continuity of supply, compare what can reach the user through the remaining paths and reserves with demand throughout isolation. Include the time to switch. Stop when the remaining uncertainty cannot affect the answer, or name the missing relation and limit the use. Keep one sentence or use the fields in §4.3.

Identify the selected structure through A.22. Start with `C.30` for the architecture relation or claim. Use C.30.ASV to decide what a structural description must show for that use, to check what it supports or to test conformance to a viewpoint in its own right. Claim `ArchitectureStructuralView` only when the description episteme passes E.17.0 conformance to the viewpoint. Use the fuller record when its organized fields help the intended action, correspondence, source return, comparison or other use; adequate existing wording remains sufficient.

What goes wrong if C.30.ASV is missed: one favored diagram, module view, TEVB viewpoint, generated relation graph, control sketch, or neural-network block diagram is treated as the architecture, selected structure, `U.View`, or proof without naming the description episteme, selected structure kind, viewpoint-conformance occurrence, hidden or lost structure, correspondence, and next architecture use.

Follow a proposed change through the connections the description shows. If a hidden difference could change the answer, find what else to inspect (§§4.7–4.8). Distinguish description identity, selected structure and structure kind, viewpoint conformance, representation, and publication before relying on a view. Construction history, hidden or lost structure, correspondence, source return, and admissible use remain separately inspectable.

Do not use C.30.ASV when the question is only about a general architecture claim, subject-side `ArchitectureRelation`, structure as such, selected transformation-flow relation, mathematical graph description, transformation-flow path relation, or crossing relation. Use `C.30`, `A.22`, `E.18`, `E.18.2`, `C.29`, or `C.30.TFS-REL` as appropriate. If the view is used for another claim, use the pattern for that claim and keep C.30.ASV only for the view portion.

If the issue under repair is still whether *view*, *architecture view*, *architecture structural view*, *diagram*, *model*, *graph*, *layer*, or *functional architecture* names a structural description, a `U.View`, an architecture description, a representation, a publication occurrence, a publication form, a source relation, or another claim or relation named by value, use `C.30.P` first. Apply C.30.ASV only after the architecture structural-view claim or non-ASV claim named by value is recoverable.

