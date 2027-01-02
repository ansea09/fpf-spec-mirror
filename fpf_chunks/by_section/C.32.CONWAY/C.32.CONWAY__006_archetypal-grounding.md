---
chunk_kind: "child"
pattern_id: "C.32.CONWAY"
pattern_title: "Architecture-Influence and Transformed-Architecture Correspondence"
section_id: "C.32.CONWAY:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.CONWAY/C.32.CONWAY__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32.CONWAY — Architecture-Influence and Transformed-Architecture Correspondence"
  - "C.32.CONWAY:5 — Archetypal Grounding"
line_start: 91462
line_end: 91569
dependencies:
  - "A.10"
  - "A.12"
  - "A.13"
  - "A.15.1"
  - "A.19.CPM"
  - "A.2.1"
  - "A.22"
  - "A.3.4"
  - "A.3.4.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.3"
  - "C.11"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.TFS-REL"
  - "C.32"
  - "C.32.ACS"
  - "C.32.FAIL"
  - "C.32.MLAO"
  - "C.32.MWA.PP"
  - "C.32.PAD"
  - "E.18"
  - "E.18.NET"
  - "F.6"
  - "G.5"
  - "U.Structure"
keywords:
  - "Conway’s law"
  - "architecture influence"
  - "correspondence"
  - "design organization"
  - "mirroring"
  - "qualified pair"
---

### C.32.CONWAY:5 - Archetypal Grounding

#### C.32.CONWAY:5.1 - Who could move the calibration into the probe?

An instrument has a probe and a display. The probe sends raw readings. The display applies a calibration and presents the result. A replacement probe needs a new calibration. The developers repeatedly change the display software. Could a new probe instead send corrected readings so that the display could stay the same across replacements?

The organization chart shows a probe group and a display group. Trace the last change. The display group wrote the code for the screen, but a specialist from the probe group also supplied a calibration routine inside the display. Neither group had authority to revise the meaning of the number sent across the interface. The teams’ recurring calls about the display build suggest where to look. The build history identifies the routine. The release records reveal a dependency missing from the module list. The display group had to wait for each new version of the routine.

The instrument must apply the correction exactly once. Consider the two possible locations for the correction. If each could decide alone whether to do so, both could apply it or both could omit it. Two allocations meet the one-correction requirement. Copy just the probe team's choice from one allocation to the other. It fails. The two allocations differ on who corrects the reading. Settling whether the probe corrects it makes the display's duty clear in either design. This lets the teams develop either allocation under its own agreement. It leaves neither team free to reverse that choice alone afterwards. The present specification fixes one allocation. Both groups can follow it without calling each other about the allocation. To explain why they never explored the other, check who set the specification, which alternatives were considered and who could reopen it. The existing interface might also reflect a genuine limitation of the probe.

Suppose the probe can perform the correction. A design review covers each module separately and accepts only proposals that retain the old interface. The two groups have no other route to propose a joint revision. Under those conditions neither group can bring the alternative through review. The system architect proposes a stable interface for corrected readings. The project charter lets the organization architect authorize joint trials. Exercising that authority, the architect keeps the module assignments and lets the groups try revisions to the interface together. Designers from both sides can now examine the same prototype and decide together whether the allocation works. Their proposal would still fail the old review. The review board changes its rule so it can examine the two revisions together and authorize a new interface if the instrument passes its tests. Enabling joint exploration is the inverse maneuver. Changing the review lets an explored alternative be adopted. If only the probe gets the new routine and the display still corrects its input, the instrument applies the correction twice.

The designers agree on units, range and an exception signal. The display group publishes a compatibility test that probe developers can run without waiting for a display release. An engineer helps the probe developers use it on their first change. If the second change still needs the engineer, find out whether the team lacks a skill, the test is unavailable or the specification leaves another choice open. Only the last finding calls for settling that choice together.

