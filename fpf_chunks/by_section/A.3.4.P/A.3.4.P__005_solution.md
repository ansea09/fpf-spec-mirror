---
chunk_kind: "child"
pattern_id: "A.3.4.P"
pattern_title: "Transformation Wording Repair: Recover Objects and Claims"
section_id: "A.3.4.P:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.3.4.P/A.3.4.P__005_solution.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.3.4.P — Transformation Wording Repair: Recover Objects and Claims"
  - "A.3.4.P:4 — Solution"
line_start: 15621
line_end: 15719
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.3.1"
  - "A.3.2"
  - "A.3.3"
  - "A.3.4"
  - "A.6.0"
  - "A.6.1"
  - "A.6.5"
  - "A.6.F"
  - "A.6.M"
  - "C.2.1"
  - "C.2.P.DR"
  - "C.27"
  - "C.27.TA"
  - "C.29"
  - "C.30.ASV"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.MOVE"
  - "E.17"
  - "E.18"
  - "E.18.2"
  - "E.20"
  - "E.24"
  - "E.8"
  - "F.19"
keywords:
  - "actual subject facts"
  - "and continuity rule"
  - "and other neighboring claims through exact governors"
  - "and routing flow structure"
  - "boundary"
  - "distinguishing performed-work or other direct actor-side claims from differently typed influence sources"
  - "evidence"
  - "method"
  - "publication"
  - "representation"
  - "transformation ontic precision restoration. Repairs change-situation wording by grounding any actual U.Transformation in its changed referent"
  - "work"
---

### A.3.4.P:4 - Solution

Restore the change situation in this order.

1. **Name the working concern.** State what the text is trying to do: identify a change, describe a flow, choose a method, claim evidence, compare architectures, describe functioning, or use a publication. Try each plausible meaning of the expression in the sentence. Could the statement be true on one reading and false on another? Check which reading the source supports by following its references to what was specified, acted on or observed. If the source leaves the difference open, state what follows on each reading or ask the author which was meant.
2. **Test an actual-change claim when one is made.** Under A.3.4, identify the continuing changed subject, temporal extent or formal ordering boundary, boundary conditions, actual characteristic and relation facts, and continuity or reidentification rule. A plan, prediction or assertion alone leaves occurrence unresolved; its content can support occurrence facts when its evidence or derivation use warrants them.
3. **Separate an acting-System claim from influence when either is asserted.** For dated Work, recover each performer’s A.13 core and independently admit the Work under A.15.1; add F.6 afterward only for attribution to that same assignment. Establish the Work-to-change relation required by the claim separately. A non-Work action needs the System and the participant, operation-application, functioning, causal or other actor-side relation defined by its subject pattern. An influence source keeps its own kind: for example, an organization, toolchain, selected structure or Method. Identify the architecture, Work, communication, constraint or other relation by which that source influences the subject; leave an unsupported claim unresolved. When the wording credits the change to a particular recommendation or command, use §4.4.1.
4. **Recover the neighboring claims the passage needs.** A way of doing, performed Work, a flow structure and evidence for a result require different objects and relations. Use the selection table in 4.2 for those questions.
5. **Use the governing relation for each neighboring value.** A neighboring object keeps its own kind and governor; state its relation to the transformation, changed referent, work, architecture candidate, or receiving use instead of placing it inside a transformation record.
6. **Rewrite after kind and relation recovery.** Keep ordinary domain wording when it conveys the recovered kind and relation unambiguously. Keep quoted source wording within its supported source use. Use F.19 to preserve the complete claim while removing unnecessary apparatus; an unresolved meaning leaves the dependent wording unresolved.
7. **Make the next use recoverable.** For each reading that fits the revised sentence and the conventions of the job, derive what follows using the reader’s stated preparation. Compare the claims, choices and grounds with the source. Did the rewrite permit an unsupported conclusion or leave a needed step without grounds? For an account of a change, follow the report back to how it was produced. If the report sums changes over an interval, distinguish the net result from whether a change occurred at any point. Check what could have offset it and whether the record would reveal that sequence. Could a different event, or no change at all, have produced it (§4.4.1, A.3.4 §4.1.1)? Show what the available evidence establishes across the remaining histories and where their answers differ. Keep the route back to the applicable rule, original use or missing evidence.

#### A.3.4.P:4.1 - TransformationWordingRepair note

Use this optional note when the receiving use needs an inspectable repair. Fill only the fields needed by that use; an ordinary wording repair can finish in the revised passage.

```text
TransformationWordingRepair:
  EncounteredWording:
  WorkingConcern:
  RecoveredEntityOfConcern:
  ActualTransformationDisposition:
  TransformationOccurrenceBasis:
  ActingSystemDisposition:
  ArchitectureInfluenceDisposition:
  NeighboringClaimAndExactRelation:
  GoverningPattern:
  RetainedUse:
  StopOrReturnCondition:
  BlockedOverread?:
  RemainingReaderUse:
```

