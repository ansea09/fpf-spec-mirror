---
chunk_kind: "child"
pattern_id: "E.11.DSG"
pattern_title: "Architectural Reference"
section_id: "E.11.DSG:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/E.11.DSG/E.11.DSG__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.11.DSG — Architectural Reference"
  - "E.11.DSG:4 — Solution"
line_start: 133189
line_end: 133379
dependencies:
  - "C.2.1"
  - "C.2.P"
  - "C.20"
  - "E.11"
  - "E.11.PFP"
  - "E.11.PUA"
  - "E.11.PUR"
  - "E.17"
  - "E.24.PUB"
  - "E.4"
  - "E.4.PFAD"
  - "E.4.PFR"
  - "E.9"
  - "F.9"
  - "G.11"
  - "G.5"
  - "G.5-6"
keywords:
---

### E.11.DSG:4 - Solution

Develop the account of the named whole under section 4.1, preserving the explanations needed to understand and adapt it.

For a problem-led entry, write the practical answer first. State the recognizable situation and question, then say what each returned item is and what it contributes: an available result of its own kind and supplying product, a MethodDescription used to select or perform its Method, direct-source evidence for a named claim or decision, or a named unavailable result with its blocker and retry.

State maintenance only when it changes the answer. End the entry with the ordinary stop or return. Add identity, relation, evidence, warning, or reliance detail only when it changes the answer's truth, the reader's choice, or a named later use.

When an account cites a basis or directs readers to another contribution, use E.8:4.2.2.2 to make the purpose clear in ordinary prose. Preserve the difference among an explanation already given, an available result, material to apply, and a contribution still unavailable. This distinction does not make every relation between frameworks an application instruction or require a label beside every address.

#### E.11.DSG:4.1 - Identify the explained whole and the account's boundary

Start from the language assembly selected under E.4 and E.4.PFAD. Identify what the whole enables and which constituents and connections it contains. For a Suite, recover its composite discipline under C.20, constituent DPFs, whole-forming connections and outside suppliers. For FPF Library, recover the relations among Core, Suites and standalone frameworks without inferring disciplinary parthood from their use or co-publication. A useful outside contribution remains outside unless its separate part relation is established.

Identify the architectural-reference episteme under C.2.1 by its claims, subject and effective ReferenceScheme. Its claims include the whole's purpose and architecture, intended readers and questions, answers and gaps, and sources and conditions needed to use them. Its scheme resolves the named whole, constituent and external frameworks, Methods, results and relation words. A title or a folder supplies a locator, not those distinctions.

Keep the architectural reference as a support unit of the explained whole when their readers, content change and publication boundary agree. Give it a separate product boundary only when readers need to use, cite or revise the account independently. If continuity across independently managed editions matters, E.4:4.2.5 supplies the product-series distinction. This publishing choice does not make the account a subdiscipline or a constituent DPF.

Establish publication, availability, currentness and maintenance only to the extent claimed. An author, locator or recent date does not establish a maintaining System or a commitment to future updates. A stale Reference can cease to supply a reliable route while the Suite and its constituent Methods remain directly usable.

##### E.11.DSG:4.1.1 - Explain the architecture and its reasons at this level

Explain the working problems served by the whole, the contributions of its constituents and the connections that make their use coherent. State shared assumptions, combination conditions and limitations that are not recoverable from one constituent alone. Give the synthesis of sources and SoTA grounds for this arrangement, including alternatives and tradeoffs that help readers choose or adapt it. Show how a condition on the whole can change what the reader can conclude or do next. Use a case if it helps the reader make that judgement.

Use the substantive questions in E.11.PFP:4.7 for a framework account; for a different whole retain the questions that its promised use needs. A short entry and exact constituent returns can spare a familiar reader repetition, but a locator does not supply an unwritten shared explanation.

Identify the whole the account explains, then choose where to publish it. In a one-file framework, embed that framework's architectural reference as a named unit. In a multi-file language, give readers an account of the language as a whole and make the constituent accounts reachable.

