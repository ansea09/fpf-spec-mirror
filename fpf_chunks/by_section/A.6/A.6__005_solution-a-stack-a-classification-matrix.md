---
chunk_kind: "child"
pattern_id: "A.6"
pattern_title: "Signature Stack: Classify and Place Boundary Claims"
section_id: "A.6:4"
section_title: "Solution — A stack + a classification matrix"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6/A.6__005_solution-a-stack-a-classification-matrix.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.6 — Signature Stack: Classify and Place Boundary Claims"
  - "A.6:4 — Solution — A stack + a classification matrix"
line_start: 16251
line_end: 16487
dependencies:
  - "A.10"
  - "A.15"
  - "A.2.8.PER"
  - "A.4"
  - "A.6"
  - "A.6.0"
  - "A.6.1"
  - "A.6.3"
  - "A.6.5"
  - "A.6.6"
  - "A.6.B"
  - "A.6.C"
  - "A.6.P"
  - "A.7"
  - "B.3"
  - "C.26"
  - "C.28"
  - "E.10.D2"
  - "E.17"
  - "E.17.0"
  - "E.19"
  - "E.8"
  - "F.18"
  - "F.9"
keywords:
  - "Confuses deontics with mathematical admissibility"
  - "State the definition"
  - "Work versus non-Work effect"
  - "acceptance"
  - "actual occurrence"
  - "and evidence"
  - "atomic L/A/D/E claims"
  - "delivery"
  - "in invariants"
  - "publication face"
  - "separate result"
  - "signature and mechanism declarations"
  - "six-way authority-word branch"
  - "undermines auditability"
  - "“MUST” is used as an obligation operator inside a Definition: block"
---

### A.6:4 - Solution — A stack + a classification matrix

*What must someone decide at this boundary? What is defined? What admits the action? Who is bound or entitled to act, and on what grounds? What happened and how could we tell? If a claim changes, who can still rely on what?*

#### A.6:4.1 - What depends on what in the Signature Stack?

The **Signature Stack** arranges boundary claims by their dependence on reusable declarations. To decide what can change, follow the dependencies in both directions.

* From a claim about a particular implementation or observation, find the public declaration it relies on. Which definition, law or condition matters to this use?
* From a proposed change, find the claims that would need new grounds. An implementation or a way of collecting evidence can change while the declaration stays in force. Check which constraints the replacement must still meet (§4.7).

**Where could a different implementation start?** To find out what the client needs from a replacement, follow what they do with the current service. For a request, trace the step that uses the reply, handles silence or tries again. Where a client relies on continued availability, work out what the client could do during an interruption. Try changing the reply, its timing or what the service actually does while sending the same reply. Where the client’s next step would fail, work back to what the replacement would have to do. Take the behaviour you think would help, or a constraint the implementation already observes. Check whether a boundary claim calls for it. Imagine doing without it. Trace the change through every promise that depends on it. Can you meet those terms another way, or would you have to change them? Even if they all hold, a client may rely on a convention the terms leave open. To keep that use working, follow the convention or find how to adapt the client (§§4.7, 5.2).

The first four positions below classify boundary claims; the final two distinguish their actual subjects and publication uses:

1. **Signature layer (L: laws or definitions).** `U.Signature` provides the stable declarative boundary: Vocabulary + Laws + Applicability, without runtime gate predicates.

2. **Admission layer (A: entry and application conditions).** State when a named action or application is admitted under its governing rule. Mechanism applications use `U.Mechanism.AdmissibilityConditions`; A.21 gates use the applicable profile rule. `U.Mechanism` specializes `U.Signature` through the operation declarations, LawSet, AdmissibilityConditions and Applicability governed by A.6.1. Its admission predicates remain declaration content. Evidence-interface declarations and transport details keep their own claim classification; use A.10 when a replayable source-to-use account is needed, and name carrier-producing Work only when that occurrence is claimed.

   *Audit and AssuranceLane:* a boundary's local **Audit and observability** section states its evidence-interface declarations: carrier classes and required fields, correlation keys, and exposure interface. `Mechanism.AuditObservability` below is a local publication-section locator, not an A.6.1 content component.

   **Prescriptions or claims about individual duties concerning retention, access or enforcement are D-claims**. A general prescription remains a claim-bearing episteme; a claim about one obtaining individual duty cites the exact A.2.8 `U.Commitment`, its actual bearer, and its direct predicate. A system-role kind or assignment may be an applicability ground but is neither bearer nor commitment.

   An MVPK **AssuranceLane** is a publication face for auditors that explains how to adjudicate the evidence interface. Under CC-A.6.6, the `AssuranceLane` face references those evidence-interface declarations and relevant claim IDs or canonical locations; its explanation preserves their semantics.

