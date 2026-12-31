---
chunk_kind: "child"
pattern_id: "D.2"
pattern_title: "Identify Who May Benefit or Bear Harm"
section_id: "D.2:2"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/D.2/D.2__005_solution.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "D.2 — Identify Who May Benefit or Bear Harm"
  - "D.2:2 — Solution"
line_start: 114344
line_end: 114396
dependencies:
  - "A.1"
  - "A.15"
  - "A.3.4"
  - "B.1"
  - "C.11.DUA"
  - "C.16"
  - "C.29"
  - "C.30.ILC"
  - "D.1"
  - "D.3"
  - "D.4"
  - "D.5"
  - "D.6"
keywords:
---

### D.2:2 - Solution

What would change, and for whom? Start from the action or arrangement and any benefit it promises. Use an existing account if it identifies the affected parties and explains the consequences that matter here. Otherwise trace the changes in work, use or dependency to the entities that may experience their effects. Say which connections already exist, which the proposal would create, and which effects are observed or predicted. If you cannot tell who might experience an effect or how it would reach them, use `A.1.CSD` to investigate and state what remains unknown.

**Whose loss might look like success?** Start with what improved for one constituent. Follow what it now takes from, contributes to or stops others contributing to the whole. Find what the whole makes possible or easier for that constituent. Trace the help to its providers and other users. Compare what they could supply and receive if the same choice were repeated or made by others. Start also from an improvement for the whole. Find who would have to sustain it. Who might have to leave or lose an option even if the workload stayed the same? For a service, compare who could use it before and after the change, including those who can no longer get in or no longer have a way to report a problem (A.1.CSD §4.1). Their absence can make the reported result look better. Identify a possible loss as such until its occurrence is supported.

Connect each material consequence to the party or entity affected, the value premise that makes it matter and the conditions under which the change could produce it. If the claim concerns a whole, establish how the effects on its constituents bear on the property in question. A saving for one office may be extra work for another. For a claim about a constituent, trace the change back to its own circumstances. The aggregate alone can conceal a redistribution. If the claim concerns other settings, establish which conditions of that explanation hold there. State any question that remains. Use D.3 when the sides and their tension need describing. When an adequate account of the conflict already exists, it can go directly into the D.4 comparison.

Use `EthicalConcernEntry@Context` when the practitioner or a recipient needs to recover these connections for comparison or revision. Keep its content in the existing answer or working note when that suffices. If an existing note says only “level or scope”, recover which relation, affected population or applicability condition the note identified. Retain a reference to a `U.WorkScope` with the capability it qualifies, or to a `U.PublicationScope` with the publication view or form it qualifies. If the meaning of the old label is still unclear, keep the original wording and identify that uncertainty. Add the evidence, value-frame editions and supporting relations on which the stated concern relies.

```text
EthicalConcernEntry@Context:
  ethicalConcernRef
  affectedEntityOfConcernRef
  valueFrameEditionRefs?
  claimScopeRef?: U.ClaimScope
  qualificationWindowRef?
  compositionRelationRefs?  // identified whole and constituent, when their relation matters
  affectedPopulationOrAreaRefs?  // who is included or where exposure occurs
  affectedHolonRefs?
  affectedEpistemeRefs?
  roleWordRecoveryRefs?: E.10.ROLE results when the relevant role meaning needed clarification
  localSystemRoleKindRefs?: FinSet(U.KindRef)
  systemRoleClassificationAssertionRefs?: FinSet(U.EpistemeRef)
  systemRoleAssignmentRows?: FinSet({
    assignmentSpeciesRef: U.RelationKindRef constrained under U.SystemRoleAssignment
    assignmentOccurrenceRef: U.RelationRef constrained to an obtaining occurrence of assignmentSpeciesRef, with participants, holder, applicability, and extent recoverable
  })
  participationOrAffectedPartyRelationRefs?: direct relation refs
  participationOrAffectedPartyMissingGovernorRefs?: A.6.RCD results
  responsibilityRelationRefs?: direct relation refs
  responsibilityMissingGovernorRefs?: A.6.RCD results
  commitmentRelationRefs?: direct relation refs
  commitmentMissingGovernorRefs?: A.6.RCD results
  permissionRelationRefs?: direct relation refs
  permissionMissingGovernorRefs?: A.6.RCD results
  authorityRelationRefs?: direct relation refs
  authorityMissingGovernorRefs?: A.6.RCD results
  interestOrConcernRefs
  capabilityOrFunctioningConcernRefs?
  methodRefs?
  workRefs?
  transformationRefs?
  expectedConsequenceRefs
  evidenceRefs?
  uncertaintyOrCurrentnessCondition?
  nextSubjectPatternLocator?  // when the next question calls for another pattern
```

Identify who might benefit or bear harm. This can answer the question. Where more is needed, say how to use that finding. It does not require a separate dossier or new inquiry before the concern can be discussed. A proposed inquiry goes through `C.11.DUA` when its receiving contribution or feasibility is unresolved; conflict description and decision use remain with `D.3` and `D.4`.

Material systems and epistemes can be affected EntitiesOfConcern. For an episteme such as a standard, state which uses and interests make its change ethically relevant.

