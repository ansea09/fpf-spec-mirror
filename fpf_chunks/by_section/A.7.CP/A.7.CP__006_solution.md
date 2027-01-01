---
chunk_kind: "child"
pattern_id: "A.7.CP"
pattern_title: "Constructive-Premise Compact and Reasoning-Basis Use"
section_id: "A.7.CP:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.7.CP/A.7.CP__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.7.CP — Constructive-Premise Compact and Reasoning-Basis Use"
  - "A.7.CP:4 — Solution"
line_start: 31467
line_end: 31558
dependencies:
  - "A.7"
  - "A.7.1"
  - "A.7.2"
keywords:
  - "ClaimUsedAsReasoningBasisRelation@Context"
  - "adopted premise or conditional assumption"
  - "constructive-premise claim"
  - "dated reasoning Work"
  - "exact receiving claim or result"
  - "selective reopen"
---

### A.7.CP:4 - Solution

#### A.7.CP:4.1 - Publish the compact once

The compact carries these stable claim contents:

1. **`A7CP-01 Existence and obtaining`.** World-side obtaining is not created by a claim, database row, predicate, or publication merely representing it.
2. **`A7CP-02 Constructive settlement`.** When identity, constitution, dependence, or obtaining changes a consequence, name the construction or direct governing relation that grounds it; a reconstructible trace is not itself the world construction.
3. **`A7CP-03 Constitution and social objects`.** Constituting acts, admitted systems, and the relations they institute remain distinct from descriptions of those acts and relations.
4. **`A7CP-04 Epistemic openness and fallibility`.** Evidence and reliance may remain unresolved without turning unresolved evidence into a third world-side obtaining mode.
5. **`A7CP-05 Representation boundary`.** Descriptions, logical forms, database rows, graphs, and publications represent or carry claims under their applicable relations; their form alone does not establish the truth of their world-side claims.
6. **`A7CP-06 Agency and work attribution`.** A `U.MethodDescription` episteme describes an admitted `U.Method`; for a performed-Work claim, recover each performer through A.13 and let A.15.1 independently admit the dated `U.Work`.

    Only when the claim or its receiving use expressly consumes precise assignment-bound attribution does F.6 separately relate that Work to the same obtaining A.13 assignment; F.6 identifies neither the assignment nor the performer, neither the system-role kind nor the assignment acts, and missing or failed attribution alone leaves independently admitted Work intact.

    Recheck any admission premise invalidated by the same finding and its dependent conclusions under A.15.1. A result follows only through its own separately established relation—for example, a production, operation-result, measurement, evaluation, decision, delivery, or acceptance relation—not from Work in general.
7. **`A7CP-07 Kind discipline`.** Use direct existing kinds and local admission before proposing a universal kind, root relation, or role-like surrogate.
8. **`A7CP-08 Scoped pluralism`.** Different source traditions or apparatuses may be useful for different receiving claims; compatibility is tested by consequences, not achieved through prestige hierarchy.
9. **`A7CP-09 Structure and wholeness`.** A description of structure is not the structure; not every construction is mereology, and `C.13` alone defines constructional mereology.
10. **`A7CP-10 Time, identity, and currentness`.** World-side temporal qualification, occurrence identity, claim/publication currentness, and source supersession are separate questions.
11. **`A7CP-11 Subject-pattern separation`.** Capability, state, architecture, role, method, work, evidence, permission, and relation families retain their subject patterns even when an ontology method diagnoses a conflict among them.
12. **`A7CP-12 Formal projection non-reversal`.** With CT2R and formalization, several participants can appear as one. Two different relations can receive the same sign or one can disappear. To find out which you can still tell apart, check how the representation was made. Trace the intended conclusion to its premises. Which must hold whenever this representation is obtained? Vary what the representation leaves open and establish any remaining premises independently for the intended subject. Logical validity or representation form alone establishes no unique world construction.

The twelve IDs form a stable closed compact in this pattern. They are not steps, completeness criteria for every ontology use, or twelve intrinsic premise kinds.

#### A.7.CP:4.2 - Record reasoning-basis use

`Premise` and `assumption` name postures of claim use, not disjoint claim kinds.

