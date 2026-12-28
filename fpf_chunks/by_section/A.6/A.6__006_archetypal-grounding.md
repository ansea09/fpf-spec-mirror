---
chunk_kind: "child"
pattern_id: "A.6"
pattern_title: "Signature Stack: Classify and Place Boundary Claims"
section_id: "A.6:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6/A.6__006_archetypal-grounding.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "A.6 — Signature Stack: Classify and Place Boundary Claims"
  - "A.6:5 — Archetypal Grounding"
line_start: 16077
line_end: 16305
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
  - "Rewrite as declarative predicate"
  - "Work versus non-Work effect"
  - "acceptance"
  - "actual occurrence"
  - "and evidence"
  - "atomic L/A/D/E claims"
  - "delivery"
  - "in invariants"
  - "publication face"
  - "reference predicates by ID or canonical location from CC when needed"
  - "separate result"
  - "signature and mechanism declarations"
  - "six-way authority-word branch"
  - "undermines auditability"
  - "“MUST” is used as an obligation operator inside a Definition: block"
---

### A.6:5 - Archetypal Grounding

> **Informative.** Worked examples for learning the L/A/D/E claim-classification discipline; they do not add requirements beyond A.6:7.

#### A.6:5.1 - Apply the same classification to different boundary subjects

The payment and evaluation cases below distinguish declaration, admissibility, governance and actual effect or evidence claims. Classification determines where a claim belongs; its subject pattern determines whether the claimed object or relation obtains. Keep that object distinct from the episteme stating the claim and its publication carrier.

#### A.6:5.2 - Payment-processing System and its API boundary

**System:** the payment-processing System supplying the “Payment Authorize” service. A merchant asks what an approval message establishes about a particular payment. First recover what `APPROVED` means under the applicable rule. Then ask what establishes that this request received such a decision under that rule. If the question concerns the actual reservation and the message alone leaves it open, look for the transaction evidence that settles it.

* **Signature layer (A.6.0).**

  * Vocabulary: `PaymentRequest`, `AuthDecision`, `MerchantId`, `Money`, etc.
  * Law: when the service sends an `APPROVED` reply it holds the requested amount for this request, and `reservedAmount` reports that amount.
  * Applicability: bounded context “Payments Authorization”.

* **Mechanism layer (A.6.1).**

  * Admissibility gate: request is admissible iff `tokenValid ∧ merchantActive ∧ amountWithinLimit`.
  * Boundary transport details: HTTP headers and idempotency-key carriage. Declare canonical currency-conversion operations under A.6.1.
  * The local Audit and observability section specifies required evidence carriers (e.g., `AuthorizationRecord` event, log entry) and their fields, correlation IDs and retention class. Retention prescriptions and claims about individual retention duties remain in D.

* **Actual occurrence and work layer.**

  * The payment-handling occurrence is `U.Work` only when its actual performer first has the A.13 core and A.15.1 independently admits the occurrence from its Method, time, containing System, and other required direct facts. The A.13 basis includes the assignment in force. Use F.6 if this account must also establish that the performer handled this payment under that assignment. Failing to establish that link alone leaves the Work intact. Recheck any admission premise the finding undermines.
  * The ledger reservation change, event emission, timer transition, or retry effect is a separate actual-occurrence claim under A.3/A.3.4 or its interaction or causal-use pattern. Check each effect separately: knowing that the payment Work occurred does not show that the ledger changed, an event was emitted, or a retry happened.
  * Traces, logs, and metrics enter an A.10 evidence path for the effect being relied on; carrier presence creates neither Work nor change.
* **Publication faces (MVPK).**

  * PlainView: narrative for stakeholders (what the service promise is, in plain terms).
  * TechCard: signature or mechanism details (types, error codes, version policy, admissibility predicate refs).
  * InteropCard: machine‑exchange oriented boundary details (canonical field names, schema refs, transport bindings).
  * AssuranceLane: evidence bindings (which carriers exist, how to adjudicate `E-*` claims, retention and access duties by reference).

