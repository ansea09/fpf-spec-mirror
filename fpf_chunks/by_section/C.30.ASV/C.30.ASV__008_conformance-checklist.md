---
chunk_kind: "child"
pattern_id: "C.30.ASV"
pattern_title: "Architecture Structural View Adequacy (ASV)"
section_id: "C.30.ASV:7"
section_title: "Conformance Checklist"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.ASV/C.30.ASV__008_conformance-checklist.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.30.ASV — Architecture Structural View Adequacy (ASV)"
  - "C.30.ASV:7 — Conformance Checklist"
line_start: 85764
line_end: 85783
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

### C.30.ASV:7 - Conformance Checklist

| ID | Requirement | Failed-check repair |
| --- | --- | --- |
| **CC-ASV-1 Structure target.** | Every architecture structural view has one selected `U.Structure` as its C.2.1 EntityOfConcern. | Name and constitute the selected structure under A.22, or keep the inspected episteme or publication as an architecture question input that does not yet claim to be a structural view. |
| **CC-ASV-2 Structure kind.** | Every architecture structural view names `structureKindRef`. | Identify the structure kind in ordinary wording or `ArchitectureStructureKindTriage@Project`; if no structure-kind claim is needed, keep the text as ordinary prose or a source note. |
| **CC-ASV-3 Episteme identity and subject trace.** | The view preserves one claim graph, one selected-structure EntityOfConcern, effective `ReferenceScheme`, and the subject trace to the holon and any obtaining `ArchitectureRelation`; optional architecture claim, ClaimScope, empirical grounding, and model-use structure remain separate. | Restore the episteme identity and subject trace, or identify a new description before relying on it; do not derive identity from an architecture-claim field or context bundle. |
| **CC-ASV-4 Viewpoint conformance.** | The candidate episteme and viewpoint episteme satisfy the fixed five-part E.17.0 predicate, and `viewpointConformanceRelationRef` names the participant-determined obtaining occurrence. A bundle or viewpoint label is only discovery support. | Apply E.17.0. If the predicate does not obtain, keep a structural description or triage result and do not call it `U.View`. |
| **CC-ASV-5 Lost structure.** | The view makes any hidden or lost structure relevant to its intended use recoverable. A use with no relevant omission needs no invented loss. | Identify the loss and recover what the decision requires, or limit use to what remains warranted (§4.7). |
| **CC-ASV-6 Correspondence.** | Cross-view use rests on a warranted correspondence claim or independently established obtaining relation. Ordinary prose can state that claim; shared packaging or graph adjacency alone cannot supply its basis. | Add a correspondence claim or direct relation, or stop at a single-view statement without a cross-view consistency claim. |
| **CC-ASV-7 No representation or publication collapse.** | A diagram, model, table, dashboard, generated relation graph, ADR, publication occurrence, form, or carrier is kept separate from the view episteme and selected structure. | Identify the description and any representation or publication objects needed by the use. Use C.29 when a mathematical representation or transfer needs its construction; use E.24.PUB for the publication occurrence, form and carrier. Claim `U.View` only when E.17.0 conformance obtains. |
| **CC-ASV-8 No single-view architecture.** | If a decision uses an architecture view, it names the affected structures and views, not only one favored diagram. | Follow the proposed decision through those structures. Check whether the views support the conclusion together (§4.8). Add the references needed or limit the decision to what the view supports. |
| **CC-ASV-9 No proof overread.** | The view does not stand in for empirical grounding, evidence, safety proof, causal proof, gate decision, or work record; each such claim needs the basis required by its pattern. | Use `EpistemeEmpiricalGroundingRelation` for grounding, `A.10` for bounded source-to-use reliance, `G.6` for citable provenance paths, `B.3` only for named assurance, `A.20` for internal-constraint validity, `A.21` for gate decisions, `C.28` for causal support, and the applicable safety or Work pattern for its result; mark an unsupported claim as such. Do not add more ASV fields as a substitute. |
| **CC-ASV-10 Relation or correspondence record named by value.** | Every cross-reference names the kind, claim, relation, or record: selected structure, structure kind, viewpoint, conformance occurrence, correspondence claim or relation, allocation record, bridge record, evidence relation, publication relation when publication is at issue, interface specification, or applicable record kind named by value. | Replace the ambiguous reference with the object that carries the claim, or split the sentence into separate objects. |
| **CC-ASV-11 Source return.** | When compression, extraction, coarsening, evidence reuse, publication, or many-to-many allocation hides distinctions on which the intended use relies, `SourceReturnCondition` is present. | State when to return and resolve the distinction in time for the affected use. Otherwise narrow that use. |
| **CC-ASV-12 Architecture-name recovery.** | When `<X>Architecture` carries a technical claim, its selected structure, structure kind, relation or claim must be recoverable. | Repair the phrase in ordinary wording or a triage note if needed. Keep an already clear name or ordinary prose; word shape alone supplies no ontology. |
| **CC-ASV-13 Useful action.** | The repair leaves an admissible architecture move: inspect, split, relate, downgrade, generate candidates, state a structural description or view, add correspondence, add source return, use the applicable pattern, or stop. | Try that move on the original question (§4.8). State what it can establish and what remains open. If none is warranted, classify the phrase as reduced-use cue, quote-only wording, blocked transfer, or incomplete rewrite. |

For a Method-architecture use, check that the selected questions in §4.5a recover the affected Method, its relations and the consequence of a changed condition. A calculation and a domain claim used to extend its application retain their separate premises and limits; state which uses must be reconsidered if either loses its basis. Keep allocation and Work facts under their own rules. When orientation carries a claim, apply A.22:4.3a to its named structure and representation convention.

