---
chunk_kind: "child"
pattern_id: "B.1"
pattern_title: "Holon Aggregation and Part-Whole Construction"
section_id: "B.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1/B.1__006_solution.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "B.1 — Holon Aggregation and Part-Whole Construction"
  - "B.1:4 — Solution"
line_start: 46842
line_end: 46915
dependencies:
  - "A.1"
  - "A.14"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.2.7"
  - "A.22"
  - "B.1.3"
  - "B.1.5"
  - "B.1.5.CM"
  - "B.2"
  - "B.3.5"
  - "C.13"
  - "C.16"
  - "C.29"
  - "C.30"
  - "E.10.ROLE"
keywords:
---

### B.1:4 - Solution

What must we establish about the whole? If we have to infer it from the parts, which of their contributions can occur together? Which effects follow from the connections between them?

#### B.1:4.1 - Holon Aggregation Claim Frame

Start with the claim about the whole. Locate the result or property it concerns. If the answer depends on how the whole is made up, start where that result is used or that property is measured or defined. Follow the work, design or argument back to what the contributors supply there. Consider what would happen if a contribution were missing or a connection changed. What could still supply the result? Check the combinations under §4.4. Check under §4.2 which contributors are parts and which supply something from outside. Use the following entries to record the grounds you need.

```text
HolonAggregationClaim@Context:
  candidateWholeRef: U.Entity
  candidatePartRefs:
  aggregationPolicyRef?
  claimScopeRef?: U.ClaimScope
  qualificationWindowRef?
  identityOrRecognitionRule:
  partRelationRefs:
  constructionBasisRef?
  selectedStructureRef?
  wholeCharacteristicRefs?
  assuranceGroundingRef?
  neighboringNonPartRelationRefs?
  mathLensOrRepresentationRef?
```

Keep the qualifications that can change the claim or its use. Start with the evidence for the whole. If it settles the question in the relevant conditions, no further decomposition is needed for that purpose.

**Which details must the model retain?** Hold fixed everything the proposed description tells you. Vary the arrangement in ways the work permits. If two arrangements fit the description and require different answers, find the first omitted relation that could distinguish them. Add it or obtain a bound that settles the choice. For an exact answer, show why every permitted change hidden by the simpler account preserves that answer. If one suitable course suffices, look for one that works across all arrangements the chooser cannot distinguish in time (§4.4, A.22 §1). A rule can do this for a whole class at once (§4.4).

A description may suffice for one use and omit what another requires (§5.1). When the history of construction matters, identify the prescribed Method and the assembly Work independently. Use a record for the arrangement and time it documents.

#### B.1:4.2 - Distinguish part-whole claims from other claims

| Source claim | Ontology-side recovery | Subject pattern |
| --- | --- | --- |
| “This object is made of these parts.” | Identify the whole, parts, part relations and construction rule. For holonhood apply all six A.1 components and the kind-specific conditions. | `A.1`, `A.14` for `ComponentOf`, `ConstituentOf`, `PortionOf`, `PhaseOf` and aspect vocabulary, `C.13` for sum, set and slice accounts. Apply `B.3.5` when its assurance profile is selected. |
| “These items belong to this collection.” | Establish the collection's own membership rule or its grounding as a whole. Neither implies `ComponentOf`. | `A.14`, `C.13`, `C.16` for a characteristic of the collection or whole. |
| “This role is combined from role factors.” | Does this concern local system-role kinds, classification, assignment, participation, naming or everyday wording? None establishes parthood by itself. | `E.10.ROLE` first, then `A.2.7` for relations among local system-role kinds or the pattern for the recovered claim. |
| "This method has steps, parameters, guards, or variants." | Method relation structure, method family, method description, or work plan; not performed work by default. | `A.3.1` for Method identity and `B.1.5` for composition. Use `B.1.5.CM` to construct a composite Method and `C.29` when a mathematical representation-choice, transfer or reliance question remains. |
| "This run contained episodes or concurrent sub-runs." | Work occurrence holarchy with timing, evidence, occurrence identity, and work-part relation. | `A.15.1`, temporal pattern, evidence-use pattern. |
| "This graph or algebraic notation represents the structure." | Mathematical or representation description of a selected structure. | `A.22` and the applicable architecture or description pattern; `C.29` when a separate mathematical representation-choice, transfer or reliance question remains unresolved. |
| "The whole shows emergence." | Check applicable explanations within the existing whole first. Use B.2 when changed facts leave a consequential question about whether that whole remains sufficient or a new whole is required. | `B.2`, `B.2.P`, or the characteristic, measurement, architecture, capability, or Work pattern. |

#### B.1:4.3 - Work Occurrence Holarchy

A dated Work can have temporal or operational parts under A.15.1. Establish each occurrence independently of the Method's composition. C.27.TA states timing, C.27 assesses what it supports, B.1.4 combines order or temporal relations and B.1.6 combines resources. To compose effects, establish their relation and rule of composition. Neither these calculations nor a role assignment establish Work parthood.


#### B.1:4.4 - Use mathematical and other representations

Before using Γ notation or another representation, name the object and selected relation. If you inherit a graph or calculation, trace a line or term back to how it was drawn or measured and forward to what the user infers. Check the proposed connection against the assembly, its design or evidence of operation, as the claim requires. If a line could show either a planned supply or an actual transfer, keep the latter open until you have evidence of delivery. A mathematical lens can then expose a property of the represented arrangement. A graph can represent dependencies, a construction can express parthood established under A.14 and C.13, and a calculation can check an invariant or a conservative bound. A factorization alone establishes no parthood for roles, Methods or Work. A notation confers no new U-kind. Ground the rule of composition in the subject. For an unresolved question of mathematical representation, transfer or reliance, use C.29.

