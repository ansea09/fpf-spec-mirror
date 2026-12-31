---
chunk_kind: "child"
pattern_id: "C.30.ASV"
pattern_title: "Architecture Structural View Adequacy (ASV)"
section_id: "C.30.ASV:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.ASV/C.30.ASV__006_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.30.ASV — Architecture Structural View Adequacy (ASV)"
  - "C.30.ASV:5 — Archetypal Grounding"
line_start: 84590
line_end: 84814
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
| Tell | A practitioner looks at an architecture "view" and asks whether it is functional, flow, control, module-interface, information or data, placement, scale, work, evidence, or declared logical structure. Trace the connections needed to answer the user’s question. Check which the description shows, which other views must agree with it and what a missing connection could change. Check conformance separately if the use calls for it. |
| Show: `U.System` | A plant, vehicle, software system, product platform, AI-agent system, or neural-network model can require several structural descriptions over the same subject-side architecture. A maintenance engineer treats the pump as a replaceable module when asking which connections to undo. To determine whether water still reaches the user after isolation, she checks supply throughout isolation, including the switch to an alternative source or reserve. |
| Show: `U.Episteme` | To decide whether a dependency diagram serves as a structural view, recover the description it expresses. Is one selected structure its EntityOfConcern under the applicable scheme (C.2.1)? Identify the structure kind (§§4.2, 4.5). Check which dependencies the viewpoint requires and apply E.17.0. If the drawing expresses a separate overview, establish its correspondence to the view. Recover any omitted dependency needed for the decision before relying on it (§4.7). |