3. **Deontic layer (D: duties, commitments, and permissions).** Put here a general prescription or a claim about an exact individual duty, recommendation-as-duty, prohibition, commitment, or `A6-AW-NORM-GRANT`. For an individual duty, cite the exact A.2.8 `U.Commitment`, actual bearer, constitutive rule, required instituting basis, and direct predicate. Test any responsibility claim separately through its domain predicate or return the missing governor. Other `A6-AW-*` claims keep their own placement. Reference related `L-*`, `A-*`, or `E-*` claims by ID or canonical location rather than duplicating their constraints.

4. **Observable-effects and evidence layer (E: Work-Effects & Evidence).** Each E claim names the actual occurrence or evaluated finding under its subject pattern and the observation/evidence basis needed by its receiving use. The subject may be Work under the conditions below, or a natural, spontaneous or formal change. When the publication uses separate sections, place the claim in Evidence-and-carriers; it may also be presented in an `AssuranceLane`.

5. **Actual occurrences and realizations (outside the description stack).** Substitutable realizations are exercised through dated Work only when each actual performer has its A.13 core and A.15.1 independently admits the occurrence. Add F.6 only when the receiving description also consumes precise assignment-bound attribution through the same obtaining A.13 assignment; missing or failed F.6 alone does not overturn independently admitted Work. If the attribution finding questions a premise consumed by Work admission, recheck that premise and the dependent claims.

   Work may participate in change, production, speech-act effect, evaluation, or evidence production, but each relation or claim must be established under the pattern that defines or constrains it. A.3 and A.3.4 also admit natural, spontaneous, and formal transformations without a performer, assignment, Method, or Work occurrence.

6. **Publication faces.** MVPK selects exact epistemes and publication forms for audience-specific face uses. A selected episteme has `U.View` membership only when E.17.0 conformance to the exact viewpoint episteme obtains; any A.6.3 source-to-receiving construction remains separate. The face designator, publication occurrence, form, rendering, and carrier are not the `U.View`.

Choose carrier schemas and correlation rules from the evidence the reader needs. Which occurrences must a reader be able to distinguish or join? Recover the conditions under which the keys are assigned, reused and retained. Check their adequacy at the reader’s point of use (§§4.1.1, 5.5).

##### A.6:4.1.1 - AssuranceLane skeleton (informative)

An MVPK **AssuranceLane** is a publication face that teaches a specific audience how to adjudicate `E-*` claims against the relevant evidence carriers, including those produced in Work. It cites the boundary's evidence-interface declarations and explains them without changing their semantics.

Minimal content (suggested):
- **Scope:** boundaryRef, version; viewRef and viewpointRef when view or viewpoint identity matters.
- **Carrier inventory:** carrier-class and carrier-schema refs (A.7 Carrier) + where to obtain them.
- **E‑claim map:** for each `E-*` ID, give the measurement conditions, carrier references, join and correlation keys, and a reference to the canonical claim. Cite the governing criteria for a pass or fail judgement where one is needed.
- **Operational policies:** references to relevant `D-*` duties (retention, access control, exposure), without redefining them.
- **Limitations:** sampling, redaction, missing signals, expected false negatives and false positives.

An `AssuranceLane` explains adjudication. Add a new boundary claim to its governing source before using it in that face; a permission-looking claim needs its selected `A6-AW-*` object and basis.

**What could be missing from every record we inspected?** Derive the population at issue from the conditions that bring the rule into force. Work back before the first selection that could have dropped a case. Establish which cases arose from evidence that covers them even if the suspected omission occurred. Look for a separate source where the same omission could hide a case from all the records in use. Where the population is uncertain, retain the possibilities. For each possible course of events, follow the traces it would produce through recording, combination, retention and access by the decision time. Keep cases with no matching trace. Where matches are ambiguous, fit them together under the actual rules for sharing and duplication. Check the matches jointly. A record that could meet any one of several demands need not meet them together. Establish that at least one account fits the evidence. If none does, resolve the conflict in the records or assumptions before inferring compliance, breach or absence.

**What would the recipient actually see?** Start with the effect or reply owed to that recipient. A transport acknowledgement can confirm delivery yet leave the content wrong. Distinguish the recipient's request from each internal attempt. Determine when the recorder assigns an identifier, which activities it records, which records it selects for export and which arrive intact. An identifier can survive without a recording and a recording without an export. For each aggregation recover the population, interval and operation. Can different observations give that same summary when the recipient needs to report different findings? If so, trace how the observations that change the finding disappear into the summary. Could the recipient still settle the question from another record in time? Otherwise keep or report enough to distinguish all cases needing different findings before the underlying observations disappear. If the evidence still leaves several findings possible, state what follows in all of them. For action alone, check whether one response would serve throughout (§4.7.1).

