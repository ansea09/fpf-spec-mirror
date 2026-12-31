---
chunk_kind: "child"
pattern_id: "A.3.4.P"
pattern_title: "Transformation Wording Repair: Recover Objects and Claims"
section_id: "A.3.4.P:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.4.P/A.3.4.P__006_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.3.4.P — Transformation Wording Repair: Recover Objects and Claims"
  - "A.3.4.P:5 — Archetypal Grounding"
line_start: 15713
line_end: 15755
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.3.1"
  - "A.3.2"
  - "A.3.3"
  - "A.3.4"
  - "A.6.0"
  - "A.6.1"
  - "A.6.5"
  - "A.6.F"
  - "A.6.M"
  - "C.2.1"
  - "C.2.P.DR"
  - "C.27"
  - "C.27.TA"
  - "C.29"
  - "C.30.ASV"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.MOVE"
  - "E.17"
  - "E.18"
  - "E.18.2"
  - "E.20"
  - "E.24"
  - "E.8"
  - "F.19"
keywords:
  - "actual subject facts"
  - "and continuity rule"
  - "and other neighboring claims through exact governors"
  - "and routing flow structure"
  - "boundary"
  - "distinguishing performed-work or other direct actor-side claims from differently typed influence sources"
  - "evidence"
  - "method"
  - "publication"
  - "representation"
  - "transformation ontic precision restoration. Repairs change-situation wording by grounding any actual U.Transformation in its changed referent"
  - "work"
---

### A.3.4.P:5 - Archetypal Grounding

#### A.3.4.P:5.1 - Refrigerator functional diagram

A design reader wants to trace the connections on a single-stage vapour-compression schematic. Its arrows show the refrigerant path. Its caption says, “The refrigeration circuit moves heat through the cycle.” An operator may read the same words while asking whether heat actually left the compartment during a particular interval.

For the design reader, identify the compressor, condenser, expansion and evaporator loci and their connections in the selected `TransformationFlowStructure`. The same schematic can describe a unit that stood idle throughout the operator’s interval. To relate the schematic to the installation, check what the arrowheads mean in the drawing and follow the actual connections at the evaporator. In normal operation the refrigerant circulates. Heat can enter it there from the compartment and leave it at the condenser. For the operating question, establish whether heat left the compartment during that interval. To credit the circuit, check the transfer from the compartment to the evaporator (§5.5). Where the use of the caption is unknown, retain those readings until the surrounding account or the recipient identifies the intended claim.

#### A.3.4.P:5.2 - Neural-network block

Source wording says: "The attention block transforms activations in the model pipeline."

For design, try “The diagram assigns the activation update to the attention block.” For an actual run use §4.4 and establish any claimed Work-to-activation connection. Tensor shapes and changes require the corresponding port, signature or operation relations. Keep the designer, toolchain and any claim about their influence distinct. An account of an admitted attention Method can qualify under A.3.2. Use C.29 for its mathematical representation, E.18 for a pipeline modelled as a flow structure and the applicable evaluation method for a benchmark or ablation.

#### A.3.4.P:5.3 - CRISPR editing workflow

Source wording says: "The guide-selection workflow changes the target gene."

Repair: the target-gene edit is only a candidate `U.Transformation` until the biological referent, edit boundary, boundary conditions, actual sequence and direct-relation facts, and reidentification rule establish one occurrence. Guide selection may be method, method description, work plan, evidence-facing table, or performed lab work according to the current claim.

#### A.3.4.P:5.4 - Evidence path near a plant change

Source wording says: "The evidence path lets the valve-change flow proceed."

Repair: identify the action meant by *proceed* and the condition the evidence is claimed to satisfy. Apply the governing rule to the available facts, and use `A.22.CGUS` if availability or ordering remains unclear. Preserve any established `A.10` provenance relation for the named claim. Use `A.3.4` only if an actual valve-change occurrence is also asserted.

#### A.3.4.P:5.5 - Filled minimal repair note

```text
TransformationWordingRepair:
  EncounteredWording: "the refrigeration circuit moves heat through the cycle"
  WorkingConcern: the design reader needs to locate the four stages in the supplied schematic and follow their connections.
  RecoveredEntityOfConcern: `RefrigeratorHeatTransferFlowStructure-1`, the selected `TransformationFlowStructure` over the compressor, condenser, expansion, and evaporator transformation loci.
  ActualTransformationDisposition: no actual occurrence claim is made; the current object is the selected `RefrigeratorHeatTransferFlowStructure-1`.
  NeighboringClaimAndExactRelation: the arrows in the supplied schematic connect the four named loci in refrigerant-flow order. The operator’s question also requires evidence of heat leaving the compartment during the specified interval.
  GoverningPattern: `E.18` governs `RefrigeratorHeatTransferFlowStructure-1`; use `A.3.4` when a claim about an actual component occurrence needs its basis established.
  RetainedUse: "circuit" may remain ordinary domain wording for `RefrigeratorHeatTransferFlowStructure-1`; the source's heat-transfer claim remains unresolved.
  StopOrReturnCondition: use the selected structure for the recovered structural question; if the receiving use needs the heat-transfer claim, recover its participants and relation under the relevant subject rules. A later actual-occurrence claim still needs the A.3.4 occurrence basis.
  RemainingReaderUse: use `E.18` for `RefrigeratorHeatTransferFlowStructure-1`; open the applicable subject pattern when an additional claim is needed.
```

For the designer, the repaired caption reads “Follow the refrigerant from the compressor to the condenser, through the expansion device to the evaporator, and back to the compressor.” If the supplied drawing shows only the four positions, identify them and obtain the connections before claiming a path. To decide whether the evaporator removed heat over the interval, use a directional measurement or a model connecting the observed conditions to that transfer. An energy balance on the compartment can give the net transfer to the evaporator if the change in stored energy and all other transfers are known. To detect a shorter episode of removal even if a reverse flow could cancel it, look for observations within the interval. For example, if the only transfers are a known heat gain and heat leaving through the evaporator, subtract the increase in stored energy from the gain. Check for other transfers, such as warm goods brought in. A steady temperature alone can be consistent with removal balancing a heat gain. A compressor can run with the evaporator out of thermal contact with the compartment. Its motor log alone leaves the operator’s question open.

