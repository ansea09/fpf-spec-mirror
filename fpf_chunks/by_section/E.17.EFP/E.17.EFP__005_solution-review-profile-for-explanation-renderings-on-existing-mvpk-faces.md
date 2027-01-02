---
chunk_kind: "child"
pattern_id: "E.17.EFP"
pattern_title: "ExplanationFaithfulnessProfile — explanation-use discipline over existing MVPK faces"
section_id: "E.17.EFP:4"
section_title: "Solution — review profile for explanation renderings on existing MVPK faces"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.EFP/E.17.EFP__005_solution-review-profile-for-explanation-renderings-on-existing-mvpk-faces.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.17.EFP — ExplanationFaithfulnessProfile — explanation-use discipline over existing MVPK faces"
  - "E.17.EFP:4 — Solution — review profile for explanation renderings on existing MVPK faces"
line_start: 137068
line_end: 137335
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.4"
  - "A.2.8"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.20"
  - "A.21"
  - "A.6.3.CR"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.4"
  - "A.6.B"
  - "A.7"
  - "B.3"
  - "B.5.2"
  - "C.2.8"
  - "C.28"
  - "E.10.D2"
  - "E.17"
  - "E.17.0"
  - "E.17.ID.CR"
  - "F.18"
  - "F.9"
keywords:
---

### E.17.EFP:4 - Solution — review profile for explanation renderings on existing MVPK faces

#### E.17.EFP:4.1 - Informal definition

> `ExplanationFaithfulnessProfile` is a review profile for the explanation use of publication expressions or representations of exact claim-bearing epistemes on existing MVPK faces. E.17 supplies face discipline. E.17.0 supplies viewpoint/view conformance only when `U.View` membership is material.
>
> It does not create a new face family, episteme, or source relation. C.2.1 first identifies the exact episteme expressed by the text. E.24.PUB identifies the expression used here and any selected form conformance, while A.6.3.RT governs a claimed representation transition. When claim content changes, the applicable source-to-target pattern defines the relation and its obtaining test. EFP then states the bounded explanation use of that already identified expression.

#### E.17.EFP:4.1.a - Profile, episteme, and published-expression distinction

`ExplanationFaithfulnessProfile` is a **review profile**. Its cases concern passive publication expressions or representations of an exact `U.Episteme`.

Identify the episteme through its claim content, exact concern and effective scheme. Test the expression's sufficiency for the declared use. Then classify that explanation use. Partial expression can preserve the source identity. Missing needed content blocks that use, while a changed target needs a C.2.1 identity and an independently obtaining source-to-target relation. An EFP class supplies none of these prerequisites.

