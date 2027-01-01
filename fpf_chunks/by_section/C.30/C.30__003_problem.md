---
chunk_kind: "child"
pattern_id: "C.30"
pattern_title: "Architecture and Selected-Structure Adequacy"
section_id: "C.30:2"
section_title: "Problem"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30/C.30__003_problem.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.30 — Architecture and Selected-Structure Adequacy"
  - "C.30:2 — Problem"
line_start: 82555
line_end: 82577
dependencies:
  - "A.1"
  - "A.10"
  - "A.15"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.6.3"
  - "A.6.F"
  - "A.6.P"
  - "A.7"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.2.P"
  - "C.25"
  - "C.28"
  - "C.29"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.P"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.32"
  - "C.32.ADA"
  - "C.32.ADR"
  - "C.32.CONWAY"
  - "C.32.MLAO"
  - "C.32.P2S"
  - "C.32.PAD"
  - "C.33"
  - "C.34"
  - "C.35"
  - "E.10"
  - "E.10.D2"
  - "E.17"
  - "E.17.0"
  - "E.17.1"
  - "E.17.2"
  - "E.18"
  - "E.24.PUB"
  - "F.18"
  - "G.5"
  - "G.6"
keywords:
  - "ArchitectureClaim"
  - "ArchitectureOf@Context"
  - "ArchitectureRelation"
  - "actual and candidate architecture"
  - "architecture question"
  - "grounded architecture"
  - "next architecture move"
  - "selected structure"
---

### C.30:2 - Problem

Engineering teams use "architecture" for several different things:

- the selected structure of a holon;
- a diagram, model, table, dashboard, generated relation graph, or document;
- a module layout;
- a selected transformation-flow structure, flow description, or mathematical graph description;
- a functional, control, information, deployment, logical, or physical structure view;
- an ADR-like publication;
- a project-side claim defined or tested by another FPF pattern.

These uses are all useful in ordinary engineering speech, but they cannot carry the same FPF claim. The core distinction is the one used across FPF: actual subject-relation occurrences; the A.22 structure selected from them; the `ArchitectureRelation` that may obtain between that structure and one holon; a C.2.1 claim about the holon, relation, or structure; the Description episteme or view; the representation and publication objects; and any project decision about changing architecture are different objects.

**Start with the work behind the names.** If you have a diagram, take one link. Read its legend or check the convention against a documented connection. If you have only a difficulty with the work, find where the job stalled or the outcome fell short. Trace what was needed there and how it could have been supplied. For a proposed service with no attempt yet, start from what it must provide. If the diagram or the work suggests an exchange, look for what the parties send, receive and use. For a proposal, try arranging that exchange. For a claim about existing work, first derive what the established configuration and evidence imply (§4.1). If the question remains open, what record or observation could distinguish the arrangements? The four questions below can then remind you which claims you can make.

1. Are we recovering an actual architecture relation, considering a candidate structure, or only reading a representation?
2. For an actual architecture claim, which subject relations obtain and which A.22 structure is selected from them?
3. Which structure kind is in view—function, flow, control, module, Work, system-role-kind or assignment, enactor, information, data, placement, deployment, scale, or a declared logical structure—and which adjacent interface, evidence, or assurance relations matter?
4. How is the inspected material being used: as claim content, description, view, representation, publication form, decision, source relation, or mathematical lens?

Compare what the recipient could do on the strength of the diagram with what the work requires. A module diagram may omit a control or flow relation that changes the next action. Conversely, a candidate statement may settle the question before an actual relation or full description is available.

