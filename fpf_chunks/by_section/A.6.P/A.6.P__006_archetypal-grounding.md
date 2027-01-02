---
chunk_kind: "child"
pattern_id: "A.6.P"
pattern_title: "Relational Precision Restoration - Recovering Direct Relations from Under-Specified Claims"
section_id: "A.6.P:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.P/A.6.P__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.P — Relational Precision Restoration - Recovering Direct Relations from Under-Specified Claims"
  - "A.6.P:5 — Archetypal Grounding"
line_start: 25491
line_end: 25544
dependencies:
  - "A.1.SCR"
  - "A.1.STM"
  - "A.10"
  - "A.3.4"
  - "A.6.0"
  - "A.6.5"
  - "A.6.B"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "A.6.RSIR"
  - "C.2.1"
  - "C.29"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.ROLE"
  - "E.17.0"
  - "E.24.PUB"
  - "F.18"
  - "F.9"
keywords:
---

### A.6.P:5 - Archetypal Grounding

#### A.6.P:5.1 - Physical assembly and repeated occurrences

A maintenance note says `replacement bearing is linked to Pump_P`.

Is the bearing fitted or only reserved as a spare? Identify the bearing `Bearing_B` and the pump `Pump_P`. Match the note and any maintenance order to the assembly by part identifiers and dates. Use an inspection or installation evidence to establish whether the bearing was fitted at the time in question. For a claim of continuous installation, check for removal or replacement. If the evidence covers only the inspection, limit the claim to that occasion. The candidate claim for an established interval is `Bearing_B is part of Pump_P during Interval_T`. Select the intended direct parthood reading under A.14 and its applicable subject rule. Where that predicate and the case facts already settle the receiving question, state the assertion and stop; an installation history or occurrence identifier is not required merely to report current parthood.

**Count episodes when the maintenance question calls for them.** Bearing B was removed from pump P and installed again. Suppose removal closes an installation episode under the plant rule (A.6.REL §5.2). Under that rule, an inspection showing B installed before removal and the record of its reinstallation establish at least two episodes for the same B and P. For an exact count check for other removals and reinstallations over the interval. Where the plant supplies only the two operations and no rule for identifying an episode, report the removal and reinstallation and leave the episode count open. For repeated typed use, identify the actual plant rule and declare its participant meanings under A.6.5.

If the adopted construction rule makes installation Work constitutive, identify that independently admitted Work and its declared identity contribution. Database rows, diagram edges, assertions, and declaration components retain their own identities and do not supply the obtaining or recurrence rule. Use C.29 for any separate question about what the mathematical representation stands for or what it lets you infer, such as which episodes the count covers. A separate relator is needed only if the direct ontology identifies and justifies it.

#### A.6.P:5.2 - Clinical evidence use and negative reliance

A care note says `the measurement supports the dose change`.

What would make this particular measurement evidence for the proposed action? Identify the result stated by the measurement-result episteme, the claim about the dose change and the rule that lets that result count for or against this claim under the present conditions. Recover the measured characteristic and applicable range; `C.16` governs measurement construction and applicability. The direct rule for the dose-change claim determines what the result warrants about it. Use `A.2.4` for evidence-use classification and `A.10` when the source-to-use account must remain replayable. Identify measurement Work or a WorkPlan only when the receiving question needs those separate claims, under A.15.1 or A.15.2 respectively. The broad predicate is not replaced by a universal support relation.

If current evidence refutes the dose-change assertion or leaves reliance unresolved, the receiving evaluation records that posture. It does not create a negative world-side measurement, treatment, or evidence occurrence. A fresh publication of the same measurement-result episteme changes availability, not the measured condition or evidence relation by itself.

#### A.6.P:5.3 - Episteme correspondence and representation

Two teams say `the models are aligned`, and one tool draws an edge between their model nodes.

Model epistemes `DesignModel_E` and `MaintenanceModel_E` have `EntityOfConcern` `PumpAssembly_P204` and effective reference schemes `CAD-Part-Scheme-v7` and `Asset-Register-Scheme-2026Q2`, respectively. `AlignmentEdge_17` joins nodes labelled `BRG-6204` and `bearing-4471`.

**Structure decision.** No established model-use structure changes either label's reading or whether replacement approval may use the pairing. Add no `BoundedModelUseStructure`; a diagram boundary is not evidence.

