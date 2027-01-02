---
chunk_kind: "child"
pattern_id: "A.6.3.CR"
pattern_title: "ConservativeRetextualization: EntityOfConcern-Preserving Textual Re-Expression"
section_id: "A.6.3.CR:4"
section_title: "Solution — entityOfConcernRef-preserving textual re-expression under A.6.3"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.3.CR/A.6.3.CR__005_solution-entityofconcernref-preserving-textual-re-expression-under-a-6-3.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.3.CR — ConservativeRetextualization: EntityOfConcern-Preserving Textual Re-Expression"
  - "A.6.3.CR:4 — Solution — entityOfConcernRef-preserving textual re-expression under A.6.3"
line_start: 22617
line_end: 22792
dependencies:
  - "A.15"
  - "A.3.2.DE"
  - "A.6.2"
  - "A.6.3"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.4"
  - "A.7"
  - "B.5.2"
  - "C.40"
  - "E.10"
  - "E.10.D2"
  - "E.17"
  - "E.17.0"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "F.18"
  - "F.9"
keywords:
---

### A.6.3.CR:4 - Solution — entityOfConcernRef-preserving textual re-expression under `A.6.3`

#### A.6.3.CR:4.1 - Informal definition

> `ConservativeRetextualization` specializes A.6.3 viewing for textual re-expression about the same EntityOfConcern.
>
> It preserves the EntityOfConcern resolved by each side's `entityOfConcernRef` under that side's effective ReferenceScheme, keeps the transform effect-free, and allows only claim-preserving or explicitly loss-declared rewriting of already available content.
>
> It may change register, ordering, textual density, language, emphasis or local wording. Its receiving assertions remain subject to A.6.3 conservativity. Separately asserted Bridge, reliance, authorization, Work, evidence or decision claims need their own grounds.

Here, **entityOfConcernRef-preserving** means that resolved-entity equality, not identical reference spelling. Keep a material reference or scheme change explicit under `A.6.3:4.3`.

#### A.6.3.CR:4.1.b - Local working vocabulary

Use these local terms when distinguishing the source and rendering:
- **Source slice** = the already available pinned or otherwise reviewable textual content being restated.
- **Published slice** = the resulting textual rendering that remains under entityOfConcernRef-preserving discipline.
- **Ordinary case** = a reviewable same-entity rewrite where a short account keeps the source tether, omission notes, and neighboring-pattern conditions readable.
- **Case needing fuller review** = a case whose material preservation, correspondence or intended-use question requires more support than the short account supplies.

`sourceSlice` and `publishedSlice` are local review labels for the source textual slice and resulting textual rendering in one rewrite case. A `publishedSlice` remains a rendering label.

When one selected `U.Episteme` is made available, E.24.PUB identifies its audience and bounded-use declarations, the expression and carrier, and the obtaining `EpistemePublicationRelation`. When a reusable publication form is selected, establish that expression's conformance to its rules. Form-mediated expression and bearing claims use the same expression as witness. The slice label establishes neither a publication kind nor another episteme identity.

For example, a short restatement shared in a text file can identify the receiving episteme, audience, use, text and file without choosing a reusable form. If the receiving use requires a specified report form, the text must also satisfy that form's rules. The source tether, omission notes and conservative-rewrite conditions apply in both cases.

These local review labels follow the `E.17:5.1e` local-field rule.

#### A.6.3.CR:4.2 - Scope and exclusions

**In scope**
- entityOfConcernRef-preserving report rewrite;
- entityOfConcernRef-preserving summary;
- entityOfConcernRef-preserving translation between natural-language textual forms;
- declared filtering or foregrounding of already-present claims in textual form.
- correspondence-mediated textual synthesis in which every receiving claim is supported by the named sources and admitted correspondence claims.