**Effects-and-handlers analogy.** In this software example, the signature exposes the operation interface. A.6.1 governs declared operation semantics and the separate realization relation; the realizing entity supplies the concrete handler implementation. Suppose the processing code requests an audit entry after approval. Here a deep handler records the approval and handles the audit request when it resumes the processing code. It writes the entry. A shallow handler returns the same approval but resumes the code under a handler that acknowledges the audit request without recording it. The reservation law can hold under both. If a client relies on a retrievable entry, the second arrangement fails that use (§4.7).

**Classification example:**

* “A request is admissible iff `tokenValid ∧ merchantActive ∧ amountWithinLimit`” belongs in Quadrant A (the declared admissibility gate).
* “Clients MUST include Idempotency-Key” is a D prescription. If an admission rule also requires that header, reference that rule’s predicate; the three-condition predicate above does not include it. An obtaining individual `U.Commitment` additionally needs the actual bearer, constitutive rule, instituting basis and direct predicate under A.2.8.
* “System emits AuthorizationRecord” is ambiguous between a generic emission rule and an actual event report. Only the actual-event reading belongs in E, with its occurrence basis supplied; the wording alone does not choose that reading.

**Changing this API.** Suppose the proposed replacement keeps the fields and the three-condition admission predicate above, but changes `APPROVED` to mean only that a request was queued. Apply §4.7 to an existing client that relies on the stated reservation law. The new meaning no longer guarantees a reservation at response time, so preserving the message type is insufficient for this replacement. Keeping `APPROVED` for an actual reservation preserves this claim; introducing `PENDING` calls for a further check. The old merchant ships on approval and rejects any other reply. If the new service sends `PENDING` and later makes a reservation, the merchant can abandon the order while the service holds the money. To permit that branch, agree who awaits the decision, when they can cancel and how the service learns of cancellation. Other compatibility conditions remain to be checked.

Alternatively, suppose the replacement adds `hasHeader(Idempotency-Key)` to the admission predicate. The existing D prescription already requires that header, but the old A predicate admits requests without it. For clients promised the old admitted-input set, the added condition is a restriction. For a use explicitly limited to requests that already carry the header, this restriction excludes no additional input. The compatibility conclusion therefore names the receiving population. Changing only the `AuthorizationRecord` schema instead returns to its consumers and evidence links; it need not change either the reservation law or admission rule.

**Can we send the approval sooner?** Suppose the service always waits for the merchant to receive the authorization record before sending approval. The terms require both deliveries but leave their order open. Once the money is reserved, could we send the two together? The merchant looks up the record on approval. Either delivery can now arrive first. To use the earlier reply, could the merchant ship on approval alone and match the record later by request ID? Check what shipping requires, that the match can still be made and that it will be in time. If the record itself is required to authorize shipment, an earlier approval alone cannot advance it (§4.1).

**Can another client undo the guarantee?** Suppose the terms also require a reservation to stay in place until settlement or an authorised release. The replacement tracks provisional and confirmed reservations separately. Both count if both hold the money. On migration, every existing hold needs a corresponding hold, including its outstanding release conditions. A total alone could leave open which merchant the reservation protects. Require the account and request references if the transfer otherwise cannot tell where to put the hold. A new housekeeping operation can erase a provisional hold before either event. Balances may be valid both before and after erasure, and every initial approval may have reserved the correct sum. Yet a merchant who relied on the hold can now lose it. Either protect both kinds of hold from that operation or change the undertaking (§4.7).

**What if a reply goes missing?** For each attempt, a handler in the merchant's program resumes its waiting computation once, with a decision or a timeout. If the merchant submits the request again, the service could still reserve the amount twice. To promise one reservation per request, check which attempts the service can recognise as the same request and what the retry does to the first hold. While the reservation stands, returning the first approval on each retry can still leave a cycle of lost replies and fresh attempts. After a valid release, that same reply would report a past approval. It could no longer serve as a new `APPROVED` reply under the stated law. If receipt is promised, what rules out endless retries?

