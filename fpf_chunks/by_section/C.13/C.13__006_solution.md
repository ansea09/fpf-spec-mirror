---
chunk_kind: "child"
pattern_id: "C.13"
pattern_title: "Constructional Mereology (Compose‑CAL)"
section_id: "C.13:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.13/C.13__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.13 — Constructional Mereology (Compose‑CAL)"
  - "C.13:4 — Solution"
line_start: 66469
line_end: 66550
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

### C.13:4 - Solution

#### C.13:4.1 - Solution sketch

Choose the form by the relation you need to explain. Use `sum` for an assembly, `set` for membership in a collection, and the appropriate `slice` for an aspect or a bounded portion. The same object can enter both an assembly and a collection. Establish its connection to each under the corresponding rule ([§5.2](https://fpf.tools/C.13:5.2)).

**Which sources belong to the assembly?** Trace the required characteristic back to how the proposed constituents combine. For a system, follow the contribution to the connections the assembly rule requires. For an episteme, identify the content incorporated under its composition rule. The same conclusion may rely on material that remains outside that content ([§5.3](https://fpf.tools/C.13:5.3)). Hold those constituents fixed and vary a connection. If this changes the result, recover the connection on which the result depends. Then hold the result fixed. Could a source outside the assembly supply the same contribution? If so, identify what the construction rule requires of the source itself for inclusion. Establish whether those relations obtain. Even when every way of achieving the result uses the same source, it could supply all of them from outside ([§5.1](https://fpf.tools/C.13:5.1)).

Apply the identity rule separately to the whole and to any constituent that must continue through a change. When the whole itself must fit into a larger assembly, check whether the proposed connections there preserve what constitutes this whole here ([A.1 §4.2.1](https://fpf.tools/A.1:4.2.1)).

**Do two branches share a part?** Follow each assembly down to what it incorporates. Where two descriptions name the same kind of part, use its identity rule to tell whether the assemblies share one part or each has its own. For a shared part, keep both connections. If its two uses can coincide, can it serve both at once? Even separate parts may rely on one outside supplier. If the identification is uncertain, carry each possibility through the use that depends on it. A breakdown into disjoint parts is appropriate only where the rule warrants that separation.

| Form | Practical reading | Facts required before the trace is truthful | What the form does not establish |
| --- | --- | --- | --- |
| `Γ_m.sum(parts)` | These constituents are assembled as this integrated whole. | one identified candidate whole; identified constituent entities; the constructive part-relation occurrences that obtain; the assembly rule or method and its applicability; the candidate's identity or reidentification rule | that proximity, one drawing, a parts list, or the constituent set alone makes the whole; that every constituent change ends the whole |
| `Γ_m.set(elems)` | These entities belong to this collection under the collection's own rule. | one identified collection; identified entities; the belongs-to occurrences that obtain; the collection's belongs-to and identity rules | that the notation creates the collection or relation; component integration, acting-system organization, agency, A.1 holonhood, constructive parthood, or transitive belonging |
| `Γ_m.slice(entity, facet)` for an aspect; `Γ_m.slice(whole, portionBoundary)` for a measured portion | This aspect or portion is distinguished under the rule for its own relation. | For an aspect: the aspect, bearer, facet rule, obtaining AspectOf occurrence and identity rule. For a portion: the portion, whole, same-stuff/content basis, boundary, extensive measure and unit, obtaining PortionOf relation and identity conditions; see :4.1.1. | a facet establishing a measured portion, or an amount identifying a particular part without its boundary |

The familiar argument lists are readable shorthand, not complete ontological signatures. A complete use names the described object and states the direct facts beside the shorthand. Input order does not matter to the list of designated inputs, but assembly relations, rules, facets, portion boundaries and identity conditions do matter. The same input set under a different assembly can yield another whole.

A construction may obtain in the world even when no trace episteme has been written. When another piece of work needs an inspectable trace, materialize a C.2.1 episteme whose claim content names the described object; its constituents, entities that belong, bearer, or containing whole; the relation occurrences that obtain; the construction rule; and the identity conditions.

Creating, editing, publishing or losing the account does not, by itself, establish a change in the construction it describes. A register update that also changes belonging must be assessed under the collection's constitutive rule.

Do not add a fourth constructor merely to carry time, execution order, parallelism, representation, evidence, or a domain label. Keep those claims with their direct patterns beside the construction account.

##### C.13:4.1.1 - A measured-portion account

Use the portion profile of `slice` when the receiving work needs to inspect a `PortionOf` claim. Establish independently that the proposed portion x and the whole y each qualify as a holon ([A.14 §5.1](https://fpf.tools/A.14:5.1)). State what delimits x within y, why they are the same kind of stuff or content, the extensive measure μ and its unit or declared conversion, and the conditions under which both identities and the relation hold. An amount alone leaves the particular portion unidentified. These facts support the ordinary sentence “x is a portion of y under this measure and boundary rule.”

`Γ_m.slice(y, portionBoundary)` is optional shorthand for that account. Its second argument identifies the delimiting rule; it is not the aspect profile's facet argument. The result describes x and its already established PortionOf relation. For `ProperPortionOf`, also check `0 < μ(x) < μ(y)` under A.14:5.1; additivity alone does not establish it. For a joined portion, apply A.14's disjointness and admitted-join conditions before adding measures. A boundary, unit or measure change reopens the affected account; the direct identity rule decides whether the portion or whole continues.

**What can measurements of the parts establish about the whole?** First recover how the characteristic of the whole depends on its construction (C.16). Measurements can constrain it even when no PortionOf claim is needed.

* For an additive total, put measurements on a common basis and match the portion boundaries. Each contribution must enter once. For two overlapping portions their sum counts the intersection twice. Where the portions and their intersection and union admit the same additive measure, subtract the intersection once to obtain the measure of the union. Account for any remainder before claiming the total.
* For a limit that must hold everywhere throughout an interval, one established violation in scope rules out compliance. To establish compliance, bound the characteristic throughout the uncovered region and times as well. Include measurement uncertainty in both inferences.
* For a property of the arrangement, compare possible assemblies with identical exact values for the measured characteristics of the parts. If the property can differ, obtain evidence of the connections that determine it. Greater precision in those same values cannot distinguish the assemblies.

**Can I reuse the total after a change?** Match the old and new boundaries on the same basis. For an additive measure, remove the contribution of what left and add that of what entered, provided the differences admit that measure. The shared portion cancels only to the extent that its measured contribution is unchanged. Even if you cannot track individual portions, a [complete balance](https://fpf.tools/C.29.BB:4.2) of transfers and internal changes can give the new total. Otherwise measure the new extent or bound what remains uncertain. To establish that a particular portion survived, apply its identity rule. For a limit, check any newly exposed region and what the change could have affected elsewhere. For an arrangement, return to the connections even when every measured amount is unchanged ([§5.6](https://fpf.tools/C.13:5.6)).

When B.3.5 is elected for the PortionOf assertion, link `tv:groundedBy` to the C.2.1 account of the portion and declare `validationMode=axiomatic`. Evidence needed to establish its boundary, measure or other facts remains subject to the receiving assurance question. Without that profile election, the direct relation remains usable under A.14.

#### C.13:4.2 - Normative Standard (high‑level)

* **C13-N1 — Direct facts first.** A C.13 trace is conformant only when every named constituent or collection entity and every named part, collection-belonging, or aspect occurrence is independently identified under its direct pattern.
* **C13-N2 — Whole identity stays direct.** The candidate whole follows its direct identity and reidentification rule. Equality of an input list or trace does not decide whether the existing whole continues or a new whole must be identified; a permitted constituent replacement can preserve one whole, while the same constituents under another assembly can form another whole.
* **C13-N3 — Construction form.** `sum`, `set`, and `slice` are the only C.13 forms. Reordering or duplicate designation does not change the listed inputs; it does not merge distinct entities or relation occurrences and does not erase assembly, facet, or portion-boundary differences.
* **C13-N4 — Mereological discipline.** Direct part patterns and A.14 govern acyclicity, antisymmetry, transitivity where applicable, recurrence, and occurrence identity. C.13 does not strengthen a direct relation by calculus convention.
* **C13-N5 — Trace separation.** A materialized trace is a C.2.1 episteme. Its notation or publication alone establishes neither the described entities and relations, their construction and identity rules, nor holonhood.
* **C13-N6 — A collection account is not component assembly.** `set` supports a collection account; it does not imply integrated assembly, `ComponentOf`, system agency, or A.1 recognition. Use `sum` only when constructive part relations and assembly are independently grounded.
* **C13-N7 — Elected assurance grounding stays with B.3.5.** A direct structural Working-Model edge can be used without a C.13 trace. For publication, check the commission, rules and agreements. If they call for a construction account, supply it even if no profile is elected. Where no such terms or assurance profile call for a trace, the direct edge may be published without one. Supply any other grounds the recipient needs. Check who may choose the profile for this claim. The terms may leave that choice to the publisher or give it to the recipient. If an authorised party has selected B.3.5 for the claim or an applicable rule, agreement or commission prescribes it, follow B.3.5 for the required `tv:groundedBy` link and declared `validationMode`. C.13 supplies the reconstructible trace content. Evidence, warrant, currentness, and reliance remain separate, and neither the link nor the mode replaces the direct construction or identity facts.
* **C13-N8 — Subject owners remain authoritative.** Method, work, and discipline construction may use C.13 only after their direct patterns identify parts and whole-forming relations. A selected dependent `U.Structure` does not become a whole, collection, aspect, or holon by selection or name.
* **C13-N9 — Transformation composition stays fail-closed.** A C.13 entity-construction trace, method decomposition, work decomposition, common changed referent, or temporal subdivision establishes neither transformation parthood nor a composite transformation. Without a direct transformation-composition governor, retain the independently identified changes and the blocker; infer neither composition nor atomism.

#### C.13:4.3 - Scope, applicability, terms & notation

Use Compose-CAL when the claim concerns the construction of one system, episteme, method, work occurrence, discipline, collection, aspect, or measured portion and its direct part patterns already supply the required participants and obtaining relations. Do not apply it merely because a sentence contains `part`, a diagram groups nodes, or a selected structure organizes relations.

- **`Γ_m`** — the three-form notation for a C.13 construction narrative.
- **construction trace** — claim content that names the object being described; its inputs; the direct relations that obtain; its construction rule; and its identity conditions; when materialized, it is a C.2.1 episteme.
- **constructive part relation** — a world-side relation occurrence governed by its direct pattern; it is designated by the trace but not created by it.
- **assembly rule or method** — the rule explaining the construction: assembly from constituents, collection belonging, aspect distinction under a facet, or portion delimitation under a measure. The account cites that rule separately from the object it describes.
- **identity or reidentification rule** — the direct rule that identifies the described object and says which changes preserve or end it.

**Alias readiness.** These are common readable projections only when their direct relation meanings match the case:

- `ComponentOf` may accompany a `sum` construction;
- an ordinary belongs-to sentence may accompany a `set` construction; the collection's own pattern supplies its meaning, occurrence history, and any recurrence rule;
- `AspectOf` may accompany a `slice` construction;
- `PortionOf` uses the measured-portion profile of `slice` in :4.1.1, with A.14's same-stuff/content, measure and boundary conditions;
- `ConstituentOf` needs the direct logical or content-part relation; material mixtures use the pattern for their portion or component relation.

The readable label and the trace answer different questions. The label states which direct relation obtains; the trace explains how the relation set supports this construction. Neither one is evidence merely by being present.

#### C.13:4.4 - Structural CT2R Typing-Grounding Use

When a target kind or logical representation must reuse both a `Γ_m` construction account and an independently grounded Working-Model relation, start with what the recipient must establish about the whole. Trace the relevant connection, membership, facet or boundary back to the facts and rule that establish it (§§5.1–5.2). Show what the trace, model and target rule each express about that relation. Could the relation differ between two admissible constructions that look the same in the target representation? If so, identify what the recipient can no longer establish. The `StructuralCT2RTypingGroundingUnfoldingStructureBlock` from `B.3.5` is an optional way to record that account.

Use `A.22` when the receiving question needs a selected structure and `A.22.CGUS` when potential continuations and their conditions are at issue. C.13 supplies the subject-side construction relations. Recover any required bridge, kind intent, proof, empirical evidence and admissible reuse under their governing patterns. Apply `A.7.1` when an inadequate working account must be diagnosed against the subject construction.

Use this split especially when a readable relation label such as ComponentOf, a collection's belongs-to predicate, AspectOf, ConstituentOf, or RepresentationOf is being reused beyond what its sentence warrants. The label does not by itself prove constructive grounding or a wider structural projection. Name the construction trace and Working-Model relation, the target kind or logical representation, any bridge used, the part relations, membership or boundaries the recipient can recover, the distinctions they have lost, and the proof or evidence relation required by the stronger claim. If the evidence instead diagnoses a mismatch that requires revision of the working ontology, apply `A.7.1`.

