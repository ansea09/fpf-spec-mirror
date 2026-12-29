---
chunk_kind: "child"
pattern_id: "E.18.2"
pattern_title: "Transformation Flow Mathematical Description"
section_id: "E.18.2:4.5"
section_title: "Archetypal Grounding (Worked Slices)"
source_path: "FPF-Spec.md"
output_path: "by_section/E.18.2/E.18.2__006_archetypal-grounding-worked-slices.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "E.18.2 — Transformation Flow Mathematical Description"
  - "E.18.2:4.5 — Archetypal Grounding (Worked Slices)"
line_start: 137230
line_end: 137251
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

### E.18.2:4.5 - Archetypal Grounding (Worked Slices)

**Refrigerator principle scheme.** A vapor-compression diagram can be a published expression of a functional view. The cooling cycle can be a selected `TransformationFlowStructure`. The thermodynamic laws are mechanism or formal-substrate claims. The graph or equation set that describes the cycle is an E.18.2 mathematical description. To test net energy balance over a proposed cycle with only two heat exchanges and work input, compare the independently established heat rejected with heat absorbed plus work supplied, all over the same cycle. If these are all the exchanges, any excess of input over output must remain in the system, and an excess of output draws on stored energy. For measured values, check for omitted exchanges and measurement error. Equality satisfies the balance test. To show return to the initial state, also compare the state variables after composing the steps of the cycle. The model can leave out maintenance work, sensor uncertainty and installation context. It does not prove the refrigerator works or authorize a repair.

**Two descriptions of one build-the-builder network.** A nested wiring description can preserve finite member paths and exposed positions while hiding an n-ary relation's qualification. A hypergraph description of the same E.18.NET value can preserve relation arity and endpoints while flattening recursive member boundaries. Both E.18.2 records cite the same network ref and state different preserved and lost structure; neither graph creates or reidentifies the network. If a diagram presents the result to readers, distinguish the expression from the rules of its publication form (E.17).

**Two branches on one supply.** At one instant each branch may draw 1 A or 3 A. Their currents add at the common boundary and the model has no other load there. An interlock allows exactly the pairs (1,3) and (3,1). Compose under that rule first: either pair gives 4 A. Now keep just the two individual sets of currents and combine them independently. The full list of pairs is (1,1), (1,3), (3,1), (3,3), giving totals of 2, 4 and 6 A. Both calculations establish compliance with a 6 A limit. The 6 A pair in the second calculation has no realization with this interlock. To decide a 4 A limit for this installation or report its exact total, retain the interlock or obtain an independent sufficient bound or measurement for the same use. A bound of 4 A alone settles the limit, while an exact total requires bounds or evidence that determine the value.

With an interlock allowing at most one high branch, the possible totals are 2 and 4 A if both-low is permitted. For the inquiry about possible totals, adding that constraint to the independent model is a strict refinement: all three surviving pairs were allowed before, at least one survives, and 6 A is excluded. For the question solely about compliance with a 6 A limit, all four original pairs already pass. A claim over a switching interval also needs the reachable intermediate states.

**P2W carry-through.** A P2W source expression or publication may draw a graph-shaped path from formal substrate to principle frame, mechanism position, method selection, work planning, work, and evaluation. The graph-shaped expression can be an E.18.2 description of the selected TFS or network used in that account. The P2W move itself remains `E.18.1`; work planning remains A.15; dated work remains `U.Work`.

**Neural-network dataflow.** A transformer architecture diagram may describe layers, attention blocks, residual connections, and graph-like connection structure. If the current claim selects one TFS, use E.18; if it selects independently identified TFS or nested-network members plus cross-member relation occurrences, use E.18.NET; if it is an architecture claim, use C.30.

If the current claim is the mathematical graph, tensor-shape relation, or wiring expression that describes one such selected TFS or network, use E.18.2.

For benchmark superiority, apply the relevant comparison test. For training Work, apply A.15.1's occurrence and identity rules. For an evidence claim, recover its subject-support grounds and use A.10 when the source-to-use account is implicit or must remain replayable. For release, test the release action as Work and any separate subject-release predicate. For causality, apply the causal predicate and test for that claim. Use any grounds the diagram or an accompanying record actually carries for those conclusions. A wiring arrow cannot supply a missing observation of training or release.

**Circuit and algorithm.** A logic-circuit schematic can describe a transformation-flow structure realizing a Boolean relation. The netlist, wiring graph, algebraic normal form, and truth table are different mathematical or formal descriptions. They do not by themselves decide whether the selected method exists, whether the CMOS mechanism is valid under voltage and timing conditions, or whether a dated powered run occurred. Take a drawing that partitions a fixed set of gates into disjoint, nonempty blocks covering the set. Splitting one block into two such blocks while retaining the others strictly refines the partition. Each new block lies inside an earlier one, and the same gates are covered. An extra label can leave all the blocks unchanged. If the truth table and the expanded circuit allow exactly the same Boolean output for every admitted input, the input–output answers stay the same. Timing at the output would require a timing model and its own correspondence.

**Which revision affects the valve (§4.3)?** A paper flowsheet on a wall can describe valve operations. A controller can also interpret an approved, machine-readable flowsheet to dispatch those operations. To change the drawing for a reader, edit its published representation. To change the running sequence, establish which revision the interpreter loads, what its instructions mean and which commands reach the actuators. For the actual valve movements establish the response of each actuator under load. A rendering can change while those instructions stay identical. An edited instruction can change the executed sequence when it reaches the running system. Compare the dosing example in [E.18 §6](https://fpf.tools/E.18:6).

