---
chunk_kind: "child"
pattern_id: "C.30.TFS-REL"
pattern_title: "Use Transformation-Flow Structures and Networks in Architecture"
section_id: "C.30.TFS-REL:7"
section_title: "Conformance Checklist"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.TFS-REL/C.30.TFS-REL__008_conformance-checklist.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.30.TFS-REL — Use Transformation-Flow Structures and Networks in Architecture"
  - "C.30.TFS-REL:7 — Conformance Checklist"
line_start: 86047
line_end: 86065
dependencies:
  - "A.10"
  - "A.15"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.3.4"
  - "A.6.F"
  - "A.7"
  - "B.3"
  - "C.16"
  - "C.2.P"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.32"
  - "C.32.CONWAY"
  - "E.10"
  - "E.17.0"
  - "E.18"
  - "E.18.2"
  - "E.18.3"
  - "E.18.NET"
  - "E.24.PUB"
  - "F.18"
keywords:
  - "ArchitectureTransformationFlowStructureRelation"
  - "TFS"
  - "architecture use"
  - "crossing"
  - "flow valuation"
  - "functional view"
  - "path"
  - "transformation-flow structure"
  - "transformation-flow structure network"
---

### C.30.TFS-REL:7 - Conformance Checklist

| ID | Requirement | Failed-check repair |
| --- | --- | --- |
| **CC-C30TFR-1 Flow-structure object.** | The record names the E.18 TFS, E.18.NET network, path, slice, crossing, or flow valuation object it uses. | Add the E.18 or E.18.NET reference named by value, or use C.30 or C.30.ASV without this record. |
| **CC-C30TFR-2 Architecture locus.** | The record names an actual `ArchitectureRelation`, selected architecture structure, `ArchitectureStructuralView` or `ArchitectureDescription` episteme, or bounded `ArchitectureClaim`. | Add the architecture relation/structure/episteme/claim as the selected use requires; otherwise keep the TFS or network claim with E.18 or E.18.NET, the mathematical-description claim with E.18.2, or the math-lens-use claim with C.29. |
| **CC-C30TFR-3 Functional, required, flow, and actual-change separation.** | Required/desired behavior and effect remain claim content; selected TFS remains structure; an `actualTransformationRef` appears only with the complete A.3.4 changed-referent, boundary, conditions, before/during/after, and continuity/reidentification basis. Functional and flow structure co-reference is explicit rather than assumed. | Repair through `FunctionTransformationFlowRelationNote`; split the required claim, selected structure, and actual transformation; add correspondence or positive selected-structure co-reference only when its predicate is governed. |
| **CC-C30TFR-4 No architecture takeover.** | The selected transformation-flow structure, network, mathematical description, or use record is not treated as generic architecture ontology or all architecture structure kinds. | Assign actual architecture relations, selected architecture-relevant structures, bounded claims, or description use to C.30/C.30.AD and keep this pattern to the architecture-to-transformation-flow trace. |
| **CC-C30TFR-4a Network architecture branch.** | A network use selects exactly one branch. The containing branch has one holon and actual architecture relation whose selected structure is the network. The single-holon claim branch has Q about H and independently selected N, preserves Q's `doesNotObtain`, `unresolved` or `candidateOrExpectedOnly` disposition and basis, has no containing fields or participating arrays, and sets `noNetworkBearerHolonAsserted=true`. The inter-holon branch has at least two holons, exactly the actual architecture relations and bounded claims this question uses, no containing fields, and `noNetworkBearerHolonAsserted=true`; a singular participant ref never implies a containing architecture. | Complete the applicable branch and its return, remove or reroute a conflicting architecture-side ref, or keep the network claim under E.18.NET without architecture use. A missing network discriminator still stops E.18.NET selection. |
| **CC-C30TFR-4b Named characteristic bearer and representation boundary.** | Every architecture characteristic claimed or used remains on a named holon, actual architecture relation, selected structure, view/description episteme, bounded claim, or other governed bearer; no graph, representation, mathematical description, publication, or network record becomes that bearer merely by presenting it. | Name the bearer under C.30 or its direct owner; demote the visible object to representation, description, or publication use. |
| **CC-C30TFR-4c Member-local, unfolding, and row-reference boundary.** | Bind each member’s paths, slices, crossings, valuations, required effects and actual transformations to their local positions, participants or bindings. For an effect required of a whole, name the bearer and check the transfers and joint conditions among the contributing members at their respective positions (§4.4a). A network-aware unfolding selects the same network through its E.18.3 locator. Every `NetworkCrossFlowRelationRowRef` resolves exactly one row in a current record for that network without replacing the obtaining relation occurrence. | Restore the member-local binding or network-locator match; repair or remove a row locator that resolves zero or several rows or points to another network; keep occurrence truth with its direct governor. |
| **CC-C30TFR-5 Work boundary.** | Establish a dated Work occurrence from its A.13 basis and independent A.15.1 admission; establish a work-result claim through its governing predicate. | Keep the selected TFS, network, path, or slice as the flow-structure reference used by that claim; use A.15 for Method/Work alignment. |
| **CC-C30TFR-6 Evidence, assurance, and gate boundary.** | Establish any evidence-sufficiency, assurance, internal-constraint, gate-decision, or release-permission claim through its direct governing application and result. | Apply A.10 for source recovery and bounded reliance, G.6 for an addressable provenance path, and the applicable subject rule for evidence sufficiency; use B.3 for assurance, A.20 for an internal-constraint result, A.21 for a named gate decision, or the direct domain pattern for the release, admissibility, or approval claim. |
| **CC-C30TFR-7 Causal and mathematical boundaries.** | Causal or intervention claims and mathematical-lens claims are assigned to C.28 and C.29. | Apply those governing patterns or narrow the record's admissible use. |
| **CC-C30TFR-8 Pin and scalarization boundary.** | Edition, context, and plane pins plus no-hidden-scalarization claims remain E.18-governed. | Add E.18 pin and set-return references or remove the comparison or selection claim. |
| **CC-C30TFR-9 Hidden relation return.** | Extracted, generated, coarsened, or partial relation graphs or flow diagrams state the source publication or edition, extraction or probe locus, relation observation class, unexplored regions, and hidden relation-structure return condition when hidden distinctions could change a finding, its grounds or an action. | Try a different connection consistent with the same drawing (§4.2). For a difference that matters, return to the source, supply the missing fields or limit the use to what the evidence establishes. |
| **CC-C30TFR-10 Useful action.** | The repair explains what the flow permits or establishes for the architecture question, or which missing fact about a connection leaves it open (§4). It can identify a TFS, path, crossing or network branch, add a correspondence, direct the reader to a source or governing pattern, or show why to stop. | Try the proposed step on that question. Restore the connection or limit the use. Where appropriate, classify the phrase as reduced-use cue, quote-only wording, blocked transfer, or incomplete rewrite. |
| **CC-C30TFR-11 Lowering and currentness.** | The record states the smallest changed locus when E.18 TFS semantics or pins, E.18.NET network identity or relations, selected network branch or architecture loci, a relied-on row locator, relation observation class, correspondence, hidden relation-structure return, or related governing boundary changes. | Follow the dependency through branches and joins (§4.6). Update the affected references, branch, architecture locus or row locator. Where grounds fail, narrow or block use. Keep subject claims with their direct owners. |

