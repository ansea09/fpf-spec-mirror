---
chunk_kind: "child"
pattern_id: "A.6.P"
pattern_title: "Relational Precision Restoration - Recovering Direct Relations from Under-Specified Claims"
section_id: "A.6.P:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.P/A.6.P__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6.P — Relational Precision Restoration - Recovering Direct Relations from Under-Specified Claims"
  - "A.6.P:4 — Solution"
line_start: 25009
line_end: 25316
dependencies:
  - "A.1.SCR"
  - "A.1.STM"
  - "A.10"
  - "A.3.4"
  - "A.6.0"
  - "A.6.5"
  - "A.6.B"
  - "A.6.P.WMR"
  - "A.6.RCD"
  - "A.6.REL"
  - "A.6.RSIR"
  - "C.2.1"
  - "C.29"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.ROLE"
  - "E.17.0"
  - "E.24.PUB"
  - "F.18"
  - "F.9"
keywords:
---

### A.6.P:4 - Solution

Begin with the question about the relation. Recover its participant meanings and what would make the predicate hold. For a particular case, establish the case facts on which the answer depends. If a participant’s identity is unknown, check whether the rule gives the same answer for every possibility the evidence leaves open. An act counts towards that answer only on the terms the rule specifies. Then add only the declaration, assertion detail, occurrence identity, designation, reference or representation demanded by the receiving use.

**Local RPR mantra.** *Recover the referents (§4.1). For a rule, say who or what qualifies. For a case, establish identity where the claim names a participant or the answer depends on which one took part. State the direct relation or comparison with its participants and use the pattern that defines it. Add a declaration, occurrence identity, designation or representation only when the receiving claim needs that contribution. For a change claim, identify what changed and apply its continuity rule. Then shorten without hiding the relation or its participants.*

`Referents` means the objects recovered in 4.1; it is not a shared kind. `Comparison` means the direct comparison relation governed by `A.19.CPM`. `Actual participants` means the independently governed entities that participate under the relation's participant meanings. The mantra does not ask the reader to fill slots or positions or to create a record.

Sections 4.1–4.12 develop the same repair: resolve participants and hidden arity, preserve polarity, separate facts from assertions and representations, and stop at the sufficient readable claim. The additional branches are selected by the receiving use.

#### A.6.P:4.1 - Recover the objects before choosing relation notation

Find where the reader would use the claim. Read the claim as written. If the participants are unclear, try completing the sentence in the terms of that work. If it says that something must be kept, follow the proposed change to the next operation. Name what that operation needs from whom or from what, and try a change that would deprive it of that contribution. For a claim about a fact, trace how someone could have observed or recorded it. Check the proposed participants and conditions against the instructions, records or subject facts. Hold the wording fixed and vary a condition the proposed connection depends on, changing linked facts together when necessary. Look for a clause, observation or action that distinguishes the cases. Keep unsupported readings provisional. If none has grounds yet, see the last paragraphs of this section. Otherwise examine the words the claim depends on.

1. Identify what each participant expression means in this claim. In a proposed rule, identify who or what would qualify, including any authority the relation requires. In a case report, recover whom or what the report concerns.
2. Recover the participant kind required by the direct predicate. State that classification when it changes interpretation or the receiving use, using its applicable admission rule.
3. Separate a world-side object from an episteme about it and from a publication or representation of that episteme.
4. Recover metonymy. `At the table` can denote location or participation in a negotiation. Both may hold. Use the question and surrounding words to recover which is meant. Establish any local system-role kind or assignment separately.
5. If the available grounds permit different readings, identify the conclusion that depends on choosing between them. A rule can already be clear while the participants in a future case remain to be determined.

State in ordinary language what the relation would connect or which case the claim concerns. Mark any identity the evidence still leaves open. It is not a newly minted object kind. When several candidates remain live, use the small working note in A.6.P:4.9.

Copying an expression such as “my left” or “our project” into another participant's instruction can change its referent. Use `A.6.P.RI` when the receiving use still needs to establish whose reference is intended, what must remain the same, or which performer is to act. The result is a usable interpretation or instruction, or a specific missing condition. When those references and the task are already clear, use ordinary clarification or the relevant domain transformation; A.6.3.RT governs a change of representation language or reasoning medium needed for the receiving operation while the EntityOfConcern stays the same.

If the material is still a cue and no relation-bearing claim can yet be stated, stay with `A.16.1` or `B.4.1` instead of forcing relation publication. If the cue has stabilized into an open explanatory question but still has no selected relation answer, use `B.5.2.0`.

If counter-evidence or a failed use shows that a published relation statement overstates its articulation, closure, or framing, use `A.16.2` to reopen, back off, or respecify that publication. `A.16.2` records the retreat; A.6.P repairs the relation again only after the engineer can name a grounded candidate relation, its participants, and a discriminating check. Use `A.16.0` only when readers must see lineage, branching, loss, or responsibility-transfer history; a local return needs no trajectory account.

Proceed to §4.2 when the available observations or claims let the engineer name at least one grounded candidate relation, its participants, and a discriminating check.

#### A.6.P:4.2 - State the direct relation, participant meanings, and obtaining condition

Write the smallest readable sentence that answers the question. For a rule, state the participant meanings and the condition connecting them. Keep any authority, scope or timing that determines whose act would count. For an assertion about one case, apply the rule to the established facts. Name an entity whenever its identity is part of the assertion or changes the conclusion. The following form illustrates a positive occurrence claim:

```text
<actual participant 1> <direct relation predicate> <actual participant 2> ...
```

Then name the pattern that defines or constrains the direct relation and recover from it:

- the admitted direct relation kind, using an accepted domain relation name; recover its governed `RelationKind` token when the receiving use needs that designation;
- the relation-participant meanings and the kind of entity admitted under each, together with the entities concerned when the claim is about a case;
- the condition under which the relation obtains and its semantic predicate is satisfied by those participants considered under the participant meanings;
- applicability, direction, symmetry, inverse law, polarity, and temporal qualification when they change the predicate;
- the occurrence-identity rule when settling the relation kind or when the receiving use needs to distinguish, reidentify, refer to, or use an obtaining occurrence;
- when the direct ontology makes construction constitutive and the current question needs that construction or its identity contribution, the constructor, inputs, construction work or process, and the identity contribution required by that question.

