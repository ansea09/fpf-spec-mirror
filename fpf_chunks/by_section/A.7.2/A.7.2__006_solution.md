---
chunk_kind: "child"
pattern_id: "A.7.2"
pattern_title: "FPF Ontology-Premise Reconciliation"
section_id: "A.7.2:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.7.2/A.7.2__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.7.2 — FPF Ontology-Premise Reconciliation"
  - "A.7.2:4 — Solution"
line_start: 31398
line_end: 31512
dependencies:
  - "A.10"
  - "A.7.1"
  - "A.7.2"
  - "A.7.CP"
  - "C.2.1"
  - "C.29"
  - "E.17"
  - "E.24.PUB"
  - "G.11"
keywords:
  - "actual source-use relations"
  - "context split"
  - "dated FPF applications"
  - "exact used clauses and premises"
  - "optional convergence"
  - "result claims or decisions"
  - "same receiving claim or consequence"
---

### A.7.2:4 - Solution

#### A.7.2:4.1 - Recover the conflict

1. Name the disputed receiving claim or decision. Recover the wording, edition, scope and intended force of each clause. Are they alternatives under consideration, or must they govern the same claim or decision together?
2. To compare rules, try to separate what one clause accepts as sufficient from what the other requires. Construct a case that meets the first condition. Can the second still be missing? Then try the reverse comparison. For instance, check who may sign a chart and when a separate appointment could take effect (§5). Use only situations within the common scope that the shared background conditions allow. Follow each clause under the same facts and interpretation to what it requires, permits, rules out or leaves open. One admissible case that would require incompatible answers establishes a conflict for joint use over the proposed range. Agreement in one case settles only that case unless the reason for agreement covers the range.
3. When the question concerns actual applications, recover the result claim or decision, the facts, the clause or premise applied and the practical consequence for each. Recover dated Work and source-use occurrences to the extent the historical claim needs them. Use A.7.CP reasoning-basis occurrences for claims actually used.
4. Compare the consequences for the same receiving use. One clause can leave a choice open that the other settles. Check whether both can be honored, including any right each would grant. Where differing scopes remove the conflict, explain the split. A decision that both clauses support in one case can be returned for that case even if their consequences differ elsewhere. A conclusion about compatibility across their shared domain needs grounds covering that domain. If one procedure must serve several scopes, include every case it must handle, even where only one clause applies. Work out what the applicable clauses require in each case. Can the performer tell which applies when they must act? Group cases by everything they can tell apart in time. In each group try one move that meets the applicable demands in every case. Even disjoint scopes can leave the performer unable to comply if they look alike and call for incompatible moves. Can the work still finish as required in every one of those cases (A.3.2.DE §4.1.1)? Follow every possible outcome. At a choice that must remain open, cover every promised option from the same preparation, even when the same participant decides again. At each later choice regroup the remaining histories by what the person or system choosing then can tell apart. Each group needs a common response, even if an earlier participant knew more. Test the responses together for compatibility and timely completion. If that fails, try other permitted earlier moves, including ones that change what the next performer can learn. To rule out a procedure, account for all the alternatives it could use. If no move works before an irreversible deadline, identify the incompatible demands on that decision and what earlier information, available action or changed timing could resolve them. The two rules can still be in force.
5. Compare source content through direct evidence, formal-semantics, domain, scope, and currentness patterns. Do not rank source labels.
6. To propose a distinction, trace each conclusion to the facts that would warrant it. Could the same word refer to different things, such as a part and an item on a list? For a disputed action, find the step each rule would enable or prevent and what must hold for someone to take it. Use the applicable FPF relations to distinguish what an act creates or changes from what its record establishes. For the assignment in §5, compare the grounds for approaching someone with those for treating that party’s decision as effective. Test them against subject evidence and only the `A7CP-*` claims used by the reconciliation work.
7. When the comparison establishes a defective clause or subject-pattern decision, trace which decisions depend on the faulty step. Try correcting that step alone. Keep each decision whose grounds still hold and repair those left unsupported. Where several repairs work, try leaving out each change in turn and retain it only if the remaining repairs no longer suffice. Follow the changed rule through the disputed case and check its consequences over the range for which compatible use is claimed. Re-evaluate the affected recorded conclusions under the repaired clauses when the receiving decision relies on them. Where the grounds warrant neither correction, use the appropriate `doNotCompose` or `unresolvedEscalation` result under §4.2.
8. Return one declared result with affected use, stop, and reopen condition.

#### A.7.2:4.2 - Use one closed reconciliation result set

The result episteme uses exactly one local disposition:

- `reconciledCompatibility` — the repaired clauses support compatible use for the named claim and scope, with checked application results when those results are at issue;
- `contextSplit` — the claims hold separately and the receiving use needs the distinction between their contexts or scopes to avoid a spurious conflict;
- `doNotCompose` — both may remain current, but their outputs must not be combined for the named use;
- `unresolvedEscalation` — evidence or decision authority is insufficient, with the blocked use and receiving subject pattern named;
- `noConflictStop` — the apparent conflict disappears on recovering the claims, consequences or scopes and no separate treatment is needed.

These are reconciliation-result dispositions, not new U-kinds. Compatible co-use is demonstrated only when warranted. A conflict does not have to end in one winner.

#### A.7.2:4.3 - Record claim-relative source use

Use this relation when the question is which source a particular decision or reconciliation actually used. A comparison of proposed clauses can instead give the conditions and implications that follow from their text. A claim that someone used either clause in earlier work has its own historical grounds.

