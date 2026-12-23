---
chunk_kind: "child"
pattern_id: "B.1"
pattern_title: "Holon Aggregation and Part-Whole Construction"
section_id: "B.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1/B.1__006_solution.md"
commit_sha: "c908946d226420652e76fedf91c15df0fa47c439"
heading_path:
  - "B.1 — Holon Aggregation and Part-Whole Construction"
  - "B.1:4 — Solution"
line_start: 43938
line_end: 44007
dependencies:
  - "A.1"
  - "A.14"
  - "A.15"
  - "A.15.1"
  - "A.2.7"
  - "A.22"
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

Which objects make up the whole? How does their arrangement support the claim you need to make?

#### B.1:4.1 - Holon Aggregation Claim Frame

When part-whole construction is current, recover:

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

This claim frame identifies the objects, relations, and qualifications needed to rely on the aggregation claim. Include optional fields when they change that claim or its use.

Choose the model from the condition the whole must meet. For example, the carrier’s dispatch limit in §5.1 calls for the skid’s assembled mass. The lifting engineer needs the load at each support. A layout change tests the simplification. Moving the pump leaves the mass unchanged but may alter a support reaction.

If maintenance also depends on how the skid was assembled, identify the prescribed Method and the actual assembly Work independently. Use the inspection record for the arrangement it documents. Follow each composition only as far as the decision needs it.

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

A dated Work can have temporal or operational parts under A.15.1. Establish each occurrence independently of the Method's composition. C.27 addresses timing, B.1.4 combines order or temporal relations and B.1.6 combines resources. To compose effects, establish their relation and rule of composition. Neither these calculations nor a role assignment establish Work parthood.


#### B.1:4.4 - Use mathematical and other representations

Before using Γ notation or another representation, name the object and selected relation. A mathematical lens can expose a property of a selected structure. A graph can represent dependencies, a construction can express parthood established under A.14 and C.13, and a calculation can check an invariant or a conservative bound. A factorization alone establishes no parthood for roles, Methods or Work. A notation confers no new U-kind. Ground the rule of composition in the subject. For an unresolved question of mathematical representation, transfer or reliance, use C.29.

**Infer across the composition scales the question needs.** Name the whole, the characteristic under investigation and the constituent conditions on which the answer depends. For an existing whole, use its established constitution. For a proposed assembly, identify the parts, their intended arrangement and the conditions stipulated in the design. Report the consequence as conditional until evidence of realization warrants an actual-system claim. For a system this can be an interaction between components. For an episteme, B.1.3 traces a joint conclusion to the claims, meanings and sources being combined. For a method, B.1.5 identifies which Methods are constituents, what they contribute and under which conditions their organization can achieve the intended result or maintain a required condition. One constituent may supply a result to the next. Several may jointly satisfy a requirement without a prescribed order. For an occurrence of work, A.15.1 and B.1.5.EW distinguish its actual constituent work from work elsewhere that supplies a result. C.20 identifies what joins reusable practice and knowledge in one discipline.

**What carries the inference across scales?** Apply an established rule to known values. To test sensitivity, vary a condition. Can the whole still behave as before? Does it retain its identity? In the reverse direction, an observed result constrains the possible arrangements. A prescribed result constrains design. For instance, a mass budget can leave several allocations open.

A law covering the full range can carry the inference in one step. Where an intermediate arrangement matters, establish its contribution. On the skid in §5.1, swapping two masses can preserve the total and change the loads on the supports.

**Whose capability will survive a change?** What did each participant receive ready for use? For instance, could the team test the next version (§5.2)? Follow each dependency back to a contribution at risk. Could the remaining team produce it, obtain it another way or succeed without it? Trace how the team would put the contributions together (B.1.1 §4.4). For a collective, establish the acting system (A.1, A.15) and its capability under those conditions (A.2.2 §§2.1, 8). To attribute a past choice, recover who could still choose and what they actually used (A.22 §4.5).

When you assert an actual encompassing whole, identify its obtaining part relation. A.1:4.2 gives the separate constructive test for possible participation in a larger assembly.

**Keep the question fixed when comparing abstractions.** A model of the complete assembly can be more or less abstract for the same question. Compare the feasible answers that each model admits under the same interpretation. Under B.5.MR a strict refinement preserves the earlier requirements, admits at least one answer and excludes at least one previously admitted answer. If models answer different questions, explain how their results fit together for the receiving use, such as the mass distribution of this skid and the loads its particular supports can carry.

#### B.1:4.5 - Consider explanations within the existing whole

Could better parts, a corrected part relation, improved measurement or a change of functional or architectural structure explain the gain? Check also the role or Method relations, the evidence for performed Work and any correction to the source, publication or representation.

If a supported explanation is sufficient for the receiving use, keep the existing whole and stop. Use B.2 when changed facts leave a consequential question about whether that whole remains sufficient or a new whole is required; retain an unresolved comparison when its deciding grounds are missing.

