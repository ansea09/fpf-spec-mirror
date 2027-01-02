---
chunk_kind: "child"
pattern_id: "C.33"
pattern_title: "Assess Structural Information for Architecture Use"
section_id: "C.33:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.33/C.33__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.33 — Assess Structural Information for Architecture Use"
  - "C.33:1 — Problem frame"
line_start: 95118
line_end: 95185
dependencies:
  - "A.22"
  - "A.6.3.NAR"
  - "A.6.M"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.8"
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
  - "C.32.ADR"
  - "C.32.P2S"
  - "C.32.PAD"
  - "E.18"
  - "F.15"
  - "F.9"
  - "G.5"
keywords:
  - "ADR"
  - "captured structure"
  - "diagram"
  - "missing structure"
  - "observer boundary"
  - "partial description"
  - "relation graph"
  - "source return"
  - "structural information adequacy"
---

### C.33:1 - Problem frame

Use this pattern when you must decide what a description or observation establishes about the organization of something and whether it answers the next architecture question. A missing connection in a diagram could be absent from the system, omitted by the diagram’s author or outside the scope of the observation. The proposed use determines whether those possibilities need to be distinguished. To rule out a connection, [check what the source covered and what would have appeared](https://fpf.tools/C.33:4).

Use the same test when reading a narrative or a framework. Trace what makes the problem difficult, how each proposed step addresses it and why the resulting arrangement was worth trying. If there is no proposal yet, check which constraints and missing contributions the account reveals. A summary may show how the parts work together, why one option was chosen or what remains to be investigated. To compare it with a rejected option you may also need the earlier designs and the grounds for the trade-off.

To find the connection to look for, follow one step the reader needs to take. Who or what would have to supply its input, make a choice or put it into effect? Check each dependency first against the account at hand. Where it matters, compare what the view shows with what the description includes and with what the designers or operators observed. A dependency can go missing at any of these steps (§4).

The working reader may have only a description, a report, a diagram or a single observation. Here *carrier* refers to what conveys the account. A record can show that the team chose an arrangement. To find out whether it was built, look for evidence of the installation (§5).

Typical entry phrases:

```text
"This view is useful, but what structure does it capture?"
"The ADR says what was decided; which selected structures and hidden losses does it leave behind?"
"The code-agent map found dependencies and invariants; can we rely on them for architecture work?"
"The neural-network architecture review names attention, cache, router, and pruning; what FPF structures are recoverable?"
"The operation observation shows the system diverged; what structure is visible enough to return to synthesis?"
```

The first useful result states what the reader can establish about the arrangement from the account, which conclusions or actions this supports and what remains unknown that could matter to that work. An ordinary explanation can suffice; `StructuralInformationAdequacyNote@Context` is an optional working form. A measurement, assurance conclusion, project decision or architecture description has its own requirements. If an existing account already answers the question for this use, use it directly.

When the structured form helps, include the values needed for the intended use:

```text
StructuralInformationAdequacyNote@Context:
  architectureClaimRef?:
  describedHolonRef:
  architectureConcern:
  intendedArchitectureUse:
  claimScopeRef?: U.ClaimScope
  qualificationWindowRef?:
  selectedStructureRefs:
  selectedSourceStructureRefs?:
  sourceDescriptionOrViewRefs?:
  narrativeRenderingRefs?:
  constraintGovernedUnfoldingStructureRef?:
  decisionOrRecordCarrierRefs?:
  realizedStructureObservationRefs?:
  capturedSelectedStructure:
  expectedButUncapturedStructureHypothesis?:
  lostOrHiddenStructure?:
  compressionOrAbstractionMode?:
  observerOrBudgetBoundary?:
  relationObservationClass?:
  typedRelationSemantics?:
  unexploredRegionRefs?:
  sourceLabelRecoveryRef?:
  mathematicalLensUseOutputRef?:
  measurementOrEvalRefs?:
  adequacyEvidenceRefs?:
  admissibleUse:
  nonAdmissibleUse?:
  missingStructureReturnCondition?:
  nextClaimOrRuleRef?:
  receivingClaimKind?:
```

Explain what you can establish about the arrangement (§4, step 4). For a connection give the participants and the relationship. If you use the form, put this account in `capturedSelectedStructure`. An arrow may tell a colleague which station sends a result to which other station. Read the legend and check how the author obtained that information before treating it as evidence of a transfer. Explain what the colleague can use this information for. If a missing connection matters now or in further work, say which use it prevents and how to check for it. Record a stable reference only when that next use must travel independently.

A partial view can settle where a result must go while leaving open who can change the rule that sends it there.

If you have only the account, take a part, connection or operation it shows. Trace what someone could establish or do with that information (§4). For a question already in hand, check which relation would settle it and how the source established it. To rely on an omission, find out what the source would have shown.

For a reader-relative comparison of structural amount in an expressed account, use `C.2.8` with the reader's preparation, access and budget. State a qualitative comparison directly in the note, or cite an existing measurement or evaluation through `measurementOrEvalRefs?` when that separate result is needed. Then judge whether the captured structure is sufficient for the declared architecture use. The note retains its capture-and-return purpose when it uses a characteristic result.

When the current question concerns architecture, record, lens, reading, decision, authorization, or publication admissibility beyond structure-capture adequacy, use the pattern that defines or tests that object and question. Use C.33 for the captured and missing structural content on which that use depends.

