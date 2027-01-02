---
chunk_kind: "child"
pattern_id: "A.6.RCD"
pattern_title: "Relation Claim Derivation and Relation-Kind Admission"
section_id: "A.6.RCD:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.RCD/A.6.RCD__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.RCD — Relation Claim Derivation and Relation-Kind Admission"
  - "A.6.RCD:4 — Solution"
line_start: 26442
line_end: 26631
dependencies:
  - "A.11"
  - "A.6.0"
  - "A.6.5"
  - "A.6.P"
  - "A.6.REL"
  - "B.3"
  - "C.2.1"
  - "C.29"
  - "E.24"
  - "E.24.UK"
  - "F.17"
  - "F.18"
  - "F.9"
  - "G.11"
  - "U.Signature"
keywords:
---

### A.6.RCD:4 - Solution

Name the blocked receiving claim and participants. Reuse a current direct predicate when it can state that claim. Derive only what the selected substrate warrants. Identify reusable predicate semantics when a receiving use needs a stable rule definition, including anticipated reuse. Admit a relation kind only with its direct obtaining and occurrence-identity laws. Stop when the receiving use works.

#### A.6.RCD:4.1 - Execute the demand-first method

1. **Name the blocked use.** State the claim, check, decision, or continuation that cannot proceed, and what answer would close it.
2. **Recover participants and direct relations.** Use `A.6.P` to name the participant referents under their relation-participant meanings and look for facts or rules bearing on each participant. Trace a needed connection backwards from the conclusion and forwards from what you can establish. Where could they meet through the same participant, condition or event? Retrieve the pattern content or declaration that defines each candidate predicate and its obtaining law. Similar tokens, shared field names, or adjacent graph edges are not a base.
3. **Build the link needed for the conclusion.** Which participant must be the same in two relations? Which conditions must hold together? Which intermediate participants can remain unnamed? Choose a construction in §4.2 whose admitted semantics supply that connection. State the base claims it uses. Drop a step only if the conclusion still follows.
4. **Check the derivation and its use.** Establish that the base claims and selected constructor support the required result and that it answers the named receiving use. Reuse an adequate existing proof or check; add positive or discriminating cases when needed to establish or explain applicability or failure. Keep hidden intermediates, polarity, scope, time, and base-definition editions visible when they change the result.
5. **Select the lightest disposition.** Choose exactly one of the four dispositions in section 4.3 and stop at its stopping rule.
6. **Open reusable semantics when the receiving use needs one stable definition.** This can support planned reuse or a reference to the rule; previously observed repetition is unnecessary. Decide whether the rule concerns one subject or is parameterized across subject instances. For one subject, identify a subject-bounded compound-law episteme whose EntityOfConcern is that subject and state the reuse limit. Across subjects, identify the reusable predicate definition itself as EntityOfConcern; that episteme may satisfy A.6.0 U.Signature membership before relation-kind admission, but it is not a RelationSignature.
7. **Open kind admission only when occurrence semantics are consumed.** A derived kind needs a direct subject settlement with obtaining, applicability, base dependencies, and a non-optional occurrence-identity rule. For a primitive candidate show why the accepted constructions lose a distinction needed in practice. Seek two admissible situations agreeing on all inputs available to these constructions but requiring different conclusions. Every construction determined by these inputs gives the same answer to both. If the inputs distinguish all the required answers, can you express the answer using the allowed operations? For a finite calculation list every admissible case and participant assignment, every permitted starting predicate and every constructor. Tabulate each predicate’s answer and applicability throughout the list. Keep the participant positions and their types with each table. Apply the constructors to all eligible combinations of tables. For each new table keep one expression that produced it and try the enlarged collection again. This works when there are only finitely many possible typed tables and the tables determine both whether each construction is allowed and its resulting table. A match gives the expression. If no new table appears, even the outermost operation of any longer expression can only combine tables already covered, starting with the predicates on the list. A missing table then rules out every expression in this family. State which inputs and constructors the argument covers and apply §4.3.

When a separate note helps the live decision, use the applicable prompts below:

