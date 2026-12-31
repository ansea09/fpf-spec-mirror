---
chunk_kind: "child"
pattern_id: "E.4.DPF.DA"
pattern_title: "Evaluate a DPF or LPF Package for Its Declared Use (Package-Adequacy CharacteristicSpace)"
section_id: "E.4.DPF.DA:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/E.4.DPF.DA/E.4.DPF.DA__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "E.4.DPF.DA — Evaluate a DPF or LPF Package for Its Declared Use (Package-Adequacy CharacteristicSpace)"
  - "E.4.DPF.DA:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 119571
line_end: 119593
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.19.ECS"
  - "A.2.1"
  - "A.2.6"
  - "A.22"
  - "A.22.CGUS"
  - "A.3.1"
  - "A.3.2"
  - "A.6.1"
  - "B.1.5"
  - "C.2.1"
  - "C.30.AD"
  - "C.32.MWA"
  - "C.33"
  - "C.34"
  - "C.35"
  - "E.10"
  - "E.11"
  - "E.11.PFP"
  - "E.17"
  - "E.19"
  - "E.2.DA"
  - "E.21"
  - "E.22"
  - "E.23"
  - "E.23.CDI"
  - "E.24.PUB"
  - "E.4"
  - "E.4.DPF"
  - "E.4.PFAD"
  - "E.4.PFIP"
  - "E.4.PFR"
  - "F.18"
  - "F.19"
  - "F.6"
  - "G.11"
  - "G.2"
  - "U.Method"
keywords:
---

### E.4.DPF.DA:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | What fails | Repair |
| --- | --- | --- |
| `E.2.DA` as DPF review | The package is judged against whole-FPF Pillars and domain adequacy is blurred. | Use `E.4.DPF.DA`; invoke `E.2.DA` only for effects on, or claims about, FPF-level Pillar adequacy. |
| `E.21` averaging | Strong individual pattern scores hide weak package architecture. | Evaluate package coordinates directly; use `E.21` only as evidence. |
| Source bibliography as adequacy | Sources are listed but do not change the package. | Recover the useful contribution through the smallest sufficient source route in `E.4.DPF:4`, using `G.2` only when the broad, refreshable CG-Frame pack is needed. Carry adopted and rejected payload into pattern moves and boundaries. |
| Copied synthesis as assurance | The evaluation treats completion of `C.32.MWA` or `E.23.CDI` as evidence for the entire package. | Use each result where it supports a named coordinate. For `D12`, recover the field practice and establish that the package preserves the relations needed to address it. |
| Publication-form pass as semantic adequacy | `PFM12` passes, so the package is called an adequate DPF without field-coverage evidence. | Keep form conformance as form evidence and judge `D12` independently. |
| Duplicate first-entry charge | One ToC, Readme, architectural-reference, or practical-entry defect is counted under both `PFM1` and `PFM12`, lowering the same coordinate twice without a second repair. | Keep practitioner entry and navigation in `PFM1`; keep only incremental common-form and edition-projection agreement in `PFM12`; record the shared observation and repair once. |
| Publication carrier as package proof | The carrier is readable but relation, edition, source, and refresh structures are unrecoverable. | Add `E.4.PFAD`, `E.4.PFR`, source-use, quality, and refresh loci; keep the published artifact as carrier. |
| Invisible carrier structure-account | The carrier never tells what domain or local structure it selected, coarsened, abstracted, or omitted for the intended reader, so readers mistake the package for the domain itself or cannot judge coverage. | Explain the carrier's selected structure and loss in the architectural reference, with appropriate Readme, ToC, skill-entry or access returns to it and to fuller sources, then rerun `PFM11`. |
| Skill, route, or returned artifact as package proof | The package is callable, so a skill bundle, endpoint, route, or response is treated as proof of the framework edition, source, quality, or currentness. | Identify a skill-pack, index, or response artifact under its physical or digital domain and establish that its actual state or realization yields the selected expression. Treat the service, endpoint, retrieval, search, or assistant integration as an access route. Keep actual access or use separate. Evaluate the framework edition and patterns through `E.4.DPF.DA` and `E.21`. Use a record under `E.4.PFR` only when a named maintenance task needs a stable representation of the relation. |
| Skeleton patterns as package proof | The package has pattern headings and canonical sections, but the bodies do not teach a working reader what to do, how to judge boundaries, or how source payload changes action. | Keep useful material as a seed. Develop each body through `E.8` and `E.21` before public or reliance-bearing use. |
| Ontology or conversation package as DPF | The package explains terms, roles, or ways to talk about the domain, but it does not help the intended practitioner resolve typical domain problems with SoTA moves. | Reassess `D7` and `D11` separately. Keep the ontology or conversation guide as support material and add problem frames, solution moves, grounding in those decisions under E.7, and anti-pattern repairs. |
| Example inventory as coverage | A Readme lists many topics and the count is treated as proof that the framework serves its field. | Choose entries for the reader’s questions, correct a plausible coverage misunderstanding where it would change use (PFM1a), and judge actual field coverage under `D12` through the pattern network, external results, representative use, and omissions. |
| Map hoarding | Huge maps appear before patterns and no work trigger leads to them. | Move maps after pattern bodies or make pattern relations and low-value repairs route to them. |
| Reverse dependency leak | FPF Core or the main monolith starts citing a DPF as required authority. | Move the claim into a Core amendment if it belongs in Core; otherwise keep the dependency one-directional from DPF to Core. |
| Process-state leakage | The package carrier includes `draft`, `DRR`, handoff, ledger, review, admission, or helper-state residue as package content. | Remove process state from package carriers and keep only durable user-facing package content, relation records, source-use boundaries, and refresh routes. |
| Seed promotion | A fast prompt result is treated as public DPF. | Keep incomplete assessments as material. Identify missing grounds, improve through `E.23` and assign `seedOnly` only on the evidence under §4.5. |
| Citation-driven `5` | Values rise because more sources, review proof, or maps were added. | Raise values only when action, source grounding, use of the applicable patterns, adoption, or refresh improves. |
| Evaluation table as Method, Work, result, or admission | Coordinate order or a filled table is treated as the evaluation Method, performed assessment, aggregate result episteme, favorable status use, or admission. | Recover the semantic Method and keep an ordinary judgement outside Work admission. Cite an exact A.6.1 application only when the assessment uses an operation declared by a separately admitted Mechanism and the receiving claim depends on its bindings; Work admission does not create it. When dated assessment `U.Work` is asserted, establish the occurrence and its actual contributors under A.15.1 and A.13. For separate assessments, explain what their results establish together. For precise assignment-bound attribution, give the link for the particular performer, Work and obtaining assignment under F.6. Preserve independently admitted assessment Work when only that link is unresolved. Then recover the coordinate claims, aggregate C.2.1 result, and any separate F.10 or E.19 receiving use. |

