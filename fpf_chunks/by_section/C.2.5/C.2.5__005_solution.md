---
chunk_kind: "child"
pattern_id: "C.2.5"
pattern_title: "Language-State Closure Degree — How Fixed Is the Current Candidate Space?"
section_id: "C.2.5:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.2.5/C.2.5__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.2.5 — Language-State Closure Degree — How Fixed Is the Current Candidate Space?"
  - "C.2.5:4 — Solution"
line_start: 61666
line_end: 61714
dependencies:
  - "A.16"
  - "A.16.0"
  - "A.16.1"
  - "A.16.2"
  - "A.18"
  - "B.4.1"
  - "B.5.2.0"
  - "C.2.2a"
  - "C.2.4"
  - "C.2.LS"
keywords:
  - "CD0–CD5"
  - "candidate-space closure"
  - "closure degree"
  - "frame space"
  - "reopen"
  - "route space"
  - "settledness"
---

### C.2.5:4 - Solution
Language-state closure degree (`CD`) characterizes how firmly a specified candidate space is fixed in the position expressed by an episteme for a named use. The candidates may be answers, frames or possible next moves. Identify which choice is being assessed and which alternatives remain live. The ordinal Scale in :4.2 describes the progression from open exploration to stronger fixation.

#### C.2.5:4.0a - Characteristic, reading and assessment

Closure degree is the Characteristic; `CD0`–`CD5` name values on its ordinal Scale. A reading attributes a supported value, or a set of remaining possible values, to an identified episteme edition within a stated assessment scope and receiving use. A language-state chart binds the Characteristic and Scale in a slot under A.19. The Characteristic, its Scale values, a reading and the chart slot remain distinct under A.18/A.19.

A closure assessment states the fixity and its grounds. Claims about a binding route commitment, gate or authority relation follow their own rules and case facts. A note or C.2.LS profile can express the closure assessment; its reusable form and the filled assessment remain distinct.

#### C.2.5:4.5 - Recover the choice before assigning a level

Which choice matters? To establish narrowing, show what reduced a wider field. Two named alternatives alone cannot do that. Read what the note or applicable rule permits now. For a claim of narrowing, recover the wider possibilities from the earlier terms or from the options available before applying the restriction. Match the options by what each would let the practitioner do or explain. Apply each stated reason for dropping an option. Which earlier options remain, and which new ones have become possible? If the new field admits a possibility excluded before, report that gain separately. A shorter list can both drop and add possibilities. To show narrowing under a new rule, hold the starting field fixed and show what that rule alone excludes. Check for a selection, its grounds and what would reopen it (§16.2). A newly imagined alternative can challenge the choice without showing what the author considered. If all explanations call for the same action, the action may be settled while the cause stays open. Before extending the conclusion beyond a list, establish coverage or give an argument that applies to omitted alternatives.

An ordinary answer can suffice. For a comparison, chart position or threshold match the narrowing and reopening conditions to §4.2. Keep uncertain readings open. Greater fixity can help execution and impede inquiry. Retain the alternatives and reasons behind the level.

C.2.4 assesses how explicit this content is. Writing out the alternatives and the decision rule can improve articulation without changing closure. When information changes, apply the rule that fixed the choice. Does it select afresh on the new information, or give someone grounds to reconsider a decision that still stands? In the latter case, who can revise it, and when could a revision still take effect ([C.43 §4.5](https://fpf.tools/C.43:4.5))? It is possible to discover that the selected action has become infeasible while the order to perform it still binds. Preserve the supported observations and surviving commitments. Use A.16.2 when the published account needs revision.

#### C.2.5:4.1 - Characteristic specification
- **Assessed subject:** the identified episteme edition, with the candidate space, assessment scope and receiving use stated.
- **Scale discipline:** ordinal.
- **What rises:** the candidate space or selected route becomes more fixed for the named use. Any binding force comes from its separately established rule.
- **What does not follow automatically:** truth, trust, formality, or quality.

#### C.2.5:4.2 - Starter anchor set
| Anchor | Reading | Typical interpretation for use |
|---|---|---|
| `CD0` | exploratory-open | broad rival space remains live |
| `CD1` | weakly stabilized | some contrasts are present, but rival routes remain normal |
| `CD2` | narrowed candidate space | explicit rivals remain, but the field is meaningfully reduced |
| `CD3` | selected route or framing | one route is chosen, though reopening remains routine |
| `CD4` | publication- or operation-fixed under guard | changing the selected answer, route or framing requires named justification. A rule restricting who may choose can still leave the choice open |
| `CD5` | strongly fixed under an explicit retreat rule | the applicable rule requires an explicit `A.16.2` move to relax the fixation; make its governance basis, reason and changed commitments recoverable, adding a note only when the existing publication content is insufficient |

#### C.2.5:4.3 - Non-collapse rules
`LanguageStateClosureDegree` is not:

- `F`;
- articulation explicitness;
- gate decision;
- evaluator confidence;
- warrant strength.

A text may be highly explicit but low-closure, or low-explicitness but already high-closure by policy. Those states shall not be collapsed.

#### C.2.5:4.4 - Change discipline
For a higher `CD` reading, identify what the relevant scale anchor adds (:4.2). Depending on the anchor, the grounds can be different predictions for still-live alternatives, evidence excluding an alternative, a selected route, or a rule changing when a choice can be reopened. A rule can strengthen the reopening condition while the same route remains selected. Report only the change the evidence supports. When closure decreases, make the prior fixation, reason for reopening and still-binding remainder recoverable. Use `A.16.2` when a published framing, route or use claim must be revised or the applicable fixation rule requires that move; add a note only when the existing material is insufficient.

An ordinary PatternID in `governingPatternRef` locates the FPF rule relevant to the closure claim. Use a separate `relationFunctionClaimRef` for its exact defining or constraining `ClaimGraph` only when admissible interpretation, comparison, migration, publication, or reuse depends on that exact rule identity (`E.10`, `E.4.PFR`). Use `authoritySourceRef` when a non-pattern source carries the relevant authority.

