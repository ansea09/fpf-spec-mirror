---
chunk_kind: "child"
pattern_id: "A.6.C"
pattern_title: "Contract Unpacking for Boundaries"
section_id: "A.6.C:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.C/A.6.C__005_solution.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "A.6.C — Contract Unpacking for Boundaries"
  - "A.6.C:4 — Solution"
line_start: 17122
line_end: 17281
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.2.3"
  - "A.2.8"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.6"
  - "A.6.B"
  - "A.6.C"
  - "A.6.P"
  - "A.7"
  - "B.3"
  - "E.10"
  - "E.17"
  - "F.12"
  - "F.18"
  - "U.Commitment"
  - "U.PromiseContent"
  - "U.SpeechAct"
  - "U.Work"
keywords:
  - "A.6.B separately classifies the claim"
  - "MVPK no-new-semantics"
  - "OPTIONAL or authority-looking wording is ambiguous"
  - "atomic L/A/D/E rows"
  - "commitment or grant"
  - "dated Work"
  - "description and publication"
  - "four-question contract lens"
  - "gate"
  - "marking it informative does not settle the claim"
  - "obtaining versus representation"
  - "promise content"
  - "recommendation-as-duty or prohibition enters D. When MAY"
  - "retain it as bounded source wording with that uncertainty"
  - "separate result and evidence"
  - "speech-act Work"
  - "the visible keyword alone does not establish its object or whether an individual relation obtains"
  - "use the A6-AW-* choices in A.6.B §4.5. If its object or meaning remains unresolved"
---

### A.6.C:4 — Solution

Use the four questions to recover the claims made, then classify them through A.6.B. In interpreting a passage, preserve the relations it actually asserts. In deciding what an order has settled, establish the additional connections needed for the decision from the governing terms and the evidence.

#### A.6.C:4.1 — Four questions for contract-like boundary wording

When unpacking contract-like wording or deciding what the terms and acts together establish, ask the questions that bear on that use. A question may yield zero, one, or several atomic claims. Add corresponding rows only when stable reuse, decision, audit, dispute, or cross-face projection needs the Claim Register; the question itself is not a bundle part or direct-object kind.

1. **What was promised?**

   * The promised value or effect (the promise *content*) in the intended scope.
   * In FPF terms (A.2.3), **`U.PromiseContent` is promise content**, distinct from an execution event or an obtaining individual commitment.
   * **Prose head rule (normative).** When referring to `U.PromiseContent` in normative prose, authors SHALL use the head phrase **promise content** (or **service offering clause** or **service promise clause**) and SHALL NOT rely on the bare head noun *service*. If the surrounding text also talks about endpoints, systems, and operations, apply **A.6.P:4.11a** only when the current relied-on use hides which concrete subject or relation is meant; examples include a service access point, service delivery system, or service-delivery Work occurrence. Mere proximity to those words creates no additional claim or recovery duty.
   * **Recommendation:** when commitments, gates, evidence, or MVPK faces need stable citation of the promise content, give it a stable local ID (e.g., `SVC-*`) to prevent paraphrase drift.
   * **Claim-classification discipline:** keep meanings and definitions of the promised behavior in **L**. A generic prescription about that behavior is a separate **D** claim about its normative source and applicable rule content. If an actual System or separately governed party has that duty, state a separate **D** claim about the `U.Commitment`, plus any `A-*` and `E-*` references needed by that claim.