An ordinary positive or governed-negative assertion can use an accepted domain relation name without introducing a new token. When the receiving use needs an explicit `RelationKind` token and no suitable token exists, first settle the relation value and any required relation-kind admission using the pattern that defines them, `A.6.RCD`, and `E.24`; then apply `F.8`. Use `F.18` for a durable name and `F.17` when the citation needs a term row. Naming does not admit a kind or occurrence. An `A.6.1` operation-application binding, local `A.15.PROD` or `A.6.RCD` claim, or non-assertability result keeps the semantics defined for that operation, production, or missing-relation claim and is not coerced into this relation-kind family.

An ordinary assertion may name the actual participants directly. When reusable typed use is current, a compatible `RelationSignature` declaration can restate the participant meanings, obtaining predicate, applicability, and identity rule and contain only the declaration-local `SlotSpec`s needed by the receiving typed uses. The declaration remains an episteme; it neither makes the relation obtain nor supplies occurrence identity.

Assertion polarity remains claim-side. An affirmative assertion claims that the direct predicate is satisfied; a negative assertion denies it. Judge any proposed refutation under the claim's direct rule or receiving evaluation. Use `A.10` only when a bounded source-to-use reliance question needs its replayable account. Denial, refutation, or unresolved reliance creates no negative world-side occurrence.

Do not select ontology from grammar. A verb-shaped phrase supplies neither constructive identity nor agency. Use the pattern that defines, constrains, or tests the relation, object, Work, Method, change, local system-role kind, system-role assignment, or admitted System named by the current claim.

#### A.6.P:4.3 - Recover actual participants, hidden arity, qualifiers, and typed declaration only when needed

Ask which participation belongs to the direct relation’s obtaining condition. For a rule, vary who or what could take part while keeping the other conditions fixed where possible. If the rule links participants, try permitted changes together as well. If that changes whether the relation would obtain, recover the distinguishing condition. For a particular occurrence, apply the condition to the entities concerned. Add a participant or qualifier only when it changes one of these:

- predicate satisfaction or relation obtaining;
- applicability or admissible use;
- occurrence identity;
- whether one participant can replace another without changing the claim;
- interpretation under an effective reference scheme;
- scope, `Γ_time`, viewpoint, view, or another qualification defined by the direct relation or receiving claim;
- witness or evidence expectations for a named decision or publication use;
- the later claim or operation.

For `Sample_S wasMeasuredBy Instrument_I`, a later evidence claim may separately refer to the measurement work occurrence, its interval, the applied measurement method, a measurement-result episteme, and a calibration episteme. The measured-by relation includes only the actual participants selected by its direct obtaining condition; the other objects remain participants or content of their own work, evidence, temporal, method-use, measurement, assertion, or description relations.

When reusable typed use is current, declare each participant meaning needed by that use through A.6.5:

```text
SlotSpec := <SlotKind, ValueKind, refMode>
```

One `SlotKind` names one participant meaning locally inside one `RelationSignature`. `ValueKind` states the independently governed kind of the corresponding actual participant. `refMode` states how a receiving assertion or occurrence-description episteme designates that participant. The `SlotSpec` is declaration content; the participant does not become or occupy that declaration component. If one proposed `ValueKind` hides objects for which the predicate has different meaning, recover a real common kind or split the direct relation kind instead of preserving a hidden union as a prose list.

#### A.6.P:4.4 - Keep world-side, declaration, assertion, designation, and representation objects distinct

| Object | Engineering question | Defining or constraining rule |
|---|---|---|
| direct relation kind | Which obtaining occurrences fall under this classificatory distinction? | direct relation pattern, with `A.6.RCD` and `E.24` when admission is current |
| relation-participant meaning | How does one actual participant contribute to the obtaining predicate while retaining its own kind? | direct relation pattern |
| actual participant | Which independently governed entity participates under that meaning? | participant's direct pattern and the direct relation pattern |
| semantic predicate and applicability | Under which condition and qualifications does the direct relation obtain for those participants? | direct relation pattern |
| `RelationSignature` declaration | Which relation semantics and typed participant declarations are reusable? | `A.6.0` |
| declaration-local `SlotSpec` | Which participant meaning, participant `ValueKind`, and receiving-episteme designation mode are declared for typed reuse? | `A.6.5` |
| relation-participant designation | Which value or governed reference in a receiving episteme identifies the entity meant under this participant meaning? | `C.2.1`, with `A.6.5` only when a compatible `SlotSpec` is current |
| relational assertion | Which episteme affirms or denies the direct predicate, or carries another claim-family modality? | `C.2.1` plus the direct claim pattern |
| relation-occurrence description episteme | Which episteme describes one already individuated occurrence? | `C.2.1` |
| individuated relation occurrence | Which obtaining occurrence does a later claim or direct relation compare, qualify, nest, or reference? | direct relation pattern with `A.6.REL` |
| designator and reference use | Which governed name denotes an already recoverable object, and which receiving episteme uses that reference? | `F.18` and the receiving claim pattern |
| publication relation | Which episteme edition is made available, to whom, and for which use? | `E.17` and `E.24.PUB` |
| representation element | Which mark, field, edge or expression represents which object or claim content, under which conventions? | the conventions for interpreting the selected elements and the pattern governing their use; `C.29` when a mathematical representation or transfer question remains |

State the correspondence needed to interpret the representation: which element represents which relation, assertion, declaration, participant or occurrence. Use the selected scheme directly when its conventions settle that question. C.29 applies when choosing, transferring or relying on a mathematical representation leaves a separate correspondence or inference question. The mere form establishes neither obtaining nor identity; its content may still state a claim or carry a supporting argument.

For example, both forms below can express an installed-part claim. To rely on one, establish the installed-part predicate and any required occurrence rule (§5.1).

```text
installedPartOf(Bearing_B, Pump_P, during=Interval_T)
Bearing_B --installedPartOf{during=Interval_T}--> Pump_P
```

The first can represent the content of a relational assertion; the second is a binary projection in a selected representation. After those rules exist, a use that relies on either notation declares how its argument or endpoint elements correspond to the actual participants, direct predicate, qualifications, and any designated occurrence. The ordinary readable sentence remains sufficient when no representation-dependent use is current.

