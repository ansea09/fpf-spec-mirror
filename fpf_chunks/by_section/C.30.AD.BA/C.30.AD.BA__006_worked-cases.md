---
chunk_kind: "child"
pattern_id: "C.30.AD.BA"
pattern_title: "Built-Asset Architecture Description and Reference Designation"
section_id: "C.30.AD.BA:3"
section_title: "Worked Cases"
source_path: "FPF-Spec.md"
output_path: "by_section/C.30.AD.BA/C.30.AD.BA__006_worked-cases.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.30.AD.BA — Built-Asset Architecture Description and Reference Designation"
  - "C.30.AD.BA:3 — Worked Cases"
line_start: 83890
line_end: 83921
dependencies:
  - "A.1"
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.5"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.20"
  - "A.21"
  - "A.22"
  - "A.3.4"
  - "A.6.F"
  - "A.6.M"
  - "A.6.P"
  - "A.6.RCD"
  - "A.6.REL"
  - "A.7"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.2.1"
  - "C.27"
  - "C.27.TA"
  - "C.28"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.TFS-REL"
  - "E.17"
  - "E.17.0"
  - "E.24.PUB"
  - "F.18"
  - "G.11"
keywords:
---

### C.30.AD.BA:3 - Worked Cases

#### C.30.AD.BA:3.1 - Hospital ventilation and fire compartmentation

The hospital engineer needs to assess smoke control under a proposed ventilation change. For each operating mode, check which rules and agreed acceptance criteria apply. Use the operating scenarios to locate the compartment boundaries involved and the flow or separation specified at each one. Where the proposal adds a prediction, identify what observation would test it for that mode and configuration. Work back to the physical connections and permitted control actions on which that function depends, then find descriptions of those features for the same design. Here the IFC publication, fire-compartment and ventilation-flow views, equipment register and control information serve different parts of that inquiry.

The engineer names the hospital facility as `builtAssetRef`, recovers the actual subject relations and fire-compartment, ventilation-flow, equipment-module, and control structures, and cites an obtaining `ArchitectureRelation` only if its C.30 predicate holds. Required or proposed content remains in a bounded architecture claim. Each used architecture description has its ClaimGraph, one EntityOfConcern, and effective reference scheme; each claimed structural view additionally has a viewpoint and independently obtaining E.17.0 conformance relation.

The IFC publication supplies a source-to-use path for the spatial and equipment descriptions while its representation, publication occurrence, form, and carrier stay separate. The telemetry episteme has a currentness boundary and can support separately governed operating-state claims; it is not itself the control structure, an architecture relation, an actual physical transformation, or architecture evaluation.

An air-handling unit has a product-aspect designation and a location-aspect designation. Each designation use names its scheme, selected structure, designated entity, qualification window, and direct relation when one obtains. To find which unit occupied that location on the inspection date, compare installation and replacement records with the identifiers on the inspection record. Establish or cite the correspondence for that time. The same location may house a different unit today. The product structure and the location structure remain distinct.

For each required mode, trace proposed paths across each required compartment boundary. Compare what each proposed control can change on those paths with the separation or flow specified for the mode. Check availability, timing and effect together. To conclude that every admissible arrangement can serve a mode, establish that at least one is admissible and that all meet its requirements. For a common design, check that one arrangement can serve all required modes and that the available signals permit the required control actions in time. To identify the actual mechanism, distinguish the arrangements whose mechanisms differ. For a claim about the installed system’s capability, establish its configuration to the extent needed. If the evidence leaves alternatives, show that they cover the installation and that the capability follows in each, including any common response needed while modes or configurations remain indistinguishable to whoever must act (§2). For an account of a past event, establish which mode and paths were involved then. The separate energy comparison retains its own unit, period and measurement basis.

**What can the energy reading establish?** Live air-handling telemetry and the energy-use view also serve a second commission, a bounded comparison of consumption.

