---
chunk_kind: "child"
pattern_id: "A.1.1"
pattern_title: "Bounded Model-Use Structure: Applicability, Use and Expression Coherence (DDD Bounded Context)"
section_id: "A.1.1:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.1.1/A.1.1__006_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.1.1 — Bounded Model-Use Structure: Applicability, Use and Expression Coherence (DDD Bounded Context)"
  - "A.1.1:4 — Solution"
line_start: 4111
line_end: 4367
dependencies:
  - "A.1"
  - "A.14"
  - "A.15.1"
  - "A.15.PROD"
  - "A.2"
  - "A.2.1"
  - "A.2.6"
  - "A.22"
  - "A.3.1"
  - "A.3.4"
  - "A.6.0"
  - "A.6.5"
  - "A.6.REL"
  - "C.2.1"
  - "C.2.P"
  - "C.29"
  - "E.17.0"
  - "E.24.PUB"
  - "F.17"
  - "F.18"
  - "F.9"
keywords:
---

### A.1.1:4 - Solution

Recover the Plain **bounded context** as one `BoundedModelUseStructure`, governed as a `U.Structure`. Identify it from one exact model episteme, exact already-admitted model-use holons, the selected organization of obtaining model-applicability, actual model-use, and fixed-content model-expression-coherence occurrences, exact applied constraint claims used by the selection judgment, and one exact selection-use frame.

Each `U.ClaimScope` remains only a participant of its selected `ModelApplicabilityRelation`; a separate applied constraint claim may refer to that scope or its A.2.6 membership predicate. A bare scope, slice, membership outcome, boundary display, or carrier enters no A.22 discriminator. No boundary crossing participates in this identity.

A later model edition has another C.2.1 episteme identity; continuity across it additionally requires exact `EpistemeEditionRelation(earlierModelEpisteme, laterModelEpisteme)` and the A.1.1 continuity rule.

#### A.1.1:4.1 - Select structure, not another holon

**What must hold together?** For each decision, match the model edition, the subject and conditions it covers, the use made of it and the expression relied on. Which facts must hold together, which in succession? An application within scope at one site and use at another leave it open whether that use was within scope.