#### A.6.P:4.5 - Increase explicitness only for a named receiving use

Here **receiving use** is Plain shorthand for the later claim or operation that needs an additional object. It is not a shared FPF kind. Name that claim or operation and the rule that defines or constrains it before using it to justify more apparatus.

Use progressive elaboration from one recovered direct relation:

```text
readable statement of the relation and its participant meanings (with the entities concerned for a case claim)
  +-- compatible RelationSignature and SlotSpecs, when reusable typed declaration is current
  +-- explicit occurrence individuation, when a named receiver needs occurrence identity
      +-- occurrence-description episteme or stable designation, only when that receiver needs it
  +-- relational assertion detail, when polarity, modality, or reliance is current
  +-- representation and its correspondence, when the receiving use needs them
```

The diagram shows independently optional additions. A `RelationSignature` is not a prerequisite for explicit occurrence identity, and an assertion may name participants directly. A relation can obtain without a local occurrence designator. A stored row, graph edge, tuple or identifier may carry a claim or its grounds; its presence alone establishes no relation.

To establish a count or bound, [check which occurrences could account for the reports](https://fpf.tools/A.6.REL:4.2.1). Apply A.6.REL when you need to identify or reidentify a particular occurrence, compare its history, refer to it, or use it as a participant in another relation. A direct assertion can stop without explicit occurrence identity when that identity adds nothing to the receiving use. Repeated occurrences may have the same participants; their direct identity rule supplies the discriminator.

#### A.6.P:4.6 - Resolve relation-dependent wording by the actual object

| Current reading | Actual object | Next move |
|---|---|---|
| world-side participation | one entity participates directly in an obtaining relation under one relation-participant meaning and retains its independently governed kind | use the direct relation pattern; add no `SlotSpec` unless reusable typed declaration is separately current |
| assertion- or description-side designation | a relational assertion identifies the entities it concerns under their respective participant meanings. When reporting an already distinguished occurrence, the assertion or a description of the occurrence may designate that occurrence | use `C.2.1` plus the direct claim or description pattern; use A.6.5 only when a compatible `RelationSignature` supplies typed reuse |
| local kind used for participation-based reasoning | one local kind recovered through its candidate domain, operative membership condition, intended member/non-member boundary, and continuity rule, whose later typed claim quantifies over entities participating under one designated participant meaning and a declared extent rule; a practice or source reference may locate or prompt comparison of the definition but does not identify the kind | use `C.3` and `C.3.1` only for typed membership, quantification, substitution, or kind-order reasoning |

A readable word such as `result`, `input`, `problem bearer`, or `next continuation` can remain in Plain prose when the direct relation or claim is recoverable. Naming that reading creates neither a kind nor an occurrence. The world-side participant never becomes a declaration-local `SlotSpec`; the designation identifies the entity that the receiving episteme refers to under that meaning.

#### A.6.P:4.7 - Name change by the object that changes

There is no universal relation-edit operation. First point to the object that the sentence says changed. If the sentence says that the same object continued, use that object's identity rule to test that claim. If identity-bearing episteme content changed, name the result as another episteme rather than an in-place edit:

| Object named as changed | What the reader does | subject pattern and stop |
|---|---|---|
| obtaining relation occurrence | Ask whether the later event is the same occurrence. Apply the direct relation's identity rule. For a temporally extended occurrence, record that it began, continued, ceased, or split. If the rule says it is not the same occurrence, name a second occurrence; do not say that the first occurrence became it. | direct relation pattern with `A.6.REL` |
| `RelationSignature` declaration content | If vocabulary, participant meanings, `SlotSpec`s, laws, applicability, identity-rule content, EntityOfConcern, or effective reference scheme differs, identify the resulting content as another episteme and keep any claimed revision Work separate. Test that output anew as a `U.Signature`. Call the two epistemes editions, refinements, or successors only after the complete direct predicate for that relation is satisfied; otherwise stop at two distinct epistemes. | `C.2.1` and `A.6.0`; `A.15.1` for revision Work |
| relational assertion content | If claim content, EntityOfConcern, or effective reference scheme differs, name another assertion episteme. Keep any claimed revision Work, the later episteme, retraction or currentness claim, publication, reliance posture, and continuity relation separate. Then test the world-side predicate again; edited text is not evidence that the world-side relation changed. | `C.2.1`, the direct claim pattern, and `A.15.1` for revision Work |
| reliance posture for one declared use | Record the reliance result under the rule for that use; use A.10's `RelianceDisposition` when its evidence-provenance account is needed. Keep this result separate from assertion polarity and whether the relation obtains. | `A.10` or the receiving evaluation |
| evidence or witness relation | State which evidence-bearing episteme or carrier bears on which claim, then test whether that relation begins, ceases, or is superseded. Record time and freshness through the evidence/currentness predicates. | `A.10`, `B.3`, or the pattern that defines the direct evidence predicate |
| participant designation in a receiving episteme | If an author substitutes another by-value designation inside the receiving claim, the resulting claim content identifies another episteme. If the same reference value receives another interpretation, state the interpretation relation separately. If another reference value replaces the earlier reference value, apply A.6.5's reference-retargeting rule. Recheck the world-side predicate; A.6.5 reference retargeting is available only when the receiving claim reuses a compatible declared `SlotSpec`. | `C.2.1` and `F.18`; `A.6.5` for the declared reuse |
| occurrence designator | Assign, replace, retire, or interpret a designator only for an already recoverable occurrence. The name does not create or change the occurrence. | `F.18` and the effective reference scheme |
| description episteme | If claim graph, EntityOfConcern, or effective reference scheme differs, identify another description episteme and keep any claimed revision Work separate. Assert an edition, refinement, or supersession relation only after its own predicate is satisfied; otherwise stop at two descriptions. | `C.2.1`; `A.15.1` for revision Work |
| publication relation | State that one selected episteme was made available, that its availability ceased, or that another episteme was published. Do not infer a content or world-side change from publication alone. | `E.17` and `E.24.PUB` |
| representation-bearing episteme | If its claim content, EntityOfConcern, or effective reference scheme differs, name another episteme and keep any claimed revision Work separate. Do not infer a represented-world change from that new episteme. | `C.2.1`; `A.15.1` for revision Work |
| representation form or element | First ask: did one mark or form change, or is practical content being re-represented for the same concern in another representation language or reasoning medium? For a mark or form change, name the resulting representation object under that object's identity rule; identify a representation transition when the receiving operation depends on such a change. State a changed `C.29` correspondence or lens-use claim separately as another claim-bearing episteme. Ordinary `A.6.3.RT` use may stop with the target representation, source comparison, preserved content, representation delta, loss, use boundary, and any return condition needed for that use. When the needed claim makes exact identity material, independently identify source episteme `X`, receiving episteme `Y`, their shared EntityOfConcern and the effective rules at each endpoint, and `v : X -> Y` with applicability, preservation, loss, and prohibited strengthening. Only when the needed sentence asserts the historical six-participant occurrence also require the selected model-use structure, the two epistemes describing the effective interpretation rules of `X` and `Y` respectively, actual Work, direct predicate, applicability, and occurrence-identity rule; a declaration-local SlotKind or a reference record is not enough. If that occurrence claim lacks a current predicate, record the established A.6.RCD `missing-governor` result. None of these changes by itself changes the represented world-side object. | `A.6.3.RT` for the ordinary note, triggered exact construction, or later-specific occurrence; `C.2.1` and `C.29` for separate claims; `A.6.RCD` only for a missing direct occurrence governor |
| actual correspondence occurrence, separate from a `C.29` claim or representation | The presence of a `C.29` claim, Card, edge or representation alone does not establish an occurrence. Its content may assert or support a correspondence; judge that claim and its grounds under the direct rule. Name the representation element and what it represents, then write the plain correspondence sentence the next task needs. If a current exact ClaimGraph states that predicate and its applicability, test whether it holds. If the task only needs to know whether the correspondence holds, stop there. If it needs to identify or reidentify an occurrence, refer to it or use it as a participant, apply its identity rule with A.6.REL. If a predicate, applicability condition, or occurrence-identity rule required by the receiving use is absent, record the established A.6.RCD `missing-governor` result while keeping the element, represented object or claim content, and needed sentence visible. A changed representation form, lens-use account, or preservation or loss claim does not by itself change an actual correspondence occurrence. | the pattern that defines the correspondence predicate and identity rule, with `A.6.REL` when explicit occurrence identity is required; use `A.6.RCD` if the direct governor is missing; the separate `C.29` representation/correspondence assertion remains distinct |
| claim-bearing lens-use, preservation, or loss-account episteme | For `PreservedStructure`, trace a relation from the subject into the representation and follow the comparison, calculation or construction back to the subject. Show why the inference holds. For `LostStructure`, try changing what happened or what the rules permit while keeping the representation available to the user fixed. Identify which alternatives the reader cannot tell apart or which operation they cannot perform. If only a displayed total stays the same, check whether the user can still reach the detail in the representation. Show how to recover a needed distinction or state the limit. Identify another episteme whenever the EntityOfConcern or effective reference scheme changes. Check the claims about the selected representation and the subject, how they are connected (`LensMappingMode`), which relations the reader can use or no longer recover, what the reader may infer, where to stop and when to return to the subject. A change to that content also identifies another episteme. Recheck the correspondence occurrence and any world-side claim separately. Select any blocked overread through F.19's plausible-reader test. A changed display form alone does not establish a changed lens-use or loss claim. | `C.2.1` and `C.29` |
| direct Bridge occurrence | Name the local-sense endpoints and write the Bridge sentence the next task needs. Use only a pattern that states that direct predicate. If the task only needs to know whether the Bridge holds, stop after testing the predicate. If it must identify or reidentify an occurrence, refer to it or use it as a participant, apply that pattern's identity rule. State beginning, continuation, cessation or a second occurrence only when the facts and that rule establish it. A new Card, direction statement, `CL`, loss note, licence, evidence item, or publication does not by itself change the occurrence. | the pattern that states the direct Bridge predicate and identity rule; if none exists, `A.6.RCD` |
| Bridge description or Bridge Card episteme | If Bridge kind, direction, `CL`, loss, admitted use, substitution licence, or EntityOfConcern content differs, name another episteme. Keep any claimed revision Work, the later episteme, any edition or refinement relation, evidence and publication separate. Do not report a changed Bridge occurrence unless its predicate or identity rule says so. | `C.2.1`; `F.9` for Bridge-description content |

The changed object controls the operation and continuity test. Ordinary revision can remain an activity description. When a claim deliberately asserts a particular dated `U.Work`, recover its A.13 basis and independent A.15.1 admission. F.6 applies only to a separate assignment-bound attribution through the same A.13 assignment; missing or failed attribution alone leaves independently admitted Work intact. If the same finding questions an admission premise, recheck that premise and its dependent conclusions. The resulting episteme is independently identified. A shared title, sequence, identifier or authoring intention alone does not establish edition, refinement or supersession. If no identifying fact changed, do not invent a change claim.

#### A.6.P:4.8 - Preserve polarity and inverse meaning

Participant order is part of many relation predicates. `Bearing_B isPartOf Pump_P` and `Pump_P hasPart Bearing_B` can be paired as inverse readings only when that inverse law is declared under the direct parthood pattern. A symmetric relation is symmetric under its direct law, not because a sentence sounds reciprocal.

When two viewpoints use different readable directions:

1. keep the same participant referents and their kinds;
2. name the forward predicate defined or constrained by the direct relation rule;
3. use an explicit inverse predicate or inverse reading when one is available under that pattern;
4. keep scope, time, viewpoint and reference scheme fixed. For “each”, “some” or a denial, expand what would make each sentence true. A participant chosen afresh for each case must not silently become one for all. Check both directions of the claim;
5. if the participant kind or the relation itself changes, identify the new claim.

#### A.6.P:4.9 - Use an actionable guide and keep a small candidate note when grounding is unresolved

For each ambiguity cluster, guide the reader through this order:

> trigger expression -> where the reader would use it and what would have to hold (§4.1) -> candidate grounded objects and direct relations -> applicable defining or testing rule -> discriminating observations or tests -> readable direct-relation rewrite -> only the additional declaration, assertion, occurrence, designation, or representation needed by the named receiver

Do not organize the guide as a synonym list or make a table field the ontology. A qualifier such as `comparative`, `safe`, `interactive`, or `reliable` narrows wording but does not restore the head kind by itself.

When grounding remains unresolved and the work needs a note, use these prompts to keep the alternatives and discriminator recoverable. They prescribe no reusable schema or tuple kind.

| Question | What to write |
|---|---|
| Which wording is unresolved? | quote the phrase whose head, participant, predicate, or qualifier is unresolved |
| Which distinction is unresolved? | name the question about head kind, participant referent, direct relation kind, direction, or qualification |
| Which grounded alternatives remain? | name candidate objects, kinds, or direct relations, not synonyms |
| What separates the alternatives? | name the observation, claim, identity test, or direct-pattern condition |
| What reading is selected now? | write the selected objects and direct relation, or state that the distinction remains unresolved |
| What changes after selection? | write the readable sentence, optional declaration need, occurrence-identity need, assertion or representation need, or condition for applying a neighboring pattern |

**What did the speaker mean?** Facts may support several readings at once. Look for what the speaker was answering, what they referred to or what they asked someone to do next. Ask for clarification if the distinction still matters. Does a location observation settle `Alice is at the table`? It can establish her position. To establish participation in the meeting, check what the roster or other evidence records. If both facts hold, the speaker may still have intended just one. An assignment claim requires its own species predicate.

Unresolved alternatives prevent a conclusion that depends on selecting one of them. Name that dependent claim or action and the observation, test or direct-pattern condition that would decide it. The note can still support comparison, further inquiry, publication of the uncertainty, or a decision warranted under every live alternative. Stop only the dependent use; preserve the alternatives and any sufficient unaffected result.

#### A.6.P:4.10 - Classify boundary claims and keep engineered rewriting epistemic

Use `A.6.B` to classify boundary definitions (**L**), entry conditions (**A**), prescriptions, duties and rights (**D**), observations, effects and findings (**E**). A limit on the scope of this repair need not be any of these.

Before giving a sentence an **A** label, answer two questions: Which named action or application may start or continue? What admission predicate governs that choice under the applicable rule? If either answer is missing, do not label the sentence **A**. Keep its scope or use, A.6.P start or stop decision, endpoint-kind correction, and Bridge need with the patterns that define or constrain those questions. Split any mixed sentence before classifying its claims:

- **L** states the direct relation semantics, declaration invariants, polarity, participant meanings, and any reusable `SlotSpec` typing;
- **A** states the admission predicate for a named action or application under the applicable rule. The actual satisfaction or admission-decision result is a separate **E** claim. A condition does not become **A** merely because it limits a claim, tells an author when to enter or stop this pattern, asks for an endpoint-kind correction, or requires a Bridge;
- **D** states a prescription from a normative source, an individual duty with its bearer and obtaining `U.Commitment` (A.2.8), or a right. Under A.6.B §4.5 and A.2.8.PER establish beneficiary, action and terms from the standing rule and facts or from the instituted grant. A system-role kind or assignment can help establish eligibility. Neither is the bearer or duty. Actual decisions and exercise are E claims.
- **E** states observations, effects or evaluation results and the conditions under which they are obtained. A separately claimed Work, evidence relation or freshness condition follows its own pattern.

Scope, `Γ_time`, viewpoint, reference scheme, witnesses, admissible use, any justified non-admissible overread, and stop or return condition stay with the direct relation or claim that needs them. They are not a universal qualifier kit. Select a non-admissible overread through F.19's plausible-reader test. An `admissible use` sentence is not an **A** claim unless the reader can point to both the named action or application and the predicate governing its admission.

If a later task must state a relation between a source episteme `X` and a receiving episteme `Y`, or describe an operation that produces `Y`, first identify `X` and `Y` independently under `C.2.1`. A difference in claim content, EntityOfConcern, or effective ReferenceScheme identifies another episteme; no component is rewritten in place. Keep `X`, `Y`, the mathematical arrow or construction, any use-specific assertion, and any operation application distinct. Use `A.6.3` only for a compatible construction between epistemes about the same EntityOfConcern. Use `A.6.2` for a local effect-free arrow family. Use `A.6.4` for an arrow `r` whose endpoint epistemes concern independently different entities. For a claimed receiving use of `r`, add a separate C.2.1 bounded-use assertion `q` about `r`; its ClaimGraph states the invariant, visible loss, named receiving use, conditions, and affirmative or negative polarity. When a current-case judgement is needed, compare the facts with `q` and report `satisfies`, `fails`, or `cannot decide`; `cannot decide` names the missing fact and reopen condition. None of these patterns rewrites an episteme component or substitutes a declaration-local SlotKind or reference record for the arrow or application. If the needed entry or result condition is missing, preserve `X`, `Y`, the changed EntityOfConcern if any, and the sentence the next task needs as an explicit stop that names the missing arrow, use-claim, or application condition. Call `X` and `Y` editions, refinements, or successors only when that direct continuity relation independently obtains; a shared title, sequence, or authoring intention is not enough.

Ordinary authoring, checking or publication can be described directly. If the account deliberately asserts a particular dated `U.Work`, establish its A.13 basis and independent A.15.1 admission. Keep that Work, any operation application, mathematical arrow, endpoint epistemes and use assertion distinct. None alone makes the repaired world-side relation begin or cease, changes its participants or supplies occurrence identity. Stop before introducing these objects when the receiving use needs none.

#### A.6.P:4.11 - Relax wording, then apply the governing rule

After the relation has been recovered, Plain wording may be shorter than the Tech explanation. Expand the shorter wording under the conventions available at the point of use. Compare the claims each reading supports with the intended one in both directions (§§4.1, 4.8). For the intended use, show how to recover the participants, direct relation, the pattern that defines its participant and obtaining rules, every qualification that changes the declared use, and the point at which reusable declaration, occurrence identity, assertion detail, or representation becomes necessary.

Stop using A.6.P when the direct relation and the participant meanings needed for the question are clear. For an occurrence claim, establish enough about the participants to support that predicate for the case. A request for their names requires their identities. The selected direct pattern defines or constrains that relation. Apply the relevant pattern separately to any remaining assertion, occurrence-identity, evidence, work, Bridge, description, publication, designation, or representation question.

When generic relation recovery identifies one current claim at a method, intended-work, actual-work, production, evaluation, delivery, acceptance, transfer, or receiving-use boundary, apply `A.6.P.WMR`. Its application records exactly one of four result families:

1. a direct subject-relation claim, positive or governed negative;
2. an `A.6.1` operation-application binding;
3. a local `A.15.PROD` claim or another local relation-bearing claim selected under `A.6.RCD` disposition 2;
4. a non-assertability result with the reason defined in `A.6.P.WMR:4.3`: `factually unsupported`, `missing-information`, `missing-governor`, the governing rule's inapplicable result, or `missing-substrate`.

`Missing-governor` names the affected receiving use, participants, and missing predicate or obtaining law. A known rule's inapplicable result retains that rule and its unmet applicability condition; `missing-substrate` names unavailable constructor semantics under A.6.RCD:4.2. Neither by itself calls for a new relation kind. When participant referents and the named receiving claim have been identified but no current direct relation closes that claim outside A.6.P.WMR, require `A.6.RCD` rather than improvising a relation or kind.

| Recovered question | What the reader does | Result or governing rule |
|---|---|---|
| interface, port, signature, participant, field, parameter, or representation-position wording | Name the actual interface-side object and the direct claim needed next; keep any schema field or representation position separate from that object. | `A.6.RSIR`, then the pattern defining the interface-side claim |
| basedness or dependence on an explicit base | Name the actual dependent, base, and direct relation; apply that relation's predicate and stop when the readable assertion answers the receiving use. Add scope, time, evidence, a reusable declaration, or occurrence identity only when the selected predicate or one named receiver needs it. Include a blocked overread only when it passes F.19's plausible-reader test. | `A.6.6` |
| service, server, provider, SLA, API, delivery, connection, entitlement, or access wording | State the decision, explanation, design choice, or action that depends on the phrase, then use A.6.P:4.11a to name each subject or relation in a readable sentence. The branch is a wording-use recovery rule, not a service kind or case record. | `A.6.P:4.11a`, then the pattern defining or constraining each recovered claim |
| sameness, correspondence, export, alignment, mapping, or substitution between locally interpreted values | Use A.6.9 to distinguish designation of one value, an operation, and a cross-local semantic-correspondence claim. Designation and an operation stay with their direct rules. For a semantic-correspondence claim, name the exact F.17 endpoints and the claim the next task needs; apply F.9 only when their interpretation bases differ. Shared spelling or the presence of a mapping artefact or Card alone does not establish the Bridge. Its asserted content and grounds can be examined under the direct Bridge rule. | `A.6.9` for disambiguation, then the defining rule for the recovered claim; `F.9` for a current Bridge question, `C.2.1` only for a separate claim or description, and `A.6.RCD` only after the participants and needed relation claim have been identified but its governing predicate is missing |
| `integrity` wording — first question | Ask what the sentence lets the next reader do. Does it make a whole, part, structure, or coverage claim; characterize or measure something; or use evidence to support an assurance claim? The word `integrity` selects none of these branches by itself. | Test each material reading separately. Retain any ambiguity and stop only the use that depends on resolving it. |
| `integrity` as a characteristic or measurement | Identify the bearer and integrity characteristic. For any stated value, identify the scale, coordinate or level, unit and qualifications needed to interpret it. For a reported measurement result, also identify its measurement method and time stance; add an evidence pointer when the receiving use requires it. For example, `structural integrity is measured at X` takes this branch without inventing a candidate whole or parthood claim. | `A.17` or the subject rule for the Characteristic; `C.16` for a measurement; `C.16.P` while characteristic or scale wording remains unresolved |
| `integrity` as evidence or assurance | Name the claim and the evidence that bears on it; identify the reliance or assurance use when that question is current. A report called an integrity report is neither a whole nor assurance by title. | the rule for the target claim; `A.2.4` for evidence-use classification, `A.10` when a replayable source-to-use account is needed; `B.3` for an assurance claim |
| actual whole, part, structural-whole, complete, turnkey, or end-to-end claim | Name the actual bearer, participants, and direct claim. Recover a candidate whole, its boundary, and the relevant parts or constituents only when that claim requires them. If the phrase leaves the boundary or the sense of completion open, use A.6.H §§4.2–4.5. Common examples are parthood, membership, portion, phase, composition, selected structure, holon recognition, whole reidentification, work coverage, and completion; this is not a closed taxonomy. In `the assembled pump remains an integral whole`, recover that pump, its boundary, parts, and the rule that defines or constrains the whole, part, or structure claim; include a selected structure only when the receiving use consumes it. The presence of a `wholenessSituation`, bundle, or adjective alone establishes none of those claims. | `A.14`, `C.13`, `A.22`, `A.1`, `B.2`, `A.15.1`, or `A.15.PROD` as selected by the claim; otherwise `A.6.RCD` after the missing predicate is shown |
| evidence bearing on a named claim | Name the target claim, the evidence-bearing content, the evidence-use relation with its polarity and limits, and the receiving use. Add carrier identity when it matters to that use. | the rule for the target claim; `A.2.4` for evidence-use classification, `A.10` when a replayable source-to-use account is needed; `B.3` for an assurance claim |
| method/work/result/production/delivery/acceptance wording whose governor is hidden | Name the objects and the sentence needed at the method, work, result, production, delivery, acceptance, transfer, or receiving-use boundary. | `A.6.P.WMR`, then one of its four truthful result families |
| identified participants but no current direct relation for the named receiving claim | Preserve the identified participants and sentence needed next; do not improvise a relation or kind. | `A.6.RCD` |
| one work occurrence enabling, preparing, or producing for another use | Name both work-side objects and the enabling, preparing, or producing claim; do not substitute a plan, method, or package. | `A.15.1`, `A.15.4`, `A.15.PROD`, or the direct work relation |
| an episteme assertion or description | Identify the claim-bearing episteme, its EntityOfConcern, and its effective reference scheme; keep publication separate. | `C.2.1`, then `E.17` when publication is current |
| architecture wording | Name the architecture object, scope, and claim the sentence makes. | `C.30.P` |
| characteristic, measurement, comparison, or quality wording | Name the bearer, characteristic, scale or comparison basis, result, and use that are current. | `C.16`, `C.16.P`, `A.17`-`A.19`, or `C.25` as selected by the actual claim |
| palette, front, archive, shortlist, or selected-set wording | Name the selected-set object and the selection, comparison, currentness, archive, or use claim. | `G.2`, `A.19`, `C.18`, `C.19`, or `G.5` as selected by the actual object and use |
| quantum-like relation or probe wording | First recover the ordinary direct relation; only then state the remaining probe, frame, order, export, or state-representation claim. | the pattern defining the ordinary relation first; `C.26` only for the residual quantum-like claim |
| mathematical tuple, graph, arrow, function or other formal representation with an unresolved use or transfer question | Name what the mathematical object represents or might represent. For a term or connection, try to recover how it was obtained and where it could be used (A.6.3.RT §4.1). What would it mean in the subject? Check that reading against the definitions and what could be observed there. Show which inference the mathematical relation warrants, in which direction, and which distinctions or alternatives it hides. Use an adequate local calculation directly when no such question remains. Any excluded use follows F.19's full guard test. | `C.29` for the separate mathematical-lens question; `F.9` only for a separately claimed semantic Bridge |
| designation after ontology is settled | Recover the object and relation first, then state why one durable designation is needed. | `F.18` |

##### A.6.P:4.11a - Recover service/access claims through their rules

What must the reader decide, do or explain? State each claim on which that depends in one plain sentence. Name the subject or relation, the rule or pattern for the claim and what to do next. Add a separate C.2.1 assertion with `ClaimGraph` identity only to carry or compare that claim independently.

**What does “service” name here?** A provider may mean the offering, its eligibility conditions, participation, a way of working or a particular delivery. A software operator might mean a running process, deployed component, endpoint, application, host or cluster. Start with the use. Even where there was no request, trace where someone depends on the service. Try interrupting it on paper and follow the effects on their work. Identify any event that calls for provision, or what has to remain available throughout. For a request, find who could accept it. Trace how the result could reach the recipient. Distinguish what could stop or restart from what anyone would still owe under the terms in force. Match the claim to the relevant part of this work before treating anything as a server, a System or a particular Work occurrence.

This table is a local recovery aid. Select the rows for the actual claims and stop when their direct results answer the receiving use.

| Current claim behind service/access wording | Plain action first | Concrete rule |
| --- | --- | --- |
| What the offering promises a consumer | State the promised outcome, eligibility, access description, and acceptance content that the present decision uses. Check which terms apply and whether this consumer meets them. | Use one `U.PromiseContent` episteme under A.2.3. Open a further subject, action, or result claim only through the row and predicate that govern it. |
| Provider or consumer participation | Name the participation meaning, admitted participant, and participation predicate needed now. If the same claim also needs a work-facing System classification, name its local system-role kind under A.2; if assignment identity matters, cite the assignment occurrence and its declared `U.SystemRoleAssignment` species. | Use the pattern that defines the participation relation. Add A.2 classification or A.2.1 assignment only when that separate identity matters. |
| Individual duty, recommendation-as-duty, or prohibition | State the actual bearer, direct commitment predicate, modality, referents, scope and time, constitutive rule, and required instituting basis. Test any responsibility claim separately through its direct domain predicate or return the missing governor. | Use one obtaining A.2.8 `U.Commitment`. |
| A communicative offer, approval, revocation or other instituting act | Identify the actual communicative occurrence and its participants; a grant or duty mentioned in the sentence does not by itself establish such an act. | Use A.2.9 `U.SpeechAct` for the communication; test any resulting grant, commitment or delivery under its own relation. |
| Permission, non-prohibition, exercise, non-violation, or conflict | State which permission-side question is current and name the bearer or beneficiary, action specification, normative-frame edition, ClaimScope, qualification or validity window, and obtaining case facts that the result needs. | Use the A.2.8.PER result. |
| Deployed software, equipment or another bearer, access point, delivery entity, or proposed physically embodied arrangement | Name the process, component, endpoint, host, application, cluster, front desk, equipment, arrangement, or other referent and state the claim made about that entity. Preserve an arrangement proposed by the source; do not replace it with one convenient endpoint before evaluation. | Use A.1/A.1.SCR only when the repaired claim depends on whether that entity is a `U.System`. |
| Reusable way of requesting, connecting, repairing, providing, or delivering | State the reusable way of doing. | Use one `U.Method` under A.3.1; handle its description and any dated enactment in their own rows when those claims are current. |
| API, interface, access procedure, runbook, or other description | Name the claim-bearing description and what it describes. | Use C.2.1; use `U.MethodDescription` only after A.3.2's same-individual membership test, and add publication or specification use only when current. |
| Intended delivery, connection, repair, or provisioning | State the intended action or outcome. When the claim coordinates possible future Work, recover the plan content that A.15.2 requires. | Use A.15.2 for a `U.WorkPlan` meeting that membership condition; actual performance remains a separate claim. |
| Actual service provision, request handling, connection, provisioning, repair, or delivery | State the actual action directly. When the account deliberately asserts a particular dated `U.Work`, recover each actual performer through A.13, then use A.15.1 to admit the occurrence and name its Method, extent, and containing System. Add F.6 only when this service account also consumes assignment-bound attribution; its absence or failure alone leaves independently admitted Work intact. If the same finding questions an admission premise, recheck that premise and its dependent conclusions. | Use A.15.1 for the separately claimed `U.Work` and only direct Work relations that obtain. |
| What the recipient did with a result of the service | Identify the choice or operation in which the result could have mattered. What reached the recipient in time, and how did they use it? A delivery record can leave the second question open. | Follow that contribution under A.15 §4. Use A.6.P.WMR §4.3 for the claim about the recipient's work. |
| Capability to provide or sustain service or access | Name the holder, work or result, conditions and attained bounds; recover the support whose currentness matters. | Use the qualified holder-ability claim and separate fit comparison under A.2.2. |
| Ticket, case, log, measurement, evidence, or evaluation | State the particular claim carried or supported and any decision that relies on it. | Use C.2.1 for the episteme, A.2.4 for first evidence-use or status-use classification, and the direct pattern for each measurement, evaluation or result claim. Use A.10 when the source-to-use account must remain replayable. |
| Promise use, outcome delivery, fulfilment, or acceptance | State the relation claimed and its participants. | Use A.2.3 relations when their conditions hold, plus separately governed evaluation, result, delivery, or acceptance relations used. |
| Current status, connectivity, entitlement, delivery, acceptance, exposure, or another subject relation | Name the bearer and direct relation or characteristic asserted now. | Use A.19.SPR while the state wording remains unresolved; otherwise use the pattern that defines the asserted relation or characteristic, adding Work only for a dated performed occurrence. |
| No direct relation states the claim you need | Keep the participants and write the sentence needed for the decision. Can you establish it by combining facts already available? | Use §4.11 and A.6.RCD. Preserve the local claim when its grounds hold. If the claim remains open, state the reason. Use `missing-governor` only for an absent governing rule. |

**Which claim needs recovering?**

- **“My service stopped.”** Did provision cease, did equipment or software become unavailable, or did delivery fall short of a promise? Establish each claim separately from the evidence for it.
- **“Which services do we provide?”** Name the offerings or promise contents being compared and any provider assignments that are current. Open performed Work or fulfilment only when the question needs those claims.
- **“How is this service provided?”** Distinguish the Method, the procedure or API description and what actually took place. For a particular dated `U.Work` apply A.13 and A.15.1.
- **“Restart the service.”** Which process, host or other bearer should restart, under what rule?
- **“The service says the replacement passed.”** Who set the tasks and chose the comparison? Who implemented the rule? Which checks ran and who, if anyone, used the result? Trace the contributions under A.15 §4. For example, a display says “all passed” whenever every visible report records a pass. The last failing report disappears. Did the customer drop a task, or did the provider withdraw a report? Compare the required tasks with the ones still reported before relying on the display (A.6.3.RT.OE §4.5).

**Back to the wording.** A call, visit, connection, route, restart, deployment or change of scale can help identify the access point or delivery bearer. An endpoint can be just one part of the delivery system.

**Example. Which offer covers this customer?** For “We sell internet access”, trace the offer to the terms quoted to this customer and the period they cover. Suppose they identify `PromiseContent-IA-18`. What connectivity outcome and acceptance terms does it offer? To establish reliance for `Customer-18`, check which terms cover that account and whether it qualifies. Establish provider and consumer participation separately. Apply A.2 or A.2.1 if the decision also needs a classification or assignment. If the proposed whole is `InternetAccessArrangement-CA17`, evaluate that arrangement. Keep `ProviderGateway-2`, `HomeRouter-18` and connectivity status distinct. A credential alone leaves any grant to be established under A.2.8.PER. Distinguish the connection Method from its procedure or API description. `ProvisionConnectionPlan-18` describes intended work. Suppose an execution report identifies `ConnectionEstablishmentWork-42` as the dated occurrence. Check status, measurement, evidence, evaluation, delivery, fulfilment and acceptance under their respective rules as needed.

**Physical repair shop.** “The repair service is delayed.” Where should I leave the machine? Identify the front desk or other intake point. What performs the repair? Identify the workshop or equipment. Who bears responsibility? State the responsibility claim, its actual participants and the conditions under which it holds. A provider label or assignment alone leaves that open. Distinguish the promise to the customer from a commitment to meet a deadline. Use the rows above for the repair Method, procedure card, actual repair, fulfilment or acceptance.

**Where to stop.** The table introduces no common service kind or record. Use A.1.SCR only if the answer depends on whether the bearer or arrangement is a System. Use A.1.STM when a recovered result matters to use of a named project system of interest. Identify an occurrence when the decision needs its identity. Reserve `missing-governor` for an absent rule.

The selected predicate, its obtaining rule, and the current facts determine the result.

##### A.6.P:4.11b - Recover pattern-governance and pattern-routing shorthand

Treat "pattern X governs/owns Y" as under-specified language. Recover `Y` and ask what X contributes: does it define a predicate, constrain a use, supply a test, describe a method, or only serve as a citation? State that contribution in ordinary prose. Add a C.2.1 assertion or `ClaimGraph` only when a named downstream use needs claim identity. A pattern id may remain as a locator for that content. If the sentence asserts actual formal-premise use, use A.6.RCD to derive or test the needed claim. If it asserts membership in or selection by a reusable signature, use A.6.0 to test that criterion under the signature's laws. Attribute any actual action, ownership, or authority claim through the direct relation that establishes it.

Likewise, "return/route/send/exit to the pattern for the next question" is procedural shorthand unless an actual relation is current. If work should continue, state the condition or unresolved question and look for a pattern by the action still needed and what it acts on. If those words lead nowhere, [search by what the practitioner has and where the work stalls](https://fpf.tools/E.11.FIND:4.3). Check when the pattern applies, then follow its instructions from what the reader has. Name the pattern and the step or result it supplies. Preserve a real work, control, communication, API/tool, transport, graph, source/carrier, access, mathematical, or admitted B.4.1 route relation when that is the sentence's subject.

Ordinary instructions may say that an agent “uses” or “applies” a pattern. Expand that wording only when the claim depends on the identity of the actor, Method, description, dated Work, result, Transformation, or transformation-flow structure; then distinguish those objects using A.3.2, A.15.1, A.3.4, or the applicable flow pattern. A displayed sequence of pattern descriptions may describe a Method or constrain a separately admitted transformation-flow structure; establish any separately claimed Work, Transformation, or flow under its direct pattern.

#### A.6.P:4.12 - Lexical guardrails

Overloaded words are diagnostic entry points, not relation kinds. In Tech or normative prose, `same`, `synced`, `linked`, `connected`, `anchored`, `grounded`, `supported`, and similar words cannot substitute for an unnamed direct relation or claim family. `Bind` and `rebind` remain name-binding or relation-specific vocabulary and are not generic relation-change verbs. A Plain gloss is admissible when its direct reading and the next applicable rule remain recoverable.

`E.10` is the pattern for the trigger scan and `E.10.ARCH` the shared wording-use recovery architecture. `F.18` is the pattern for durable name selection after the governed object is known. A.6.P does not maintain a second trigger registry or mint one specialization for every repeated word.

