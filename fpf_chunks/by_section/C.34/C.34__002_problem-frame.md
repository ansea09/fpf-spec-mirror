---
chunk_kind: "child"
pattern_id: "C.34"
pattern_title: "Assess Structural Correspondence for Architecture Use (Equivalence and Morphisms)"
section_id: "C.34:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.34/C.34__002_problem-frame.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.34 — Assess Structural Correspondence for Architecture Use (Equivalence and Morphisms)"
  - "C.34:1 — Problem frame"
line_start: 94620
line_end: 94672
dependencies:
  - "A.22"
  - "A.6.3.NAR"
  - "A.6.M"
  - "C.16"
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
  - "C.32.PAD"
  - "E.18"
  - "F.15"
  - "F.9"
keywords:
  - "directionality"
  - "equivalence"
  - "lost structure"
  - "mapping mode"
  - "morphism"
  - "preserved structure"
  - "scope"
  - "structural correspondence"
---

### C.34:1 - Problem frame

Use this pattern when you need to establish for architecture work which conclusions about one structure hold for another. Two diagrams can show the same links even though only one shows who can authorize a change. For each conclusion or action you would base on the first diagram, work out which facts it requires and what the second diagram establishes about them. For a change, who could still make it and on what authority?

Use this comparison when relating views, descriptions, source models, generated graphs, candidate architectures, realized structures, abstraction levels, coarsened models, or transformed models.

Typical entry phrases:

```text
"These two diagrams look equivalent; what relation is preserved?"
"The model query and the architecture view should correspond; what was lost in projection?"
"The generated graph matches the module graph; is the semantic relation the same?"
"This candidate preserves dataflow but changes control authority."
"The neural architecture replacement keeps shape but changes routing and memory placement."
"The narrative order preserves the architecture trade-off; what selected source structure is still same enough for this use?"
```

The first useful result explains which conclusion you can draw about the second arrangement from what you know about the first, and why. In `preservedRelationsOrConstraints`, name the participants on each side. Say what connects them or which combinations of their actions or arrangements are ruled out. In `directionality`, say which way you can use the match. For example, every permitted delivery may appear as a route on a map, even if some routes require permits you cannot get. An ordinary account can suffice; reuse an adequate existing account. `StructuralPreservationAdequacyNote@Context` is an optional working form:

```text
StructuralPreservationAdequacyNote@Context:
  selectedSourceStructureRefs:
  selectedTargetStructureRefs:
  architectureClaimRef?:
  mappingMode:
    exactEquivalence | isomorphism | homomorphism | correspondence |
    projection | abstraction | coarsening | simulationRelation |
    nearSameness | declaredOther
  preservedRelationsOrConstraints:
  preservedInvariantsOrCompositions?:
  lostStructure?:
  relationTypeSemantics?:
  relationObservationClass?:
  directionality:
  scopeOrScaleWindow?:
  lensUseOutputRef?:
  correspondenceRecordRef?:
  constraintGovernedUnfoldingStructureRefs?:
  admissibleUse:
  nonAdmissibleUse?:
  preservationLossReturnCondition?:
  nextClaimOrRuleRef?:
  receivingClaimKind?:
```

Tell the next architect what you matched and why. State where the comparison applies, what you could establish in each direction, which decisions or conclusions that supports and what an omission or uncertainty still leaves open.

Two accounts can agree on where a message goes but differ on who may send it. The first agreement can settle a question about destinations even while permission remains in doubt.

To start without a proposed match, try the work that led you to consult the two accounts. Trace one step to what it needs. Find what plays that part on each side and check how it got there (§4). If a match is already proposed, start with the conclusion you hope to draw from it.

For a current claim limited to mathematical-lens use, generic bridge translation, measurement, structural view adequacy, architecture-description correspondence, candidate synthesis, decision, evidence, assurance, gate, release, or work authorization, use the pattern that defines or tests it. Use C.34 only for the architecture-specific preservation claim.