**Needed sentence.** `For bearing-replacement planning on PumpAssembly_P204, CAD-Part-Scheme-v7 label BRG-6204 and Asset-Register-Scheme-2026Q2 label bearing-4471 denote the same installed bearing.` This is a candidate claim, not yet a fact.

**Edge meaning.** Under the selected graph convention, `AlignmentEdge_17` expresses the candidate sentence. Its presence does not establish one referent or a Bridge occurrence. Use C.29 only if a separate mathematical representation or transfer question remains.

**Adjacent reading.** Suppose the mapping test reports a pass for 97% of the pairs. Use `C.16` to establish what was tested and how the percentage was obtained. If approval relies on that result, classify the evidence use under `A.2.4` and use `A.10` when its source-to-use basis must remain replayable. The percentage does not establish the needed sentence.

**Result.** Bearing-replacement approval is not yet supported. First recover what each label designates under its reference scheme and the grounding or identity evidence for those referents. If the applicable designation and subject-identity rules establish one independently identified bearing, return that bounded identity claim; it does not by itself authorize replacement. If the labels designate different referents, or a kind and an individual, revise or reject the candidate claim as warranted. Keep missing interpretation or evidence explicit. Return `A.6.RCD missing-governor` only when the remaining predicate or a required applicability or identity rule is absent, naming that gap and the affected use.

**Representation boundary.** The edge and endpoint positions represent the assertion and its participants under the graph convention. Their interpretation makes the claim readable; the designation and subject-identity evidence decide its truth. Neither shared labels nor a visible edge establishes substitutability or an individuated relation occurrence by itself.

When the claim is that both model epistemes concern the same world-side holon, recover each episteme's exact EntityOfConcern or grounding designation plus the observations, trajectory, or identity evidence governed for that holon. A Bridge preserves stated correspondences and losses; it does not prove the common world-side referent.

**Does the model conform to the selected viewpoint?** Recover the model episteme `E` from its claims, EntityOfConcern and effective reference scheme. Establish the exact maintenance viewpoint `P`. A `viewpointRef` or label alone leaves that work open. A.6.P identifies the question. Use E.17.0 §4.4 to test `EpistemeViewpointConformanceRelation(E,P)`.

For example, suppose `P` requires a replacement interval for every installed bearing, without exception. If `E` omits one, it fails this requirement. If a designation leaves it unclear whether an interval covers this bearing, leave the coverage question open until you can resolve it. Conformance requires all five conditions in E.17.0 §4.4. Only then does the pair `<E,P>` determine a positive occurrence. A review selecting `P2` tests `<E,P2>` separately.

Selection, construction history (including queries, transformations or projections), assertion, evaluation, representation and publication cannot by themselves establish conformance. Add an occurrence designator when later work must distinguish, refer to or reuse that occurrence. Use E.17.0 for a separate `U.View` question. Identify evidence, actual Work and its grounds when those claims matter.

#### A.6.P:5.4 - Method, Work, system-role objects, and agency

The sentence `the inspection method checks Pump_P` may remain ordinary metonymy under F.19. For a separate claim about actual inspection history, recover the following case. The source basis says that admitted `System_S` has the A.13 core for inspection: it is independently classified under local kind `InspectorSystemRole` and holds obtaining `InspectionAssignment-17` of declared `MaintenanceInspectionAssignment` species for the stated scope and window. A.15.1 then independently admits `InspectionWork_W` and its `enactsMethod(InspectionWork_W, InspectionMethod_M)` relation; the examination relation separately connects the Work to `Pump_P`. The service order commissions this examination of Pump_P under InspectionAssignment-17. Its execution report identifies InspectionWork_W as that examination. On these facts F.6 establishes `performedUnderAssignment(InspectionWork_W, InspectionAssignment-17)` and checks the already recovered performer against the holder. If the deciding F.6 fact were missing, attribution would remain unresolved; contrary facts would refute that attribution. The independently admitted Work remains in either case. Taxonomy episteme and reference scheme may interpret the assertion but are not assignment participants. `System_S` performs `InspectionWork_W`.

#### A.6.P:5.5 - Formal reduced case

`3 < 5` states an ordinary mathematical comparison. The numerals designate values and the sign expresses the less-than predicate under familiar arithmetic conventions. No separate representation or transfer question remains, so C.29 requires no additional account. If a later use introduces one, explain the correspondence it needs. The present use requires no explicit occurrence identity and can stop at the assertion. A tool's graph edge, tuple or reifier represents that content without constituting the relation.

