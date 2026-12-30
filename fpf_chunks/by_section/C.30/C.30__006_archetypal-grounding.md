---
chunk_kind: "child"
pattern_id: "C.30"
pattern_title: "Architecture and Selected-Structure Adequacy"
section_id: "C.30:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30/C.30__006_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.30 — Architecture and Selected-Structure Adequacy"
  - "C.30:5 — Archetypal Grounding"
line_start: 82250
line_end: 82319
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

### C.30:5 - Archetypal Grounding

| Tell-Show-Show row | Grounding |
| --- | --- |
| Tell | A project team says "architecture" while looking at a diagram, model, generated relation graph, ADR, or module list. C.30 asks which subject relations obtain, which A.22 structure is selected, what is established and what is still a proposal or an open question, how the inspected material is being used, and what architecture move remains admissible. |
| Show: `U.System` | In §5.1 the payment system’s actual invocation under K establishes the dependency. The proposed replacement still needs its own examination. A maintenance lead can use the station’s module layout to locate the pump to be changed. To decide whether production can continue during that change, the lead establishes how the required supply can be maintained for the duration of the change. A functioning bypass or standby unit might carry the duty. With enough usable stock for a bounded outage, production can also continue while the pump is isolated. |
| Show: `U.Episteme` | Take the argument in §5.1 itself as the subject. Why does it conclude that checkout depends on the reply? An early reply is compatible with independent checkout. The argument states that the installed code and traces establish that Orchestrator1 calls Scorer1 under K and waits for its reply. Withhold that finding. The timing alone cannot establish the claimed dependency in PaymentStructure1. The finding belongs to the argument. The code and traces it draws on remain outside it. This dependence helps explain how the argument is organised. To establish the operation of the payment system, examine the system itself. An `ArchitectureClaim`, architecture description, model, view, generated relation graph, ADR-like note, safety-case view, or dashboard is an episteme or publication-side object. It can state or describe actual, negative, unresolved, candidate, or expected content and can participate in source or grounding relations, but it does not by itself create the selected structure, `ArchitectureRelation`, evidence sufficiency, gate result, assurance case, or project decision. Check for an act that takes effect under a rule (§4.1). |

#### C.30:5.1 - What does the payment system actually use?