`OntologyClaimSourceUseRelation@Context` relates one source episteme, one receiving ontology claim, and the dated ontology-decision or reconciliation work occurrence that consumes that source for that claim. It is local to this use and does not create a universal source-authority relation.

```text
OntologySourceUseFunctionValue ::=
  formulateReceivingClaim
  | constrainReceivingClaim
  | testOrStressReceivingClaim
  | interpretFormalOrImplementationSemantics
  | compareReceivingAlternatives
  | traceLineage

OntologySourceUseDispositionValue ::=
  adopt | adapt | reject | comparatorOnly | lineageOnly | unresolved

ReceivingClaimChangeDispositionValue ::=
  changed | unchanged | undeterminedPendingResolution

OntologyClaimSourceUseRelation@Context <: U.Relation

RelationSignature:
  SourceEpistemeSlot:
    SlotKind: SourceEpistemeSlot
    ValueKind: U.Episteme
    refMode: U.EpistemeRef
  ReceivingOntologyClaimSlot:
    SlotKind: ReceivingOntologyClaimSlot
    ValueKind: U.Episteme
    refMode: U.EpistemeRef
  OntologyDecisionWorkSlot:
    SlotKind: OntologyDecisionWorkSlot
    ValueKind: U.Work
    refMode: WorkRef

semanticDirection: SourceEpistemeSlot -> ReceivingOntologyClaimSlot
  through the named OntologyDecisionWorkSlot

RelationOccurrenceQualifiers:
  sourceUseScope: U.ClaimScope
  useFunction: OntologySourceUseFunctionValue
  sourceContentSliceRef?: U.EpistemeRef
  sourceContentKindRef?: U.KindRef
  modelUseStructureRef?: SelectedStructureReference
  sourceCurrentnessResultRef?: U.EpistemeRef
  receivingClaimCurrentnessResultRef?: U.EpistemeRef
  landedFPFDecisionRef?: U.EpistemeRef
  evidenceUseRelationRefs[]?: U.EntityRef
  disposition?: OntologySourceUseDispositionValue
  blockedOverreadRef?: U.EpistemeRef
  receivingClaimChangeDisposition?: ReceivingClaimChangeDispositionValue

OccurrenceIdentity:
  <source-episteme edition,
   receiving-claim edition,
   ontology-decision work occurrence,
   useFunction,
   sourceUseScope,
   maximalContinuousUseInterval>
```
The source participant is the source episteme and edition consumed. The receiving participant is the ontology-claim episteme and edition being formulated, constrained, tested, interpreted, compared, or traced.

For actual ontology-decision `U.Work`, use A.13 for each performer and admit the Work independently under A.15.1. A single jointly performed decision and the use of earlier results from others have different performance histories. For an assignment-bound claim use F.6, matching the holder of the relevant assignment to the participant who actually performed that contribution.

The minimal occurrence needs only those three participants, `useFunction`, `sourceUseScope`, and the maximal continuous interval during which the named Work consumes content from that source episteme for that receiving claim. Look for the passage used, its function and the time of use in the decision record, dated drafts or other evidence of that work. If a gap matters, identify what would distinguish the possible histories. When participants could supply that information, ask about that step and compare their account with the record. Leave the occurrence or its extent open where the evidence still allows different answers. Two mentions a week apart can leave it open whether use continued between them. Citation, access, bibliography membership, prestige, publication status, or co-location alone is insufficient.

If the Work consumes a separately identified claim or content episteme within the source, `sourceContentSliceRef` names that slice.

A different consumed source or receiving-claim edition, Work occurrence, function, scope, or maximal continuous use episode identifies another occurrence. Correcting knowledge of the same actual episode changes the assertion, not that occurrence. A changed optional qualifier identifies another occurrence only when it changes the direct use predicate; a later review record alone does not.

Add `modelUseStructureRef` only when one independently selected `BoundedModelUseStructure` changes interpretation of this use. Add source-content kind, currentness-result, published-decision, evidence-use, disposition or receiving-claim-change references only when the reconciliation asserts or consumes that item under its subject rule.

A `blockedOverreadRef` additionally requires F.19's independent local ground, plausible intended-reader error and effect on truth, understanding or use; state only the smallest needed correction. A recorded `unresolved` disposition needs no fabricated blocked-overread episteme.

Record `unchanged` only when the Work reaches that result; an absent change disposition makes no claim.

#### A.7.2:4.4 - Identify source-use conflict without ranking traditions

`OntologySourceUseConflictFinding@Context <: U.Episteme` cites two or more source-use occurrences and states a conflict only when their content bears on the same receiving claim or same practical consequence in the same scope and their conclusions cannot jointly hold.

Different use functions are neither automatically comparable nor automatically insulated. Compare their content through direct evidence, formal-semantics, domain, scope, and currentness patterns. A finding can support adoption, adaptation, rejection, context split, non-composition, or unresolved return only with the counterexample, contradiction, proof consequence, or evidence relation that warrants it. “Stronger source” without claim-specific grounds is not a resolution.

#### A.7.2:4.5 - Stop and reopen

Use `contextSplit` if the recipient must keep the scopes apart, `noConflictStop` if recovery removes the apparent conflict without that need. Use `doNotCompose` for a combination the applicable rules exclude. For an unresolved decision identify the missing grounds or authority, the source to consult and the use that remains blocked.

Reconsider affected uses when a source or receiving-claim edition changes, needed currentness changes, new domain or formal evidence bears on the same claim, a grounded blocked-overread issue becomes relevant, the consumed FPF decision changes, or later applications of repaired clauses yield incompatible same-scope consequences. Reopen only dependent source-use, application-result and receiving decisions; preserve results whose grounds remain unchanged.