Hold each local verdict fixed. Could a different pairing of the cases, editions or decisions defeat the proposed use? Recover the missing connection. Where the decision needs one model across several uses, check them together under the applicable constraints. Keep the independent decisions available ([§5.1](https://fpf.tools/A.1.1:5.1)).

Use the four A.22 identity discriminators. The following sketch is a description of the selected organization, not the structure itself and not a relation signature:

```text
BoundedModelUseStructure : U.Structure
  exact constituents:
    one selected model episteme
    exact admitted model-use holons
  exact selected obtaining relations:
    ModelApplicabilityRelation occurrences
    ModelUseRelation occurrences
    ModelExpressionCoherenceRelation occurrences
  exact applied constraint claims used by the selection judgment:
    one exact C.2.1 constraint proposition may refer to a U.ClaimScope or its A.2.6 membership predicate
    other exact applicability, coherence, release, or use-rule constraint propositions applied here
    no bare scope, slice, membership outcome, boundary display, or carrier episteme
  one named selection-use frame:
    exact question
    admissible action
    stop or return condition

```

A selection-use frame is the exact plain value formed by the question, admissible conclusion or action, and stop or return condition; it is not a new kind, card, or record. A phrase such as *current use*, *appropriate structure*, or *bounded-model-use frame* does not fill it. Changing one of those three values changes that identity discriminator.

The structure depends on its constituents and the selected organization of relations. Its selection leaves the systems, Work, methods and epistemes under their own identity and part rules. A claim that they also compose a holon requires a separate construction. What incorporates them into one whole? What could change while it remains that whole ([A.1 §4.2](https://fpf.tools/A.1:4.2), [C.13 §4.1](https://fpf.tools/C.13:4.1))?

#### A.1.1:4.2 - Recover the direct relations

**Which model are we using here?** The model in `ModelApplicabilityRelation` and `ModelUseRelation` is an episteme. Recover the claims the person or system could use and what they concern. When the engineer is actually experimenting with one device to learn about another, use [B.5.FM §4.3](https://fpf.tools/B.5.FM:4.3) for that comparison. The apparatus, the model used to design the experiment and the report can all play different parts in the same inquiry. To establish use of the report as a model, find the claim someone used, who used it and in which work.

A.1.1 states each direct predicate and its occurrence-identity rule. An occurrence is an instance of a relation kind already admitted under `U.Relation`. It can hold even if nobody in a project needs to identify it separately. A named use may justify explicit individuation and reference under `A.6.REL`. A reusable `RelationSignature` episteme declares the participant SlotSpecs. An assertion or occurrence description may designate the actual participants by value or reference. Each table below presents one such declaration.

The two named temporal-extent ValueKinds below are local to A.1.1, not U-kinds. They can type a temporal extent stated in an assertion or occurrence description; they are not participant ValueKinds in either RelationSignature. For `ModelApplicabilityRelation` and `ModelUseRelation`, the direct obtaining history determines the maximal continuous extent used by the occurrence-identity rule. A filled assertion may state an open or closed extent.

| Local ValueKind | Boundary and continuity semantics |
|---|---|
| `ModelApplicabilityInterval` | The maximal interval during which one fixed model episteme remains applicable to one fixed holon under one fixed claim scope, interpreted by that model episteme's own effective reference scheme. |
| `ModelUseInterval` | The maximal interval within one fixed work occurrence for which exact F.6 `performedUnderAssignment(work, assignment)` obtains, during which that assignment's holder actually uses one fixed model concerning one fixed use-locus holon. |

While each of these two relations continues to hold, its interval extends. When applicability or use ends, the corresponding occurrence ends. Resumption starts another. A gap in the record can leave continuity unresolved (§4.3). `ModelExpressionCoherenceRelation` has the participant-determined identity declared below, with no temporal-extent discriminator. Correcting an assertion about an occurrence changes the assertion alone.

**`ModelApplicabilityRelation`.** Its participants are one model episteme, one exact holon, and one declared claim scope. Its predicate asks whether that model applies to that holon over the exact `U.ContextSlice` values delimited by that scope. The model episteme's C.2.1 effective reference scheme supplies the interpretation basis; it is not a fourth participant.

**Can we make the next decision with the same model?** Work back from the consequence the decision depends on. Which differences in the subject or in its use could change that consequence? Compare the conditions the proposed work can reach, including those the decision itself would create, with the conditions under which the model supports that inference. To carry the guarantee on the old grounds, show that they cover every reachable condition in which the inference relies on that model. A single uncovered condition in that set defeats this argument for transfer. You can sometimes restrict the work to the supported scope or obtain the missing conclusion independently. Then check what this leaves you able to decide. Where the two practices describe the conditions differently, use [A.2.6 §7.5](https://fpf.tools/A.2.6:7.5).

| SlotKind | ValueKind | refMode | Participant meaning |
|---|---|---|---|
| `ApplicableModelEpistemeSlot` | `U.Episteme` | `U.EpistemeRef` | The model episteme whose distinctions and predicates are applied. |
| `ModelApplicabilityHolonSlot` | `U.Holon` | `U.HolonRef` | The exact holon about which the model is applicable. |
| `ApplicabilityClaimScopeSlot` | `U.ClaimScope` | `ByValue` | The scope whose A.2.6 `member(slice, scope)` predicate delimits the claim. |

**Well-formedness constraint `WF-A1.1-APP`.** `ModelApplicabilityRelation(M,H,S)` obtains exactly when `S` is the model-declared applicability scope or `scopeSubset(S, modelDeclaredScope(M))`, both scope expressions are interpreted under `effectiveReferenceScheme(M)`, and the model's declared applicability conditions hold for `H` over every slice `x` for which `member(x,S)` is true. `coversSet(S,T)` applies only when `T` is an exact finite `ContextSliceSet`.

When `S` imports a local sense from another semantic setting, the interpretation branch exists exactly when the source and receiving F.17 `SchemeSenseCell` values are resolved and an F.9 `Bridge` obtains in the source-to-model orientation. Different schemes, shared spelling, or a Bridge Card does not establish that branch.

**Well-formedness constraint `WF-A1.1-APP-USE`.** A positive applicability assertion or structure selection that relies on the imported branch is admissible only when a separate current C.2.1 claim affirmatively states that the Bridge is suitable for this named scope-comparison use, direction, rule, and loss tolerance. The same use must have an exact A.10 evidence-provenance path whose edges cite independently established direct relations. Ordinary reliance requires `RelianceDisposition=pass`. If a named assurance claim about that use is at issue, require its B.3 `AssuranceResult` for the same bounded use: only `supported-for-use` supports the attempted assurance use, while `narrowed` supports only its stated narrower use. A domain rule may require such a claim.

**Use guidance.** If the Bridge, bounded-use claim, or selected reliance branch is missing, return respectively `missing claim-scope interpretation bridge`, `missing claim-scope interpretation use claim`, or `missing claim-scope interpretation reliance`. These stops block the receiving assertion or selection; they do not make an otherwise obtaining Bridge false. Any membership judgment, operation application, assertion, or Work remains under A.2.6, A.6.1, C.2.1, or A.15.1.

The occurrence is reidentified from the actual identities of the model episteme, holon, and claim scope together with the derived maximal continuous `ModelApplicabilityInterval`. Repeating the model's effective scheme adds no independent discriminator.

**`ModelUseRelation`.** Its participants are one exact system-role-assignment occurrence, one model episteme, one performed Work occurrence, and one exact use-locus holon. Its predicate is actual use of that model content by the assignment holder while that system performs the same Work concerning that holon.


| SlotKind | ValueKind | refMode | Participant meaning |
|---|---|---|---|
| `ModelUserSystemRoleAssignmentSlot` | `U.SystemRoleAssignment` | `U.RelationRef` | The system-role-assignment occurrence paired with the Work by exact F.6 `performedUnderAssignment`. |
| `UsedModelEpistemeSlot` | `U.Episteme` | `U.EpistemeRef` | The model episteme whose content is actually used. |
| `ModelUseWorkSlot` | `U.Work` | `ByValue` | The independently identified performed Work in which use occurs. |
| `ModelUseLocusHolonSlot` | `U.Holon` | `U.HolonRef` | The exact holon concerning which the model is used. |

The Work designation denotes one independently identified A.15.1 occurrence `W`, with the extent needed by this claim. `ByValue` supplies that identified participant directly. A plan, log, or report may help recover W but cannot substitute for it. If the available material does not identify one W, leave the model-use claim unresolved.

**Well-formedness constraint `WF-A1.1-USE`.** `ModelUseRelation(A,M,W,H)` obtains exactly when F.6 `performedUnderAssignment(W,A)` obtains and `HolderSystem(A)` actually uses the content of `M` while performing `W` concerning `H`. The holder system is derived, not copied as a fifth participant. Any claimed enactment relation between `W` and a Method belongs to A.15.1; A.3.1 identifies that Method.

The occurrence is reidentified from the four participant identities and the derived maximal continuous `ModelUseInterval`.

**Find where the model entered the work.** Take a choice or conclusion and follow the information the performer had in time to use it. Look for the distinction, prediction or rule that guided the work. If someone supplied a conclusion, follow it back to whoever derived it. The performer may have relied on the answer, applied the model or done both (A.15 §4). Check what each person or system contributed before anyone combined or corrected the results. Use in planning can leave use in execution open.

If the model is implicit, trace a decision back to the information the performer had. Try a rule that gives the observed response when one of those facts holds. Could a rule using a different fact, omitting a condition or shifting a limit give the same response? Treat these rules as hypotheses. Compare the two rules or model editions on the same permitted input. Hold the other influences fixed where possible and vary linked facts together. Look for a case to which just one rule applies. Where both apply, try a response allowed by only one rule. Compare the responses each permits or requires. Examine that choice before any retry or correction. A difference in a rehearsal shows what the change can affect. To establish use on the original occasion, return to the evidence from that occasion. A later correction can even give the same final response as a correct first attempt (§5.1).

Scope delimitation is not another direct relation kind here. The `U.ClaimScope` participating in `ModelApplicabilityRelation` is a set-valued scope over `U.ContextSlice`; A.2.6 governs its primitive membership predicate. A membership assertion or an evaluation result is an episteme about that predicate.

**Local predicate-value declaration.** `ModelExpressionCoherencePredicate` is an A.1.1-local `ValueKind`, not a U-kind and not an evaluation procedure. A by-value candidate belongs to this kind only when it declares all five components:

1. the ordered model-content and expression-content input meanings;
2. the exact comparison domain and local senses;
3. a Boolean truth condition;
4. the treatment of required congruence and permitted loss; and
5. every dependency whose absence makes application stop rather than return `false`.

Two predicate values are identical exactly when those five by-value components are identical. A changed input meaning, domain, truth condition, congruence or loss rule, or dependency identifies another predicate value; a changed label, evaluator, evidence set, result episteme, representation, or publication does not. A label or procedure lacking the complete five-part declaration is not a member.

**`ModelExpressionCoherenceRelation`.** Its participants are one exact model episteme, one exact expression episteme, one by-value criterion admitted as `ModelExpressionCoherencePredicate`, and one exact abstract rule-collection entity belonging to `EpistemeInterpretationScheme` under C.2.1:4.1.2, used as the comparison basis.

| SlotKind | ValueKind | refMode | Participant meaning |
|---|---|---|---|
| `CoherenceModelEpistemeSlot` | `U.Episteme` | `U.EpistemeRef` | The model episteme whose fixed claims supply one side. |
| `CoherentExpressionEpistemeSlot` | `U.Episteme` | `U.EpistemeRef` | The expression episteme assessed against that model. |
| `ModelExpressionCoherencePredicateSlot` | `ModelExpressionCoherencePredicate` | `ByValue` | The admitted five-part criterion value; its label, evaluator, result, or evidence cannot substitute for it. |
| `ModelExpressionCoherenceReferenceSchemeSlot` | `EpistemeInterpretationScheme` (C.2.1:4.1.2) | `ByValue` | The shared scheme or the receiving comparison basis used by the admitted bridged branch. |

R is the abstract rule-collection entity individuated under C.2.1:4.1.1 and classified by the entity ValueKind in :4.1.2. That entity, rather than its description or designation, is the actual participant. Carrying its designation `ByValue` supplies the rules directly; a document or name for them is insufficient. Membership in EpistemeInterpretationScheme does not establish scheme equality, the required correspondence, or satisfaction of the declared coherence criterion. Changing R changes the participant tuple; changing only its expression while preserving all operative rules does not.

**Well-formedness constraint `WF-A1.1-COH`.** `ModelExpressionCoherenceRelation(M,E,P,R)` obtains exactly when either (a) `R` equals the C.2.1 effective schemes of both epistemes, or (b) `P` resolves every differing source and receiving F.17 `SchemeSenseCell` pair and names an obtaining F.9 `Bridge` for each required correspondence; and, after that semantic branch is established, the fixed predicate value `P` returns true for the fixed claim contents of `M` and `E` under `R`. An unresolved cell, missing Bridge, shared spelling, common label, Bridge Card, or mere interpretability establishes no bridged branch.

The Bridge profile carries relation semantics only. Comparison direction, use-specific rule, permitted loss, and reliance belong to the separate bounded-use claim and reliance path.

**Well-formedness constraint `WF-A1.1-COH-USE`.** A receiving assertion or structure selection that relies on a bridged coherence occurrence is admissible only when a separate current C.2.1 claim affirmatively states that the Bridge is suitable for this fixed-content comparison use, direction, rule, and loss tolerance compatible with `P`. The same use must have an exact A.10 evidence-provenance path whose edges cite independently established direct relations. Ordinary reliance requires `RelianceDisposition=pass`. If a named assurance claim about that use is at issue, require its B.3 `AssuranceResult` for the same bounded use: only `supported-for-use` supports the attempted assurance use, while `narrowed` supports only its stated narrower use. Establish any required authorization separately.

**Use guidance.** Return `missing model-expression interpretation bridge`, `missing model-expression interpretation use claim`, or `missing model-expression interpretation reliance` for the corresponding missing condition. A use stop does not make the Bridge or predicate false and does not erase or reidentify an otherwise obtaining coherence occurrence. Comparison Work, an assertion episteme, and an A.22 selection use remain separate.

One occurrence is participant-determined by `<M,E,P,R>`; it has no temporal-extent discriminator and no later recurrence for the same tuple. Changed claim content identifies another episteme and tuple. Changed predicate value or comparison scheme likewise changes the tuple. Changed evidence, bounded-use claim, reliance result, card, publication, evaluator, or timestamp does not.

**Compare the responses the model allows with those the expression makes available.** First settle how the rule is to be read or [distinguish the remaining readings](https://fpf.tools/C.2.3:4.3) from choices granted to the user. Group cases the expression has to treat alike. If it must prescribe one permissible response on that information alone, each group needs at least one in common. If the user retains a choice, check whether every promised option can still be selected and conveyed in time, including any distinctions the choice depends on (A.6.S §4.1). Test what the expression actually prescribes, including every alternative it leaves open. If choices are linked, test the combinations as well. Use the criterion’s own scope, comparison scheme and loss rule.

Try to break the comparison. Which allowed input would expose an omitted distinction or a reversed response? Can the tests generate that case and retain it through selection? Would the checker detect a deliberately wrong response? Test these steps separately. After a change derive the expected responses again. Check delivery of any assumed input in use separately from what the expression prescribes if it arrives ([§5.1](https://fpf.tools/A.1.1:5.1)).

Each claimed maintenance episode is a separate dated Work individual: recover each performer through A.13 and let A.15.1 independently admit the occurrence. The A.13 basis includes the assignment in force. If the maintenance account or its user needs to know whether the performer did this work under that assignment, apply F.6. Failure to establish that link alone leaves the Work intact. Recheck any grounds for admission that the finding calls into question. The maintenance Work's affected-referent, resource, parameter, premise, method-enactment, and operation-application facts use their direct relations or A.6.1 bindings. C.2.1 identifies any report or repaired episteme separately; only an exact A.15.PROD entity-inception claim may relate that episteme's first existence to the performed maintenance.

An evaluator may separately be recovered through A.13 and perform independently admitted evaluation Work, with F.6 added only for a consumed precise attribution. C.2.1 identifies any result episteme asserting whether the coherence predicate holds, and only its exact A.15.PROD inception basis may relate its first existence to that performed Work. Neither that result episteme nor its provenance is the coherence occurrence.

Failed maintenance work remains actual work even when the changed episteme tuple has no obtaining coherence occurrence.

`BoundedModelUseStructure` selects obtaining participant-determined `ModelExpressionCoherenceRelation` occurrences. Maintenance methods and Work remain separate objects even when they change the receiving decision; if their organization must itself be selected, that is a distinct A.22 structure and does not enter this bounded-model-use identity.

Coherence can hold before any maintenance. Changing either episteme, the predicate or the comparison scheme calls for assessment of a different tuple. With all four identities fixed, successful or failed maintenance, automated or otherwise, leaves the same coherence question. New observations can change what we can establish about it ([§5.1](https://fpf.tools/A.1.1:5.1)).

**Use guidance — unsupported crossing.** First identify both endpoint `BoundedModelUseStructure` values without the crossing and state source, target, direction, required fit, permitted loss, and claim scope. **Well-formedness constraint `WF-A1.1-CROSS`.** To assert a cross-structure member, find a current pattern that defines the direct relation. It must specify compatible endpoint SlotKinds, the crossing predicate and how to identify an occurrence. Establish the crossing on the facts. Identify the encompassing structure by its constituents, selected occurrences, applied constraints and selection-use frame under A.22. A proposal, F.9 sense Bridge, label, diagram or card alone cannot establish these facts. If these grounds are missing, retain the six-part proposal and omit it from both endpoint identities and every positive cross-structure member. Return `missing CROSS-LOCALITY-BRIDGE governor` when the governing rule is missing. Under an available rule distinguish a failed condition from missing facts about the crossing or the proposed structure.

A.1.1 is the subject pattern for these three relation kinds. `A.6.0` governs their RelationSignature epistemes, `A.6.5` governs the SlotSpecs inside those declarations, and `A.6.REL` governs progressive explicit individuation. A.2.6 separately governs claim-scope membership. `BoundedModelUseStructure` is the selected organization of the resulting occurrences under those scope values; no context record copies their participants.

#### A.1.1:4.2a - Use the settled public relation names

The direct definitions, SlotSpecs, obtaining constraints, and occurrence-identity rules above govern the three relation kinds. A.1.1 uses only the settled Tech labels and their shortest Plain relation sentences:

| Tech label | Plain relation sentence | Nearest non-use |
|---|---|---|
| `ModelApplicabilityRelation` | this model applies to this holon within this claim scope | not scope membership, an applicability assertion, or the derived interval |
| `ModelUseRelation` | this assignment's holder uses this model during this Work concerning this holon | not availability, method application, Work, assignment, or a use record |
| `ModelExpressionCoherenceRelation` | this model content and this expression content satisfy this declared coherence criterion under this comparison scheme | not maintenance, implementation, evaluation, evidence, or the predicate value itself |

`ModelExpressionCoherencePredicate` remains an A.1.1-local five-part criterion ValueKind. Use F.18 and F.17 when the receiving task independently requires a durable public designation and terminology row.

#### A.1.1:4.3 - Identify continuity through model use

At one observation time, the structure has the four A.22 discriminators:

1. exact independently identified constituents—the selected model episteme and admitted model-use holons;
2. exact selected obtaining applicability, use, and coherence occurrences;
3. exact applied constraint claims used by this selection, each with a recoverable proposition and C.2.1 identity; a claim may refer to one `U.ClaimScope` or its membership predicate, but the bare scope, membership outcome, boundary display, or carrier is not this discriminator; and
4. one exact named selection-use frame containing its question, admissible conclusion or action, and stop or return condition.

No crossing or proposed six-part crossing record enters those discriminators.

At a later observation time, reidentify the same structure only when every continuing constituent is reidentified under its direct rule; any replacement model is connected by exact C.2.1 `EpistemeEditionRelation` and admitted by the declared continuity rule; every continuing relation occurrence retains its direct identity; every replacement occurrence is explicitly admitted; and all four A.22 discriminators remain the same under that rule.

The continuity rule therefore compares the exact constituents, selected occurrence organization, exact applied constraint claims, and the complete question/action/stop-or-return selection-use frame. A changed constraint proposition reopens the third discriminator; changing only a membership assertion, boundary rendering, carrier, or evidence about an unchanged constraint claim does not. A changed question, action, or return condition reopens structure identity even when every substrate and relation occurrence remains unchanged.

Did an edit change only the account of the structure, or something you selected? Check the constituents, selected relation occurrences, applied constraints and frame above. A new account of the same four can leave the structure unchanged. But the text being edited may itself express the model. If the content tested for coherence changes, compare the new expression with the model again (§4.2). Even a second positive result concerns a different pair. Apply the continuity rule to that replacement.

File history, edition labels, publication order, a shared name, or membership in an edition collection establishes neither `EpistemeEditionRelation` nor bounded-model-use continuity; A.14 governs any separately selected collection of editions.

Missing evidence creates uncertainty about a continuity claim; it does not by itself end a world-side relation or structure. Any selected substrate holon may separately participate in a larger whole under A.14 and C.13; that is not parthood of `BoundedModelUseStructure`.

#### A.1.1:4.4 - Resolve semantic locality through direct values and relations

When the question is local meaning rather than joint model-use organization, recover the smallest direct result and stop:

| Practitioner question | Direct governed result | Subject pattern | Stop or return condition |
|---|---|---|---|
| What does this term or predicate mean here? | one exact claim-bearing episteme, its C.2.1 effective reference scheme, and the needed F.17 `SchemeSenseCell` values | C.2.1 and F.17 | Return to the source expression or scheme when the exact meaning or a required sense-cell value is unavailable. |
| Over which slices is this claim made, and which slices belong? | one `U.ClaimScope` and its A.2.6 `member(slice, scope)` facts | A.2.6 | Keep the scope and membership facts as this result; select a structure separately only when its organization changes a receiving decision. |
| Which system-role kind is assigned to which system, and when? | First recover the assignment occurrence and its declared `U.SystemRoleAssignment` species. The species declares participant meanings and rules; the occurrence supplies the holder System, assigned local system-role-kind value, and any other participant values that distinguish the occurrence. If the question also needs a reportable time, recover a separate assignment assertion or occurrence-description episteme whose content states the currently known `AssignmentInterval`. | A.2 and A.2.1; A.2.7 only for an independently current relation among system-role kinds | Return until the assignment species, all declared participant values, obtaining predicate, and any needed occurrence-description episteme are recovered. The occurrence retains its maximal uninterrupted extent. Context, scheme, and interval are not generic assignment participants; an organizational title supplies no assignment. |
| Which rule, policy, invariant, or inference is local? | one C.2.1 episteme with the exact ClaimGraph and effective scheme, the A.2.6 claim scope, and the truth or admissibility predicate defined or constrained in the exact subject-pattern description | C.2.1, A.2.6, that exact predicate and its `SubjectPatternLocator` | If no exact predicate states when the rule or inference holds, preserve the claim at its current scope and stop. |
| Which unit or measurement reading is local? | the unit meaning or the reading’s subject, characteristic, scale, attributed values, applicable units and conditions, including the time and uncertainty needed for interpretation. Add any preference and evidence references the use needs. | C.16 | Return to the C.16 measurement basis when only a displayed label or value is available. |
| How is an episteme used as evidence, or how is a status consumed? | the exact episteme or status bearer, target claim, scope, polarity or status value, relevance window, provenance constraint, and intended use | A.2.4 and A.10 for evidence use; F.10 for status family and status use; B.3 only for assurance | Return to the exact evidence or status relation when only its presentation is known. For a permission, gate, or assurance claim, use its own subject pattern. |
| Can a field, department, technology, or shared spelling choose the local semantics? | no; restate the live question and recover its exact model-use structure, scheme and sense cells, system-role kind or assignment, rule or status, or Bridge from the corresponding row above | the pattern selected by that question | Restate the live question and use its corresponding row; a broad label alone leaves the selection unresolved. |
| Which holon grounds each empirical claim in a description? | The C.2.1 `EpistemeEmpiricalGroundingRelation` for each covered set of claims and grounding holon | C.2.1 | Return to the mapping of each claim to the observation, intervention, measurement or test required for it. |
| Does one joint model-use organization change this decision? | an independently selected `BoundedModelUseStructure` with all four A.22 discriminators | A.1.1 and A.22 | omit `modelUseStructureRef` when one direct value or relation answers the question |

For movement between local meanings, resolve the exact source and receiving F.17 sense cells and then apply F.9. An obtaining Bridge states correspondence between those readings; the separate bounded-use claim states direction, rule, and tolerance. A.10 handles ordinary reliance; B.3 adds a bounded result only when a named assurance claim is at issue. The Bridge is not the rule, unit, status use, inference, or receiving action.

If a subject pattern still asks for a generic `U.BoundedContext` or `BoundedContextRef` instead of the exact values above, do not fabricate that participant. Preserve the exact value or relation already recovered and stop at the unresolved interface in the subject pattern. The transfer is not complete merely because A.1.1 names a destination.

##### A.1.1:4.4.1 - Can the same expression serve both uses?

Fix the readings under their respective schemes. For an overlap claim, what counts as one member of the comparison population? One common member establishes that the sets intersect. For `Partial-overlap`, also establish a member exclusive to each ([F.9 §6.1](https://fpf.tools/F.9:6.1)). If one reading concerns work and the other a claim about it, find what the claim describes. Comparing the work covered by two rules and establishing a correspondence across kinds are different tasks ([F.9 §6.2](https://fpf.tools/F.9:6.2)).

Work back from the receiving decision. Which distinctions and values must survive a substitution, in which direction and relative to what reference? Find where the loss stays within the permitted tolerance. Check the proposed use on that range and repeat the comparison if the quantity, rule or use changes ([F.9 §4.2](https://fpf.tools/F.9:4.2), [§5.2 below](https://fpf.tools/A.1.1:5.2)). A rule that permits an inference may still leave a separate question of authority to act.

#### A.1.1:4.5 - Keep descriptions and publications separate

A bounded-context description is a `U.Episteme`. Under its C.2.1 declaration, the description's `entityOfConcernRef` designates the exact EntityOfConcern named by the description's claims. `EntityOfConcernSlot` is the SlotKind in that declaration; it does not itself point to the world-side object. A meta-description designates that description episteme through ordinary C.2.1 recursion.

For each empirical claim, establish what observation, intervention, measurement or test connects it to which holon under the effective scheme. Use the corresponding C.2.1 `EpistemeEmpiricalGroundingRelation` for that coverage. Another claim in the same description can require another holon. `GroundingHolonSlot` is only the signature-local participant meaning in that relation's declaration; a `groundingHolonRef` in a card or description designates the participant. The selected structure cannot fill that participant because it is not a holon. Viewpoint, claim scope, effective reference scheme, publication use, rendering, and presentation carrier remain separately governed.

A stale description can remain the same episteme while failing to describe the current model-use structure. A changed description edition or currentness claim does not by itself change that structure or its world-side relations.

#### A.1.1:4.6 - Recover DDD context mapping by direct object

**Where does the model boundary run?** Start at a receiving decision. Trace each distinction it uses back across the exchange. Who chose the categories or rule, who applies them and who checks or translates the reply? Trace a change in one distinction at its source, carrying along any changes it entails. Which receiving decisions could change, and where would the difference be detected? Include permitted combinations of changes across the same interface, even when no single change would affect the decision. The direction of a call alone cannot tell you whose terms the parties follow.

Map what happens now before comparing designs. Who can get a rule changed? Who must adapt and who will know to repeat the check? For the part both sides can agree to maintain together, compare the work of frequent joint integration and testing with the work and losses of translating at each handover. Where one side sets the terms, check which distinctions the other can preserve through its own translation. Revisit the division if the receiving decision would lose one it needs ([§5.1](https://fpf.tools/A.1.1:5.1)).

Start with three questions: what reusable way of mapping was used, what work actually happened, and what claim-bearing product resulted? Identify that product under C.2.1. Call the same episteme a view only after it passes one exact E.17.0 viewpoint-conformance test. Keep the relation structure it describes and every diagram, page, or publication separate.

| DDD source term or use | FPF object |
|---|---|
| `Bounded Context` when the joint model-use organization changes an engineering move | `BoundedModelUseStructure`, governed as a `U.Structure` |
| subsystem at the boundary | the exact existing `U.System` under its direct pattern |
| work performed by a team system at the boundary | Establish the team's A.13 performer basis, including the assignment in force. Admit the dated Work under A.15.1. For a claim about which assignment the team acted under, test `performedUnderAssignment` separately (F.6). |
| code base or database schema at the boundary | first classify the exact referent: claim-bearing code or schema content is a C.2.1 episteme; a repository, file, publication form, or carrier stays under its direct representation, publication, or carrier pattern; a deployed database or software organization stays a `U.System` or selected `U.Structure` under its subject pattern; the source phrase supplies no common kind |
| bounded-context boundary description | `U.Episteme` whose C.2.1 EntityOfConcern reference designates the exact referent named by its claims |
| `Context Mapping` as a reusable way of doing | `U.Method`; any work plan, performed mapping work, evaluation work, and evaluation result remain separate |
| relations among several bounded contexts | conditional A.22 membership for one already identified `U.Structure`, available only after independently governed exact obtaining crossings are selected among several bounded model-use structures and all four A.22 base discriminators are established; A.22 retains a local pending label for this rule but F.17 publishes no public cross-structure term |
| candidate product called `Context Map` | one independently identified C.2.1 episteme whose EntityOfConcern is the proposed or described crossing organization while a direct crossing governor or A.22 base identity is missing; only after both are established may a corresponding episteme designate the exact structure admitted by A.22's conditional cross-structure rule; either episteme has dependent `U.View` membership only when exact E.17.0 `EpistemeViewpointConformanceRelation` obtains |
| visual or interactive expression and availability of an already admitted Context Map view | the representation and its correspondence to the described organization, rendering work, publication occurrence, particular expression, any selected reusable publication form, and physical or digital carrier remain separate; C.29 applies when the representation is used as a mathematical lens |

**Code/schema split.** Start from the claim, not the source phrase. Claim-bearing source-code or schema content is a C.2.1 episteme with an exact EntityOfConcern and effective scheme. A particular expression of that content, any reusable publication form it follows, and the repository, file, or other carrier whose actual state yields the expression remain under their direct representation/publication/carrier patterns. A deployed controller, database, or software organization remains an actual system or selected structure under its subject pattern. The phrase *code base or database schema* grants none of those identities and never supplies one universal kind. See [§5.1](https://fpf.tools/A.1.1:5.1).

This dispatch table is a reading aid for selecting the governing FPF object and pattern. Only that direct pattern supplies object identity, relation obtaining, or dependent-kind membership. If a separately current claim says that the candidate episteme first existed through the performed mapping Work, apply A.15.PROD only to that exact local inception claim. If an earlier episteme participates as source, use C.2.P to recover the exact source expression and route the source-use relation to its direct governor. Evaluation Work and any result episteme remain separate. None of those facts, and no product name, representation, rendering, publication occurrence, form, or carrier, grants `U.View` membership.

FPF `Map` remains the mapping-method head for mapping subjects to coordinates in a declared Space. The quoted DDD product name stays a retrieval cue; by itself it grants neither dependent `U.View` membership, the FPF `Map` reading, nor identity with the structure.

`BoundedModelUseStructure` and A.22's conditional cross-structure rule concern different structures. First identify every bounded model-use structure from its own model, admitted holons, three direct relation families—including each applicability occurrence's exact `U.ClaimScope` participant—exact applied constraint claims, and named frame. A scope or membership result is not copied into the constraint discriminator.

Only then may a distinct A.22 structure select several such endpoints and independently governed obtaining crossings among them. Until those crossing occurrences and all four A.22 base discriminators exist, no member of that conditional specialization is asserted and its A.22-local label remains pending. Maintenance Work remains separate from both structures.

A candidate context-mapping episteme may carry claims about a proposed crossing organization without designating an exact structure. Once the direct crossing and A.22 identity exist, a corresponding C.2.1 episteme may designate that exact cross-structure and its participants.

For a line on a map, check the drawing convention and the work that produced the line. Does it show a call, who sets a rule, or a proposal? For a claim about current practice compare the account with an actual exchange and check who could change its terms. For a proposal, follow the planned exchange into the receiving decision and check what each side would have to adopt (§4.6). Preserve uncertainty when the evidence does not distinguish these readings. A diagram, prose account, or interactive representation may show the structure or proposal through its stated correspondence to the participants, crossings, direction, and qualifications. Use A.6.3.RT when the intended operation on this material depends on changing its representation language or reasoning medium. Use A.6.3.RT.OE:4 to construct a suitable expression and C.29 when the question needs a mathematical lens. The episteme is a `U.View` only after exact E.17.0 conformance obtains.

#### A.1.1:4.7 - Preserve the lightweight path

When one direct claim answers the task, state the participant, semantic-locality value, assignment or relation it concerns and the grounds for the answer. Failure of a required condition rules out that selection even when other facts remain open. An unresolved comparison can leave the selection open. What may the recipient do in either case ([§5.1](https://fpf.tools/A.1.1:5.1))?

Select and expose `BoundedModelUseStructure` only when the joint organization of independently governed model applicability, actual model use, fixed-content model-expression coherence, exact applied constraint claims, and the named frame changes the next engineering move. Keep each claim scope solely in its applicability occurrence unless a distinct applied constraint proposition refers to it.

If a crossing matters, open the separate A.22 cross-structure question only after its direct governor makes that exact crossing obtain between already identified endpoint structures; never add it to either endpoint identity.

Recognize an episteme as `U.View` only after exact E.17.0 conformance. Publish that already recognized view under E.24.PUB only when a declared audience and use need it.

