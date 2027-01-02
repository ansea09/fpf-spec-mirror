---
chunk_kind: "child"
pattern_id: "E.11.PFP"
pattern_title: "Framework Publication Form Profile for Markdown"
section_id: "E.11.PFP:section-006"
section_title: "Practical-Use Cards"
source_path: "FPF-Spec.md"
output_path: "by_section/E.11.PFP/E.11.PFP__007_practical-use-cards.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.11.PFP — Framework Publication Form Profile for Markdown"
  - "E.11.PFP:section-006 — Practical-Use Cards"
line_start: 132824
line_end: 132963
dependencies:
  - "A.3.2"
  - "C.29"
  - "E.11"
  - "E.17"
  - "E.2.DA"
  - "E.21"
  - "E.24.PUB"
  - "E.4"
  - "E.4.DPF"
  - "E.4.DPF.DA"
  - "E.4.FPF"
  - "E.4.PFR"
  - "E.8"
  - "G.11"
keywords:
  - "& Search Queries"
  - "Dependencies"
---

### Practical-Use Cards

<brief introduction to the questions these cards help answer and the contributions readers will need together>

#### <card key> — <plain title>

- **Situation:** <recognizable recurring difficulty>
- **Question:** <practical question>
- **First useful result or blocker:** <smallest useful result of the named action, or the condition preventing that action>
- **Mantra:** <plain repeatable wording that retains the cross-pattern dependency>
- **Start with:** <direct PatternIDs or bounded route>
- **Stop or return:** <ordinary stop, wrong-turn return, or reopen condition>

##### Expansion for <card key>

<optional explanation only>
```

`### Practical-Use Cards` is a group inside the one `Practical entries` set, not another front door or selectable key. Omit the group when the product selects no cards.

The card's canonical structural field is `Mantra`; its value begins directly with the repeatable wording and needs no `Local`/`Long` prefix. A local reminder for one direct pattern or bounded result may remain in that pattern, an ordinary entry, or other teaching material, but it does not by itself select the richer card form. `E.11` owns this content decision.

Every selectable ordinary entry and card shares one product-wide semantic-key namespace. The product declaration assigns each key one form, so a key cannot occur as both H3 and H4. An H5 expansion repeats its enclosing card key only to attach optional explanation; it is not another selectable occurrence.

A card has zero or one expansion. Its compact portion ends after `Stop or return`; the expansion ends at the next H4-or-higher heading or the end of the group. The expansion may explain branch choices, examples, or exact result support, but cannot contain another H4 card or H5 expansion.

A product using cards declares a deterministic measure of compactness and two maxima, one for the mantra and one for the complete compact card. Choose a count that makes sense for the language. For example, the English FPF profile allows 80 whitespace-separated tokens for the mantra and 220 for the compact card. At the same count, one version may assume a prerequisite its reader has never learned.

Show how to make the first choice the practitioner faces in the work. Derive the grounds for that choice from just the short form and the declared prerequisites. Where a different first move is needed, show how to recognise when to make it. If a later decision needs a distinction that will not fit, say when to open the direct pattern or same-key expansion and defer that decision.

`E.11` supplies the comparison and recall test. The product-specific E.4 pattern declares the selected keys and forms, with the measure and both limits for cards. Validation checks structure. It cannot decide which examples readers need or whether they cover the product.

Use `First useful result or blocker` for this field in new entries. In existing publications, `First useful result or honest blocker` identifies the same field, with the same value and position; including both labels in one entry repeats the field.

This profile keeps structural field keys in canonical English. A translation may translate surrounding prose and values and may add a human-readable gloss, but it does not silently replace or reorder the field keys. A translated structural-key profile needs a separately selected recovery and checking rule. For a translation or a low-tool copy, follow the labels, instructions and returns using only the language, aids and navigation operations available there. Show how to recover the intended target and the grounds for the same first choice. For claims about actual access, check the tools in use and available evidence of how the intended readers navigated. Seek further observations when a consequential question about their use remains open.

#### E.11.PFP:4.4 - Keep support units and adjacent products distinct

A Readme, architectural reference, ToC, pattern-body collection, relation or edition note, and refresh route may be publication units of one framework product when they serve its declared use and edition boundary. Place each unit where its readers can find and use it. A separate file is a carrier choice.

Use `E.4:4.1` to decide an adjacent product boundary from the useful result and its intended use. A recipient may need to use, cite, or change a result as an identified whole, whether it appears inside a collection or through a separate carrier. State its identity, edition or current state, users, use, content boundary, and access route to the extent needed for that use. An established maintainer or maintenance commitment is not a prerequisite; record maintenance and refresh conditions when they are established and change reliance or use.