**Out of scope**
- a difference between the EntityOfConcern values resolved by the source and receiving references, including a hidden change of EntityOfConcern (`A.6.4`);
- explanation-facing renderings whose main purpose is explanatory rendering rather than same-entity rewrite (`ExplanationFaithfulnessProfile`);
- a change of representation language or reasoning medium that makes a materially different operation possible, including aligning entries written in the same language for comparison (`RepresentationTransition`);
- comparison, abductive-prompt, ranking, recommendation, bridge-mediated, substitution, or action-selection work that introduces new claims rather than restating available ones.

#### A.6.3.CR:4.2.a - Reader guidance

Use this pattern when the EntityOfConcern stays fixed and textual restatement remains the primary move.
- If the main change is explanatory, apply ExplanationFaithfulnessProfile.
- If the intended operation depends on a change of representation language or reasoning medium, apply RepresentationTransition.
- If the EntityOfConcern changes, apply A.6.4.

#### A.6.3.CR:4.2.b - What the user checks first

When writing a new text, work back from the purpose to the distinctions the reader needs. Preserve a source qualification wherever dropping it could change the answer, and keep unresolved alternatives when their consequences differ. Put one source claim in the terms the reader uses in that work. Which action, relation or conclusion does the resulting sentence express? Match its participants, conditions and force to the source. Vary a participant or condition where possible. Include exceptions and limits. Try changes together where they depend on one another or only matter in combination. Under the conventions available to the reader, could the rewrite extend the claim or change what the reader may or must do or conclude? One case can expose a loss. For preservation, exclude such differences across the intended range. Where the answer changes, restore the source distinction in terms the reader can use. Once there is a candidate, use the following questions to check it. A commission to assess an existing rewrite can begin here.
1. Is the published result still about the same EntityOfConcern?
2. Does the reader need a clearer restatement, an explanation, or an expression in which a different operation becomes practical? When the last need calls for a change of representation language or reasoning medium, use A.6.3.RT.
3. Can the reader recover the qualifications and material omissions that affect this use, including a shift in emphasis that changes the apparent claim?
4. If several sources or correspondence claims contribute, can each receiving claim be traced to those sources and the rule that licenses it?
5. Is the source merely pointed at, was it actually used, are the rewritten claims recoverable from it, and is the result admissible for the intended use? For actual use, distinguish drafting, selection and verification. Trace the particular claim to the material available at that stage and look for what the writer or system did with it (§5.1.d).
6. If any answer is doubtful, is the problem a missing source or condition, a repairable preservation defect, or a changed claim needing another pattern?

**Could someone revise the method from your account?** Use the developer’s proposed replacement if there is one. To devise a trial change, trace a required result back to the operations that supply it. Which input, performer or means could change? Use the work instructions to find what else could supply that result and under which conditions. If no alternative is given, try changing what one operation accepts or returns and check what the other steps would need (§4.4.a). If a fact about the work is missing, look for it in the work records or consult the performer where possible. You may also seek a further proposal. Keep these contributions separate from what the text supplies. Try substituting the corresponding operation. If the scope for change is unclear, consult the development brief or ask the developer what must remain possible. If neither settles it, state which changes you can test and leave wider revision open. For a single replacement hold the other operations fixed. What does each account say about who can choose, what they can learn and when they have to decide? Try to describe a way of doing the work that fits the source but contradicts the rewrite. If you can, check where the rewrite has ruled out a possibility or assigned a choice to someone. Now try the reverse. An extra possibility can reveal a lost condition. Check the source for any other claims the rewrite adds.

Would the proposed change still work? Look for two ways of doing the work that fit the new wording and give the same current results but would respond differently to the change. Did the source distinguish them? If so, restore the deciding condition for a reader who needs it. If the source left the question open, preserve that uncertainty. A reader who needs just one workable change may still have an option that works throughout. To tell a developer which steps can stay, check each proposed replacement. Include a joint change if the developer can replace several steps together (§4.4.a).

For a report of past work, hold the reported result fixed. Could someone else have made the choice, supplied a correction or selected which attempts the performer saw? Check the account of the actual attempt before assigning credit. A rule can tell you who was supposed to make a choice. To establish who made it, use §4.5.c.

