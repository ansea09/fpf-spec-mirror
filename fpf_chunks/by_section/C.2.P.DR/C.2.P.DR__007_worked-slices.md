---
chunk_kind: "child"
pattern_id: "C.2.P.DR"
pattern_title: "Repair Claims Based on Declarative Form Alone (Declarative Representation Precision Restoration)"
section_id: "C.2.P.DR:5"
section_title: "Worked slices"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.P.DR/C.2.P.DR__007_worked-slices.md"
commit_sha: "2786c31a715796ffa75f147e62516624684f0c21"
heading_path:
  - "C.2.P.DR — Repair Claims Based on Declarative Form Alone (Declarative Representation Precision Restoration)"
  - "C.2.P.DR:5 — Worked slices"
line_start: 58636
line_end: 58736
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.15.4"
  - "A.19"
  - "A.19.SPR"
  - "A.2.4"
  - "A.20"
  - "A.21"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.6.0"
  - "A.6.1"
  - "A.7"
  - "B.3"
  - "C.16"
  - "C.18"
  - "C.2.1"
  - "C.2.P"
  - "C.29"
  - "E.10"
  - "E.10.ARCH"
  - "E.17"
  - "E.18"
  - "E.18.1"
  - "E.20"
  - "E.8"
  - "F.19"
keywords:
---

### C.2.P.DR:5 - Worked slices

#### C.2.P.DR:5.1 - Graph path in a transformation-flow structure

Wording: "The P2W path routes the team from principle to work."

What would the team need the highlighted path to establish? To inspect which records connect a principle to work, follow the represented links and check what each link relates. To decide who should act next, look for a work plan or an instruction that actually orders the actions. The task order can change even while the same record links stay highlighted. The repair records the first use:

```text
DeclarativeRepresentationRepair:
  VisibleExpressionOrArtifact: P2W graph expression with a highlighted path or path slice
  CurrentDirectObjectOrRelation: exact E.18 `PathSlice` and E.18.1 carry-through relation among the named records when those objects are current
  RepresentationOrCorrespondenceUse: highlighted nodes and edges render the selected E.18 `PathSlice`; the highlight adds no work ordering
  SourceOrPublicationRelation: none
  DisputedInference: ordered work route for the team
  RecoveredGoverningPattern: E.18.1, with A.15.2 or A.15.1 only if planned or dated work is current
  RetainedUse: selected graph path and carry-through relation for inspection
  ConclusionAndGrounds: no work route or prescribed workflow by path shape alone
  StopOrReopenCondition: stop at inspection of the selected path and carry-through relation; use A.15.2 for a prescribed work sequence. If a separate mathematical transfer is proposed, establish its C.29 correspondence and limits before relying on that transfer. Reopen when the selected graph, source or intended work relation changes
```

#### C.2.P.DR:5.2 - Evidence path near release

Wording: "The evidence path authorizes release."

Repair: the release instruction requires a passing test report and the publisher’s approval for this edition. The evidence links lead to the signed report, so the publisher can use it for the test condition. Look up the approval against the same edition to determine whether release has been authorized. Use A.10 if a later reader must be able to retrace these sources.

#### C.2.P.DR:5.3 - Query plan and access path

Wording: "The query plan calls the production work sequence."

Repair: the optimizer proposes an `Index Scan` for this table. An engineer can compare plans on that basis. To establish what ran, find the operations and counts in the matching execution record (A.15.1).

**Can the successor try a different plan?** Changing a condition in the query can change which rows qualify. To compare access methods instead, hold the query meaning and data fixed. Can the engineer get the optimizer to consider another access path, establish which plan was selected and observe its execution? A saved plan may leave all three questions open. For a reusable method use A.3.1. For a claim about its description return to §4.4.

#### C.2.P.DR:5.4 - Dashboard predicate

Wording: "The dashboard green path lets the release move."

Repair: find out what turns the indicator green. If it shows successful tests, the operator can accept that test condition on the indicator’s stated source and revision. If it reads the publisher’s signed release decision for this exact edition, the same display can tell the operator that release has been authorized. A.21 governs which facts satisfy the release rule.

#### C.2.P.DR:5.5 - Pattern relation

Wording: "This pattern exits to A.10."

Repair: if the current relation is "use `A.10` when the source-to-use account must remain replayable", write that declarative boundary. Keep ordinary ownership or navigation wording when its relation and participants are clear. Use exit, receiver, route, owner, home, dispatch, or call language to assert action or control only when the pattern is about an action occurrence, work plan, control mechanism, or communication relation that has those semantics.

#### C.2.P.DR:5.6 - Solver algorithm

Wording: "The solver algorithm is the mechanism."

Repair: a planning group wants the shortest schedule. Its mixed integer linear program states constraints and the objective. The solver uses branch and bound. It has a feasible 12-hour schedule and a certified lower bound of 13 hours for one branch. It can skip that branch without losing a fastest schedule. A trace can show whether it did.