#### A.6:5.3 - Published evaluation protocol

**Episteme:** A published “Model Evaluation Protocol” for a safety‑critical classifier.

* **Signature layer:** names operations such as `Evaluate(model, dataset) → Report` and states metric definitions (AUROC, calibration error) as Laws. A.6.1 governs the corresponding operation declaration and its argument/result meanings.

* **Mechanism layer:** the entry predicate requires the declared dataset/license condition, measurement-environment constraints and pinned seeds. Classify a separate institutional permission claim under its own `A6-AW-*` branch when one is made.

* **Deontics and commitments:** the protocol may prescribe that reviewers use dataset vX.Y and that authors publish MVPK faces and cite the measurement environment. If an organisation has an individual review-SLA duty, identify that actual admitted System or other A.2.8 party as bearer and establish the direct `U.Commitment` predicate. Any system-role classification or assignment remains a separate possible applicability ground.

* **Effects and evidence:** the dated evaluation run is a Work occurrence only when A.15.1 grounds it; its result episteme, any model or dataset change, and the report publication remain separate. Report files, logs, hashes, and trace IDs support the selected claims through A.10 but create none of those occurrences or results.

**Non-Work E contrast.** A seedling's spontaneous first-leaf unfolding can be an actual A.3.4 transformation with no performer, assignment, method, or Work occurrence. Measurements may support that change claim through A.10; neither the observation work nor its carrier becomes the change.

* **Multi‑view (MVPK face designators):**

  * PlainView for decision makers: what this protocol means for assurance.
  * TechCard for engineers: metric definitions named by value, admissibility predicates, and a clearly marked **Norms-and-commitments** section (D‑claims) for governance.
  * InteropCard for exchange-oriented consumers: conceptual field names, anchors, and schema references.
  * AssuranceLane for auditors: evidence map (which carriers support which occurrence claims) and adjudication steps keyed by `E-*` IDs.

This protocol description connects metric definitions with conditions for an evaluation and interpretation of its report. The signature stack keeps those claims available to their different uses.

**Where did the qualification go?** The TechCard ties an evaluation result to vX.Y under the specified measurement conditions. The PlainView says that the model meets the threshold in use. A model can pass on vX.Y and fail on the intended population. Unless a separate source supports the broader claim, restore the data and conditions to the decision maker’s answer. If a translator uses one term for both populations, send the qualification separately or withhold that conclusion. Both faces could have displayed the same number (§4.3).

#### A.6:5.4 - Example of two replacements that work separately and fail together

Suppose the evaluation in §5.3 compares each of its two metrics with a fixed limit. For a particular run, the reviewer needs the reported answer to each question. Did the first metric meet its limit? Did the second? All four combinations are possible. Two reporting systems read the same evaluation result. Each currently sends both answers. All versions include the run identifier. The reviewer has no other evidence and knows which versions sent the reports. Both reports arrive in time.

Each provider proposes to send only the first answer. Either change works while the other system still sends both. Hold the run identifier fixed. Consider two possible results with the same first answer and different second answers. If both providers change, the reviewer gets identical reports in these two cases.

**How to design a compatible change.** Suppose the first system will always send the first answer. That separates every pair of cases where the first answers differ. For the remaining pairs, hold the first answer fixed and vary the second. What could the second system report that would change each time? It could send the second answer. It could also report whether the two answers agree. That report also changes whenever the second answer alone changes. The reviewer can copy the first answer on agreement and reverse it on disagreement. The two providers can now change versions independently.

**What if the reviewer learns the version too late?** Now allow both ways of shortening the second report. Suppose the first system sends just the first answer, “no”. The second sends “yes”. If it sent the second answer, that answer was yes. If it reported agreement, the second answer was no. A version identifier delivered after the review cannot settle the question in time.