If omissions, softening, or filtering are admissible only because the published result is coarsened, tied to narrower admissible use, non-admissible for downstream use, and tied to source-bearing return, the case has crossed out of ordinary conservative retextualization even if the prose still looks like a summary. Use `A.6.3.CSC Controlled Semantic Coarsening` for that source-to-rendering relation.

Here, **source-bearing return** means returning to the source-bearing content. First identify any missing source or condition and repair and recheck a preservation defect within CR when the intended restatement can be restored.

A **changed-claim exit** applies when the attempted claim becomes explanation, representation shift, retargeting, gate, evidence, Work, assurance, or Bridge use: name that claim and use the pattern that defines, constrains, or tests it. Resolve the predicate or defining `ClaimGraph` only when the current claim or a named later use depends on that rule edition. A coarsened textual slice may need both source-bearing return and a changed-claim exit.

Only after these questions are answered does a fuller review record usually become worth writing.

#### A.6.3.CR:4.3 - Working-model first; explicit review record only when the case needs fuller review

Follow **E.14’s working-model-first discipline**: an ordinary report, summary, or translation keeps the source claims, preserved meaning and material omissions recoverable. When a changed claim needs another pattern, name that claim and its route. Put only the support needed for the current review or reliance question beneath that account.

**Ordinary case (default).** For everyday entityOfConcernRef-preserving rewrites, it is usually enough that the text or its surrounding publication keeps explicit:
- which source `U.Episteme` claims are being re-expressed;
- that the EntityOfConcern resolved by each side's `entityOfConcernRef` remains the same;
- whether the case is direct or correspondence-mediated when that is not obvious;
- what omissions or source-loss modes matter for the reader;
- any changed claim needing another pattern, when that question arises.

**Explicit review record (when fuller review is needed).** Include or inherit the fields needed to inspect the material preservation, correspondence, source-use or downstream-use question. Assurance, policy and cross-context cases often make such questions consequential. The record may inherit pattern ids and pinned metadata instead of restating them inline. Select only the applicable groups:
- transform relation (`patternSpecializationRef = A.6.3 specialization`, `relationFunctionClaimRef`, `sourcePublicationOrRecordForm`, `targetPublicationOrRecordForm`, `changeTargetRef`);
- preservation context (`entityOfConcernPolicy = preserve`, `boundedContextPolicy`, `viewpointPolicy`, `referenceSchemePolicy` for the episteme’s effective interpretation, `representationLanguagePolicy` for the language of expression, `groundingPolicy`, `referencePlanePolicy`);
- claim and publication discipline (`claimPolicy`, `claimScopePolicy`, `publicationScopePolicy`, `reliabilityTransportPolicy`, `pinningPolicy`, `provenancePolicy`, `lossProfile`);
- continuity and bridge discipline (`claimContinuityClass`, `microtheoryContinuityClass`, `onticContinuityClass`, `bridgeUseCondition` (when the interpretation depends on a correspondence between local meanings under F.9), `conservativityWitness`);
- downstream and admissibility discipline (`worldContactPolicy`, `evidencePolicy`, `gatePolicy`, `workCrossing`, `upstreamPatternLocator`, `downstreamPatternLocator`, `admissibleFaces`, `admissiblePublicationRenderings`, `compositionRule`, `reopenCondition`);
- naming and presentation discipline (`publicNamePolicy`).

Use the selected fields to expose the source claims, preserved meaning and conditions on which the receiving use depends.

In this description and in E.17.EFP, `bridgeRequirement` in an earlier edition points to what is now called `bridgeUseCondition`. Check the correspondence for the intended use under F.9.

#### A.6.3.CR:4.3.a - Ordinary admissibility defaults