**May the next developer skip it too?** Recover what proves the bound and check that a feasible schedule matching or beating it is still available. Adding a constraint can rule out the 12-hour schedule while leaving the bound valid. Relaxing one can admit a faster schedule in the branch.

Suppose only the objective changes. Minimize hours plus a penalty of `p` hours per handover, `0 ≤ p ≤ 2`. Every schedule in that branch needs at least two handovers. Hence `13 + 2p` bounds its cost below even if no schedule attains both minima. The 12-hour schedule has four handovers. Another available schedule takes 14 hours with none. The first beats or matches the bound through `p = 1/2`, the second from there on. Together they let the developer skip the branch when seeking **one** optimum for any specified penalty (C.18 §4.4.4). If tied optima matter, check whether the branch actually attains a winning cost at equality. Keep the schedules or a way to recover and verify them.

Return to the wording. The pruning argument supplies a law. For a `U.Mechanism`, inspect the declaration of the reusable operation family, its typed arguments, laws and applicability under A.6.1. Apply E.20 for an FPF introduction or revision in its scope. The formulation, reusable way of solving, solver run and use of its result as evidence each have their own grounds (§4.4).

#### C.2.P.DR:5.7 - Reactor-cooling flow graph

Wording: "The preserved heat-flow path authorizes the valve change."

What can the highlighted path settle? In any diagram-based decision, identify the relation its marks describe. From the proposed conclusion work back to any further relation it would require. A route drawn on a site plan can show where a passage is represented. To say who approved using it, find the applicable decision or rule. The distinction also determines what can be returned from this graph.

Repair:

```text
DeclarativeRepresentationRepair:
  VisibleExpressionOrArtifact: reactor-cooling heat-flow graph with one highlighted preserved path
  CurrentDirectObjectOrRelation: exact E.18 heat-flow path or `PathSlice`; keep boundary conditions and any flow valuation under their subject patterns
  RepresentationOrCorrespondenceUse: the rendering identifies the selected E.18 path; a proposed inference from its edges to physical heat flow lacks its correspondence and boundary conditions
  SourceOrPublicationRelation: none
  DisputedInference: graph path authorizes physical valve-change work
  RecoveredGoverningPattern: E.18 for graph inspection; C.29 for the unresolved mathematical transfer; A.10 when its source-to-use account must remain replayable; A.21, A.15.2 or A.15.1 only for a current gate, work-plan or dated-Work question
  RetainedUse: graph inspection and identification of the missing heat-flow correspondence
  ConclusionAndGrounds: no release, gate passage, physical intervention, or work occurrence by highlighted path alone
  StopOrReopenCondition: keep the proposed physical inference unresolved until the correspondence, material losses and boundary conditions support it under C.29; operational reliance also needs the applicable validation and gate or authority result. Reuse adequate existing domain/model documentation. Reopen when that basis or intended intervention changes
```

#### C.2.P.DR:5.8 - CRISPR guide-selection table

Wording: "The guide-selection table approves the edit."

A reader faces the same problem with a ranked list of library acquisitions. Two libraries can have the same rankings and different purchasing decisions. To report the ranking, inspect the comparison. To report which item was approved, establish which decision was made or which applicable rule gave the ranking that effect. Read the table below with the claimed conclusion in view.

Repair:

```text
DeclarativeRepresentationRepair:
  VisibleExpressionOrArtifact: CRISPR guide-selection table with off-target scores and candidate ranking
  CurrentDirectObjectOrRelation: candidate-guide comparison and exact characteristic values under C.16 or A.19; recover any direct support relation under its subject pattern, with A.2.4 for an episteme's evidence use and A.10 for a needed replayable source-to-use account
  RepresentationOrCorrespondenceUse: rows identify the compared candidate guides and columns reproduce named score values with their scales and source references; the ranking adds no approval relation
  SourceOrPublicationRelation: none
  DisputedInference: ranked row approves biological intervention
  RecoveredGoverningPattern: C.16 or A.19 for characteristics when current; A.2.4 for an episteme's evidence use; A.10 when the source-to-use account must remain replayable; A.15.2 for experimental work plan; A.21 or authority pattern only if approval or gate claim is current
  RetainedUse: source-finding, candidate comparison, and constraint review
  ConclusionAndGrounds: no edit approval, work occurrence, safety claim, or gate passage from table rank alone
  StopOrReopenCondition: stop at the supported comparison under the stated score meanings and source conditions. Use C.29 when a separate mathematical-representation choice, transfer or reliance question remains. Intervention approval needs its applicable authority or gate result; resolve unclear “role authorization” through E.10.ROLE, distinguishing a missing rule from missing facts under a known rule. Reopen when the scores, protocol or intended use changes
```

