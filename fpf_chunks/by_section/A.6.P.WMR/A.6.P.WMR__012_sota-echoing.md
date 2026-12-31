---
chunk_kind: "child"
pattern_id: "A.6.P.WMR"
pattern_title: "Relation Recovery for Method and Work Claims"
section_id: "A.6.P.WMR:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.P.WMR/A.6.P.WMR__012_sota-echoing.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.6.P.WMR — Relation Recovery for Method and Work Claims"
  - "A.6.P.WMR:11 — SoTA-Echoing"
line_start: 25944
line_end: 25961
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.15.1-A.15.3"
  - "A.15.2"
  - "A.15.3"
  - "A.15.9"
  - "A.15.PROD"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.6.1"
  - "A.6.P"
  - "A.6.RCD"
  - "C.2.P"
  - "E.10"
  - "E.10.ARCH"
  - "E.18.1"
  - "F.18"
keywords:
---

### A.6.P.WMR:11 - SoTA-Echoing

These sources answer different practice questions. Provenance, metrology, and project-planning vocabularies expose useful distinctions and recurrent compression risks; none admits an FPF kind, makes a work or participant relation obtain, or replaces the three-question ordinary recovery and its two conditional assurance questions.

The three-question ordinary recovery, two conditional assurance questions, and four-exit architecture are an FPF-scoped synthesis hypothesis for one claim whose exact thing is known while its work or method boundary relation or one material claim distinction remains hidden. The cited traditions neither establish that architecture nor authorize it outside this boundary. The synthesis reopens if repeated subject practice yields a stable direct governor that replaces a branch, or if a trigger case cannot close through one of the four exits without new ontology. Section 4.8 uses action names in planning and in inherited IDEF0 and IDEF3 descriptions as clues to interpretation. Where usage conflicts with an established identification, follow the governing subject rule and reconsider the clue.

| Source and contribution | Adopted or adapted move in A.6.P.WMR | Rejected overread and practical effect |
| --- | --- | --- |
| W3C [PROV-DM §§5.2–5.3](https://www.w3.org/TR/prov-dm/) and [PROV Constraints, inference 13](https://www.w3.org/TR/prov-constraints/#attribution-inference) | Within PROV, attribution entails a generating activity associated with the agent. Look for that activity. For a claim of derivation, establish how the input contributed to the result (§§4.3, 5.2). | Association leaves the agent's particular action open. Usage and generation alone leave derivation open. Check the Work and entity inception separately (§§4.7, 5.7). |
| OpenLineage [job and run lineage](https://openlineage.io/docs/spec/facets/job-facets/lineage/) and [column lineage](https://openlineage.io/docs/1.53.0/spec/facets/dataset-facets/column_lineage_facet/) | Distinguish declared dependencies from observations of a run. Follow direct value dependencies and indirect ones through filtering (§§4.3, 5.2). | Check what the implementation records. In Databricks [a rollback can leave the trace intact](https://docs.databricks.com/aws/en/transactions/) and [some reads and writes leave no entry in the lineage tables](https://docs.databricks.com/aws/en/admin/system-tables/lineage). |
| JCGM [VIM 2.9](https://jcgm.bipm.org/vim/en/2.9.html) and [JCGM 106 §8.3.2](https://www.bipm.org/documents/20126/2071204/JCGM_106_2012_E.pdf/fe9537d2-e7d7-e146-5abb-2649c3450b25?download=true#page=30) | Retain the measurand, attributed values and relevant information including uncertainty. Guarded acceptance can move the acceptance limit inside the tolerance limit (§§4.7, 5.1). | Keep the indication, measurement result, diagnosis, verdict and subsequent effect separate. See [PTB, DKD-E 7-2 §4.4](https://oar.ptb.de/files/download/681c53d853218de84f08e8f8#page=19) for how a digital calibration certificate can identify a decision rule and its source. The margin in §5.1 is stipulated. |
| Project Management Institute, [*PMI Lexicon of Project Management Terms*, version 5.0](https://www.pmi.org/-/media/pmi/documents/registered/pdf/pmbok-standards/pmi-lexicon-pm-terms.pdf), January 2026. Planning and work-name vocabulary comparator. | **Adapt.** The Lexicon's distinct activity, WBS, work-package, output, result, and deliverable terms expose the metonymy repaired in 4.8 and the machining, Car 42, and authoring cases. The plan element remains plan content even after performance. Establish Work under A.15.1. | A named plan element, scheduled activity, expected deliverable, output, or result proves no dated Work occurrence admitted under `U.Work`, enacted method, actual participant, production, delivery, acceptance, or downstream effect. The source vocabulary is not FPF ontology. |
| PeopleCert, [*PRINCE2 Project Management Foundation (Version 7)*](https://www.peoplecert.org/browse-certifications/project-programme-and-portfolio-management/PRINCE2-2/prince2-7-foundation-3579), official public Foundation certification/product page. Broad-practice comparator only. | **Bounded reference only.** The page establishes the public Version 7 offering and describes seven recurring project-management practices. It does not expose the detailed product, product-description, activity, or Work Package distinctions, so A.6.P.WMR does not attribute section 4.8's morphology or work-name rule to this page. | Neither Version 7 status nor broad practice language makes any planning entity, activity, Work Package, performed work, production, delivery, acceptance, or receiving-use claim obtain. An exact official locus is required before detailed product-planning distinctions can become load-bearing source evidence. |

For a practitioner encountering one of these standard vocabularies, the action is the same: preserve its bounded provenance, measurement, or planning meaning, then ask what thing is named, relative to what object, and what direct verb or stop is justified. Open the two assurance questions only when a material ambiguity or receiving use needs them. The standard term is evidence about likely interpretation, not the direct relation's governor.

Reconsider the affected use when a source changes what its terms denote, which events it records or how it relates evidence to a verdict. Check the relevant practice before using a planning term to make a more specific claim (§4.8).

