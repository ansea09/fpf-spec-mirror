---
chunk_kind: "child"
pattern_id: "A.6.B"
pattern_title: "Boundary Norm Square (Laws / Admissibility / Deontics / Work‑Effects)"
section_id: "A.6.B:8"
section_title: "Archetypal Grounding (Tell–Show–Show)"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.B/A.6.B__010_archetypal-grounding-tell-show-show.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.6.B — Boundary Norm Square (Laws / Admissibility / Deontics / Work‑Effects)"
  - "A.6.B:8 — Archetypal Grounding (Tell–Show–Show)"
line_start: 17468
line_end: 17864
dependencies:
  - "A.10"
  - "A.2.3"
  - "A.2.8"
  - "A.2.8.PER"
  - "A.2.9"
  - "A.6"
  - "A.6.0"
  - "A.6.1"
  - "A.6.3"
  - "A.6.B"
  - "A.6.C"
  - "A.7"
  - "B.3"
  - "E.10"
  - "E.10.D2"
  - "E.17"
  - "E.17.0"
  - "E.8"
  - "U.Commitment"
  - "U.Mechanism"
  - "U.Signature"
  - "U.SpeechAct"
keywords:
  - "(MUST"
  - "(ii) claim that evidence carriers exist (that is E-)"
  - "(ii) encode runtime entry predicates (those are A-)"
  - "Keeps normative content"
  - "MAY"
  - "MUST NOT"
  - "SHALL"
  - "SHOULD"
  - "SHOULD NOT"
  - "The key words MUST"
  - "accountable norms and grants"
  - "actual exercise"
  - "an individual-duty D- claim MUST name its actual bearer and separately obtaining U.Commitment"
  - "and SHALL have their RFC 2119/8174 meanings only when capitalized as shown"
  - "and evaluated results distinct"
  - "as if it were an agent obligation"
  - "as if it were an agent obligation. (It is a gate predicate"
  - "as operators"
  - "atomic L/A/D/E claims"
  - "conflict claims"
  - "direct obtaining conditions"
  - "entry predicates"
  - "establish the separate relation under §5.3"
  - "evaluated findings"
  - "finding"
  - "individual institution"
  - "laws"
  - "not a duty.)"
  - "observable effects and evidence"
  - "observed condition or support relation it reports"
  - "or (iii) assert evidence existence or measurement outcomes (those are E-*)"
  - "or (iii) impose a duty to enforce the gate (that is D-*). For responsibility"
  - "or MAY) as operators inside the law or definition itself"
  - "responsibility"
  - "then establish the E result under its own predicate"
  - "they report adjudicable results rather than obligations"
  - "what establishes it and any evidence used for reliance"
  - "”) used as operators inside L- or A- predicates (should be D- that references L-/A-)"
---

### A.6.B:8 - Archetypal Grounding (Tell–Show–Show)

> **Informative.** Examples for learning the square; they do not add requirements beyond A.6.B:10.

#### A.6.B:8.1 - Tell (universal rule)

When a rule changes, the reader must be able to find which other claims relied on it. Separate claims with different jobs, keeping conditions, exceptions and choices attached to the claims they govern (§4.2). Classify each in exactly one quadrant of the Boundary Norm Square. Where a claim materially depends on another, even in the same quadrant, refer to that claim by ID or canonical location. A later change can then be followed across the boundary and its effect checked at the point of use.

#### A.6.B:8.2 - Show #1: Effect signature vs handler (post‑2015 effect systems)

An effect interface declares operations; handlers supply computation behavior. To describe a deployed service using that interface, recover the additional semantic, admission, normative and observation claims that its use needs:

* **L:** defines the operation vocabulary and the semantic laws required of this service's realizations.
* **A:** defines when the operation is admissible (runtime guard predicates).
* **D:** states who must enforce guards and what the provider commits to (operator and implementer duties; SLAs).
* **E:** ties “what happened” to observable carriers (traces, logs, metrics, and events) so commitments can be adjudicated.

The square prevents accidentally writing handler obligations as laws or treating observability as a definition.

