---
chunk_kind: "child"
pattern_id: "B.2.3"
pattern_title: "Meta-Holon Transition With Episteme Result"
section_id: "B.2.3:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.2.3/B.2.3__006_solution.md"
commit_sha: "23799eb0e8ff25ae71cddc2e0b5101f2f05235d8"
heading_path:
  - "B.2.3 — Meta-Holon Transition With Episteme Result"
  - "B.2.3:4 — Solution"
line_start: 47280
line_end: 47334
dependencies:
  - "A.1"
  - "A.10"
  - "A.6.2"
  - "A.6.3"
  - "A.6.3.CSC"
  - "A.6.4"
  - "B.2"
  - "B.2.P"
  - "B.3"
  - "B.3.5"
  - "C.2.1"
  - "C.2.P"
  - "C.2.P.DR"
  - "C.29"
  - "E.17"
  - "E.24.UK"
  - "F.18"
  - "F.19"
keywords:
---

### B.2.3:4 - Solution

Use B.2.3 as the `U.Episteme` specialization of B.2. Reuse its existing whole, candidate new whole, construction facts, and any optional C.2.1 records needed for this use.

#### B.2.3:4.1 - Reuse The B.2 Candidate And Complete Episteme Recognition

Start with B.2's candidate designated as a `U.Entity`, proposed for the already admitted `U.Episteme` kind. If the candidate is given, assess it directly. When the practitioner is to construct the account, start with the conclusion the recipient needs about its subject. Trace that conclusion back to the claims that could warrant it, including any relation needed to use them together. Ask whether the relevant terms designate the same objects, populations and occasions across those claims. Two local models may give the same totals while assigning them to different individuals. A total can settle a threshold for the whole. A conclusion about which individual qualified requires the distinguishing information or another ground that settles it. If an existing account already yields the required answer, give that inference. An order to construct a new unified account calls for its own result. To build it, choose its constituent claims, the inference joining them and a scheme that preserves their intended interpretation. A source consulted in this work may supply a premise without becoming a constituent of the resulting episteme.

If the account must support later revisions, vary a premise the recipient may have to reconsider. Can two models agree on every conclusion you kept and now give different answers? Keep the distinction the revised inference needs (§5.2). To develop a method from the achievements of several schools, use C.39.SMS. An account combining their claims can still leave the practitioner without that method.

For recognition, execute the A.1 criterion over that candidate, including the larger-assembly applicability and compatibility condition. Apply C.2.1 to that individual:

1. identify its interpreted claim content, including the semantic relations among its claims, under C.2.1:4.1.1;
2. identify the independently governed `U.Entity` that those claims concern;
3. identify the effective reference scheme: the designation and interpretation rules under which those claims are read about that entity; and
4. test whether the `EpistemeConstitutionRelation` among those participants obtains and yields one interpretable claim-bearing whole.

The candidate and its constitution relation are distinct, even though C.2.1 reidentifies them from the participant triple. A reference or representation alone does not establish that the constitution relation obtains. If A.1 or C.2.1 fails, do not identify the candidate as the episteme result; if a required dependency cannot be evaluated, return `unknown`.

For an established episteme result, B.2's `resultHolonRef` designates that individual and `resultHolonKindRef` resolves to `U.Episteme`. Preserve a preliminary or unresolved judgment in an optional C.2.1 assertion only when a receiving use needs it; B.2:4.4 governs that distinction.

#### B.2.3:4.2 - Keep Constitution And Neighboring Relations Separate

The ClaimGraph, EntityOfConcern, and effective ReferenceScheme are the three participants of C.2.1's `EpistemeConstitutionRelation`. C.2.1:4.1 identifies the ClaimGraph and ReferenceScheme as epistemic constituents of the interpretable claim-bearing whole. Establish that constitution for the candidate, and recover any further claimed part or composition relation under its pattern.

The EntityOfConcern remains an independently governed entity related through aboutness and reference. Keep all other questions in their relations:

- empirical grounding uses `EpistemeEmpiricalGroundingRelation` only when designated empirical claims have current claim-to-world mappings involving the grounding holon;
- viewpoint selection for a describing use follows `E.10.D2`; `U.View` recognition requires `E.17.0` conformance of the episteme to a viewpoint;
- publication occurrence, publication form, carrier, source use, and C.29 representation remain distinct from the episteme and its constitution;
- an acting System first has the A.13 core and A.15.1 independently admits its synthesis Work under a Method; F.6 enters only if the receiving transition account also consumes precise assignment-bound attribution through the obtaining A.13 assignment, while any transformation remains a separate claim; and
- evidence and assurance support or challenge the claims being made, including claims about constitution; they add no identity discriminator to C.2.1's ClaimGraph/EntityOfConcern/ReferenceScheme triple.

Add only the neighboring object or relation required by the receiving use. Establish each such relation under its predicate and participants; keep it separate from the episteme's identity positions.

#### B.2.3:4.3 - Episteme Trigger Interpretation

B.2’s optional `MHTTriggerProfile` concerns the existing whole. Use these cues to investigate a proposed episteme. Establish its own identity and claims independently. It has no agency.

| Cue recorded in `MHTTriggerProfile` | Episteme-case reading | Subject pattern kept visible |
| --- | --- | --- |
| Delimitation change | Recover what changed in claim content, EntityOfConcern or effective ReferenceScheme. Identify a claim scope when the claim requires one. | `C.2.1`, `A.7`, source-use patterns |
| Objective or evaluation change | Does the candidate answer a question that the collection did not answer as one claim-bearing whole? | `C.2.1`, `C.16`, `E.21` or relevant evaluation pattern |
| Supervision or coordination change | Recover a supervision or coordination relation under its defining pattern. Principles, axioms, invariants, reference schemes, and claim-graph constraints instead organize claim interpretation; inspect that change as a constitution or claim-composition claim rather than filling a relation-occurrence field with it. | `C.2.1`, `A.6.0`, `A.6.1`, `C.29` when formal lens is current |
| Capability or closure claim | Which new explanation, prediction, specification or coordination does the candidate support? Establish the grounds for that use. | `C.2.1`, `C.16`, the pattern for that use; `A.10` for a needed replayable source-to-use account |
| Agency threshold | The episteme remains non-agentive. For an agency-characteristic claim, recover the System and characteristic predicate, with any scope and window required by the receiving use, and test the characteristic independently; that characteristic claim does not require an assignment. A precise agency claim requires the separate A.13 core. For Work and attribution apply `CC-B2.3-5`. | `A.12`, `A.2.1`, `A.13`, `A.19`, `C.16`, `A.15.1`, `F.6` |
| Temporal consolidation | A chronology or source-currentness change prompts inspection of the knowledge body. Test any changed ClaimGraph, EntityOfConcern or effective ReferenceScheme under C.2.1; currentness alone changes none of those identity values. | `C.2.1`, `C.27`, `G.11`, `E.17`, and source-use patterns |
| Context reframe | Which change to terms, reference schemes or EntityOfConcern mapping affects interpretation? | `C.2.1`, `A.6.3`, `A.6.4`, `F.18` |

These cues identify claims and relations to inspect. They neither constitute the candidate episteme nor select B.2; the facts, A.1 criterion, C.2.1 constitution test, and B.2 existing-whole/new-whole comparison decide the result.

#### B.2.3:4.4 - Blocked Readings

Recognition of an episteme result establishes neither agency, publication authority, nor inherited assurance. Use the applicable subject patterns for those separate claims; the non-use cases in :0 identify the other operations.

