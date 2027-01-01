---
chunk_kind: "child"
pattern_id: "C.13"
pattern_title: "Constructional Mereology (Compose‑CAL)"
section_id: "C.13:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.13/C.13__007_archetypal-grounding.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.13 — Constructional Mereology (Compose‑CAL)"
  - "C.13:5 — Archetypal Grounding"
line_start: 66551
line_end: 66596
dependencies:
  - "A.1"
  - "A.14"
  - "B.3.5"
  - "C.2.1"
keywords:
  - "composition"
  - "construction account"
  - "mereology"
  - "part-whole"
  - "set"
  - "slice"
  - "sum"
---

### C.13:5 - Archetypal Grounding

#### C.13:5.1 - Pump Skid: Integrated Assembly, Not A Parts List

The workshop needs to establish whether it has assembled a pump skid that can be treated as one unit. Ask what connections give the proposed whole its interfaces and operating characteristics. That question determines what to look for beyond the parts on the packing list. For PumpSkid #7 the identified entities include the pump, motor, baseframe, manifold, enclosure, pipes, cables and connectors. Inspect the actual fastenings, couplings, enclosure connections, terminals, flanges and seals required by the assembly rule. If the question later concerns replacing a part, the skid's reidentification rule determines which replacements preserve PumpSkid #7.

