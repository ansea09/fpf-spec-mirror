---
chunk_kind: "child"
pattern_id: "A.6.C"
pattern_title: "Contract Unpacking for Boundaries"
section_id: "A.6.C:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.C/A.6.C__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.C — Contract Unpacking for Boundaries"
  - "A.6.C:4 — Solution"
line_start: 18329
line_end: 18512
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
  - "MVPK no-new-semantics"
  - "OPTIONAL or authority-looking wording is ambiguous"
  - "atomic L/A/D/E rows"
  - "commitment or grant"
  - "dated Work"
  - "description and publication"
  - "four-question contract lens"
  - "gate"
  - "inside faces)"
  - "marking it informative does not settle the claim"
  - "obtaining versus representation"
  - "promise content"
  - "recommendation-as-duty or prohibition enters D. When MAY"
  - "retain it as bounded source wording with that uncertainty"
  - "separate result and evidence"
  - "speech-act Work"
  - "use the A6-AW-* choices in A.6.B §4.5. If its object or meaning remains unresolved"
---

### A.6.C:4 — Solution

Use the four questions to recover the claims made, then classify them through A.6.B. In interpreting a passage, preserve the relations it actually asserts. In deciding what an order has settled, establish the additional connections needed for the decision from the governing terms and the evidence.

#### A.6.C:4.1 — Four questions for contract-like boundary wording