For example, an Engineering Suite Architectural Reference explains the Suite's composition; the FPF Library Architectural Reference explains its relations to other Suites and standalone DPFs.

Neither source-file boundaries nor generated website pages create additional explained wholes. Use the full qualified title at the unit's entrance and an unambiguous shorter mention within it; a generic heading `Reference` alone does not identify the subject.

Keep the account's **referential index** recoverable: who speaks, to whom, about which language, and for which reader action. In an Architectural Reference, its author explains the named language to its users. They need to understand how the arrangement works, what it enables, how to use its contributions and why it was chosen. Resolve wording such as 'we', 'you', 'here' and 'this framework' from that position. Identify the reading purpose, not a person's profession: a framework developer selecting a Method is a user in that passage; when the explained framework itself teaches framework development, its developers are its practitioner users.

Distinguish that explanation from instructions for constructing or revising a pattern language. This pattern and the applicable E.9, architecture and authoring patterns address that development work. A Reference can explain a constraint on valid use of its language; state whom it constrains, under which conditions and from which governing pattern it follows. A sentence about what the authors selected does not by itself impose an obligation on users or future authors.

Publish the architectural decisions realized by this language and the reasons needed to understand and use them. The architectural reference can be their public statement, not merely a summary of a private record.

Keep chronology, superseded decisions, review correspondence and release logs in the corresponding project's documentation. E.9 develops and records a substantive decision; a decision record is not historical by its kind. The public account retains the operative choice and its useful grounds.

