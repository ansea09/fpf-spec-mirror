---
chunk_kind: "child"
pattern_id: "E.24.CD"
pattern_title: "Ontic Candidate Detection and First-Use Disposition"
section_id: "E.24.CD:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.24.CD/E.24.CD__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.24.CD — Ontic Candidate Detection and First-Use Disposition"
  - "E.24.CD:4 — Solution"
line_start: 146636
line_end: 146716
dependencies:
  - "A.1"
  - "A.14"
  - "A.15.1"
  - "A.19"
  - "A.19.ECS"
  - "A.3.4"
  - "A.6.0"
  - "A.6.3.RT"
  - "A.6.5"
  - "A.6.F"
  - "A.6.P"
  - "A.6.RCD"
  - "A.6.RSIR"
  - "B.1"
  - "B.2"
  - "C.13"
  - "C.2.1"
  - "C.2.P.DR"
  - "C.22.2"
  - "C.22.PFR"
  - "C.28"
  - "C.29"
  - "C.3"
  - "C.3.1"
  - "C.3.2"
  - "E.10"
  - "E.10.ARCH"
  - "E.10.ROLE"
  - "E.17.0"
  - "E.18.1"
  - "E.23"
  - "E.24"
  - "E.24.PUB"
  - "E.24.UK"
  - "F.18"
  - "F.19"
keywords:
---

### E.24.CD:4 - Solution

Start from the work that is blocked, not from the shape of the source material.

Work through the following questions in order. If all you have is an expression, first look at a passage or task in which someone has to use it. Trace the instruction to what the next operation needs. If plausible uses would call for different claims, look for the intended use in the assignment or the work itself. Ask the recipient about the remaining difference if their purpose would settle it. Keep the use open if you can only suggest one.

1. **What must the recipient establish, decide or do?** Name the comparison, classification, publication, repair, decision, or other practical use.
2. **What is that use about?** Follow the required result back to the thing to be examined, acted on or referred to. Try changing that thing while leaving the wording in place. Name the subject, claim or source expression the use depends on. For a card, row, filename, diagram or field bundle, use §4.2.
3. **Which current pattern already governs the needed claim?** Name the predicate or judgment that would let the work proceed.
4. **What follows for the original work?** If the claim supplies the answer, give it. If it supplies one premise, establish what connects it to the other premises the recipient needs. A remaining gap can concern how the parts interact, which cases a model must distinguish, or an ordinary matter of fact. Select the disposition in §4.1 for the claim that is open.

#### E.24.CD:4.1 - Apply the first disposition that fits the case

Choose the first disposition that settles the claim you are considering. Several rows may supply different premises about the same undertaking. When the question depends on those premises together, establish how they fit and whether they suffice. The terms `situation`, `incident`, `current configuration`, `operating <system>`, and `emergency` are recognition cues, not kind names. Recover only the subjects, claims, and relations that the receiving work needs.