For the energy use, one current `C.16` measurement-result episteme attributes `112 kWh ± 4 kWh` electrical-energy consumption to air-handling unit `AHU-3` over a declared 24-hour commissioning window. It names the measurand, Characteristic, Scale and unit, method and model, calibration basis, dated measurement Work, time stance, and uncertainty. Its source-to-use path cites the meter telemetry and source edition; its `G.11` currentness condition limits use to the named sensor, calibration, model editions, and validity window and reopens that use when one changes.

If the engineer claims that the control revision will reduce the daily consumption rate, the action-guiding temporal claim enters `C.27` with the intervention, window, resistance or cost, evidence or assumption relation, supported use, unsupported use, and reopen condition. For the causal claim that the control revision produces the reduction, `C.28` additionally governs the causal-use class, support basis, supported use, unsupported use, and verdict. `C.27` temporal adequacy does not establish a causal intervention effect, and `C.28` does not replace the `C.16` measurement result, `C.27` temporal claim, or `G.11` currentness boundary.

`A.10` and `B.3` still govern material reliance and assurance. With no comparable baseline given, the reading supplies the reported commissioning-window consumption, not a conclusion that consumption fell. To assess sustainability, smoke control or the adequacy of the architecture, obtain the evidence for those claims separately.

**What does a link to a storey mean?** In a model exchange for this facility, the team needs to count the modelled curtain walls and to find each storey affected by work on one wall. For each entry read the IFC relation. One wall can be [assigned to one storey](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/IfcRelContainedInSpatialStructure.htm) and [referenced by several others](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/IfcRelReferencedInSpatialStructure.htm). In the agreed model scope, start from the wall occurrences. Count each once using its model identifier, even if several storeys refer to it. Check how the model identifies the same wall across files before combining counts. For the work, follow the references as well and check the actual extent and access required. To find which components an assembly includes, look for a [whole–part relation](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/IfcRelAggregates.htm) or another explicit account of its components. If an import turns all three relations into links marked “belongs to”, return to the source before using those links to infer composition. The installation needs its own check (§2.3).

#### C.30.AD.BA:3.2 - Bridge inspection twin

A bridge operator wants to know whether a strain reading warrants inspecting a particular connection. Before combining a design, an inspection record and a simulation, establish what they describe in common. Locate the recorded sensor on the as-maintained bridge, identify the member and connection its reading can bear on, and check which configuration the proposed comparison describes. A matching label in the original design and the monitoring display gives the operator a place to start that search.

A bridge operator combines an as-maintained geometry model, structural-member view, inspection history, strain telemetry, and a simulation view. The bridge remains the built asset across model editions. The structural-member and sensor-placement structures are selected explicitly; each description keeps C.2.1 identity and each claimed view E.17.0 conformance. Inspection and telemetry claims retain their evidence, grounding, source-use, and currentness relations. A revised simulation model retains the same C.2.1 episteme identity when its claim content, EntityOfConcern, and effective reference scheme are unchanged. Otherwise identify another episteme; assert an `EpistemeEditionRelation` only when its historical-continuation predicate obtains. Assess any declared lineage or continuity claims separately for the intended reuse.

When the operator compares an original design description with the as-maintained geometry, inspection history, and live telemetry, `designRunSeparationUse` cites the design-side and run-side descriptions, the design, inspection or maintenance Work claimed, the sources and currentness conditions needed by the comparison, and any separately governed design-to-realization correspondence. `actualTransformationRefs` remains absent unless a repair or other physical change satisfies A.3.4. Apply the inspection criterion for this configuration to the reading with its uncertainty. The inspection rule may already require action on that uncertainty. When the rule leaves a choice unresolved, trace its application back to the first uncertain input. A record of a sensor relocation may settle which member the reading concerns while leaving the measurement uncertainty unchanged. If the evidence still falls short, report the open choice and follow any applicable instructions for that situation. A successful data-exchange check, recent sensor sample, simulation result, polished dashboard, or local design/run classification cannot by itself establish that the bridge architecture is adequate or that design and realized objects are identical.

