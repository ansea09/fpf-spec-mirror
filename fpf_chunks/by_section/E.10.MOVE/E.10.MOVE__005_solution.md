---
chunk_kind: "child"
pattern_id: "E.10.MOVE"
pattern_title: "Clarify Wording About Moves, Readiness and Trajectories"
section_id: "E.10.MOVE:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.10.MOVE/E.10.MOVE__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.10.MOVE — Clarify Wording About Moves, Readiness and Trajectories"
  - "E.10.MOVE:4 — Solution"
line_start: 128903
line_end: 129052
dependencies:
  - "A.1.STM"
  - "A.10"
  - "A.15"
  - "A.15.2"
  - "A.15.5"
  - "A.16.0"
  - "A.21"
  - "A.22.CGUS"
  - "A.3.3"
  - "A.3.4"
  - "A.3.4.P"
  - "B.4"
  - "C.11"
  - "C.17"
  - "C.19"
  - "C.22.2"
  - "C.24"
  - "C.27.TA"
  - "C.29"
  - "C.30"
  - "C.36"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.DEV"
  - "E.11.PUA"
  - "E.11.PUR"
  - "E.17"
  - "E.18"
  - "E.18.1"
  - "E.23"
  - "E.24"
  - "F.17"
  - "F.18"
  - "F.19"
  - "G.11"
keywords:
---

### E.10.MOVE:4 - Solution

**Cheap ordinary use.** When the governed value and its direct pattern are already evident, apply `F.19`, name the value, rewrite the phrase without changing the claim, confirm the remaining admissible reader use, and stop. Skip the repair note and disposition table for that case.

Open the fuller procedure only when the wording remains ambiguous, carries several governed values, imports a source term, or must be replayed later.

For a mantra, recover the pattern use before deciding that two phrases mean different moves. A question about a difficulty can refer to the `Problem frame` or `Problem`; a reminder of what to do can refer to the same use through the `Solution`. “Find what the trial establishes” can state the difficulty and the action intended to resolve it.

When the subject, intended result and conditions are clear, retain the useful wording. Clarify a missing participant or relation where the reader would otherwise choose a different pattern or action. This wording choice decides neither whether a mantra is local or long nor whether a surrounding presentation is a demonstrative slice of an independently qualified CGUS.

Restore the governed target before choosing replacement wording:

1. Name the exact `GovernedTextSpan`, the `ClaimBeingMade`, and the `ObjectUnderWordingRepair`. For ‘next’, recover the open question from the request, intended use or difficulty. Is someone looking for an entry, comparing uses already examined or identifying what the demonstration shows? Distinguish a requested check from one that might help.
2. Decide whether the wording is ordinary prose, a quotation, or wording relied on for an FPF-governed claim. Ordinary and quotation uses can close without inventing a technical target.
3. When the phrase is `mantra move`, first ask which use is present. In a post-qualification A.22.CGUS demonstrative slice that shows pattern use, recover the exact E.11.PUA `PatternUsePracticeContinuationDescription@Context`: its proposed use, expected result and kind, PatternID and name, current condition, and continuation disposition. Keep `mantra move` only as bounded Plain wording for that shown continuation. A.22.CGUS supplies the structure and slice boundary; it does not create a universal displayed-row kind.

   For a Plain local mantra, name the bounded result and restore the move-like wording through that result's exact predicate or constraint.

   For a Plain long mantra, recover the intended connected reasoning and the particular question now at issue. State the answer or blocker, the subject pattern that supplies it, and the other answers whose use depends on its conditions. A whole-account question may require comparing those answers rather than finding one final result or one missing map location. Do not invent a demonstrated row, collapse the long map into one pattern's Solution, or treat any branch as Work order.