**Back to the receiving use.** Recovering both answers establishes what the evaluation reported. To establish who selected the criteria, who ran the evaluation and who used its result, follow the evidence for each claim (§4.4). If a correction could have supplied the answer, recover the first assessment. What had reached the evaluator by then, and what did the evaluator do with it (C.44 §4.6)? To reconsider the proposed reporting freedoms, return to §4.7.1.

#### A.6:5.5 - Which requests should appear in the audit?

Apply §4.2 to the policy before looking for evidence. Consider a sentence combining a “MUST”, a gate predicate and a statement about logging.

*Before (mixed, not classifiable yet):* “Clients **MUST** include header `X`; otherwise the request is invalid and the system logs `NotAdmissible`.”

*Recovered source clauses:*

* “Clients **MUST** include header `X`.”
* “If a request lacks header `X`, the request is invalid.”
* “If a request lacks header `X`, the system logs `NotAdmissible`.”

Recover the intended invalidity/admissibility meaning before fully classifying the second clause. Does the third clause describe how the system behaves or prescribe what it must do? Neither reading reports a particular occurrence. Below we add a prescription explicitly.

*Additional hypothetical illustration.* Suppose a separate boundary policy defines invalidity here as failure of the entry condition below and adds an implementer duty to the quoted Clients duty. Also suppose the observation stated in `E-OBS-1` occurred in this hypothetical case:

* `A-AC-1` (Quadrant A, Mechanism.AdmissibilityConditions): `hasHeader(req, "X")` is a necessary entry condition.
* `D-CL-1` (Quadrant D, Norms-and-commitments): “Client implementers **MUST** include header `X` in each request to this boundary (`A-AC-1`).”
* `E-OBS-1` (Quadrant E, Evidence-and-carriers): “For the selected request `req` lacking header `X` (`A-AC-1`), the system logged `NotAdmissible`; the observer recovered its `AuditLogEntry{code="NotAdmissible"}` in the audit stream.” What establishes the logging rule? How can we check the other requests?

**Whose task is it?** A duty to “satisfy `A-2`” in §5.9 would be ambiguous. Rejecting a request without `X` respects the entry condition. It does not supply the header. Apply §4.6 to separate the duties. An investigator needs the log to check what happened. That need does not itself assign a duty to keep it.

**Example of checking a claim about one request.** Following §4.1.1, suppose a request register (`Carrier.AuthorizationRecord`) lists each attempt and whether it carried header `X`. Within one trace the register assigns each attempt a distinct `requestId`. The audit log uses the same identifiers. The auditor checks for an entry bearing that pair of identifiers and the required code. The policy’s `D-LOG-1` requires logging `NotAdmissible` for every attempt lacking `X`, even one admitted in error. `D-RET-1` governs retention.

```
AssuranceLane:
  viewRef: <ViewId>
  viewpointRef: <ViewpointId>
  boundaryRef: <BoundaryId>
  version: <SemVer or revision>
  evidence:
    - E: E-OBS-1
      carrierRefs: [Carrier.AuthorizationRecord, Carrier.AuditLogEntry]
      measurement:
        conditions: "on every request lacking header X (A-AC-1)"
        vantage: "Operator and auditor pipeline"
        correlation: ["traceId", "requestId"]
      adjudication:
        check: "For each attempt lacking X, look for NotAdmissible with the same traceId and requestId."
        criteriaRef: "D-LOG-1 (apply to the request in E-OBS-1, §5.5)"
      references: [A-AC-1, D-LOG-1, D-RET-1, Mechanism.AuditObservability]
```

Two attempts in one trace could both lack `X` while only one has a log entry. Matching on `traceId` alone would associate the entry with both. Start with all requests lacking the header, including any the system failed to reject. Keep attempts without a match in the comparison. If no entry matches, could sampling, delay or loss explain its absence? Before concluding that the system failed to log the event, show that any such entry would have been visible to the auditor. To claim complete coverage, also establish that the register covers every relevant request.