```text
ClaimUsedAsReasoningBasisRelation@Context <: U.Relation

RelationSignature:
  BasisClaimSlot:
    SlotKind: BasisClaimSlot
    ValueKind: U.Episteme
    refMode: U.EpistemeRef
  ReasoningWorkSlot:
    SlotKind: ReasoningWorkSlot
    ValueKind: U.Work
    refMode: WorkRef
  ReceivingReasoningResultSlot:
    SlotKind: ReceivingReasoningResultSlot
    ValueKind: U.Episteme
    refMode: U.EpistemeRef

semanticDirection: BasisClaimSlot -> ReceivingReasoningResultSlot
  through the named ReasoningWorkSlot
ReasoningBasisPostureValue ::= adoptedPremise | conditionalAssumption

RelationOccurrenceQualifiers:
  basisClaimAddress: ClaimAddress
  posture: ReasoningBasisPostureValue
  reasoningUseScope?: U.ClaimScope
  modelUseStructureRef?: SelectedStructureReference

OccurrenceIdentity:
  <basis-claim edition and claim ID,
   reasoning-work occurrence,
   receiving-result edition,
   posture,
   reasoningUseScope when present,
   maximalContinuousRelianceInterval>
```

`BasisClaimSlot` is the claim-bearing episteme used, and `basisClaimAddress` is a `C.2.1 ClaimAddress` selecting the claim inside that same edition by its intrinsic ClaimGraph identity. `ReasoningWorkSlot` is the dated reasoning, choice, ontology-analysis, or reconciliation `U.Work` that relies on it. `ReceivingReasoningResultSlot` is the claim, comparison, decision, or other claim-bearing result episteme whose content that Work forms or revises using the basis claim. If the practical result is world-side, use the direct result claim that bears on it; the world-side object retains its subject pattern.

For a claim about reasoning Work, recover the Systems that actually performed it under A.13 and A.15.1. Several contributors can perform one occurrence together. A participant who supplied an earlier conclusion may have performed different Work. Establish F.6 attribution to the relevant obtaining assignment for each contribution where that attribution matters. The assignment must have the actual performer as its holder and cover the Work. A supported conclusion can be used while the history of its production is still open.

Claim episteme, described Method when one is used, Work occurrence, assignment occurrence, attribution, use posture, receiving result, and any world-side result remain distinct. The words “premise” and “assumption” are not relation participants.

The relation obtains during the maximal continuous interval in which the named work relies on the basis claim to form or revise the receiving result. Access, citation, publication, co-location, or use of the claim elsewhere in the same work is insufficient.

`reasoningUseScope` appears only when this premise use is narrower than or otherwise differs from the receiving result's declared claim scope; `modelUseStructureRef` appears only when an independently selected `BoundedModelUseStructure` changes interpretation. Source currentness, evidence, publication, work method, and the receiving result's own governance remain with their subject patterns.

One occurrence is identified by the basis-claim edition and ID, reasoning-work occurrence, receiving-result edition, posture, any distinct scope of that reliance, and maximal continuous reliance interval. If one Work uses the same basis claim for two independent results, record two relation occurrences that share the Work participant but name different receiving results; do not duplicate the Work. An actual change to any of these identity values identifies a different or later result-specific occurrence. Correcting a later assertion about the same historical use does not itself change that occurrence.

#### A.7.CP:4.3 - Keep posture and transition explicit

`adoptedPremise` means the named work presently uses the basis claim as accepted support for the receiving result. `conditionalAssumption` means the work uses it for that result only in a narrower model, scenario, proof, or branch with an explicit test, defeater, or reopen condition. Every conditional assumption used can function as a premise inside that bounded subargument; not every adopted premise is conditional. Neither posture changes the basis-claim episteme's intrinsic kind.

The same claim can have different postures in different Work or for different receiving results of one Work. An actual posture transition creates a later occurrence for the affected receiving result. Reconsider that result and its dependents; another result remains reusable when its own premise use and all other consumed grounds remain unchanged.

#### A.7.CP:4.4 - Use the cheapest truthful path

1. Name the reasoning work and each receiving claim, decision, comparison, or other claim-bearing result it is forming.
2. For each result, find the steps that support it. Which claims did the performer use to justify those steps? For earlier work, trace the inference in the argument as made at the time. If the evidence still allows different accounts, identify what the accounts would imply for that step. Where the performer could resolve a material difference, ask about it and compare the reply with the earlier work. Match the premises used to the compact claims in the applicable edition. Cite a claim’s ID only if you can establish that the performer relied on that claim for this result. Leave uncertain uses open even if the same claims could justify the result now.
3. For the same Work, distinguish uses by basis claim and receiving result (including editions), posture, any difference in use scope and maximal continuous interval of reliance.
4. Name `reasoningUseScope` wherever the scope differs from the receiving claim’s. Add `modelUseStructureRef` only for an independently selected structure that changes interpretation.
5. Keep evidence, currentness, source use, kind admission, subject construction, work method, and result governance with their subject patterns.
6. Stop when every load-bearing receiving result points to its premise-use occurrences. If the history cannot be recovered, say which use remains in doubt and what that prevents you from claiming (§4.2). While matching a premise, compare candidate entries by what the inference draws from them. Stop once the reliance is clear or the available evidence gives out. No further survey of the compact is needed.

