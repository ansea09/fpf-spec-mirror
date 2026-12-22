---
chunk_kind: "child"
pattern_id: "B.1.1"
pattern_title: "Dependency Structure and Relation Grounding"
section_id: "B.1.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.1/B.1.1__006_solution.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "B.1.1 — Dependency Structure and Relation Grounding"
  - "B.1.1:4 — Solution"
line_start: 44141
line_end: 44221
dependencies:
  - "A.1"
  - "A.10"
  - "A.14"
  - "A.15.1"
  - "A.22"
  - "B.1"
  - "B.1.4"
  - "B.3.5"
  - "C.13"
  - "C.29"
  - "C.30"
  - "C.30.AD"
  - "C.30.AD.BA"
keywords:
---

### B.1.1:4 - Solution

Work back from the conclusion. Which input could change the result, by what interaction and under which conditions? Include external deliveries that matter. Look inside a part when its arrangement could change the answer. Stipulated design relations give a conditional conclusion. For an actual whole, establish which relations obtain.

#### B.1.1:4.1 - Dependency Structure Frame

```text
DependencyStructure@Context:
  dependencyQuestion:
  intendedUse?:
  claimScopeRef?: U.ClaimScope
  qualificationWindowRef?
  candidateNodeRefs:
  selectedDependencyStructureRef?
  dependencyRelationRefs:
  relationParticipantRefs:
  relationGroundingRefs:
  partWholeRelationRefs?
  boundaryCrossingRelationRefs?
  orderRelationRefs?
  temporalRelationRefs?
  resourceRelationRefs?
  representationRelationRefs?
  evidenceRelationRefs?
  publicationOrSourceUseRefs?
  designRunTag?
  definingOrTestingPatternRefs:
```

Use this frame for established relations or for conditions of a design. To refer to one selected `U.Structure`, identify the constituents, obtaining relation occurrences, applied constraints and named use frame (A.22). Give the grounds for each relation.

#### B.1.1:4.2 - Graph Representation

Use graph language only when a graph is the selected mathematical or representation lens:

```text
DependencyGraphRepresentation@Context:
  representedDependencyStructureRef:
  nodeExpression:
  edgeExpression:
  graphPropertyChecks?
  mathLensRef?
  publicationOrViewRef?
```

Acyclicity, reachability, cutsets, weak links and flow are properties to examine on the graph. To use a finding about the subject, state the correspondence, what it preserves or loses and where it holds. For unresolved questions of mathematical representation, transfer or reliance use C.29.

#### B.1.1:4.3 - Relation Grounding Guide

| If the edge means... | Recover... | Pattern that defines or tests the claim |
| --- | --- | --- |
| part of the whole | part-whole relation over admitted holons | `A.14`, `C.13`, `B.1` |
| an entity belongs to a world-side collection | the collection's belongs-to occurrence, or a separately grounded collection-as-whole claim | `A.14`, `C.13`, `C.16`, and the pattern that defines that collection's rule |
| phase of the same carrier | temporal phase relation | the carrier's identity and phase rules and `A.14`; `B.1.4` when the claim aggregates temporal phases |
| ordered step or branch | method, process-view, Work, or order relation | `A.3.1`, `A.3.2`, `A.15.1`, or the pattern that defines the order relation; `B.1.4` for an order-sensitive or temporal aggregation claim; `C.29` when a mathematical representation-choice, transfer or reliance question remains unresolved |
| performed work part | work occurrence relation with evidence and timing | `A.15.1` |
| external influence, signal, supply, measurement, or control | the obtaining relation and its participants, with the support required by the receiving claim | `A.3.4` for an actual transformation, `C.16` for measurement, and the defining pattern for the supply or control relation; `A.10` when the claim needs a source-to-use account for provenance or bounded reliance |
| a result used in further work | who produced it, who used it, in which work and by which method. Establish separately who chose the rule or could change it. | E.18.NET §4.7, A.22 §4.5 |
| representation, dashboard, digital twin, or architecture description | description or representation relation. Establish physical or epistemic parthood separately if the use requires it | `C.2.1`, `E.17`, `C.30.AD`, `C.30.AD.BA` |

#### B.1.1:4.4 - Graph Checks Are Conditional

Apply a graph test only where its correspondence holds. Adjacency alone establishes no parthood. Separate paths imply independence only under a rule that warrants it. A planned step gives no evidence of execution by itself. Whole reidentification needs B.2, and an architecture claim needs the holon, selected structure and architecture relation.

**What could we still produce without the supplier?** Trace a required result back to the operations that can produce it. Which inputs does each operation need **together**? Keep alternative ways separate. Can the successor carry out each proposed operation with those inputs? For example, a supplier approved proposals and provided expected answers for testing. Waiving approval lets the proposals through. If the service ends, where will the expected answers come from? Even with the answers, obtaining a test report differs from obtaining a pass.

**For reusable inputs**, try this calculation. Fix finitely many items and operations for the comparison. Suppose an authorized performer can always deliver the stated output given all the inputs of an operation. Results stay available together. Extra items cannot interfere. Include a distinct version or source wherever it changes usability.

1. Mark what the successor can use at the start. Whenever all inputs of an operation are marked, mark its output. Record which operation and earlier marks justify each new mark. Stop at the goal or when no more marks follow. For a large list, start each count at the number of inputs to one operation. On the first mark of any item, including a starting item, subtract one for each operation needing it. An operation is usable as soon as its count is zero.
2. Follow the marks back to recover a construction. To rule one out, run to a standstill with all permitted operations for that start. If a construction produced an unmarked item, the first such item would have all its inputs marked. The procedure would have marked it too. A cycle alone supplies no first result.

**Can we preserve every construction's result?** Suppose a future job can supply exactly the inputs of any old operation and request even an intermediate result. Use the same meanings for inputs and outputs. Treat a standing supply as an operation with no inputs. Write `N(I)` for everything the successor can obtain from its standing supply and inputs `I`. For each old operation `I → y`, test `y ∈ N(I)`. A failure with all permitted ways considered gives a lost job. Success on every operation suffices. In any old construction substitute the new ways in the order the old results became available.

For a narrower job, start with its actual inputs and ask for the required outputs. A successor might bypass a lost intermediate. To choose what to keep for several possible jobs, see C.18 §4.4.3. If inputs are consumed, choices conflict or time matters, check the combined work under those limits (C.40.JF §§4.3–4.4).

**Which alternatives must we compare?** Sometimes we already know the sufficient combinations. Think of several lists of inputs. The supply suffices exactly when it includes every item on at least one list. How can we replace the lists without ruling out any supply that used to suffice?

Take each old list in turn as the entire supply. Can you find a new list contained in it, possibly the same list? If every old list passes, any supply that worked still includes a new list. A failed comparison shows a loss if that supply can occur. With restricted supplies, look for an allowed one containing the old list but no new list. Only such a supply can witness a loss. For equivalence check both directions. With finitely many lists, first keep one copy of each distinct list, then strike out every list that contains a smaller one in full. Why must any equivalent collection include each remaining list if every supply is possible? Offer just the items on that list. Some list in the replacement must fit. If it omits even one item, its own supply would pass where it used to fail.

Keep a way to use each surviving combination if someone must do the work. Two ways needing the same inputs may differ in who can perform them. In B.1.2 §4.3 the lists specify what a supplier might deliver. In B.1.3 §4.5 they can specify which withdrawals together would break an argument. In each case establish what including a whole list means before comparing.

