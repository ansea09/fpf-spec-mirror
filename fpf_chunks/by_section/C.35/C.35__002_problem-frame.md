---
chunk_kind: "child"
pattern_id: "C.35"
pattern_title: "Assess Generated or Discovered Results for Architecture Use"
section_id: "C.35:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.35/C.35__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.35 — Assess Generated or Discovered Results for Architecture Use"
  - "C.35:1 — Problem frame"
line_start: 95565
line_end: 95681
dependencies:
  - "A.22"
  - "A.6.M"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.ASV"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.ADR"
  - "C.32.P2S"
  - "C.32.PAD"
  - "C.33"
  - "C.34"
  - "E.18"
  - "G.5"
keywords:
  - "DSM"
  - "LLM"
  - "NAS"
  - "candidate input"
  - "discovered result"
  - "generated result"
  - "modal architecture proposal"
  - "structural discovery"
  - "structural synthesis"
---

### C.35:1 - Problem frame

Use this pattern when deciding what architecture work can rely on in a generated or discovered result. A search, simulation or analysis can suggest a design, rule one out or reveal how a system works. Which conclusion does this result support? Check before relying on it, including when you consider a candidate under `C.32`.

Primary working reader: whoever must assess an architecture result produced by DSM and MDM modularization, MBSE query and view generation, graph grammar, model transformation, NAS, DSE, QD, OEE, and NQD search, LLM-assisted architecture design, code-agent mapping, simulation, benchmark trace, or source discovery.

Typical entry phrases:

```text
"The LLM generated an architecture diagram; can it seed synthesis?"
"The DSM clustering suggests modules; is this a candidate architecture yet?"
"The MBSE query produced a view; which organization is observed, proposed, or still unestablished?"
"NAS found a Pareto point; what architecture claim can use it?"
"A graph grammar transformed the model; what preservation and bearer boundary must be checked?"
```

**Primary working object.** The generated or discovered result on which the next architecture use would rely.

