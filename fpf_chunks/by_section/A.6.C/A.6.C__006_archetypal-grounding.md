---
chunk_kind: "child"
pattern_id: "A.6.C"
pattern_title: "Contract Unpacking for Boundaries"
section_id: "A.6.C:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.C/A.6.C__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.C — Contract Unpacking for Boundaries"
  - "A.6.C:5 — Archetypal Grounding"
line_start: 18513
line_end: 18692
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

### A.6.C:5 — Archetypal Grounding

#### A.6.C:5.1 — What does the undertaking establish?

A journal commissions a translation. Its editor replies, “We received your file.” Can the translator close the order? Follow the [four questions in §4.1](https://fpf.tools/A.6.C:4.1).

1. The order calls for a translation of the article and all captions. The file contains both. Is that the whole undertaking?
2. The editor acknowledges delivery in writing. The terms require express approval of the text by the editor before closure. This message only acknowledges receipt.
3. The journal separately engaged a proofreader. That assignment does not by itself establish who must correct the captions.
4. The received file and the editor’s message can establish delivery. Together they still do not establish approval. Look for the editor’s decision on this edition before closing the order. If the terms also require corrections, check which ones remain due even after approval.

Where the file, the message and the approval refer to different editions, [can the decisions still be used together?](https://fpf.tools/A.6.C:5.6)

In a dispute about this order, keep the terms, acknowledgement and approval distinct in the [Claim Register](https://fpf.tools/A.6.C:4.5). A one-off clarification of what the editor meant can end with the corrected sentence.

#### A.6.C:5.2 — Promises, responsibility and performance in a system

**(A) Software API boundary**

*Draft wording:*
“The Payments API guarantees idempotency. Clients must provide `Idempotency-Key`. We log all requests. Availability is 99.9%.”

**Source clauses and additional illustrative premises:**

Preserve “We log all requests”; the draft supplies no particular logging Work or observation basis. “Availability is 99.9%” does not say whether 99.9% is a target, a promised bound, or an observed value; that meaning remains unresolved.

For the extended case below, assume the `PaymentsAPI` description/publication, definitions of idempotency and key uniqueness, a gate policy accepting exactly the requests that supply a valid key, and a generic provider-side idempotency prescription. These are additional case premises, not atoms recovered from the draft. The source's client requirement remains to provide `Idempotency-Key`.

* **Description/publication:** signature or mechanism publication for `PaymentsAPI` (MVPK faces: TechCard, InteropCard).
* **L:** define idempotency and the uniqueness semantics of `Idempotency-Key`.
  (“Idempotent” is a semantic property, not a duty.)
* **A:** admissibility predicate: request is admissible iff `Idempotency-Key` is present and valid.
  (Gate belongs to mechanism.)
* **D:** the API policy generically requires covered clients to provide `Idempotency-Key`. In this extended case it also states a provider-side idempotency prescription. No individual commitment follows from those clauses alone. If the case claims that `ClientIntegrator-A` or `ProviderSystem-A` bears one of those duties, cite that bearer's separately instituted A.2.8 commitment.
  (Responsibility, if claimed, needs its own direct relation.)
* **E — additional hypothetical evaluation:** suppose admitted system `PaymentsAvailabilityEvaluator-A` performed `AvailabilityEvaluation-Payments-T1 : U.Work` over the Payments API request population and window `T` using the availability metric stipulated for this evaluation.

     A.6.1 application `PaymentsAvailabilityApplication-T1` has result binding `availabilityResult -> AvailabilityResult-Payments-T1`; that C.2.1 result episteme states `observedAvailability=99.9%` for `T`.

     When the SLA decision relies on this result, an A.10 path links it to the request-log and measurement carriers used. This hypothetical observation does not select the meaning of the draft's unlabeled 99.9%.

The lowercase “must” is still an instruction to clients in this draft. Now suppose the revised protocol adopts BCP 14 and says implementations MAY offer replay of the original response. An implementation without replay may still recognise a repeated request and decline to reserve twice. Check whether clients can complete the exchange with both implementations. If the customer needs a copy of the original response, require that separately. If it reports an earlier approval, [can anyone rely on it for a current reservation?](https://fpf.tools/A.6:5.2)

If the provider issues a promise of idempotent handling, a local ID such as `SVC-1` lets all faces cite that promise content (§4.1). It does not name the access point, the delivery system or the work of handling this request. A paraphrase such as “each covered client is required to provide the key” must cite the API policy’s client prescription and name the prescribed action, not cite `SVC-1` for the provider’s promise (§4.4). “Covered clients” identifies its scope; whether this request passes the gate is a separate question (§4.2).

**(B) Hardware interface boundary**

*Draft wording:*
“The connector guarantees safe operation. Devices must not exceed 20V. Negotiation must succeed before power is applied.”

**Source requirements and additional illustrative premises:**

The draft leaves open whether “Devices must not exceed 20V” is a device-behavior constraint or an obligation on a bearer covered by the governing rule, and it does not identify the safe-operation predicate. Preserve the 20V upper bound and the requirement that negotiation succeed before power is applied. The additional gate and test below do not resolve the bearer or safety choices.

* **Description/publication — additional case premise:** assume a published interface spec supplying the pinout, electrical ranges, handshake procedure, and the test declaration used below.
* **L:** electrical invariants and allowable ranges are definitions and invariants (truth-conditional).
* **A — additional gate premise:** suppose the interface specification makes power delivery admissible only after the handshake state reaches an agreed mode.
* **Requirement awaiting classification:** retain “Devices must not exceed 20V”; recover its constraint or duty-bearer reading before assigning it to L or D. The negotiation-before-power requirement remains distinct from the additional gate predicate.
* **E — additional hypothetical test:** suppose admitted system `HardwareTestSystem-A` performed `ConnectorSafetyEvaluation-T1 : U.Work` over `Connector-C1` under the declared method, load, and temperature window.

     A.6.1 application `ConnectorSafetyApplication-T1` has result binding `safetyResult -> ConnectorSafetyResult-T1`; that C.2.1 result episteme states `maximumObservedVoltage=19.8V`, `handshakeState=agreed-before-power`, and `ConnectorSafetyCriterion-v3=satisfied` for those conditions.

     When relied on, an A.10 path links this result to `TestReport-C1-T1`, `VoltageTrace-C1-T1`, and `NegotiationLog-C1-T1` carriers.

     In this hypothetical test, 19.8V is below the retained 20V upper bound. The separately given criterion result does not by itself settle the draft's unspecified safe-operation claim.

**(B-PER) Compact permission replay (only when the permission branch is live)**

The identifiers below are local to this example. No identity of participants or occurrences with A.6 §5.8 is assumed.

*Situation:* “`ReleaseAuthoritySystem`, acting as release grantor under assignment `ReleaseGrantor-A`, approved `DeploymentAgent-A`, acting under assignment `Operator-A`, to deploy `Release-4711` after preflight.”

**Unpack + classify:**

* **Promise content (optional):** `SVC-RELEASE-4711` states which release artifact eligible consumers are promised.
* **Speech-act Work:** `ReleaseGrantorAssignment` is a declared `U.SystemRoleAssignment` species. Occurrence `ReleaseGrantor-A` has admitted System `ReleaseAuthoritySystem` as holder and the local release-grantor kind as assigned-kind value. That System performs dated `Approve` occurrence `SA-4711` under the assignment.

     The assignment supplies only the holder and assigned-kind facts used by the policy. Any authority required by `ReleaseGrantPolicy` must obtain independently.

     Suppose `ReleaseGrantPolicy` recognizes this act and every required condition in A.2.8.PER §4.4 holds. `SA-4711` then institutes `PER-4711`. Here the grant covers deployment only after a successful preflight for the same release.
* **D — current grant (`A6-AW-NORM-GRANT`):** `ReleaseOperatorAssignment` is another declared species. Occurrence `Operator-A` has admitted System `DeploymentAgent-A` as holder and covers this window. The grant's beneficiary participant cites that occurrence, and its permitted-action participant is `U.EpistemeRef(Deploy-Release-4711)`.

     This Claim Register row uses `U.RelationRef(PER-4711)`, constrained to `GrantedPermissionRelation@Context`, as its `directObjectDesignation`. `SA-4711`, the two assignments, policy, context, scope, and window remain grounds or qualifiers.

     Cite the granting act, occurrence and policy. For a current right, check that `PER-4711` still obtains under A.2.8.PER.
* **E — weak evaluation alternative (`A6-AW-WEAK`):** if the basis establishes only current absence of prohibition in a sufficiently complete frame, record `NonProhibitionFinding@Context`; do not promote it to a strong grant or place it in D.
* **A — independent entry predicate (`A6-AW-GATE`):** Suppose the gate policy independently states that deployment is admissible iff `PER-4711` currently obtains and the applicable preflight has already passed. This is an `A-*` predicate. It may consume the grant as one condition but is neither the grant nor proof of gate passage. For an actual gate decision add a separate E claim under A.6.B §4.5. Include the profile’s treatment of missing check results.
* **E — actual Work and exercise (`A6-AW-EXERCISE`):** In this example the execution record identifies `DeploymentAgent-A` as the System that deployed `Release-4711` in `DeployRun-4711`. Establish the performer’s A.13 core with `Operator-A` as its assignment of species `ReleaseOperatorAssignment`. A.15.1 independently admits the dated Work `DeployRun-4711`. The release order assigns this deployment to the holder of `Operator-A`. The execution record ties the run to that order within the assignment’s scope. These facts support attribution under F.6, including holder equality and coverage.

     For past exercise establish that `PER-4711` remained in force throughout the run. Verify that the preflight passed for this release before the run and that the Work matched the action within the grant’s scope and window. A later green status alone leaves the order unknown. Only then may `PermissionExerciseRelation@Context` bind `WorkRef(DeployRun-4711)` to `U.RelationRef(PER-4711)`, constrained to `GrantedPermissionRelation@Context`. The assignment contributes the beneficiary and attribution facts consumed here.

     Missing or failed F.6 alone leaves independently admitted Work intact but blocks this attribution-dependent exercise branch. If the same finding questions a premise consumed by A.13 or A.15.1 admission, recheck that premise and its dependent claims. Planned work, the approval wording, and preflight alone are not exercise.
* **E — optional result or delivery:** if `DeployRun-4711` returns `ReleaseArtifact-4711`, cite the A.6.1 result binding or an already governed subject-specific `WorkResultRelation`; if that artifact is transferred, cite the independently obtaining delivery/transfer relation defined by its subject pattern.
* **E — evidence (optional):** an A.10 path may link the grant, Work, exercise, result, or delivery claim to its current carriers for one bounded reliance use.

#### A.6.C:5.3 — What a published account of an undertaking can establish

**(C) Multiparty protocol boundary (behavioural and session-type motif)**

*Draft wording:*
“The protocol guarantees progress. Participants must follow the sequence.”

**Source clauses and additional illustrative premises:**

The progress guarantee needs its semantic or operational meaning. For the illustrative case below, assume the published protocol description and the trace-admissibility criteria; the named trace evaluation is an additional hypothetical case.

* **Description/publication:** protocol description (could be a type spec or protocol spec plus explanatory views).
* **L — when the guarantee is semantic:** the progress property is a law over the protocol model (truth-conditional, within the theory).
* **A — additional entry-condition premise:** suppose a session-entry mechanism uses the declared trace criteria to determine whether an interaction may enter the session. Its entry predicate is A; the trace-validity definition remains L and an actual conformance verdict is E.
* **D:** the protocol description generically requires covered participants to follow the stated sequence. It asserts no individual commitment occurrence.
* **E — additional hypothetical trace evaluation, not inferred from the progress guarantee:** suppose admitted system `ProtocolConformanceEvaluator-A` performed `ProtocolConformanceRun-T1 : U.Work` over bounded interaction `Trace-42`.

     A.6.1 application `ProtocolConformanceApplication-T1` has result binding `conformanceResult -> ProtocolConformanceResult-T1`; that C.2.1 result episteme states `conformanceVerdict=pass` and `observedTerminalState=completed` under `ProtocolConformanceCriterion-v5`.

     For a disputed interaction, an A.10 path links this result to `MessageTrace-42`, `ConformanceRunRecord-T1`, and `ProtocolAuditRecord-42` carriers.

Suppose the writer takes “progress” to mean that a waiting buyer will receive some message. A status message can meet that condition on every enquiry while the buyer never receives a decision. A promise to deliver a decision needs its own terms (§4.1). To check what the protocol ensures, look for a permitted run in which a covered enquiry never brings the buyer a decision, even if status updates continue forever. Even if every covered enquiry eventually brings a decision, check separately whether the wait has a common upper bound. Completion of `Trace-42` does not settle either question (§4.3). [Follow the request even through retries](https://fpf.tools/A.6:5.2).

**(D) Socio-technical “SLA + audit trail” boundary**

*Draft wording:*
“Provider shall respond within 4 hours for Severity‑1 incidents. Only Severity‑1 is covered. Evidence is provided by ticket logs.”

**Unpack + classify:**

* **Promise content (service promise clause, when present):** a responsiveness promise for a defined incident class and window is separate from the SLA's generic prescription.
* **Description/publication:** SLA publication (and its views for different audiences).
* **Scope from the source:** the four-hour clause covers only Severity-1 incidents. If the provider made that promise on these terms, it has the same scope. The scope definition remains L. A separate rule that uses it as a condition for entering or continuing a named application gives an A claim.
* **D:** the SLA clause generically requires the covered Provider to respond within 4 hours for Severity-1 incidents; only Severity-1 is covered. Claim that actual provider `ProviderSystem-A` bears the four-hour duty only after the SLA's individualizing rule and required actual basis establish one A.2.8 commitment; otherwise keep the clause generic.
* **Evidence source clause:** the draft names ticket logs as evidence; it supplies no measured response interval.
* **E — additional hypothetical response evaluation:** suppose admitted system `SLAEvaluator-A` performed `ResponseEvaluation-Ticket-17 : U.Work` over Severity-1 ticket `Ticket-17` under the declared clock and measurement method.

     A.6.1 application `ResponseMeasurementApplication-Ticket-17` has result binding `responseIntervalResult -> ResponseIntervalResult-Ticket-17`; that C.2.1 result episteme states `observedResponseInterval=3h42m` and `withinFourHourTarget=true`.

     When the SLA decision relies on this result, an A.10 path links it to ticket, response-timestamp, clock-source, and severity-classification carriers. The four-hour requirement is from the source; `3h42m` is the additional hypothetical observation.

**From this ticket to the covered incidents.** Which event starts the four hours? Could a covered incident have gone unrecorded or generated several tickets? Start with the incidents the terms cover, match each to any responses and apply the agreed treatment of missing evidence (F.12 §6.1). If an automatic acknowledgement preceded a diagnosis, establish which response the terms require and which system supplied it.

**Who improved the check?** Suppose a second evaluation catches a missed incident. What did the evaluator identify on the first attempt? Which hints or corrections had reached the evaluator by each attempt? Find who first identified the omission, what the evaluator added and whose correction went into use (F.12 §6.1).

#### A.6.C:5.4 - Was the expert opinion itself ordered?

A buyer asks for a repair proposal. The supplier counters with an offer to deliver an assessment. Without evidence of the governing terms, neither document alone tells us what the supplier owes. Suppose the supplier agrees to develop the requested proposal. The supplier hires an expert. Under §4.1, trace separately what the supplier promised the expert and what the expert promised in return. The supplier may need the opinion for its chosen approach while remaining free to prepare the proposal another way.

Now vary the terms the parties adopt. If the buyer can accept a proposal only with an expert opinion, the opinion is a prerequisite for acceptance. If the supplier undertakes to arrange a consultation, it must arrange it even if the buyer can accept the proposal without the opinion. Both clauses can apply together. In neither case need the expert be authorised to accept the proposal for the buyer. And if the parties adopted the counteroffer instead, even an adverse assessment can complete the order for an assessment.

Suppose the expert is to warn the supplier in time to change its plans. An early forecast can discharge that undertaking while the outcome remains unknown. Check what was still open to the supplier when the forecast arrived (§4.1). What could the supplier still arrange then? Include time to decide, notify those doing the work and put the new plan into effect. Delivery by the stated date can still be too late for that purpose. A supplier can also ignore a timely warning.

**Which terms should we seek from the expert?** For a new order the buyer requires a proposal with a signed opinion by day 10. Given a signed opinion by day 7, the supplier promises to include it and deliver the proposal within two days of receiving it. Otherwise the supplier remains free to wait. The expert controls when the supplier receives the opinion and whether it is signed. Assume all dates are counted from the same start. Receipt by the supplier of a signed opinion by day 7 suffices. Allow a later or unsigned opinion and the supplier could keep its terms without delivering by day 10. Even a signed opinion on day 8 would leave delivery optional. Check the expert’s ability to meet day 7 before commissioning the work (§4.3.1).

Before placing the order, compare another offer. The buyer also accepts direct delivery by the expert. The expert has the complete proposal and can undertake to deliver it with the signed opinion by day 10 even if the supplier waits. This secures the buyer’s result. It leaves open whether the supplier will receive the opinion by day 7. To secure that condition too, keep the earlier delivery to the supplier in the order (§4.3.1).

#### A.6.C:5.5 - When does acceptance take effect?

A notice declaring completion can itself be the deliverable under another order. Here the supplier must deposit a report at an agreed repository. Suppose the terms make deposit sufficient for both delivery and acceptance. A receipt identifying the report and deposit can establish both without establishing that the buyer read the report or signalled assent (§4.1). A missing receipt leaves the matter open unless other evidence settles it. The buyer may object for a further week. Suppose acceptance on Friday gives the buyer the right to circulate the report from Monday. On Saturday the report is already accepted, but the buyer cannot yet rely on this right to circulate it.

Change the terms so acceptance by this route takes effect only at the end of the week unless someone objects. Establish the deposit date, the passage of the week and the absence of a qualifying objection (A.6 §4.1.1). A timely objection rules out this route. Before reporting non-acceptance, check whether the order also permits an earlier express decision (§4.1). Check payment and correction against their own conditions.

**Which reports may the buyer retrieve?** Suppose the supplier also offers access to a series of monthly reports. Under either offer, acceptance in April would allow retrieval starting in May. One includes reports from January onwards, the other only those from May. In May the buyer can obtain the March report under the first offer alone. Earlier coverage gives no right under either offer to retrieve it in April.

**Can the buyer take back an express acceptance?** The buyer accepted the supplier's declaration that the full report was ready, then discovered a missing appendix. Under this agreement the buyer’s request takes effect as a withdrawal exactly when the supplier consents to it. Until consent, and on refusal, acceptance stands. If the supplier consents, the declaration awaits a decision again. The buyer can now reject it. The agreement requires correction on rejection, so ask whether the buyer actually rejected.

**What if the parties agree on a substitute?** After withdrawal the buyer rejects the declaration. The supplier now owes a correction. They agree to replace that obligation with delivery of the shorter report at a reduced fee. The supplier delivers it and declares it ready. The buyer accepts that version in full settlement. No appendix is now due. If the new agreement instead preserves the obligation to supply the appendix, accepting the shorter report leaves that obligation in force. The archive separately promised to retain every deposited edition. It still owes that service under all these arrangements (§4.1).

#### A.6.C:5.6 - Can two approvals establish acceptance of a whole?

An archive orders a finding aid for two reading rooms. The archive accepts the combined aid exactly when each room has approved the entries retained for it and both sets use the same index. The east room accepts its entries in draft 6. The west room accepts its entries in draft 7. Either approval can establish a local decision. Both can establish acceptance of the combined aid if the retained entries are the approved ones and the two sets use the same index, as the order requires. An edit to the index that breaks this condition defeats that combination. If the order instead delegates acceptance of the entire aid to the head archivist, that officer's qualifying decision suffices. The same two room approvals then answer a different question.

If the archive gives this power to a board instead, check the quorum and required votes. A clerk's record can support the finding that they decided, even though the clerk had no vote. If separate deliveries are due, establish them separately (§4.1).

Suppose instead that each room has its own contractor and both deliveries are required to close the order. The archive knows that exactly one of the two required deliveries was made. Each contractor must still complete its own delivery if outstanding. The archive has lost the record of which room received its entries. We can refuse to close the order without being able to name the contractor to pursue. A receipt identifying the room would let us do both (§4.1).

#### A.6.C:5.7 - Can the supplier keep both reporting options?

In A.6 §5.4 the reviewer needs both test results. The reviewer can identify each supplier’s report. Here, unlike the initial comparison there, the reviewer cannot identify the reporting rule in time. Suppose one supplier undertakes to send the first answer. The other can meet its undertaking by sending the second answer or by saying “yes” if the answers agree and “no” if they differ. The second supplier sees both results. The reviewer knows these terms, all four outcomes are possible and both reports arrive in time. Nothing else tells the reviewer which meaning the second supplier chose.

If the first answer is yes, the second message gives the second answer under either rule. If the first is no, the same message calls for opposite readings. Either rule would work if agreed in advance. To keep both, the parties could require the second supplier to identify the rule by the review deadline whenever the first answer is no. The supplier can tell when to include that information because it sees both results. Apply §4.3.1 again if the reviewer only needs to act. To approve exactly when both tests pass, the reviewer can refuse on a first “no” and otherwise use the second message. That decision needs no notice of the rule. An obligation to identify exactly which tests failed would restore the need.

Now suppose a separate dispatch clerk knows which rule the supplier used and sees only the outgoing answer. The supplier can use either rule for each pair of results. For either rule and either outgoing answer the first result could be yes or no. The clerk cannot mark the rule **only** when the first result is no. Let the supplier mark it before handing over the message, get the clerk the missing distinction in time, or identify the rule with every message if the terms allow it. If the clerk’s mark is delivered reliably with the answer, the parties can mark just one rule and let the unmarked answer identify the other ([A.6.RO §4.6](https://fpf.tools/A.6.RO:4.6)).

