---
chunk_kind: "child"
pattern_id: "C.32.CONWAY"
pattern_title: "Architecture-Influence and Transformed-Architecture Correspondence"
section_id: "C.32.CONWAY:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.CONWAY/C.32.CONWAY__002_problem-frame.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.32.CONWAY — Architecture-Influence and Transformed-Architecture Correspondence"
  - "C.32.CONWAY:1 — Problem frame"
line_start: 90705
line_end: 90843
dependencies:
  - "A.10"
  - "A.12"
  - "A.13"
  - "A.15.1"
  - "A.19.CPM"
  - "A.2.1"
  - "A.22"
  - "A.3.4"
  - "A.3.4.P"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.3"
  - "C.11"
  - "C.25"
  - "C.29"
  - "C.30"
  - "C.30.TFS-REL"
  - "C.32"
  - "C.32.ACS"
  - "C.32.FAIL"
  - "C.32.MLAO"
  - "C.32.MWA.PP"
  - "C.32.PAD"
  - "E.18"
  - "E.18.NET"
  - "F.6"
  - "G.5"
  - "U.Structure"
keywords:
  - "Conway’s law"
  - "architecture influence"
  - "correspondence"
  - "design organization"
  - "mirroring"
  - "qualified pair"
---

### C.32.CONWAY:1 - Problem frame