**Infer across the composition scales the question needs.** Name the whole and the characteristic you want to explain. Where its value matters to someone using the whole, follow their work to the point where a different value would help or hinder them. Trace the value you want to explain back to the parts and their interactions. Include changes in what one part can supply when another acts. For an existing whole, use its established constitution. For a proposed assembly, identify the parts, their intended arrangement and the conditions stipulated in the design. Report the consequence as conditional until evidence of realization warrants an actual-system claim. For a system this can be an interaction between components. For an episteme, B.1.3 traces a joint conclusion to the claims, meanings and sources being combined. For a method, B.1.5 identifies which Methods are constituents, what they contribute and how to establish whether they can jointly produce or sustain the intended result with the inputs and time available. One constituent may supply a result to the next. Several may supply one result together without a prescribed order. For an occurrence of work, A.15.1 and B.1.5.EW distinguish its actual constituent work from work elsewhere that supplies a result. C.20 identifies what joins reusable practice and knowledge in one discipline.

**From the parts to the whole.** Follow what each part supplies to the point at which the contributions combine. Use the governing process, agreement or inference to derive how they combine. For a flow, for instance, account for what returns or accumulates before treating a sum of discharges as the delivery rate. Which inputs refer to the same occurrence, resource or population? In a total of distinct occurrences count a shared performance once. To assess what that performance achieved, check each use it could serve and each promise, assignment or rule it could help satisfy. When a contribution is consumed, allow for what remains available to the others. Follow interactions that change what a part can deliver. An intermediate assembly needs its own analysis only where the rule for the whole leaves that dependence open.

**What follows from incomplete information?** Find the combinations consistent with the arrangement and evidence. If none fits, resolve the conflict before drawing a conclusion. Otherwise apply the rule to those combinations or bound the results together. For a guarantee, state the claim about the whole and the range of situations it covers. Take any limit from the rule or agreement that sets it, derive it from the intended use or identify it as a target under consideration. Check the claim for every combination that can arise in that range. One attainable violation defeats it. An interval that straddles the limit leaves the guarantee open unless you can establish an attainable violation or a tighter bound. When the same contribution can enter several totals, recover the possible overlaps. For two finite sets counted on the same basis, the sum of the counts includes their intersection twice. Subtract the overlap once for the union. The overlap lies between zero and the smaller count, so the union lies between the larger count and the sum. Other constraints can narrow that range. Could learning the overlap change the requested finding, the decision or its grounds ([§5.2](https://fpf.tools/B.1:5.2))?

**From the whole back to the parts.** For an observed result, retain combinations that could have produced it. Attribute a necessary contribution only if all of them require it. For a design, keep arrangements that can deliver the required result under the specified conditions. To promise that result, establish how to choose and carry out an arrangement with what will be known in time (C.43 §§4.2–4.3). What does fixing one part or connection then require of the rest? An option for each part taken from a different workable arrangement can give an impossible combination. Before assigning the choices separately, establish that they will still fit together or agree how the participants will coordinate them (C.32.LCA §4.4).

**When this whole is itself a part, what can change inside it?** Take two ways to obtain the same contribution. Put each into the same larger assembly. Would either change what the other parts can do together? Look for a shared resource, a timing condition or a requirement to keep this very part. A difference can matter even when today's result is unchanged. Use the [construction rule for the larger whole](https://fpf.tools/A.1:4.2.1) to establish what belongs to it and [derive the conditions on replacements](https://fpf.tools/C.31:4.1.1) from the uses that must remain possible.

**Whose capability survives a handover?** Separate what each participant received ready for use from what they produced. Remove the departing participant’s future contributions, including any decisions they made about what the others would see (§5.2). Keep what will still be available. Starting there, can the remaining team supply the missing contributions in time, obtain them elsewhere or reach the result without them? Follow the dependencies through the next use (B.1.1 §4.4). To assess independent revision, start before the first choice the team must make for itself. For a collective, establish the acting system (A.1, A.15) and its capability under those conditions (A.2.2 §§2.1, 8). To attribute a past choice, recover who could still choose and what they actually used (A.22 §4.5).

When you assert an actual encompassing whole, identify its obtaining part relation. A.1:4.2 gives the separate constructive test for possible participation in a larger assembly.

**Keep the question fixed when comparing abstractions.** A model of the complete assembly can be more or less abstract for the same question. Compare the feasible answers that each model admits under the same interpretation. Under B.5.MR a strict refinement admits at least one answer. Each answer it permits satisfies the earlier claims under the stated correspondence. The refinement excludes at least one previously admitted answer. If models answer different questions, explain how their results fit together for the receiving use. Identify the result each model must supply, check whether the results can hold together and apply the rule that connects them to the required judgement ([§5.1](https://fpf.tools/B.1:5.1)).

#### B.1:4.5 - Consider explanations within the existing whole

First ask whether the gain survives comparison on the same basis. Could a change of measurement, source, publication or representation account for it? Then hold the identity of the whole fixed. Follow changes in the parts, their connections, the methods and who actually did the work. Derive what each proposed explanation would change in the result. Where two fit, look for evidence on a connection on which they disagree.

If a supported explanation is sufficient for the receiving use, keep the existing whole and stop. Use B.2 when changed facts leave a consequential question about whether that whole remains sufficient or a new whole is required; retain an unresolved comparison when its deciding grounds are missing.