4. When `move`, `movement`, `direction`, or similar wording predicts a later evaluation result, recover the coordinate-and-scale-qualified prediction, its proposal basis, and protected tradeoffs under `E.23`. Use `ExpectedEvaluationResultChange@Context` only when E.23's conditional account is needed for the receiving use. The prediction is not an operation, transition, movement, work occurrence, or proof of improvement.
5. For every other governed use, name the exact recovered value or relation, its kind, and its subject pattern. For a relation that obtains, name its admitted direct predicate and actual participants at the stated scope. For a proposed assignment, identify the work, the proposed responsibilities and any known participants. For coverage said to be necessary, trace which work would be left undone or which rule or agreement would be breached without it. State who, if anyone, is already specified. The position may still be unfilled. Add a `RelationSignature` reference only when an admitted reusable typed declaration is current and the receiving use needs that declaration. If the governed value is already clear, use its pattern directly.
6. Distinguish the governed claims carried by one phrase and retain the connection the reader needs. For readiness to work together, identify the performances to be combined. Apply the agreed criterion where there is one. To find what they need together, [work back from each promised result](https://fpf.tools/A.15.5:4.2) to what must be available and when. Can one arrangement meet those needs together, allowing for the choices still open to others? Two crews can each be ready for a lift while their simultaneous lifts require the only available crane, which can serve just one lift at a time. For permission alone, check coverage of the proposed joint operation.
7. Preserve `RemainingReaderUse`: the repair is complete only when a practitioner can still tell what can be inspected, selected, evaluated, planned, performed, or returned to next.

#### E.10.MOVE:4.1 - MoveAndReadinessWordingRepairNote

```text
MoveAndReadinessWordingRepairNote:
  EncounteredWording:
  GovernedTextSpan:
  ClaimBeingMade:
  ObjectUnderWordingRepair:
  WordingUseDispositionValue: boundedDemonstratedContinuation | evaluationResultChangePrediction | directGovernedUse | importedSourceWording | ordinaryProse | quoteOnly
  SubjectPatternLocator?: PatternID, locating the pattern whose content defines, constrains, or tests the recovered value
  RecoveredGovernedValueRef?: U.EntityRef
  RecoveredGovernedValueKindRef?: U.KindRef
  RecoveredRelationSignatureRef?: U.EntityRef, referencing one RelationSignature
  RetainedPlainWording?:
  BlockedOverread?:
  SplitDisposition?:
  FinalWordingOrBlocker:
  RemainingReaderUse:
  QualificationWindow:
  CurrentnessBasis:
  ReopenCondition:
```

The governed-value ref and kind ref are both present or both absent. `BlockedOverread?` states a rejected reading and appears only when independent local evidence makes the exact rival reading plausible to the intended reader and deleting the boundary would change understanding, selection, safety, reliance, stop, or action. The relation-signature ref is present only when an admitted reusable typed declaration is current and the receiving use needs that declaration. A claim that the relation obtains can give the admitted predicate and actual participants directly. For proposed or required coverage, identify the work and the grounds for covering it and distinguish any participant already identified from an open position.

A governed use has a non-semantic `SubjectPatternLocator`: an ordinary PatternID that identifies the pattern whose content defines, constrains, or tests the recovered value. Where the receiving claim needs a Method or MethodDescription, use the independent `A.3.1` and `A.3.2` conditions; admit any Method-use relation under its direct relation owner.

For ordinary prose or quote-only use, the disposition explains why no FPF object is claimed; the corresponding object positions may remain absent. The `...Ref` fields carry references of the declared RefKinds; they do not carry the referenced values or kinds.

A retained repair includes the edition, source, context or time boundary needed for its later use, its interpretation basis and any consequential reopening condition. An existing account can carry this information; use the temporary note when its structure helps. Use `G.11` only when actual refresh orchestration is current; the note records the boundary on its own currentness.

`FinalWordingOrBlocker` gives the wording or blocker for this bounded repair under its qualification and currentness conditions; a later change can reopen it. The note is a temporary wording-restoration aid; substantive results use their direct pattern's admission rules. Ordinary immediate repair need not materialize the note.

#### E.10.MOVE:4.2 - Trigger groups

After `E.10` selects this pattern, use these cue groups to find the appropriate recovery branch while an action-changing ambiguity remains:

- `move`, `step`, `action`, `application`, `solution`, and `next action`;
- `readiness`, `ready`, `full kit`, `work entry`, and `launch-ready`; `commit`, `committed`, `commit checkpoint`, or `commitTrigger` when they hide a route-adoption or work-entry transition;
- `movement`, `direction`, or `shift` used for an expected evaluation-result change;
- `route`, `workflow`, `process`, `path`, `trajectory`, `loop`, or `flow` used for an unresolved claim about a path, ordering, or what it represents; use the direct exits below;
- imported source wording such as TameFlow `MOVE`.

The cue group locates a recovery branch. The recovered claim and its direct owner determine the governed-value kind.

##### E.10.MOVE:4.2.1 - Readiness exits

Stay in E.10.MOVE only while `readiness`, `ready`, `full kit`, `work entry`, or a similar cue still hides which governed value is meant. Once that value is recovered, use the direct pattern:

| Recovered claim | Direct pattern |
| --- | --- |
| A patient, system, or other subject has a value in a still-hidden state frame | `A.19.SPR`, then the subject pattern that defines or tests the recovered value. |
| An exact system-role assignment satisfies a by-value assignment-state condition | `A.2.5`; keep its predicate, world-side relation occurrence, and assertion episteme distinct. |
| One intended performance satisfies a work-entry criterion | `A.15.5`; its local readiness result is not a gate decision or performed target Work. |
| A named gate decides whether one bounded action or transition may proceed under an applicable profile | `A.21` combines independently established check results into a `GateDecisionResult`; publication is a separate optional use. A ready label or readiness result alone is not gate passage. |
| A publication use, permission claim, preparation Work, or target Work is meant | Use `E.17` for a source-backed publication face, `E.24.PUB` for availability or publication identity, the direct permission pattern, or `A.15.1` for performed Work, as applicable. Keep each claim separate. |

If the direct pattern and value were already clear, bypass this table and use that pattern.

#### E.10.MOVE:4.2a - No synonym closure

Recover the governed value and its subject pattern before closing a synonym replacement. Ordinary-prose or quote-only use closes when no FPF-governed value is claimed.

For an existing responsibility, identify its holder, direct domain predicate, participants and applicability. For a proposed or still unfilled responsibility, state what it covers and what would make it effective. Use A.6.RCD if the governing relation still needs definition. An assignment is not a responsibility result. Individuate the responsibility-relation occurrence separately only when a named receiving use needs to distinguish that occurrence.

#### E.10.MOVE:4.2b - Trajectory wording recovery

Use this branch when *trajectory* or close path wording remains claim-bearing after any primary transformation wording has been recovered. The first result is an ordinary repaired claim or exact gap, not a trajectory record.

Ask only the questions the receiving use needs:

1. What exact bearer or represented subject is positioned or ordered?
2. What identity, continuity, membership, lineage, or edition rule matters?
3. Which declared position, state, configuration or possibility space is relied on, if any? Name a defining episteme edition separately when the use depends on it.
4. What is the ordering or reference domain—time, event, generation, plan order, graph order, or another index?
5. What counts as a position, segment, branch, interval, generation, or edge for this use? For a plotted history, follow a point back to what was recorded. Check the dating rule for the event or its entry. If what happened between readings matters, keep the plotted values fixed. Which states of the subject could give each value? Try joining them by two permitted histories on which the claim differs. A change and its reversal may fit into the gap. A change can also persist if the new state gives the same reading. Allow for what the readings and their errors permit. Would the available observations or a law of change rule that out? Report what is still open.
6. What posture does the claim need—for example, actual, observed, reconstructed, predicted, simulated, proposed, recommended, or planned?
7. Which direct pattern owns the resulting claim, what receiving use is allowed, and is any grounded non-use boundary needed under the `F.19` plausible-intended-reader test?

These are recovery questions, not fields of a new `Trajectory`, `TrajectoryAccount`, relation head, Method, or mandatory card.

| Recovered trajectory use | Direct exit and boundary |
| --- | --- |
| Actual or reconstructed history of one identified subject | `A.3.4`, `A.3.4.P`, `B.4`, `C.27.TA`, and A.10 as applicable. A plotted sequence or intervention does not establish actual change or continuity. |
| Predicted or simulated state history | Use `A.3.3` for the dynamics account and retain its model, state or position space, transition law, validity boundary and posture. Use `A.19` for a needed CharacteristicSpace declaration, `C.27` for an unresolved temporal-adequacy question, and `C.29` for a separate mathematical representation or transfer question. Model output is not actual history. |
| Proposed, recommended, or planned route | Use the domain Method for its substantive content. Use `C.22.2` when a problem-side formulation is needed, `C.11.CRC` for a needed comparison of realizable changes, `C.11` for a formed local choice, and A.15.2 for future Work coordination. Recommendation, choice, WorkPlan, performed Work, and effect remain separate. |
| Population or lineage history | Use `C.36` for the cultural case and the applicable domain account for other populations. Keep a sufficient supported history claim; name only the definition, relation or evidence still missing for the receiving use. Membership turnover is distinct from one-holder continuity. |
| NQD/OEE search history, archive or front succession, or possibility-space projection | `C.17`–`C.19`, `G.5`, `G.11`, and `C.29` as applicable. An archive is not automatically a population. |
| Language-state history needed by a responsibility question | `A.16.0` supplies an ordinary account of the relevant source editions, position claims, moves, lineage and losses. Any actual responsibility change needs its independently governed participants, scope, time and instituting facts under `A.16.0:4.6`; language-state movement does not supply that relation. |
| Mathematical trajectory lens | `C.29` to show how to obtain positions and their order from the subject, how to read the result back and which changes the representation can no longer distinguish (§5.10); keep the represented subject under its direct owner. |
| Ordinary or quote-only wording | Preserve it and stop unless a later FPF use relies on a stronger claim. |

For *development trajectory*, open `E.10.DEV` first when the action-changing doubt is what develops, what remains identifiable, or whether improvement is asserted. Continue here only if trajectory still carries an independent claim about position, ordering, posture, or representation.

If the bearer and development claim are already clear and only path posture is unresolved, start here and open `E.10.DEV` afterward only for a remaining separate ambiguity. Do not require two notes or two full passes by spelling alone.

#### E.10.MOVE:4.3 - Wording-use dispositions

`WordingUseDispositionValue` is a local finite enumeration for choosing a repair branch. It is not a U-kind, relation kind, state frame, or claim about the project value being repaired.

| `WordingUseDispositionValue` | Selected recovery |
| --- | --- |
| `boundedDemonstratedContinuation` | One E.11.PUA `PatternUsePracticeContinuationDescription@Context` shown inside a post-qualification demonstrative slice. A.22.CGUS supplies the structure and slice boundary, not a wrapper-row kind. Retain the complete bounded use and route any separate FPF-governed claim to its direct pattern. |
| `evaluationResultChangePrediction` | An E.23 prediction about a later evaluation result, with evaluation pattern, coordinate, scale, current result, one expected value, range, or closed direction, proposal basis, and protected tradeoffs. Use `ExpectedEvaluationResultChange@Context` only when E.23's conditional account is needed for the receiving use. |
| `directGovernedUse` | The exact governed value or relation, its kind, and its subject pattern. For a relation that obtains, name its predicate and actual participants. For a relation said to be necessary, specify what must relate to what, on what grounds and with which known participants, leaving open any unfilled position. Include a `RelationSignature` reference only when an admitted reusable typed declaration is current and the receiving use needs it. The wording disposition itself contributes no project ontology. |
| `importedSourceWording` | Preserve the source expression only as source wording; recover every FPF use under its direct pattern. |
| `ordinaryProse` | Keep or lightly rewrite when no FPF-governed value is being asserted. |
| `quoteOnly` | Preserve the quotation and its source-licensed use. State a grounded project-side non-use boundary only when that boundary changes the receiving use. |

#### E.10.MOVE:4.4 - Relation to A.3.4.P

Use `A.3.4.P` first when the claim is about a change situation or transformation-flow structure. Use `E.10.MOVE` only for the remaining wording-use question. If the same sentence also recommends a pattern use, claims readiness, or names a demonstrated continuation, split those claims and use the direct pattern for each.

#### E.10.MOVE:4.5 - Durable name repair

A durable name states the recovered subject value or relation; it does not retain an implementation head merely because the fields are typed.

| Misleading durable name | Repair |
| --- | --- |
| `localMoveLocus` | Name the exact local value or relation and its subject pattern. Do not preserve `locus` as a cross-pattern grouping head. |
| `ExpectedEvaluationMovement` | Use `ExpectedEvaluationResultChange@Context` only when E.23's conditional account is needed for the receiving use and the prediction positions are recoverable. |
| `FirstMoveRecord@Context` | Name the actual first result or relation governed by the direct pattern. |
| `Pattern-Use Sequence` | Use `PatternUseCoordination@Context` for the coordination judgement, `PatternUseOrderingRelation@Context` for one justified pairwise precedence relation inside it, and `PatternUseSequence@Context` only for the bounded total-order specialization under a named receiving use. Keep conversational coordination or ordering unmaterialized when no later reliance needs an addressable object. |

These are repair demonstrations, not a global replacement table.

