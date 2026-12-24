---
chunk_kind: "child"
pattern_id: "C.30.ASV"
pattern_title: "Architecture Structural View Adequacy (ASV)"
section_id: "C.30.ASV:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.ASV/C.30.ASV__006_archetypal-grounding.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "C.30.ASV — Architecture Structural View Adequacy (ASV)"
  - "C.30.ASV:5 — Archetypal Grounding"
line_start: 79301
line_end: 79310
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

### C.30.ASV:5 - Archetypal Grounding

| Tell-Show-Show row | Grounding |
| --- | --- |
| Tell | A practitioner looks at an architecture "view" and asks whether it is functional, flow, control, module-interface, information or data, placement, scale, work, evidence, or declared logical structure. C.30.ASV turns that question into structure-kind triage or a full description-plus-conformance record. |
| Show: `U.System` | A plant, vehicle, software system, product platform, AI-agent system, or neural-network model can require several structural descriptions over the same subject-side architecture. A maintenance engineer treats the pump as a replaceable module when asking which connections to undo. To determine whether water still reaches the user after isolation, she checks supply throughout isolation, including the switch to an alternative source or reserve. |
| Show: `U.Episteme` | To decide whether a dependency diagram serves as a structural view, recover the description it expresses. Is one selected structure its EntityOfConcern under the applicable scheme (C.2.1)? Identify the structure kind (§4.1). Check which dependencies the viewpoint requires and apply E.17.0. If the drawing expresses a separate overview, establish its correspondence to the view. Recover any omitted dependency needed for the decision before relying on it (§4.7). |

The Method case in §4.5a shows a different use: composition, result acceptance, method development and performer placement answer different change questions. The practitioner chooses the needed structures before drawing their representations.