Default admissibility for ordinary entityOfConcernRef-preserving textual cases:
- primary admissible faces are `PlainView` and `TechCard`;
- bounded report-only use is admissible when source pins, provenance, loss notes, and entityOfConcernRef-preserving conservativity remain visible;
- `InteropCard` use is admissible only when the governing publication-face source explicitly permits source-pinned, text-preserving export without added semantics;
- `AssuranceLane` or gate-bearing use is not default and requires governing publication-face policy plus source-pinned conservativity without hidden strengthening.

#### A.6.3.CR:4.4 - Direct and correspondence-mediated profiles

**Direct ConservativeRetextualization**
- The writer derives the receiving claims from one source episteme and the fixed configuration alone (A.6.3 §4.5). The two texts can express the same episteme. Selecting only some of the claims can also change the claim content and hence the episteme (C.2.1 §4.1).
- No `CorrespondenceModelRef` is needed.
- The short account identifies the source and any material loss or provenance condition.

**CorrespondenceConservativeRetextualization**
- The receiving text depends on several source epistemes or on relations between their claims about the same EntityOfConcern.
- Identify the sources and any relations their joint use requires. When a reference to their describing episteme is needed, local `CorrespondenceModelRef` designates that episteme under A.6.3:4.5, without introducing a U-kind.
- Every receiving assertion remains supported by the named sources and admitted correspondence claims, with the same EntityOfConcern and declared material loss.

Cross-language translation is not automatically direct. If the translation depends on declared correspondence, reference-scheme mediation, or bounded equivalence notes, it must be treated as correspondence-mediated.

#### A.6.3.CR:4.4.a - Recurring same-entity textual moves

Examples of textual moves that can preserve the same EntityOfConcern include:
- **Register shift** — a technical statement is rewritten into plainer engineer-manager prose without changing what is being said about the same entity.
- **Summary or filtered restatement** — a source note is shortened or focused on one declared slice, with omissions stated.
- **Cross-language restatement** — the same source claim is restated in another natural language while the same source tether and same-entity line remain explicit.
- **Correspondence-mediated textual synthesis** — one text combines supported claims through identified relations among the sources; any separate Bridge or substitution claim keeps its own conditions.

Each example remains under A.6.3 only while the same-entity and conservativity laws hold.

**Example of summarizing a selection rule.** A shop has a generator that decides whether to offer a drawing for each load and a checker that can reject its use with a particular batch of fittings. The shop accepts exactly those orders for which the generator offers the drawing and the checker approves it. Suppose orders specify a light or heavy load. The generator can tell the two loads apart. Only the checker can also tell whether the fittings have a standard or high rating. Here is the rule for one installation in C.40 §4.2.1.

> The generator offers the drawing for every light load and for no heavy load. The checker accepts either rating for a light load. For a heavy load it would accept high-rated fittings and reject standard ones.

For the full list of orders the shop accepts, “Light loads only, with either rating” gives the answer. Now a developer asks whether enabling the generator for heavy loads would suffice to add just the heavy orders with high-rated fittings. Under the rule in the source, the checker would admit exactly those additional orders. But a checker that rejects every heavy order would give the same list. So would one that accepts every heavy order. Enabling both loads would yield no new orders in one case and admit an unwanted combination in the other.

For the developer, write “The generator offers this drawing for all light loads and no heavy ones. The checker accepts both ratings for light loads. For heavy loads it would accept high-rated fittings only.” The conditional matters. The source gives the rule for an order the checker never sees in this installation. It supplies no record of the checker turning one down.

**Back to the rewrite.** If the source itself says only which orders go through, leave open where the restriction lies. To settle it, obtain the rule for each step or test the steps separately (C.40 §4.2.1). If both steps can be replaced, the developer can have the generator offer the drawing for both loads and install the stated rating test. That pair works wherever the old restriction lay. Preserve the old rules when the task is to find out which step can stay.

#### A.6.3.CR:4.5 - Shared conservative retextualization rule bundle

##### A.6.3.CR:4.5.a. - Preservation rule

