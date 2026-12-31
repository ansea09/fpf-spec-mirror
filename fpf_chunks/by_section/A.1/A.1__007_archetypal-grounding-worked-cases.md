---
chunk_kind: "child"
pattern_id: "A.1"
pattern_title: "Recognize a Whole with Parts (U.Holon and Admitted Holon Kinds)"
section_id: "A.1:5"
section_title: "Archetypal Grounding (Worked Cases)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.1/A.1__007_archetypal-grounding-worked-cases.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.1 — Recognize a Whole with Parts (U.Holon and Admitted Holon Kinds)"
  - "A.1:5 — Archetypal Grounding (Worked Cases)"
line_start: 3551
line_end: 3628
dependencies:
  - "A.1.1"
  - "A.1.STM"
  - "A.10"
  - "A.14"
  - "A.15.1"
  - "A.22"
  - "A.3.4"
  - "A.6.1"
  - "B.2"
  - "B.3"
  - "B.3.5"
  - "C.13"
  - "C.2.1"
  - "C.20"
  - "C.30"
  - "E.10.ARCH"
  - "E.24.UK"
  - "G.11"
keywords:
  - "U.Discipline"
  - "U.Episteme"
  - "U.Method"
  - "U.System"
  - "U.Work"
  - "boundary crossing"
  - "delimitation"
  - "identity"
---

### A.1:5 - Archetypal Grounding (Worked Cases)

#### A.1:5.1 - Pump As Acting System

Does the installed pump qualify as a `U.System`? Start with what the candidate can do as one continuing assembly. To explain that response, look for the parts and connections that produce it. To check that the pump can itself serve as a constituent, look for a larger assembly with an installation rule it can actually meet. In this illustrative case the construction and operating facts are:

- Pump #37 is the assembly initially built from casing C37, impeller I37, seal S37, motor M37, inlet flange FI37, and outlet flange FO37. Each is a physical component of that pump under A.14 `ComponentOf`.
- C37 encloses I37; M37 is bolted to C37 and its shaft is coupled to I37; S37 seals the shaft entry; FI37 and FO37 are fastened to C37 and open into its water passage. These obtaining fastening, enclosure, coupling, sealing, and connection relations assemble the named components as one pump.
- The case's installed-assembly reidentification rule preserves Pump #37 through shutdown, temporary disassembly, and replacement of S37 by S38 with the same mating geometry and operating limits, provided C37 is retained and the assembly and its inlet/outlet boundaries are restored before return to service. Replacing C37 or permanently dismantling the assembly ends Pump #37 under this rule.
- With water at 20 °C and a 400 V, 50 Hz supply, this assembly sustains a flow of 10 m³/h against a pressure rise of 200 kPa. The coupled motor, impeller, casing, and sealed passage produce that whole-pump response; no one component supplies it alone.
- `U.System` is already an admitted public U-kind in FPF; `E.24.UK` governs admission of public U-kinds. The pump's physical organization can cause the stated water-moving change while retaining its identity, supplying the kind-specific acting-eligibility condition.

For the larger-assembly test, `CW-Install-1` is the case's governed plant-installation rule. It integrates the intact pump as the replaceable circulation unit of CoolingLoop-2: bolt its feet to the loop support, connect FI37 to the loop's return port and FO37 to its supply port, and connect M37 to the electrical supply. Compare its applicability conditions with the remaining case facts:

| CW-Install-1 condition | Pump #37 fact |
| --- | --- |
| Each water port must mate with a 50 mm bore flange having four 12 mm bolt holes on a 90 mm bolt circle. | FI37 and FO37 each have that bore and hole geometry. |
| The support accepts four mounting holes on a 120 × 180 mm rectangle and a pump mass of at most 40 kg. | The pump's feet have that hole pattern; the intact pump has a mass of 35 kg. |
| With the available 400 V, 50 Hz supply and water at 20 °C, the pump must sustain at least 8 m³/h against a pressure rise of 200 kPa. | The stated whole-pump response is 10 m³/h at that pressure rise under those conditions. |
| Installation must retain the casing, internal assembly, and pump-side inlet/outlet boundaries. | The rule uses the existing mounting holes and flanges; it changes only the external attachments, preserving Pump #37 under the stated reidentification rule. |

These facts supply one larger-assembly witness: CW-Install-1's conditions are satisfied and its construction preserves the pump as a constituent. Together with the identified candidate, components, assembly, reidentification rule, response of the whole, and acting eligibility, they establish the A.1 criterion for this illustrative `U.System` case. A classification evaluation given these inputs returns `true`; a separate C.2.1 assertion may state that result.