```text
A.6.RCD working note:
  blockedReceivingUse:
  participantMeanings:
  candidateBaseRelationClaims:
  selectedSubstrateAndEdition:
  constructorSemantics:
  positiveCaseIfNeeded:
  discriminatingFailureCaseIfNeeded:
  receivingUseReplay:
  disposition:
  predicateDefinitionModeIfCurrent: subjectBounded | reusableAcrossSubjects
  predicateDefinitionEntityOfConcernIfCurrent:
  subjectBoundReuseBoundaryIfCurrent:
  directSubjectSettlementIfKindCurrent:
  stopOrReturn:
```

The note is a pattern-local prompt. A filled, claim-bearing use is an episteme under `C.2.1`; the printed shape is not a new record kind, `RelationSignature`, relation kind, or relation occurrence.

#### A.6.RCD:4.2 - Respect substrate authority

A constructor probe is usable only when the selected substrate defines its inputs, output claim, applicability, and relevant laws. The following table is a non-exhaustive set of recurring single-substrate semantic probes. It is neither a universal operator registry nor a claim that any substrate supports the whole list.

| Recurring single-substrate semantic probe | Minimum semantics to recover | Boundary |
| --- | --- | --- |
| typed restriction | the base predicate, restricted participant kind or condition, and scope | a narrower claim is not automatically a new relation kind |
| participant permutation or converse | participant correspondence, polarity, and whether the direct subject ontology treats the inverse reading as the same occurrence | syntax does not decide occurrence identity |
| composition | the base predicates, direction, order and exact shared participant at each join. Can all the links hold together under the required conditions? | A query can hide the intermediate participant. Check whether the law also works backwards before inferring a chain from its conclusion. |
| projection | the source claim, retained participants, hidden participants, and existential or other projection law | projection can yield claim content without yielding an occurrence-identity rule |
| conjunction | all conjuncts, their common applicability, and one truth condition for the compound claim | co-truth does not create a cross-subject relation kind |
| negation or complement | the substrate's closed-world, open-world, constructive, probabilistic, or other negation law | absence of a base assertion is not automatically a negative relation fact |
| transitive or path closure | admitted edge relation, direction, path rule, zero-length policy, cycle policy, and subject structure | check what each edge permits in the subject and whether each step can extend the path already taken. A path can witness reachability under those rules. Its drawing alone identifies no relation occurrence. For a transfer, establish separately whether anything actually travelled |
| aggregation | the population or collection, grouping rule, aggregated value, aggregation operator, empty or duplicate treatment, scope, and applicability | an aggregate or scalar summary does not silently become a relation predicate or occurrence |
| probabilistic operator | the event or sample space, random variables or events, probability operator or model, conditioning, threshold or decision rule, applicability, and uncertainty boundary | a probability, likelihood, or posterior does not silently become a relation predicate, and shared event labels do not bridge algebras |

**Can I establish a route?** Fix the network and the path rule. Check that a proposed chain uses eligible links in the right direction and joins them at the same participants. If the facts are uncertain, show that the links of one complete chain can hold together in an admissible case. To claim a route exists whichever case obtains, check each remaining case. The route can differ. If someone must commit to a route before the case is known, keep only routes that work throughout the cases they cannot distinguish. For a choice made in stages check what can be learned and done at each step (A.6.3.RT.OE §4.3.1).

