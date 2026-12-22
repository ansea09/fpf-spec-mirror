---
chunk_kind: "child"
pattern_id: "E.18.NET"
pattern_title: "Network of Transformation-Flow Structures"
section_id: "E.18.NET:1"
section_title: "Problem frame — intent and first useful result"
source_path: "FPF-Spec.md"
output_path: "by_section/E.18.NET/E.18.NET__002_problem-frame-intent-and-first-useful-result.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "E.18.NET — Network of Transformation-Flow Structures"
  - "E.18.NET:1 — Problem frame — intent and first useful result"
line_start: 124960
line_end: 125018
dependencies:
  - "A.1.STM"
  - "A.12"
  - "A.15"
  - "A.15.6"
  - "A.22"
  - "A.22.CGUS"
  - "A.3.4"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "C.2.1"
  - "C.29"
  - "C.30.TFS-REL"
  - "C.32.CONWAY"
  - "E.11"
  - "E.11.PUA"
  - "E.17"
  - "E.18"
  - "E.18.2"
  - "E.18.3"
  - "F.18"
keywords:
---

### E.18.NET:1 - Problem frame — intent and first useful result

Use this pattern when one engineering question depends on two or more independently identified transformation-flow structures, or on nested networks of them, and at least one obtaining relation connects positions across their boundaries. Typical situations include a toolchain that builds another tool, a production system related to the product it helps produce, or an operating flow whose observation returns to a separate development flow.

Begin with the **structure of the systems that build, equip or develop other systems** when the question is who made the means of production available. A tooling team built a calibration rig. The commissioning team used it to calibrate the two assembly cells, and both cells went on to build gearboxes. The rig returned to the toolroom. It helped equip the cells and entered neither shipped gearbox. A defect found in one cell’s output can lead the tooling team to revise the rig.

When the question depends on a connection between independently identified flows, select a **network of transformation flows**. For example, the cell-commissioning and gearbox-assembly flows can be members. The rig is a participating system. The flow that built it can remain outside this network if the calibration range and availability exposed at its boundary settle the question. If the cell’s adjustment is in question, trace the work inside the commissioning flow. Include the rig-building flow when how the rig was made can change the answer and its connection to commissioning is established. If the rig was instead accepted into stores and commissioning was cancelled before use, the storekeeper’s receipt can establish the handover. If building and stocking are independently identified member flows, the actual handover can connect their positions. A plan to commission the cells gives a possible later use.

In the case where both cells do use the rig, that shared use leaves their mutual order open. For a required precedence, establish what imposes it: one operation may need the other’s output, or a rule may reserve the rig for one cell first. For the actual order, dated work records can show which calibration occurred first even when either order was allowed. For a functional layer, state which contributions the grouping serves. To find the earliest opportunity for use, find the first interval when the result was ready, accessible and usable by the recipient together. Exclude earlier opportunities before calling it the first. To measure the actual wait from readiness to use, also establish when use began. A change sent back for the next rig edition can establish transmission. Check its influence separately. These creation and use relations supply no absolute level for every creator.

Start from what the recipient needs to establish across the flows. For a handover, trace which result from the supplying flow reached the recipient. For a claim of use, work back from the operation that used the result to the flow that supplied it and any other flow on which that use depended. At a nested boundary, ask whether the exposed result suffices or whether two internal arrangements with that same result could change the answer. Follow the difference only as far as the question requires. Use a shared constraint when it affects what several members can provide together. Then select among the three cases in step 1 and continue with steps 2–5 when the question requires a network.

1. decide whether the case is several valuations of one flow structure, an internal portion of one flow structure, or a network of independent flow structures;
2. identify each candidate member independently;
3. name the obtaining relation occurrences that connect positions in different members;
4. select only the members, relations, boundary exposures, and constraints needed for the current question; and
5. return one network reference, or stop at the proposed description and name either the relation-claim result returned by its governing pattern or the separate missing network discriminator.

A successful selection returns a network reference and its basis. For a request to identify that network, this can be the final answer. For a receiving decision, use the selected connections to establish what can be concluded across the members and obtain any further premise the decision needs.

```text
selectedNetworkRef: one exact TransformationFlowStructureNetwork
directMemberRefs[]: at least two refs to independently identified TransformationFlowStructure or E.18.NET-conforming TransformationFlowStructureNetwork values
selectedCrossFlowRelationOccurrenceRefs[]: exact selected obtaining cross-flow relation occurrences
selectedNetworkConstraintRefs[]: exact applied endpoint, boundary-exposure, and acyclic direct-member constraints
networkUseFrame:
  questionOrAction: the concrete question answered or action enabled
  admissibleUse: how the selected organization is used
  stopOrReturnCondition: the exact boundary at which this use stops or returns to its basis
forbiddenOverread?: an explanatory guard justified by F.19:4, outside networkUseFrame
returnCondition: the first member, relation, constraint, or use-frame change that reopens selection
```

If selection stops, return the proposed description and the reason. For example:

```text
proposedNetworkDescriptionRef: current diagram or record
blockedClaim: "the compiler-building flow produces the compiler-use flow input"
exactRelationClaimResultRefOrOutcome: exact result returned by the pattern that governs this claim
```

When the relation claim has a positive obtaining result but a network endpoint is not bound, keep that positive result and state a separate E.18.NET selection blocker:

```text
obtainingRelationOccurrenceRef: exact positive occurrence returned by its governing pattern
networkSelectionBlocker:
  missingEndpointOrPositionBinding: exact participant, member, position, or binding that is absent
```

If a fact needed to decide the relation claim is unavailable, carry the governing pattern's `missing-information` outcome; a sufficient case basis that fails its positive test yields `factually unsupported`. Neither outcome alone asserts a negative. Carry an inapplicable or negative result only when that pattern's applicable rule and case basis establish it.

A missing member, applied constraint, or `networkUseFrame` remains its own network-selection blocker and never becomes a relation result.

Keep `proposedNetworkDescriptionRef` until all four A.22 discriminators—members, selected obtaining relation occurrences, applied constraints, and use frame—are recoverable; only then assert `selectedNetworkRef`.

Do not use E.18.NET merely because one flow branches, contains a detailed portion, has several valuations, or is drawn as a network. Use E.18 for one selected `TransformationFlowStructure`, its valuations and selected internal obtaining relations; use E.18's `SubflowRef` for one parent-relative internal portion.

Use E.18.2 when the current object is a graph, wiring diagram, tuple, category-theory expression, or another mathematical description. Use A.22.CGUS and E.18.3 when the current object is an admitted demonstrative traversal rather than the network itself.

