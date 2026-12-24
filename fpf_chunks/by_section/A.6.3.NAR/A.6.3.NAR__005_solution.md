---
chunk_kind: "child"
pattern_id: "A.6.3.NAR"
pattern_title: "Structure-to-Narrative Rendering"
section_id: "A.6.3.NAR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.3.NAR/A.6.3.NAR__005_solution.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "A.6.3.NAR — Structure-to-Narrative Rendering"
  - "A.6.3.NAR:4 — Solution"
line_start: 21691
line_end: 21920
dependencies:
  - "A.10"
  - "A.22.CGUS"
  - "A.6.3"
  - "A.6.3.CR"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.4"
  - "B.3"
  - "C.2.8"
  - "C.29"
  - "C.33"
  - "C.34"
  - "C.35"
  - "D.1"
  - "D.5"
  - "E.11"
  - "E.17"
  - "E.17.0"
  - "E.17.AUD"
  - "E.17.EFP"
  - "E.24.PUB"
  - "E.6"
  - "F.19"
  - "G.11"
  - "G.2"
keywords:
---

### A.6.3.NAR:4 - Solution

Build the account from the reader’s question. To assess or repair an existing account, follow the same questions with the text and its sources side by side. Keep what works. Use the answers as a short narrative note only where readers need them to use the account or avoid a likely misreading.

| What to decide | How to develop or check the account |
| --- | --- |
| Reader or listener and use | What should they understand, reconstruct, predict, discuss or do? |
| Source material and selected structures | Locate the claims. Which relations must readers recover, and why? Give the time perspective or mediation when it affects order or reliance. |
| Ordering and connections | Will you follow events, causes, discovery, learning, tension, a traversal or another order (§4.3)? Which links come from the source? Which ones will you add to explain it? |
| Telling | Write from the problem through the selected structure to the conclusion. Track the reasoning (C.39:4.3.5), signal changes where needed (§4.3.1) and apply F.19 to technical prose. |
| Preservation and loss | Compare with the source. What can readers still recover? What did you foreground, rearrange, defer, omit or weaken? Which additions lack support? |
| Use and return | What can readers do on those grounds? Where should they return for an omitted relation or a changed question? Identify the method for any stronger claim. Apply F.19:4 in full to a proposed exclusion. |

#### A.6.3.NAR:4.0.1 - Exact construction branch

Open this branch when the identified receiving use depends on exact claim identity and preservation, under §1. Citation, distribution or generated status is a cue to examine that need, not a requirement by itself. Apply E.24.PUB separately when a publication occurrence, form, carrier, audience or bounded publication use matters.

Then establish the A.6.3 construction `n : X -> Y`:

1. identify source episteme `X` and receiving narrative episteme `Y` independently under C.2.1 by claim content, EntityOfConcern, and effective interpretation rules (`ReferenceScheme`);
2. require the same EntityOfConcern; a narrative about another concern requires A.6.4;
3. state how claims in `X` and any named additional source epistemes construct the sequential claim content of `Y`;
4. state the endpoint scheme relation, ordering rule, preserved and foregrounded content, admitted loss, prohibited strengthening, applicability, and return; and
5. cite every correspondence relation on which the construction depends and test it under its direct predicate.

Recover `X` as the source episteme whose claim content and EntityOfConcern supply the narrative source, and recover `Y` as the receiving narrative episteme. Treat input models and publications according to their source claims and keep forms and carriers in their direct roles. If the receiving item lacks recoverable claim content, an EntityOfConcern, or an effective reference scheme, keep it as candidate prose or a carrier and stop before asserting exact NAR.

When the exact branch is needed, use this fuller local record if the receiving use needs this form; otherwise retain the required construction information in the account already being used:

