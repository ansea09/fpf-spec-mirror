---
chunk_kind: "child"
pattern_id: "E.18.NET"
pattern_title: "Network of Transformation-Flow Structures"
section_id: "E.18.NET:1"
section_title: "Problem frame — intent and first useful result"
source_path: "FPF-Spec.md"
output_path: "by_section/E.18.NET/E.18.NET__002_problem-frame-intent-and-first-useful-result.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.18.NET — Network of Transformation-Flow Structures"
  - "E.18.NET:1 — Problem frame — intent and first useful result"
line_start: 141603
line_end: 141665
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

Start from what the recipient needs to establish across the flows. For a handover, trace which result from the supplying flow reached the recipient. For a claim of use, work back from the operation that used the result to the flow that supplied it and any other flow on which that use depended. To connect the accounts of who did the work and how, follow the same result between the producing and receiving operations (§4.7). At a nested boundary, ask whether the exposed result suffices or whether two internal arrangements with that same result could change the answer. Follow the difference only as far as the question requires. Use a shared constraint when it affects what several members can provide together. In deciding what can be done next, check whether the result is still available and fit for that use, who can choose and what could rule the choice out (§5.1).

To find who made the means of production available, start at the operation that needed them. Identify the capabilities it required and trace how they became available. For equipment, follow the work that built, delivered and prepared it, distinguishing who did each part. Check the recipient's ability and right to use it at the time in question. This gives the **structure of the systems that build, equip or develop other systems** for this use. Identify a functional layer by the contribution of the grouped operations (§4.3). These connections give no absolute level for every creator.

**Must one event come first?** Specify which events you are ordering. First establish that at least one feasible course includes both events. Among all such courses, does every one put the same event first? For instants on a common time scale, rule out the reverse order and coincidence. For an order defined by dependencies, also rule out the possibility that neither event depends on the other (B.1.4). Check output dependencies, reservations and the capacity needed at each time. Jobs starting together may need the resource at different times. To attribute the order to a shared capacity limit, ask whether a different order becomes feasible when you relax just that limit. To establish the actual order, trace the events in the work even when either order was allowed.

**When could use begin?** To find the earliest opportunity for use, compare the periods of readiness, access and availability of the recipient and any other means needed. Allow for setup, duration and other commitments. For a sequence with fixed offsets and durations, take each uninterrupted use of a resource in turn. For each use, shift each uninterrupted free period of that resource back by the delay from starting the job to needing that resource. Subtract the duration of that use from the upper limit. Test the endpoints by fitting the entire use into the free interval. A use that releases the resource just as its next booking begins can fit even if the resource is unavailable at that instant. Keep a single start if it fits. Discard empty intervals. For each use, take the union of the resulting job start intervals. Intersect those sets across uses. Where uses of a resource overlap, compare their combined demand with its available capacity at each affected time. Keep starts that allow the job to finish. If availability depends on a choice of staffing, equipment or other arrangements, retain only starts supported by one compatible arrangement through completion. You can intersect the start sets for each arrangement first and then take their union. To find when a particular resource could first be used, add the delay to its first use back to each feasible job start for that sequence. Compare the resulting times across all permitted sequences. For the earliest job start, compare the job starts themselves. Exclude earlier opportunities before calling a start the first. With an excluded lower endpoint there may be no first time. For a booking under known conditions, any feasible time allowed by the booking rule can suffice. For a start promised before conditions are known, [keep only times that work in all cases still possible](https://fpf.tools/C.29:4.1.4). For each such time, can you arrange the work using what each participant can know when making each commitment? If you must commit to one crew now, find one that can cover all those cases. A crew chosen later can depend on information obtained by then (E.18.3 §4.0). To measure the actual wait from readiness to use, also establish when use began.

**Where to stop tracing.** A commissioning team calibrated two assembly cells with a rig that went back to the toolroom. The cells went on to make gearboxes. To connect commissioning and assembly as independent member flows, trace the calibration in force for each run to the operation that supplied it. The rig helped equip the cells and stayed out of the gearboxes. To check the adjustment, trace the work in the commissioning flow. If the rig’s calibration range and availability settle the question, its production flow can stay outside the network. Include it when how the rig was made can change the answer and its connection to commissioning is established. If the rig went into stores and commissioning was cancelled before use, a receipt can establish the handover. That handover can connect independently identified building and stocking flows. The commissioning plan alone leaves actual use open. For a change sent back to the tooling team, establish transmission and then check any influence on the next rig edition (§4.3).

Select among the three cases in step 1. Continue with steps 2–5 when the question requires a **network of transformation flows**.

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