2. **What was said, published, or instituted?**

   * **Speech-act Work:** when the passage asserts a particular communicative act, apply A.2.9 to establish its `U.SpeechAct <: U.Work` occurrence. An ordinary source attribution or publication reference can suffice when no such occurrence claim is needed.
   * **Description/publication:** identify the utterance episteme and any publication occurrence, form, rendering or carrier whose identity changes the current claim or use.
   * One speech act or a combination **may** institute or update a commitment or strong grant only when the context policy recognizes the acts in that arrangement and the subject pattern's obtaining conditions are met.
   * Published utterance descriptions can carry L/A/D/E-classified claims. Identify any actual speech act and institutional effect separately under their subject rules.
   * **World-side obtaining rule (normative).** The predicates defined in A.2.8 and the cited context policy decide whether a commitment obtains; the predicate defined in A.2.8.PER together with that policy decides whether a strong grant obtains.

     Apply the instituting rule to every required contribution. Under A.2.9 a duty or grant can require one joint declaration or several distinct acts. Another basis for a commitment needs a subject pattern that admits it and gives its occurrence rule.

     Preserve the participants, scope/window, current policy, and any revocation or supersession conditions. A Claim Register row, utterance description, publication, carrier, or identifier creates or proves neither relation by itself.

     For a commitment, a cited fact is constitutive only when the identified rule makes that fact current and the pattern for that subject supplies its test. Publication or approval may establish a publication/status relation only through that relation's predicate and obtaining facts.
   * **Representation and reliance rule (normative).** In a boundary model you **MAY assert or rely on** a commitment or grant only through a separate atomic claim that identifies the `U.Commitment` or `GrantedPermissionRelation@Context` occurrence and cites its predicate, `SubjectPatternLocator`, participants, scope/window, and the currentness or evidence required by that use.

     Cite the applicable policy and the commitment’s instituting basis or the act or combination that instituted the grant. For a right conferred directly by a standing rule, cite that rule and the qualifying facts. Check terms on joint action against the parties acting together (A.2.8.PER).

     Never infer the relation from `Publish`/`Approve` wording, a document, carrier, or completed-looking record alone.