```text
StructureToNarrativeRenderingCase:
  sourceEpistemeRef: X
  receivingNarrativeEpistemeRef: Y
  viewingConstructionRefOrStatement: n : X -> Y
  additionalSourceEpistemeRefs?:
  exactCorrespondenceRelationRefs?:
  selectedSourceStructureRefs:
  sourceStructureSelectionRationale:
  sourceTemporalPosture?:
  renderingMediationMode?: direct-source-claims | architecture-mediated | mixed
  architectureMediationEpistemeRef?:
  sourceStructureDefinitionClaimEpistemeRefs?:
  sourceStructureConstraintClaimEpistemeRefs?:
  narrativeConstructionWorkRef?:
  narratingOrRenderingSystemRef?: U.EntityRef resolving to an admitted U.System
  narratingOrRenderingSystemRoleKindRef?: U.KindRef resolving to one local system-role kind
  narratingOrRenderingSystemRoleAssignmentRef?: U.RelationRef constrained to U.SystemRoleAssignment
  // For several commissioned contributions, group the relevant Work, performers and any relied-on assignments for each.
  readerOrListenerSystemRefs[]?: U.EntityRef values resolving to admitted systems
  readerOrListenerSystemRoleKindRefs[]?: U.KindRef values resolving to local system-role kinds
  readerOrListenerSystemRoleAssignmentRefs[]?: U.RelationRef values constrained to U.SystemRoleAssignment
  readerInterestOrUseHypothesis?:
  intendedReaderOrListenerUse:
  orderingRationaleOrTraversalRule:
  preservedStructure:
  foregroundedStructure:
  coarsenedOrLostStructure:
  unsupportedStrengtheningBlocked:
  epiplexityOrStructuralInformationRef?:
  recoverabilityClassOrSourceBasisReturnCondition:
  eventModelSupport?:
  engagementOrMotivationClaim?:
  admissibleUse:
  nonAdmissibleDownstreamUse?:
  strongerClaimQuestionsAndActions[]?:
```

`selectedSourceStructureRefs` identifies the selected structures. A PatternID mentioned in `sourceStructureSelectionRationale` or surrounding prose only locates the content used to recognize or test them; it is not another structure reference. Include `sourceStructureDefinitionClaimEpistemeRefs` or `sourceStructureConstraintClaimEpistemeRefs` only when the identity of one or more definition or constraint claims changes reconstruction, comparison, dispute, or reliance. Both lists may be present and each resolves only to claim-bearing C.2.1 epistemes of the named kind.

Resolve `X` and `Y` to their C.2.1 identities. This record describes the construction alone. For production history, use the Work and performer entries for each contribution (§4.3.1). Identify joint Work where the history supports it. For each claimed Work recover its performers’ A.13 grounds, admit the occurrence under A.15.1 and use F.6 for any attribution tied to an assignment.

Include `readerInterestOrUseHypothesis` only when an assumption about the reader affects selection or ordering; retain it as a hypothesis. Include each optional System, system-role-kind, or assignment reference only when its referent and direct claim obtain independently.

Connect source epistemes, parameters, methods, tools, and `Y` through direct relations or A.6.1 bindings. If the Work first constitutes `Y` and that inception claim matters, use A.15.PROD to test that separate local claim.

`epiplexityOrStructuralInformationRef?` refers to a qualified `C.2.8` comparison or estimate when the narrative use depends on structural amount. Identify the receiving narrative episteme, its expression, the observer and relevant preparation, access and budget. A formal epiplexity or other mathematical estimate uses the `C.29` model-to-characteristic correspondence; a domain estimate retains its scale and evaluation conditions. The field remains optional for the ordinary narrative and note.

`nonAdmissibleDownstreamUse?`, also named `groundedNonAdmissibleDownstreamUse?`, is one optional explanatory field governed by F.19:4's plausible-reader test.

Publication remains separate. E.24.PUB identifies any occurrence that makes selected episteme `Y` available to an audience and bounded use through one independently identified expression and the state or realization of its independently identified carrier. Any selected reusable publication form constrains that expression separately. C.2.1 identifies `Y`, A.6.3 governs the construction `n`, and E.17.0 independently decides whether `Y` has `U.View` membership.

Use this optional unfolding block when an independently identified selected structure must be carried into a reader-facing sequence with explicit loss and return:

```text
NarrativeUnfoldingStructureBlock:
  sourceEpistemeRef: X
  structureBeingRenderedRef:
  unfoldingStructureBeingRenderedRef?:
  narrativeOrderingStructureRef:
  readerActSequenceHypothesis?:
  receivingNarrativeEpistemeRef: Y
  preservedStructure:
  lostOrCoarsenedStructure:
  narrativeStructureUseReturnCondition: return to source episteme X, then through its designation relations to the selected source structure when an omitted branch or exact order matters; apply the relevant pattern for any stronger claim
  blockedOverread?: optional explanatory guard under F.19:4's plausible-reader test
```