Trace the flow at the outlet back to the pump shaft. During a test a drive on the workshop floor could turn the shaft just as fast as the skid motor. Even if the workshop has only that one drive, the flow leaves open whether the drive belongs to the skid. Here the assembly rule requires the motor to be mounted on the baseframe and coupled to the pump. Inspect both connections. A temporary coupling to the drive on the floor can account for the flow while the motor mounts are still empty ([§4.1](https://fpf.tools/C.13:4.1)).

The shorthand `Γ_m.sum{Pump, Motor, Baseframe, Manifold, ...}` is truthful only with those facts beside it. It records an integrated-assembly construction; it does not make the relations obtain. The composition sustains skid-level boundary, interface, load-envelope, and operating characteristics not attributable to one constituent alone.

A more detailed account can establish more about the same motor, such as the torque it can deliver. To compare two models of **skid performance**, use the same question about the skid in both. State how the model of the coupled parts predicts the whole's performance. Under B.5.MR:4.2 a strict refinement preserves the earlier assertions in every admissible configuration, admits at least one configuration, and rules out a previously possible performance answer.

The same parts unconnected on a pallet do not form the skid. A bill of materials and drawing are epistemes about intended or possible assembly. They do not substitute for actual part relations, assembly, or identity. The same part set connected in a different assembly may constitute another whole.

#### C.13:5.2 - Collection And Aspect

The installed pump can be a component of the skid (§5.1) and a member of a fleet. Removing it from the skid can leave its fleet registration intact. A fleet register can identify one collection and the pumps that belong to it under the registration rule. `Γ_m.set{Pump-1, Pump-2, ...}` reports that collection only after the fleet identity, registration rule, and each belongs-to fact have been established. If the fleet itself passes all six A.1 matters, a separate `sum` account may report its independently grounded constructive parts and assembly.

Reuse the filled Reactor-7 case in `A.14:5.3`: `Γ_m.slice(Reactor-7, thermal-boundary)` reports ThermalEnvelope-7, the insulation panels, seals, and boundary interfaces picked out by the thermal-boundary rule, the obtaining `AspectOf` occurrence, and the enclosure identity and ending conditions. A permitted panel replacement can preserve the aspect while requiring a current trace; dismantling the enclosure, changing the facet rule, or reidentifying Reactor-7 ends the reported occurrence.

#### C.13:5.3 - Episteme, Method, Work, And Discipline Holons

A theory episteme may use C.13 only after C.2.1 identifies the episteme and the direct semantic-part rule in A.14 and any applicable claim-composition rule identify its constituents, their integration and the assembly and reidentification rule. When the question is what their grounds support together, use B.1.3:4. C.2.1 claim-graph content helps constitute the episteme but does not thereby supply a C.13 part predicate. Does the theory incorporate the argument for a result, or does it cite that result from another work? Follow its derivation. If the theory takes the result as a premise and leaves the proof to the cited work, it can use the result without containing that proof. Check what it incorporates before putting the argument in its `sum` trace (§4.1). The trace then reports the claim-bearing assembly rather than creating it.

A composite Method may use C.13 after B.1.5 or its direct Method-composition pattern identifies submethods, whole-forming relations, constraints and the whole Method's reidentification rule. For the operational parts of a particular performance, A.15.1:4.1a and B.1.5.EW:4 ask what work was done through each constituent. For instance, an inspection Method can permit either checking a current calibration certificate or performing a new calibration. If the inspector checked an existing certificate, that check belonged to the inspection Work. Whether the earlier calibration itself belonged to a larger Work depends on how that work was constituted. A recipe, plan, work breakdown or common performer can help locate the performance. Establish the actual part relation from the work performed.

A discipline may use C.13 only after C.20 and its direct relation owners identify the constituent entities required by the case, the whole-forming relations that obtain among them, and the discipline identity or reidentification rule. Do not infer parts from C.20 card positions or from objects merely associated with the discipline. For example, a practice, organization or canon item enters a `sum` trace only when a direct part predicate independently obtains.

#### C.13:5.4 - Selected Structure And Transformation Stops

A selected `BoundedModelUseStructure` organizes identified model-use relations for a use. Selection does not by itself establish constructive parthood, agency, holonhood, or an MHT. C.13 can discuss construction of an underlying system, episteme, method, or work whole when its direct facts are available; it does not turn the selected relation organization into that whole.

Mounting, wiring, fluid-connection, and configuration changes may each be independently identified `U.Transformation` occurrences. A skid entity-construction trace does not make those changes constituents of one composite transformation. If a use requires transformation contribution, parthood, composite identity, or holonhood and no direct governor supplies the relevant compatibility and reidentification law, retain the separate changes and the blocker. Missing composition facts establish neither composition nor indivisibility.

#### C.13:5.5 - Scope Justification

The same three forms work across mechanical, biological, informational, Method, Work, and Discipline cases: `sum` reports integrated assembly, `set` collection belonging, and `slice` either an aspect or a measured portion under its distinct profile. Using them does not replace the patterns that define the particular entities and relations. Order and timing remain with Method and temporal patterns; evidence and warrant remain with assurance patterns; public kind admission remains with E.24.UK; the direct identity rule decides whether the existing whole continues or a new whole must be identified, with B.2 used when reidentification is at issue.

#### C.13:5.6 - What a measurement leaves open

**Where is the cut?** EndPortion-5 extends from the left end face of the 20 kg Billet-20 to a specified cross-section. Under the same measurement conditions its 5 kg constitutes 25% of the stock. Suppose the billet and that region of its metal each independently meet the holon criterion. Together with the boundaries, the material and the two masses, this supports `ProperPortionOf(EndPortion-5, Billet-20)`. The mass alone leaves the cut unidentified. After separation, inspect the new boundaries and stock identity before carrying the relation forward. If the cut turns some metal into chips, deduct that loss as well as the mass of the finished piece when calculating what remains ([§4.1.1](https://fpf.tools/C.13:4.1.1)). A surface temperature limit throughout cutting calls for a different check. A reading above the limit even after allowing for error rules out compliance. Readings below it at the two ends leave open what happened near the cut.

**How much text do the passages occupy?** With pagination fixed, the text on pages 1–10 of a 120-page report has an extent in whole pages. Two passages can share a page. Count it once in their combined extent, or allocate fractions by an additive rule. After reflow locate the text again. Its role as a logical constituent needs separate grounds. If the reader still needs the same sentences, use the wording to find them and measure their extent under the new pagination.

**Does the route close?** A surveyor can measure the distance from a fork to a gate along a marked path before deciding whether the stretch or the path qualifies as a holon. A `PortionOf` claim needs both decisions (§4.1.1). On a walking tour, the lengths of the waymarked legs give distance walked under a suitable distance rule. To test closure follow the connections. The leg from the entrance to the pond joins the leg to the pavilion, which joins the return leg to the entrance. The tour closes although no individual leg does. The same lengths with a different final junction could leave the tour open. To recognize a holon apply [A.1 §4.2](https://fpf.tools/A.1:4.2), including identity and how this circuit could form part of a longer tour that permits continuing at a revisited junction. The distinction between [the measure and the arrangement](https://fpf.tools/C.13:4.1.1) tells the guide which junction to check before promising a return to the starting point.

