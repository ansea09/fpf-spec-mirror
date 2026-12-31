---
chunk_kind: "child"
pattern_id: "C.30"
pattern_title: "Architecture and Selected-Structure Adequacy"
section_id: "C.30:6"
section_title: "Bias-Annotation"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30/C.30__007_bias-annotation.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.30 — Architecture and Selected-Structure Adequacy"
  - "C.30:6 — Bias-Annotation"
line_start: 82618
line_end: 82631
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

### C.30:6 - Bias-Annotation

Lenses: **Arch**, **Onto**, **Epist**, **Prag**, **Did**, **Gov**. Scope: the organization of a holon, proposed changes and the descriptions used to examine them.

| Bias risk | Mitigation |
| --- | --- |
| Module-diagram bias | Keep module structure and interface relation as one structure family among several; use `C.30.ASV` and the module-and-interface repair pattern when a module or interface claim is being made. |
| Tool-model bias | Treat notation, tool model, generated relation graph, diagram, and dashboard as description, specification-use, or publication forms unless a direct relation gives the source material a more specific use. |
| Check-only bias | Use the findings to explain the organization, trace a proposed change or identify the next useful action and its grounds, as the question requires (§4.10). Ordinary prose can suffice. |
| Assurance or gate bias | Architecture descriptions do not certify safety, evidence sufficiency, release, or gate passage; use the applicable pattern for each such claim. |
| Didactic-thinning risk | Follow the dependency to the result the practitioner needs (§4.5). Could arrangements that look alike require different findings, grounds or choices? If any suitable action will do, [find one the practitioner can justify across all arrangements still possible when choosing](https://fpf.tools/A.22:1) or show where each action fails. Stop when the explanation supports that use. |

Use the following checklist for the architecture claim or action being considered. Its conditions may already be established in the working account; completing a separate form adds no missing relation or argument.