`structureBeingRenderedRef`, `narrativeOrderingStructureRef`, and any receiving narrative episteme occupy different positions. Use `unfoldingStructureBeingRenderedRef` only when the source structure is itself a constraint-governed unfolding structure. Apply A.22.CGUS identity and membership tests to the source or narrative-ordering structure whose CGUS membership is claimed. The block records references to those structures; ordinary NAR does not require such a qualification. `returnCondition` names the same value as `narrativeStructureUseReturnCondition`, not a second return rule.

#### A.6.3.NAR:4.1 - Ordinary and reliance-facing cases

An internal explanation, teaching example, orientation narrative, or early team account normally closes with the narrative and its source comparison. A compact note is useful when it makes their relation inspectable.

Move progressively. Add temporal posture, event-model support, mediation, viewpoint, engagement, or worker history only when each distinction changes the use or blocks a likely error. Open the exact construction branch only at its declared trigger. A reliance-facing case then carries forward the ordinary narrative and its source comparison, adding only the exact account required by the receiving use.

#### A.6.3.NAR:4.2 - Exact same-EntityOfConcern and correspondence-mediated profiles

This subsection applies only after the exact branch is open. Exact NAR is same-EntityOfConcern: `X` and `Y` designate the same concern even when their effective reference schemes differ. Similar content or a declared correspondence does not relax this rule. If the receiving narrative concerns another entity, use A.6.4 and state the retargeting relation there.

Use the **direct-source-claims** profile when `n` constructs `Y` from claims in `X` and fixed configuration. A situation, event stream, domain model, proof-dependency field, evidence set, fictional canon, or source pack can contribute only through claims in `X` or through named additional source epistemes and relation occurrences. The raw object, graph, set, or pack is not the source endpoint.

Use the **correspondence-mediated** profile when `n` depends on relations among `X`, additional source epistemes or their designated structures. Recover each needed relation under its defining predicate and identify the source assertion used by the construction. That assertion may remain within a broader source episteme; a separate relation-description episteme is needed only when the use depends on it. C.34 applies only when its correspondence test fits the architecture use.

##### A.6.3.NAR:4.2.1 - Direct and architecture-mediated routes

In the direct route, the source episteme states or designates the source situation, event structure, proof dependencies, canon claims, or source-pack claims that `n` orders. Viewpoint discipline may help, but `X`, `Y`, and `n` remain the central objects.

In the architecture-mediated route, one architecture-description, architecture-view, decision, candidate-structure, or telemetry episteme participates as `X` or as a named additional source episteme. Independently recover any selected A.22 structures, world-side holons, decisions, relations, or telemetry occurrences that its claims designate. The return chain is `Y` to source episteme(s), then through their designation relations to structures or occurrences when those are current.

Keep every selection, coarsening, abstraction, omission, ordering, and correspondence explicit by using the applicable `C.32.*`, C.33, C.34, architecture-description, or decision test. NAR defines only `n`'s source-to-narrative construction, preservation, loss, and return boundary.

In either route, identify temporal posture when it affects interpretation. A historical reconstruction, live commentary, prospective project narrative and fictional continuation have different source claims, uncertainty and ordering conditions. A dated narrative-construction Work claim remains separately governed by A.13 and A.15.1, with F.6 only for precise assignment-bound attribution.

**When a change of subject sounds like a change of date**, ask whose activity each clause follows. You can describe a creator in operation and a product in the making at the very same instant (A.1.STM). Mark the new subject where carrying on with the old one would change the inference. A time expression can locate both activities yet leave that shift invisible. On returning, restore the premise that the reader needs from the earlier account (C.39:4.3.5).

#### A.6.3.NAR:4.3 - Ordering rationale

The ordering rationale is the structure-to-sequence rule.

Common ordering rationales:

| Ordering rationale | Use when |
| --- | --- |
| Event order | The selected source structure is a sequence of happenings or state changes. For planning, distinguish required order, possible overlap and open choices (§4.3.1). |
| Causal order | The selected source claims describe causal links whose order matters to understanding a mechanism, dependency, intervention, or consequence. |
| Discovery order | The narrative teaches how a claim, design, or explanation was found. |
| Didactic order | The source material is reordered so a learner can build prerequisites and reconstruct the selected source structures later. |
| Tension order | The narrative preserves conflicts, trade-offs, obstacles, failed attempts, or unresolved alternatives. |
| Traversal rule | The source material presents a graph, architecture, relation set, or option field and the narrative follows a declared path through it. |

If the source material only changes carrier form, file format, export layout, OCR extraction, or byte order, this pattern is not open. Carrier serialization alone is not narrative rendering.

