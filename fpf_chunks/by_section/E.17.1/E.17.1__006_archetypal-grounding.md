---
chunk_kind: "child"
pattern_id: "E.17.1"
pattern_title: "Viewpoint Bundle Library - Reusable Viewpoint Reference Bundles"
section_id: "E.17.1:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.1/E.17.1__006_archetypal-grounding.md"
commit_sha: "9c74e95a15bf8619eb75c05ceeaf1ebd1f13cd49"
heading_path:
  - "E.17.1 — Viewpoint Bundle Library - Reusable Viewpoint Reference Bundles"
  - "E.17.1:5 — Archetypal Grounding"
line_start: 117098
line_end: 117112
dependencies:
  - "A.16.0"
  - "A.22"
  - "A.6.2-A.6.4"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "A.7"
  - "C.13"
  - "C.2.1"
  - "C.2.2a"
  - "C.29"
  - "E.10"
  - "E.17"
  - "E.17.0"
  - "E.17.2"
  - "E.18"
  - "E.24.PUB"
  - "E.7"
  - "F.9"
  - "F.9.1"
keywords:
---

### E.17.1:5 - Archetypal Grounding


In FPF, an author can instruct a project to use an already defined viewpoint family without confusing that family with the views or publication faces the project uses later.

**System description: hypothetical template instance.** E.17.2 can guide one project to bind local references `r_functional`, `r_procedural`, `r_allocation`, and `r_module` to project P editions inside one constituted catalogue L. Until those bindings and their resolution under `R_L` exist, these names are variables and no reusable TEVB family value is present.

**Governance account: hypothetical family shape.** A project could bind local references for risk, control, compliance, and operations viewpoints in one catalogue declaration. The labels alone are not references or P editions. This example becomes reusable only after that project supplies complete `<G_L, K_L, R_L>`, bindings, and one ordinary family designator.

**Example of importing an existing family in a different field.** Now consider equipment maintenance. Two writers need the same rules for describing a skid. Can the second writer recover the viewpoints the first one used? The first writer cites the admitted catalogue edition S2, the family `S2-Maintenance` and the member reference used for each account. The second writer retrieves that declaration in S2. Under its resolution rule, the reference for the parts account identifies the viewpoint edition for identifying equipment. The reference for the connections account identifies the edition for tracing service connections. Both apply to this kind of equipment. The second writer can import both references and use each for the corresponding account.

A neighbouring plant uses the same headings, but its connections viewpoint covers electrical feeds only. Copying the headings would leave the rest of the service connections unspecified.

**What to reuse.** To request the same family again, recover the catalogue edition and the family declaration. Resolve the references you need under that edition’s rule. To repeat the choice for a particular account, establish which member was selected. Check the resulting account against that viewpoint separately.