Examples include a source registry, MethodDescription collection, decision-support publication, inquiry evidence package, practitioner guide, pedagogical companion, catalogue, tool reference, access service, or inquiry programme. Their labels do not decide the boundary. Where an independent boundary is useful, point to the exact product edition or state. An annex may carry a declared snapshot or projection with a return to that product. Where ordinary framework use needs the material within the same boundary, include it as a named support publication unit.

One outer presentation carrier may expose several products. Give readers the choice at entry. For a framework with an accompanying course, can a practitioner reach the Method and its grounds without working through a lesson? Can a learner reach the practice and feedback the course promises? Each product keeps its own identity, edition or state, form, access, and any separately established status or maintenance relation. Apply this profile to the FPF, DPF, or LPF constituents. A catalogue, evidence package, guide, service, programme, or other non-framework product uses the form selected for its own kind.

DRRs, build manifests, quality runs, digests, logs, and campaign state are process or maintainer evidence by default. A selected public use can justify a separate reader product or a public explanation drawn from that evidence. Publish durable use-changing reasons in the whole account or the relevant pattern. Keep the dated decision, review, and release history in their records. When readers use a release note to find out what they can now do, point to the changed reasoning or operation and explain its effect on their work. If the change was confined to an illustration, say which step it helps them follow (E.11 §4).


#### E.11.PFP:4.5 - Check syntax and product truth at the right boundary

The deterministic part of the form check handles recoverable syntax and projection agreement:

- absence of raw HTML from the complete Markdown publication under E.8:4.1.1, while retaining literal code, mathematical notation and Markdown autolinks;
- the product-declared title and Readme H1, the compact opening, and absence of prohibited development or machine material from reader front matter;
- the required H1 sequence plus the product-declared body and reference tail;
- product-declared Readme and architectural-reference entries in the established ToC grammar, before the logical pattern index, with no generic rival mini-menu;
- one correctly addressed, content-free architectural-reference end heading at the boundary of that unit;
- authoritative index segments, aggregate current-pattern row/body bijection, distinct future-facing `PlannedCatalogEntry` rows, duplicates, and reserved support-index grammar;
- any selectable examples in one Readme set, their declared keys and forms, one occurrence per key with the heading and ordered fields in §4.3, and for cards the group explanation, common measure, both limits and boundary of any same-key expansion, and
- equality and source agreement of every optional public cue that is projected.

Check Markdown grouping with a focused source-hazard scan and a parser-backed render of the same candidate. Inspect the rendered heading outline and the block, list, table, code and link structure together. Reuse matching unchanged results. A clean mechanical result supports but does not replace the reader-visible judgement.

The product-specific check compares every visible cue with the exact edition or relation record from which it was projected and checks the product-specific body, reference tail, and any pinned compact-front shape. A syntax-valid but unresolved value fails there. A field absent from the public opening is not a form defect unless a selected reader use and product-specific rule require it.

For each of the twelve questions in §4.7, follow the public route. Derive the answer at the claimed scale from what is available there and the stated preparation, or identify the missing grounds. Start also at the individual pattern and check which answers remain available directly. Reuse unchanged answers and current matching results. This content reading belongs to the selected authoring or publication question; the common form adds no separate release procedure.

Neither check decides framework scale from pattern count. Report `pattern_count = 1` as a diagnostic. Use E.4, E.4.PFAD, E.4.DPF.DA, E.11, E.21, and the applicable subject patterns to judge whether the result is a usable pattern language for its declared field and first use.

#### E.11.PFP:4.6 - Return the form result without overclaiming

Return the exact framework edition, edition-record source, carriers checked, form units found, public-cue agreement, logical-index result, practical-entry declaration and form result, product-specific tail checked, the public answers or unresolved content questions under section 4.7, and every mismatch or unresolved ref. Say separately whether the edition, carrier, publication occurrence, availability, currentness, or framework adequacy has an applicable result. Do not infer those claims or the truthfulness of card selection from form conformance.

#### E.11.PFP:4.7 - Explain the Methods at each selected scale
Develop the practical way and its explanation for the receiving use through C.39:4.3–4.6. E.4.CM applies that general work to connected framework Methods. The publication functions below organize its public answers and add framework-specific form and placement; they are not a universal template for developing or describing every Method.

