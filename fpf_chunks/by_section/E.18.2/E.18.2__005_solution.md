---
chunk_kind: "child"
pattern_id: "E.18.2"
pattern_title: "Transformation Flow Mathematical Description"
section_id: "E.18.2:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.18.2/E.18.2__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "E.18.2 — Transformation Flow Mathematical Description"
  - "E.18.2:4 — Solution"
line_start: 139540
line_end: 139657
dependencies:
  - "A.10"
  - "A.15"
  - "A.20"
  - "A.21"
  - "A.3.4"
  - "A.6.0"
  - "A.6.5"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "C.30"
  - "C.30.TFS-REL"
  - "E.17"
  - "E.18"
  - "E.18.1"
  - "E.18.3"
  - "E.18.NET"
  - "U.Episteme"
  - "U.Signature"
  - "U.Transformation"
keywords:
---

### E.18.2:4 - Solution

Write a `TransformationFlowMathematicalDescription@Context` only when the mathematical expression changes how you describe the transformation flow. Name exactly one subject that the expression describes: one E.18 TFS or one E.18.NET network. Keep that subject reference, the mathematical description, any C.29 lens-use judgment, and any E.17 publication face separate.

If a separate representation, transfer or adequacy question remains beyond the sufficient local description, use C.29 and retain its result; add a lens-use record only when the receiving use needs one.

#### E.18.2:4.1 - First-use account

Start with what the recipient wants to infer about the selected structure or network. To choose an expression, trace the result back from its use to the work that supplied it. For a proposed flow, start with what the next operation requires and look for ways to supply it. Follow each contribution forward to see which later results depend on it (E.18 §5.1 and E.18.NET §4.7). When asked which results could be affected, trace possible uses as well. Distinguish these from established dependencies. Before excluding other uses, check the coverage of the search (§5.13 of E.18). You might draw a graph, adding one link for each direct dependency you establish. Where several inputs must work together, show the combinations that can supply the result. If a quantity must balance, write how the inputs, outputs and changes within the boundary are related (§4.2). Try varying the supplier, the result used or the way contributions are combined within the conditions of the task. Keep the connections that affect the answer.

For example, given a gearbox, trace its run back to the cell, the calibration in force and the rig used. To investigate the rig’s manufacture, continue to the work that produced it.