`ActualTransformationDisposition` is one of: actual bounded transformation recovered, not a transformation, not recovered, not current for this claim, quote-only source wording, or blocking missing value.

`TransformationWordingRepair` holds wording-repair information. `RetainedUse` identifies the use of the encountered wording that remains; `RemainingReaderUse` names the next action with the recovered object or claim. Include `BlockedOverread?` only for a mistaken interpretation with an independent local ground, a plausible intended reader and an effect on truth, understanding or use under F.19:4. The actor and influence fields describe the claims being examined; they introduce no kinds or relations.

Use the actor and influence tests in 4.4 only for the claims represented in those fields.

If an episteme asserts possible, intended, planned, modelled, predicted, or actual change, identify that episteme separately through C.2.1 when the passage concerns that assertion. Empirical grounding remains optional and, when used, has its own relation; neither the assertion nor its grounding relation substitutes for the actual transformation basis. Use the governing subject pattern to establish what to record for a project, how to decide whether an action may proceed, how to plan the work or how to establish what actually took place.

#### A.3.4.P:4.2 - Subject pattern selection

| If recovery shows... | Use this subject pattern | Keep this boundary |
| --- | --- | --- |
| one actual bounded change under conditions | `A.3.4` | A source label identifies no transformation until the changed referent, temporal or formal boundary, boundary conditions, actual subject facts, and continuity or reidentification basis are recoverable. |
| selected structure over transformation loci and adjacent governed values | `E.18` | `TransformationFlowStructure` positions, relates, or locates those loci and values. Selection or common structure membership establishes neither an actual transformation occurrence nor transformation composition, parthood, or partlessness. |
| mathematical expression over a selected structure or formal object | `C.29`, `E.18.2` for the flow structure or network of such structures, `A.6.0` or the direct formal pattern | Recover project-world work separately under `A.15.1` when the current use also claims it. |
| semantic way of doing | `A.3.1` | Recover the semantic way of doing under `A.3.1`; identify dated work, mechanism, evidence, or transformation claims separately when current. |
| episteme describing a way of doing | `A.3.2` | Identify the admitted Method the episteme is about and a substantive claim it makes about that way of doing. Code, a diagram or a proof script may express the claim. Its form alone leaves the question open. |
| mechanism, its operation algebra, laws or admission conditions | `A.6.1` | Use `E.20` for introducing or revising the declaration or assigning its defining source. Transport and audit have separate rules. |
| planned or dated work | `A.15.2` or `A.15.1` | Identify the plan or dated occurrence under its governing pattern; recover any Method, MethodDescription, transformation-flow structure, or evidence claim separately. |
| pattern-use recommendation, work-entry readiness, language-state move, architecture candidate use, or call-planning next action | The applicable subject pattern; use `E.10.MOVE` when the move-like meaning remains unresolved | Move-like wording is not transformation wording unless the passage also concerns a bounded `U.Transformation` or a selected `TransformationFlowStructure`. |
| function-like wording inside a change situation | `A.3.4.P` only to distinguish the actual transformation, selected `TransformationFlowStructure`, a System claimed to act under an actor-side relation, a differently typed influence source under its relation, boundary binding, or `FunctioningRef?`; use `A.6.F` for detailed function-kind discrimination | For an actual-transformation claim, recover its occurrence basis; for an actor claim, use the performed-Work or non-Work basis in 4.4. |
| state-space and transition-law episteme | `A.3.3` | Dynamics can model possible or claimed change; recover any claimed actual occurrence independently under `A.3.4`. |
| a temporal aspect of an object or claim | `C.27.TA`; use `C.27` for temporal-claim adequacy | `C.27.TA` supplies positive temporal subject matter; `C.27` governs temporal-claim adequacy. Recover transformation identity under `A.3.4` when that separate claim is current. |
| evidence, provenance, source, publication, dashboard, view, gate, decision, assurance, result, or release claim | the direct governing evidence, source, publication, gate, decision, assurance, result, or release pattern | Recover what the record or path states or represents, then apply the governing pattern's conditions to the claim being made. |

#### A.3.4.P:4.3 - Common source-label settlements