| Current need | Next use | Stop that follows |
| --- | --- | --- |
| The receiving use needs a governed claim or action. An existing pattern states it, or the remaining gap is a relation-bearing claim no current direct predicate closes. | Apply the existing subject pattern when it suffices. For the unresolved relation-bearing claim, apply `A.6.RCD` before proposing a relation kind. | Do not create an ontic, kind, candidate note, or disposition record. A local compound claim or predicate-definition episteme is neither a relation kind nor an occurrence; only a separately justified kind candidate proceeds through `E.24` and `E.24.UK`. |
| One exact ClaimGraph forms one claim-bearing whole about one exact EntityOfConcern under one effective ReferenceScheme. | Use `C.2.1` to identify that episteme. Other independently governed objects may be designated inside its claims without becoming extra EntityOfConcern fields or ontic slots. | If one EntityOfConcern for the whole ClaimGraph or one identity-bearing ClaimGraph cannot be recovered, keep the epistemes separate. State a collection, publication, representation, or other use relation only when its own predicate obtains; common use or co-publication does not identify one episteme. |
| Wording such as `situation`, `incident`, `current configuration`, `operating <system>`, or `emergency` groups several cues. | Recover the exact systems or holons, characteristic or state claims, actual part relations, and only the temporal or causal relations needed by the current use. Add actual `U.Transformation` or `U.Work` only when independently grounded under `A.3.4` or `A.15.1`. Use a possible-state episteme when possibility is the subject, and a separate C.2.1 description episteme only when claim-bearing orientation is current. | Their conjunction is neither `U.Situation` nor `U.IncidentSituation`. An episteme's EntityOfConcern and any grounding holon in a separately current `EpistemeEmpiricalGroundingRelation` neither identify the world-side subject nor become mandatory fields. Stop decomposition once the action-facing distinction needed by the receiving use is recovered. |
| A proposed subject exists only as an arbitrary fusion, co-presence, connected set, or chosen boundary. | Reject the bundle without forcing it through a construction record. If a constructed object survives as the current subject, apply `B.1`, `A.14`, and `C.13`, and apply `B.2` only when whole reidentification is current; recover its exact construction inputs, whole-forming relations, and identity rule. | Fusion, co-presence, connectedness, and a selected boundary alone form no durable whole. The no-mint result does not block an irreducible subject later shown to have its own identity and obtaining laws. |
| Repeated typed reasoning needs a local criterion, candidate judgment, or true-candidate set for one context slice. | Use `C.3`, `C.3.1`, and `C.3.2`. | The local kind, `KindSignature`, judgment, and optional extension stay distinct; neither a public `U.*` kind nor a classification-relation occurrence follows. |
| A card, record, table, diagram, file, or schema carries claims, is used as a description, conforms to a viewpoint, expresses an edition, represents something, or bears a form. | Use `C.2.1` to identify an episteme only when its constitution test passes. If it describes a method, structure, relation occurrence, or another subject, apply that subject's description pattern. Use `E.17.0` for actual view membership, `E.24.PUB` for publication, the subject-description pattern for its representation correspondence, `A.6.3.RT` for a representation transition, and `C.29` for an unresolved mathematical representation, transfer or reliance question. Several patterns can apply because they govern different objects or relations. | Visible shape does not identify the described subject or make any neighboring relation obtain. |
| A path, table, dashboard, schema, or other declarative form seems to authorize, dispatch, prove, prescribe, or perform something by its shape. | Use `C.2.P.DR` to name the visible expression, recover the direct object or relation, state its representation or correspondence use—or `none`—and block the unsupported action claim. | For a claim about effective authorization or dispatch, establish the act and the terms that confer that effect. A filled form might record an earlier act or contain the operative authorized entry. |
| Words such as `relation`, `slot`, `field`, `interface`, bare *role*, `function`, or `endpoint` still leave the object or claim unclear. | Use E.10.ROLE first for bare *role*; continue to A.6.RSIR when it denotes relation participation, a declaration place, an interface place, or a representation position. Use A.6.F for function wording and A.6.P or the pattern for the recovered relation. Then stop at that pattern. | An engineering word creates no subject kind, relation kind, participant, declaration, system-role kind, or assignment. |
| The subject and governing claim are already clear, but a word or phrase compresses them. | Repair the bounded wording through `F.19`; use `E.10` for any unresolved meaning. | A clearer name does not create a new subject, relation, or kind. |
| An already governed value needs a stable reusable name rather than a repaired sentence. | Use `F.18` after recovering the value, its kind and subject pattern, its effective reference scheme, and the local sense to be named. For relation-facing wording, settle any missing direct relation through `A.6.RCD` first. | A label or `NameCard` neither admits the value or a public kind nor makes a relation obtain. |
| One blocked use concerns an independently recoverable candidate, proposal, or source construct; named consumers show concrete cross-pattern duplication or disagreement pressure; and the available direct accounts leave that use open. | Open `E.24` and transfer only those detection facts. Let E.24 test identity, the minimal relation set, dependent reliance, non-duplication, declared use, and applicability limits. | E.24.CD neither requires those settlement results nor admits or rejects the ontic. A still-missing identity or relation rule can reach E.24's unresolved branch. |
| The subject, needed claim, or subject pattern cannot yet be recovered. | Keep the inquiry attached to the source expression or blocked work and name what is missing. | Do not hide non-settlement inside a candidate record, score, provisional `U.*` name, or “future ontology” list. |

When a durable public `U.*` kind is also proposed, `E.24.UK` returns its separate admission result. If the ontic and kind are both new, use the atomic co-decision already defined by E.24 and E.24.UK; neither result proves the other.

#### E.24.CD:4.2 - Recover objects hidden by a visible form

For a project card, row, schema or diagram, take a field or feature on which the work depends. For a proposed form, follow the rules for making an entry. What has to be known before it can be made? What follows whenever those rules produce that entry? For an existing entry, check how it could have arisen and, where needed, how it did. Compare what this can establish with what the recipient needs to infer. Look for another admissible way to produce the same entry with a different answer. If the answers differ, the entry alone leaves the exact answer open. Check what the recipient can establish in time from the rule, the other fields and independent sources together. If an action suffices, could one justified response serve throughout (E.18.1 §4.2 and E.24 §4)? Trace actual work where the claim needs it.