After agreement, can a probe group replace its calibration independently? Try a replacement with the agreed units and range. Check which changes the display still needs. Then try a probe outside that range. Who will detect the exception and bring both designers back to the decision? Return to [§4.1.1](https://fpf.tools/C.32.CONWAY:4.1.1) if the new arrangement hides a different dependency.

#### C.32.CONWAY:5.2 - Can two research groups change how a theory is divided?

One group explains the production of a signal. The other explains its detection. Each uses a single arrival time to connect the two accounts. Both teams may revise their explanations within that convention. A rival account needs a distribution of arrival times. Who can ask what would change in both explanations, and how could the two groups test their joint prediction?

A joint inquiry can give the authors a way to develop that alternative. Making one group responsible for both explanations is another possibility. If an existing review already considers changes of the shared quantity and can secure both revisions, a further meeting may add nothing. The relation in the theory is the use of a quantity with agreed meaning in both derivations. The corresponding organizational question concerns the exchange needed to revise them. The truth of the prediction still needs its own grounds ([§4.1.1](https://fpf.tools/C.32.CONWAY:4.1.1)).

#### C.32.CONWAY:5.3 - Does qualification require a joint test?

**A separate constraint on production.** A product-family team wants independently replaceable field modules. It identifies the changed referent as `ProductFamilyFieldModuleBoundary@2026Q3`. The influence side is the obtaining C.30 `ArchitectureRelation(ManufacturingCertificationSystem@Plant-A, BatchLineSharedEvidenceStructure@Current)`. The transformed side is the obtaining C.30 `ArchitectureRelation(ProductFamily@Current, FieldModuleBoundaryStructure@Current)`. The exact holons and selected `U.Structure` participants remain visible, and any desired replacement structure stays only in a separate `ArchitectureClaim`. No direct architecture-influence kind or predicate has yet been recovered, so the team keeps the pairing as a provisional independent-change pressure with `missing-governor`. To decide what could make modules independently replaceable, the team follows one permitted replacement through the certification and acceptance conditions. If separate qualification suffices, changing the shared test setup may free the boundary. If joint qualification is compulsory, a replacement must preserve it or obtain an authorized change. Evidence of a later implementation is needed to report which arrangement was used.

**Recovering the Plant-A constraint.** A request asks for independent field-module replacement. Trace a replacement with the field crew or work through the service plan. Establish what must keep working, what else the crew can remove and how long it can wait for qualified parts. These answers tell the designers which dependencies would obstruct service. Read the current replacement instruction and test procedure. Trace a prior change in the test records, or work through a proposed replacement if none has been made. After one module changes, which other modules must be present, which evidence can be reused, and who can accept it? Locate the clause that specifies which test results are acceptable. Check whether the clause requires a joint test, allows prior evidence for the changed pair or accepts separate results. If the rule or its application remains unclear and the answer matters, ask the approving party, where reachable, which provision governs this replacement. Suppose the test procedure evaluates an interaction across the current module boundary and the applicable certification rule consumes that joint result. For the replacement to qualify, the team must produce or cite evidence of that interaction that the rule accepts for the changed pair.

A manufacturing-cell candidate must supply a qualified way to obtain the needed joint evidence with less shared work. A product-boundary candidate can place the interacting parts within one independently replaceable unit and check what that larger unit costs the field user. A joint candidate changes the interface and qualifies the corresponding separate test. With batch qualification retained, check whether the crew can still obtain and replace a single module in time without disrupting the services identified above. Check whether the request was for separate replacement in the field, separate qualification at the plant or both. Report any departure and check what the parties agreed before adopting the design. Follow each proposed change through production, test, acceptance and replacement before treating its benefit as established.

If the shared test exists for the convenience of the present fixture, independent provision may be possible without changing the product boundary. Suppose a qualified service can supply the required joint result within the field deadline under either account of the old fixture. The team can arrange that service on its terms. If the old qualification still covers the change, check whether a new test is needed at all. Replacing the joint result with two separate tests would require establishing what the certification rule accepts. The fact that past tests were shared settles neither that rule nor the reason for the old fixture.

**What can we record before we know why the plant tests the pair?** In the [frame from §1](https://fpf.tools/C.32.CONWAY:1), the two current architectures are known. The proposed link between them is still open. The four possible changes give the team a starting point for developing alternatives.

```text
ArchitectureInfluenceTransformedArchitectureCorrespondenceFrame@Project:
  intendedCorrespondenceUse: prepare architecture candidates for independent field-module replacement
  claimScopeRef?: product-family module-change architecture claims
  synthesisQuestion: which source-side, product-side, joint, or bounded-mismatch change can support independently replaceable field modules?
  changedReferentRef: ProductFamilyFieldModuleBoundary@2026Q3
  influenceSourceSelectedStructureMap[]:
    - influenceSourceHolonRef: ManufacturingCertificationSystem@Plant-A
      influenceSourceArchitectureRelationRef: C.30 ArchitectureRelation(ManufacturingCertificationSystem@Plant-A, BatchLineSharedEvidenceStructure@Current)
      influenceSourceArchitectureClaimRef?: omitted — the obtaining relation and current structure are enough for this use
      structureKindRef: BatchAndEvidenceResponsibilityStructure
      selectedStructureRef: BatchLineSharedEvidenceStructure@Current
      contributionToCandidatePressure: shared qualification may require retesting other modules after one is replaced
      architectureCharacteristicPressure: provisional independent-change pressure
      sourceReturnCondition: missing-governor — recover the direct architecture-influence kind and predicate
  transformedHolonRef: ProductFamily@Current
  transformedArchitectureRelationRef: C.30 ArchitectureRelation(ProductFamily@Current, FieldModuleBoundaryStructure@Current)
  transformedArchitectureClaimRef?: omitted — the obtaining relation and current structure are enough for this use
  transformedSelectedStructureMap[]:
    - structureKindRef: ModuleBoundaryStructure
      selectedStructureRef: FieldModuleBoundaryStructure@Current
      requiredStructureContribution: permit independent field-module replacement
      architectureCharacteristicPressure: provisional independent-change pressure
  correspondenceClaims[]:
    - correspondenceId: BatchEvidence-to-FieldModulePressure
      influenceSourceArchitectureRelationRef: C.30 ArchitectureRelation(ManufacturingCertificationSystem@Plant-A, BatchLineSharedEvidenceStructure@Current)
      transformedArchitectureRelationRef: C.30 ArchitectureRelation(ProductFamily@Current, FieldModuleBoundaryStructure@Current)
      influenceSourceSelectedStructureRef: BatchLineSharedEvidenceStructure@Current
      transformedSelectedStructureRef: FieldModuleBoundaryStructure@Current
      correspondenceUse: prepare candidates; no exact pair row asserted
      pressureDirection: batch and evidence arrangements may constrain module independence
      provisionalArchitectureCharacteristicHeads[]: independent change for field modules
      receivingUsePatternLocator: C.32.ACS
      sourceReturnCondition: missing-governor — recover the direct influence kind and predicate
  candidateArchitectureConfigurations[]:
    - candidateRef: SourceSideChange@CellAndEvidenceStructures
    - candidateRef: TransformedSideChange@FieldModuleBoundary
    - candidateRef: JointChange@CellEvidenceAndModuleBoundary
    - candidateRef: BoundedMismatch@ExplicitExceptionCost
  evolutionWindowRef: ProductFamilyModuleChange@2026Q3
  evidenceRefs?: current batch-line evidence-structure and field-module boundary records
  nextQuestionPatternLocator: C.32.ACS
```

This first account asserts no influence occurrence or exact pair row. The positive case below uses independently established relation and performance facts.

| Grounded working case | Acting and performance facts | Influence-source and architecture-pair facts | Candidate work | Stop or return |
|---|---|---|---|---|
| Product family and manufacturing system | The product referent and bounded A.3.4 transformation are identified independently when actual change is claimed. The admitted manufacturing and certification Systems jointly perform dated architecturing Work, each through its basis: A.13 first, independent A.15.1 Work admission second, and F.6 afterward only for precise assignment-bound attribution; the direct Work-to-change relation remains separate. | One obtaining C.30 `ArchitectureRelation` connects the manufacturing-and-certification holon to its shared batch-line evidence structure; another connects the product-family holon to its current field-module structure. A Plant-A domain declaration defines the influence predicate between those exact occurrences, and the current acceptance rule requires fresh evidence through that line when either module is replaced. Neither architecture-bearing holon nor architecture relation is inferred to be a performer. | Prepare manufacturing-cell change, a product boundary that keeps the required joint test within one independently replaceable unit when its field cost is acceptable, joint change, and bounded batch exception. | Stop at candidate preparation. Handle product choice or architecture decision under `C.11` or `C.32.PAD`; factory Work authorization through its direct authority or permission relation or an `A.21` gate; and certification evidence or assurance through `A.10` or `B.3`. |
| Organization designing and operating a service platform | Each acting team or organization is used through its admitted `U.System` identity; any actual design or operations Work points to its basis: A.13 first, independent A.15.1 Work admission second, and F.6 afterward only for precise assignment-bound attribution. | Communication, deployment, test, and approval structures influence one service-platform architecture pair through their direct relations. | Prepare a service-boundary, platform-mediation, or bounded-coordination-cost change. If responsibility retargeting is proposed, name the exact responsibility predicate and old and proposed participants; use `missing-governor` only if no applicable predicate exists. | Stop before an organization-redesign decision or authority claim and apply the exact predicate and test for that claim. Use `G.5` for selected-set result declaration and `C.32.PAD` for an architecture decision. When publication is current, use E.24.PUB for the occurrence, form, carrier, audience, bounded use and availability, and E.17 when a source-backed face and source return are needed. |
| Review method influencing authored work products | The method description does not act. When review is performed, recover every precise performer's A.13 core and independently admit the review Work under A.15.1; add F.6 only when precise assignment-bound attribution is current, and state any Work-to-change relation separately. | The review-method or evidence structure influences the authored-section architecture through its exact method-use, evidence-scope, or project influence relation. | Plan who will handle exceptions and which evidence they can examine, change the Method step, change the work-product structure, or reject the automation candidate. | Stop before method-governance or publication claims. For method use, apply the direct predicate and the pattern that defines and tests it. For publication, use E.24.PUB for the occurrence and audience availability, and E.17 when a source-backed face and source return are needed. Use `G.5` only when selected-set result declaration is current. |
| Instructional system changing learner capability | Each instructor or instructional organization is used through its admitted `U.System` identity; any actual teaching Work points to its basis: A.13 first, independent A.15.1 Work admission second, and F.6 afterward only for precise assignment-bound attribution. | What can the learner now decide and do independently ([A.2.2](https://fpf.tools/A.2.2:3))? For an architectural explanation, identify the learner or other system whose organisation is at issue. What arrangement of its parts supports the performance? Establish any change in that arrangement separately from a change in demonstrated ability or available help. | Propose changes to the curriculum, the assignment of feedback work, the scope of evidence or the cohort. A changed cohort can change whose capability is being assessed. | Stop before educational policy, evidence-sufficiency, or ethical-mediation claims; state them under the exact policy predicate, `A.10`, or `D.4` respectively. |
| AI-agent toolchain changing project work products | An admitted execution System performs any actual tool-call or authoring Work through its basis: A.13 first, independent A.15.1 Work admission second, and F.6 afterward only for precise assignment-bound attribution. | Toolchain control and evidence-refresh structures influence the transformed work-product architecture through exact relations; the toolchain architecture does not act. | Add supervision and refresh, change task decomposition, or keep bounded autonomy with source return. | Stop before safety, gate, release, or assurance claims; use the exact safety predicate, `A.21` for a gate decision, the applicable authority or permission relation for release, and `B.3` for assurance. |

**Exact positive, distributed-performer, and network-local slice.** In one Plant-A domain framework, `PlantArchitectureInfluenceRelations-v3` defines `BatchEvidenceArchitectureConstrainsModuleArchitecture(sourceArchitectureRelation, transformedArchitectureRelation, evolutionWindow)`. Its first participant is the obtaining C.30 `ArchitectureRelation(ManufacturingCertificationSystem@Plant-A, BatchLineSharedEvidenceStructure@Current)`; its second is the obtaining C.30 `ArchitectureRelation(ProductFamily@Current, FieldModuleBoundaryStructure@Current)`. Both occurrences are individuated under A.6.REL because this domain predicate uses them as participants. It applies when replacing either module requires fresh evidence of their joint behavior supplied through this batch line. If another qualified service can supply it, distinguish the joint requirement from dependence on this line. The acceptance rule requires this line throughout `ProductFamilyModuleChange@2026Q3`, so `BatchEvidenceConstrainsFieldModules-17` is the exact obtaining influence occurrence and the EntityOfConcern of `BatchEvidence-to-FieldModules-Row-17`. This case-local predicate and occurrence do not mint a universal Conway relation.

The changed referent is independently identified as `ProductFamilyFieldModuleBoundary@2026Q3`. If the case also claims actual change, A.3.4 independently identifies `FieldModuleBoundaryTransformation-17 : U.Transformation`.

Before the candidate occurrence is called Work, A.13 recovers both collective performers for one shared scope, working situation, and window. The scope is `ProductFamilyModuleChange@2026Q3`; the situation is `PlantAModuleTransitionArchitecturingSituation-17`; and the window is `2026-07-14T09:00:00+03:00` through `2026-07-16T18:00:00+03:00`. `ManufacturingArchitectureTeam-A : U.System` has boundary `ManufacturingArchitectureTeamBoundary-A`, comprising the rostered team members, their manufacturing-constraint decision channel, and the coordination interactions governed by `ManufacturingArchitectureCoordinationMethod-v2`. Its exact case-local action is `ManufacturingBoundaryConstraintAction-17`: select, revise, pause, or escalate manufacturing-feasibility constraints on the field-module boundary. It acts toward `BatchFeasibleModuleBoundaryObjective-17` under the current batch-line capability, shared-evidence, and batch-exception conditions. `CertificationArchitectureTeam-A : U.System` has the distinct boundary `CertificationArchitectureTeamBoundary-A`, comprising its rostered members, certification-evidence decision channel, and the coordination interactions governed by `CertificationArchitectureCoordinationMethod-v2`. Its exact action is `CertificationEvidenceConstraintAction-17`: select, revise, pause, or escalate the certification-evidence obligations attached to the same boundary. It acts under `CertificationEvidenceContinuityNorm-17`, which requires every recommended boundary continuation to retain traceable applicable evidence and requires a hold when a material evidence gap remains. Its relevant conditions are the applicable certification obligations, current evidence links, and open evidence gaps. Neither System boundary includes the product family, either C.30 architecture-relation occurrence, the role-kind descriptions, or the assignment occurrences; neither action is yet called Work.

`PlantArchitecturingSystemRoleKindDomain` contains two exact local agential system-role kinds with independent membership criteria. `ManufacturingArchitectureSystemRole` requires the stable work-facing contribution of manufacturing-feasibility constraint judgment and goal-directed, condition-sensitive regulation toward `BatchFeasibleModuleBoundaryObjective-17`: the holder must select among admissible boundary continuations and revise, pause, or escalate its judgment when batch-line capability or exception evidence changes. `CertificationArchitectureSystemRole` requires the stable work-facing contribution of certification-evidence constraint judgment and corresponding regulation under `CertificationEvidenceContinuityNorm-17`: the holder must select among admissible evidence continuations and revise, pause, or escalate when an obligation or evidence gap changes. `ManufacturingConstraintDecisionTrace-17` shows the manufacturing team comparing two admissible continuations, revising one constraint after new batch-exception evidence, and pausing the unsupported continuation. `CertificationEvidenceDecisionTrace-17` shows the certification team revising the evidence obligation after an applicability change and holding the unsupported continuation pending a missing trace. A.10 evidence-use claims connect those traces and the respective boundary and coordination records to the two criteria. On that basis Plant-A separately classifies `ManufacturingArchitectureTeam-A` under `ManufacturingArchitectureSystemRole` and `CertificationArchitectureTeam-A` under `CertificationArchitectureSystemRole`. The evidence and classifications are independent of the candidate Work and of either assignment. No Grade, autonomy result, characteristic profile, or stronger assurance claim is consumed here.

The two-participant assignment kind `PlantArchitecturingWorkAssignment` is declared under `U.SystemRoleAssignment`. Its `HolderSystemSlot` admits a `U.System`; its local `AssignedSystemRoleKindSlot` uses `PlantArchitecturingSystemRoleKindDomain`; and its predicate says that, for the declared scope, situation, and interval, the holder is selected to supply the contribution defined by the assigned kind to the Plant-A transition-architecturing action. `ManufacturingArchitectureAssignment-17` assigns `ManufacturingArchitectureSystemRole` to `ManufacturingArchitectureTeam-A`; `CertificationArchitectureAssignment-17` assigns `CertificationArchitectureSystemRole` to `CertificationArchitectureTeam-A`. Both teams held their respective assignments without a break throughout the stated window. For each assignment take the entire uninterrupted period over which the rule held for that team and role, including any continuation beyond the work window (A.2.1 §4.3). F.6 uses these very assignments. Had either team been released and reappointed during that time, its presence at both ends of the window would not establish one assignment covering the work.

Only after both A.13 cores are established does A.15.1 independently admit `ModuleTransitionArchitecturingWork-17 : U.Work`. The independently grounded joint performance history records the two actions above as one joint Work occurrence; the Work runs from `2026-07-14T09:00:00+03:00` to `2026-07-16T18:00:00+03:00` and enacts `ModuleTransitionArchitecturingMethod-v3`. A locally declared relation places that Work within `ProductFamilyEngineeringSystem-A` for the stated engineering-system boundary and Work interval. The independently admitted `ProductFamilyEngineeringSystem-A : U.System` is the second participant of that relation. The assignments belong to the required A.13 performer bases; neither those assignments alone nor an F.6 conclusion establishes the Work occurrence.

F.6 then records that `ModuleTransitionArchitecturingWork-17` was performed under each of the same obtaining assignments established in the A.13 cores. The case facts link the exact Work to both assignment occurrences; holder equality holds for `ManufacturingArchitectureTeam-A` and `CertificationArchitectureTeam-A`, and both assignment intervals cover the Work. The Plant-A relation `ArchitecturingWorkChangesModuleBoundary` separately states that this Work brings about `FieldModuleBoundaryTransformation-17`.

This is the A.15.1 `CC-A15.1-17` joint-performer form. Neither a lead assignment nor the architecture pair substitutes for either performer. Taxonomy and scheme epistemes may help interpret an assertion, but they are not assignment participants.

**Network-qualified reading.** A product-development TFS and a production-system-change TFS participate in one selected E.18.NET-conforming network. Its `ProductDevelopmentNetworkRecord-2026Q3` may cite `BatchEvidence-to-FieldModules-Row-17` once in `architectureCorrespondenceRowRefs[]` alongside a separately grounded production or project occurrence. The pair row describes just the relation between two architectures. To add `networkCrossFlowRelationRowRef`, establish that this same influence relates the specified member-flow positions. Resolve exactly one matching row in this edition of the citing record (§4.3). A second record can cite the same pair. Its citation would need its own grounds for that reading.

**Near miss.** A diagram places a factory architecture beside a product architecture and labels the arrow “shapes”. No direct relation kind and predicate govern that pair and use. The frame may retain the pair as synthesis-local pressure, but the exact row and network cross-flow mapping remain absent with `missing-governor`; the diagram does not create an occurrence.

