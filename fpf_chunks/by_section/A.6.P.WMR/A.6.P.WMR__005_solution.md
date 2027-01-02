---
chunk_kind: "child"
pattern_id: "A.6.P.WMR"
pattern_title: "Relation Recovery for Method and Work Claims"
section_id: "A.6.P.WMR:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.P.WMR/A.6.P.WMR__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.P.WMR — Relation Recovery for Method and Work Claims"
  - "A.6.P.WMR:4 — Solution"
line_start: 25935
line_end: 26157
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.15.1-A.15.3"
  - "A.15.2"
  - "A.15.3"
  - "A.15.9"
  - "A.15.PROD"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.6.1"
  - "A.6.P"
  - "A.6.RCD"
  - "C.2.P"
  - "E.10"
  - "E.10.ARCH"
  - "E.18.1"
  - "F.18"
keywords:
---

### A.6.P.WMR:4 - Solution

Treat the boundary wording as a claim about the thing named and its relation to the other participants. Find where it enters the rule, plan or work (§4.1). State that relation or the specific reason for withholding the claim. Keep claim subject, time, polarity and assertability independently recoverable when they can change the answer.

Which claims does the recipient need? Take one at a time. Replace the trigger word with the shortest ordinary sentence naming the participants and their relation or explaining why the claim remains open.

#### A.6.P.WMR:4.0 - Thin recovery core and conditional interfaces

Start from the claim isolated under A.6.P. Recover the entity, the participants in their relevant capacities and exactly one of the four kinds of answer in §4.3. Give the direct verb or the specific reason for withholding it. In particular, when a rule is missing, identify the affected use and missing definition, applicability condition or occurrence rule. Name a future definition need only if identifiable.

Keep the four distinctions in §4.2 recoverable wherever they affect the answer. Often the sentence already makes them clear. Apply other patterns only to the questions they answer.

| Additional question and applicable rule | Apply it only when | Result used here |
| --- | --- | --- |
| the rule that defines or tests the direct relation, or `A.6.1` | the relation or one declared operation application is the current question | one readable direct subject-relation claim, one declaration-local application binding, or its non-assertability result |
| `A.6.RCD` | no direct relation closes the named use, and a substrate-admitted compound claim, repeated predicate semantics, or relation-kind question is current | its lightest local claim, reusable-definition or conditional kind-admission continuation, or blocker; WMR does not reproduce the derivation or disposition algorithm |
| `A.15.PROD` | production-work participation, entity-identity inception, or production completion is explicitly the current question | one local production claim or that branch's blocker; WMR does not reproduce the branch basis |
| `A.13` and `A.15.1`, then `F.18` when naming is needed | the sentence deliberately claims a particular performed Work occurrence | the A.13 basis and independent A.15.1 Work admission at the needed granularity, or the supported neighboring object or blocker; F.6 only for a separate precise assignment-bound attribution; F.18 only for a needed durable name |
| `A.3.4` and the rule for the current transformation-composition claim | the current claim depends on an actual change or positive transformation composition | one independently identified transformation, one governed composition result, or the missing-governor or missing-substrate blocker |
| the rule for evidence use, assurance, naming, delivery, acceptance, transfer, publication, or another subject | the current use additionally needs that distinct claim | only the separately established claim, judgment, name, occurrence, or blocker; none becomes a WMR field or makes the recovered relation obtain |

#### A.6.P.WMR:4.1 - Three ordinary questions and two conditional assurance questions