Use all twelve substantive E.8 functions as authoring questions for the whole framework and each substantive profile selected by its architecture. Answer them at the scope the publication promises. A framework may describe one composite Method through many patterns, several related Methods, or a repertoire used in different combinations. Where an exact MethodDescription claim matters, use `A.3.1` to identify the admitted Method and `A.3.2` to test the description episteme's MethodDescription membership. The number of patterns, mantras, files, or description media does not settle that identity.

The whole account connects the answers that individual pattern bodies supply. Write the shared answer once and give exact returns to inherited content. Determine those answers from the language's promised work before committing to an illustrative route.

E.8:4.2.1.3 governs the choice and continuation of examples: a connected account need not follow one project, and a successful route through one case does not establish the account's completeness. Keep explanations of significant alternatives and limits even when they require leaving that case.

At a narrower scope, state what changes in the situation, contribution, combination, evidence, result, or boundary. When an answer is missing, say which question remains open, which promised use it limits, and what remains usable.

A profile can shorten the account of a Method, describe one of its constituents, or leave open some of the choices about how to carry it out. For the third move, take a restriction you dropped and try to violate it while satisfying the remaining conditions. Derive the answer to the same question. Check whether another way of following the fuller account could give the same answer. To show that the set of answers grew, find an answer the fuller account rules out however you obtain it (B.5.MR). Allowing a second report format, for instance, changes the answer about formats. It may leave intact both the required check and the answer about when it has passed. Keep the relationships and distinctions the promised use requires.

Develop a missing instruction in the underlying account through E.8:4.2.1.1 before choosing how to present it. Then follow the promised use through the resulting publication, including any return to a supplying explanation. The reader must still obtain the input meanings, necessary operation, intermediate result and conditions needed to justify the answer or carry out the next step.

A short entry may rely on its reachable developed destination. Keep any condition a reader needs before drawing the first conclusion or acting on it. A full explanation elsewhere does not close a gap if the reader cannot find or use it under the declared access conditions.

Restore missing content at its source or repair its presentation and return, then revalidate the affected connected reading under F.19. A sound file structure or resolved link alone does not establish that the instruction survived.

| E.8 function | Question the whole or profile account answers |
| --- | --- |
| Problem frame | Who is doing what kind of work, under which conditions, and when would this language help? |
| Problem | Which inquiry, intended transformation, opportunity, or recurring difficulty needs an answer? What remains unresolved with the available approach? |
| Forces | Which competing aims or commitments, resource limits, evidence conditions or values shape the choice of Methods? |
| Solution | Which Methods and pattern contributions answer the problem? How do their results connect, which choices change the route, and where can the reader enter directly? |
| Archetypal Grounding | Which steps still work when the subject, means or conditions change within the promised range? Trace the grounds for each affected choice. Where readers need help, show how to recognise and carry out the step, including a consequential branch or limit. Use an inherited account where it suffices. Can readers still find the reasoning without the illustration? |
| Bias-Annotation | Which assumptions, perspectives, exclusions, or access conditions affect whose work the language serves and where its claims travel? |
| Conformance Checklist | Which substantive questions establish correct use at this scope? Which answers can be inherited, and which changed conditions need their own judgement? |
| Common Anti-Patterns and How to Avoid Them | Which documented failures, text-invited misreadings, or consequential neighbouring cases need a practical correction? Apply the grounded-guard rule in E.8 and F.19. |
| Consequences | For the practitioners using this language, what changes in the work named in its commission? Which conditions support that gain, what does it cost, and where does it end? When a claim draws on a worked case, what warrants its application across the claimed range? |
| Architectural Rationale | Why does this organization of Methods serve the declared use? Which serious alternatives and trade-offs explain its boundaries, profiles, composition, and reuse, and when should a different choice be made? |
| SoTA-Echoing | Which current answers and source contributions shaped the Methods and their shared architecture? What was adopted, adapted, or rejected against a serious alternative, and what would reopen that choice? |
| Relations | Which specialization, bounded-use projection, composition, reuse, dependence, or publication-grouping relations actually hold, and where does each named contribution become useful? |

When a condition governs a whole combination of Methods, give it one public statement at the scope where that combination is used. State the quantities, assumptions, or other conditions needed to apply it, and return to that statement from affected profiles and patterns. Pairwise relations remain useful, but a condition on the whole set may require a different decision. A change to that condition reopens the combinations that rely on it; unchanged local contributions remain available.

