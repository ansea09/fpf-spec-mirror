---
chunk_kind: "child"
pattern_id: "C.32.MLAO"
pattern_title: "Architecture Candidates to Reduce Cross-Scope Residuals"
section_id: "C.32.MLAO:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.MLAO/C.32.MLAO__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.32.MLAO — Architecture Candidates to Reduce Cross-Scope Residuals"
  - "C.32.MLAO:1 — Problem frame"
line_start: 91880
line_end: 91974
dependencies:
  - "A.10"
  - "A.19.CPM"
  - "A.19.SelectorMechanism"
  - "A.6.M"
  - "B.2"
  - "B.2.P"
  - "B.3"
  - "C.11"
  - "C.18"
  - "C.19"
  - "C.19.1"
  - "C.29"
  - "C.30.ILC"
  - "C.30.LCA"
  - "C.30.STRAT"
  - "C.30.TFS-REL"
  - "C.31"
  - "C.31.ASAP"
  - "C.32"
  - "C.32.ACE"
  - "C.32.ACS"
  - "C.32.CONWAY"
  - "C.32.FAIL"
  - "C.32.PAD"
  - "E.10"
  - "E.10.ARCH"
  - "G.5"
keywords:
  - "Pareto front"
  - "conflict between local and whole outcomes"
  - "declared scope"
  - "former search term “multilevel architecture residual optimization”"
  - "holon scale"
  - "ideality pressure"
  - "residual-reducing candidate frame"
  - "scale amenability"
  - "stepping stone"
---

### C.32.MLAO:1 - Problem frame

Use this pattern when you have located a loss that persists under the present architecture and need alternatives for a given period. What prevents the contributions from working together? What could change that dependence? Start from the affected results and the connection identified under `C.30.ILC`. A change may help the whole and harm a constituent, or improve one use of a shared result while impairing another. Both effects can occur together.

Primary working reader: an architect or architecture-responsible practitioner who has already recovered a residual and must prepare candidate changes without calling a local improvement a whole-holon optimum.

Typical entry phrases:

```text
"The local architecture improvement made another scope worse."
"The platform helps product teams but grows evidence exceptions."
"Local agent autonomy conflicts with the control or policy scope."
"The method template speeds authoring and slows review."
"The graph looks better, but which architecture change reduced the residual?"
```