| Ask | Write |
| --- | --- |
| 1. What thing is this? | Name one referent under its admitted kind. `Input`, `Output`, `Result`, `Outcome`, `Deliverable`, and `Handoff` do not become kinds. |
| 2. Relative to whom or what? | Identify the Method, plan, dated Work, application, transformation, delivery or receiving use. Split distinct claims. Keep together all participants required in the same occurrence (§5.7). |
| 3. What direct verb can be said now—or why not? | Find where the item enters the rule, plan or actual work. What would establish its part there? For production or transfer, match its identity to any records used. Could the same evidence come from a copy retrieved from storage or an item sent but never received? Write the shortest supported sentence or state the gap (§4.3). A synonym, shared time, plan row, diagram edge, or nearby record is not the deciding relation. |
| 4. Could a claim dimension change the answer? | Only then state the material claim subject, modality and extent, polarity, or recovery or support distinction. Keep them independent. |
| 5. Does a named later use need the formal governor or assurance replay? | Name the PatternID locator for the defining or testing content, `RelationKind` and relation-declaration episteme, declaration-local predicate, or local-claim rule that makes the answer checkable. Add occurrence identity, evidence, publication, or assurance only when that later use needs it. |

The practitioner stops after question 3 when the ordinary answer has one clear reading and no named later use needs more apparatus. Questions 4 and 5 inspect or reuse that answer; they do not replace it.

#### A.6.P.WMR:4.2 - Use the four claim dimensions only when they can change the answer

The four dimensions remain independent. Make a dimension explicit when two plausible values would change the sentence, the next action or the stop. When ordinary grammar already conveys the needed distinctions, use it (§5.1).

| Claim dimension | Recovered answer | Non-inference guard |
| --- | --- | --- |
| Claim subject | One reusable declaration, particular intended relation, commitment relation, or particular subject relation. | Selecting the subject decides neither whether it obtains nor its polarity, time, or support. |
| Modality and temporal extent | `generic`; `intended or planned`; `actually obtaining` at the current extent; or `historically obtained` at one past extent. State commitment fulfilment separately. | An obtaining commitment does not make the promised relation fulfilled; a past relation remains a historical claim at its governed extent. |
| Polarity | Positive or negative under one predicate, condition, and governor. | A governed negative claim individuates no obtaining relation occurrence. Absent support or missing information does not establish negative polarity. |
| Recovery or support state | `governed-and-assertable`, `factually unsupported`, `missing-information`, `missing-governor`, a rule-qualified inapplicable result, or `missing-substrate`. | This state reports whether the selected claim can be asserted; it neither makes nor prevents the subject relation from obtaining. |

**Well-formedness constraint `WMR-WF1` — orthogonal claim dimensions.** Whenever one of the four dimensions can alter the result, its value must be separately recoverable from the sentence or its immediate governed basis. No dimension supplies another. Explicit axis vocabulary is required only for a material ambiguity, comparison, assurance replay, or reusable formalization; it is not a prerequisite for every simple direct sentence.

When the proposed sentence lacks support, ask what would settle it. Check known facts against the rule, obtain the missing fact or identify the rule still needed (§4.3).

For a current commitment, name its `RelationKind`, participant meanings, extent, obtaining predicate and `SubjectPatternLocator` for its defining or constraining content. A local identifier alone supplies none of these. A general prescription alone establishes no individual duty. Use A.2.8 when claiming a duty of an actual System or separately governed party. Test fulfilment separately under the rule and facts for the promised delivery. Missing facts can leave it open. A past fact remains true at its own extent even if the relation has since ceased.

A change in any dimension is substantive. A plan does not become an actually obtaining relation because its date arrives; a later observation does not retroactively manufacture a missing relation; and stronger support does not substitute for the subject relation's own facts.

#### A.6.P.WMR:4.3 - Choose one of four truthful exits

Choose by the kind of answer the receiving use needs:

1. If one direct subject pattern or declaration defines the relation between the participants, use the direct relation exit.
2. If the claim is only that one identified operation application used or returned one value, use the declaration-local `A.6.1` binding exit.
3. If the question is production-work participation, entity inception, production completion, or another substrate-admitted local conjunction, use the local `A.15.PROD` or `A.6.RCD` claim exit.
4. If the attempted claim lacks the required basis, stop with the reason distinguished below. A known inapplicability result and missing constructor semantics also use this exit; neither is forced into a failed-fact result.

