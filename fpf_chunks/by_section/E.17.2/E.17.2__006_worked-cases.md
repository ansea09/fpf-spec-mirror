---
chunk_kind: "child"
pattern_id: "E.17.2"
pattern_title: "TEVB - Project-local Typical Engineering Viewpoint Bundle Template for Holons"
section_id: "E.17.2:5"
section_title: "Worked cases"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.2/E.17.2__006_worked-cases.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.17.2 — TEVB - Project-local Typical Engineering Viewpoint Bundle Template for Holons"
  - "E.17.2:5 — Worked cases"
line_start: 136210
line_end: 136272
dependencies:
  - "A.22"
  - "A.6.3"
  - "A.6.6"
  - "C.13"
  - "C.2.1"
  - "E.17"
  - "E.17.0"
  - "E.17.1"
  - "E.18"
  - "E.24.PUB"
  - "U.View"
  - "U.Viewpoint"
  - "U.ViewpointRef"
keywords:
---

### E.17.2:5 - Worked cases

The cases below assume one hypothetical project has already constituted `L_local`, bound `f_eng`, and resolved `r_functional -> P_functional`, `r_procedural -> P_procedural`, `r_allocation -> P_allocation`, and `r_module -> P_module` under `R_L`. They demonstrate a materialized local instance. They do not assert that these values exist in the repository or in another project.

#### E.17.2:5.1 - Four views of a processing plant

The plant `Plant_X : U.System` is the EntityOfConcern of four separately identified epistemes.

- `r_functional` resolves `P_functional`. Suppose it admits plant descriptions and requires the capabilities, transformations and flow between functional boundaries with the output conditions there, separately from the choice of modules. E1, a description of `Plant_X`, identifies what the plant can process, the transformations, the boundary output conditions and how their outputs feed the next inputs, independently of how the equipment is divided into modules. Under these rules E1 conforms to `P_functional` and is a functional `U.View`.
- E2 states claims about admitted method `PlantOperation`, A.19.SPR operational-state structure `PlantRunState`, and E.18 transformation-flow structure `PlantRunFlow`. Its order, failure, and recovery claims designate the transition conditions and flow relations in those structures. It conforms to `P_procedural`. It is not a method description because its EntityOfConcern is the plant. No safety-bearing claim or named reliance is present in this case, so no safety-analysis, A.10, or B.3 branch is opened.
- E3 states that `PumpUnit-3` counts as local kind `CoolingCirculatorSystemRole` in the plant slice through a separate C.3.2 judgment over the candidate, kind, `KindSignature` edition, and slice. That claim needs no assignment. E3 separately states any obtaining assignments, capabilities, transformations, and governed responsibility structures that are current. It conforms to `P_allocation`. Neither E3 nor `P_allocation` makes the classification criterion true or creates an assignment or responsibility relation.
- E4 states constituent equipment holons, dependency structure, pipes, interfaces, substitutability, and change policy. It conforms to `P_module`. E4 remains separate from the diagram rendering in which it is published.

Take conformance of E2 through E4 as given here. The four conformance occurrences make E1-E4 views. Their shared holon and common local declaration do not establish any cross-view realization or consistency relation. Those claims are tested separately.

**Which views does the guarantee need?** Start with the output conditions in E1. A plant-wide flow bound during a pump change can establish a minimum total flow. If each outlet has a separate minimum, the same total can hide a loss at one outlet. Check E4 for the paths serving each outlet during the change. Where supply depends on switching order, match the operations in E2 to the equipment available at each stage. Use the connections, available capacity and rules for sharing flow to bound what reaches each outlet, including during a switch. If all the measured supply goes to those outlets with no storage or loss, subtract upper bounds on what the others can take from a lower bound on the total over the same interval, using flow rates valid throughout. If the result falls short of the minimum, try to realise a shortfall under the actual dependencies between supply, demand and valve positions. A low estimate alone leaves that question open. A guarantee requires that all distributions still possible under the proposed controls meet all the minima together. Where the operators must intervene, check E3 for the allocation and establish what they can tell and enforce in time (§4.3). Seek any missing grounds separately. A claim that yesterday’s crew actually switched in that order draws on its work.

#### E.17.2:5.2 - Query output missing a required concern

A query constructs episteme Y from plant model X, and A.6.3 records that construction. Y is labelled `functional view`, but it omits the output-condition coverage required by `P_functional`. Y does not conform to that P and is not a `U.View` under it. A new edition with repaired claim content becomes a `U.View` under that P if it passes the predicate.

#### E.17.2:5.2.1 - Ordinary non-safety jam recovery

Candidate procedural episteme `E_jamRecovery` concerns conveyor system H. Its ClaimGraph designates admitted method `ClearJam`, an operational-state structure with `Running`, `Blocked`, and `Resetting` positions, the transition conditions between those positions, and the E.18 flow relation that resumes only after the blockage sensor is clear.