**Who had to do what?** A draft says “clients must satisfy the applicability”. Is the specification limited to clients using this interface, or does the handler test each request? The author recovers the declared scope and a distinct entry rule. Within that scope the handler admits a request exactly when it includes field `X` ([§5.2](https://fpf.tools/A.6.B:5.2), A). The rule says nothing yet about what any particular client owes.

`APIEntryPolicy-v4` requires covered clients to include `X` in every request. This is the generic D claim. For `ClientIntegrator-A`, establish the separate commitment `COM-17` to include `X` before asserting the individual duty. Likewise, the policy requires covered providers to reject requests lacking `X`. Provider `S` has taken that duty under commitment `C`. Each D claim refers to the same A rule ([§6.2.1](https://fpf.tools/A.6.B:6.2.1)).

Yesterday the handler rejected a request missing `X`. Its log records the failed check and the rejection for that request. These E claims can support a judgement about that enforcement. Recover the actual work and the link to the log before relying on it ([§6.2.2](https://fpf.tools/A.6.B:6.2.2)). A separate policy requires covered providers to retain those logs. The observation from yesterday leaves retention through the audit date open ([§6.2.3](https://fpf.tools/A.6.B:6.2.3)).

**Who chooses the record?** Change the rule for the next audit. A request now qualifies exactly when it includes both `X` and `Y`. The auditor knows the handler applies the rule correctly and exactly one of those two fields was missing from a rejected request. The auditor has no other information about which one. Suppose `S` must supply either the request trace or the rejection notice, at its own choice. The revised terms let the auditor choose which record is due. Either record can arrive under either version. If the auditor requests the trace in time and `S` supplies only the notice on time, `S` fulfils the original duty but fails the revised one. Both records identify the request. The notice says only that it was rejected. The trace also identifies the missing field. With the notice alone either omission is still possible. Even timely fulfilment under the original terms can leave the auditor unable to name the field. Return to [§4.4](https://fpf.tools/A.6.B:4.4) before proposing a different duty.

#### A.6.B:8.3 - Show #2: ML evaluation protocol boundary (reproducibility discipline)

A published “evaluation protocol” boundary (common in modern ML governance) benefits from classification:

* **L:** metric definitions and invariants (e.g., what counts as AUROC; data partition invariants).
* **A:** admissibility gates (dataset usage-term constraints; pinned environment constraints; seed policy).
* **D:** checker and author duties (publish required faces; use declared dataset version; retention duties for run evidence carriers).
* **E:** admitted system `EvaluationRunner-A` performed `MLProtocolEvaluation-T1 : U.Work` over `Model-M1`, `Dataset-D7`, the pinned environment and seed policy, and evaluation window `T`; the application of the AUROC metric defined by the L claim returned `AUROCResult-T1` with `measuredAUROC=0.91`.

  When a checker, gate, or audit decision needs a replayable source-to-use account for that result, an A.10 evidence-provenance path links it to carriers `RunLog-T1`, `DatasetHash-D7`, `EvaluationReport-R1`, and `TraceSet-T1`.

The square keeps “must use dataset vX” (D) separate from “evaluation is admissible iff dataset usage terms match” (A), and both separate from “`MLProtocolEvaluation-T1` returned `AUROCResult-T1(measuredAUROC=0.91)`” (E). The report and log carriers may support reliance on that result; producing a carrier is not the measured result.

#### A.6.B:8.4 — Worked Rewrite Kit (informative, recommended)

> **Informative.** These cases apply the authoring method in §4.4 and the rules for atomicity, L/A/D/E classification, explicit references, triangle decomposition and grounded dependencies. Use the case whose receiving question matches the present work.

##### A.6.B:8.4.0 - Goal

For the receiving question established in §4.4, recover the meaning of a boundary sentence that mixes “laws / gates / duties / evidence” and produce:

1. **atomic L/A/D/E-classified claims**,
2. **explicit references by claim ID or canonical location**,
3. **a readable recomposition** (separate Tech and Plain forms when their readers need them).

##### A.6.B:8.4.1 - Micro-procedure (Atomize → Classify → Triangle → Link → Bind References → Recompose)

Use this procedure to express the claims selected through §§4.4–4.5.

**Step 1 — Atomize.** Split mixed prose into atomic claims. Classify each in exactly one quadrant. Keep alternatives within a single duty together (§4.2).

**Step 2 — Classify (L/A/D/E).**

* **L** if the claim is **truth‑conditional** and adjudicable *in‑description* (inspection, proof or type validation, or model reasoning **over declared assumptions**): definitions, invariants, typing and well-formedness constraints.
  **Guardrails:** `L-*` MUST NOT (i) use RFC deontic keywords as operators, (ii) encode runtime entry predicates (those are `A-*`), or (iii) assert evidence existence or measurement outcomes (those are `E-*`).
* **A** if it declares a **gate predicate**: when a named action or application is admitted under its governing rule (“admissible iff …” for a full rule as in §5.2). If entry is ruled out whenever the condition fails, write “admissible only if …”. If the condition secures entry in every covered case, write “admissible if …” (§5.2). State the condition as a predicate; a duty to satisfy or enforce it is a separate D claim.
  **Guardrails:** `A-*` SHOULD be written in predicate form and MUST NOT (i) use RFC deontic keywords as if it were an agent obligation, (ii) claim that evidence carriers exist (that is `E-*`), or (iii) impose a duty to enforce the gate (that is `D-*`). For responsibility, establish the separate relation under §5.3.
  *(Do not confuse this with `Signature.Applicability`: applicability scopes intended meaning and intended use; it is not a runtime entry gate.)*
* **D** for a generic prescription, individual duty, recommendation-as-duty, prohibition, commitment or entitlement under the **Grant or norm** row in §4.5.
  **Guardrails:** The rule can be stated without inventing an individual relation. Establish the individual duty or permission on its own grounds (§5.3). A system-role kind or assignment can help determine eligibility.
* **E** if it reports an actual occurrence, evaluated finding, observed condition or evidence support under §5.4. A claim stating the normative content or obtaining duty or entitlement itself follows D; an evaluation or occurrence concerning it has its separate E claim.
  **Predicate-specific minimum:** name the `E-*` predicate and object, then any occurrence (including Work, evaluation or observation), scope/window, comparison frame, and other settling conditions that this predicate needs. Add an evidence or source-use relation when the receiving use needs that support; identify a carrier, schema, viewpoint or consumer only when that item matters to the use.
  **Guardrails:** `E-*` SHOULD NOT use RFC deontic keywords and MUST NOT hide a gate predicate (that is `A-*`). A reference to `D-*` follows §6.4: identify the evidence target or normative evaluation input, then establish the E result under its own predicate.
  *(If the source sentence is “Role SHALL measure, retain, or expose …”, first decide whether it is a generic prescription about a system-role kind or a claim about one actual bearer. Classify either as **D**, but assert an individual commitment only on the second route.)*

**Step 3 — Triangle decomposition.** Recover the observability clause's predicate
and modality under §6.3. Use the A/D/E triangle only when the source states an
entry condition, a generic prescription or individual duty, and an actual
observation or result:

* **A**: the condition for the named action or application to be admitted,
* **D → A**: which policy prescribes keeping or enforcing the predicate, or which actual bearer has that separately instituted duty; any responsibility relation is stated separately under its direct domain predicate
* **E → A**: the actual observation or result and, when needed, the evidence or
  traces used to adjudicate the predicate.

A prescription or duty to produce or retain evidence stays in D. A check may need that evidence even when nobody is obliged to produce it. Preserve an expectation
or plan without inventing an actual E result.

**Permission-word branch.** Use [§4.5](https://fpf.tools/A.6.B:4.5) for the `A6-AW-*` selection. In §8.4.5.4 the grant, its exercise and the gate decision all concern calibration. Ask which of them a later prohibition can change.

**Guideline.** Keep the gate predicate separate from the observations and results used to evaluate it. Write the predicate in `A-*`; state an actual observation or result in `E-*` and reference the gate when the result concerns its application (`E → A`).

An `A-*` predicate may consume a separately established result under §5.2; express a material dependency by reference under §6.1. That reference does not establish the result or a gate decision.

**Step 4 — Link by ID or canonical location.** Apply the
cross-quadrant restrictions in §6.4, including its informative-note
exception for L references to A/D/E. Same-quadrant references remain available.

**Common link motifs (informative).** Boundary rewrites use `D→A`, `E→A`, `D→E`, `A/E→L`, and `D→L`; `A→D/E` supplies a stated gate input, while `E→D` identifies an evidence target or normative evaluation input under §6.4.

**Step 5 — Bind references (minimal A.7 discipline).**

* Place **L** claims in `Signature.Laws` (and mechanism-local semantic laws if present). Keep **A** claims in the canonical source of their governing admission rule: mechanism applications use `Mechanism.AdmissibilityConditions`; A.21 gates use the applicable profile rule.
* Bind a generic **D** claim to its normative episteme and applicable rule content.

  Bind an individual-duty **D** claim to its actual duty-bearing System or separately governed party and `U.Commitment`; cite an assignment only when the constitutive rule uses it as a ground.

  State responsibility and authority, when claimed, through their own admitted direct relations or missing governors. Prefer ID or canonical-location references rather than restating `L-*` or `A-*` content.
* Bind each **E** claim first to its predicate/object and to any occurrence (including Work, evaluation or observation), scope/window, comparison frame, and other conditions that settle that predicate. Add a carrier/schema, evidence or source-use relation, viewpoint, and consumer only when a receiving reliance decision depends on them; a claim about a carrier's own existence or condition names the carrier as its object.

**Optional drift-control.** Add each L/A/D/E-classified claim verbatim to a Claim Register row (A.6.B:7) with its canonical location and references when this helps maintain faithful faces.

**Step 6 — Recompose into readable text.**
Select the source claims and supporting detail needed for the receiving question
under §4.4. Include only the claim classes present in the source. Use separate
Tech and Plain forms when their readers need them; both may also serve as a
teaching aid.

* **Tech recomposition**: a short **L/A/D/E-classified claim bundle** listing the
  present claims and their ID or canonical-location references.
* **Plain recomposition**: a one-paragraph narrative that *summarizes* the bundle
  and cites its claims (**no new semantics**). If you need a new constraint, add a
  new atomic L/A/D/E-classified claim to the canonical source before publishing it
  in Plain.

##### A.6.B:8.4.2 - Anti-pattern (quick)

* **AP-1 Unestablished operational-result guarantees.** An asserted operational
  result lacks the actual Work, evaluation, or observation needed to settle it.
  If the guarantee's L/A/D/E meaning is ambiguous, use `A.6.C:4.3` to recover it.
* **AP-2 Unresolved duty bearer.** “The API promises” is used for an individual duty without a recoverable bearer and independently obtaining commitment; use A.6.C when the intended meaning remains ambiguous.
* **AP-3 Gate-as-evidence.** Treating the gate predicate (A) as if it were an observation (E).
* **AP-4 Gate-as-law.** Entry predicates as signature “laws or definitions” (L) instead of `A-*`.
* **AP-5 Unresolved qualifier.** “Fast”, “secure”, “approved” or “aligned” leaves the relevant predicate, criterion or relation unrecoverable.
* **AP-6 Paraphrase drift.** Restating L/A content in D or E with changed meaning (instead of citing by ID or canonical location).
* **AP-7 Deontics in predicates.** RFC keywords (“MUST, SHALL, and related RFC keywords”) used as operators inside `L-*` or `A-*` predicates (should be `D-*` that references `L-*`/`A-*`).
* **AP-8 View-fork semantics.** Recomposition/face text introduces new `L/A/D/E` meaning not present in the L/A/D/E-classified claim set (violates “no new semantics” discipline).
* **AP-9 Applicability-as-gate.** Using `Signature.Applicability` (intended use) as a substitute for `A-*` runtime admission predicates.

##### A.6.B:8.4.3 - Example 1 — Software engineering (SLO-ish API latency)

###### A.6.B:8.4.3.1 - Draft sentence (non-conformant)

> “This API guarantees p95 latency < 200ms.”

###### A.6.B:8.4.3.2 - Atomize + Classify (L/A/D/E)

The draft leaves open whether *guarantees* states a target, an obtaining duty or an observed result. The author first recovers the receiving question: the service reader wants to know what the dated evaluation established about latency.

Recover the measurement definition, admitted operating envelope, actual evaluation and evidence support from the named sources. These are additional premises of this constructed case; the draft alone leaves them unresolved.

**Explain the dated measurement.** Under steps 2–3 of §4.4, the observed value requires its computation meaning, operating conditions and actual basis. The author therefore selects these claims:

**L-API-01 (Definition).**
For a nonempty set of requests P in the five-minute window W, measure elapsed time in whole milliseconds from receipt of each request to the end of its response. In this test all requests complete within W. Sort the times in increasing order. For n requests take the value at rank ⌈0.95n⌉, starting at one. The declared method M uses an exact histogram with one bin per millisecond.
*(Lives in Signature.Laws or a referenced measurement definition pack.)*

**A-API-01 (Gate predicate: admissibility).**
In this expanded case, the evaluation mechanism admits assessment of “p95 < 200ms” only under its declared load profile, deployment region, sampling method and window. Its entry predicate is:
`AdmissibleLatencyClaim := (region=US) ∧ (concurrency≤X) ∧ (payload≤Y) ∧ (W=5m) ∧ (M=declared exact histogram method) ∧ (P is a stated nonempty subset of requests matching F) ∧ (all requests complete in W)`
*(References L-API-01 for definition.)*

**E-API-01 (Evidence / carriers).**
For `LatencyEvaluation-T1` over `Γ_time=[t1..t2]`, carriers `TraceBatch-T1`, `Histogram-H1`, `DashboardSnapshot-D1`, and `SamplingConfiguration-S1` were produced or observed under the operating and sampling conditions in `A-API-01`, using the metric and computation definition in `L-API-01`. An A.10 evidence-provenance path links those carriers to `LatencyEvaluation-T1` and its `LatencyResult-T1`.
*(References `A-API-01` and `L-API-01` for the operating conditions and metric definition.)*

**E-API-02 (Observed value claim).**
For interval `Γ_time = [t1..t2]` under conditions pinned to `A-API-01` and using carriers in `E-API-01`, `LatencyEvaluation-T1` produced `LatencyResult-T1` with observed `p95_latency = 173ms` (computed per `L-API-01`). Here P includes only the recorded requests matching F.
*(References A-API-01, L-API-01 and E-API-01.)*

**Return to the measurement question.** The author writes: “During `[t1..t2]`, the observed p95 latency was `173ms` under the operating and sampling conditions in **A-API-01**, using the definition in **L-API-01** and the evaluation evidence in **E-API-01** (**E-API-02**).”

Each of the twenty recorded requests has one timing. In increasing order, the nineteenth was 173 ms and the twentieth was 240 ms. The test for this set passes. If the reader asks about another region or sampling method, return to **A-API-01**. What if a client relies on all the endpoints together?

**A wider question about the same service.** Which interface does the undertaking cover? Who owes the latency performance and who must publish incident notes? Could the auditor count on access to the evidence throughout the audit window? For this question, suppose the author recovers the following interface declaration and commitments.

**L-API-02 (Interface signature).**
`L-API-02` gives the endpoint set, parameter passing and units.
*(Signature-level structure.)*

**D-API-01 (Commitment).**
Under the separately obtaining `LatencyCommitment-API-01 : U.Commitment`, the admitted service-maintaining system `ServiceOperations-A` SHALL keep p95 latency below 200 ms for the full pool of requests selected by F across the endpoints in `L-API-02`. Apply `A-API-01` with P set to that entire pool and M to the method in `L-API-01`. The duty applies in every window qualifying on those terms, even if the collector loses some or all of the timings.
*Check coverage under [§4.4](https://fpf.tools/A.6.B:4.4).* Suppose an independent count at entry establishes that exactly one more request belonged to the pool in this window. The collector lost its timing after selection. The load, region and window still qualify. For twenty-one, rank twenty decides. A missing time of 180 ms would put twenty requests below 200 ms. A time of 200 ms would leave only nineteen below it. The recorded result alone cannot settle compliance. Even without the exact time, an independent record of whether this request took less than 200 ms would settle this window. [When is a count enough?](https://fpf.tools/A.6:4.1.1)

**D-API-02 (Operational duty).**
Admitted operations system `SRE-A` is the duty bearer of separately obtaining `IncidentNoteCommitment-API-02 : U.Commitment`; it SHALL publish incident notes when `LatencyCommitment-API-01` is violated and SHALL avoid claiming compliance outside `A-API-01`.
*(References D-API-01 and A-API-01 by ID.)*

**D-API-03 (Duty-to-evidence linkage).**
Admitted telemetry-maintaining system `TelemetryOperations-A` is the duty bearer of separately obtaining `TelemetryRetentionCommitment-API-03 : U.Commitment`; it SHALL retain or expose the carriers referenced in `E-API-01` for the audit window required by policy.
*(References E-API-01 by ID.)*

###### A.6.B:8.4.3.3 - Triangle decomposition

For that assurance question, the author uses §6 to connect the declared condition, the duties and the observations. Each link explains one dependency of the assurance account:

* **A-API-01** is “the predicate”.
* **D-API-01 → A-API-01** states the commitment under the gate or envelope.
* **E-API-01 → A-API-01** identifies the operating conditions under which the evidence was obtained. Check the predicate for the requests measured. To assess the duty, check it again for the full pool. Which outcomes are still possible for the requests with missing timings?
* **D-API-03 → E-API-01** identifies the carriers that `TelemetryOperations-A` must retain or make available for the audit window.

###### A.6.B:8.4.3.4 - Readable recomposition

The broader assurance question uses the following selection. The earlier measurement answer remains sufficient for its narrower question. A changed commitment requires reconsidering the duty and compliance conclusion while retaining an applicable measurement and its grounds.

**Tech recomposition (L/A/D/E-classified claim bundle, short):**

* `L-API-02` identifies the covered API endpoints and parameters.
* `L-API-01` defines p95 latency computation.
* `A-API-01` specifies when the latency claim is admissible.
* `D-API-01` states the commitment for those endpoints in each qualifying window.
* `E-API-01` identifies the evidence and conditions for checking whether `A-API-01` held.
* `D-API-02` states the operational incident-note duties.
* Under `D-API-03`, `TelemetryOperations-A` must retain or expose the carriers in `E-API-01` for the audit window.
* `E-API-02` reports observed performance under `A-API-01` for `Γ_time=[t1..t2]`.

**Plain recomposition (one paragraph, readable):**
“For the API endpoints and parameters in **L-API-02**, the latency target uses the p95 definition in **L-API-01**. The mechanism admits evaluation only under the operating conditions in **A-API-01**. `ServiceOperations-A` must keep p95 latency below `200ms` for the full pool selected by F in each window qualifying for that pool, even if no timings survive (**D-API-01**). `SRE-A` must publish incident notes for violations of **D-API-01** and avoid claiming compliance outside **A-API-01** (**D-API-02**). To assess this window, check the coverage of the records in **E-API-01**. `TelemetryOperations-A` must retain those records or make them available for the audit window (**D-API-03**). Under those operating conditions the recorded requests had an observed p95 over `Γ_time=[t1..t2]` of `173ms` (**E-API-02**).”

**Can the auditor count on access?** Suppose `TelemetryOperations-A` keeps the records throughout the audit window and makes none available to the auditor. That would satisfy **D-API-03**. Writing “retain **and** provide access” would turn this performance into a violation. Writing just “retain” would rule out the other way of meeting the terms. To establish a duty to give the auditor timely access, find the term that requires it and who bears that duty. For the audit itself, which records could the auditor retrieve in time? Which did the auditor use?

##### A.6.B:8.4.4 - Example 2 — Mechanical engineering (fit / coaxiality)

###### A.6.B:8.4.4.1 - Draft sentence (non-conformant)

> “This fit ensures coaxiality.”

###### A.6.B:8.4.4.2 - Atomize + Classify

First recover which assertion *ensures* is meant to express. In this constructed case an assembly engineer wants to know what to measure in the test of the shaft–bushing fit. Steps 2–3 of §4.4 lead to two definitions.

**L-FIT-01 (Definition).**
`coaxiality` is defined relative to a declared base axis and measurement method (datum scheme, instrument, tolerance zone).
*(Truth-conditional: “what it means”.)*

**L-FIT-02 (Interface and boundary structure).**
The boundary relation involves shaft, bushing, datum axis, tolerance class, temperature window, assembly procedure class.
*(Signature-level arity recovery / slots.)*

**Return to the interpretation question.** The two definitions tell the assembly engineer what to look up. For the shaft and bushing in **L-FIT-02**, obtain the applicable drawing and measurement procedure. Which datum, instrument and tolerance zone apply under **L-FIT-01**? Establish the required temperature and assembly conditions. This identifies what to measure. To assess conformity to this condition, obtain the measurements made as specified and compare the results with that zone. For a claim about performance in use, [check whether this test captures the behaviour needed in the enclosing system](https://fpf.tools/SYSE.2:4.3) (A.4 §4).

**Changed question: determine what was established for lot L123.** The author obtains the evaluation rule and the dated measurement facts. The admissible process envelope and actual evaluation connect the geometric meaning to this lot. Their source recovery supplies the next three claims:

**A-FIT-01 (Gate predicate).**
In this expanded case, the evaluation mechanism admits assessment of the coaxiality claim only when manufacturing and assembly satisfy the declared process envelope: material batch, temperature window, tool calibration validity, surface finish class and alignment procedure version.
*(Gate predicate; can be checked using evidence, but is not itself evidence.)*

**E-FIT-01 (Evidence carriers).**
For `CoaxialityEvaluation-L123` over lot `L123` and `Γ_time=[t1..t2]`, carriers `CMMReport-L123`, `CalibrationCertificate-C7`, `AssemblyLog-L123`, `TemperatureTrace-L123`, and `DatumSchemePin-D4` were produced or observed. An A.10 evidence-provenance path links those carriers to `CoaxialityEvaluation-L123` and its `CoaxialityResult-L123`.
*(References `A-FIT-01` and `L-FIT-01`; avoids RFC deontics.)*

**E-FIT-02 (Observed).**
For lot `L123` and window `Γ_time=[t1..t2]`, under conditions pinned to `A-FIT-01` and using carriers in `E-FIT-01`, `CoaxialityEvaluation-L123` produced `CoaxialityResult-L123`: measured coaxiality was within tolerance zone `T` (interpreted per `L-FIT-01`).
*(References A-FIT-01, L-FIT-01, and E-FIT-01.)*

The resulting account states: “For lot `L123` during `[t1..t2]`, the evaluation under **A-FIT-01** found coaxiality within tolerance zone `T`, interpreted through **L-FIT-01** and supported by the carriers in **E-FIT-01** (**E-FIT-02**).”

If the datum scheme changes, the author reopens the interpretation and fitness of the measurement for that scheme. The earlier finding retains its stated datum and conditions.

**Further question about release and later use of the evidence.** Who must maintain the process conditions? What must happen to the measurement records? Suppose the author establishes the following commitments.

**D-FIT-01 (Duty).**
Under the separately obtaining `ProcessEnvelopeCommitment-FIT-01 : U.Commitment`, the admitted production-engineering system `ProcessEngineer-A` SHALL keep the lot’s manufacturing and assembly within the envelope in `A-FIT-01` and withhold release if they depart from it.
*(References A-FIT-01.)*

**D-FIT-02 (Duty-to-evidence linkage).**
Admitted quality-engineering system `QualityEngineer-A` is the duty bearer of separately obtaining `FitEvidenceRetentionCommitment-02 : U.Commitment`; it SHALL retain or expose the carriers referenced in `E-FIT-01` for the production lot.
*(References E-FIT-01 by ID.)*

###### A.6.B:8.4.4.3 - Readable recomposition

For this broader question the author connects the definition, admissibility, duties and observation. This selection lets the reader distinguish what the lot evaluation established from what each duty requires.

**Tech bundle:**

* Meaning of coaxiality: `L-FIT-01`.
* Boundary arity and participants: `L-FIT-02`.
* Conditions required for assessment: `A-FIT-01`.
* `ProcessEngineer-A` must keep the process within that envelope and withhold release if it falls outside (`D-FIT-01`).
* `E-FIT-01` identifies the evidence for the observation in `E-FIT-02`. `QualityEngineer-A` must retain or expose the records (`D-FIT-02`).

**Plain paragraph:**
“Interpret the coaxiality test using the definition and datum in **L-FIT-01** for the boundary described in **L-FIT-02**. The evaluation is admissible only under the manufacturing and assembly conditions in **A-FIT-01**. `ProcessEngineer-A` must ensure those conditions hold and withhold release if they fail (**D-FIT-01**). For lot `L123` over `Γ_time=[t1..t2]`, the evaluation found coaxiality within tolerance (**E-FIT-02**). `QualityEngineer-A` must retain the measurement and process records used for that finding (**E-FIT-01**) or make them available (**D-FIT-02**).”

##### A.6.B:8.4.5 - Example 3 — Management (project “approved or aligned”)

###### A.6.B:8.4.5.1 - Draft sentence (non-conformant)

> “The project is approved.”

###### A.6.B:8.4.5.2 - Atomize + Classify

With only the draft, ask which approval is claimed and whether the reader needs the fact of approval, its grounds or a decision about a subsequent action. For that decision, establish which action is at issue and who would take it. Here the question is whether the project may start execution. Recover the sponsor-approval definition, entry predicate, four actual check-application results and evidence path from the named sources. These additional premises let the author connect the prerequisite meanings to a current entry decision.

The separately obtaining coordinator duty is needed for the broader question of who is bound to maintain this arrangement; it is also supplied in the constructed case below.

**L-PRJ-01 (Definition).**
For this case, the project-entry policy defines `RequiredProjectApproval(project)` as sponsor sign-off on the identified project. The separate prerequisites here are completion of the risk review, existence of a budget line and staffing of key roles.

**A-PRJ-01 (Gate predicate: stage entry).**
For starting execution work, `ExecutionAdmissible(project)` holds iff `RequiredProjectApproval(project)` and the required prerequisites are satisfied: risk review completed, budget line exists and key roles staffed.
*(This is the “may start work” entry predicate; it references L-PRJ-01 for what counts as approvals. If “approved” is meant as permission rather than gate evidence, use the permission-word branch in §4.5. An approval registry entry or evidence carrier alone remains source/display evidence and is not a grant.)*

**D-PRJ-01 (Duty).**
Admitted project-coordination system `ProjectCoordinator-A` is the duty bearer of separately obtaining `ProjectEntryCommitment-PRJ-01 : U.Commitment`; it SHALL not initiate execution unless `A-PRJ-01` holds, SHALL keep the approval registry current, and SHALL retain or expose the evidence carriers referenced in `E-PRJ-02`.
*(References A-PRJ-01 and E-PRJ-02 by ID.)*

**E-PRJ-01 (Gate decision result).**
At `Γ_time=snapshot(t)`, `ProjectEntryGateResult-P-t : GateDecisionResult` has `gateRef=ProjectEntryGate-P`, `decisionSubjectRef=ProjectEntryClaim-P-t`, `boundedActionRef=StartExecution-P`, and `profileApplicationRef=ProjectEntryProfileApplication-P-t`.

That application of `ProjectEntryProfile-v3` uses the complete required set `{ApprovalCheck-P-t, RiskReviewCheck-P-t, BudgetCheck-P-t, StaffingCheck-P-t} : GateCheckApplicationResult[]`; each application reports its checked subject and criterion, has `sourceOutcome=satisfied`, and maps to `pass`.

The result records `decisionValue=pass`, action consequence “start `StartExecution-P` within the admitted project-entry window”, the project-entry scope and window, and recheck on any changed approval, risk-review, budget, staffing, profile, scope, or window.
*(This `E-*` result applies the inputs named by `A-PRJ-01`; it is neither the `A-*` predicate nor performed execution Work.)*

**E-PRJ-02 (Evidence for reliance).**
For reliance on `E-PRJ-01`, the observed carrier set is `{DecisionRecord-R7, MeetingMinutes-M3, BudgetLine-B4, StaffingAssignments-S2, GateChecklistSnapshot-G9}`. An A.10 evidence-provenance path links those carriers to the four `GateCheckApplicationResult` values and `ProjectEntryGateResult-P-t`. `GateChecklistSnapshot-G9` displays the result; its presence alone establishes neither a check result nor the gate decision.
*(References `A-PRJ-01` and `E-PRJ-01`; avoids RFC deontics.)*

###### A.6.B:8.4.5.3 - Readable recomposition

**Answer the entry question.** The author uses **L-PRJ-01** and **A-PRJ-01** to interpret the prerequisites, **E-PRJ-01** for the decision and **E-PRJ-02** for the support needed before reliance.

The answer is: “At snapshot `t`, the project-entry decision is `pass`, allowing `StartExecution-P` under this gate within the stated window (**E-PRJ-01**, supported by **E-PRJ-02**). Recheck when a prerequisite or the decision's profile, scope or window changes.”

A changed budget check returns the reader to the affected admission decision. The definition of sponsor approval remains usable.

**Explain the wider arrangement when requested.** To find out what the coordinator owes concerning initiation, the registry and the evidence, include **D-PRJ-01**.

**Tech bundle:**

* The required sponsor approval is defined by `L-PRJ-01`; risk review, budget and staffing remain separate prerequisites.
* “May start execution” is a gate predicate: `A-PRJ-01`.
* `D-PRJ-01` covers initiation by `ProjectCoordinator-A`, upkeep of the registry and retention or exposure of the evidence in `E-PRJ-02`.
* The A.21 gate result is `E-PRJ-01`; its bounded A.10 evidence support is `E-PRJ-02`.

**Plain paragraph:**
“The sponsor approval defined in **L-PRJ-01** and the separate risk, budget and staffing prerequisites determine whether **A-PRJ-01** holds. Under **D-PRJ-01**, `ProjectCoordinator-A` must keep the approval registry current, retain or make available the evidence in **E-PRJ-02** and refrain from starting execution unless **A-PRJ-01** holds. At snapshot `t`, the current A.21 profile mapped every required check result to `pass`. **E-PRJ-01** records the decision to allow `StartExecution-P` under this gate within the stated window. Recheck if any prerequisite, the profile, the scope or the window changes. **E-PRJ-02** supplies the evidence for relying on that decision.”

###### A.6.B:8.4.5.4 - Filled permission case (each sentence classified)

Apply §4.4 to each receiving question in this case. To explain the current grant, connect its instituting basis **E-CAL-01** to **D-CAL-01**. For an entry decision, also recover the entry predicate and the actual decision with its applicable inputs. A question about whether the technician used the grant selects **E-CAL-02–03**; later compliance and renewed entry require their own findings below. The detailed permission branch in §4.5 explains these selections. Preserve the distinct claims so a later question can use its own grounds.

**E-CAL-01 (Instituting communicative Work).** Admitted system `MaintenanceCoordinator-A` performed dated `CalibrationGrantAct-17 : U.SpeechAct` under `MaintenanceCoordinator-A@DayShift`; that obtaining assignment has the system as holder and covers the act. In this filled case, `CalibrationGrantPolicy-v4` does not require a separate authority relation, so none is asserted. The assignment supplies no authority and performs no act. `CalibrationGrantAct-17` satisfies the policy in `PlantCalibrationContext` and is the instituting Work.

A policy variant that does require grant authority must cite one obtaining authority relation under its direct predicate or stop at `missing-governor[grant authority]`.

**D-CAL-01 (Grant position).** `MaintenanceCalibrationGrant-17 : GrantedPermissionRelation@Context`, instituted by `CalibrationGrantAct-17`—the speech act stated in `E-CAL-01`—permits beneficiary `MaintenanceTechnicianSystemRole` to run `CalibrationProcedure-v3` in Zone 8 during `ServiceWindow-17`. `CalibrationGrantPolicy-v4` remains current, the grant covers that system-role kind, procedure, zone, and window, and no valid revocation or supersession has ended this occurrence; this `D-*` claim records the grant but does not institute it.

**A-CAL-01 (Gate predicate).** For `CalibrationEntryAdmissible(plan, checkTime)`, require `MaintenanceCalibrationGrant-17` to cover the planned beneficiary, action, zone and time. Check for applicable conflicts. Admit under this predicate only if there are none or their resolution permits the use. Block an unresolved conflict or a controlling prohibition. This check creates neither a grant nor a gate decision.

**E-CAL-02 (Actual Work and actor).** Through its A.13 core, admitted system `Tech-17` is the performer for this case under obtaining assignment `Tech-17@Shift-B`, whose holder is `Tech-17` and whose extent covers the early part of `ServiceWindow-17`. A.15.1 independently admits dated `CalibrationWork-17B : U.Work` from that performer, its Method, extent, and containing-System facts.

Because this filled case expressly claims precise assignment-bound attribution, F.6 separately relates `CalibrationWork-17B` to that same assignment. The assignment neither acts nor identifies the performer.

If F.6 is not established, the under-assignment claim remains unresolved; if the relation is shown not to obtain, that claim is refuted. Neither alone overturns the independently admitted Work. If the attribution finding questions a premise consumed by Work admission, recheck that premise and the dependent claims.

**E-CAL-03 (Optional exercise claim).** Because this case asks whether the grant was used, `CalibrationExercise-17B : PermissionExerciseRelation@Context` connects `CalibrationWork-17B` to `MaintenanceCalibrationGrant-17`: the Work instantiates `CalibrationProcedure-v3`; `Tech-17@Shift-B` is an assignment occurrence whose declared species uses `MaintenanceTechnicianSystemRoleKindDomain` as its assigned-kind domain, and the occurrence supplies `MaintenanceTechnicianSystemRole` as the value admitted by that domain; and the Work occurs in Zone 8 within `ServiceWindow-17` while the grant is current. The assignment covers the Work and satisfies the eligibility rule for that kind. If the action or beneficiary test failed, this exercise relation would not obtain.

**D-CAL-02 (Exercise non-use boundary).** The authoring rule says to add `E-CAL-03` only when the reader needs to know whether the grant was exercised; otherwise stop with the separately named grant and Work. This is a generic prescription for boundary text, not a claim that one author bears an individual `U.Commitment`.

**E-CAL-04 (Later non-violation finding).** Through its A.13 core, admitted system `ComplianceEvaluator-4` is the performer under obtaining assignment `ComplianceEvaluator-4@QualityShift`. A.15.1 independently admits dated `CalibrationComplianceEvaluation-17B : U.Work`; because this finding expressly preserves precise assignment-bound attribution, F.6 separately relates that Work to the same assignment.

The Work checked `CalibrationWork-17B` against current `PlantCalibrationNormativeFrame-17`, complete enough for this technician, procedure, zone, and evaluation window, and returned `CalibrationNonViolation-17B : NonViolationFinding@Context(result=nonViolating)`. A stale or insufficient frame would return `unresolved`.

If F.6 is not established, the attribution remains unresolved; if the relation is shown not to obtain, that attribution claim is refuted. Missing or failed attribution alone does not overturn independently admitted Work or an independently established evaluation result. If the attribution finding questions a premise used for Work admission or the evaluation, recheck that premise and the dependent claims.

**E-CAL-05 (Evidence for reliance).** An A.10 evidence-provenance path links the `CalibrationNonViolation-17B` finding to `CalibrationComplianceEvaluation-17B`, `ComplianceEvaluator-4@QualityShift`, `CalibrationRunLog-17B`, the log's source and currentness relations, and the bounded audit context. The path supports reliance on the finding; the log, assignment, and path do not perform the evaluation or create its result.

**E-CAL-06 (Unresolved conflict).** After `CalibrationWork-17B` and its evaluation, `Zone8EntryProhibition-17` becomes current for the same beneficiary, action, zone, and the remaining service window, including the calibration action specified by `CalibrationWorkPlan-17C`; no applicable rule selects an outcome and no authorized dated decision Work with a current resolution result exists. `CalibrationConflict-17 : PermissionNormConflictFinding@Context` therefore remains `unresolved`.

**E-CAL-07 (Source/display fact).** `SignedGrantRecord-17` and `GreenPermitTile-17` are visible carriers in this case; their presence is an observed source/display claim only.

**E-CAL-08 (Gate decision result).** At the later entry check, `CalibrationEntryResult-17C : GateDecisionResult` has `gateRef=CalibrationEntryGate-17`, `decisionSubjectRef=CalibrationWorkPlan-17C`, `boundedActionRef=StartCalibrationProcedure-v3-in-Zone8-17C`, and `profileApplicationRef=CalibrationEntryProfileApplication-17C`.

Assume the grant permits repeated use and still covers this plan. The current profile application uses the complete required set `{CalibrationGrantCurrentCheck-17C, CalibrationConflictResolvedCheck-17C} : GateCheckApplicationResult[]`: the grant check returns `pass`. The conflict check returns `block` for `CalibrationConflict-17=unresolved`. A settlement selecting the prohibition would also block entry.

The result records `decisionValue=block`, action consequence “hold `CalibrationWorkPlan-17C` outside entry”, the remaining Zone 8 service scope and window, and recheck when the grant, conflict result, profile, scope, or window changes. It neither resolves the conflict nor revokes `MaintenanceCalibrationGrant-17`.

**Rejected classification.** “The visible permit is D, so the grant exists, the Work exercised it, and the Work was non-violating” is not one atomic claim and is false as a classification shortcut. The carrier observation is `E-CAL-07`; the grant, exercise, evaluation finding, and `E-CAL-08` gate result remain the separately classified claims above.

**What should the next shift do?** Apply [§4.5](https://fpf.tools/A.6.B:4.5). Suppose the next shift receives only the block for plan 17C and knows the grant is current. Its other evidence leaves open both the unresolved conflict and a settlement upholding the prohibition. Keeping 17C outside entry satisfies the immediate instruction in both situations. The same message may fail for the next decision. Suppose procedure requires the shift to refer an unresolved conflict to the coordinator and to close a settled refusal without referral. By the reporting deadline it must do exactly the prescribed one. Neither response works for both. If disclosure is permitted, receiving the current conflict finding in time tells the shift which response it owes. To carry it out, the shift must also have the authority and means to do so by the deadline. Reporting that finding does nothing to settle the conflict. For a new entry decision follow the changed input back through `A-CAL-01` ([§6.2.6](https://fpf.tools/A.6.B:6.2.6)).

##### A.6.B:8.4.6 - A compact recomposition aid

Select the source claims needed for the receiving question through §4.4. Cite
claim IDs or canonical locations. For a measurement account, connect the value
to its definition, conditions and actual basis; for an entry answer, connect the
entry rule to its evaluated inputs and current decision if the reader needs the outcome. For the rule alone, preserve which conditions are necessary, sufficient or both (§5.2). Use the broader forms
below when the question also needs the normative arrangement and its evidence.
Use separate Tech and Plain forms when their readers need them.

###### A.6.B:8.4.6.1 - Tech register

> “**L-…** defines [term]. **A-…** gives the admission condition for [action]. **D-…** states the prescription, the duty of [actual bearer] or the right of [beneficiary] under [terms]. **E-…** reports [observation or evaluation] for `Γ_time=…`. Cite supporting evidence as needed.”

###### A.6.B:8.4.6.2 - Plain register

> “By [term] we mean … (**L-…**). Under [rule], [action] is admissible [if / only if / exactly when] … (**A-…**). [Select the wording for each claim.] The policy requires … (**D-…**). [Bearer] must … (**D-…**). Under [terms], [beneficiary] may … (**D-…**). For [interval], [source] reports [observation or evaluation] (**E-…**).” Add the basis for reliance where needed. Establish any responsibility separately.