The exit determines the next action; it is not a fifth claim classification.

| Exit | Use it when | Result |
| --- | --- | --- |
| Direct subject relation claim | The direct governor supplies the `RelationKind`, participant meanings, predicate, applicability, and defining source. A positive claim has separate case facts satisfying the predicate. A negative claim uses the same governing rule with an explicit applicable non-obtaining criterion and separate facts satisfying it. | The shortest positive or negative direct sentence. A positive occurrence, assertion episteme, local id, and evidence remain distinct; a governed negative claim individuates no occurrence. |
| `A.6.1` operation-application binding | One identified application and bound value satisfy the declaration-local argument or result predicate, extent, kind, cardinality, and identity rule. | A sentence stating only the binding. It says neither that dated work occurred nor that work produced, constituted, delivered, or accepted the bound entity. |
| Local `A.15.PROD` or `A.6.RCD` claim | One local production question or another local compound question admitted by the selected substrate is current, and no new occurrence kind is needed. | The readable local claim under its base governors and the lightest sufficient disposition. |
| Non-assertability result | The attempted claim is factually unsupported, lacks deciding information or a governor, is outside a known applicability rule, or lacks the constructor semantics needed to derive it. | A sentence naming the attempted claim and the corresponding reason below. Preserve the governing rule and known facts; infer no opposite polarity or fallback relation. |

For the fourth exit, retain the distinction that determines the next move:

- `Factually unsupported`: an applicable governor and sufficient case facts are available, but the test for the attempted polarity fails. An affirmative claim uses its positive test; a negative claim uses its negative or non-obtaining criterion or closure basis. Failure of one does not establish the other.
- `Missing-information`: a fact needed to decide the applicable test or its applicability is unavailable.
- `Missing-governor`: the required predicate, applicability condition, or occurrence rule is absent. Name the participants, affected use and missing rule; identify a future definition need only when one is identifiable.
- **Inapplicable under the named rule**: available facts establish that the case is outside that rule's applicability. Return its inapplicable result, not a negative relation claim. Select another rule only when it governs the receiving question.
- `Missing-substrate`: the proposed derivation needs constructor semantics that no current substrate supplies. Name that missing constructor basis under A.6.RCD:4.2; keep independently established base claims. This does not by itself justify a new relation kind.

These are reasons for withholding the attempted claim, not five truth values or new result kinds.

For a positive direct claim, recover the kind, predicate, participant meanings, applicability and identity rule from the subject pattern or applicable relation declaration. If the pattern supplies them, no extra project declaration is needed. Check the actual participants and extent against that rule. A declaration alone supplies no case fact.

A governed negative needs an applicable criterion and facts satisfying it. If the only evidence is an absent entry, trace the route from the possible occurrence to this search. Check which events trigger recording, what survives retention and which entries the query includes. An absence rules out the occurrence only if every such occurrence would have left a retrievable entry here.