A team wants to know what to investigate before replacing a module. Its diagram proposes a payment-system interface. Does the running payment service actually depend on it? Locating that question can finish the first inquiry. To explain the service, the team must also establish the answer and its effect on the work ([§4.10](https://fpf.tools/C.30:4.10)).

**"We have the architecture in this diagram."** The diagram is a representation or publication form. It creates neither architecture nor `U.View`; recover an `ArchitectureDescription` episteme and, when view use is claimed, its independently obtaining E.17.0 conformance relation.

```text
ArchitectureQuestionCard@Project:
  describedHolonRef: payment system
  claimScope: checkout-platform architecture use
  effectiveReferenceScheme: checkout-platform architecture terms
  architectureConcernCue: descriptionViewLoss or flowBottleneck
  sourcePhrase?: "architecture in this diagram"; unclear dependency between payment orchestration and fraud scoring
  questionDisposition: architectureClaimReady
  architectureRelationDisposition: actualRelationStillToRecover
  inspectedMaterialUse: publication form carrying possible architecture structural-view material
  inspectedMaterialUseRelationRefs: publication occurrence or representation relation when independently current
  selectedStructureKindRefs: FunctionalStructure, ModuleInterfaceStructure, TransformationFlowStructure
  firstArchitectureMove: establish whether payment orchestration calls fraud scoring in the current configuration. If so, identify the interface, the changes it allows and the exchanges that must still work after a change
  claimPatternRefs: C.30.ASV
  non-admissible overread: treating the depicted dependency as an established actual relation
```

**Continue the payment question.** In a constructed case, take an independently identified payment-system holon, `PaymentSystem1`, and an A.22 module-interface structure, `PaymentStructure1`, selected for its latency and replacement concern. Its constituents are `Orchestrator1` and `Scorer1`. To establish a call, match a checkout request in the running configuration with the request received by Scorer1. Check how Orchestrator1 uses the reply. A reply logged before checkout ends could have arrived while checkout proceeded independently. In this case the installed code and traces establish that Orchestrator1 invokes Scorer1 under interface contract K and waits for the reply before proceeding. The selected structure's constraints and invariants hold, and this dependency organizes PaymentSystem1 in the declared way. These premises establish the ArchitectureRelation between that holon and that selected structure. A diagram showing a direct bypass is only a candidate until its subject relations obtain.

A code optimization inside Scorer1 can reduce its response time while leaving these participants, selected relations and invariants unchanged. If the architecture predicate continues to hold, retain that relation occurrence; assess the latency change on its own measurement basis.

What if the records leave the host open? Suppose every possible placement during a particular call puts two active services on the same host, with at least one placement possible and the actual placement covered. Co-location follows. Naming the host still requires evidence that distinguishes the remaining placements ([§4](https://fpf.tools/C.30:4), [C.30.AD §5](https://fpf.tools/C.30.AD:5)).

A proposal to replace Scorer1 by a distinct Scorer2 has different candidate constituents. Describe that candidate structure and work out the intended invocation and compatibility with K. A test service can check compatibility while the design team chooses the replacement. If the operator controls placement, the team can deliver its design and the test result to the operator. To establish a commitment to install, recover the undertaking that took effect under the applicable terms. To judge whether it can be met, establish who can perform the installation with the required authority, access, equipment and time when the work is due. An operator can already be bound even if the installation team cannot meet the deadline. An account of a completed change needs grounds that Scorer2 actually took the specified place. A successful isolated Scorer2 benchmark supplies neither an actual invocation relation nor end-to-end latency. After a replacement, an affirmative architecture claim requires the resulting structure's A.22 identity, actual subject relations and architecture predicate; until those are established, retain the supported candidate or unresolved claim.

Suppose the decision also delegates control of placement to the operator, effective on adoption. Establishing that it was duly adopted can then establish the delegation. It still takes evidence of installation and use to show which service ran ([§4.1](https://fpf.tools/C.30:4.1)).

**“Low coupling gives maintainability.”** For Scorer2, take the changes the maintainer expects to make. Which cross the interface? If the scoring algorithm changes within K, check what clients actually rely on, including response time. If K covers all client dependencies and still holds, the clients need no adaptation on those grounds. Check whether the change policy permits an independent update (A.6.M). An added mandatory input could force a change to Orchestrator1. Compare the work, including retesting and joint releases, with what the same changes require under the alternative arrangement ([§4.5](https://fpf.tools/C.30:4.5)).
Use `ArchitectureCharacteristicQBundleClaim` only when publication, comparison, causal use, evidence reliance, assurance, gate, decision, or reusable cross-case claim reliance needs the fuller bounded claim. If repeated use needs an independently admitted direct characteristic, evidence, or causal relation, apply the relation's defining pattern to identify its participants, obtaining predicate, applicability, and occurrence identity and to verify that the occurrence obtains. Do not accept the slogan as architecture truth.

#### C.30:5.2 - What could the structure change for the user?

The plant’s maintenance lead asks about maintainability, evolvability, resilience, availability, safety and observability of the installation. To explain a change, investigate coupling, cohesion, the interface alphabet, substitutability, hidden coupling or the share of reusable structure. To judge what the description can establish, examine viewpoint coverage, correspondence adequacy, source return and the modularity of the description itself ([§4.5](https://fpf.tools/C.30:4.5)).

| Structure kind | Structural characteristic cue or relation | Affected Q-Bundle slot | Candidate connection to investigate | Non-admissible use |
| --- | --- | --- | --- | --- |
| `ModuleInterfaceStructure` | Stable interface specification plus substitution policy. | Evolvability or replaceability. | Replacement without global retesting. | Open label as substitutability proof. |
| `PlacementDeploymentStructure` | Controller placed near plant or edge-node locality. | Latency, resilience, or jurisdictional compliance. | Reduced communication delay and bounded data custody. | Placement diagram as performance or regulatory acceptance proof. |
| `InformationDataStructure` | State bearer, residence, provenance, and custody boundary. | Observability, privacy, or auditability. | Recoverable state lineage and bounded custody. | Data schema as evidence sufficiency. |
| `MaterialSpatialStructure` | Physical separation, adjacency, or energy path. | Safety, maintainability, or energy efficiency. | Isolation, accessibility, or loss reduction. | Geometry as safety proof. |
| `ControlStructure` | Observer-controller-plant loop with rate envelope. | Stability, controllability, or safety. | Feedback and bounded actuation relation. | Control diagram as proof. |
| `TransformationFlowStructure` | Path crossing, bottleneck, buffer boundary, or waiting-line boundary. | Latency, throughput, or resilience. | Recoverable path, crossing, capacity, and valuation relation. | Flow diagram or mathematical graph description as performance or causal proof. |
| `SecurityTrustBoundaryStructure` | Trust boundary, privilege path, or untrusted-input crossing. | Security, abuse resistance, or privacy. | Reduced exposed authority and bounded trust crossing. | Risk color or compliance label as security proof. |
| `EvidenceAssuranceStructure` | Evidence package reused across variants. | Assurance maintainability or release readiness. | Explicit affected-structure and source-return boundary. | Evidence-structure view as assurance verdict. |
| `WorkMethodStructure` | Method description, work plan, or work enactment relation with explicit exception path. | Operability, auditability, or maintainability. | Bounded repeatability and recoverable exception handling. | Work-method diagram as work authorization or evidence sufficiency. |

**“The backup-pump architecture is safe because the loop is redundant.”** For the plant and operating conditions in question, follow the required supply through each outage. Trace the control, flow, placement, interface and maintenance dependencies. Trace each pump’s power supply to find any point whose loss would disable both. Allow for the time it takes to detect the outage and restore delivery. Check how fast the reserve can reach the user during the switch and whether enough remains at every required instant (C.29.BB §4.3). Use the findings in the safety assessment. Causal attribution, sufficiency of evidence, permission to work and gate passage each need their own grounds when claimed.

**"We replaced the neural-network block, so the architecture improved."** Recover what `block` names through C.30.STRAT when unclear. Then identify the changed structure or relation and the characteristic for which improvement is claimed. [The neural-network replacement in C.30.ASV §5.3](https://fpf.tools/C.30.ASV:5.3) shows how to check what passes between modules before and after a change, which dependencies a description reveals or hides and what grounds the sources give for a decision. A modification need not assert all those claims; the claimed improvement needs its comparison basis.

#### C.30:5.3 - Could this model miss a different response?

A proposed controller halves the deviation at each update in a model with a fixed reference and no disturbance. Repeated halving proves convergence for every initial deviation admitted by that model. A wiring diagram with the same arrows also permits a controller with the correction sign reversed. Both give zero deviation when started exactly at the reference. A run at the reference therefore leaves the sign open. The installed correction law, its timing and the plant response over the intended range determine whether the convergence proof applies. Use C.29 when the model or this inference still needs work.

For a nonzero deviation, the same model with the sign reversed adds half the deviation instead of subtracting it. The first update then multiplies the deviation by 1.5 instead of 0.5. For a known starting deviation of magnitude d, the predicted readings after the first update differ by d. If each reading can be in error by at most e and d > 2e, the two ranges cannot overlap. With d = 2e they meet at one reading. Check the allowed starting range, the accuracy of the initial setting and when the measurement can be made. If the initial value is uncertain, include its possible variation in both ranges. This comparison distinguishes the two laws under the assumed conditions when the ranges are disjoint. Return to [§4.8](https://fpf.tools/C.30:4.8) before relying on the model over a wider range.