If the two attempts require distinct entries and the complete log for them has just one, one is missing. Even without the request IDs we could establish that shortfall. To identify the affected request, check the correlation keys and their use under §4.1.1.

#### A.6:5.6 - Does a service level imply a penalty?

> **Informative example: guarantee, SLA, measurement and enforcement.**
>
> *Before (mixed contract prose):* “The service **guarantees** 99.9% availability per calendar month and **MUST** keep p95 latency under 200ms; breaches are penalized; operators **SHALL** alert on violations.”
>
> *Recovered source clauses:*
>
> * “The service **guarantees** 99.9% availability per calendar month.”
> * “The service **MUST** keep p95 latency under 200ms.”
> * “Breaches are penalized.”
> * “Operators **SHALL** alert on violations.”
>
> Recover the guarantee's meaning and bearer, the measurement and acceptance basis, and the breach trigger, penalty and applicable parties. Use **A.6.C** for the unresolved contract meanings and **A.6.B** to classify the resulting atoms. The split alone does not settle them.
>
> *Additional hypothetical illustration.* Suppose a separate policy identifies Provider and the service being measured, states the exclusions and workload `W`, defines the availability and latency metrics, and sets the two criteria in `D-SLA-1`. It requires paging within five minutes of a breach. The following E-claims assume that the stated evaluations and observation occurred in this hypothetical case; the alert observation concerns a separate violation case.
>
> * `D-SLA-1` (D). Under the stated exclusions Provider **SHALL** maintain monthly availability of at least 99.9% and p95 latency below 200 ms under `W`.
> * `E-SLA-AVAIL-1` (Quadrant E, Evidence-and-carriers): “The evaluation of the observed calendar month `T` reported `availability ≥ 0.999`, with measurements recorded in carrier `UptimeProbeSeries` from viewpoint `VP.ExternalMonitor`.”
> * `E-SLA-LAT-1` (Quadrant E, Evidence-and-carriers): “The evaluation under workload `W` reported `latency_p95 < 200ms`, with measurements recorded in carrier `LatencyMetricSeries` from viewpoint `VP.Client`.”
> * `D-OPS-ALERT-1` (D). Operators **MUST** page within five minutes of either `D-SLA-1` breach.
> * `E-ALERT-1` (E). A separate breach record identifies the incident and breach time. `AlertEvent{incidentId,ruleId,firedAt,target}` names that incident, when the rule fired and its intended target. Compare the operator’s page time with the breach time. Firing alone establishes neither paging nor receipt.
>
> These added policy and observation premises do not resolve the original guarantee, duty bearer or penalty clause.

**Can we decide from two p95 reports?** Suppose the latency test uses the observation at rank ⌈0.95n⌉ in increasing order. Two sites each report twenty requests under `W`. At the first all took 100 ms. At the second eighteen took 100 ms and two took 300 ms. Their p95s are 100 and 300 ms. Together the 38th time is 100 ms, below the limit. Now at the second site replace three of the 100 ms readings by 50, 50 and 200 ms. Each site's count, sum and p95 stay the same. The 38th time is now 200 ms, which fails the strict test. By §4.1.1, ask instead for the count below 200 ms and total count at each site, checking that the sites partition the same eligible workload. For N requests the verdict is positive exactly when at least ⌈0.95N⌉ fall below the limit. For this verdict the counts suffice. They need not tell us the actual p95.

Return to §§4.2 and 4.4. Even if both measured results meet the written limits, which workload and exclusions govern the promised service? The alert record for another incident cannot settle that question.

#### A.6:5.7 - What could approval establish about rollback?

Suppose the reviewer sees a badge reading “API-7 approved for production”. The observation establishes what appeared there. The following examples are informative. They separate authority wording from the evidence, assurance, commitment, gate-passage, or Work claim being made.

*Before (mixed):* "This API is approved for production use and guarantees safe rollback."