For ordinary directed reachability use [finite state exploration](https://fpf.tools/A.3.3.TR:4.4) on the eligible links. If a path of length zero counts, start at the source. If it takes at least one link, start at the ends of the eligible first links and keep those links when tracing a path back. The source itself can then be reached by a cycle. For a rule that depends on earlier steps include the relevant history in the state. The finite procedure requires finitely many such states and a way to find all successors.

**How do I rule out every route?** Start with the permitted starts. Add successors until no new state appears, if the finite procedure above applies. Otherwise compare a target with the starts. Try a difference that no step can overcome, such as a required crossing with no eligible link, or a quantity unchanged by each step. Test the proposed condition at every start and after every allowed step from any state satisfying it. Exhibit the resulting set or any other set containing the starts, closed under the allowed steps and containing no target state. Every possible path stays in that set. This argument can work even with extra links included to cover uncertainty. A path using those extra links needs its own justification.

**Must the route use this link?** First establish a route. Then exclude paths using the link, keeping the other conditions fixed. A surviving path avoids it. If none survives, every route needs it. To test a participant, exclude every visit to that participant, including any at an endpoint. Distinguish a necessary part of a route from evidence of an actual journey ([§5.3](https://fpf.tools/A.6.RCD:5.3)).

**Cross-algebra claim-use boundary.** For a relation between claim contents, try a local derivation or §4.5a. To establish that a decision or Work used a result, apply its premise-use, reference-use, decision-use or other subject predicate to the facts. An actual operation application may instead use its A.6.1 argument binding. If the claim remains open, say why (§0.1). A decision record may document use. Co-publication, a shared topic and the presence of the record alone leave it open.

Stop there when those independent uses close the named decision or work question. Otherwise keep both uses fixed and try varying how the results correspond. Would the conclusion still follow if a shared term referred to different participants, ranges or occasions? If the decision needs a joint condition the separate uses leave open, state it. Recover what each algebra warrants about the participants and establish the correspondence needed for this inference. Apply §§4.1–4.2 with a rule that licenses the combination, or state what is missing. Do not add a generic joint-use relation or record merely because one decision cites results from two algebras.

When a consumed result relies on an obtaining F.9 Bridge between two exact F.17 `SchemeSenseCell` values, cite that Bridge and the separate bounded-use claim; add `CL` or a loss note only when the receiving use needs it. When the result instead crosses exact ReferencePlanes, cite the applicable plane relation and policy. If both facts are current, state both under their own predicates. A cell or plane difference alone creates neither relation, and one branch never fabricates the other. A Bridge-related penalty is current only when a named B.3 assurance claim uses an applicable declared domain model, calibrated mappings where needed, stated dependencies and assumptions, and current case facts whose rule yields that penalty. It affects only the calculated assurance result for that named use; it supplies no default fold and changes no independently stated characteristic.

A local compound claim needs recoverable constructor semantics, but it does not need a separately materialized substrate document. Authors MUST name and pin the substrate when the derivation is nontrivial, intended for interoperability, used as proof, or becomes a reusable predicate definition. If no current substrate supplies the proposed operator, return a missing-substrate blocker rather than improvising a universal constructor algebra.

#### A.6.RCD:4.3 - Select one of four dispositions

| Disposition | Test | Result | Stop |
| --- | --- | --- | --- |
| **1. Existing predicate** | One current ClaimGraph supplies the participant meanings, obtaining predicate, applicability and claim family. | State the affirmative, negative or modal claim in a claim-bearing episteme. Give the facts or constituting history that support it. Use the source pattern as a locator. If the test fails or a deciding fact is missing, apply §0.1. | Stop. No synonym predicate or duplicate relation kind is needed. Satisfaction of the subject predicate makes the relation obtain. The assertion reports it. Use A.6.REL when the receiving use needs the occurrence’s identity. |
| **2. Local compound relation-bearing claim** | A substrate-admitted composition of current base predicates closes this one receiving use, and no separately reusable definition or occurrence semantics is needed. | Put affirmative, negative or rule-qualified modal compound claim content in one identified `C.2.1` episteme. An information-sufficiency or reliance assessment stays with the evaluation or evidence pattern and uses the blocker boundary in section 0.1; it is not a third predicate value. | Stop. Introduce no relation kind, `RelationSignature`, or `U.Relation` occurrence. |
| **3. Reusable predicate semantics, with derived-kind continuation only when needed** | A receiving use needs a stable definition, for example for a rule reference or repeated application. A rule limited to one subject is subject-bounded; a rule parameterized across subject instances is reusable across those subjects. | Publish one C.2.1 episteme with the branch-specific `EntityOfConcern`: the subject for a subject-bounded compound law, or the reusable predicate definition for cross-subject reuse. The latter may independently satisfy A.6.0 `U.Signature` membership. If a receiving use also needs stable relation-occurrence semantics, return a derived-kind candidate plus its proposed direct subject settlement and handle that candidate under `E.24` and `E.24.UK`, and under `A.11` when parsimony is current. | Stop at the selected definition unless occurrence semantics are named and the proposed settlement is supplied. A definition is not a kind. A.6.0 membership does not make it a `RelationSignature`; only an admitted relation kind opens that specialization. |
| **4. Primitive relation kind** | Identify the distinction needed for the action. Show that no accepted derivation preserves it (§4.1 step 7). The candidate must also have independent receiving uses plus its own obtaining, recurrence, applicability, and occurrence-identity laws. | Carry the candidate to `A.11`, `E.24`, and `E.24.UK`, and author a standalone direct subject pattern. | Stop or block if the failed derivation, lost distinction, independent use, direct pattern, or identity law is absent. A convenient name never passes this test. |

These are economy dispositions, not maturity stages. Later need can reopen a local claim or definition.

#### A.6.RCD:4.4 - Keep kinds, predicates, claims, and occurrences distinct

The admitted relation kind classifies occurrences; its direct predicate states their obtaining condition. The subject facts or constituting history determine whether the relation obtains. A claim-bearing episteme asserts affirmative, negative or rule-qualified modal content about that relation. Available evidence supports, refutes or leaves that assertion unresolved; lack of a deciding fact does not itself settle obtaining. Apply §0.1 to the unresolved claim, and use A.6.REL §4.2 if you need a count or the identity of an occurrence.

| Object | What it is | What it is not |
| --- | --- | --- |
| admitted direct relation kind | the admitted classificatory distinction over its possible obtaining occurrences | not the direct predicate, one case result, an assertion, or an occurrence |
| direct obtaining predicate | the declared test for named participant meanings under its applicability conditions | not proof that the test is satisfied in this case and not an occurrence |
| direct relation-bearing assertion | one `C.2.1` episteme whose claim family states affirmative, negative, or rule-qualified modal content about the predicate for named participants | not the world-side obtaining result and not an information-sufficiency or reliance disposition |
| obtaining direct relation occurrence | one world-side relation occurrence for which current case facts or constituting history satisfy the direct predicate; its direct identity rule exists even when no named use needs an explicit designator | not created by the assertion, evidence, a representation, or an identifier |
| local compound relation-bearing claim | claim content in one `C.2.1` episteme, stating an affirmative, negative or rule-qualified modal claim about a substrate-admitted compound predicate | not a relation kind and not a relation occurrence |
| subject-bounded compound-law episteme | one `C.2.1` episteme whose `EntityOfConcern` is the promise-content edition, subject structure, decision occurrence, or other subject to which the rule is explicitly limited | not a predicate definition reusable across subject instances, not a `RelationSignature`, and not a classifier of relation occurrences |
| reusable predicate-definition episteme | one `C.2.1` episteme whose `EntityOfConcern` is the reusable predicate definition itself and whose claims define its parameterized semantics across subject instances | may satisfy A.6.0 `U.Signature` membership, but is not a `RelationSignature` before relation-kind admission and does not classify relation occurrences |
| admitted derived relation kind | a classificatory distinction over relation occurrences, with obtaining defined through admitted base relations | not the definition episteme; it needs its own direct subject settlement and identity rule |
| admitted primitive relation kind | a classificatory distinction whose needed action-facing semantics cannot be preserved by accepted derivation | not a reward for a familiar word or notation |
| claim or derivation representation | formula tokens, trees, query paths, graph elements, tables or diagrams interpreted under the selected scheme; C.29 applies when a separate mathematical representation or transfer question remains | the presence of a representation alone is neither satisfaction, obtaining, admission nor occurrence identity; its content may express the claim and grounds |
| designator or typed reference | a name or reference associated with an already settled definition episteme, relation kind, or individuated occurrence | not one token that silently creates or identifies all three |

#### A.6.RCD:4.5 - Settle a reusable predicate definition

When a receiving use needs a stable rule definition, establish its intended reuse boundary before publishing it.

- **One subject.** If every use asks about the same promise-content edition, subject structure, decision occurrence, or other subject, identify a subject-bounded compound-law episteme whose `EntityOfConcern` is that subject. State plainly that the rule may be reused only for claims about that subject; a familiar formula does not make it portable to another subject.
- **Across subject instances.** If the same parameterized rule is intended to apply across independently identified subject instances, identify one reusable predicate-definition episteme whose `EntityOfConcern` is the predicate definition itself. If its claim graph supplies the subject and value range, Vocabulary, Laws, and Applicability required by A.6.0, the already identified episteme may satisfy `U.Signature` membership without relation-kind admission. It remains a predicate-definition declaration, not a `RelationSignature` or a classifier of occurrences.

In either branch, the definition content states:

- parameter and participant meanings;
- the base-relation claims and the pattern content or declarations that define their predicates and obtaining laws;
- the derivation rule under the selected substrate;
- claim polarity and applicability, with any scope or time arguments the rule consumes;
- base-definition and substrate dependencies plus their editions when current;
- justification of the derived rule and its applicability, with cases where needed to expose a deciding condition;
- the admissible claim use, plus a restriction on occurrence or ontology inference only when F.19's independent-ground, plausible-reader and consequence test warrants it.

If neither the subject nor the reusable predicate definition is the `EntityOfConcern`, keep the needed results as local compound claims. Do not manufacture a union concern or alternate opportunistically between the rule and a nearby domain subject.

#### A.6.RCD:4.5a - Reusable rule-content predicates stop before relation-kind admission

`RuleContentBasisFindingDefinition@R7` is the disposition-3 declaration and ordinary `U.Signature` in A.6.0 §4.6a. Its EntityOfConcern is the reusable predicate definition. Both `SubjectKind` and `RangedValueKind` are `NonemptyClaimContent` (C.2.1 §4.1.2). Both arguments of each predicate are semantic parameters. Neither occupies an A.6.5 SlotSpec. Assertions belong in C.2.1 epistemes. This requires no separate result kind, `RelationSignature`, relation kind, occurrence or registry.

- `derivedUsingRuleContent(dependentContent, baseContent)` requires an identified derivation claim and actual use of the specified nonempty base subgraph as a formal premise in deriving the dependent content under the declared inference rule or application.
- `evaluatedAgainstRuleContent(dependentContent, baseContent)` requires an identified criterion-selection claim. Establish from the evaluation or its governing record which exact base was selected as the criterion for that bounded evaluation of the dependent content.

**Which rule was used?** Recover what fixed the expected answers for this evaluation and which comparison was made. If several instructions remain possible, ask whether every one selects the same exact criterion content. The content can be known while its source remains open. Where the criteria differ, even complete agreement on the tested inputs can leave the selection open. Seek the instruction, configuration or comparison record that distinguishes them. [Whether a proposed basis would suffice](https://fpf.tools/A.6.0:4.6b) is a further question.

**Which checks ran?** For a compound criterion, follow the execution rule as well as the verdict. At each possible stop ask which steps must already have run and which could still be skipped. Establish that at least one course fits the evidence. A step common to all fitting courses ran if the execution rule was followed. Where they differ, look for a trace of the step on this occasion. Check separately which content served as a premise and [who did what with the result](https://fpf.tools/A.6.P.WMR:4.7). Compare the checks made with the checks independently required. A decisive verdict can leave some of that work outstanding. To [reconsider a rejection](https://fpf.tools/C.39.MC:4.4.1), find out whether the omitted steps could still change the answer ([§5.6](https://fpf.tools/A.6.RCD:5.6)).

**When to stop.** For a comparison, replay, conflict or reliance question, try dispositions 1 and 2 first. A subject-local assertion may already identify the defining or constraining ClaimGraph. Use R7 when the question needs its parameterized semantics, even on the first application. Evaluate evidence and later sufficiency separately. Go beyond the definition only if the use needs to identify an obtaining occurrence, for example as a comparison object or participant.

#### A.6.RCD:4.6 - Prepare derived or primitive relation-kind admission only with occurrence semantics

When a named use consumes occurrence semantics, A.6.RCD yields a relation-kind candidate and the settlement material needed for admission: a derived-kind candidate plus its proposed direct subject settlement, or a primitive-kind candidate plus its candidate standalone subject pattern. Apply the admission predicates defined in `E.24` and `E.24.UK`, and the parsimony predicate in `A.11` when that question is current. Neither a proposed settlement nor a candidate pattern locator admits the kind. For a candidate that is admitted, the resulting direct subject settlement states:

1. the classified relation occurrences and participant meanings;
2. the obtaining predicate and applicability;
3. for a derived kind, the derivation law and base-definition dependencies;
4. a direct occurrence-identity rule for identification and reidentification, including repeated occurrences when possible;
5. recurrence, cessation, and continuation conditions when those distinctions matter;
6. at least one named receiving use that consumes occurrence semantics;
7. the standalone subject pattern.

An admitted relation kind never has `identity intentionally absent`. Ordinary use can omit explicit individuation, occurrence records, and designators because no named use consumes them; the direct identity rule still exists.

A pure converse preserves one base occurrence only when the direct subject ontology explicitly says that inverse wording concerns the same occurrence. Restriction, projection, composition, closure, aggregation, and hidden intermediates require an explicit identity decision. Their syntax does not decide whether the derived occurrence inherits one base identity, is constituted as a composite occurrence, or has a new direct identity rule. If no truthful rule is available, remain at local-claim or predicate-definition level.

Before relation-kind admission, authors MAY ask A.6.0 whether a reusable predicate-definition episteme satisfies ordinary `U.Signature` membership. That declaration's `EntityOfConcern` is the predicate definition, not a candidate relation kind, and the result neither classifies occurrences nor admits a kind.

Authors MAY publish under A.6.0 a `RelationSignature` whose `EntityOfConcern` is a relation kind only after that kind is admitted. The `RelationSignature` declares reusable SlotSpecs and restates the direct laws; it does not admit the kind or make an occurrence obtain.

#### A.6.RCD:4.7 - Separate recognition from assurance

**Recognition branch for ordinary receiving use.** Ask only:

1. What receiving claim or action is blocked?
2. Who or what are the participants, and under which meanings?
3. Does one current direct predicate already state the needed affirmative, negative, or rule-qualified modal claim?
4. Otherwise, what must the relations share, and which conditions must hold together (§4.1)? Which admitted combination gives that connection and answers the question (§4.2)? Could you remove a step and still get that answer?
5. Which of the four dispositions lets the receiving use proceed now?

The ordinary branch can stop at a readable direct claim or one readable compound claim. It does not require a named substrate document, predicate-definition publication, new relation kind, signature, explicit occurrence, or designator when the receiving use consumes none of them.

To rule out a relation from an absent entry, trace how each possible occurrence in scope would have produced an entry. The entry may be necessary for the relation to take effect or may record it afterwards. Establish that every such occurrence would have left a trace this search would still find. For an assignment, check coverage of the holder, role, place and interval in question ([§5.2](https://fpf.tools/A.6.RCD:5.2)).

**Check a compound claim or proposed definition.** DPF and FPF authors verify the applicable grounds below when authoring a compound claim, reusable predicate definition, or relation-kind admission candidate, including a durable local compound claim that stops at disposition 2:

- exact base patterns, definitions, editions, and applicability;
- selected substrate and constructor semantics;
- the derivation's validity and receiving-use result, with positive or discriminating cases when needed to settle a consequential condition;
- one truthful definition `EntityOfConcern` when reusable semantics are published;
- dependency and currentness conditions;
- direct occurrence-identity and recurrence rules for every admitted relation kind;
- the representation conventions needed to recover the derivation, with C.29 only for a separate mathematical representation or transfer question;
- naming only after the definition episteme, kind, or occurrence is settled;
- A.10 when evidence reliance is claimed, B.3 for an assurance claim, A.21 for a gate result, and C.11 or the direct decision pattern for a decision result.

Passing the assurance branch does not make evidence constitutive of relation obtaining. It makes the derivation and admission decision replayable for the declared use.

#### A.6.RCD:4.8 - Stop and return

Stop at the first disposition that closes the named receiving use. Use this pattern when:

- a relied-on base relation or predicate definition changes;
- the selected substrate edition or constructor semantics changes;
- applicability, polarity, participant meaning, scope, time, or hidden-intermediate policy changes;
- the derivation becomes unreadable, computationally unsuitable, or unable to interoperate for the declared use;
- a receiving use begins to need one stable definition or explicit occurrence identity;
- a purported primitive gains an accepted lossless derivation, or a derived kind loses a truthful identity rule.

`G.11` supplies currentness, dependency closure, and scoped refresh when a relied-on base definition, substrate edition, or applicability settlement changes. Re-evaluate only affected claims and dependent kinds; do not rebuild a global relation registry.

