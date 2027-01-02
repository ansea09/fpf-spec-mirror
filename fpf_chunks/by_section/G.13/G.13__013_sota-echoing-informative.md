---
chunk_kind: "child"
pattern_id: "G.13"
pattern_title: "External Interop Hooks for SoTA Discipline Packs (conceptual)"
section_id: "G.13:12"
section_title: "SoTA-Echoing (informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/G.13/G.13__013_sota-echoing-informative.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "G.13 — External Interop Hooks for SoTA Discipline Packs (conceptual)"
  - "G.13:12 — SoTA-Echoing (informative)"
line_start: 164819
line_end: 164830
dependencies:
  - "A.18"
  - "A.19"
  - "E.10"
  - "E.18"
  - "E.5.2"
  - "F.17"
  - "F.18"
  - "G.0"
  - "G.12"
  - "G.13"
  - "G.2"
  - "G.7"
  - "G.8"
  - "G.9"
  - "G.Core"
keywords:
  - "CHR-typed SoS features"
  - "ClaimMapperCard@Context"
  - "ExternalIndexCard@Context"
  - "InteropSurface@Context"
  - "RSCRTriggerKindId"
  - "UTS twins"
  - "claim mapper"
  - "edition pins"
  - "embedding spec"
  - "external index"
  - "interop"
  - "mapping policy"
  - "plane map"
  - "telemetry pin"
---

### G.13:12 - SoTA-Echoing (informative)

* **Scholarly claim graphs & open indexes.** Research knowledge graphs and scholarly indexes can supply claim representations and concept taxonomies as mapping inputs. Treat these as *sources* registered via `ExternalIndexCard`, not as governing patterns.

* **Neural representations for scientific text.** Scientific encoders, such as SciBERT-class and citation-aware SPECTER-class representations, are candidates for alignment heuristics whose suitability must be established for the receiving question. [Singh et al., SciRepEval](https://aclanthology.org/2023.emnlp-main.338/) compared scientific document representations across task formats. Qualify a match for the task it must support. For an inference from a paper, inspect the relevant evidence. [Ho et al., SciClaimEval, §3.3](https://aclanthology.org/2026.lrec-1.864.pdf#page=4) varied the evidence associated with a fixed claim. For a specified procedure, follow the comparison into its decision rule (§5.2). For a claim about actual behaviour, look first for comparable runs. As a separate exercise, make a copy of a table in which the claim depends on one comparison. Exchange the two values under the same headings and units. Check that the claim now calls for a different judgement. Derive both verdicts. If observed sensitivity is still at issue, compare the procedure’s answers and the evidence it used. A change alone need not follow the right comparison. For unaided extraction, use runs with the whole paper and the task, without marking either passage. Check what the task and earlier examples already identify. Which claim and evidence does the procedure locate? Which parts did it have to find for itself? To learn how often it finds relevant papers, examine retrieval separately. In FPF terms, the encoders belong behind `ScaleEmbeddingSpec` + pinned editions/policies (see `G.13:Ext.EmbeddingBasedAlignment`).

* **Schema matching and entity resolution.** Candidate approaches include deep entity matching, contrastive representation alignment and graph alignment. Select a mapping procedure for the stated relation and evidence, then record its use and limitations through the applicable extension.

* **Systematic-review reporting.** PRISMA-style records make source selection and exclusions inspectable. They can supply provenance and coverage inputs; G.2 still judges coverage for the receiving question. Preserve source editions and windows when consuming those records.

* **QD / Illumination and OEE declared set results.** When a QD or OEE use consumes an external taxonomy or environment corpus, expose its edition and mapping basis. Coverage and regret remain telemetry unless the applicable governing rule explicitly promotes them into the decision criteria.