**When several forms describe related parts of the work, where do their entries meet?** Find the first decision that needs them together. Trace each entry back to the participant, item, event or relation it concerns. Check the rules for issuing and changing identifiers. What can each contributor know when making an entry? For existing entries, establish what actually happened and what the contributor knew then where the claim depends on it. What can the recipient use at the decision? Which matches would have to change together? Try another consistent way to match all the affected entries. Does it change what the recipient can conclude or do (SIE.5 §4.1.1)? If it does, find what establishes the correspondence. For proposed forms, work out how to supply that link in time. If several matches remain possible, retain unconditionally what follows under every remaining match. A needed link can be missing from every form. Use [F.0.2.OA §4.4](https://fpf.tools/F.0.2.OA:4.4) to find what the forms must let you recover or what must be established before filling them in. To decide whether its rule needs a shared definition, use §4.3 and E.24 §4.

Use the following questions only for the distinctions the work needs.

1. Which filled statements are claims, and what is each claim about?
2. Which entities or non-entity values are independently identified under their direct patterns?
3. Which predicates does the form allow someone to assert? How does each rule identify the participants? For a particular assertion, find whom or what it concerns and check independently whether the relation holds.
4. Which rules constitute the publication form? How is the content expressed, what carries it and what interpretation, if any, makes it a representation? Apply the relevant subject-description rule; use C.29 when a mathematical representation, transfer or reliance question remains unresolved.
5. Does the work need local classification of a candidate, or only a claim about an already governed feature?
6. For a suspected overread of the visible form, use `F.19`'s grounded-contribution test and state the correction that changes the needed claim or next action.

A field label is not a `SlotSpec`. `A.6.5` governs the declaration: a reusable `SlotSpec` appears only inside a `RelationSignature` for an already recovered direct relation and only when a named later use needs that declaration. A row value is not an actual relation participant merely because it occupies a column.

For a formal conflict, identify the claims, their common interpretation and the rules under which they cannot hold together. To exclude a way of working on these grounds, trace the constraints to the operations or terms that would require them to hold together. Check their meaning, units and scope. Does the conflict rule out every acceptable performance? Where different constraints apply to different alternatives, check which alternatives each conflict excludes. Retain the formal result even if its bearing on the work remains open (C.29 and §5.8 below).

#### E.24.CD:4.3 - Open E.24 when cross-pattern pressure is concrete

Open E.24 when these detection facts are recoverable:

- one blocked use or decision;
- one independently recoverable candidate entity, proposal episteme, or source-construct entity that carries the inquiry without presupposing a durable ontic;
- concrete duplication or disagreement pressure in more than one current pattern description;
- the named consumers that make shared coordination plausible; and
- what remains after checking the available direct accounts, including combinations of their claims.

Transfer those facts to E.24. E.24 tests the complete identity or constitution rule, minimal direct-relation set, dependent reliance, non-duplication, practical gain, declared use, and its applicability limits.

A missing settlement condition may lead to E.24's unresolved result; a missing detection fact instead leaves the E.24.CD inquiry open. Detection therefore does not require the author to settle the candidate before opening the settlement pattern.

If one route fails, can another subject pattern or a connection of existing claims do the work? If so, use it. Repeated words, copied fields or a useful schema can prompt inspection. Open E.24 only for the remaining gap with the other grounds above.

#### E.24.CD:4.4 - State one result and stop

A disposition for one claim can be reported in one sentence. If the request asks only which pattern governs it, naming the pattern and the decisive fact is sufficient. For a question about a practice, return what applying that pattern establishes for the practice, including a connection still to be made when the local result supplies one premise.

> For `<work or decision>`, apply `<subject pattern>` to `<exact subject or claim>` because `<decisive fact>`; next, `<action or stop>`.

When the available facts do not yet justify applying a pattern, say:

> For `<work or decision>`, leave `<exact subject or claim question>` unresolved because `<missing subject, predicate, or subject pattern>`; return when `<missing fact becomes recoverable>`.

Before adding a warning against a rival reading, apply `F.19`’s grounded-contribution test. Keep any exclusion the task itself requires and give its grounds. Use a longer explanation when the recipient needs it to decide a disputed point or to connect the result to the work in question.

Do not create an `OnticCandidateCluster`, candidate registry, scorecard, or mandatory disposition form. Continue at the applicable pattern or unresolved return; return to E.24.CD when the subject or practical use changes, or when a missing detection fact becomes available for the same inquiry.