Use this pattern when you need to know **how the organization of design shapes which systems the designers can develop**. Which alternatives could the teams explore under the present division of work? To make a different architecture possible, which decisions should they be able to make independently and which must they work out together? [Start with the design work](https://fpf.tools/C.32.CONWAY:4.1.1).

Conway’s law concerns the communication structure of the organization that designs a system. The inverse Conway maneuver uses a desired architecture to guide the organization of design work. To apply this reasoning to a team using AI, trace one design choice. Which alternatives could the service propose? Who could question the assumptions or accept a change? A proposed alternative can reach a designer without the service having authority to adopt it. Check what each actually did before crediting either with that choice. This pattern also covers a wider question. How does another arrangement for producing, testing, using or changing a system constrain the architecture? You can also investigate the design of a theory. Trace a conclusion to the premises one account needs from another, then find who can revise the shared assumptions (§4.1.1). Establish the particular influence in each case.

For a claim about two architectures, identify the exact holon and selected `U.Structure` on each side. Distinguish an obtaining C.30 `ArchitectureRelation` from a proposal or other modal `ArchitectureClaim`. A Work arrangement, communication structure, constraint or candidate-synthesis result can also influence a candidate. Identify it in its own terms. Establish separately who performed any actual work.

Typical starting points include the following.

- The design repeats the boundaries between teams. A different architecture would require them to reconsider decisions together. Who could initiate that work? Why does every release still require all teams?
- A product architecture appears feasible, but the current manufacturing and certification arrangements cannot deliver it. Which condition matters?
- A method family is proposed for changing documents, but the assigned review roles and evidence structure do not fit what the project must produce.
- An AI-agent toolchain is intended for Work on project products, but its control and evidence boundaries do not fit the changed product architecture.
- The architect needs to compare reorganizing design work with revising the system, changing both or retaining a mismatch whose consequences the project can accept.

A design group can make all the decisions assigned to it while a decisive question about the whole remains outside every assignment. Conversely, decisions that appear independent on paper can keep drawing the designers back to the same joint problem. Establish the dependency and how the designers handle it. A correspondence between structures alone tells you little about how well the system will work.


If someone has suggested an alternative, start there. To look for one that may have been overlooked, pick a result the system must deliver. Try moving part of the work across a boundary or changing what passes through it. If no division has been proposed yet, try one under §4.1.1. Trace the decisions the designers would have had to make to explore your design. Which earlier choice, if any, would the designers have had to reopen? [Who could bring the affected designers together while that decision was still open?](https://fpf.tools/C.32.CONWAY:4.1.1) There may never have been a proposal. For an actual change, identify what changed, then establish the acting system, role assignment and dated Work where applicable. Separately identify any architecture or other source of influence and the relation by which it influenced the choice.

[Who can propose a different interface?](https://fpf.tools/C.32.CONWAY:5.1) Follow the decision through two design groups. [Try the same reasoning on a theory](https://fpf.tools/C.32.CONWAY:5.2). For a constraint on what the plant can qualify, [follow the change through testing and acceptance](https://fpf.tools/C.32.CONWAY:5.3).

For a proposed or actual change you can use a local candidate-synthesis frame. It can pair actual architecture sides through exact obtaining C.30 `ArchitectureRelation` refs or carry candidate, required, desired, or expected structure only through separately identified `ArchitectureClaim` refs. When the subject of the change is known and one exact architecture-influence or correspondence relation already obtains between two actual architecture sides, C.32.CONWAY is also the pattern for one reusable `ArchitectureInfluenceTransformedArchitectureCorrespondenceRow@Context` episteme about that exact occurrence. The frame, row, architecture relations, claims, selected structures, changing system, Work, actual transformation, changed referent, candidate palette, and any network that later cites the row remain different objects.

An architecture, organization chart, method family or network record may help explain the design. From that influence alone it is easy to infer that someone performed the change or that a particular toolchain carried it out. Which System did the work? Establish its part in the change, its Work and any role or assignment you claim. A statement about how one architecture shaped another can leave all of this unanswered.

What could the designers explore? Answer that question from the decisions and communication paths in [§4.1.1](https://fpf.tools/C.32.CONWAY:4.1.1). If you are also developing alternatives, distinguish the proposed change from any change already made.

**Which facts does your conclusion need?**

1. For a claim about design choices, identify the system under design and the alternative at issue. How could each proposed influence affect which choices the designers could explore?
2. For a claim about communication, which alternative required a joint decision? Could the designers actually propose and reconsider it? What other constraint could explain its absence?
3. For a proposed or reported change, identify what would change or did change. Establish any actual `U.Transformation` separately from claims about who acted and what Work they performed.
4. For an exact reusable row, identify the subject of the change, then select one pair of obtaining C.30 `ArchitectureRelation` occurrences and keep each holon and selected-structure participant visible. If either side is only proposed, required, desired or expected, retain its exact `ArchitectureClaim`. Use the frame for a proposed or reported change.
5. When developing alternatives, consider changing the source of influence, the architecture it affects or both, or retaining a mismatch within acceptable limits.

For each alternative in question, trace the design decisions it would take. Use the division of work, agreements and contacts available at the time to establish which steps the designers could take and which remain uncertain (§4.1.1). For a proposed change, show what would still be open. Check the grounds for an exact pair separately (§4.2).

Not this pattern when the current work is only bounded-change identification, system-role assignment or Work attribution, module-interface repair, mathematical structural similarity, local choice, or an architecture decision. Use the governing subject pattern for that work. Return here when a condition on producing, using or changing the target can change its candidate architecture. Trace the condition under :4.1.1. To claim correspondence between two existing architectures, establish the architectural relations on both sides.

Common exits by claim kind:

- `A.3.4` or `A.3.4.P` for the bounded change and changed referent.
- `A.12` for acting-side externalization, `A.13` for exact performer recovery, `A.15.1` for independent dated-Work admission and distributed-performer forms, `A.2.1` for an exact assignment occurrence when separately claimed, `F.6` for a later `performedUnderAssignment(W, RA)` relation only when precise assignment-bound attribution is consumed, and the pattern that defines any direct actor-side or Work-to-change relation needed by the current use. F.6's holder projection only supports equality comparison with the already recovered performer; it identifies neither assignment nor performer.
- `A.6.M` for module-interface repair.
- `C.32.ACS` for current architecture-characteristic criteria rows and `C.25` for any composite Q-Bundle and exact slot used by the trade-off.
- The subject's mathematical treatment for structural similarity; `C.29` when representation choice, transfer or reliance remains unresolved.
- `A.19.CPM` for explicit comparison and `A.19.SelectorMechanism` for set-returning selection.
- `G.5` for selected-set result declaration; `E.17` for a source-backed publication face and source return; `E.24.PUB` for the publication occurrence and audience availability; `C.18` and `C.19` for archive, front, or pool-treatment policy.
- `C.11` for fixed local choice and `C.32.PAD` for a project architecture decision.

A first useful result explains how the designers came to consider one option or miss another. If several explanations fit, identify what would distinguish them. When the aim is to open another possibility, show which decision needs reopening and how the designers could do that. For other constraints, find which condition limits the candidate and which change could address it (§4.1.1). An account of a design search can stand on its own. Describe the decisions, contacts, alternatives and remaining uncertainty. If no change is proposed or reported, you need no changed referent. For work on a change use `ArchitectureInfluenceTransformedArchitectureCorrespondenceFrame@Project` when a structured account helps. Establish any acting entity, relation occurrence, architecture decision or structural equivalence separately.

To describe a change in that frame, recover the synthesis question, intended use, independently identified changed referent and typed influence source. State the source-side and transformed-side structures available for the question, and keep a missing structure explicit rather than inventing it. For an architecture side, distinguish an obtaining C.30 ArchitectureRelation from modal ArchitectureClaim content. For proposed changes add current criteria or provisional characteristic heads, applicable candidate forms and the next needed result. Include evidence and a window when the claim uses them. [Record an exact pair](https://fpf.tools/C.32.CONWAY:4.2) only when the direct relation between the two actual architectures is established. Where the constraint remains unresolved, say what is missing. See [the first account of the plant and the field modules](https://fpf.tools/C.32.CONWAY:5.3).

Extend the frame below only for the claims at issue. Add acting systems, exact role assignments and dated work for the claims that use them. For comparison, include gains and losses. In `preservedStructure` name the connections each participant could still use and explain how. In `lostOrHiddenStructure` distinguish a connection the design removes from one the account leaves out. Include an exact pair, a mathematical treatment under C.29, network links, publication or further reasons to return to the source when the use calls for them. Reconsider the affected claims if the referent, architecture pair or pressure changes.

```text
ArchitectureInfluenceTransformedArchitectureCorrespondenceFrame@Project:
  projectWorkOccurrenceRef?: U.EntityRef constrained to U.Work
  architectureCorrespondenceFrameProjectUseRelationRef?: U.RelationRef defined by the exact synthesis-use or work-use pattern
  synthesisQuestion:
  intendedCorrespondenceUse:
  claimScopeRef?: U.ClaimScope
  changedReferentRef:
  actualTransformationRef?: U.EntityRef constrained to U.Transformation, only when A.3.4 independently admits the bounded change of changedReferentRef
  performerRows[]?:
    actingSystemRef: U.EntityRef constrained to U.System; for performance, this is the exact performer recovered through performerA13CoreBasisRef
    performerA13CoreBasisRef?: required with workOccurrenceRef; cites the exact local kind and criterion, classification, same obtaining assignment, scope, working situation, window, and adequate core evidence
    workOccurrenceRef?: U.EntityRef constrained to U.Work, independently admitted by A.15.1 when performance is claimed
    actingSystemRoleAssignmentRef?: U.RelationRef constrained to U.SystemRoleAssignment, include when an obtaining assignment is separately represented and require the same A.13 assignment when attribution is represented
    performedUnderAssignmentRelationRef?: U.RelationRef governed by F.6, include only when this row represents precise assignment-bound attribution; omit otherwise; missing or failed F.6 attribution alone leaves workOccurrenceRef intact while the referenced Work's independent A.13/A.15.1 grounds hold
    actorSideOrWorkToChangeRelationRefs[]: exact U.RelationRef values required by the current claim
  influenceSourceRows[]?: asserted influence facts only
    influenceSourceRef:
    influenceSourceKindRef:
    exactInfluenceRelationRef: U.RelationRef
    influencePatternLocator:
  influenceSourceSelectedStructureMap[]?:
    influenceSourceHolonRef:
    influenceSourceArchitectureRelationRef?: exact obtaining C.30 ArchitectureRelation ref
    influenceSourceArchitectureClaimRef?: exact C.30 ArchitectureClaimRef for actual, candidate, required, desired, or expected content not carried by an obtaining relation
    structureKindRef:
    selectedStructureRef:
    contributionToCandidatePressure: how this source condition could affect the candidate and under what conditions
    architectureCharacteristicPressure:
    relationFunctionClaimRef?: exact defining or constraining ClaimGraph if this use depends on its identity
    sourceReturnCondition?:
  transformedHolonRef:
  transformedArchitectureRelationRef?: exact obtaining C.30 ArchitectureRelation ref
  transformedArchitectureClaimRef?: exact C.30 ArchitectureClaimRef for actual, candidate, required, desired, or expected content not carried by an obtaining relation
  transformedSelectedStructureMap[]:
    structureKindRef:
    selectedStructureRef?:
    requiredStructureContribution: what the proposed arrangement must make possible
    architectureCharacteristicPressure:
    relationFunctionClaimRef?: exact defining or constraining ClaimGraph if this use depends on its identity
    sourceReturnCondition?:
  evolutionWindowRef?: include when the intended claim or use depends on time
  evidenceRefs?:
  architecturePairRowRefs[]?: ArchitectureInfluenceTransformedArchitectureCorrespondenceRow@Context refs
  correspondenceClaims[]?: synthesis-local compound claims that have not yet met the exact-row assertion threshold
    correspondenceId:
    influenceSourceArchitectureRelationRef?:
    influenceSourceArchitectureClaimRef?:
    transformedArchitectureRelationRef?:
    transformedArchitectureClaimRef?:
    influenceSourceSelectedStructureRef?:
    transformedSelectedStructureRef:
    correspondenceUse:
    pressureDirection:
    affectedArchitectureCharacteristicRefs[]?: current C.32.ACS criteria-row refs; exact C.25 Q-Bundle slot refs when composite
    provisionalArchitectureCharacteristicHeads[]?: plain discovery cues pending C.32.ACS/C.25; never criteria refs
    expectedArchitectureGain?:
    knownArchitectureLoss?:
    preservedStructure?:
    lostOrHiddenStructure?:
    receivingUsePatternLocator:
    sourceReturnCondition?: include when omitted detail can change the receiving use
  candidateArchitectureConfigurations[]:
    candidateRef:
    influenceSourceSideChange?:
    transformedArchitectureChange?:
    coordinationChange?:
    expectedArchitectureGain?:
    knownArchitectureLoss?:
    evolutionWindowRef?:
    receivingUsePatternLocator?:
    sourceReturnCondition?:
    stopOrEscalationCondition?:
  c29LensOrStructuralEquivalenceRef?:
  nextQuestionPatternLocator:
```

Project-local use keeps two separate fields. `@Project` remains a compatibility and retrieval cue only. If the frame is used in one project, `projectWorkOccurrenceRef` names the exact composite `U.Work` and `architectureCorrespondenceFrameProjectUseRelationRef` names the direct relation by which that Work uses the frame. The frame, synthesis Work, candidates, architecture relations, claims, selected structures, and project Work remain distinct. An `ArchitectureRelation` ref is affirmative only for an independently obtaining C.30 occurrence; candidate, required, desired, or expected architecture content stays in an `ArchitectureClaim` and cannot enter an exact pair row as though it already obtained.

`TransformerTransformedArchitectureCorrespondenceFrame@Project` and the former title “Transformer and Transformed Architecture Correspondence” are lineage and search cues only. They do not name the current Tech object, make any named value an actor, or establish an acting-system, system-role-kind, assignment, Work, or participation fact.