Use the Reference to explain how a Method serves the whole. When practitioners choose a Method in its own right for a recurring task, give it a full pattern ([E.4.CM §4.5](https://fpf.tools/E.4.CM:4.5)). The Reference can include that pattern or point to it. If readers need several Methods together, show what each contributes to the decision, how to choose a sufficient combination and where one needs another’s result. Keep that reasoning available when a course also teaches the choice.

##### E.11.DSG:4.1.2 - Make current decisions understandable and revisable

Organize the account around the architectural questions that matter to users of this language. A reader may need to understand a boundary before choosing a Method. The same explanation can let that reader challenge the boundary and propose a change; it need not teach the work of developing the next framework edition.

Give such a decision a recognizable title and section address. Connect related decisions: a choice of field boundary can determine which Methods are constituents, which are suppliers and what a Method for the whole still has to obtain. A list of isolated decisions cannot replace the account of that whole.

For a decision needed to understand, combine or revise the language, make these answers recoverable:

1. **Question and conditions.** What would the choice let the reader achieve or overcome? Which competing forces shape it?
2. **Selected arrangement.** What is constituted or separated, which relations hold, and where are they realized in the language? Distinguish the selected architecture from a proposed alternative or an illustrative case.
3. **Grounds and alternatives.** Why is this arrangement useful under those conditions? Compare the serious alternatives that could change the choice, with their sources and limits. An unexplained preference or reference to an inaccessible DRR supplies no rationale.
4. **Consequences and revision.** What can readers obtain with this arrangement, what does it cost or leave unresolved, and which Methods or connections depend on it? Explain what changed condition would justify reconsideration and what related claims would then need examination.

Answer these questions together in prose, a comparison table or a diagram. Keep the grounds for the architectural choice available without the cases that illustrate its use. The questions can share a passage. Each decision need not have its own ADR.

Section titles should name the architectural issue or choice; E.11.PFP:4.7 supplies the framework-wide content functions, and section 4.2.1 supplies the addresses. Keep a shared premise once and return to it from the decisions that use it. The reader should not have to assemble the whole from repeated miniature forms.

A decision can define the architecture of this published language without imposing a universal rule on all disciplines or frameworks. State any normative requirement with its actual scope and return to its governing pattern. Conversely, an explanatory form does not make the language's declared composition an optional opinion. Claims about the discipline still need their C.20 grounds; publishing a decision does not create those subject-side relations.

An architectural pattern can supply a result the reader needs. Under E.4.CM §4.5, complete an existing account where it already explains the construction. Give a separately useful recurring Method its own E.8 pattern in Core, a DPF or the Suite according to its subject.

An architectural-reference publication may carry that pattern if its full body, identity, reader use, entry and authoritative source remain explicit under E.11.PFP. Otherwise return to its existing full body.

Distinguish a domain architectural Method used by the language's practitioners from a Method for developing the language itself. Reusability alone does not place the latter in a user-facing account. Sharing a carrier does not turn ordinary explanatory sections into normative authoring Methods.

A record explaining why this language selects one architecture is not automatically a new pattern; E.9 and the applicable architecture and authoring patterns supply the development Methods.

First derive a way to use the language from the public account, its reachable sources and the preparation it assumes. Starting with the practitioner’s question, show what calls for this language, how to select and connect its contributions and why a change in a relevant architectural condition could alter that use. Where the choice would need an unstated premise, supply its grounds or state the limit.

An informed change proposal supplies an additional test of that understanding. A user who questions the arrangement should be able to identify the decision, the challenged premise, a meaningful alternative, its expected gain and the connections it could affect. This requires neither private authoring history nor a mandatory issue form. It does not replace the account's user-facing purpose with a Method for changing the framework.

#### E.11.DSG:4.2 - Make the public minimum immediately useful

Make the account noticeable from the ordinary entrance to the explained language. A reader who does not know that an architectural explanation exists must be able to recognize its purpose before searching for its title. In a README or equivalent entrance, offer a prominent, ordinary-language question such as “How is this language organized and why?”, link directly to the account, and state what it explains.

Place that choice where readers first choose how to enter, alongside the route to a known Method. A link buried among filenames or offered only as an extra worked example does not communicate that purpose.

Start at the first choice of route with the practitioner’s question and preparation. Which words there identify the whole, the question about its arrangement and the way to its explanation without prior knowledge of the Reference title? Follow those directions. Show also how to reach a familiar Method directly. To establish what readers actually noticed, look first for evidence of their choices before anyone supplied the title, destination or a search phrase that gave away the choice.


Make the facts needed to identify and use the architectural reference recoverable before the reader chooses an entry. An embedded account can use the containing publication's identifying information and ToC. A separately carried unit exposes the necessary information at its own entrance:

- the qualified architectural-reference title and a locator; identify an exact edition when the receiving use depends on it;
- intended readers and practical use, with the edition date when it changes identification or use;
- a status or warning when it changes the reader's continuation, with the grounds and as-of basis needed for any currentness claim;
- a direct entry to the account of the explained whole, with constituent and external contributions distinguished; and
- a table of contents that locates the architectural account, useful question-led entries and their supplying explanations without implying a mandatory order.

The edition date says when this edition was constituted. It is not a changing currentness claim or the date of every publication occurrence. Show the author when attribution, trust, contact, reliance, or source return changes what the reader should do. A byline does not identify the Reference maintainer, suite maintainer, publisher, or authority.

Every problem-led entry keeps this small visible core:

```text
recognizable situation and practical question
first useful answer or honest blocker
available result, MethodDescription, direct-source evidence, or named unavailable result needed now, and what each contributes
ordinary stop or return
```

Add a DPF product series' or edition's state, field promise, detailed locator, applicability, evidence, availability, dependency, compatibility, warning, author, or claim-local reopen condition only when it changes the choice, truth, stop, return, or named reliance.

State a boundary shared by the entries once at Reference or section level. Do not repeat empty fields or turn ordinary architectural decisions into pattern-index entries. Use section addresses for the account. If the publication also carries declared E.8 patterns, retain their distinct entries and full bodies under E.11.PFP.

**Will readers have to take a lesson to get the answer?** Start with the question a practitioner brings to the Reference. What must they establish, do or decide first? Can they tell how and why from that entry? If the entry gives a conclusion without its grounds, restore the reasoning. Try the work without the worked cases. Give direct access to any shared explanation and show how to use it here. Keep the assumptions that could change the choice in view. Follow the branches and shared steps until the reader has a sufficient answer. If readers can begin with different parts of the work already done, [which contributions can serve them together](https://fpf.tools/E.11.DSG:4.4)?

At Reference level, state whose information need is served, how the publication is presented and made available, how readers return to its sources, and where later review or retirement is decided. Future revision or continued availability requires a separate commitment.

##### E.11.DSG:4.2.1 - Give each answer a stable address and a recoverable extent

Use the architectural-reference unit's declared key and give each substantive heading a stable section address, for example `Engineering.Reference:2` and `Engineering.Reference:2.1`. These are `SectionRef` values for the unit, not PatternIDs or a framework identity.

Keep one qualified unit title, a contents entry for every substantive heading, and a final `<ReferenceKey>:End` boundary.

In an embedded account, use the containing publication's ToC rather than add another one. A structural Contents heading needs no section address. Use nested contents entries to make the answer hierarchy visible and every substantive heading reachable.

Make the heading levels express the actual containment of the answers. In a Markdown carrier, a complete addressed section includes its own text and child sections up to the next heading of the same or a higher level, or the document's end boundary. The numbers and heading hierarchy must agree; a number alone does not change the returned extent. Place examples and variations under the explanation whose answer they develop. An independently retrieved example returns to any parent or related explanation needed to interpret it.

Keep an established SectionRef when only the heading title changes. When moving a section beneath another parent requires a different hierarchical path, assign its current SectionRef and record the correspondence in the publication or access maintenance material.

Update maintained links to the current section. Preserve former returns in each access route that claims that continuity; do not reuse a former address for another answer or place a migration history in practitioner prose.

Give a new answer an unused address even when inserting it before an established one. Where renumbering is unavoidable, qualify the paths by edition and distinguish returns to earlier answers. Preserve saved heading fragments through facilities of the chosen publication form.

For Markdown, follow E.8:4.1.1 and update maintained links to the corresponding native heading. Resolution of a carrier fragment does not establish that another access route can resolve the former SectionRef. If a route cannot preserve a return, identify the replacement and the affected reliance before claiming continuity.

Check the full contents and complete returned sections, including their children, in each selected presentation or access route. Successful title search establishes findability for that query; stable identity and complete extraction need their own evidence.

#### E.11.DSG:4.3 - Keep lookup Work and the answer separate

An agent doing lookup Work may use a Reference edition directly or with assistance. Ordinary use alone does not establish a Method, assignment, operation application, evidence, or authority. Identify those objects only when the claim needs their direct rules.

An ordinary answer may remain readable conversation. Persist one only when review, reuse, publication, or later reliance needs an addressable result.

For an answer that must be persisted, first identify the exact practical-question episteme `Q`. Then identify the answer episteme `A` under `C.2.1` as `<claim content = J_a, EntityOfConcern = Q, effective ReferenceScheme = R_a>`.

`J_a` states the answer, exact Reference edition used, every returned resource or blocker, and what each does in this answer. `R_a` resolves those values and the use-specific relation words. This is an ordinary episteme, not a new lookup-result kind.

Say directly what each returned item does. For an available result, name the result's actual kind, supplying product and edition or current state, receiving use, and any currentness or availability condition that can change that use. State maintenance only when it changes the answer.

For a MethodDescription, name the described Method and how the reader uses the description; do not present its expected result as already obtained.

For direct-source evidence, name the supported claim or decision and the source limits. For an unavailable result, name the blocker and retry condition.

Recommendation, alternative, dependency, compatibility, and co-listing remain separate claims and create none of these stronger relations.

#### E.11.DSG:4.4 - Test sufficiency and each item's necessity

What must the reader be able to establish or decide from this entry? Identify the result, preparation and range in the commission. For a request to find one usable combination, try the work with what readers already have. Where they would have to guess, describe what is available and what the next operation requires. Use those words to look for a resource that supplies the missing step or its grounds (E.11.FIND §§4.1–4.4). Follow it to the point of use. Can they obtain and use the contributions together, with the time, help and access they can count on? Check the resulting combination against the requested result and the sufficiency rule (E.11.PUR §4.3). If asked for the smallest combination or for all eligible alternatives, establish what makes a resource eligible. Track which eligible resources the search or a general bound covers. When the entry exposes only part of that range, a sufficient set found there can still be used. State the range within which any stronger conclusion follows.

**What can we put in one entry for readers with different starting points?** For each reader, ask [what they can take as settled](https://fpf.tools/E.8:4.2.1.1). What in their work could lead them to the explanation? At each choice, including the choice of where to read next, find a step that works across **all** the situations the reader cannot yet tell apart. Follow every possible result. Include what the entry itself lets them distinguish ([E.11.FIND §4.5](https://fpf.tools/E.11.FIND:4.5)). If the reader cannot tell which task they face, work out how to proceed on all of them together. In the calculation below take as one requirement all the work that needs one joint solution. For each sufficient way, what must the entry supply beyond what those readers already have? Keep alternatives. One reader may need nothing more.

Suppose you can meet the requirements independently, combine the contributions freely and add material without spoiling a sufficient answer. Pick one sufficient set of additions for each requirement. [Put the sets together](https://fpf.tools/C.40:4.2.10). Count a contribution once where the same account serves everyone who needs it. If one answer will do, stop when you have one that works.

For **all** the minimal common selections, take a finite collection of materials. Cover all the requirements, listing them or showing why the ones you examine settle the rest. For each, find every sufficient set from which nothing more can be removed. Combine one set per requirement in every possible way. Discard duplicates and strict supersets. Why does this suffice? Every adequate common selection contains a sufficient set for each requirement. Shrink each set as far as possible. Their union still serves everyone and lies inside the original selection. So if that selection was minimal, the union is that selection. If you cannot decide sufficiency, limit the finding to what you can establish.

**Could an addition give away a decision?** First fix how, when and to whom each contribution would be shown. For each way to proceed, identify what readers need to see and what you must keep back. Show that the way works for every allowed selection of the remaining material, including [what the selection itself reveals](https://fpf.tools/C.40:4.6.1). Otherwise narrow the conditions. With the presentation fixed you can always specify a working selection exactly by listing everything to show and everything to withhold.

Choose one such way per requirement. Collect all the contributions to show, and separately all those to withhold. The same disclosure required and forbidden under the same conditions rules out **this combination**. Otherwise find one permitted selection that meets both lists. With independent use, that selection works for everyone. To rule out any common selection, cover all the ways readers could succeed. Any working selection would itself give a compatible choice for every requirement.

Can you change who gets an explanation or when? The same words can settle a choice before a first attempt and teach the reader how to check it afterwards ([E.23.CDI §4.2.1](https://fpf.tools/E.23.CDI:4.2.1)). Try the revised order from the start. Could whoever provides the help tell when to give it? If readers share limited help, [can they all get it in time](https://fpf.tools/C.39.SMS.MP:4.2)?

To test one deletion, remove the item, keep the other resources and conditions fixed, and judge whether the promised result is still available. Report which deletions defeat this particular combination. Before shortening an entry, work back from each finding and decision the practitioner owes, including a change of course. Which difference would alter the conclusion, its grounds or the choice? Locate where the reader could notice it, including cues in ordinary work. Remove the proposed material together. Can the reader still find the right contributions, connect them and justify the result? Restore a missing connection in the answer. Where learning is also promised, keep practice and feedback separately accessible (E.11.PFP:4.4).

Call a sufficient combination **minimal under inclusion** if no proper subset suffices. Single deletions settle that question when sufficiency is monotone under adding eligible items. Then any sufficient proper subset would fit inside a sufficient set obtained by deleting just one item. Otherwise a smaller subset may work even though every single deletion fails. An engagement can accept either a trio or a solo and decline a duo. To claim a sufficient combination is the **smallest**, give the size criterion and establish that no smaller in-scope combination, including an alternative outside this set, suffices. For a short complete list of resources with a decisive test, try combinations in increasing order of size. Stop at the first sufficient one if one answer will do. Under the monotonicity condition above, you can find an inclusion-minimal subset of a sufficient set in one pass. Try removing each item in turn, keeping it out if the remainder suffices. A failed removal cannot succeed after further deletions, since putting those other items back would then have worked too.

Return the strongest supported conclusion. Keep a sufficient combination while its minimality is open. When sufficiency itself remains open, name the missing premise. For a Reference compare the effort of locating, understanding and applying the answer, including any extra retrieval caused by shortening it. A shorter entry can make consultation more costly.

Distinguish resources included together from alternatives retained for later choice. When justified all-member inclusion needs a selector-facing `JointUseSet` declaration, use `G.5-6 DeclareSetResult` with the identified members, named use and current inclusion basis. The resources retain their own kinds; this declaration does not perform their selection.

#### E.11.DSG:4.5 - Return to the full Methods and refresh the affected answers

The architectural reference supplies the current account of the explained whole, with exact returns to inherited explanations. For a Suite it distinguishes constituent DPFs from the external frameworks that a question happens to use. It also identifies the supplying edition, Method or result whenever that difference can change the answer. A reproducible comparison may pin an assembly and constituent-edition selection; ordinary current use needs a reliable current return, not a history of editorial decisions.

When any supplying account, including Core, changes, compare the contribution used by the answer. Follow a correction in a worked application back to the advice in the entry. Under what other conditions could that advice fail? Start also from the work the Reference undertook to support ([F.0.2.RC §4.4](https://fpf.tools/F.0.2.RC:4.4)). Where did the answer stop? What could the reader previously leave out, and why? Look for other ways to obtain what was missing (§4.4). A new source can now supply it even if the entry never cited that source. Where the answer depends on several contributions, try using them together even if only one changed. Start at the first choice the change could affect. Can the people or agents responsible still obtain and use what they need in time? Follow the change through the later decisions that depend on it. Refresh the answer if the Method, conditions, result, evidence, applicability or availability changed materially. A new layout need not change the answer; a stable URL does not prove stable content. Use E.4.PFIP for preservation across reconstructed publications and E.4.PFR for a genuine edition dependency or compatibility claim.

When a DPF moves or a former pattern is divided, return to the full current Methods that supply the required results. Preserve a distinct result only where its explanation still exists. A list of successor titles, an empty redirect pattern or an old locator cannot stand in for lost content. Update maintained links and test their destinations and complete returned sections in the selected publication form.

If the field boundary or constituent relation changes, return that architecture question to E.4:4.2 and E.4.PFAD. Do not keep a false membership statement because an older Reference printed it. A Reference can show the newly supported arrangement without claiming that a publication edit itself transformed the discipline.

When an answer loses a required contribution, name the missing result and its consequence. Offer a direct known DPF route when sufficient, a bounded qualified alternative when supported, or an honest stop. An unavailable Reference does not prohibit direct DPF use. An unavailable constituent publication does limit the Suite's claimed usable coverage; neither fact erases the discipline.

#### E.11.DSG:4.6 - Distinguish expression, derivative, edition, and product

Another layout, carrier, rendering, or faithful expression of the same exact claims under the same scheme presents the same Reference episteme. A translation or other derivative that changes claims or effective scheme is a distinct episteme with an exact source-to-use path under `C.2.P`; when meanings cross schemes, test the `F.9` Bridge and bounded use separately. Title or provenance alone establishes no `EpistemeEditionRelation`.

A language-specific derivative stays within the same Reference product only while it uses the same intended readers and use, access rule, warning rule, later-review rule, and retirement rule. A separately established maintenance relation changes product identity only when the identity rule says so. If a language community needs a different current state or any of those rules, select another Reference product.

A comparison across Suites can belong to the FPF Library Architectural Reference. Give it an independent product identity only when its use and change boundary justify that choice under E.4:4.1.