3. **What governance or permission-looking claim exists?**

   * A generic prescription states what one policy or other normative episteme requires; it does not create an individual duty bearer or commitment occurrence.

     A claim that one actual System or separately governed party has that duty instead cites one separately obtaining A.2.8 `U.Commitment`. Here the normative episteme may be a contract, SLA, protocol, or policy, and the generic claim also states where its rule applies.
   * When you use the model to assert or rely on an individual obligation, recommendation-as-duty, or prohibition, write a separate atomic D claim whose direct object is that separately obtaining `U.Commitment`.
   * For permission wording use the [A.6 `A6-AW-*` rows in A.6.B §4.5](https://fpf.tools/A.6.B:4.5). State the right in D. Give the entry predicate its own A claim. For E distinguish what actually happened, any finding and how it was established. Use an exercise relation only for a grant.
   * **Individual-commitment checklist (use only for the individual branch):**
     * identify one `U.Commitment` occurrence and the separate D-claim or `CommitmentAssertion` about it;
     * select exactly one actual bearer branch: an admitted `U.System` or separately governed party;
     * name non-empty duty referents, any actual counterparties, normalized modality, scope, and validity window;
     * cite the current constitutive policy, its individualizing rule, and the actual instituting basis required by that rule;
     * cite a system-role assignment only when that rule uses the assignment as an applicability ground—the assignment is neither bearer nor duty; and
     * add evidence-claim or carrier references only when the receiving reliance or adjudication needs them.
   * **Permission-branch pointer:** cite the selected `A6-AW-*` row, its A.2.8.PER object when applicable, and that atomic claim's quadrant. Preserve the object's own schema, participants, and references; do not reuse the commitment checklist.
   * A commitment is not “the spec text”: an utterance description carries the statement, while `U.Commitment` is the separately obtaining relation described by that statement (A.7 and A.2.8).
4. **What happened, what followed, and what supports reliance?**

   * **Work:** For one dated `W : U.Work`, recover through A.13 the Systems credited at the scale claimed. Use A.15.1 to admit that occurrence from the performance, enacted Method, extent and containing System. Evidence of timely delivery may settle the receiving question while the individual who made it remains unknown.

     Add an A.2.1 assignment reference and F.6 only when this account or a receiving use expressly consumes precise assignment-bound attribution through the same obtaining A.13 assignment; F.6 identifies neither the assignment nor the performer.

     Missing or failed F.6 alone leaves independently admitted Work intact. If the same finding questions a premise consumed by A.13 or A.15.1 admission, recheck that premise and its dependent claims.
   * **Result or consequence:** for each result asserted or needed, use its own `A.15.1:4.6` ground. Look for an A.6.1 application/result binding or independently obtaining `WorkResultRelation`, A.15.PROD production branch, A.3.4 change, evaluation result, subject-specific delivery/transfer relation, or acceptance relation. Distinguish a missing ground from an unasked question.
   * **Evidence:** for a current evidence-use claim, name the supporting episteme, target claim and conditions required by its direct rule; use A.2.4 for first-use classification. Make the grounds required by any receiving reliance recoverable. Use A.10 when source recovery, provenance, currentness or bounded reliance must remain replayable; identify carriers and observation conditions when they affect the claim or its use.

**Decide what the commission has settled.** Start with the decision someone needs to make. A buyer may be deciding whether to close an order. A supplier may need to know whether a correction is still due. Work from the request, the terms that took effect and the available records. If a counteroffer changed the deliverable, establish whether and when the parties adopted it. An unanswered request can be all that happened.

For each condition on the next action, find what establishes it. For an owed action or result, identify who undertook to do or supply what for whom. Ask whether the same acceptable result could be produced another way and whether anyone is owed that particular performance in its own right. A supplier may commission an expert opinion to prepare its response. The customer may require the opinion as a condition of acceptance, or may have ordered the consultation itself. Look for the term or accepted change establishing each connection. A completed check may enable a later decision by the customer. It settles acceptance itself only if the agreement gives it that effect. Trace any promises between supplier and expert on their own terms. The supplier's need for the opinion can coexist with either customer arrangement. When the composition of the performed Work matters, B.1.5.EW:4.2 distinguishes a constituent action from work that supplies a result used by another. Follow each undertaking only as far as the receiving decision requires.

Establish what counts as delivery and what counts as acceptance. Producing an item, declaring it ready, delivering it, a user learning of it, and a party accepting it can happen at different times. One notice can declare completion in one undertaking and supply the entire deliverable in another. An earlier decision can settle today's inquiry when it covers the result, recipient and conditions now at issue. If the order calls for a fresh decision, establish that it took place. If the order makes receipt at an agreed repository sufficient for acceptance, a receipt identifying the required item and deposit can settle both delivery and acceptance. An order can make acceptance effective on deposit while allowing later objections. Acceptance then holds from deposit and the right to object continues for the stated period. If acceptance instead takes effect at the end of the period unless someone objects, establish that the period elapsed and that no qualifying objection was made. An earlier decision can settle acceptance if the terms also authorise that route.

Determine how the applicable rule combines the contributions. An authorised representative can accept for several recipients. A board's rule may require a quorum and a specified number of votes in favour. A clerk can record the decision the board reached. An order can instead require distinct assents, compatible parts, or a separate delivery to each recipient. Establish the scope of the mandate, the relevant acts and the connection between them that the rule requires. The records may cover different parts or editions when the rule recognises the correspondence. For a conclusion about a class of orders, show why the rule and the combination apply throughout that class, and which facts each order must supply.

Apply the terms to the facts that can be established. If every history consistent with the terms and evidence gives the same answer, and at least one such history is possible, give that answer. If records conflict, check which record governs or whether independent grounds settle the decision. When the conflict remains unresolved and the other grounds do not suffice, leave that conclusion open. If different histories would give different answers, or the conflict prevents a conclusion, identify the fact needed, where to obtain it and when the recipient needs it. A recorded refusal or a missed binding deadline can rule out one route to acceptance. A negative conclusion for the whole order requires grounds covering every route the agreement allows for the date in question. A missing receipt can leave delivery open. An adverse assessment can itself complete an order for an assessment. Determine separately whether correction, payment or further service is due under the corresponding undertaking.

If you are deciding which terms to accept for future work, test what the recipient could obtain under all the choices those terms leave open (§4.3.1).

**For example**, an archive orders a finding aid for two reading rooms. Its acceptance rule requires each room to approve the entries retained for it and both sets to use the same index. The east room accepts its entries in draft 6. The west room accepts its entries in draft 7. Either approval can establish a local decision. Both can establish acceptance of the combined aid if the retained entries are the approved ones and the two sets use the same index, as the order requires. An edit to the index that breaks this condition defeats that combination. If the order instead delegates acceptance of the entire aid to the head archivist, that officer's qualifying decision suffices. The same two room approvals then answer a different question.

#### A.6.C:4.2 — Classification recipe into A.6.B (L/A/D/E)

After unpacking, classify each **atomic** statement using the Boundary Norm Square as defined normatively in **A.6.B** (quadrant semantics + form constraints + cross‑quadrant reference discipline). A.6.C does not redefine `L/A/D/E`; it applies them to contract-language as follows:

* **Promise content and conditions → classify by the claim.**
  * Put meanings, invariants, and metric definitions for what is promised in **L** (`L-*` in signature laws and definitions).
  * Recover what “eligible”, “covered” or “valid iff” means. A definition or declared scope remains L; an admission predicate for a named action or application is A; a finding that a particular case meets the conditions is E. A duty concerning those conditions is a separate D claim.
* **Governance and permission-looking claims → claim-specific quadrant.**
  * Put a generic contract, SLA, protocol, or policy prescription in **D** as a claim about its normative source and applicable rule content. Put an individual-duty claim in **D** only when it cites a separately obtaining `U.Commitment` under A.2.8; do not use a completed record as the relation.
  * For authority-looking wording, select one `A6-AW-*` row (A.6.B §4.5). Norm or right → **D**, admission predicate → **A**, and an actual A.21 `GateDecisionResult`, exercise, evaluated finding/conflict, or source observation → **E**. Split a predicate and an actual gate result into separate atomic claims. Cite the A.2.8.PER object only where that row requires it; the selected subject pattern or kind of direct object does not choose the sentence's quadrant.
  * If a generic prescription or individual duty requires satisfying or enforcing a gate, its `D-*` claim **MUST** reference the relevant `A-*` claim by ID or canonical location (D→A).
  * If reliance on either D branch needs evidence, cite the relevant `E-*` claim or evidence-use relation (D→E); for the individual branch, a `CommitmentAssertion` may carry that reference.
* **Performed Work → E (did it happen?).**
  * Name the A.15.1 Work occurrence and its performer, Method, extent, and containing System. Add an assignment reference and F.6 only when the claim or a receiving use consumes precise assignment-bound attribution; do not add an output or delivery field.
* **Result or consequence → E when current (what else happened?).**
  * Use the applicable `A.15.1:4.6` predicate and subject assertion for each claim of a returned value, production, change, evaluation result, delivery/transfer, or acceptance. Cite the pattern that defines or constrains that claim.
* **Evidence → E when relied on (how can the claim be used?).**
  * State the target claim and the independently established evidence-use or other direct support relation, including its polarity and limits. Use A.2.4 for first-use classification and A.10 when a replayable source-to-use account is needed. Keep the grounds required by the receiving use; identify carriers and observation conditions when they affect that claim or use.

**Keyword placement rule (canonical claim set).**
Within the canonical L-, A-, D- or E-classified claim set, BCP-14 keywords are statement operators. Classify the claim through A.6.B: a generic prescription or an independently instituted duty, recommendation-as-duty or prohibition enters D. When `MAY`, `OPTIONAL` or authority-looking wording is ambiguous, use the `A6-AW-*` choices in A.6.B §4.5. If its object or meaning remains unresolved, retain it as bounded source wording with that uncertainty; marking it informative does not settle the claim.

#### A.6.C:4.3 — “Guarantee” disambiguation

When “guarantee” leaves a consequential ambiguity, use the applicable distinction below:

* **Semantic guarantee** → **L** (“by definition or invariant”).
* **Admission guarantee** → **A** (“this action or application is admissible iff …”).
* **Governance guarantee** → **D** (“provider commits or implementer must”).
* **Operational claim** → **E** (an actual occurrence, condition or result under its subject predicate). Name Work, evaluation or observation when the claim depends on it. Retain an unresolved claim when required grounds are missing; report a negative result only when the grounds establish it. Qualify evidence support for the receiving use under §4.1, question 4.

If none fits, recover the remaining meaning before classifying it. Mark an aspiration as such only when that is what the source expresses; otherwise keep the unresolved wording and the missing meaning visible.

**“Can we guarantee it?”** Before making an undertaking, the speaker may be asking what the provider can do. Recover who chooses the result and by when (A.2.3). For a guarantee across the whole range, can the provider meet the proposed terms alongside the commitments already in force? Use A.2.2:3. When preparation precedes the choice, use C.39:4.3.4 to find which options can stay open together. A calculation can settle that question under stated assumptions. For a claim about actual capacity (E), establish how those assumptions apply to this provider at the relevant time. To tell what the provider undertook (D), find the terms in force. To tell whether it kept the promise, use F.12:4. A target or a forecast of success can leave all three questions open.

##### A.6.C:4.3.1 - Could everyone keep their promises and still leave the recipient unable to decide?

Work back from the result the recipient needs and the time by which they need it. Which parties can still choose how to meet their terms? Hold those terms fixed and vary what the parties actually do. Try to construct a case in which all of them fulfil their duties and the recipient still lacks the result. Include only combinations that can occur. If the terms require coordination, find who arranges it and when. If the parties cannot fulfil all the terms together in a covered case, resolve that difficulty first (A.2.2 §3).

**Which options could we leave one supplier?** Suppose the recipient needs an exact answer in every covered case. The other parties keep their present options. Consider a finite list of reporting options. The recipient will know the agreed list. The supplier can choose any listed option in any covered case. Assume that adding an option leaves unchanged both what can happen under the others and what the recipient can tell about each performance. For each performance, consider all the evidence available to the recipient by the deadline, including information from other parties. Include the possibility of receiving no report if the terms allow it.

1. Try each option on its own. Could two performances give the recipient the same evidence yet require different answers? Include all the choices the other parties could make. Rule out an option if such a pair exists.
2. Compare the remaining options in pairs. Could the same evidence require different answers depending on which option the supplier chose? Mark each such pair as a conflict. The proposed terms can keep at most one member of each conflict. Where the recipient always learns the choice in time, that information itself distinguishes the options.
3. Start with the options that must remain. If step 1 rules one out or step 2 finds a conflict between two of them, change the arrangement or reconsider the requirement. Otherwise try the other surviving options in turn. Add an option if it conflicts with none already kept. Every option you skipped now conflicts with one you kept. You cannot add another surviving option to this list, though a different order can give a longer list. For use, obtain a nonempty list meeting the terms and a way for the recipient to derive the answer in time. If this list is too costly to use, keep the required options and try a smaller list or other compatible choices. Failure on one list leaves the others open.

**Why pairs suffice here.** If the same evidence permits two answers, take a performance requiring each. They use either the same option or two different ones. If neither test finds such a pair over the retained options, by proof or a feasible complete check, the evidence available in each case determines a single answer (C.29.1 §4.4). For a decision with several acceptable actions, test for one action that works across the entire group of cases still possible. Each pair could share an action while the whole group shares none (A.3.3.CC §4.3.1). When several suppliers change their offers, check the combinations again (A.6 §4.7.1 and C.39 §4.3.4).

**Example of preserving a supplier's choice.** In A.6 §5.4 the reviewer needs both test results. Suppose one supplier undertakes to send the first answer. The other can meet its undertaking by sending the second answer or by saying “yes” if the answers agree and “no” if they differ. The second supplier sees both results. The reviewer knows these terms, all four outcomes are possible and both reports arrive in time. Nothing else tells the reviewer which meaning the second supplier chose.

If the first answer is yes, the second message gives the second answer under either rule. If the first is no, the same message calls for opposite readings. Either rule would work if agreed in advance. To keep both, the parties could require the second supplier to identify the rule by the review deadline whenever the first answer is no. The supplier can tell when to include that information because it sees both results.

**Return to the undertaking.** The calculation shows where the parties could change the arrangement. Find who can revise the terms or restrict which versions may run together. Before relying on a new condition, establish what took effect (§4.1). To explain a particular outcome, check what was actually sent, what arrived before the decision and which interpretation the recipient used.

#### A.6.C:4.4 — MVPK faces are not second contracts

The atomic claims for one boundary use have one canonical source; use the A.6.B Claim Register when §4.5 calls for it. Publication faces present those claims for a bounded reader and use under E.17:

* Faces may **select, summarize, and render** claims for audiences. A selected episteme's `U.View` membership separately requires E.17.0 conformance to a viewpoint.
* Faces must not add a new boundary claim; they project the existing classified claims.
* Any face-level decision-relevant or normative-looking statement **SHOULD** cite the underlying claim ID(s) or canonical location(s). A new boundary claim **MUST** be added to its canonical source before publication on a face. Informative commentary may explain source claims without adding boundary semantics.

**Keyword rule (faces).**
Each face sentence containing a BCP-14 keyword MUST cite its existing classified claim ID or canonical location and direct object. A norm or right cites D, an entry condition A, and a gate decision, exercise or finding E. Use A.6.B §4.5 for permission wording.

A face-level keyword creates no object or quadrant. If the boundary claim is not traceable, put it in its canonical source before publishing it on the face; informative commentary is limited to explanation that adds no boundary semantics.
To avoid keyword-evasion, equivalent deontic phrasings (e.g., “is required to…”, “is prohibited from…”) SHOULD follow the same claim-reference discipline even when no BCP-14 keyword is present.

You may adapt the wording for the audience. The projection **MUST NOT** change the deontic or semantic claim. Check that it preserves who chooses among the ways of fulfilling a duty and what would count as fulfilment (A.6.B §4.4). Quote the source verbatim when exactness is critical or disputed.

#### A.6.C:4.5 — A.6.B Claim Register additions (recommended)

When stable reuse, decision, audit, dispute, or cross-face projection needs a record, use the **A.6.B Claim Register** (IDs, statements, quadrant, and canonical location). A one-off local repair ends with the repaired atomic prose. When the register is needed, add only the current A.6.C fields below without creating another record or ontology kind:

* `bundleId` (optional local ID grouping atomic claims discussed together)
* `questionRef` (optional pointer `Q1`, `Q2`, `Q3`, or `Q4` to the four questions above; it selects no kind, subject predicate, or quadrant)
* `directObjectDesignation`: use `U.RelationRef` constrained to the relation family for a relation occurrence, the applicable `U.EpistemeRef` for a whole episteme, or the admitted reference kind for another independently identified entity.

     When one claim inside an episteme is the direct object, use `C.2.1 ClaimAddress`: episteme-edition reference plus intrinsic claim identity declared by that edition's ClaimGraph.

     The entity-reference branches designate independently identified objects; the claim branch designates content inside the named edition. Neither carries the designated content.
* `directObjectPatternLocator` (the pattern-description locator for the ClaimGraph that defines or constrains that direct object; it asserts no ownership relation)
* `faceRefs` (optional mapping from `PlainView`, `TechCard`, `InteropCard`, or `AssuranceLane` to where this same claim is rendered)

Each row uses the A.6.B fields for one statement, claim ID, quadrant, and canonical location. Do not create a second boundary-language record or a `Permission`, `Utterance`, `WorkEvidence`, or result-or-evidence umbrella kind.