**First useful move.** Point to what the tool or investigator returned. Identify the arrangement or property the result concerns. For a search, check what the tool or investigator considered and what counted as a match, even if the search returned nothing. If you have no use in mind yet, take a connection or limit from the result or from the question the search was meant to answer. Trace what would become possible or fail if you made, removed or changed it. Consider what this might help someone design, check or explain. For a search, [distinguish which designs qualify from what a particular run returned](https://fpf.tools/C.35:4). State the use you can support and any limits on it. Distinguish supported, refuted and unestablished claims about existing organization from proposals for a possible organization. Keep a proposal modal; add C.30 claim identity when the receiving use needs independent reidentification.

Keep a representation distinct from its represented object when correspondence or representation operations matter. Use `C.30.AD` or `C.30.ASV` for architecture descriptions or views, and `C.29` for a remaining mathematical-representation choice, transfer, or reliance question. Publication detail enters only when availability or form changes the use.

**Normal first result.** A short sentence can suffice; reuse an adequate existing account. When separate lines help, use:

```text
Result: <result relied on>
Organization: <organization concerned; whether the claim about it is established, refuted or unestablished, or presents a proposal>
Next use: <supported use and any unresolved condition>
Limit and return, if needed: <material limitation and how to resolve it>
```

Work back from what a practitioner must establish to take that step safely. Stop here if the account and the sources, rules and skills available in time supply those grounds (§4). Only when result identity, branch evidence, or a receiving claim must be reidentified independently, extend those four facts into the optional `StructuralSynthesisDiscoveryAdequacyNote@Project` C.2.1 episteme:
~~~text
StructuralSynthesisDiscoveryAdequacyNote@Project:
  resultRef:
  organizationConcern:
  nextArchitectureUseAndCondition:
  forbiddenOverreadOrReturn?:
  resultKindAndIdentityRule?:
  admissibleUse?:
  unresolvedConditions?:
  representationRef?:
  representedObjectRef?:
  publicationFormRef?:
  publicationOccurrenceRef?:
  presentationCarrierRef?:
  projectWorkOccurrenceRef?: U.EntityRef constrained to U.Work
  structuralSynthesisAdequacyNoteProjectUseRelationRef?: U.RelationRef under a named architecture-use or work-use predicate when that relation identity is material
  groundedArchitectureQuestionRef?:
  resultBranch?: transformation | discovery | generative-proposal
  generationOrDiscoveryMethodRef?:
  generationOrDiscoveryWorkRef?: U.EntityRef constrained to U.Work
  generationOrDiscoveryWorkAttributionRefs?: refs to obtaining F.6 performedUnderAssignment relations only when the note or receiving use expressly represents attribution
  workToTransformationOrProductionClaimRefs?:
  transformationBranch?:
    exactSourceObjectRefs:
    exactResultObjectRefs:
    transformationTraceRef:
    preservedStructure:
    lostStructure:
    actualTransformationRefs?:
  discoveryBranch?:
    observationOrExtractionBasis:
    observedInferredUnknownStatus:
    coveredRegion:
    unexploredRegion:
    uncertainty:
    validation:
  generativeProposalBranch?:
    constraintRefs:
    proposedOrganizationContent:
    knownOmissions:
    validationNeeds:
    declaredBaselineComparison?:
      exactBaselineObjectRefs:
      preservedStructure:
      lostStructure:
  obtainingConstraintGovernedUnfoldingStructureRef?: A.22.CGUS reference only
  sourceLabelRecoveryRef?:
  obtainingStructureRefs?: A.22 U.Structure references only
  modalArchitectureClaimRef?: C.30 ArchitectureClaimRef or C.2.1 ClaimAddress to its claim
  candidateAdmissionCondition?:
  bearerOrRealizationBoundary?:
  obtainingRealizedHolonStructureRefs?: positive A.22 references only
  measurementOrEvalReturnRefs?:
  bearerFeasibilityQuestionRef?:
  nextClaimOrRuleRef?:
  receivingClaimKind?:
~~~
Use the longer form for the same four facts and just the further details the recipient needs. For a comparison, use `preservedStructure` for the connections, operations or limits shown to carry over and explain why. In `lostStructure` say what the intended recipient could establish or do with the source but loses with the result, given the other information and means available at the time. Report uncertainty separately (§4). The note’s EntityOfConcern is the result designated by `resultRef`, not the reference value, representation, publication occurrence, form, or carrier used to reach it.

When publication detail is relied on, `publicationFormRef`, `publicationOccurrenceRef`, and `presentationCarrierRef` refer to the form, occurrence, and carrier, respectively; omit every one that the receiving use does not need.

The note's ClaimGraph states the organization concerned, supported next use, and any material limitation or unresolved condition. A plausible mistaken inference is corrected when that changes reliance. Do not open or fill the dossier merely to prove completeness.

Here `@Project` is a compatibility and retrieval cue only. It establishes no project entity, composite-work identity, context, authority, viewpoint, or parthood.

When the note is used in one project, `projectWorkOccurrenceRef` identifies the composite `U.Work` and `structuralSynthesisAdequacyNoteProjectUseRelationRef` identifies the relation by which that project Work uses the note. The suffix or either reference alone establishes no project locality. The admission-note episteme, its result, and the composite project Work remain distinct.

When reliance depends on the result's generation or discovery history, retain the operation and the material source, input, performer and condition facts needed to establish that history and its bearing on the result. For an express claim about a `U.Work`, `generationOrDiscoveryWorkRef` names that independently admitted occurrence: its performers have A.13 cores and A.15.1 supplies Work admission.

Include the Method reference when the receiving claim depends on that Method. `generationOrDiscoveryWorkAttributionRefs` appear only for precise assignment-bound F.6 attribution. Missing or failed F.6 attribution alone leaves independently admitted Work intact; recheck an admission premise questioned by the same finding and any conclusion depending on it. The operation, Work, attribution, admission-note episteme, result, representation and publication objects retain their distinct identities.

`actualTransformationRefs` cite independently identified A.3.4 bounded changes. A positive link from Work to an actual transformation or produced entity uses the declared predicate governing that link and its supporting facts, including A.15.PROD when its branch is selected. Return `missing-governor` under A.6.RCD when no predicate governs the link; leave missing case facts unresolved and reject a link contradicted by them.

An entry in `obtainingStructureRefs` resolves to an A.22 `U.Structure` with independently identified constituents, obtaining relation occurrences, applied constraints and a named use frame. An incomplete basis for a claim about existing organization leaves that claim unestablished.

A proposal records a possible or intended organization. To say that this organization now obtains, identify the arrangement actually in use and the grounds for the claim. Supply `modalArchitectureClaimRef` when the proposed arrangement must be independently reidentified. A result, representation, publication item, graph, cluster or description supplies only the structural facts it establishes.

**Adoption test.** Using only the account and what the next practitioner can draw on, reconstruct the four points in §1 in any equivalent wording. Recover the result, the organization concerned and whether the claim about it is established, refuted or unestablished, or presents a proposal, the supported next use and any unresolved condition, material limitation or required return. Use those grounds to justify the next step. In a search, distinguish finding one qualifying design from ruling out alternatives (§4). Where necessary, follow the references to distinguish claim content, an obtaining A.22 structure, its representation, and a publication-side object for that use. Additional identity, branch, Work, bearer, publication, evaluation, or next-claim detail appears only when the receiving use relies on it.

**What C.35 buys in practice.** The practitioner can keep a useful generated or discovered result without treating it as authority for architecture claims. Architecture use attaches to the result; changing a rendering or file does not silently change the admitted claim, and admitting a carrier does not silently admit claim content.

**Ordinary working move.** Explain the organization concerned, its actual or proposed status, what remains unestablished, and the use the result supports. Stop when the next move and any material limit or return are clear. Before claiming an existing A.22 structure, identify its constituents, their actual relationships, the constraints that apply and the use under consideration. Say when evidence leaves the present arrangement uncertain. Describe a proposal as what someone could or intends to build. Add claim identity, representation, branch, Method, Work, bearer, publication or evaluation detail when the intended use depends on it; use C.29 for an unresolved mathematical-representation choice, transfer, or reliance question.

**Not this pattern when.** If the current question is how to search, choose, measure, decide, authorize, publish, govern a reusable generator, govern a cultural-evolution case, or run the work itself, use the pattern that defines or decides that question first, including `C.36` for the cultural-evolution relation bundle. Use C.35 only when a generated or discovered result must be admitted or rejected before another architecture claim relies on it.