Given only a faulty rig, use the calibration records and the rig’s movements to find which calibrations could have involved it while it was faulty. Match them to the cells, production runs and gearboxes they could have affected. Check whether a later calibration ended that dependence and if so when. Before ruling out other gearboxes, [check that the search covered all uses in scope](https://fpf.tools/E.18:5.13). Suppose two rigs were available. If exchanging them between jobs would leave the proposed summary unchanged yet change which gearboxes need attention, retain the link from rig to job, obtain it independently or limit the answer to what holds whichever rig was used.

If the expression is given, take a conclusion the recipient needs. Find the entries, connections and rules you would use to derive it. Check how they relate to the work, using the definitions or tracing how the author obtained them. Test a variation left open by the expression and other grounds. If replacing the supplier or run changes the selected structure under E.18 §5.1, compare two possible subjects of the same visible expression. Do not treat them as two valuations of one subject. Work out whether the conclusion still follows. A list of rigs assigned to a shop can supply the same names as a record of use. Check the meaning against the instructions for making the list, then check actual use against the job record or other evidence of the operation. If the source of the entry is unknown, report only what the available grounds support. State the subject, mathematical object, correspondence, distinctions retained or lost and intended use in ordinary prose or equations when sufficient. Use this compact record when the receiving use needs a separately inspectable description:

```text
TransformationFlowMathematicalDescription@Context:
  # exactly one described ontic subject branch is present:
  DescribedTransformationFlowStructureRef?:
  DescribedTransformationFlowStructureNetworkRef?:
  DescribedSliceOrLocusRef?:
  CandidateMathObject:
  ExpressionKind:
  MappingMode:
  PreservedStructure:  # Trace a dependence in the work. Show how to find it in this expression.
  LostStructure:       # Try changing the supplier or the way inputs fit together. Name any difference this expression cannot show.
  DeclaredUse:
  BoundaryStop:
  C29LensUseRef?:
  PublicationFaceRef?:
```

Exactly one of `DescribedTransformationFlowStructureRef?` and `DescribedTransformationFlowStructureNetworkRef?` is present. The first points to one E.18 TFS; the second points to one already selected E.18.NET network.

`DescribedSliceOrLocusRef?` may cite an existing path, slice, `FlowPositionRef`, `ExposedFlowPositionRef`, member path, E.18.NET `NetworkCrossFlowRelationRowRef`, or other independently identified part without copying the fields that define that object.

`CandidateMathObject` identifies the mathematical object; `ExpressionKind` names its expression family. `MappingMode` states how its relevant elements and operations correspond to the described subject, the direction of inference, and the assumptions on which that correspondence relies. Distinguish analogy, fitted representation, simulation and an exact structure-preserving map as C.29 requires.

For `DeclaredUse`, name the conclusion or operation needed. Under `PreservedStructure` give the actual dependency or other property and show how to recover it from the representation. For instance, each calibration record identifies the rig the team used. Following the link from a run to the calibration then identifies the rig if the record is for the calibration in force at the run. Under `LostStructure` identify what could differ in the work without a difference in that representation. A list of rigs in the shop alone would leave the link open. If no relevant distinction is lost, explain why the user can recover all they need. For `BoundaryStop`, state how far the conclusion holds. If a further inference needs a missing detail or other grounds, identify them. Follow C.29 for these fields when the expression is claim-bearing. `PublicationFaceRef?` points to a separate E.17 publication face.

The compact record has no generic neighboring-object reference. When the receiving use needs a neighboring claim, cite its C.2.1 claim-bearing episteme in the subject-specific account; identify an ontic subject or relation occurrence only through a separately named, correctly typed reference supplied by the pattern for that claim.

For a one-TFS description, recover the E.18 selection S and the mappings the expression uses. The mapping beta resolves participant positions to constituents. The mapping rho resolves each connection q to one selected relation occurrence r. Retain the full incidences, participant meanings, order and multiplicity needed by the declared inference. If r also participates as a constituent, the expression must preserve its identity across the participant and relation representations when an inference follows that connection.

A valuation claim uses E.18:5.2’s tagged connection/cut domain, declared channels and regime. A value on a drawn binary edge is not automatically a value on r or on a cut. Name the cut’s path family, boundary and crossing incidences, and declare any aggregation rule. If an inference needs an omitted n-ary argument, multiplicity or boundary, recover it from the complete representation or another adequate source. Record the loss and stop any unsupported inference. Keep a conclusion already warranted on independent grounds (§4.1).

When the question is whether a proposed calculation on the summaries preserves an answer, compare the two orders for that answer. Connect the detailed models under the subject's constraints and interpret the result, then compare it with combining the summaries and their retained relations. A proof about the admitted arrangements can establish the comparison. If the question concerns only a threshold or existence, stop when a sufficient bound, compatible realization or independent ground gives the answer. That answer alone leaves open whether the calculation on summaries preserves it. A summary can give an exact answer if all admitted detailed cases it merges agree on that answer and the proposed calculation returns it. For a complete list of attainable outcomes, cover every detailed case and establish a detailed realization for each listed outcome. For one possibility, a single compatible realization or an existence proof suffices (C.29.1:4.3–4.5, C.37.MM:4.2).

Empty-path identity and associative concatenation belong to the mathematical description. Check E.18’s complete-path admissibility separately, including required side inputs, editions, modes and budgets. Those laws establish neither actual execution nor a prescribed Work order.

For a guaranteed ceiling, a bound covering all admissible outcomes suffices if the domain is nonempty and the bound lies at or below that ceiling. If that bound exceeds the limit, look for a realizable violation or a closer bound. An overestimate alone cannot establish failure. When the agreed criterion permits a specified risk, compare a supported probability or risk bound with that criterion. A list of possible outcomes by itself gives no probability. Reopen the omitted relation only when the available answer leaves the intended judgement open.

#### E.18.2:4.2 - Expression families

| Expression family | Use when it describes | Required boundary |
|---|---|---|
| graph, hypergraph, network expression, DSM, DMM, MDM, or matrix | dependency, selected internal relation, cross-member relation, adjacency, interface placement, clustering, or change propagation inside one selected TFS or across one selected TFS network | Select the subject separately using E.18's one-TFS identity and selection constraints or E.18.NET's membership, boundary, and cross-member relation rules. E.18.2 defines the description. The mapping can support conclusions about the represented relations. A claim that a particular Work or gate decision occurred needs grounds for that occurrence. |
| mathematical path or path slice | reachability, carried relation, currentness slice, refresh locality, or crossing-local replay | not a project procedure or performed sequence |
| tuple, record, slot relation, or typed relation expression | slot positions, relation arity, locus typing, and value placement | not a new U-kind and not a replacement for A.6.5 slot discipline |
| morphism, composition, category, operad, optic, or wiring expression | composition, interface, substitution, transfer law, or decomposition of selected transformations | use the mapping and grounded premises about interfaces, capacity, access and timing to establish the compatibility or feasibility they support. Actual execution has its own occurrence |
| quotient, fold, coarsening, refinement, or factorization | coarser or finer partitions, aggregation, retained or lost structure, and alternative decomposition | For two partitions of the same set, check that each new block lies within an old one. If so, splitting at least one old block gives a strictly finer partition. Compare the answers separately (§4.1). A finer partition may leave them all unchanged (§4.5). To claim strict model refinement under B.5.MR:4.2, hold the inquiry and interpretation fixed, show a feasible completion, establish preservation by all new completions and identify a previously admissible answer now excluded. |
| algebra, semiring, equation system, or constraint system | operation law, conservation, admissible composition, or constraint propagation over the selected structure | Apply A.6.0 for a separately needed formal-substrate declaration, A.6.1 for a reusable law-governed operation declaration and its application or realization claims, and the relevant subject and evidence patterns for any empirical-law claim. For a proposed cycle, [identify which quantities must return to their starting values and what the next use requires](https://fpf.tools/PHY.3:4.1). For each additive quantity that must return, [check that its net change over the cycle is zero](https://fpf.tools/C.29.BB:4.3). [Check any discrepancy](https://fpf.tools/C.29.BB:4.5) against the exchanges accounted for and the uncertainty in their values. |
| learned representation, embedding, simulation object, or differentiable surrogate | approximate structure, optimization, similarity, or predictive proxy over transformation-flow structure | not architecture adequacy, OOD guarantee, causal proof, or release readiness by itself |

Use these families to recognize expressions. They introduce no new FPF kinds. A local expression may combine several families; the record still names exactly one selected TFS or network subject, one current described part when relevant, and the declared use.

#### E.18.2:4.3 - Five-way subject, description, lens, and publication discriminator

Use this discriminator before writing or accepting a mathematical description:

```text
If the claim selects one TFS or its internal flow structure, use E.18.
If the claim selects independently identified TFS or nested-network members and the relation occurrences that obtain across their boundaries, use E.18.NET.
If the claim describes exactly one selected TFS or network with mathematics, use E.18.2.
If the claim evaluates that mathematical lens use, use C.29 with the E.18.2 description reference.
To publish a graph, table, equation, diagram or card under the rules of a publication form, use E.17 and the relevant view or architecture-description pattern.
```

The same visible source may require several records, but each E.18.2 description chooses one described ontic subject branch.

**Does a system use the expression to act?** Distinguish a change to what readers see from a change to the instructions that reach the performer. [Trace the revision in use to the action and its effect](https://fpf.tools/E.18:5.1). To describe the interpretation itself, follow the expression as input to a transformation. To describe its subject, establish how the same expression corresponds to that subject ([§4.5](https://fpf.tools/E.18.2:4.5)).

Identify what each description contributes. One publication can combine a functional view, a claim about the mechanism and a mathematical description. For a network description, first identify the selected network under E.18.NET.

To assess the expression as a lens, apply C.29. To check what a rendering shows, inspect the expression as it appears on its carrier. If the commission calls for a publication face, use E.17 to relate that face to the source and the intended reader's use. Establish membership in a view or architecture description when the claim depends on it. These representations retain the selected TFS or network as their subject.


#### E.18.2:4.4 - Related claims

E.18.2 defines the mathematical description of the selected TFS or network. For any neighboring claim, use the row below that names the contribution needed for that claim:

| Current claim | Use |
|---|---|
| one bounded change under conditions | Apply A.3.4's occurrence test and identity rule to identify the changed referent, boundary, actual change facts, and continuity or reidentification basis. |
| one selected transformation-flow structure, flow valuation, path, slice, crossing, or refresh locus | Apply E.18's identity, selection-constraint, and local-value rules to select that TFS and identify the local values used by the claim. |
| one selected network of independently identified TFS or nested-network members and cross-member relations | Apply E.18.NET's membership, boundary, and cross-member relation requirements to select the members and identify the obtaining cross-member relation occurrences. |
| one A.22-selected CGUS qualified through an independently identified E.18 substrate, with constraints and guarded alternatives whose basis in an applied claim or relation is established separately from the events it concerns, plus preserved/lost structure, neighboring values connected by supporting relations, and stop or reconsideration questions | `E.18.3` qualifies that selected CGUS for this substrate use without identifying the substrate or neighboring values |
| mathematical-lens adequacy, preserved/lost structure, payoff, or stop condition | `C.29` returns the bounded lens-use result |
| method | Apply A.3.1's method criteria to identify the `U.Method`. |
| method-description membership | `A.3.2` tests one C.2.1 episteme against one admitted `U.Method` |
| mechanism or mechanism application | `A.6.1` supplies the mechanism declaration and application binding |
| formal-substrate signature | `A.6.0` supplies the profile-specific signature declaration |
| work plan | Apply A.15.2's plan-identity and intended-work rules to identify the plan and intended-work relations. |
| performed work | Apply A.15.1's occurrence and identity rules to identify the dated `U.Work` occurrence. |
| evidence use | Recover the evidence and its support for the named reliance under the subject rules and `A.2.4`; use `A.10` when its source-to-use account is implicit or must remain replayable |
| assurance use | `B.3` returns the bounded assurance result for that reliance |
| internal step validity | `A.20` returns the constraint-validity result |
| gate profile or decision | `A.21` supplies the gate profile, aggregation, decision, and publication minima |
| release | Apply A.15.1 to test and identify an actual release action as Work; test a separate subject-release claim with its named predicate or return the A.6.RCD result. |
| local choice | `C.11` returns the `ChoiceResult` |
| architecture | `C.30` carries the architecture claim |
| architecture structural view | `C.30.ASV` returns the structural-view adequacy result |
| functional structure or unsettled function-like wording | Use `C.30.ASV` for the functional structural view; use `A.6.F` to recover the object or claim from unsettled function-like wording, then apply its subject pattern. |
| module interface | `A.6.M` supplies the module-interface relation |
| reusable-structure characteristics | `C.31` carries the reusable-structure claim |
| publication face or explanation-faithfulness use | use `E.17` to construct or assess a face and `E.24.PUB` to establish availability to the intended audience. For an official issue, establish the issuing act under the applicable terms. If its effect matters, establish when and under which rule that issue takes effect. For actual receipt, establish what reached the recipient. Use `E.17.EFP` for explanation faithfulness. |