A case under `ConservativeRetextualization` preserves the same resolved EntityOfConcern, the declared bounded context and support from the identified available source claims while changing wording, register, language, ordering, or density. Keep conditions on claim scope, publication scope, pins, provenance, grounding and ontic scaffold recoverable where they affect interpretation or intended use. State whether the case is `Direct` or `Correspondence` when that distinction is not already obvious.

##### A.6.3.CR:4.5.b. - Loss and reliability rule

State omissions, foregrounding and source-loss modes that affect interpretation or intended use. A reliability assessment may remain source-bounded or be explicitly downgraded; clearer prose alone does not warrant a higher assessment.

##### A.6.3.CR:4.5.c. - Authority and changed-claim boundary

A case reviewed under this pattern stays about the same entity and remains an episteme-to-episteme textual rewrite. It does not establish explanation faithfulness, an F.9 Bridge or bounded-use suitability, retargeting, current reliance, authorization, or actual receiving use. If the rewrite becomes explanatory, Bridge-bearing, gate-bearing, or world-facing, state the attempted claim and use the pattern that defines, constrains, or tests it.

Use F.9 for a semantic Bridge between two F.17 local senses or a proposed bounded use of that Bridge. Take a current reliance question to triggered A.10 or B.3 and authorization to the pattern that directly constrains the receiving act.

For an asserted occurrence, first recover the object or occurrence under its direct obtaining or admission rule, then cite the evidence on which the assertion relies. A dated Work claim needs A.13 and independent A.15.1 admission; add F.6 only for precise assignment-bound attribution. Do not create those records when their branches are not live.

##### A.6.3.CR:4.5.d. - Composition and reopen rule

For deterministic replay or composition, use A.6.3:4.7. To claim that a further normalization leaves the result unchanged, identify the first and next rewrite arrows, establish the same resulting episteme and the required composite equivalence, and supply a fixture or proof. Different rewrite orders may yield different results. Reopen the affected claims when a needed source, correspondence witness, provenance, publication-form condition or preservation basis is no longer recoverable. Revalidate them when such a dependency changes materially, even if it remains explicit; unaffected claims retain their grounds. E.17:5.1b–c supplies the applicable reopen conditions.

##### A.6.3.CR:4.5.e. - Correspondence and its receiving use

A correspondence claim used by the rewrite and a claim that the result suits a receiving use are separate. Apply §4.5.c to any Bridge, reliance, authorization or actual-occurrence claim needed by that use; the existence of correspondence alone settles none of them.

##### A.6.3.CR:4.5.f. - Local conservativity witness for borderline textual cases

For borderline textual rewrites, the user treats the case as conservative only while each point below remains visibly preserved or its loss is declared and admissible for the stated use. A missing basis or repairable defect follows the repair route in §4.2.b; a changed claim or use follows the pattern that defines, constrains, or tests it.
- **Modality and force.** A rewrite may not silently turn possibility, uncertainty, permission, obligation, recommendation, decision status, bounded scope, temporal window, or hypothesis language into a wider commitment.
- **Caveats and qualifications.** A rewrite may not quietly remove conditions, exception notes, uncertainty markers, or temporal qualifiers that still matter for interpreting the same source.
- **Reliability assessment.** Cleaner prose, better ordering, or manager-facing polish may not silently raise confidence, warrant claim, or readiness for action.
- **Bridge and receiving-use boundary.** Same-entity textual fluency may not establish a semantic Bridge between local senses, bounded-use suitability, current reliance, authorization, or a comparative-review occurrence. Open only the F.9, A.10 or B.3, authorization, or occurrence branch that the later use needs; recover an asserted occurrence under its direct obtaining or admission rule.
- **Alternative preservation.** Keep the alternatives that affect the reader’s question. A report can omit alternatives immaterial to its use. Declaring an omission cannot establish that one of several possible explanations is correct.

This witness is local to `ConservativeRetextualization`. It does not replace the broader conservativity invariants of `A.6.3`; it makes them inspectable for textual rewrites where fluent prose can otherwise hide strengthening.