**Did this input take part?** Recover the operation and the version that ran. Match the evidence to the step in question. A declaration can tell you where to look. A run record may establish which source was read. Follow the executed operations to distinguish a contribution to the value returned from a condition that selected what to return. A change to the condition can affect which items survive even if every retained value is copied unchanged. Establish separately which changes took effect and what a subsequent operation used ([§5.2](https://fpf.tools/A.6.P.WMR:5.2)). For an implicit or replayable path from source to use, see A.10.

If all you have is the result, [work back to possible arguments](https://fpf.tools/A.15.3:4.5). First establish an actual return. Include departures from the plan and the possible absence of optional inputs. If nothing fits, resolve the discrepancy. Recover an argument value only when every remaining application requires that value in that position. Its value can be certain even when the particular invocation is unknown. To name the invocation or establish [which candidates it considered](https://fpf.tools/A.6.1:4.5.1), check those claims in their own right. For a verdict see §4.7.

#### A.6.P.WMR:4.4 - Ordinary sentence shapes

These informative shapes help draft an answer once its meaning is known. Include only distinctions needed by the receiving use. Direct-relation wording is an ordinary reading of an admitted `RelationKind` under its defining rule; an assertion id does not replace that rule. Current and historical claims need facts for their participants and extent, but the compact sentence need not repeat the supporting account.

In the following forms, expand `<related object>` into the participants and positions required by the predicate. One claim can relate several objects.

```text
Reusable declaration:
  Under <applicability>, <declaration> declares that <entity position>
  has <participant or predicate meaning>; no particular intended or obtaining relation follows.

Particular intended relation:
  <WorkPlan or other intended-work episteme> states that <entity>
  is intended to <direct relation> <related object> under <condition>;
  actual obtaining remains open.

Actually obtaining now:
  <entity> <direct relation in ordinary words> <related object>
  during <current extent>; governed by <RelationKind token> under <direct pattern or relation-declaration episteme>.

Historically obtained:
  <entity> <direct relation in ordinary words> <related object>
  during <past extent>; governed by <RelationKind token> under <direct pattern or relation-declaration episteme>.

Governed negative:
  During <extent>, <entity> did not <direct relation in ordinary words> <related object>
  under <RelationKind token>, with defining or constraining content at <SubjectPatternLocator>; <separate case facts> satisfy
  <the direct pattern's or declaration's explicit negative or non-obtaining criterion or closure basis>,
  and no relation occurrence is individuated.

Obtaining `U.Commitment`, promised relation separate:
  <U.Commitment occurrence> obtains for <actual duty-bearing System or separately governed party>, with <modality>, <referents>, <scope>, and <validity interval>;
  <current prescription>, <constitutive rule>, <rule-required actual instituting basis>, and <actual facts> satisfy the A.2.8 direct predicate;
  judge the promised relation separately under its own <RelationKind token> and <SubjectPatternLocator>. State the supported result at <extent> or the point still open.

Factually unsupported:
  Under <known governor>, the <positive or negative> claim that <relation sentence> is not assertable
  because <available facts> fail <applicable named condition>; no opposite polarity follows.

Missing information:
  Under <known governor>, whether <entity> <candidate direct relation> <related object> obtains
  is unresolved because <named deciding fact> is unavailable.

Missing governor:
  Whether <participant> <proposed direct relation> <related participant> obtains
  is unresolved for <named use> because no current definition supplies <predicate, applicability, or occurrence rule>;
  name a future pattern or declaration need only when one is identifiable. No PatternID or case fact is required for a rule that does not exist.
```

For a negative based on a missing entry, check whether the event would have produced an entry that this search would find throughout the claimed scope (§§4.3, 5.1).

A practitioner **MAY** retain the trigger word as optional Plain orientation after the direct sentence is recoverable. The direct sentence and its dimensions, not the familiar label or support state, carry the claim into planning, work, evaluation, delivery, acceptance, transfer, or receiving use.

#### A.6.P.WMR:4.5 - Composition and universal-result stop

**Invariant `WMR-I1` — ontology economy.** Recovering boundary wording does not introduce a universal input, result or handoff kind or relation; retain each recovered object and predicate under its own definition. **Invariant `WMR-I2` — transformation non-entailment.** A plan, desired state, model, description, evaluation, publication or flow representation does not establish an actual transformation merely by its presence or label. Claims and evidence in that material can support a transformation judgement under A.3.4; shared time, Work or referent alone does not.

For transformation composition, identify the proposed changes separately. Apply A.3.4 §4.2.1 to the composition question. Keep those changes and report the composition established, the condition that failed, the facts still needed or the missing governor or substrate. Apply the subject rules for contribution, compatibility and reidentification.

The blocker reaches only the composition-dependent claim; independent work, change, production, evaluation, delivery, acceptance, transfer, and receiving-use questions continue under their own governors.

#### A.6.P.WMR:4.6 - Recognition and assurance remain separate

For ordinary recognition, the first three questions and one of four truthful exits are enough. Use the two assurance questions and explicit claim-dimension vocabulary only when they can change the answer or a named later use needs to inspect it.

A practitioner **MAY** open a separate assurance branch when the receiving use additionally needs evidence, warrant, assurance, gate, currentness, publication, or reliance. Apply the relevant evidence, assurance, gate, currentness, publication, or reliance check to the direct subject claim, `A.6.1` application binding, local `A.15.PROD` or `A.6.RCD` claim, or non-assertability result together with its governor. Preserve the section 4.3 reasons and their different continuations. A missing subject rule may identify a future pattern or declaration need; unavailable constructor semantics retain their separate derivation question. Support or assurance changes neither polarity nor whether the subject relation obtains.

#### A.6.P.WMR:4.7 - Recover a result and reuse its established meaning

What can the recipient do with this result? Applying a description, accepting an entity, closing Work and relying on a later effect call for different answers. Trace the proposed use back to the step that needs the result. Which of the following claims would justify that step? Look for the fact that settles each claim you need (§4.1).

- if the statement describes what successful enactment should obtain or preserve, use A.3.1 for the Method's intended effect, or A.15.2 for the particular WorkPlan's target;
- if the same entity continues and changed, recover that continuing entity and its separately governed change;
- if a condition continued to hold, state that condition over its required extent; attribute its maintenance to Work only through the applicable maintenance predicate and its facts;
- if an entity first began to exist, or that is the question, open A.15.PROD's entity-inception branch;
- if one operation application returned a value, state only its A.6.1 result binding;
- for a measurement, identify what was measured, the values attributed to it and the information needed to interpret them, including uncertainty where material. For a comparison, diagnosis or evaluation identify the C.2.1 episteme and the basis for that judgement. If you have a verdict, trace the decision rule to its source. To infer the rule from measurements and verdicts alone, establish which rules and other grounds could have applied. Keep every explanation that could yield all the observed verdicts. Allow for errors unless correct application is established ([§5.1](https://fpf.tools/A.6.P.WMR:5.1)). If no explanation fits, revisit the readings, the range of rules and the assumed conditions of application. If several fit, compare what each would decide on the case at hand. They can settle that decision together while leaving open which rule was used.
- if an entity was delivered or transferred, use the direct delivery or transfer occurrence;
- if the question concerns fulfilment of a promise, use A.2.3's specified outcome and acceptance conditions;
- if the claim is a downstream effect, apply the pattern whose Solution answers that effect-relation question;
- if `result` names a `C.11` `ChoiceResult`, an acceptance verdict, a decision occurrence or record, or another value, entity, fact, or claim already identified under its applicable identity or occurrence rule, keep that kind and write only the direct relation current for this use.

If the selected reading lacks a deciding fact or governor, return its reason-specific non-assertability result. The word `result` does not establish one kind or relation family shared by these different readings. This does not prevent the same established meaning from recurring with different participants, including entities of different kinds.

**Reuse the meaning, then obtain the facts of this case.** A.15.PROD supplies one such repeated meaning: **a produced result of Work is an entity that first exists through that Work's governed effects under its applicable identity specification**. This is a readable summary of its local inception claim, not a new binary predicate. Keep the entity's own kind. The identity specification can differ across kinds (§5.7). The Work, specification and applicability, first-existence boundary, and Work-to-change and change-to-identity grounds remain available in each claim. Use A.15.PROD:4.3–4.5 to obtain that answer; reusing its meaning does not supply a missing fact or subject rule.

The same discipline applies to other established relations. A.2.3:8.1 defines `deliversPromisedOutcome(W, OS)` and `fulfilsPromiseContent(W, SC)`; the latter additionally tests acceptance. Their second participants are the OutcomeSpec and PromiseContent epistemes respectively, even when the promised condition concerns a physical entity. Substituting the affected thing for the specification changes the predicate. A Method's intended effect or a plan target does not by itself establish a promise or fulfilment. A.2.8 separately governs an individual duty.

For another occurrence of the same claim, retrieve its existing predicate or compound definition and retain its participant meanings, applicability and limits. Substitute the new participants and check their facts. A changed entity kind calls for the applicable identity or subject rule; it does not by itself call for a new result meaning. A different receiving question may require another relation even when the entity is unchanged.

When the same needed rule is repeatedly missing, use A.6.RCD:4.1–4.5. Reuse a direct predicate where one suffices; keep a one-use compound claim local; define a repeated compound rule once in its subject practice. Distinguish a law limited to one subject from a predicate definition reusable across subjects. The latter has the definition itself as its EntityOfConcern. Only a use that consumes the identity of an obtaining relation occurrence opens relation-kind admission. Neither repeated wording nor heterogeneous participants requires that additional ontology.

**Did the work keep a service available or a property within limits?** Name what the Method aims to maintain and when (A.3.1 §4.1). Apply the rule for that service or property to evidence covering the required occasions. If all you have are readings at the start and end, try to fit an interruption between them (A.4 §4.2). To credit the work, establish how it sustained the service or maintained the property under the applicable rule. Follow the operation through the relevant interval and check for other explanations such as an independent supply. The work may have benefited the user without producing a new object. The fact that someone performed it leaves open whether the thing they tended changed.

**Who did the checking?** Start from the verdict and the case it concerns. What property was at issue? Who chose the property, devised the test, supplied the expected answers and ran it? [Trace the criterion and the checks actually made](https://fpf.tools/A.6.RCD:4.5a) on that version. Who diagnosed a discrepancy, reached a conclusion or authorized action on it? Seek evidence of the particular comparison, inference or decision you want to attribute. The same agent may have made all these choices. Recover any [choices built into the means](https://fpf.tools/A.15:4) and what the user still had to decide. For independent checking see A.15.9 §4.1, step 5.

Several uses can draw on the same description without producing it again. A.6.1 can establish an application binding. For consultation, use in actual Work or benefit, apply the receiving subject's rule (§5.7). Obtain a missing fact or develop a missing definition (§4.3).

**Can I change the test?** [Interpret the earlier finding under the revised rule](https://fpf.tools/A.6.0:4.10.1). If I might choose any test on a known finite list later, what should I keep now? For each possible case work out the answer I will need to each test. Include an inconclusive result wherever it could matter. If two cases agree on every answer, the same report can serve for this purpose. If one answer differs, I must be able to tell the cases apart by the time I use that test.

A source that knows the answers can report the distinct row of answers or an agreed name for it. Check that the report can be made, kept and interpreted in time. With limited observations at the source or other information available later, [compare the cases that could still look alike](https://fpf.tools/C.29.1:4.4). When replacing several sources [try the permitted changes together](https://fpf.tools/A.6:4.7.1). Preserve any separate need to examine the evidence or establish participation.

For a finite, known list of yes or no tests of the same known quantity against upper limits, compare the sets of values they admit. Use this shortcut if those sets are nested. If neither of two sets contains the other, retain the answers as above. A strict upper bound rules out equality where the inclusive one allows it. If the quantity cannot take a value at that boundary, the two tests admit the same values. Keep the tightest limit met or record that none was met. Every limit looser than the reported one was met, every tighter one missed. When an answer can be inconclusive, the tightest confirmed limit alone may leave you unable to distinguish failure from uncertainty at a tighter limit ([§5.7](https://fpf.tools/A.6.P.WMR:5.7)). Keep the finite list of nested tests. Suppose the same nonempty set of possible values of the quantity applies to all of them. Confirm a limit if all fit, reject it if none fit and leave it open otherwise. Keep the tightest confirmed limit and the loosest rejected one, recording an absent limit on either side. Every looser test than a confirmed one includes all the possible values. Every tighter test than a rejected one excludes them all. Equivalent tests agree. All remaining tests must therefore be open. If the evidence or verdict rule varies between tests, return to the separate answers.

**Joint work and project results use the same subject meanings.** For jointly necessary work parts, A.15.PROD:4.5 uses their independently established A.15.1 composite Work as identity-closing Work. A.15.6:4.1 adds the qualifications for an actual project. A plan, a shared document or several contributors does not establish either whole. Once the whole and its effects satisfy the production claim, its produced entity has the same result meaning as for another Work occurrence.

Keep a part's result and its relation to the whole. Test any claim of achievement, completion, fulfilment or later effect at the extent of the whole. Composition alone licenses neither inheritance nor addition of unlike measures (§5.7).

These words can suggest a relation. Check it under the corresponding rule. One entity can appear in several claims.

| Encountered wording | Recovery direction |
| --- | --- |
| `input` | Name the exact entity and related object. Test the concrete affected-referent, resource-use, parameter-binding, constituent-supply, premise-use, reference-use, operation-argument, transformation-participation, planned-filling, or other direct relation current in the case. No input family follows. |
| `raw material` or physical `source material` | Keep the physical entity distinct from its constituent, affected-referent, consumed-resource, transfer, supply, or transformation relation. `Source` alone does not open C.2.P. |
| epistemic `source data` or `source material` | Let C.2.P recover the exact source expression, episteme, publication, and source-to-use relation; then recover the separate relation to the current method, plan, work, transformation, evaluation, or receiver. |
| `output` | Apply the `result` split above. A changed continuing entity is not newly constituted merely because it is called an output. |
| `result` | Apply the deciding branches above. Keep the referent under its own kind and write only the direct relation or binding that makes this use true. |
| `outcome` | Distinguish a downstream subject effect from a measured value, comparison, or evaluation verdict. Each has its own related object and governor. |
| `deliverable` | Recover the entity separately in each planning, commitment, delivery, and acceptance claim. Planned, produced, delivered, and accepted are not inherited from one another. |
| `handoff` | Recover the transfer work or direct transfer relation. Keep the item and the record distinct. Establish transfer, delivery and receiving use separately. Apply E.10.MOVE to an unresolved process move. |

If no direct rule fits, try the other exits in §4.3. Can you establish the local claim from the facts together? Use `missing-governor` only when a required rule is absent.

#### A.6.P.WMR:4.8 - Work-name grounding by morphology and occurrence

What does the action name denote here? Recover the Method, MethodDescription, plan item, required effect, performed Work or other referent under its own rule. A WBS element or Work Package ordinarily describes intended work, even when named for the expected deliverable. Its name can stay the same after performance. If functional wording still hides the object or relation, [recover the functional claim](https://fpf.tools/A.6.F) before attributing an occurrence.

A use that needs only the recovered method, method description, plan, structure, or other already governed value closes under that direct pattern. Only reliance on the label as one performed occurrence handles the candidate designation and required granularity under `A.15.1`.

For a deliberately asserted particular Work occurrence, recover its A.13 basis and apply A.15.1 independently. Use the established Work at the needed granularity, a supported neighboring object, or the stated blocker. A material `workContinuityPolicyRef` belongs to the A.15.1 identity judgement. If the sentence additionally attributes Work to an assignment, use F.6 with that same A.13 assignment; missing or contrary attribution facts alone do not erase independently admitted Work. Recheck any admission premise invalidated by the same finding and its dependent conclusions under A.15.1. Apply F.18 only after the occurrence is established and needs a durable name.

Any output, result, outcome, production, delivery, or acceptance wording is a separate WMR claim only while its direct relation or claim dimensions remain hidden. Once readable, apply the rule for that relation or claim; it does not become part of work identity.

A practice may already use the name for an identified Method, plan item, view or occurrence. Keep that identification. For a label on an IDEF0 box, recover the claim in the function model. Is it about a required transformation or effect, an actual transformation, a view, a method description or a position in a flow structure? Box shape alone establishes no `U.Function`. Neither an IDEF3 Unit of Behavior label nor the grammar of an action name identifies a performed occurrence (§5.4).