When unpacking contract-like wording or deciding what the terms and acts together establish, ask the questions that bear on that use. A question may yield zero, one, or several atomic claims. Add corresponding rows only when stable reuse, decision, audit, dispute, or cross-face projection needs the Claim Register; the question itself is not a bundle part or direct-object kind. Keep ordinary shorthand when its participant and relation are clear. If a decision about fulfilment turns on the means available to the bearer, establish access, ability and available help. Do the same if the governing rule makes them a condition of the undertaking. [When does a reply settle an order?](https://fpf.tools/A.6.C:5.1)

1. **What was promised?**

   * The promised value or effect (the promise *content*) in the intended scope.
   * In FPF terms (A.2.3), **`U.PromiseContent` is promise content**, distinct from an execution event or an obtaining individual commitment.
   * **Prose head rule (normative).** When referring to `U.PromiseContent` in normative prose, authors SHALL use the head phrase **promise content** (or **service offering clause** or **service promise clause**) and SHALL NOT rely on the bare head noun *service*. If the surrounding text also talks about endpoints, systems, and operations, apply **A.6.P:4.11a** only when the current relied-on use hides which concrete subject or relation is meant. Mere proximity to those words creates no additional claim or recovery duty.
   * **Recommendation:** when commitments, gates, evidence, or MVPK faces need stable citation of the promise content, give it a stable local ID to prevent paraphrase drift.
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
   * Establish a claim of responsibility under the rule that assigns it. An assignment or a duty alone need not supply that rule. If the basis is missing, leave the responsibility claim open.
4. **What happened, what followed, and what supports reliance?**

   * **Work:** For one dated `W : U.Work`, recover through A.13 the Systems credited at the scale claimed. Use A.15.1 to admit that occurrence from the performance, enacted Method, extent and containing System. Evidence of timely delivery may settle the receiving question while the individual who made it remains unknown.

     Add an A.2.1 assignment reference and F.6 only when this account or a receiving use expressly consumes precise assignment-bound attribution through the same obtaining A.13 assignment; F.6 identifies neither the assignment nor the performer.

     Missing or failed F.6 alone leaves independently admitted Work intact. If the same finding questions a premise consumed by A.13 or A.15.1 admission, recheck that premise and its dependent claims.
   * **Result or consequence:** for each result asserted or needed, use its own `A.15.1:4.6` ground. Look for an A.6.1 application/result binding or independently obtaining `WorkResultRelation`, A.15.PROD production branch, A.3.4 change, evaluation result, subject-specific delivery/transfer relation, or acceptance relation. Distinguish a missing ground from an unasked question. When an operation may be resumed or repeated, [which result is owed after which attempt?](https://fpf.tools/A.6:4.7)
   * **Evidence:** for a current evidence-use claim, name the supporting episteme, target claim and conditions required by its direct rule; use A.2.4 for first-use classification. Make the grounds required by any receiving reliance recoverable. Use A.10 when source recovery, provenance, currentness or bounded reliance must remain replayable; identify carriers and observation conditions when they affect the claim or its use.

**Find out what has taken effect.** Identify what has to be established, for whom and as of when. If a decision depends on it, who must decide and by when? Identify the terms in force and the events, if any, that triggered particular duties. Establish when each change took effect and which work it covers. Where someone made a request, compare it with those terms. Did the provider undertake anything new in response? If the provider changes, [who still owes work on cases already open, and on which clock?](https://fpf.tools/A.2.8:4.3)

Trace the finding or decision back to what it depends on and when each contribution matters. For each contribution check the terms for any undertaking to supply it and identify who owes what to whom. Check whether the terms allow a different way of providing the same result. Establish which tasks are due even if they yield no usable result and who retains each choice under the terms and how long it must stay open. A contribution can enter the work, supply a condition for acceptance and be due under a separate undertaking. Establish each connection on its own grounds. For composition of the work use B.1.5.EW §4.2. For separate undertakings see §5.4.

**Which cases are we checking?** [Derive the covered occasions from the undertaking](https://fpf.tools/F.12:4) before matching them to reports. One occurrence may give rise to several reports or leave none. Recover the event that starts each obligation and what would discharge it. When the undertaking calls for a timely opportunity to act, [trace what the recipient could still change](https://fpf.tools/C.41.OF:4.1). Distinguish the information provided, the choice it enabled and the work that followed. See §§5.3–5.4.

**Was the promised result accepted?** Compare what was promised, what the provider actually produced and what the provider declared ready. What, if anything, did the authorised party accept, and on which terms? If the results differ, find out whether the parties agreed to a substitution and what became of the original obligation. When did delivery occur? When was notice given? When did the recipient learn of the result? Check each event the rule needs. One act can have several effects.

**When did acceptance take effect?** If the rule recognises tacit acceptance, identify whose conduct counts and what made it count here. If an event by itself has the prescribed effect, establish the event and the rule. That effect alone leaves assent open. Whose conduct would express assent, even tacitly, and on whose behalf would it count? For each way to accept that the terms recognise, find the last required event or elapsed period and anything that can prevent or reverse the effect. Distinguish a condition that postpones acceptance from a right that continues after it. Use an earlier decision only where the terms allow it and it covers the result, recipient and conditions at issue. If a fresh decision is required, establish that it was made. If acceptance confers a right, when can the recipient first exercise it and for how long? See §5.5.

**Which period does the right cover?** Identify the work or results to which it applies and the dates the terms use to include them. The period covered can start before the recipient can exercise a right. What, if anything, must they do first (§5.5)?

**What exactly could be withdrawn?** Identify the act the participant wants to undo, its performer and addressee. What can that participant do alone? Whose agreement is needed, and by when? Establish which effects stand while the matter is open and after a refusal. If withdrawal takes effect, find the earlier decision, if any, that becomes open again. Check what can now be accepted, rejected or requested anew. A change in what the parties owe need not undo work already done.

Follow the result into each undertaking that uses it. Which act starts the dependent work? What must wait for which result? Redo those checks under the resulting terms, retaining what has already been settled on independent grounds. Check separately whether anyone is now obliged to repeat or correct the work. See [§5.5](https://fpf.tools/A.6.C:5.5).

When several contributions are required, match them by participant, authority, scope, edition and time. Use the rule for combining them to determine whose acts count, on whose behalf and for which parts. If the records concern different editions, establish the correspondence the rule requires. Within each possible history use only acts that occurred together in that history. Separate findings about the parts suffice only when they also establish every required connection (§5.6). For a class of orders, establish which rule and connections apply throughout the class and which facts each order must supply.

To construct possible histories, place the established events in the order the records require. Look for acts that can bring a term into effect, defeat it or undo its effects, including optional acts (§5.5). Where occurrence or timing is uncertain, compare the possible orders and times of these acts, including their absence where possible. Follow what could then happen, keeping the events consistent with one another and with the evidence. Apply the terms to each history that fits the evidence. Use the agreed treatment of missing or disputed records. Include histories of non-performance. If no history fits, resolve the conflict or use independent grounds that settle the decision. Otherwise, was there acceptance **by** the date in question? To say yes, find at least one way it took effect by then in **each** remaining history. To establish that it **still stands** on that date, find an acceptance still in force then in each history. Different routes may suffice in different histories. A negative conclusion on either question requires excluding every way it could hold in every remaining history. If the answers differ, find the fact that would distinguish them, where to obtain it and when the recipient needs it. Leave the conclusion open where the evidence does not settle it. Apply the same test to whether the order may be closed, and separately to who still owes what and which rights remain.

If you are deciding which terms to accept for future work, test what the recipient could obtain under all the choices those terms leave open (§4.3.1).

#### A.6.C:4.2 — Classification recipe into A.6.B (L/A/D/E)

After unpacking, classify each **atomic** statement using the Boundary Norm Square as defined normatively in **A.6.B** (quadrant semantics + form constraints + cross‑quadrant reference discipline). A.6.C does not redefine `L/A/D/E`; it applies them to contract-language as follows:

* **Promise content and conditions → classify by the claim.**
  * Put meanings, invariants, and metric definitions for what is promised in **L** (`L-*` in signature laws and definitions).
  * Recover the meaning of each qualifying condition. A definition or declared scope remains L; an admission predicate for a named action or application is A; a finding that a particular case meets the conditions is E. A duty concerning those conditions is a separate D claim. See §§5.2–5.3.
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
**Which words carry a requirement?** Check the drafting convention the parties adopted. When BCP 14 applies, give a listed keyword its special meaning only in capitals. Distinguish an absolute requirement from a recommendation and an option. A recommendation allows a justified departure after weighing the consequences. For an optional implementation feature, check interoperability both with and without it, apart from the feature itself. An option for the implementer is not necessarily a choice promised to a user. Ordinary prose can also impose a requirement. Recover its force from the governing text (§5.2).

Within the canonical L-, A-, D- or E-classified claim set, BCP-14 keywords are statement operators. Classify the claim through A.6.B: a generic prescription or an independently instituted duty, recommendation-as-duty or prohibition enters D. When `MAY`, `OPTIONAL` or authority-looking wording is ambiguous, use the `A6-AW-*` choices in A.6.B §4.5. If its object or meaning remains unresolved, retain it as bounded source wording with that uncertainty; marking it informative does not settle the claim.

#### A.6.C:4.3 — “Guarantee” disambiguation

When “guarantee” leaves a consequential ambiguity, use the applicable distinction below:

* **Semantic guarantee** → **L** for a definition, law or invariant.
* **Admission guarantee** → **A** for a condition of entry.
* **Governance guarantee** → **D** for a prescription or undertaking.
* **Operational claim** → **E** (an actual occurrence, condition or result under its subject predicate). Name Work, evaluation or observation when the claim depends on it. Retain an unresolved claim when required grounds are missing; report a negative result only when the grounds establish it. Qualify evidence support for the receiving use under §4.1, question 4.

If none fits, recover the remaining meaning before classifying it. Mark an aspiration as such only when that is what the source expresses; otherwise keep the unresolved wording and the missing meaning visible.

**What does a promise about running a protocol cover?** Identify who controls each branch, which effects may escape and which remaining work a handler may abandon or resume. Separate an obligation to start from one to finish. For a progress claim recover what has to happen eventually, under which assumptions on the other parties, delivery and scheduling. Is it enough that communication continues, or must a particular request be answered? A time bound requires a further argument. [Check the allowed runs](https://fpf.tools/A.6:4.7) before using a protocol property for an undertaking. A verdict on one run concerns that run. [See §5.3](https://fpf.tools/A.6.C:5.3).

**“Can we guarantee it?”** Before making an undertaking, the speaker may be asking what the provider can do. Recover who chooses the result and by when (A.2.3). For a guarantee across the whole range, can the provider meet the proposed terms alongside the commitments already in force? Use A.2.2:3. When preparation precedes the choice, use C.39:4.3.4 to find which options can stay open together. A calculation can settle that question under stated assumptions. For a claim about actual capacity (E), establish how those assumptions apply to this provider at the relevant time. To tell what the provider undertook (D), find the terms in force. To tell whether it kept the promise, use F.12:4. A target or a forecast of success can leave all three questions open.

##### A.6.C:4.3.1 - Could everyone keep their promises and still leave the recipient unable to decide?

Work back from the result the recipient needs and the time by which they need it. Which parties can still choose how to meet their terms? Hold those terms fixed and vary what the parties actually do. Try to construct a case in which all of them fulfil their duties and the recipient still lacks the result. Include only combinations that can occur. If the terms require coordination, find who arranges it and when. If the parties cannot fulfil all the terms together in a covered case, resolve that difficulty first (A.2.2 §3).

If the result is a contribution to a system, [develop the test of its use](https://fpf.tools/SYSE.2:4.3). Assume the recipient gets exactly what was promised. If the test fails, follow the contribution to the point of use. Compare what reaches that point with what the recipient needs there. Check which of the differences the terms allow, including changes in the surrounding work. Even a pass can leave the intended benefit in doubt. Compare [changing the contribution with changing how it is used](https://fpf.tools/SYSE.2:4.4). See [the measurement needed for a design decision](https://fpf.tools/SYSE.16:5).

**What must the missing party undertake?** Fix the result and the terms of the part already provided. Under what conditions does the known supplier owe its contribution? Do we have to secure those conditions, or may we get the result another way? [Compare delivery through the supplier with direct delivery in §5.4](https://fpf.tools/A.6.C:5.4).

For a guarantee conditional on the known supplier keeping its terms, start with all situations covered by the whole. Exclude only histories in which that supplier breaks its terms. When protection against such a breach is itself promised, include those failures in the design. Where both parties comply, we must obtain the required result. To rely on both parts under their stated conditions, we must also secure those conditions. Otherwise a supplier might owe nothing just when its contribution is needed.

**When is this the least restrictive specification?** For this conditional guarantee, compare assume–guarantee contracts over the same set of possible histories. Mark in each promise what triggers it and what counts as fulfilment. Keep who may choose, by when and under which conditions. Apply these clauses to each possible course of events (§4.1). Call the conditions and guarantee for the whole W and G and those for the known part B and H. Write P and Q for those still to be found for the missing part. Each letter denotes a set of histories, not a claim classification. Include in each guarantee every history outside its own conditions, so H includes even histories where B fails. This convention leaves the behaviour there unrestricted. It does not show that work took place.

To secure **only the result** wherever both guarantees hold in W, require `W ∩ H ∩ Q ⊆ G`. Thus Q must exclude every history in W ∩ H where G fails. By the convention above, P must include every history we exclude this way. For this test alone Q may allow all other histories. The result can be secured even if one part’s conditions never arise.

For **composition of the two contracts**, the joint guarantee is H ∩ Q. The joint conditions require B and P wherever that guarantee holds and leave the other histories unrestricted, giving `(B ∩ P) ∪ ¬(H ∩ Q)`. Here ¬ takes the complement among the possible histories. To refine the whole, these conditions must cover W and the joint guarantee must imply G. Since G already includes everything outside W, the two tests together say `W ∩ H ∩ Q ⊆ B ∩ P ∩ G`. What does that force on the missing part?

* P must include W ∩ H. If a history in W ∩ H fell outside P, it would satisfy Q by convention yet violate the rule.
* In W ∩ H, Q can allow only histories in B ∩ G. Outside W ∩ H this comparison places no restriction on Q.

Consequently take P = W ∩ H. Let Q require B and G there and permit everything elsewhere. These terms pass the rule. Every adequate alternative must cover at least those conditions and allow no more behaviour. This is the weakest specification under that comparison, not yet a feasible undertaking. [Who must supply which prerequisite?](https://fpf.tools/A.6.C:5.4)

**Can the parties work to those terms?** The calculation can mention facts the supplier cannot observe or influence. For one decision, group the covered situations by what the supplier will know in time. Include any other situation indistinguishable by then. Keep a response only if it is available throughout and on every permitted continuation meets the conditions and secures the result wherever required. First check that the response allows the work to proceed in each member, with the other parties still able to meet their terms. Reject a circular arrangement in which each party waits for the other to start.

If the available information and continuations for each response stay fixed and choices between groups are independent, any retained response in each group works there. For actual use, show how the supplier can find and give such a response from the available information by the deadline. A discarded response cannot be added freely because the case that excluded it is still possible. If a required group has none, change the information, means or terms. If the parties cannot express the exact terms in their working vocabulary, group histories that no available description distinguishes. Every expressible set must include or exclude each group as a whole. For a condition covering a required set, take the union of the groups it meets. For a guarantee permitting only acceptable behaviour, take the union of the groups wholly within the permitted set. Each union, if expressible, is the closest approximation in that direction. Can the parties actually state it? Even when they can describe each group, they may have no finite way to describe an infinite selection. If needed, try a wider condition or a more restrictive guarantee they can state, or add a distinction. Check the two clauses together. Every history ruled out by the revised guarantee must be covered by the revised condition. Otherwise the convention above admits it again. Compare the resulting terms with the same aim. To secure the result alone, keep excluding the failures identified above. For composition, cover **at least** W ∩ H and ensure **at least** B and G there. Check that the revised terms are achievable and identify which choices the change removes. For a sequence of choices [check what each party can still do at each step](https://fpf.tools/C.32.LCA:4.4).

**Which choices should the terms leave open?** The weakest specification above allows every history that any adequate alternative allows. Can we also leave every acceptable reporting rule open? If we agree on one rule in advance, the recipient can use that agreement to interpret the report. Offer two rules together and the same report may require different answers. Now the recipient needs one way to interpret the evidence across both rules. [Choose which options to offer one supplier](https://fpf.tools/A.6.RO:4.4) or [several together](https://fpf.tools/A.6.RO:4.5). Where the recipient only needs to act, check for [one suitable action](https://fpf.tools/A.6.RO:4.2) across **all** the cases the recipient cannot distinguish. If a notice of the choice would help, specify who can give it and when it must arrive. See §5.7 for a choice that need only be reported under certain conditions.

**Return to the undertaking.** Identify the combinations that defeat the guarantee. Find who can revise the terms or restrict which versions may run together. Before relying on a new condition, establish what took effect (§4.1). To explain a particular outcome, check what was actually sent, what arrived before the decision and which interpretation the recipient used.

#### A.6.C:4.4 — MVPK faces are not second contracts

The atomic claims for one boundary use have one canonical source; use the A.6.B Claim Register when §4.5 calls for it. Publication faces present those claims for a bounded reader and use under E.17:

* Faces may **select, summarize, and render** claims for audiences. A selected episteme's `U.View` membership separately requires E.17.0 conformance to a viewpoint.
* Faces must not add a new boundary claim; they project the existing classified claims.
* An informative face statement that could affect a decision or be read as a requirement **SHOULD** cite the underlying claim ID(s) or canonical location(s). A new boundary claim **MUST** be added to its canonical source before publication on a face. Informative commentary may explain source claims without adding boundary semantics.

**Keyword rule (faces).**
Normative face content and each face sentence containing a BCP-14 keyword **MUST** cite the existing classified claim by ID or canonical location and name its direct object ([A.6 §4.3](https://fpf.tools/A.6:4.3)). A norm or right cites D, an entry condition A, and a gate decision, exercise or finding E. Where several of these occur together, identify each. Use A.6.B §4.5 for permission wording.

A face-level keyword creates no object or quadrant. If the boundary claim is not traceable, put it in its canonical source before publishing it on the face; informative commentary is limited to explanation that adds no boundary semantics.
The same obligation to cite applies when the author expresses the requirement without using a keyword. See §5.2.

You may adapt the wording for the audience. The projection **MUST NOT** change the deontic or semantic claim. Check that it preserves who chooses among the ways of fulfilling a duty and what would count as fulfilment (A.6.B §4.4). Quote the source verbatim when exactness is critical or disputed. When several parties rely on different faces, [compare the conditions they see for the same order and version](https://fpf.tools/A.6:4.3).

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