The [Method case](https://fpf.tools/C.30.ASV:5.1) shows why composition, result acceptance, method development and performer placement answer different change questions. The practitioner chooses the needed structures before drawing their representations.

#### C.30.ASV:5.1 - Which uses survive a change of editor?

Suppose a studio proposes a recording-preparation Method for correcting the offset between movement and sound. The studio requires the editor to keep all movement samples, in order and at their original spacing. At each corresponding mark subtract the movement time from the sound time (C.39 §5.2). To reduce this offset by a constant, shift the sound earlier by that amount, keeping the movement times fixed. Check the editor’s sign convention (C.39 §5.3) and allow room at both ends so the edit cuts off no samples. A common change of time origin for both tracks leaves their offsets unchanged. The Method requires corresponding time marks and observed offsets, a calculation, grounds for applying it between marks, a qualified edit and a check against each receiving use.

**Which choices can share the calculation?** The offsets at three marks are 40, 42 and 45 ms. Subtracting 42.5 ms leaves −2.5, −0.5 and 2.5 ms. The extremes are 5 ms apart. Subtracting the same number from both leaves that distance at 5 ms. If each were less than 2.5 ms from zero they would be less than 5 ms apart. Thus one residual must reach at least 2.5 ms in magnitude (C.39.RO:5.1).

**What carries over to the recording?** Suppose the engineer establishes that the offset stays within 40–45 ms throughout the interval and the editor can make this shift exactly without adding distortion or cutting off samples. Only with those further grounds does this argument give the 2.5 ms bound throughout. Losing either leaves the calculation at the marks intact.

Now [select the structures the studio needs](https://fpf.tools/C.30.ASV:4.5a).

1. **Composition.** The construction rule admits the calculation as a constituent (B.1.5). A calibration Method can share it and remain a separate whole.
2. **Interface and result use.** Does the recipient get the corrected recording and its qualification? Under both premises, preparation serves analysis at 3 ms and viewing at 8 ms. Neither use thereby becomes part of preparation. For a delivered file, establish the edit applied to that recording or check it directly.
3. **Change of use.** At 2 ms for analysis, the 5 ms separation already defeats every constant shift, even without the interval premise. Viewing remains qualified on the original grounds. If those lapse, obtain a sufficient bound or check the recording. For analysis try a different correction, another recording or a justified revision of the tolerance.
4. **Change of means.** Suppose the replacement editor can apply any one constant shift in whole milliseconds to the original recording. Under the same interval and accuracy premises, 42 ms meets 3 ms. At 2.5 ms the old file still qualifies if the engineer established that the 42.5 ms shift was correctly applied to it and checked the result over the required interval. On the original recording the extreme marks would require exactly 42.5 ms. A shift of 42 leaves 3 ms at the last mark, and 43 leaves −3 ms at the first. No whole-millisecond setting works. If only the workstation moves, check access, timing and resources. Method identity changes only if its defining conditions change. Check any new rule against preparation and each affected use before introduction.

These are design choices. Actual performance needs its own evidence. C.39:5.3 develops the preparation and E.4.CM:5.4 the account for a framework.

**Choose the picture last.** A composition drawing may place the preparation above its constituents, with each edge naming Method parthood. A result-use drawing may place preparation to the left of analysis and viewing, with each edge naming the used result and its acceptance condition. These are the vertical and horizontal directions of those representations, as A.22:4.3a explains. Neither axis gives a universal Method level, a lattice, a performer hierarchy or a place in a room.

#### C.30.ASV:5.2 - What happened during the run?

**Intended cooling effect and actual cooling.** The team proposes bringing Rack 7 below 30 °C during operation. Its design statement `RequiredCoolingEffect-1` specifies the intended effect. A functional view, flow diagram or selected `TransformationFlowStructure` can refer to this target before the equipment is installed. To establish a `U.Transformation`, investigate what actually changed.

Later, `Rack7CoolingTransformation-42` may be identified under A.3.4 when the changed referent and boundary are fixed, operating and ambient boundary conditions are stated, before facts show 38 °C, during facts recover heat removal, after facts show 27 °C, and continuity or reidentification keeps the same referent recoverable.

First establish the intended effect and its time interval. Suppose the same rack was at 38 °C at the start of the run and at 27 °C before the run ended. Those readings put the change below 30 °C within the run. A final reading taken only after shutdown would leave the time of the change open. A claim that the rack stayed below 30 °C throughout the run would be refuted by a verified 38 °C reading within that run. A reading before the run cannot settle that question. Showing that the named path carried heat from the rack establishes its participation. To credit that path with achieving the threshold, account for other heat gains and losses and test the stated causal claim under C.28.

Return to [§4.6](https://fpf.tools/C.30.ASV:4.6) if the question changes from whether the rack reached a temperature below 30 °C during the run to whether it stayed below 30 °C throughout. Check which claim the use calls for before revising the proposed cooling target.

#### C.30.ASV:5.3 - Follow a change across views

[Which connections are needed together](https://fpf.tools/C.30.ASV:4.8)? A first answer can be brief. “The diagram describes runtime interactions and control but omits the failover relation. Recover that relation before relying on the diagram to decide whether failover works.”

**What does the author mean by “covers”?** A reviewer reads “This evidence covers the replacement.” Which result, obtained on which assembly, is supposed to hold for the replacement? Compare the inputs, interactions and operating range of the original assembly with those of the replacement. For each difference, look for where the argument depends on the old arrangement. For the other claims in the [correspondence table](https://fpf.tools/C.30.ASV:4.7), try reading an actual sentence from the view. “This function is implemented by that module.” “This flow crosses that runtime boundary.” “This limit rules out that arrangement of parts.” “This scale window changes the structure kind.” Trace the first effect to the operation assigned to the module, the second exchange to events on both sides, the constraint to a choice it excludes and the change of range to a dependency that now matters.

**Open the box or follow the exchange?** A system context diagram shows a client using a service. A closer view shows a primary and a standby worker inside the service. The client connects to the service. Which worker received this request? Trace it from the service boundary through any gateway or load balancer to that worker. The outer view can be correct whichever worker received it. Both workers can access the same store. This still permits two orders. The standby can answer before the primary saves the last update, or it can wait for confirmation of that save. Follow the request, write, confirmation and answer in a dynamic view. To learn which order actually occurred on a particular request, consult its trace. These are different returns to [§4.8](https://fpf.tools/C.30.ASV:4.8).

**Runtime degradation.** A team wants to explain why service sometimes becomes unavailable during failover. It follows the promised service across the handover and asks which participants can still serve the same request with the required state. The view below is useful where runtime interactions, control, placement and the available observations can distinguish rival accounts. An account of an actual outage also needs grounds that identify the conditions on that occasion.

```text
Runtime degradation slice:
  selected structure kinds:
    RuntimeInteractionStructure
    ControlStructure
    InformationDataStructure
    PlacementDeploymentStructure
    EvidenceAssuranceStructure
  first architecture move:
    recover runtime interaction topology, control relation or failover relation,
    state custody, placement relation, locality relation, evidence relation, and observability relation
  nonAdmissibleUse?:
    deployment diagram as runtime proof,
    observability dashboard as evidence sufficiency,
    green indicator value as gate authority or release authority
```

Use `C.24` when a fixed action or option needs budgeted tool-call planning or replanning. Use `A.15.1` for Work and identify any call-graph structure under its applicable pattern. Keep those claims and uses separate from the architecture structural-view claim.

**CPS or plant architecture.** Suppose an engineer must explain how separation of plant sections can be maintained during a control change. Select the paths that could connect the sections and the conditions under which the control can operate them. The views below illustrate what may be needed when a drawing omits one of those relations.

```text
CPS and plant architecture first recovery:
  MaterialSpatialStructure:
    physical separation, adjacency, energy path or material path
  ControlStructure:
    controller, plant, observer, supervisor, control rate
  InformationDataStructure:
    sensor data semantics, provenance, custody, source return
  PlacementDeploymentStructure:
    locality, environment, jurisdiction, safety separation
  EvidenceAssuranceStructure:
    evidence reuse boundary and affected structures
first architecture move:
  relate physical separation, sensor data semantics, control rate,
  placement boundary, and evidence reuse
correspondenceOrLossLine:
  show how the view represents the required separation, data, control rate,
  placement and use of prior evidence, and which connections it omits or merges
stop condition:
  the account explains continuity or loss of the required separation under the permitted changes, or identifies the unresolved path that changes the answer
```

**Chiplet or device architecture.** A team wants to know whether a replacement can meet the agreed interface and timing conditions in its assembled package. A packaging diagram or interconnect sketch may describe several relevant structures. Match the events at both ends under the required operating conditions ([§4.7](https://fpf.tools/C.30.ASV:4.7)). Include propagation along the package path when comparing assembled timing with the allowed window.

```text
Chiplet and device architecture first recovery:
  MaterialSpatialStructure:
    packaging, adjacency, thermal path, energy path
  TransformationFlowStructure:
    interconnect topology, data flow path, energy flow path, or signal flow path
  ModuleInterfaceStructure:
    interface specification, protocol, conformance boundary
  PlacementDeploymentStructure:
    physical locality, substrate, host environment
first architecture move:
  separate interconnect topology, packaging path, thermal path, or energy path,
  interface specification, and evidence boundary and conformance boundary
correspondenceOrLossLine:
  match each signal path to its location in the package and the interface
  it serves. Identify what the benchmark or packaging view leaves open
stop condition:
  show whether a permitted replacement meets the required interface and timing conditions in the assembled package,
  or identify a missing path or condition that could change that conclusion
```

**Organization or operating-model architecture.** Suppose colleagues need to explain how an approved handover keeps a service available when participants change. Follow the work that the recipient needs across the handover. Identify which responsibility, enactor, information and evidence relations account for that continuity. A question about one assignment can use just its relevant relations.

```text
Organization and operating-model architecture first recovery:
  AllocationResponsibilityStructure:
    direct responsibility relation occurrences and enactor-allocation boundary;
    if the responsibility predicate is unavailable, missing-governor
  WorkMethodStructure:
    repeatable work method and exception-handling relation
  InformationDataStructure:
    information custody, state residence, provenance
  EvidenceAssuranceStructure:
    evidence reuse, approval, audit trail, source return
first architecture move:
  relate the responsibility and enactor-allocation relations, work repeatability,
  information custody, and evidence reuse
correspondenceOrLossLine:
  state who is responsible for what, under which rule and for what period. Include any party to whom that responsibility is owed
  record separately any local system-role kind and any System-classification judgment,
  assignment, enactor relation, complete Work basis, concern or affected-party relation,
  information, and evidence structures,
  plus any org-chart or work-method-diagram loss
stop condition:
  explain how the next participant can continue the required work under the permitted changes and why the relevant connections endure,
  or state which missing connection leaves that explanation open
```

**Evidence reuse across product variants.** A certification or test package reused across module variants may be architecture-relevant as an evidence-and-assurance structure view, but it is not an assurance verdict:

```text
Evidence reuse across product variants:
  structureKindRef: EvidenceAssuranceStructure
  structuralFeature:
    evidence package shared across module variants
  affectedQBundleSlot:
    assurance maintainability or release readiness
  architectureMove:
    name affected structures, variant boundary, hidden view losses,
    and source-return condition
  claimPatternRefs:
    A.10 for bounded source-to-use reliance, G.6 for citable provenance paths, B.3 only for a named assurance claim; the applicable result pattern for evidence sufficiency
  nonAdmissibleUse?:
    evidence-structure view as assurance verdict
```

**Organization service architecture.** A service organization sketch that shows teams, handoffs, escalation points, and dashboards is not the organization architecture by itself. First recovery can require:

```text
Organization service architecture first recovery:
  describedHolonRef: service organization or service-delivery system
  candidateStructureKindRefs:
    WorkMethodStructure:
      method arrangement, work-plan boundaries, exception handling, and performed-work records
    AllocationResponsibilityStructure:
      admitted direct responsibility relations and their participant split, enactor-allocation relations,
      escalation relations, and separately any local system-role kind,
      System-classification judgment, and obtaining assignment;
      use missing-governor when the source says responsibility but no direct predicate is admitted
    InformationDataStructure:
      ticket state, customer record custody, dashboard source, and source-return condition
    EvidenceAssuranceStructure:
      audit trail, service-level evidence relation, assurance claim, and gate or release record only when those claims are being made
  C30ASVBoundary:
    ASV names selected structure and view boundary; staffing decision, work authority, evidence sufficiency, assurance, and service-quality claims use their applicable patterns
```

**AI agent diagram.** A "planner-memory-tools" diagram is not the agent's architecture by itself. It may start first recovery as a structure-kind set, without minting an AI-domain ontology:

```text
AI-agent architecture first recovery:
  RuntimeInteractionStructure:
    interactions among the model, tools, memory, planner, evaluator and any other participants in the configuration under study
  InformationDataStructure:
    memory scopes, data custody, provenance, retention,
    context-window relation and source-return relation
  SecurityTrustBoundaryStructure:
    untrusted content channels, prompt-injection or instruction boundary,
    tool authority, secret-bearing contexts, memory custody crossing and data custody crossing,
    output handling, supply-chain or update channel
  ModuleInterfaceStructure:
    tool specs, API specs, and interface specs and substitutability limits
  EvidenceAssuranceStructure:
    evaluation results, any approval required for this use, evidence decay, incident feedback
admissibleArchitectureMove:
  split runtime interaction, information, security boundary, module-interface, and evidence-assurance claims before relying on the diagram
correspondenceOrLossLine:
  follow a relevant exchange, such as a memory read or an actual or proposed tool call. Match it to the data used,
  who controls those data, the security boundary, the interface and the supporting evidence,
  and identify what the diagram or evaluation harness fails to show
claimPatternRefs:
  C.30.TFS-REL when an E.18 flow relation is being used,
  A.6.M module-relation repair for tool, API, or interface relation claims,
  A.10 for bounded source-to-use reliance, G.6 for citable provenance paths, or B.3 only for a named assurance claim,
  C.24 for call planning after the action or option is fixed, E.16 for autonomy budgets and enforcement, A.20 for internal-constraint checks in transformation flow, or A.21 for gate decisions; use the defining pattern for any separate tool-call authority claim
stop condition:
  ASV contains only the structural-view record; evidence sufficiency, assurance, gate, autonomy, and tool-call authority claims use their applicable patterns
```

For a tool call that publishes a result, distinguish permission to call the tool from authority to approve publication. The agreement may delegate the decision to the service, reserve it to another participant or require joint approval. Recover the governing terms and the acts they require. Check execution separately.

Structural AI-agent security is architecture structure when these structure kinds change the next architecture move. When the claim is instead about latent representation, decoding, or effect adequacy, keep the phrase as a reduced-use source cue and use the applicable representation, decoding, or effect-adequacy pattern.

**Generated code-agent relation graph.** A probe output can supply a diagnostic description or representation. To claim an architecture structural view, establish its description identity, selected-structure subject and E.17.0 conformance. Recover relation meanings and the source basis for the claims being made. Distinguish observed, inferred or unknown relations and unexplored regions where that distinction changes the use. If the extractor found calls and the designer identified a missing dependency on shared data, the completed map can support a change review. The designer’s contribution is the dependency they identified and supported. Verifying supplied edges is a different contribution. Add a source-return condition when hidden distinctions matter. Claims about an agent's internal belief or the safety of a code change need their own grounds.

Keep the code and the question fixed. The first map shows that two processes write to the same store. A later map omits one of the writes. The source still contains both. Check whether the later answer was meant to include both and whether the record of the first inspection was still available. If the retained observations identify both writes and the same store, the reviewer can derive the shared dependency even without the later map. If the unseen part could contain either a write or no write by the second process, the observations alone leave that dependency open. In comparing actual reports, supplying files that show both writers together can change the observations as well as who selects them. Neither the derivation nor another reader’s report establishes what the original author remembered ([§4.8](https://fpf.tools/C.30.ASV:4.8)).

**Neural-network block replacement.** For a neural-network modification, such as substituting an attention block or changing MoE path selection, recover which selected structure or relation changes and use `C.30` for its architecture relevance. Follow what reaches each block, which paths can carry its output and which interface commitments still hold. Match those connections to what the description shows or omits. Identify the affected characteristic and how the source supports the claim where they matter to the change. Establish any separate decision or evidence conclusion under its own rule; a modification need not assert every one of these claims.

In each case, return to [the selection of structures](https://fpf.tools/C.30.ASV:4.5) if the proposed change or the required conclusion changes.