Withhold the mass. If no other input settles compatibility and the facts still admit both answers about compatibility with any larger assembly, evaluation returns `unknown`. The pump has not changed. Now suppose only two configurations remain possible, one weighing 35 kg and the other 45 kg. Both available supports fit the known mounting pattern. One works only for loads of 30–40 kg and the other only for 40–50 kg. Both matched installations meet all remaining conditions. We can establish condition 6 before weighing the pump. To guarantee a fit when ordering just one of these two supports, we must tell which configuration we have before committing to the order ([§4.2.1](https://fpf.tools/A.1:4.2.1)).

Compare two repairs that restore exactly the same flow. Replacing S37 by the specified S38 preserves Pump #37 through the admitted maintenance phase. Replacing C37 ends its identity under this rule. The flow reading cannot settle which pump returned to service ([§4.2](https://fpf.tools/A.1:4.2)).

If the intact candidate instead has a mass of 45 kg, CW-Install-1 cannot supply the sixth component because its support limit is 40 kg. A coupling, load-envelope, or boundary-interface violation likewise defeats that installation rule even when the drawing and rule-description episteme are current. Failure of this one rule does not settle the existential larger-assembly condition: the candidate fails that component only if none of the governed larger-assembly constructions has conditions satisfied by its actual facts. Evaluation returns `false` when its inputs determine that failure, and `unknown` when the searched methods or available facts do not settle it. Renaming or republishing the cited criterion pattern does not change Pump #37 or those facts; any change to the episteme's designation, edition, or currentness remains separately governed.

Separate direct relations then state that Pump #37 fills the holder-system slot of its cooling-water circulation `U.SystemRoleAssignment`, has a flow-rate capability envelope, and participates in the water-moving transformation.

A separate inspection account may identify `WO-1842 : U.Work`, but the cooling-water assignment does not make Pump #37 its performer: the inspector System must have its own A.13 core, the Work must be independently admitted under A.15.1, and F.6 is added only if that account needs precise assignment-bound attribution through the inspector's same obtaining assignment. Pump #37 remains the inspected or participating subject unless another direct performer basis establishes otherwise.

**Does the overhaul include inspecting the seal?** Suppose the overhaul Method requires the seal-inspection Method and uses its finding to decide whether to replace S37. This makes inspection a submethod under [§4.3](https://fpf.tools/A.1:4.3). The crew opened the pump and called the inspector for that step. Under the overhaul procedure the inspector examined S37, repeated a doubtful reading at the crew’s request and gave the finding the crew used. The inspection made up the seal check in this overhaul. The same finding could have come from a separate job running at the same time. Now change the procedure. It calls only for consulting an existing inspection report. The crew reads yesterday’s finding and makes the same replacement. Consulting the report now belongs to the procedure. If yesterday’s inspection was a separate job, it remains separate even when the crew could not have decided without its result ([B.1.5.EW §4.2](https://fpf.tools/B.1.5.EW:4.2)).

No omnibus participation or candidate-classification relation is added. The pump can have selected structures; its maintenance model may participate in a separately selected `BoundedModelUseStructure`, but that structure neither identifies the pump nor makes it a holon.

#### A.1:5.2 - Scientific Theory As Episteme Holon

This schematic illustration concerns Newtonian gravitation in one selected edition, first identified as a C.2.1 `U.Episteme` candidate. Its actual claim-bearing constitution can satisfy the A.1 criterion for the already admitted `U.Episteme` kind when the following facts obtain:

- law, definition, derivation, diagram, exercise, and evidence-relation epistemes are the candidate constituents. For instance, the law for two point masses, together with the meanings of mass and separation, lets the reader derive that doubling their centre-to-centre distance at fixed masses reduces the force to one quarter;
- claim-composition and episteme part relations organize those constituents as one governed claim-bearing whole;
- C.2.1 identifies this theory episteme by its claim content, EntityOfConcern, and effective ReferenceScheme; a change to any of these identifies another episteme. Historical continuation between the earlier and later epistemes requires a separate `EpistemeEditionRelation` under an applicable edition-continuity rule;
- inferential and explanatory characteristics arise from the organized claim-bearing whole rather than from one constituent;
- its claims, their inferential connections, its effective reference scheme, applicability conditions and identity-preservation conditions satisfy the applicability and compatibility conditions of at least one governed method for composing it as a constituent of a larger explanatory or educational episteme;
- `U.Episteme` is already an admitted public U-kind in FPF; `E.24.UK` governs admission of public U-kinds, while C.2.1 supplies the kind-specific constitution condition.

For a theory, supply the constituent identities and an independently obtaining direct episteme-part or claim-composition predicate before drawing the recognition conclusion (C.13:5.3). A textbook publication can make this edition available, but the publication form and the episteme that describes the composition method do not create the theory's compatibility or holonhood. Classification work may evaluate the criterion and a separate C.2.1 assertion may state the result; evidence, warrant, edition currentness, receiving reliance, and any B.2 whole-reidentification question remain separately governed.

A system under a `U.SystemRoleAssignment` may explain, publish, compare or use this episteme. Use the applicable Work and relation patterns to establish each act separately from the assignment. If a revision changes the claim content, identify the resulting episteme under C.2.1 and test any edition relation separately. Reprinting the same claims with the same meaning on different pages can leave the theory intact.

**What entered the larger account?** A table can give just the ratio ¼. A worked explanation can include the entire argument for that ratio. Suppose the selected edition also specifies how to combine the pulls of several bodies. The argument about two masses can leave that claim out. Can we recover that rule and its conditions from the part included in the larger account? Compare [the entire set of claims and their connections](https://fpf.tools/C.2.1:4.1.1). Suppose a wider explanation of mechanics uses this complete treatment as its account of gravitation. Within that account the claims, their subject and the way the terms refer to that subject all remain the same. If the rule for composing the wider explanation makes that account a constituent, the selected theory enters intact. Apply [§4.2.1](https://fpf.tools/A.1:4.2.1) separately to the argument and to the theory.

#### A.1:5.3 - Fleet As Collection Or Acting Collective

A fleet register supports the claim that a vehicle belongs to the fleet only under its registration rule. In the register-only case the fleet is not thereby established as a holon: no vehicle-to-whole assembly or composition-grounded characteristic is claimed. Fleet availability is a separate collection characteristic. A fleet-coordination organization that coordinates vehicles, drivers, rules, and Work can be an acting collective `U.System` only after all six A.1 components, including its constructive relations and assembly, have been recovered.

If a source says "the fleet responded", determine whether it reports actions of individual vehicles, Work by the fleet-coordination System, or a collection-level characteristic; identify the actual performers when Work is claimed.

#### A.1:5.4 - Lathe Changing A Workpiece

A machinist uses a lathe to turn a bushing from 32 to 30 mm outside diameter. Both measurements refer to the same workpiece. The cut changes its outer surface. When the machinist removes the bushing, the lathe stays in the workshop. Using the lathe to cut the bushing establishes no part-whole relation between them.

Use `A.3.4` to identify the bounded transformation from the changed referent, extent, boundary conditions, actual change facts and continuity rule. To connect this cut to the change in diameter, establish when the tool engaged this workpiece and what material it removed (A.12 §5.3). A feed command alone cannot establish contact.

Who chose the feed? A machinist could have set it or used a program in which someone else had selected it. Trace the setting used for this cut back to whoever had and exercised that choice (A.15 §4). The finished diameter alone cannot tell you who chose the feed. If you also attribute Work to the lathe, establish its assignment and performance separately (A.13, A.15.1). Use A.14 and C.13 for any independent claim about how parts form a whole.

#### A.1:5.5 - Stop Before A Whole Is Constructed

For [§4.1](https://fpf.tools/A.1:4.1) the workshop can already point to the pallet, a component number, a batch, a reading, a clause in the purchase order, the order itself or a claim about delivery. A reference settles which item the workshop means. What would it take to claim an assembly?

A pallet holding an unconnected pump, motor, baseframe, and manifold is a collection of entities. The list and physical proximity do not supply the fastening, coupling, enclosure, connection, assembly, or reidentification facts needed to recognize a skid holon. A construction drawing is an episteme about a possible assembly.

For an engineering decision, a selected `BoundedModelUseStructure` can bring together a model’s applicability, its actual use and the coherence of an expression with that model ([A.1.1 §4.2](https://fpf.tools/A.1.1:4.2)). Account separately for maintaining the model and for crossings between such structures. It remains a dependent `U.Structure`. Selecting, naming or drawing it establishes no part relations, characteristic of the whole, eligibility to act or B.2 whole reidentification.

Mounting, wiring, and fluid-connection changes may each be `U.Transformation` occurrences. Their participation in one work episode or one flow description does not identify a composite transformation. Without a direct transformation-composition governor, retain the separate changes and stop before transformation parthood, composite identity, or A.1 holon recognition. This stop does not say that the changes are atomic or have no finer parts.