**Must the verifier recover the whole distribution?** To check that a value at rank k in increasing order falls strictly below a limit, count the eligible values strictly below that limit. For a valid rank starting at one, the k-th is among them exactly when the count is at least k. For disjoint parts covering the population, add those counts. Add the part sizes too if k depends on the total. Separate values at local ranks may not reveal how many qualify. [What can a service summary establish?](https://fpf.tools/A.6:5.6)

An absent trace rules out an event only when every otherwise possible way for it to occur would have left a trace visible here by now. A duty to record it supplies a test of compliance. The very breach under investigation may explain the silence. If silence leaves different decisions possible, find where the histories differ and when that difference would still be observable. Who can tell the histories apart in time? If someone else must act, can the distinction reach them in time to guide their choice? Use [C.41.OF §4.1](https://fpf.tools/C.41.OF:4.1) to arrange for it while planning. For a proposed negative finding, see §5.5.

When a trace is present, try each account of its origin still consistent with the evidence. To attribute the trace to a particular event, exclude the alternatives that would make the attribution wrong. To check a requirement over the whole population, ask instead whether every remaining account meets it. If none does, establish where each fails. A violation can be certain even if the affected individual cannot be identified. Where neither conclusion follows, specify the missing observation or limit the claim.

**How many entries must be missing?** Suppose a known set of n events each requires its own entry. All entries actually made in the period are visible, and their number is finite. Each event can account for at most one entry, and each entry can belong to at most one event. Join each event to its possible entries. If these pairings are the only constraints and entries can also be unrelated, find the largest number m of disjoint pairs ([C.39.SMS §4.3.3](https://fpf.tools/C.39.SMS:4.3.3)). At least n − m events lack an entry, since every account induces such pairs. Exactly that many can lack one: use a largest pairing and leave the rest unmatched. Even m = n establishes only possible coverage. To attribute an omission to a particular event, rule out **every** feasible account that supplies its entry. If some records have known origins or several entries go together, enforce those conditions in every account before taking the minimum. See [§5.5](https://fpf.tools/A.6:5.5).

Default placements (quadrant → stack layer / section):

* **L →** Signature.Laws (and, where appropriate, mechanism‑local semantic laws; never runtime gates)
* **A →** the canonical source of the governing admission rule; use `Mechanism.AdmissibilityConditions` for mechanism applications and the applicable profile rule for A.21 gates
* **D →** generic prescriptions, individual duties or commitments, recommendations-as-duty, prohibitions, and `A6-AW-NORM-GRANT` claims at their A.2.8 or A.2.8.PER subject pattern
* **E →** actual occurrences, evaluated findings, and evidence claims, including `A6-AW-EXERCISE`, `A6-AW-WEAK`, `A6-AW-CONFLICT`, and observations under `A6-AW-SOURCE`

**Related subject rules (informative):**
* **A.6.1 ↔ A‑quadrant:** `U.Mechanism.AdmissibilityConditions` is the canonical source for `A-*` admission predicates of mechanism applications.
* **A.10 / B.3 ↔ E‑quadrant:** when an `E-*` claim needs a replayable source-to-use account, recover its A.10 evidence-provenance path and bounded use. A missing required path narrows or blocks only the unsupported use. Open B.3 only for a named assurance claim about an exact target and assurance use.
* **A.2.3 and F.12 ↔ D/E separation:** a `U.PromiseContent` states the promised outcome and acceptance criteria; F.12 evaluates fulfilment using Work evidence. A general duty remains normative content, while an obtaining individual duty is one A.2.8 `U.Commitment` borne by an actual System or other admitted party. Any system-role kind or assignment used to establish applicability stays separate. `D-*` claims reference `A-*` and `E-*` claims by ID or canonical location when needed.

This placement supports change through the dependencies:

* A realization, audit format or transport mechanism can change while the boundary declarations remain valid, provided their applicable constraints are still satisfied.
* A changed declaration requires reconsidering the uses that depend on it and communicating any consequential compatibility or version change.

#### A.6:4.2 - Boundary Discipline Matrix: classify by A.6.B (the Boundary Norm Square)

A.6.B defines the matrix and cross-quadrant reference rules. Apply it first to what the source actually says. Keep any premises you add to settle an ambiguity distinct from those clauses (§§5.5–5.6).

The matrix distinguishes four jobs in a boundary account: defining meaning, declaring admission conditions, stating normative content or a deontic position, and reporting occurrences or evidence. Classify the claim by that job, then recover the conditions that settle it under A.6.B.

A declared admission predicate and its evaluation have separate jobs: the predicate is A; a particular evaluation result is E. D includes both generic normative content and a claim about an individual duty or permission, with different grounds for each. These distinctions let the same subject appear in several connected claims. The selected `A6-AW-*` row supplies the corresponding permission-word distinction. Actual evaluation or observation does not require inventing Work for a non-Work change.

Operational summary (quadrant → canonical claim layer in the stack):
* **L** (Laws & Definitions) → `Signature.Laws` (truth‑conditional semantics, in‑description)
* **A** (Admissibility & Gates) → the canonical source of the governing admission rule: `Mechanism.AdmissibilityConditions` for mechanism applications; the applicable profile rule for A.21 gates. A predicate may consume an exact grant or finding selected by `A.6.B:4.5`, but it neither creates nor resolves that object.
* **D** (Deontics) → generic-prescription or individual-duty A.2.8 claims and `A6-AW-NORM-GRANT`
* **E** (Work-Effects & Evidence) → actual-occurrence, evaluated-finding, and evidence claims, including the applicable E-side `A6-AW-*` row

Atomicity rule:

If a sentence mixes logical jobs, it is **not classifiable** as a single statement. Per **A.6.B**, split it into **atomic** claims so each one has exactly one quadrant and, ideally, an identifier you can reference. Preserve the alternatives, conditions and exceptions governing the parts. When one of several actions would suffice, splitting the descriptions must not make every action obligatory. A split that loses the link between a trigger and its consequence changes the claim.

Micro‑template: **Atomize → Classify → Place → Identify EntityOfConcern → Register when useful**

1. **Split when needed:** separate claims that perform different logical jobs. Keep each condition and exception attached to the claims it governs. Do the same alternatives remain open to the same parties?
2. **Assign** each claim to exactly one quadrant (L/A/D/E) using the matrix.
3. **Place** each claim in its canonical claim layer; use a separate section or publication form when the receiving use needs it.
4. **Anchor A.7:** name what each claim is about, separately from the episteme carrying it. Add publication and carrier relations when they change interpretation. For permission-looking wording, bind the direct object and participants required by the selected `A6-AW-*` row; the selected subject pattern or kind of direct object never supplies the quadrant.
5. **Register when useful:** add the atomic claim to the Claim Register if used. Downstream faces cite the claim by ID or canonical location and preserve its meaning in any explanation.

If a Work or reliance claim lacks its required source, narrow it to what the available source supports or hold the dependent use. A local or reversible use may proceed on its own adequate grounds once its stopping condition is stated.

**What did the source leave open?** For each proposed reading ask which subject, party, act, criterion and time it commits the reader to. Can you change any of these without contradicting the source? Compare the resulting claims for the intended use. Where the answer changes, seek the missing ground. A classification under an added premise is conditional on that premise. A general rule about behaviour does not report any particular occurrence. See the separation of rule, duty and observation in §5.5 and of performance, measurement and enforcement in §5.6.

**Does a statistical separation settle the boundary?** When a source invokes a Markov blanket or an active inference model, recover the variables, distribution and proposed conditional independence ([C.29 §4.2b](https://fpf.tools/C.29:4.2b)). Hold the separating variables fixed. Compare what the model predicts about the inside variables before and after specifying the outside ones. In a finite probability table, restrict attention to separating values of positive probability. Within that part of the table, add the probabilities of the rows giving a particular combination of inside values and divide by the probability of that part. Compare this share with the one you get by also fixing the outside values, using the restricted group’s probability as the denominator. Check every inside combination and every such group of positive probability. To establish conditional independence, repeat for every possible setting of the separating variables with positive probability. If the conditional distributions agree throughout, the outside adds nothing to that prediction under the model. Find out whether the intended observer can obtain the separating values. For a proposed physical interface, component, local dynamics, description or agency threshold, identify the separate claim and [what would establish it](https://fpf.tools/A.1:4.6).

See **A.6.B:4–A.6.B:6** for the normative square, quadrant form constraints, and explicit cross‑quadrant link patterns (notably: **D→A**, **E→A**, **D→E**, and **A/E→L**).

##### A.6:4.2.1 - Separate the grounds for acting from reports of approval

What would the reader rely on the approval to do? Trace the assertion back to its direct object. Distinguish what the reader saw from any decision, right, undertaking or finding the display might report. Identify the issuer, governing rule, participants, covered action and period wherever the answer depends on them. If the act of making or publishing an entry changes the position, establish the rule giving that act its effect and whether its conditions were met. Compare the resulting scope with the intended use (§5.7).

Can the same observed approval coexist with failure of another claim the reader wants to rely on? If so, seek a separate ground for that claim. Even when the rule connects them, check its premises for this subject and occasion. Separate the evidence that an action was allowed from evidence of what the action achieved.

For a filled grant/exercise/evidence case and its near-misses, use `A.6.B:8.4.5.4`. It applies `A6-AW-NORM-GRANT`, `A6-AW-EXERCISE`, and the separate A.10 evidence claim by value.

Which further judgement does the reader need?
- if appearance hides the prerequisite for action or reliance, enter `A.15.4`; use `A.15` for enactment alignment;
- if evidence, currentness, or provenance is live, attach the `A.10` evidence relation;
- if a named assurance claim is current, use `B.3` for its exact target claim, argument, bounded assurance use and `AssuranceResult`; otherwise keep trust, readiness, compliance or release questions with their direct patterns;
- if an actual gate decision or passage is asserted, classify it as a separate E claim and cite the exact A.21 `GateDecisionResult`, bounded action, applicable `GateProfile` application, each required check with its `GateCheckApplicationResult` or the consequence of its absence, `decisionValue`, action consequence, scope/window, and recheck condition; use a short `GateCheckRef` only for a selected publication structure and a `DecisionLog` only when audit or reuse is current;
- if a flow witness or constraint witness is asserted, cite `A.20` `ConstraintValidity` status or witness;
- if a permission-looking claim is asserted, use the selected `A6-AW-*` row and its subject pattern; an entry predicate or `GateDecisionResult` does not substitute for another row;
- if release, deployment, rollback, or execution Work is asserted, cite the exact A.15.1 dated occurrence; then use only the applicable `A.15.1:4.6` row for an application result, A.15.PROD production branch, delivery/transfer relation, evaluation/acceptance relation, or A.10 evidence path. None is an intrinsic Work field;
- if the phrase is only an action invitation or cue, keep it in `A.6.A`, `A.16`, or `A.16.1` according to the current kind.

Policy engines, credentials, registers, provenance, and attestations can supply policy decisions, source claims, currentness, or evidence. Classify the observation of a visible permit, badge or registry value under `A6-AW-SOURCE`. Classify any further claim by what it asserts and check the required grounds for its named direct object and participants.

**May we use the same access decision again?** Recover the principal, action, resource and version, context and validity period. Which policy, facts about the participants and relations among them governed the answer? Reconstruct how the applicable rules combine, including what an error or the absence of a matching rule does. Check the reasons and diagnostics, not just the verdict. Follow the decision to the party who arranges access and to the point of enforcement. What was actually applied?

For the next use, establish which changes could alter the answer or end the authority to reuse it. Which readings does the rule allow you to combine? If a resource version requires one consistent state of the relations no older than a specified change, check that all facts used together belong to one permitted state at or after that change. Individually recent readings could combine facts that never held together. A lower bound on freshness does not require the latest state unless the rule says so. If reuse cannot be justified, obtain a decision on the new grounds. [What if the badge stays the same?](https://fpf.tools/A.6:5.7)

#### A.6:4.3 - View membership needs exact viewpoint conformance

`MultiViewDescribing` makes the candidate episteme and exact viewpoint episteme explicit. The candidate has `U.View` membership only when E.17.0 conformance obtains. A projection or query may participate in an A.6.3 construction, but that construction does not establish membership. MVPK separately uses publication face designators (`PlainView`, `TechCard`, `InteropCard`, `AssuranceLane`) and their E.17 profiles. E.17:5.2 specifies the declared `publication-face kind` values.

The stack therefore requires:

* Every published face use identifies the selected episteme and its separate reader/use declaration. Name the exact viewpoint episteme through `U.ViewpointRef` when `U.View` membership or viewpoint identity is used; name the publication occurrence, form, and carrier when those identities change publication or reliance. The face designator is not any of those objects.
* Calling the selected episteme a `U.View` requires E.17.0 conformance; a face label, viewpoint reference, projection history, or publication does not establish it.
* Per **E.17** (“no new semantics”), a face **MUST NOT** introduce a new semantic commitment or any new object or claim selected through `A6-AW-*`. A face **MAY** add informative explanation, examples, and cross-references that preserve the source claims. Normative face prose cites the canonical L/A/D/E claim ID or location and direct object; it may faithfully paraphrase the claim. Add any new boundary claim to its canonical source before publishing it on a face. Use verbatim text when exactness is critical or disputed. For a protocol and its carriers see §5.3.
* Per **E.17** and **publication-face and publication-form discipline** (face‑kind closure), a publication package that claims MVPK alignment **MUST NOT** introduce additional MVPK face kinds as if they were first‑class kinds; if you need local headings, keep them as sections within the selected faces.

**Could two valid descriptions disagree?** Recover what each reader must be able to conclude and which claims have to agree. Align the subject, version, circumstances and actual publications in use. Trace each answer to its source. Where one answer no longer follows, look for a missing condition, an added commitment or a change of subject ([A.6.3 §4.3](https://fpf.tools/A.6.3:4.3)). Where the relation between views matters, [state and check the correspondence](https://fpf.tools/E.17.0:4.10). [See §5.3](https://fpf.tools/A.6:5.3).

At a crossing between local vocabularies, name each party's meaning, the direction of communication and the actual translation. Which distinctions can the recipient lose without changing the answer or the permitted work? [Justify this use separately](https://fpf.tools/F.9:4.2). If readers may edit through a view, determine what remains available from the original. Read back each accepted edit: does it give the requested view? Return the view unchanged: does the source stay the same? Merely being able to produce the view supplies neither guarantee. For [further edits and a choice of what to remember](https://fpf.tools/C.37.MM.IE:4.1), state which of these guarantees the editor owes.

#### A.6:4.4 - Recover the separate claims in contract wording

When a statement about a contract leaves a consequential ambiguity, use **A.6.C** to ask only the live questions: what was promised, what was said or instituted, what governance position obtains, and what happened. Use `A.15.1:4.6` to separate any dated Work from the result, production, delivery/transfer, evidence, or acceptance claims made. Clear wording, including a semantic guarantee or recoverable ordinary metonymy, needs no unpacking record.

* **Promise content (`U.PromiseContent`, A.2.3):** what is promised to be made available to eligible consumers — **a promise, not execution** (`U.Work`).
* **Utterance and publication:** identify what is stated and published in the boundary descriptions or faces. Identify any actual speech-act Work under A.2.9 when that occurrence or its instituting effect is claimed; publication alone does not establish such an act.
* **Commitment (individual deontic relation; `U.Commitment`, A.2.8):** whether one actual admitted System or other party is obligated, recommended-as-duty, or prohibited from doing something under an exact constitutive rule and required instituting basis. A system-role kind or assignment may help satisfy that rule's applicability conditions; neither is the duty bearer or the commitment relation. A commitment does not establish responsibility, which needs its own direct domain predicate or a missing-governor result.
* **Permission-looking claim:** do not make `Permission` a bundle part or quadrant. Use A.6.B §4.5 to select one `A6-AW-*` row for each atomic claim and cite its direct object.
* **Performed Work (`A.15.1`):** identify the dated occurrence, performer, Method, time and containing System using the conditions in 4.1. Precise assignment-bound attribution is the separate F.6 claim when needed; its absence or failure does not revoke the Work.
* **Result or consequence (`A.15.1:4.6` dispatch):** only when current, name the exact A.6.1 application/result binding or subject-specific `WorkResultRelation`, A.15.PROD production branch, A.3.4 change, evaluation result, delivery/transfer relation, or acceptance relation.
* **Evidence (`A.10`):** only when a receiving use relies on one of those claims, name the claim-bound evidence path and carrier.

In A.6 terms:

* The **signature** supplies the boundary's declared vocabulary, laws and applicability; it is not itself a promiser or obligor (A.7).
* Deontic claims use A.2.8 for generic prescriptions or separately obtaining individual duties and commitments, and `A6-AW-NORM-GRANT` for the current norm/grant branch. Other permission-looking claims keep the placement and object named by their selected row.
* Classify each atomic operational “guarantee” claim as **L** (truth-conditional law), **A** (entry predicate), **D** (generic prescription, individual commitment, or current right), or **E** (actual exercise, evaluated result, work effect, or measured property with evidence).

To follow the same subject through these claims, start at the consequence the reader needs. For each link back to the undertaking, ask what would establish that link for the same occurrence, parties and terms. Check which later claims a change to this link would defeat. Obtain a separate basis for each effect the performer could have failed to bring about while still doing the Work. See §5.8.

Use **A.6.C — Contract Unpacking for Boundaries** for the expanded account and the same `A.15.1:4.6` dispatch.

#### A.6:4.5 - Where statements go

**What settles the claim? What is its subject?** Before choosing a home for a statement, say what would settle it. Is it fixed by a definition or law, evaluated as an entry condition, established by a governing rule or instituting act, or determined from an occurrence or evidence? Place the claim where the responsible party can check and amend it on those grounds. Use the references in §4.2 for dependencies across the stack. The [classification table in §5.9](https://fpf.tools/A.6:5.9) applies this distinction.

Ask separately what the claim is about. Which item could change and thereby make the claim false or inapplicable? Compare revisions that affect the item, its description and the carrier of the description. If the claim concerns the description or its carrier, identify that subject explicitly. The quadrant does not supply the EntityOfConcern. For a claim with a missing referent, keep the classification if it is warranted but leave the application open.

Check the placement by changing the wording while preserving the claim. Express the relation explicitly so that its kind need not be guessed from a modal verb alone. Conversely, the same verb can express claims that depend on different grounds. In case of doubt, return to the intended action and the source of the constraint (§§4.2.1, 4.4).

* If a sentence combines a duty with an entry condition, split it into (A) a gate predicate (`A-*`) and (D) either a general prescription or a claim about one exact `U.Commitment` borne by an actual System or other admitted party (`D-*` referencing the gate by ID or canonical location). When observability matters, add an E claim only on a separate actual observation or result basis. A need for evidence does not assign a duty to retain it. A system-role kind or assignment may establish applicability only through an independently obtaining rule; neither bears the duty.
* For a mathematical rule, identify what it concerns and when it applies. Name the quantities, objects or events and state which values or combinations satisfy the rule. Write that test as a predicate in L for a definition, law or invariant and in A for an admission condition. If someone must perform the test or enforce its result, state that duty separately in D and cite the predicate (E.8).

#### A.6:4.6 - Classification sanity rules (informative, concept-level)

These are *writing diagnostics*, not tool requirements.

- **An RFC keyword is used as an obligation operator inside a Definition, invariant or admissibility predicate** → separate the D obligation from the L/A claim; write the definition or entry condition as a predicate.
- **`E-*` with no exact actual occurrence or evaluated predicate, or with a carrier but no evidence relation for the claimed use** → incomplete effect/evidence claim. Ground Work through A.15.1 only when it obtains; otherwise use A.3/A.3.4 or the exact interaction or causal-use pattern. A carrier supports the claim but does not create the effect.
- **A duty expressed only by reference to an entry condition.** What must the bearer do? Enforcing the condition and supplying what it calls for are different actions (§5.5). State the required action and cite the `A-*` condition and any `L-*` definition by ID or canonical location. Repeating them risks changing the rule.
- **A face adds a claim.** Classify it and add it at its canonical source before publishing the face. Put definitions in L, entry predicates in A, duties and rights in D, actual decisions, exercise and findings in E. Commentary can explain existing claims.
- **“The system must …” with no basis for “must”.** Follow the proposed behaviour into use. Find whose work depends on it and how. For a claim about a request, identify who asked for what. For a design claim, find what the design specifies. For a prescription identify the rule. For an individual commitment establish the actual bearer and constitutive basis under A.2.8. State an actual `E-*` behaviour claim separately when the evidence supports it. A service label, system-role kind or assignment establishes none of these by itself.

#### A.6:4.7 - Use the claim dependencies to judge a boundary change

Start with the receiving use: which clients, operations and observations must continue to work, under which conditions? Read the existing boundary claims and the proposed change against that use. The stack makes the different constraints findable; compatibility depends on their content and connections.

1. **Recover what the receiver relies on.** Include the meaning of inputs and results, admitted inputs, relevant interaction order and state changes. Add a duty, grant or evidence requirement when this use depends on it. Preserve the conditions and exceptions attached to each claim.
2. **Identify what changes.** Distinguish changing a definition, an admission condition, normative content, an implementation or an observation method. A change can affect several of these. Use the claim references to follow the consequences to the receiving use, including an A predicate that consumes a current D grant or E finding under A.6.B:6.4.
3. **Compare the old and proposed behavior in that use.** For a replacement offered to existing clients, determine whether previously admitted inputs remain admitted and whether the results, interactions and state changes still satisfy the old claims. When representations differ, state the correspondence used for this comparison. A stronger entry condition can exclude an old valid call; a weaker result condition can remove a property its client needs. Preserving a protocol or mutable state also requires its own sequence, history and progress conditions. See §5.2 for changes to input and result conditions.
4. **Establish the affected claims on their own grounds.** A declaration comparison can establish a conditional compatibility argument. Claims about an actual implementation, obtained grant, observed result or retained evidence need their corresponding grounds. A change to the means of observation can defeat a required check without changing the operation. When several providers can change their reports, use §4.7.1 to decide how to divide the work of preserving the evidence.
5. **Choose and communicate the continuation.** Preserve the old boundary, adapt the receiver or supply an adapter with a justified correspondence, or expose a changed contract and its affected uses. Reuse unaffected claims and evidence while their conditions hold. Keep an unresolved compatibility premise explicit. If the goal survives but the old request does not, [can the client issue a different request?](https://fpf.tools/A.6.1:4.8)

Keep a concise description that carries these dependencies. For one operation whose meaning and use are already clear, its existing preconditions, postconditions and invariants can supply the comparison. A protocol specification can carry the interaction constraints; a policy and its evaluation interface can carry an authorization decision. Add the L/A/D/E organization where connected semantic, admission, governance and evidence claims otherwise obscure what a change affects. The labels organize those claims; the relevant contract, protocol, policy or subject Method supplies the preservation test.

**What would an old client see after a change of state?** Where the old terms govern a mutable object, relate each legal replacement state in scope to the state it represents for the client. Check that the old invariant holds there. For a live transfer, can you provide a replacement state for every starting state you undertake to carry over, with its outstanding obligations? Mapping new states back to old ones does not supply that transfer. Group the possible starting states by what the agent choosing the transfer instruction can tell apart in time. For one transfer decision, retain in each group the instructions that can be used in every member and that preserve the required state and obligations in every allowed outcome. With independent choices, one such instruction per group gives a transfer rule. To use it, show how to select and carry out the instruction in time from the available information and means. If none remains in a group, no choice based on that information alone can work. If some starting state admits no such instruction even on its own, what means or terms would have to change? If each state admits an instruction but the group has none in common, what could the chooser learn before committing? Include possible silence and test each resulting group with the time and means left for the transfer.

At each related state take any request the old terms admit. The replacement must admit it. Check every result it can give, including exceptions, and the resulting state against the old guarantee for that request.

**How can we find such a correspondence?** For a finite model of successive calls, list all pairs of old and new states that could correspond under the required meanings and obligations. Include in the states everything that constrains the next call. In each pair try every request the old terms admit there. Strike out the pair if the replacement excludes such a request or if some possible response and change of state lack an allowed old response with the required meaning and a successor pair still on the list. Include failures. Repeat until nothing changes. Every deletion is forced for a correspondence of this kind. Either an admitted call was lost or a match would have needed a pair already ruled out or an outcome the old terms never allowed.

Check coverage of the required states, starts and transfers above. From any surviving pair, each call and response can now be matched while leaving another such pair for the next call. This proves the comparison for any finite number of completed calls. A match can depend on the response. If each replacement state needs one fixed interpretation, choose a single old state for each from the surviving pairs. Repeat the test with just those pairs, including the coverage check. If the choices fail together, try another assignment before rejecting the replacement. Check separately that calls finish where required and that changes between calls are allowed. A runtime check reports on the calls and conditions it actually checked. It does not settle this comparison for all calls.

**What may never change between observations?** A restriction on how one state can follow another is not just a condition on each separately. Include changes by other clients and operations unavailable through the old interface. For a requirement relating any earlier observation to any later one, retain the earlier value and follow all permitted intervening steps. For a finite chain of steps, when every intervening state has the required interpretation and the relation is reflexive and transitive, it suffices to establish it across every step: the comparisons then compose. Otherwise compare the two ends even when every neighbouring pair passes its own check. [What could a new operation invalidate?](https://fpf.tools/A.6:5.2)

**Can a change of handler or message order break the comparison?** On each old input, which effects can escape to the caller, which handler takes control and what work has already been done? Follow the continuation after a declared operation. Can it be abandoned, resumed or resumed again? Which handler will see the next operation? Compare the resulting work, including failures and side effects, with what the old terms allow. A restriction to at most one resumption does not ensure even one, nor does it rule out another invocation of the whole operation.

For a protocol, recover who can choose the next message and what each participant can know by then. At a branch, a recipient must be ready for every alternative still available to the sender. A sender substituting for another may not introduce an alternative its peer cannot handle. Narrowing the sender's choice can itself break a promise to leave that choice to a client. [Trace the client’s choice all the way to its effect](https://fpf.tools/A.6.S:4.1), including on a retry. Check each continuation under the actual rules for delivery and buffering. When relying on a global description, establish how each participant's behaviour conforms to its part in it.

**What kind of progress is promised?** At each reachable stage check for a message the recipient cannot accept, for a stop with work still pending and for a pending action that a continuing run can postpone forever. These are different failures. In a finite graph of complete states, mark one pending request and follow transitions that leave that request pending. Without scheduling restrictions, a reachable cycle in that part can repeat forever. Conversely, any infinite postponement there revisits a state, so such a cycle must exist. Check for a stop with that request still pending in the **full** graph. A state whose only exit fulfils it is not such a stop. Repeat for each protected request. Under a scheduling assumption, establish which infinite runs are allowed. Eventual communication between two parties need not deliver a particular answer or meet a deadline. [Compare retries in §5.2](https://fpf.tools/A.6:5.2).

##### A.6:4.7.1 - Which sources of evidence can change independently?

A recipient may need several reports to establish one fact. Replacing any one report while keeping the rest can preserve that ability. Could several replacements together destroy it? Before choosing implementations, decide which differences to preserve and where.

**What did the earlier observations let someone establish?** Start with a case where they settled a question. Which other cases would defeat that finding or make the test inapplicable? Keep those alternatives even if the old evidence did not settle the question in them ([A.4 §4.2](https://fpf.tools/A.4:4.2)). Could one of those alternatives now give the same evidence by the recipient's deadline? If so, an observation the client relied on may have been lost even though the operation still works. Repeat for each finding the client relied on. Set aside alternatives the client can already rule out in time without these reports.

First establish that the changes leave the relevant cases and the recipient’s other evidence fixed. If they do not, [derive the possible runs](https://fpf.tools/A.3.3:4.4.1) and observations again. If the change could erase evidence about the original state or action, [work out when and how to secure that evidence](https://fpf.tools/C.28.IE:4.2) while it is still available. Check the resulting behaviour against §4.7. To [judge an earlier performance under a changed rule](https://fpf.tools/A.6.0:4.10.1), use what can still be established about that performance.

**To preserve the answer or the earlier findings**, ask: can each source choose any replacement independently in every case? In each case, does that choice fix what arrives from that source? Can the client identify each contribution and its version in time? Under [these conditions and the others in A.6.RO §4.3](https://fpf.tools/A.6.RO:4.3), find which source can keep each distinction through all its replacements. Otherwise [compare the evidence across possible combinations](https://fpf.tools/A.6.RO:4.2) before [deciding which to allow](https://fpf.tools/A.6.RO:4.5).

**To enable action**, [find a permitted move](https://fpf.tools/A.6.RO:4.2) that works throughout each group the client cannot distinguish in time. This can succeed even when some earlier finding is lost. Establish which results and choices the client was entitled to rely on.

Take the surviving choices back to §4.7. Can the client still use the reports in time, with the program or procedure they must actually use? Check the terms that would keep the choices within that range ([A.6.C §4.3.1](https://fpf.tools/A.6.C:4.3.1)). See §5.4 for a loss detectable only when the replacements are tried together.