**First question.** What keeps the contributions from working together? If no change has been proposed, check which choices each use would allow. Try separating incompatible choices or changing how a common choice could be supplied. Follow the proposed change through a use it would affect. Where would work disappear, be added or pass to someone else? Before extending the answer to all the work in question, check which uses the change would affect differently ([§4](https://fpf.tools/C.32.MLAO:4)). See [§5](https://fpf.tools/C.32.MLAO:5) for qualification across a product family.

The primary `EntityOfConcern` is a residual-reducing candidate frame for one grounded architecture question. The frame identifies conditions that conflict when the required contributions are combined. Each pair may be compatible while the whole combination exceeds a shared limit. Identify the combination the original question actually requires. A candidate may change how contributions are provided or connected. If it depends on a different use or a revised agreement, say who can choose that change and assess it on that basis. When previous work transferred a burden, follow it to the participant who now bears it. The described holon can be a system, organization-as-system, discipline, AI-agent setup, built asset, episteme, work occurrence, or an instance of another admitted holon kind. Recover source labels such as practice, culture, tradition, style, or method before architecture use. Use `E.10.ROLE` for unresolved `role` wording: it may resolve to a local system-role kind, an assignment occurrence, a participant position in a direct relation, a function claim, an organization or representation position, or ordinary wording. Carry only the recovered object or relation, never a generic role-side structure. Candidate Systems, assignments, Methods, plans, and structures remain modal content until their own facts obtain; a publication family appears only under its applicable pattern. Use `E.24.PUB` for a publication occurrence and audience availability; add `E.17` when a source-backed face and source return are needed. C.32.MLAO is not a universal optimizer, adequacy claim, selector, decision, assurance argument, publication pattern, or software-system-only pattern.

What goes wrong if C.32.MLAO is missed: local success is called whole-holon architecture success, or an optimization phrase hides the residual that shifted to another composition scale or another declared scope.

For each design you develop, explain how it would reduce the loss, who might take on new work and which uses would still be possible. Include when to go back to the source if a later use needs details you left out.

Begin with the scoped conditions the affected contributions must meet together. Trace their connection to the recipient and propose a change that could make the conditions jointly achievable. Include any work, delay or loss a proposal moves to another participant.

A reader should be able to trace the gain and any new burden to the affected parts, wholes and uses. Show which connections each proposal would keep or change, what remains unresolved, the period the assessment covers, when to stop and what would call for another look.

Use C.32.MLAO only after residual triage. Do not use it to recover the residual, justify a mathematical lens, rank or select candidates, choose locally, declare a selected-set result, publish it to an audience, or decide the project architecture.

Common exits by claim kind:

- `C.30.ILC` when the residual is not recoverable yet.
- `C.32.ACS` when architecture-characteristic criteria rows are missing.
- `C.32.ACE` when eval programs or eval results are the current claim.
- `C.29` when a question remains about choosing, transferring, or relying on a mathematical representation; a sufficient subject-level mathematical result can finish without that separate account.
- `A.19.CPM` for explicit comparison, `A.19.SelectorMechanism` for set-returning selection, `C.11` for local choice, and `G.5` for selected-set result declaration.
- `C.18` and `C.19` for archive, front, pool treatment, or stepping-stone retention.
- `C.30.AD` for architecture-description work, `E.17` for a source-backed publication face and source return, and `E.24.PUB` for the publication occurrence and audience availability.
- `C.32.PAD` for project decision.

The first useful output is an account of candidate changes, the residual each addresses and its possible new burden. An ordinary explanation can suffice. Use `CrossScopeArchitectureResidualOptimizationFrame@Project` when a structured record helps retain or compare these contributions:

In an earlier candidate card, read `affectedCompositionScaleOrScope` as `affectedHolonScaleOrScope` and `declaredCompositionScaleRefs` as `declaredHolonScaleRefs`. Interpret the referenced parts, wholes or scopes as recorded. C.30.ILC gives the spellings for split and merge actions.

Use `declaredHolonScaleRefs` for the parts or wholes to which the residual can be traced under the stated constituent relation. Use `declaredScopeRefs` for the scopes involved.

For a first pass, name the residual, affected holon, scopes and structures, candidate changes, expected burden and relevant window. Keep unknown structure, criteria or feasibility as questions to resolve. In `preservedStructure` say which connections participants or components could still use. In `lostOrHiddenStructure` distinguish the ones the change would remove from the ones the account leaves out. Before a candidate supports a comparison or stronger claim, supply the criteria, ClaimScope and other bindings that use requires. Add front, archive, NQD, OEE, C.29 lens, ideality, scale-amenability, function-bearer, and architecture-influence-correspondence refs only when that support is current for the candidate being framed.

```text
CrossScopeArchitectureResidualOptimizationFrame@Project:
  projectWorkOccurrenceRef?: U.EntityRef constrained to U.Work
  residualOptimizationFrameProjectUseRelationRef?: U.RelationRef defined by the exact synthesis-use or work-use pattern
  describedHolonRef:
  optimizationQuestion:
  objectiveBasisRefs:
  claimScopeRef?: U.ClaimScope
  residualTriageRef:
  declaredHolonScaleRefs?:
  declaredScopeRefs:
  selectedStructureRefs:
  residualBearingLoci:
  candidatePaletteRef:
  architectureCharacteristicCriteriaSetRef?:
  architectureCharacteristicCriteriaRowRefs:
  qBundleRefs?:
  evolutionWindowRef:
  dynamicFrontOrArchiveRef?:
  nqdOrOeeSupportRef?:
  steppingStoneRefs?:
  architectureIdealityPressureRef?:
  scaleAmenabilityPolicyRef?:
  functionBearerFeasibilityRef?:
  architectureInfluenceCorrespondenceRef?: C.32.CONWAY frame or exact pair-row ref
  residualReducingCandidates:
    - candidateRef:
      selectedStructureChanged:
      affectedHolonScaleOrScope:
      affectedArchitectureCharacteristicRefs:
      affectedCriteriaRowRefs?:
      architectureCharacteristicEvalResultRefs?:
      residualReduced:
      newBurden:
      preservedStructure:
      lostOrHiddenStructure:
      sourceReturnCondition?:
  comparisonInputRefs?:
  receivingOperationPatternRef?:
  c29LensOutputRef?:
  metaHolonTransitionRef?:
  stopCondition:
```

Here `@Project` is a compatibility and retrieval cue only. It establishes no project entity, composite-work identity, context, authority, viewpoint, or parthood. When the frame is used in one project, `projectWorkOccurrenceRef` identifies the exact composite `U.Work` and `residualOptimizationFrameProjectUseRelationRef` identifies the direct relation by which that work uses the frame. The frame, the residual-reducing synthesis work, the candidate architectures, and the project work remain distinct.