| Source label | First recovery question | Typical admissible outcomes |
| --- | --- | --- |
| `pipeline` or `dataflow` | Is the current object one transformation, a compound transformation-flow structure, a method description, a work plan, or a publication diagram? | `A.3.4`, `E.18`, `A.3.2`, `A.15.2`, `C.2.P.DR`, or quote-only source wording. |
| `flow` | Is flow the selected structure, a mathematical expression, an actual material, energy, signal, or information flow, or an ordinary source label? | `E.18`, `E.18.2`, `C.29`, direct subject pattern, or quote-only source wording. |
| `network` or `circuit` | Is it a structure form, topology label, mathematical-expression family, functional structure, architecture-selected structure, or subject-domain system? | `E.18`, `E.18.2`, `C.29`, `C.30.ASV`, `A.6.F`, or direct subject pattern. |
| `path` or `slice` | Is it graph path, `PathSlice`, evidence path, carrier path, mathematical path, source quote, or action-route metaphor? | `E.18`, `A.10`, `C.29`, `C.2.P.DR`, carrier wording, source wording, or an explicit stop when the claim cannot be recovered. |
| `workflow` or `process` | Is it method, method description, work plan, dated work, transformation-flow structure, mechanism, or source label? | `A.3.1`, `A.3.2`, `A.15.2`, `A.15.1`, `E.18`, `A.6.1` with `E.20`, or quote-only source wording. |
| `algorithm`, `program`, `solver`, or `proof` | Is it method, method description, formal substrate, mathematical lens, mechanism, work occurrence, evidence, or proof publication? | `A.3.1`, `A.3.2`, `A.6.0`, `C.29`, `A.6.1` with `E.20`, `A.15.1`, `A.10`, `C.2.1`, or the governing publication pattern. |
| `function`, `functional`, or `functioning` | Does the passage claim an actual change, flow structure, action, influence or boundary relation, or does the function-like kind itself remain unresolved? | Use the conditional tests in 4.4 for the claimed relations; use `A.6.F` for remaining function-kind discrimination. |

#### A.3.4.P:4.4 - Functional change-situation settlement

When change-situation wording includes `function`, `functional`, `functioning`, `transforms`, or `implements`, use this pattern only to recover the claims being made:

- Is one actual bounded `U.Transformation` established by changed referent, temporal or formal boundary, boundary conditions, actual subject facts, and continuity or reidentification?
- Is a selected `TransformationFlowStructure` at issue without being treated as the acting system or the change occurrence?
- Is performed Work being attributed to a System? Recover each performer's A.13 core and independently admit the Work under A.15.1. Add F.6 only when assignment-bound attribution is being made, then state separately the realization, causal, production, or other Work-to-change relation required by the claim. A Work record can establish the occurrence and performer to the extent its contents and provenance support them. A record naming only the intended performer, a shared timestamp or evidence of generic participation in the change leaves that attribution open.
- Is a non-work functional or physical actor-side claim being made? Recover the system and the participant, operation-application, functioning, causal, or other actor-side relation supplied by its governor. If no actor-side governor is recoverable, leave the actor claim unresolved.
- Is a distinct influence source claimed? Recover its kind and influence relation. An organization can be an admitted System, a selected structure remains a structure, and a Method or Method family is not made a holon by its label. Use the architecture, Work, communication, constraint or candidate-synthesis relation the claim needs. System membership and action require their own bases when those claims are made.
- Does the passage concern participant, port, operation-application, relation-signature, or functioning relations at the boundary? Keep them under their governors; a transformation input or output requires its own relation.

After recovering the claim, apply `A.6.F` if the function-like kind or relation remains unresolved. Otherwise use the governing subject pattern directly.

##### A.3.4.P:4.4.1 - Which command took effect?

A sentence can credit a system with a change even when a different system supplied the command. **Could another source have supplied the same command?** What would still be true of the recommendation, the command that reached the equipment and the change itself? Write those claims separately wherever the evidence for them differs.

Work back from the action. Which instruction, if any, did the performer follow on that occasion? Trace it through any override, retry or substitution. Then follow the proposed source forward. Who or what received the recommendation or command in time? What did the recipient do with it? Use evidence from that occasion to see whether the two paths meet at the same action (C.43 §§4.1.1 and 4.6). For a claim about the difference the instruction made, specify what would have happened without it and justify the comparison under C.28. For an attribution based on a score, see FPF.Reference §16.10.

**Example of a command with two possible sources.** A report says “The forecast switched the sorting gate to B.” Suppose the earlier movement in A.3.4 §4.1.1 has been established. The controller’s trace shows it used a forecast to calculate a request for B. A separate timer also requested B. A selector passed just one request to the gate, which moved in response. The gate log shows only the destination.

For a report on movement, write “The gate moved from A to B during the cycle.” For a report on the controller, add “The controller used the forecast to request B. We cannot tell which request the gate accepted.” Now suppose the selector’s own log identifies the timer’s request as the one it passed on this cycle. Keep the sentence about the controller’s use of the forecast. Replace the statement of uncertainty with “The gate acted on the timer’s request.”

**Did using the forecast change the outcome?** Compare what happened with what the selector and gate would have done without the forecast. Even if the selector passed the controller’s request on this cycle, it might have passed the timer’s in the absence of a forecast. Use A.3.3 §5.1 to compare the rules and §4.4 here for the evidence of what each system actually did.

#### A.3.4.P:4.5 - Description, publication, and evidence boundary

A diagram or report, for example, may describe a transformation, state a claim about it, provide evidence for that claim, or help compare transformations. When an actual transformation is claimed, recover its subject-side occurrence basis separately. For a description, assertion, or publication claim, use the episteme, publication, source, or declarative-representation pattern; C.2.1 empirical grounding remains an optional separate relation when the use requires it. For an actual-transformation claim, retain each description, assertion, publication, and evidence use as a neighboring claim.