These method, state, and flow facts supply the operational basis for its failure-and-recovery claims. If `EpistemeViewpointConformanceRelation(E_jamRecovery,P_procedural)` obtains, `E_jamRecovery` is a procedural `U.View`.

No claim in this case is safety-bearing, no receiving decision relies on a safety analysis, and no evidence or assurance result is requested. Therefore neither an A.10 evidence path nor a B.3 assurance branch is opened. A later actual clearing remains separately identified `U.Work`.

#### E.17.2:5.2.2 - Safety-triggered recovery use

Suppose a second claim says that restarting H after the same jam is safe for an exposed operator, and a named restart decision relies on that proposition. The project now identifies the safety-analysis episteme and its hazard, guard, and recovery claims; relates the relied-on evidence through A.10; and uses B.3 only when a named assurance claim for the restart use is current.

If the applicable safety rule or restart decision requires assurance, state that claim, its target, and its named use before applying B.3.

The operational method, state transitions, and flow relations remain the same operational basis. Safety analysis and reliance are added because this claim and decision trigger them, not because every failure or recovery description requires assurance.

#### E.17.2:5.3 - Responsibility diagram and actual assignment

A responsibility-diagram episteme E concerns System H. Local reference `r_allocation : U.ViewpointRef` resolves `P_allocation`; `EpistemeViewpointConformanceRelation(E,P_allocation)` obtains.

**Diagram cue.** One box names `MaintainerSystemRole@Plant`. That spelling can help locate the plant-side definition. By itself it establishes neither a local system-role kind, an assigned-kind domain, a C.3.2 judgment, nor an assignment.

**Classification-only claim.** Apply the criterion in `CoolingCirculatorKindSignature-2` to `PumpUnit-3` for `PlantSlice-7`. Report `J(PumpUnit-3, CoolingCirculatorSystemRole, CoolingCirculatorKindSignature-2, PlantSlice-7) = true` under C.3.2 only if the pump meets that criterion. If it requires current circulation in a particular loop, trace the connections and look for flow attributable to this pump in that loop during the interval in question. A label such as ‘spare’ can leave its present operation open. No assignment is required.

**Assignment claim.** If a separate claim says admitted System S holds an assignment, first recover the local kind (here `MaintainerSystemRole`) through C.3 and find the declared assigned-kind domain (here `PlantMaintenanceSystemRoleKindDomain`). The diagram cue identifies neither. Then recover `RA : MaintenanceWorkAssignment <: U.SystemRoleAssignment` under A.2.1, with S in `HolderSystemSlot`, `PlantMaintenanceSystemRoleKindDomain` as the declaration-local assigned-kind domain, and `MaintainerSystemRole` as RA's assigned-kind value.

E can assert or describe RA without becoming RA. Any responsibility of S remains a separately governed direct claim.

#### E.17.2:5.4 - One view, two publications

Module-interface view E is published as an interactive model and as a printed inspection sheet. Both publication occurrences select the same episteme edition. Their forms and carriers differ. Both publications involve the same E, its conformance occurrence, and its `U.View` membership. If an inspector needs the interface’s load limit offline, the sheet can support the decision by carrying the applicable condition and its source or by providing a route the inspector can use in time. A link back to the interactive model can already suffice for a reader who only needs to locate it.

#### E.17.2:5.5 - DDD Context Mapping method and product

A team enacts DDD Context Mapping. The way of doing is one independently admitted `U.Method` under A.3.1. An episteme that substantively describes that method may separately be a `U.MethodDescription` with the method as its EntityOfConcern. Neither is a TEVB viewpoint or view by its label.

First determine whether the product is a claim-bearing episteme or only a diagram, form, or carrier. A claim-bearing product called a Context Map is separately identified under C.2.1 as candidate episteme E with its own claim content, EntityOfConcern, and effective scheme.

It becomes a `U.View` only if one viewpoint P admits E's EntityOfConcern and `EpistemeViewpointConformanceRelation(E,P)` obtains. Method enactment, product naming, diagram form, declaration position, publication, and visual resemblance grant no membership.

If the map represents independently recovered domain regions or relations, recover how its elements correspond to those subjects. For example, if a link is supposed to show how one team uses another’s data, trace which data the receiving team actually reads, how it interprets them and what it does with them. Match those data to the other team’s output through any copies or conversions. If the link describes a proposed use, check the design and keep actual use open until established. Use A.6.3.RT/A.6.3.RT.OE for constructing the expression or changing its representation language or reasoning medium for a particular use. Add C.29 when a mathematical inference or transfer depends on that correspondence. A carrier remains with E.24.PUB, and the drawing makes no represented world-side relation obtain.