For a proposed composition, show how its contributions would produce the required result under common conditions. For an account of ongoing work, show what participants actually do and how their contributions produce or sustain that result. A constituent action can be part of a larger activity under way at the same time. If a condition of the whole changes that action, trace its effect. State the intermediate capability or shared resource the combination requires. To judge a particular deployment, establish whether it will be available where and when needed. A feasible combination can be justified directly. B.1.5.EW recovers the connection to ongoing work and B.1.5.RS examines a constituent replacement.

A DPF can describe only some of the needed constituent–whole connections: state the preparation, support and coordinating performance needed beyond its own descriptions. Reuse clear existing explanations and stop decomposition when further detail cannot change the use. Keep dependencies on earlier results where later work relies on them.

Publish the connected account as `<framework name> Architectural Reference`, the framework-level application of E.4's architectural-reference function. An all-in-one publication embeds the unit in its front matter; a multi-file framework gives it a discoverable place in that framework's assembly. Readme explains how to enter it. E.11.DSG governs the account and its useful question-led entries; this profile governs the framework's form.

Use `Reference` as this unit's address key, identifying its explanatory function. The qualified title, unit key, file and edition identity remain distinct; a preface with a different introductory function does not replace the architectural account.

For a larger language that includes this one, the corresponding Suite or FPF Library Architectural Reference explains the connections added there and returns to the framework's account. A separate source host, downloadable copy or site page does not constitute a larger language. Preserve enough rationale, source synthesis, alternatives, and worked detail for the intended reader to understand and adapt the language without its development intake or DRR. An exact inherited answer can satisfy a question; merely naming a pattern or listing source titles cannot supply missing explanation.

These are twelve content functions, not twelve compulsory new H1 sections. Each full pattern body retains its address and E.8 form. The outer Solution explains how to use the contributions together and returns to the bodies in the existing collection. It does not nest them under a new parent heading or require reading the whole account before a direct pattern use. If the public account uses the canonical function labels, prefer `Architectural Rationale`; `Rationale` remains the accepted alias defined by E.8.

A reader can start from the general treatment of Methods, enter the Method-development family, follow a specialization for constructing pattern languages, select a literature-based extension profile, and use a pattern for recovering one candidate Method. These steps can answer different questions. A publication can organize as many such entries as its readers need.

Explain the relation at each move: a profile is a bounded-use projection; specialization carries inherited content plus a delta; composition connects Method contributions; reuse makes one contribution available in several settings; a chapter or Part groups publication text. A substantive narrowing must pass `E.8:4.1.3`'s same-situation usefulness comparison.

When two entries compare models of the same subject for the same inquiry, use B.5.MR. A stricter model has at least one admissible completion, preserves everything the earlier model required of its completions, and excludes an answer to that inquiry that the earlier model allowed. Selecting another member of a family, restricting the audience of a profile or starting a different task can be useful while leaving that modelling question unchanged.

A pattern can participate in several profiles, and a profile can draw on several contributions. Describe this structure through the relations that hold.

For a mathematical view, start with the question about the language. For instance, which instructions can a reader reuse unchanged when switching profiles? For each profile identify who acts, under what circumstances and which actions the profile recommends, prescribes or permits. To compare two prescriptions, try following one in a situation covered by the other. Could an action or omission conform to one and violate the other? Check both directions. Count prescriptions as the same for this comparison only when their scope, force and permitted choices agree. Inclusion orders the sets of prescriptions but cannot distinguish profiles with identical sets. To find reusable instructions, take an instruction from one profile and work out what someone following it could do or omit under the other profile. Check its assumptions, the choices it leaves open and the result against what the second profile requires wherever you propose to reuse it. Where you offer a way to act, can the participants follow it together in every situation covered, each deciding on what that participant can tell in time? If only some choices work, identify the restriction needed. Check whether that restriction would take away a choice the second profile promises to leave to someone else. Different prescriptions can admit the same instruction. State which objects and relation you model and use the applicable mathematics. Use `C.29` only when a separate question about choosing, transferring, or relying on that mathematical representation remains.

A partial order is reflexive, antisymmetric and transitive. In a lattice each pair also has a least upper bound and a greatest lower bound. Multiple parentage or overlapping membership alone establishes neither. Keep that mathematical representation distinct from the Methods and their subject-side relations.

##### E.11.PFP:4.7.1 - Make an architectural-reference section recognizable on its own

A reader entering through search, a quotation, a link or a retrieved excerpt may see a heading without its parents. Every heading that introduces architectural-reference content therefore carries the framework's public reference code, the publication-unit key `Reference`, and its complete ordinal section path:

```text
## <FrameworkCode>.Reference:<n> - <Title>