##### A.6.3.NAR:4.3.1 - Show where the reader needs to change what they follow

Start with [Tracking structural coordinates in reasoning](https://fpf.tools/C.39:4.3.5). Recover the reasoning before choosing the order of presentation. What might the reader carry over that no longer applies? Mark the shift before the first affected operation or inference and show where the new reading ends. Look back for an earlier step that could erase a needed distinction. Show what to keep there. On changing branches, check which assumptions to restore. A new relation between the same participants may need new evidence. For another telling, record or image, [compare what each lets you reconstruct](https://fpf.tools/A.6.3.RT.OE:4.3.1). A cue can draw attention to a fact. A missing observation calls for a source.

**Which earlier result do I need here? What connects it to this question? Where else will I need it?** Ask this even in a note to yourself. For example, you may be following a component through an assembly, an effect through a network or a premise through an argument. Even within a sentence, mark a change of question a reader might miss. When a sentence supplies a useful fact and invites you to follow another relation, keep the fact and try omitting just the turn. Where would you miss it?

**Work back from the choice, conclusion or method you want the reader to recover.** Try connecting the same statements differently. Could the result refer to another part, another date or another alternative? Would you arrive at a different conclusion or reach the same conclusion by a different route? If the route matters, show which operation makes the difference. Look for what settles that difference. It may be the identity of an object across two accounts, a correspondence between different objects, a rule for combining effects or a fact still to be obtained. If the work permits several alternatives, show who can choose among them.

**Follow the connection in use.** If this result changed, which other answers could change? At each use, what follows here and how can the reader tell? A shared premise can settle one question and leave another waiting for a second premise. For several open questions use C.39.QR:4.6.

**Who chose the route?** What had each participant seen before writing, generating or reading this account? Who set the rule for selecting and ordering the material, who applied it and who used the result? Could someone else have made the choice and left the same words? Look where the histories differ (A.15:4).

| What the reader has to do | What to make recoverable at the transition |
| --- | --- |
| Move from a whole to a part and back | Which part contributes what, how the contributions interact and what justifies the claim about the whole. Following an effect to a neighbour may take you outside that whole. |
| Compare two models | Which question they share, how to read the answers in the same terms and what each specifies. For refinement, show a way to satisfy the revised model and why every way of satisfying it preserves the earlier assertions. For strict refinement, identify an answer the earlier model allowed and the revision excludes (B.5.MR:4.2). |
| Use a case to illustrate a general account | Signal the turn into the example. Show what plays each relevant role, what the application needs from this case and what to establish afresh in another (E.7:4.1). |
| Extend a conclusion to the requested range | What the question covers, which cases or contributions the argument reaches and what justifies the extension. A new case can be within the method's scope while still missing from the investigation. |
| Follow an unfolding structure | Which continuations are available, what makes each possible, who can choose and what they will know in time. If you show the reader information from several participants, can the one who acts make that choice without seeing what only the others know? Use A.22.CGUS:4.1 to distinguish one course of events from the choices open before it occurred. |
| Change from finding a cause to supporting a claim or choosing a means | A cause helps explain how something happened. Evidence bears on what to believe. A purpose helps compare possible ways to achieve it. For “why?”, make clear which of these questions the next passage answers. |

**What order does the work impose?** When you read “first” or “then”, try reversing the operations. What would prevent that? An order agreed by the participants can apply even when neither operation needs a result from the other (B.1.5:4.2). Check what the agreement covers. If you are reporting what happened, distinguish the order on that occasion from any restriction on doing the work another way.

When one operation needs a result from another, locate the dependency within each operation. When does the result become available to the recipient? If it arrives late, which parts of the work can still begin? Which have to wait, and at what point? Trace each use separately when several activities need the result. Could the result reach the recipient while the operation that produces it is still under way? Tell the reader what has to be available by which point. When work recurs, distinguish successive occurrences.

Name the points you are comparing (C.29.PO:4.1–4.2). For example, take “A before B” to mean that A has to finish before B starts. A feasible schedule where B starts while A is still under way rules that out. The same schedule also rules out having to finish B before starting A. It leaves open whether either operation could run entirely before the other.

Show how to finish under the arrangements you offer. One argument can cover many schedules. For example, bound simultaneous demand on each resource and show that each required result reaches its user in time and remains available and valid at every dependent step. Check that the same allocation satisfies all those bounds. To offer overlap, compare what the operations need together with what is available throughout the proposed overlap. Look for a resource either operation might occupy exclusively (B.1.5:4.2, A.22.CGUS:4.1.1).

**Choose the signal from the possible misreading.** In a transition the reader uses one result to reason about something else, or considers the same subject in a different way. A marker is a cue in the expression. For example, “Next we examine” can order the account. “Only after” can restrict the work. A repeated name, a shared heading or a reference in a diagram can identify what a later conclusion concerns. Put the cue where the reader needs it, including in an extract that circulates alone. Where a sentence already carries the relation unambiguously, keep it. If readers must repeatedly reconstruct several connections, let them see the diagram or table while reading, and show how to match its entries to the text (A.6.3.RT.OE:4.3).

**Example of an order the prose can accidentally impose.** An analyst checks survey estimates against the data. A custodian checks permission to release those data. Compare two accounts of the same prerequisite for publishing estimates with data.

> Before publication with the data, obtain both approvals. Have the analyst check the estimates. Then have the custodian check permission.

A reader can take “then” to mean the custodian has to wait. Suppose the publication agreement leaves the order open. The report identifies the data for both checks. Each reviewer has access from the outset and neither needs a result from the other. Both have enough time for either order. To decide about overlap, find what each needs while working. Suppose both reviewers are available together and can use separate authorized copies with all other means available. Now the account can offer all three choices.

> Before publication with the data, obtain both approvals. The analyst checks the estimates and the custodian checks permission. The checks can overlap or run in either order. We explain the estimate check first.

Change just the access arrangement. Suppose one terminal must be occupied throughout either check and admits only one user at a time. Either order still works. Now write “Use the terminal for one check at a time, in either order.” The precedence question and the joint use of a resource call for different operations.

Return to separate access. This time the report omits the file list. Only the analyst can identify the files used. The analyst can send the list before checking the arithmetic. Which part of the permission check has to wait? If the check begins by opening the listed files, write “The custodian needs the list to start checking permissions. The checks can overlap if the list reaches the custodian while the analyst still has arithmetic to check.”

Suppose instead that the custodian can already check the terms of the survey agreement. The list first matters when the custodian matches the files to the agreement. Now write “The custodian can check the agreement right away. To approve release, the custodian also needs to confirm that the agreement covers every file on the analyst’s list.” Requiring the list at the start would exclude work the custodian could do while the analyst prepares it.

Now change the data for one estimate. Which calculations used the changed values? Which approvals cover the corrected release? The first question concerns dependence, the second the scope of an approval. Trace each calculation to the version of its inputs and each approval to the combination of report and data it covers. If each reviewer knows only their own decision, how can the publisher get both in time and match them to that combination?

**Return to the general operation.** Which order did you observe? Which orders does the agreement allow? Which can the participants carry out? For each handover, identify when the result can reach the recipient and whether it is available and valid each time an activity needs it. Check what the activities need simultaneously. When a choice uses several results, show how the participant can tell they apply together. Place each restriction where it affects the choice.

**Can the reader revise the order?** If a restriction can change separately, keep its grounds even when it follows from the others. Listing all the old possibilities can still hide a reason.

For example, replace the earlier agreement with either of two others governing three distinct milestones. Both require the analyst’s approval before the custodian’s and the custodian’s before publication. Only the second has a separate clause requiring the analyst’s approval for publication. The sole order under either is analyst, custodian, publication. Now withdraw just the rule that the analyst must approve before the custodian. Would the agreement now permit publication to follow the custodian’s approval while the analyst is still working? Under the first, yes. Under the second, the separate clause still applies.

**Back to the general case.** Try an order newly in question. Which requirements would have ruled it out? Which still apply? Look for a reason even where another once sufficed. To prepare for several possible withdrawals, use C.29.1 §4.4.2. Check physical feasibility separately.

**What has the order already told me?** Stop where you would have to decide what to examine. Cover the conclusion. When the account puts two facts side by side, could you have picked that pair with what you knew then? Keep that knowledge fixed and vary what happened later. If the opening changes with the outcome, it can explain a known result. To show how to find it, recover what prompted the comparison, how to choose its terms and what to do if the comparison comes out differently.

**Test the telling.** Vary the order while preserving what each participant could know. Can the reader still tell who can choose what? Keep the order and change one relation. Reveal the change when it becomes available. Can the reader revise just the affected conclusions? To observe discovery, give the reader a first attempt with ordinary access to the facts before singling out the relevant ones. If that selection is essential to finish in time, keep it for the work and assess the choice it leaves open (C.44:4.6).

#### A.6.3.NAR:4.4 - Event model, viewpoint, and agency

If the narrative asks readers to understand events, actions, mechanisms, or change, state enough event-model support to preserve the relevant happening or mechanism type, participants, causal or dependency links, update points, and what the reader is expected to predict or revise.

If viewpoint, narrator, focalized object, protagonist, or agency choices affect understanding, keep their detailed vocabulary in the narrative domain. In FPF Core the reusable check is: which selected source structure does the viewpoint foreground, hide, or weaken for this declared use? Invoke another FPF pattern only for a specific stronger claim that pattern defines.

#### A.6.3.NAR:4.5 - Engagement, ethics, and assurance boundary

Engagement is a use claim. When engagement or motivation matters, state the intended effect, the source structure that may not be distorted for that effect, the affected reader or decision context, and the return condition. Use F.19:4's plausible-reader test for any optional explanatory guard.

Use `D.1` for ethical value-frame entry, `D.2` through `D.4` for affected parties, conflicting claims and decision use, `D.5` for bias, effects on affected parties, or ethical assurance, `A.10` for evidence, and `B.3` for assurance. Apply only the patterns needed by the current claim.

#### A.6.3.NAR:4.6 - Reopen, lower, and return rule

An ordinary narrative remains fit while its source material, selected structures, reader use, ordering/connective account, loss statement, and return still match the actual use. An exact case additionally depends on the current identities of `X` and `Y`, the construction `n`, its source relations, and every qualification used by the receiving claim. Repair the smallest affected account and its dependent claims.

| Trigger | Required move |
| --- | --- |
| Source material or selected structures change | Compare the narrative with the changed source. Retain it when the change leaves its selected structures, claims and supported use unchanged; otherwise repair the affected ordering, preservation, loss, unsupported additions or return, and restrict only uses no longer supported. |
| An exact discriminator of `X`, `Y`, an additional source episteme, or a depended-on relation changes | Reidentify only the changed object; restate the affected part of `n`, preservation, loss, and return. Use C.33 only for architecture-relevant captured/lost structure and G.2 only for its SoTA harvesting/synthesis claims. |
| Intended reader or listener use becomes stronger, broader, or more reliance-facing | Reassess the narrative for the changed use and retain any already supported use. Open the exact branch only if the changed receiver now makes claim identity material, and add only the identity, source-chain, evidence, assurance, ethics, publication, or policy account that receiver requires; otherwise revise the ordinary account only as needed. |
| Ordering rationale or connective account changes | Reopen the ordering and visible-loss account. Use RT as well when the receiving operation still depends on changing the representation language or reasoning medium after the ordering is settled; use CSC when a narrower-use coarsened episteme is primary. |
| Source material is missing, stale, or unreachable, or a stronger claim still lacks its claim-specific result | Identify and restrict the uses that depend on the missing, stale or unreachable source or absent claim-specific result. Restore source access or obtain the needed result when the receiving task requires it; preserve already supported uses. Use G.11 when currentness or freshness is the live defect. |
| Generated output, source-pack plan, schema, or admission result changes | Use C.35 for admission of an affected generated result to architecture use and G.2 for its SoTA harvesting/synthesis claims; reopen NAR only for the affected source-to-narrative relation, loss, and return. |
| Domain narrative vocabulary or relevant narrative, NLG, or cognitive SoTA changes a relied-on field | Refresh that domain basis and replay the affected use; do not enlarge Core vocabulary merely to mirror the domain source. |
| Downstream use requires evidence, assurance, ethics, publication, policy, decision, or work authority that NAR does not supply | Keep NAR as the narrative construction account and state the stronger claim under `A.10`, `B.3`, `D.1`–`D.5`, `E.24.PUB`, or the pattern that defines the needed decision or Work relation. |
| A correspondence or preservation claim weakens | Use C.34 for the correspondence that remains only when the receiving architecture use is within its scope, and C.33 for captured/lost architecture-relevant structures. Revisit a depended-on `C.2.8` structural comparison and its domain evaluation when the weakened claim changes what counts as correct recovery. Lower uses that required stronger sameness. |
| Observer preparation, access, assistance or budget changes for a relied-on structural-amount claim | Reopen that `C.2.8` comparison under the changed conditions. Revise the narrative when the changed recovery no longer supports its stated reader use. |