**Does the explanation still let readers find the question?** They may need only the conclusion or a way to locate its grounds. If readers are to learn to spot the need for comparison, keep any alternatives the job gives them and start before a hint discloses the need. If they must find the alternatives too, start before anyone names them. With what they could then see in their own work, could they recognise what to compare and why? A summary can accurately report a comparison while leaving out how to discover it. Keep the use it supports. For the missing step, try returning to the source [before that choice](https://fpf.tools/E.8:4.2.1.1). Could the reader recover that reasoning from the source? If you add a step yourself, check which claims and connections the source actually warrants (§4.3).

#### E.17.EFP:4.1.b - How to read this profile

This profile does not decide whether a claim is true or which claim-bearing object exists. It starts after C.2.1 identity and any required source-to-target relation are recoverable, then qualifies the explanation use of one publication expression or representation.

- `Faithfulness` names the review question for that explanation use, not a pass verdict or an episteme-identity rule.
- Class names are bounded-use labels for an expression or representation, not merit labels and not source-to-target relations.
- Use E.17 for reusable face rules and E.24.PUB for exact expression, form conformance, carrier bearing and publication availability.
- A changed assertion, concern or effective scheme reopens episteme identity even when the prose remains explanatory, didactic, reconstructive or speculative. Selecting only enough source content for a bounded use does not itself assert a changed ClaimGraph.
- A causal or counterfactual addition requires a separately identified target and grounds for that claim. C.28 governs causal support; B.5.2 supplies a new explanatory hypothesis when that is the work needed.

#### E.17.EFP:4.1.c - Local working vocabulary

The following terms apply to this review.

- **Source episteme and publication occurrence** = the exact source `U.Episteme` edition and, when material, the exact E.24.PUB `EpistemePublicationRelation` occurrence through which it is available. Neither is an expression, MVPK face, reusable form, carrier, or arbitrary physical item.
- **Current claim-bearing episteme** = the exact source or target edition identified by ClaimGraph, EntityOfConcern and effective ReferenceScheme. The published expression may express a sufficient part of that edition for the declared use. A target's claimed source-to-target relation must obtain under its direct pattern.
- **Published explanation expression** = one independently identified sign construction that expresses enough of the current claim-bearing episteme for the bounded explanation use. Identify its expression domain and equality rule under E.24.PUB when comparing what was supplied. It follows the reusable rules of the selected MVPK face. Those rules are not the filled text and do not acquire its explanation-use class.
- **Class assignment** = the explanation-use class assigned to that published expression on that face for the use under review.
- **Bundle-local class difference** = a case where two expressions in one bundle carry different bounded explanation uses.

These are review aids, not new kinds or relation types. EFP neither creates the current episteme nor substitutes for C.2.1, E.24.PUB, A.6.3, B.5.2, or another direct source-to-target pattern.

#### E.17.EFP:4.2 - Core profile fields

Perform the ontic first screen once without copying its result into a metadata record for every note. Most published expressions whose identity branch is already recoverable need only the compact explanation-use note:

| Core field | Question |
| --- | --- |
| `explanationClass` | Which local profile value is assigned for this use of the rendering? |
| source reference | Which exact source or related target edition, identified by claims, concern and effective scheme, does the text express sufficiently for this use? Which locator reopens that decision and any material omissions? Which E.24.PUB occurrence matters only when availability is load-bearing? |
| bounded explanation-reader use | What can the explanation reader do with this explanation now: understand, navigate, inspect, teach, or prepare review? |
| blocked downstream use | What wider claim or effect is not carried by the explanation? |
| reopen or boundary condition | What source change, dispute, use escalation, missing source relation, or neighboring-pattern boundary condition ends this profile use? |

The fuller field vocabulary below opens only when ambiguity or load-bearing use is present: different explanation classes for expressions constructed under the selected faces, source linkage dispute, connective reconstruction, reader-fit dispute, interaction or statefulness, derivative rendering, cross-context reuse, cited reliance, work or reliance, evidence, gate, engineering justification, bridge, or coarsening boundary.

- `faceRuleRef = E.17` and `viewpointConformanceRuleRef = E.17.0`;
- `sourcePublicationOrRecordForm`;
- `targetPublicationOrRecordForm`;
- `changeTargetRef`;
- `entityOfConcernPolicy = preserve` for explanation renderings over the same underlying source `U.Episteme` edition;
- `boundedContextPolicy`;
- `viewpointPolicy`;
- `referenceSchemePolicy`;
- `representationLanguagePolicy` identifies what the rendering must preserve or may change about the language used for its expression. An episteme-specific convention for interpreting a value belongs with `referenceSchemePolicy` when it affects the claim.
- `groundingPolicy`;
- `referencePlanePolicy`;
- `claimPolicy`;
- `claimScopePolicy`;
- `publicationScopePolicy`;
- `reliabilityTransportPolicy`;
- `pinningPolicy`;
- `provenancePolicy`;
- `lossProfile`;
- `claimContinuityClass`;
- `microtheoryContinuityClass`;
- `onticContinuityClass`;
- `bridgeUseCondition` (formerly `bridgeRequirement`, used when the explanation relies on a correspondence between source and receiving meanings under F.9);
- `worldContactPolicy`;
- `evidencePolicy`;
- `gatePolicy`;
- `workCrossing`;
- `sourceRelationRuleRef?`, `upstreamAuthoritySourceRef?`, `downstreamUseRuleRef?`, and `downstreamAuthoritySourceRef?`;
- `boundedFaces`;
- `publication-face kind value` when `publication face/form` or `interop publication form` discipline is present;
- `publicNamePolicy`;
- `explanationSourceRelationClass` using the shared `E.17:5.1b` vocabulary when source pointer, source availability or retrieval, source use, source faithfulness, claim-source relation, contradiction, omission, claim widening, added linkage, independent verification, bounded use, forbidden downstream use, or reopen trigger could diverge;
- no generic source-relation field; source relation is recorded through `explanationSourceRelationClass`;
- `augmentationRelation`;
- `addedLinkPolicy` when a non-obvious `SourceLinkedExplanationReconstruction` connective points to a derivation from the source claims or to an exact relation occurrence that those source claims already report and whose obtaining is independently established;
- `targetUserModel?` when reader-fit materially shapes the rendering;
- `interactionMode?` when the explanation is more than one static explanatory paragraph;
- `contrastiveQuestion?` when the rendering is answering a user-facing contrast or why-question;
- `boundedReaderUse?` when downstream use is bounded by intended reader and task;
- `overreadRisk?` when overinterpretation pressure is part of the review load;
- `evidenceRelation?` only when a named operative claim or receiving reliance consumes an A.10 evidence/provenance path;
- `noNewBoundaryClaims = true` on explanation faces;
- `compositionRule`;
- `reopenCondition`.

These fields inherit the `E.17:5.1e` local-field rule. They classify one explanation-facing rendering for review. They do not create `U.Kind`, `publication-face kind`, `RelationKind`, `KindBridge`, `EvidenceKind`, `GateDecision`, `SpeechAct`, `Commitment`, `U.Work`, authority reference, publication face, or project-side FPF kind and reference named by value unless another FPF pattern explicitly defines or instantiates that object.

The `explanationClass` value is a local source-relation and bounded-use profile value, not `ExplanationKind`, not `U.Kind`, not `EvidenceKind`, not `FaceKind`, and not a truth certificate.

When claim content changes, pause EFP until the practitioner uses C.2.1 to identify the target episteme and the applicable source-to-target pattern to identify and test the relation. EFP may then qualify a publication expression of that target only when explanation use remains a distinct question. It never substitutes for that relation or its obtaining test.

#### E.17.EFP:4.2.a - Working-model first

Ordinary published expressions do not restate every field or replay the ontic decision. When their exact claim-bearing episteme, MVPK face, any material E.24.PUB occurrence, and already published source references make the branch recoverable, the compact note inherits those conditions by reference.

A source-bearing review record becomes necessary when:
- explanation class differs between expressions constructed under different faces in the same publication bundle;
- the rendering relies on bounded connective prose that is not obvious from the source wording alone;
- didactic or speculative wording creates a credible risk of policy, assurance, or gate misuse;
- source linkage, provenance, or reliability transport would otherwise become unclear;
- the rendering is a fork, adaptation, translation, generated explanation, tutorial, access-format conversion, or another derivative publication that can be mistaken for the source publication, source relation, or source episteme itself.

When one rendering needs its own narrower bounded claim or effect line, blocked downstream claim or effect line, or source-bearing reopen rule because distinctions were deliberately coarsened for reader fit, the issue is no longer only explanation class. Apply `A.6.3.CSC Controlled Semantic Coarsening`.

#### E.17.EFP:4.2.b - What a publication-side reviewer checks first

A publication-side reviewer starts with five questions:

1. Which source edition is intended: what ClaimGraph, EntityOfConcern and effective ReferenceScheme identify it?
2. What explanation did the reader ask for? Can the reader recover the relation and its grounds over the requested range from this expression and the sources they can use in time? Retain the qualifications, source references and omission disclosures that affect this use.
3. Does the text assert changed content or concern another entity or effective scheme? If so, which exact target and independently obtaining source-to-target relation support its expression?
4. Which E.24.PUB expression or applicable A.6.3.RT representation expresses the identified episteme, and what, if anything, does its class change for the reader’s conclusion or action?
5. Has the expression begun carrying another unsupported claim, relation, reliance or deliberately coarsened use that must return to its direct pattern?

**How do I find a missing condition?** Trace the answer the reader needs back to the grounds the source gives for it. For an observation, how was the result obtained and what did it cover? For a choice, what reason does the source give? Take a condition on the observation, the inference or the choice. Hold the other grounds fixed where possible and ask what the source warrants if the condition fails. If several conditions must change together, follow the permitted change. Could the shortened text stay true while the reader loses the grounds for the answer? Recover what distinguishes those situations and show the reader where to establish it. For a proposed instruction, check both directions. What does the source say has to hold for this use? Could the reader follow the instruction and still fail that test? Could it take away an option the source promises? Follow earlier choices through their later uses. If the author devised one way to supply what the user needs, identify what warrants that choice. Is there a reason why others must use the same way?

A record can explain why somebody chose one method on one occasion. If readers must choose on another occasion, look for the rule connecting their circumstances to the alternatives while the choice is open. Can they establish which conditions hold and what follows in each branch without supplying a choice from the illustration? Give the general argument or a usable route to it. Where the source establishes only the earlier decision, state what is still missing for the later one.

**Would a short note suffice?** Try the reader’s task with the note and what it lets them reach. If that supplies the explanation and its limits, ask what different interpretations of the note would change in its use. If the source, relation and permitted use are clear and classification would change nothing, keep the note for that use. Check separately whether [§4.2.a](https://fpf.tools/E.17.EFP:4.2.a) requires a review record that identifies the source. Even when a class label would change no action, preserve all the grounds that record requires. If a prerequisite is missing, return the gap to the author. A class label cannot supply it.

Where a distinction between classes matters, record the class that follows from the answers above (§4.3.a). Give further detail for each publication form only where §4.2.a requires it.

#### E.17.EFP:4.2.c - Interpretant-side block

This profile classifies the explanation use of expressions constructed under existing faces. It does not describe full interactive explanation systems.

When reader fit materially changes the explanation class, bounded use, blocked use, or reopen condition, make only the distinction needed for that change. A familiar audience and static note may need no separate reader-model field. A contrastive or interactive case may need one or more of `targetUserModel`, `interactionMode`, `contrastiveQuestion`, `boundedReaderUse`, or `overreadRisk`.

These names are optional prompts, not a five-field publication block. They serve only to show the reader-fit difference that changes the present use.

If the use depends on how much of the account a reader can reconstruct, try their task with what they bring to it. Which distinctions, relations and combinations would they need to recover from the expression? For instance, can they tell which operating conditions the observations cover and which conclusions rest on those observations? Use `C.2.8` with the relevant preparation, access and budget. Check separately whether those connections agree with the source. Keep the exact episteme identified by the first screen: a content change requires its own target, even if the revised explanation is easier to use. The ordinary source-linked note remains sufficient whenever it meets EFP's non-use condition.

#### E.17.EFP:4.3 - Explanation class set

The profile uses four explanation classes:

- `SourcePinnedExplanation`
- `SourceLinkedExplanationReconstruction`
- `DidacticRetelling`
- `SpeculativeRetelling`

In field form, the local assignment is `explanationClass = SourcePinnedExplanation | SourceLinkedExplanationReconstruction | DidacticRetelling | SpeculativeRetelling`.

Class assignment follows, and never replaces, the ontic first screen.

- `SourcePinnedExplanation` qualifies an expression or representation that expresses enough of the exact source edition for the declared use, with qualifications needed for the reader’s conclusion or action, source return and use-relevant omissions recoverable. It claims no whole-source coverage.
- `SourceLinkedExplanationReconstruction` qualifies a non-obvious connective only when it remains in the same source ClaimGraph. Either a stated derivation from the exact source claims recovers it, or the source ClaimGraph already reports an exact relation occurrence shown independently to obtain under its defining pattern. An independently true relation that the source does not claim belongs to another target ClaimGraph.
- `DidacticRetelling` qualifies teaching or onboarding use of a sufficient source expression, including a partial expression, or of an exact target connected under `A.6.3.CR`, `A.6.3.CSC` or another applicable pattern when pedagogy changes claims, concern or effective scheme.
- `SpeculativeRetelling` qualifies only the bounded exploratory use of an expression of a separately constituted hypothesis episteme, normally produced under `B.5.2`. It is not a speculative expression of the original source ClaimGraph.

These values are not `U.Kind` values, MVPK faces, semantic merit grades, source-to-target relations, or episteme identities. They state how the published expression may be used after those objects and relations have been recovered.

Assign the class for the use under review. A teaching passage can quote the source or reconstruct a connection between its claims. Keep the quotation or derivation available when the reader needs to check it. If different expressions in a bundle convey different epistemes, identify each episteme and the use of its expression.

#### E.17.EFP:4.3.a - Ordinary class-selection guidance

A practical order is:

1. identify the source's ClaimGraph, exact concern and effective scheme;
2. test sufficiency of the text for the declared use, including qualifications and omissions;
3. identify any changed target and independently obtaining source-to-target relation;
4. identify the expression or representation and assign an EFP class only if that explanation-use distinction changes what the reader can conclude or do.

Use `SourcePinnedExplanation` for a sufficient source expression, `SourceLinkedExplanationReconstruction` for an already justified connective explanation, `DidacticRetelling` for bounded teaching use of the identified source or target, and `SpeculativeRetelling` only for a separately constituted hypothesis episteme. A missing prerequisite returns its exact gap. Any narrower reader-help use must itself satisfy the source-expression test.

Do not keep one narrower-use target with declared source-loss mode inside explanation merely because the prose is reader-friendly. When its narrower bounded claim or effect, blocked downstream use, and source-bearing return are primary, use `A.6.3.CSC Controlled Semantic Coarsening`. EFP may qualify a later publication expression only if explanation use remains a separate live question.

#### E.17.EFP:4.3.b - Entailed connective and `addedLinkPolicy`

To decide whether a conjunction, pronoun or change of order merely clarifies the source, put back the full names and the conditions on each claim. Check which occurrences must refer to the same subject and occasion. If the source already states those connections and the wording adds no proposition, it simply clarifies the source. No `addedLinkPolicy` is needed for that case.

`SourceLinkedExplanationReconstruction` applies to a less obvious connective only when one of two bases is recoverable:

1. the exact source claims plus their effective reference scheme make the connective a consequence under a stated derivation; or
2. the exact source claims already report the relation occurrence, and that occurrence independently obtains under its defining pattern.

When that basis is material but not visible in the prose, a compact `addedLinkPolicy` points to it:

- `addedLinkKind` — the connective being exposed;
- `sourceReferenceSet` — the exact source claims used;
- `effectiveSchemeOrRuleRefs` — the designation, interpretation, ordering, or inference rules used by the derivation;
- `derivationOrRelationRef` — the inspectable derivation or the exact relation occurrence already reported by the source claims and independently shown to obtain;
- `claimContentResult = source-recoverable` — confirmation that the connective introduces no unsupported target claim;
- `reopenTrigger` — a source, scheme, rule, context, or relation change that invalidates the basis.

The policy is an index to the basis, not evidence that the basis exists. `boundednessReason`, a forbidden-link note, or author intent may help delimit use, but none substitutes for `derivationOrRelationRef`.

If neither a derivation nor the required source-reported relation can be recovered, the claimed connection remains unresolved. Withhold it pending support.

When a new claim is established as such, constitute its exact target episteme under C.2.1 and apply the direct relation, bridge, comparison, or B.5.2 hypothesis pattern that fits the new claim. If that result is unavailable, remove the connective or leave EFP. A downgrade label cannot make it source-linked.

#### E.17.EFP:4.4 - Working bounded-use matrix

| Class | Claim/source relation | Augmentation boundary | Usually bounded faces | Usually bounded publication-expression use | Usually forbidden uses |
|---|---|---|---|---|---|
| `SourcePinnedExplanation` | sufficient expression of the exact source edition for the declared use; whole-source coverage is not claimed | no claim-level augmentation | `PlainView`, `TechCard` | source inspection, navigation, or bounded restatement | an assurance, gate, evidence, or work claim not separately established |
| `SourceLinkedExplanationReconstruction` | same source ClaimGraph with a connective recovered by a stated derivation from source claims, or by an exact relation occurrence already reported there and independently shown to obtain | no new relation by class label | `PlainView`, `TechCard` | bounded explanation while the exact derivation or source-reported relation remains recoverable | use for which the source, scheme, derivation, source relation claim, or obtaining basis is unavailable |
| `DidacticRetelling` | sufficient source expression, or expression of a separately identified target connected under A.6.3 or another applicable pattern | pedagogy does not hide target identity or relation | `PlainView` | didactic or onboarding use | policy, assurance, gate, or source-replacement use |
| `SpeculativeRetelling` | expression of a separately constituted B.5.2 hypothesis episteme | causal or counterfactual claim belongs to the hypothesis ClaimGraph | `PlainView` | clearly marked exploratory use | evidence, assurance, gate, release, or policy use |

This matrix assigns no evidence relation. An ordinary EFP result needs no A.10 path. Exact evidence, trace, pin, or provenance details open only when a named claim, dispute, derivative transformation, or receiving reliance consumes them and its applicable pattern or project record requires them.

`ExplanationFaithfulnessProfile` ordinarily stays on `publication face/form`. On an `interop publication form`, identify the exact source. Establish which differences, connections and operations the receiving system relies on. Show how to recover each from what arrives. Try the operation using the received material. Check them over the promised range, including what readers must be able to recover later. The expression cannot introduce explanation-specific semantics into interop publication. Didactic or speculative restrictions are use-profile restrictions over existing faces, not new face kinds.

Source-pinned explanation on `AssuranceLane`-facing publication is exceptional. Unless the exact face or source policy permits that use with visible evidence carriers, source pins, and no added semantics, reviewers treat `AssuranceLane`-facing explanation rendering as blocked.

`DidacticRetelling` may carry analogy, scaffolding, or reader orientation without asserting a domain fact. Every domain claim it does express belongs either to the exact source ClaimGraph or to an identified target episteme with an obtaining source-to-target relation. Marking prose non-canonical or trace-free does not erase claim content, create its episteme, or establish that relation.

When an analogy or scaffold sits beside technical content, make its role visibly distinct. For a method explanation, keep the reader’s starting material, including any answer they must check. Set the worked solution aside. Can the reader recover the required step and its grounds (§4.2.b)? If an argument needed for that step occurs only in the illustration, expose it or point directly to it and state where its premises hold. If it supports only that instance, retain the limit. A visual cue establishes neither episteme identity nor a source relation.

To identify the source or decision, a locator resolving it suffices. If the reader must consult it, follow that route with the rights, equipment and time available. Publish exact claim IDs, pins, trace paths, provenance details, or an A.10 evidence relation only when a named claim, dispute, derivative transformation, or receiving reliance consumes them. A reopenable locator does not by itself establish an evidence path.

When a reader-fit difference changes the bounded or blocked use, state only the relevant audience, interaction, question, use, or overread distinction. Do not publish or inherit all five reader-model fields for ordinary reader help.

#### E.17.EFP:4.5 - Shared explanation rule set

##### E.17.EFP:4.5.a. - Preservation rule

Every published explanation expression under this profile expresses enough of one exact episteme edition for the declared use. Source identity rests on ClaimGraph, exact EntityOfConcern and effective ReferenceScheme. Sufficiency rests on keeping the qualifications needed for the reader’s conclusion or action, source return and disclosure of use-relevant omissions. A partial expression may satisfy both.

Insufficiency does not constitute a target. Changed content, concern or effective scheme requires its own identity decision and any claimed source-to-target relation. E.24.PUB publication occurrence remains separate, and the EFP class changes neither identity nor relation.

##### E.17.EFP:4.5.b. - Loss and reliability rule

A published expression states material omission, reordering, simplification or connection. An omission that removes information required by the declared use blocks that use even when the remaining text is true.

When the expression instead asserts changed content, identify its exact target and establish the claimed source-to-target relation under A.6.3 or another applicable pattern. An EFP label supplies neither missing content nor that relation. Reliability is never silently widened by more persuasive prose.

When a concrete reader-fit difference is load-bearing, expose only enough of its bounded use or overread risk to prevent the didactic or contrastive expression from being mistaken for assurance, policy, or gate guidance.

##### E.17.EFP:4.5.c. - Downstream-use and boundary rule

This profile stays explanation-facing and episteme-facing. It does not decide bridge stance, retargeting, action selection, executable docking, gate-bearing claims or effects, assurance, engineering justification, or work enactment.

If a case starts carrying one bounded comparative review case, rival interpretations, bridge-mediated comparison load, world consequences, work or reliance consequences, gate consequences, assurance, or engineering justification, apply the neighboring FPF pattern, then name the project-side object or record that carries the claim or effect and its FPF kind. Relevant patterns include `E.17.ID.CR`, `F.9` for an obtaining Bridge and its bounded-use claim, `F.9.1` for an optional stance note, `B.5.2`, `A.6.4`, `A.15`, `A.15.1`, `A.15.4` only while an appearance hides the needed work or reliance prerequisite, `B.3`, `A.20`, and `A.21`.

Interpretant-side fields do not weaken that boundary rule. They serve only to bound reader use. They cannot authorize unsupported downstream guidance.

If a coarsened explanation-like rendering needs a narrower bounded claim or effect, a blocked downstream use, and a source-bearing reopen condition, apply `A.6.3.CSC Controlled Semantic Coarsening` rather than keeping the case in ordinary explanation-use discipline.

##### E.17.EFP:4.5.d. - Composition and reopen rule

Repeated `SourcePinnedExplanation` over expressions of the same exact source edition can be idempotent for the same bounded use. Recheck sufficiency if the selection changes. Check also whether a new order or grouping hides a step or changes an inference. Changed assertions, concern or effective scheme reopen C.2.1 identity and any source-to-target relation.

Didactic target expressions reopen when their target edition, relation or use changes. Speculative expressions reopen when their B.5.2 hypothesis edition, prompt relation or exploratory use changes.

#### E.17.EFP:4.6 - Hard boundary rules

A rendering reviewed under this profile keeps the following explicit:
- it does **not** create a second face family;
- it does **not** turn faces into a second semantic rule track;
- it does **not** license new A.6.B boundary claims on explanation faces: law claims, use-boundary claims, deontic or commitment claims, and effect or evidence claims;
- it does **not** replace bridge discipline, retargeting discipline, or world or gate boundary discipline;
- it does **not** let `publication face/form` and `interop publication form` collapse into one undifferentiated explanation channel.

If explanation text carries a changed ClaimGraph, stop class review, identify the exact target episteme and establish that the direct source-to-target relation obtains. Resume EFP only for a publication expression of that target when bounded explanation use remains separately material.