*Recovered source clauses:*

* “This API is approved for production use.”
* “This API guarantees safe rollback.”

Recover the approval's direct object and ground under the applicable `A6-AW-*` row, and the rollback subject and safety predicate. Both source claims remain unresolved until that meaning is supplied.

*Additional hypothetical illustration.* Assume supplied signature vocabulary defines the API operation and rollback terms; a separate boundary policy gives the request-admission predicate, policy window and exclusions. It requires the provider to enforce that predicate. Suppose the reviewer also saw the approval badge. For `E-API-1`, additionally assume that a named evaluation of an independently identified rollback occurrence reported success under a stated success criterion and observation basis:

* `L-API-1` (Quadrant L): the API operation and rollback terms are defined in the supplied signature vocabulary.
* `A-API-1` (Quadrant A): a request is admissible only under the named subject, action, object, context, and policy-version predicate.
* `D-API-1` (Quadrant D): the policy requires the provider to enforce `A-API-1` within the stated window and exclusions. If the claim is instead that one actual provider or operator bears this duty, cite its separately instituted A.2.8 commitment.
* `E-API-1` (Quadrant E): the named evaluation reported rollback success under its stated success criterion. Possible evidence inputs include the named work traces, audit records, or metrics. A gate decision carrier may support the gate-passage claim; rollback execution needs its own occurrence and evidence basis.

In this additional case, `A-API-1` applies `A6-AW-GATE`. The observation of the approval badge is an `A6-AW-SOURCE` claim; any further approval claim needs separate classification and grounds. The original production approval and safe-rollback guarantee remain unresolved. A success result alone does not establish the unspecified safety claim.

**What if the deployment changes?** The badge is still there. This time the operator has an access decision for the earlier build. The new build followed removal of the operator from the release group. Policy requires a decision from a single state of group membership and permissions at least as recent as this build's publication. The old decision predates the removal. Obtain another for this operator and build. If this route requires membership and the operator is still outside the group in the state used for the new decision, this route fails. Check the remaining rules before predicting the answer. Even a fresh `Allow` decision does not establish rollback safety (§4.2.1).

Apply §4.2.1. “Deploy because it would reduce harm” calls for a separate causal argument under C.28. Even a sound argument for that consequence would leave open who may deploy and whether the gate passed.

#### A.6:5.8 - From a promise to a deployment

**Optional-object example.** `SVC-DEPLOY-1` states promise content. Admitted system `ReleaseManager-4` performs `SA-4711 : U.SpeechAct` under `ReleaseManager-4@ReleaseShift`; the exact policy may institute `COM-4711 : U.Commitment` or `PER-4711 : GrantedPermissionRelation@Context`. Later admitted system `Operator-7` performs `DeployRun-4711 : U.Work` under its covering assignment.

