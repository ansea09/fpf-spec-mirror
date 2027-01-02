---
chunk_kind: "child"
pattern_id: "B.1.6"
pattern_title: "Work-Resource Aggregation"
section_id: "B.1.6:2"
section_title: "Solution — separate measurement from aggregation"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.6/B.1.6__005_solution-separate-measurement-from-aggregation.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.1.6 — Work-Resource Aggregation"
  - "B.1.6:2 — Solution — separate measurement from aggregation"
line_start: 49688
line_end: 49751
dependencies:
  - "A.1"
  - "A.10"
  - "A.14"
  - "A.15.1"
  - "A.15.2"
  - "A.15.5"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.6.1"
  - "B.1"
  - "B.1.4"
  - "B.1.6"
  - "B.2"
  - "B.2-family"
  - "B.2.P"
  - "C.13"
  - "C.16"
  - "C.2.1"
  - "C.27"
  - "C.29"
  - "E.17"
  - "E.24.PUB"
  - "G.11"
  - "G.6"
keywords:
---

### B.1.6:2 - Solution — separate measurement from aggregation

First identify whose resource, which use or availability, and what period the question concerns. A reading for the entire agreed boundary or a warranted bound can answer directly. If the answer depends on combining contributions, use the following form.

> Under rule `P`, the resource values attributed to the included subjects `S` within accounting boundary `B` and time window `T` yield typed result `R`, with the stated qualifications. The result statement identifies those inputs and grounds.

When the boundary and units are yours to choose, work back from the question. Which expenditure, stock, peak demand or right to draw matters to the requested account or action? Follow that quantity through the relevant Work, participants and transfers. Select a smaller unit only where its attribution, timing or interaction with another use can change the answer. Try shifting the same total between two users or two periods. If a limit can be met in one arrangement and missed in the other, retain that distinction and any restriction on which demands can occur together. An existing rule for the whole class of jobs can establish coverage without a separate entry for each job.

**What can we still promise?** Begin when a proposal could first affect someone’s plans (C.43 §4.1.1). For each affected use, find who can draw on the resource, how much and when. Follow the proposed and existing uses together. For which periods would they compete? Bring the predicted shortage, the commitments that cause it and the assumptions about sharing back to whoever can still revise the proposal in time. Check which commitments they have the authority and means to change. If a request itself commits capacity, carry that change into the next comparison even if the proposal is later withdrawn.

For a commission to design an accounting rule, specify the inputs and how they determine the required output across the admitted jobs. Give a computed result when the commission includes applying the rule. An ordinary sentence or table may suffice for either result. Stop when it answers the receiving resource question with the required basis. If an input or relation is unknown, carry the admissible possibilities through the rule. Give a supported answer, including a threshold decision from a sufficient bound, and identify any separately requested quantity or attribution still open.

For each input, retain its subject, resource Characteristic, Scale, applicable Unit, attribution basis and uncertainty relevant to the use. A claimed performed measurement retains its C.16 Work and result; an estimated or derived value retains the source values, model and conditions that warrant it. A ledger row supplies no missing basis merely by displaying the value.

For a structured account, the following outline is optional. Ordinary prose or a table can carry the same information. Use fields marked `?` where the claim or use calls for them (§5.1).

```text
WorkResourceAggregation@Context:
  aggregationConcernRef
  claimScopeRef?: U.ClaimScope
  accountingBoundaryRefs
  timeWindowRefs
  includedSubjectRefs
  aggregatedWorkOccurrenceRefs?
  resourceUseRelationRefs?
  workPartOrOverlapRelationRefs?
  nonWorkCarrierPhaseRelationRefs?
  resourceCharacteristicRefs
  resourceValueBasisRefs
  measurementWorkRefs?
  measurementResultEpistemeRefs?
  aggregationMethodRef?
  aggregationOperationDeclarationRef?
  aggregationPolicyRef
  conversionOrNormalizationRefs?
  aggregationWorkRef?
  aggregationResultRef
  aggregationResultEpistemeRef?
  provenancePathRefs?
  admissibleUse
  stopOrReturnCondition
  nonAdmissibleOverread?
```

`stopOrReturnCondition` states when to stop or return to another pattern. Include `nonAdmissibleOverread?` only when it passes F.19's plausible-reader test. `groundedNonAdmissibleOverread?` is an alias for that same optional value.

Use §5.1 to recover the content needed for the claim, even in an existing ledger. Keep the resource value, claim content, episteme and expression distinct. Establish the Work, participation, measurement, overlap and identity claims on which the use depends under their own predicates.

#### B.1.6:2.1 - Subject Pattern Map

| Claim | Subject pattern |
| --- | --- |
| Resource Characteristic, Scale, applicable Unit and value-attribution basis | `C.16` for measurement and derived value attribution; for a claimed measurement Work, A.13 identifies its performer and A.15.1 independently admits the occurrence. Add F.6 when assignment-bound attribution is needed, and A.6.1 for bindings when used. |
| Dated aggregation Work and performer | A.13 identifies the performer, then A.15.1 independently admits the Work. Add F.6 only if the result must also identify the assignment under which the Work was performed. Method enactment and inputs remain separately governed, including A.6.1 bindings when used. |
| Work temporal part, episode, operational part, partition, overlap, retry, resumption, or later occurrence | `A.15.1` and the Work relation pattern; use `B.1.4` only to aggregate already recovered temporal relations |
| Proper temporal restriction of another enduring carrier | that carrier's identity pattern plus `A.14` `PhaseOf`; never a substitute for Work relations |
| Overlap, shared-stock, boundary, and deduplication facts | C.27.TA for interval overlap; the stock, resource-use, boundary, or accounting relation pattern for the other fact |
| Aggregation policy and typed aggregation result | `B.1.6` |
| Measurement-result and aggregation-result epistemes | `C.2.1`; A.15.PROD only when their inception through work matters |
| Source recovery, replayable reliance, provenance or publication | Recover the sources needed for the claim. Use `A.10` for a needed replayable source-to-use reliance account, `G.6` for a needed stable address of that chain, `E.17` for presenting an accepted account in one or more forms and `E.24.PUB` for publication and availability. |
| Edition currentness | `G.11` |
| Planned work or resource readiness | `A.15.2` or `A.15.5`, never a measured aggregation result |
| Transformation, whole reidentification, assurance, comparison, or decision | the applicable A.3.4, B.2, B.3, A.19, C.11, or other pattern for that claim |