If the application returns `ReleaseArtifact-4711`, cite the exact A.6.1 application and result binding. To claim the artifact as a result of `DeployRun-4711`, establish the applicable `WorkResultRelation` for that run and artifact. For delivery, establish the separate transfer relation defined by the pattern governing that artifact. For acceptance, identify the acceptance relation, its participants and the facts its rule requires ([A.15.1 §4.6](https://fpf.tools/A.15.1:4.6)). Include a verdict or evaluation result where required. Identify dated evaluation Work when the claim depends on that occurrence.

An A.10 path may support whichever one of those claims is relied on. Omit every absent object: the Work can occur without a result, delivery, acceptance, or evidence-use claim.

Return to §4.4. The deployment took place. Has the transfer occurred? Find the event and the rule that establish it. Does acceptance require the recipient to have received the artifact? If the rule allows another route, test that route too.

#### A.6:5.9 - Where statements go

> **Informative.** Classification examples for learning the discipline; they do not add requirements beyond A.6:7.

The table below uses near‑everyday spec phrases. The same visible words appear in different quadrants depending on what they *do*.

The `A.7 primary layer` field below identifies the claim's EntityOfConcern, with its kind when needed; it is not a layer selected from the quadrant. The concern may itself be a Description episteme or publication carrier and remains separate from the episteme carrying the claim.

| ID | Example statement (typical wording) | Matrix quadrant | Put it under… | A.7 primary layer |
| --- | --- | ---: | --- | --- |
| `L-1` | “`op f` is **defined iff** `P(x)` holds.” | L | Signature → **Laws** (`Definition:`) | Operation `f`; the relation of `x` to `f` is unresolved |
| `L-2` | “For all requests, `idempotencyKey` is **unique** per subject.” | L | Signature → **Laws** (`Invariant:`) | Requests' `idempotencyKey` values; the request population and `subject` are unresolved |
| `A-1` | “The mechanism may be applied only if `tokenValid`.” *(rewrite as predicate: `admissible(req) implies tokenValid(req)`)* | A | Mechanism → **AdmissibilityConditions** (entry gate) | Entry predicate `admissible(req) implies tokenValid(req)` |
| `A-2` | “A request is admissible only if header `X` is present.” | A | Mechanism → **AdmissibilityConditions** (mechanism entry case) | Request-entry predicate requiring header `X` |
| `D-1` | “Client implementers **MUST** include header `X` in each request (`A-2`).” | D | Generic prescription. An individual duty additionally requires the bearer and commitment under A.2.8. | The rule requiring `X` even on requests that would be rejected. |
| `D-2` | “Authors **MUST** publish a versioned MVPK face for this boundary.” | D | Conformance Checklist and publication norms (authoring plane) | Normative rule requiring authors to publish this boundary's versioned MVPK face |
| `D-3` | “Operators **SHOULD** rotate keys every 90 days.” | D | Norms: state the prescription; if an individual duty is claimed, identify its actual bearer, direct A.2.8 predicate, and any separately obtaining system-role assignment used only for applicability | Normative rule recommending that operators rotate keys every 90 days |
| `D-4` | “Implementers **MUST** expose audit‑log carriers via endpoint `/audit`.” | D | Norms-and-commitments (exposure duty) *about carriers* | Normative rule requiring implementers to expose audit-log carriers via `/audit` |
| `D-5` | “The vendor commits to `99.9%` availability over window `T` (SLA).” | D | Commitments and SLA: identify the actual admitted vendor System or other A.2.8 party as duty bearer, the direct commitment predicate, constitutive rule, required basis, window, and exclusions; any system-role assignment is only a possible applicability ground | The vendor's individual availability commitment |
| `E-1` | “`LedgerBalance-L17` changed from 80 to 65 across interval `T` under the stated account-continuity rule.” | E | A.3/A.3.4 actual transformation claim; no Work is inferred from the delta alone | Change of `LedgerBalance-L17` across `T` |
| `E-1-EVID` | “`AuditRecord-L17` evidences `E-1` for audit use under the stated source, window, and A.10 path.” | E | Evidence relation and carrier for the already named change | A.10 support relation from `AuditRecord-L17` to claim `E-1` for audit use |
| `D-6` | “Operators **MUST** retain audit‑log carriers for 30 days.” | D | Retention policy (deontic) *about carriers* | Normative rule requiring operators to retain audit-log carriers for 30 days |
| `E-2` | “`latency_p95 ≤ 200ms` under workload `W` using measurements recorded in carrier `LatencyMetricSeries` from collector `C`.” | E | Measured-property claim with measurement conditions; subject unresolved | Entity whose latency is measured: unresolved; `LatencyMetricSeries` is the measurement carrier, not that missing referent |

Apply §4.5. “Shall” may state a duty or introduce a condition for admission. “Guarantees” can report a commitment or a measured property. For “the service shall respond”, recover the service provider, meaning of the promised response, bearer and instituting basis before attributing an individual commitment. In `E-2` we know where the measurement was recorded. We still need to know whose latency was measured.

