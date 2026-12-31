---
chunk_kind: "child"
pattern_id: "A.6.B"
pattern_title: "Boundary Norm Square (Laws / Admissibility / Deontics / Work‑Effects)"
section_id: "A.6.B:6"
section_title: "Cross‑quadrant link discipline"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.B/A.6.B__008_cross-quadrant-link-discipline.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.6.B — Boundary Norm Square (Laws / Admissibility / Deontics / Work‑Effects)"
  - "A.6.B:6 — Cross‑quadrant link discipline"
line_start: 17357
line_end: 17446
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

### A.6.B:6 — Cross‑quadrant link discipline

The square also makes dependencies between claims inspectable. A material dependency **MUST** be explicit by claim ID or canonical location.

#### A.6.B:6.1 — Explicit reference rule

If a claim’s meaning materially depends on another L/A/D/E-classified claim, that dependency **MUST** be represented as an explicit reference to its ID or canonical location. A faithful restatement may explain the referenced content; it does not define an alternative rule.

A reader can then follow the explanation back to its governing claim and reconsider dependent uses when that claim changes.

#### A.6.B:6.2 — Canonical cross‑quadrant dependency patterns

These patterns are valid (and common). The square becomes operational when these links are used systematically.

##### A.6.B:6.2.1 - (D → A) Prescription-or-duty-to-gate linkage

Identify the `A-*` predicate and who, if anyone, has to satisfy or enforce it. For a generic `D-*` claim cite the applicable prescription and whom it covers. For an individual `D-*` claim name the bearer and establish the commitment ([§8.2](https://fpf.tools/A.6.B:8.2)).

This separates **what is admissible** (A) from generic normative content and any separately instituted individual duty (D). If responsibility is also claimed, state its admitted direct domain predicate or missing governor rather than inferring it from the duty.

##### A.6.B:6.2.2 - (E → A) Evidence-for-gate linkage

For an `E-*` claim about observing a decision, identify the decision, the `A-*` predicate it applied and which carrier was produced or observed under what conditions ([§8.2](https://fpf.tools/A.6.B:8.2)).

This separates **gate semantics** (A) from the **actual observation or result** (E).
A prescription to produce or retain a carrier belongs in D; an expectation or
plan alone supplies no actual E result.

##### A.6.B:6.2.3 - (D → E) Prescription-or-duty-to-evidence linkage

For a `D-*` claim about evidence production, retention, exposure or measured performance, trace the generic prescription to its policy or the individual duty to its bearer and commitment. For a question about performance, look for a separate `E-*` claim reporting what happened. If none is available, seek the relevant observations under §5.4 or leave performance open. Does the report cover the required subject, criterion, period and exclusions? [Compare the observation with the undertaking](https://fpf.tools/A.6.B:8.4.3.2).

This separates a **generic prescription or individual duty** (D) from its **adjudication** (E).

##### A.6.B:6.2.4 - (A/E → L) Semantic grounding linkage

When a gate predicate or measurement relies on definitions or invariants:

* `A-*` / `E-*` references `L-*` that define terms or metrics.

Compare how each view gets its values with the cited definition. Could a change of units, population or timing change the outcome even with the same reference? Restore the governing meaning where the two diverge.

##### A.6.B:6.2.5 - (D → L) Governance-to-definition linkage

When a generic prescription or individual obligation relies on precise term or metric meanings:

* `D-*` references `L-*` that define the terms or metrics it uses.

Compare what falls under the definition with what the prose covers. Try a value at a limit or the condition for an exception. Include admissible combinations of changes when comparing coverage in both directions. Would applying the prose instead change who owes what, or what would count as fulfilment? If so, restore the intended meaning (§4.4).

##### A.6.B:6.2.6 - (A → D/E) Normative or evaluated input to a gate

When entry depends on a current grant or a separately established finding, reference that D or E claim and state how its subject enters the predicate. The grant, finding and entry decision retain their own obtaining conditions. A changed input reopens the admission evaluation that consumed it ([§8.4.5.4](https://fpf.tools/A.6.B:8.4.5.4)).

#### A.6.B:6.3 — The “triangle decomposition” for mixed sentences

**Normative rule (decomposition).** A conforming boundary text **SHALL** decompose
any mixed sentence into its claim jobs. Recover the predicate and modality
of an observability clause before assigning its quadrant. The triangle applies
when the source states all three:

* **A:** admissibility predicate (`A-*`)
* **D:** generic prescription or individual-duty claim referencing the gate (`D-* → A-*`)
* **E:** actual observation or result referencing the gate, with carriers when needed (`E-* → A-*`)

Keep a prescription or individually instituted duty to produce evidence in D.
Preserve an expectation or plan as such; leave the actual E result absent until
its basis exists. This repairs mixed validity, authorization, compliance, audit,
and security claims without adding an unsupported third claim.

#### A.6.B:6.4 — Ground each dependency

Reusable laws retain their declared meaning, while an admission predicate can consume a normative position or an evaluated result. For each material link, state what it supplies: meaning, an input condition, an evaluation target or evidence support. Settle each depended-on claim under its own rule.

These are cross-quadrant restrictions. They do not prohibit same-quadrant
references, such as `L-* → L-*` or `E-* → E-*`.

**Normative rule (dependency grounds).**

* `L-*` claims **MUST NOT** depend on or reference `A-*`, `D-*`, or `E-*` claims (except for purely informative notes marked informative).
* An `A-*` claim **MAY** reference a `D-*` claim for the normative content, duty or grant used by its entry predicate, and an `E-*` claim for a separately established finding or observation. It **MUST** identify the input and required scope or currentness under §5.2; deciding that entry is permitted requires the predicate to be satisfied. `A-*` may reference `L-*` for defined terms or invariants.
* An `E-*` claim **MAY** reference a `D-*` claim as its evidence target or to identify the norm, duty, or grant used by its evaluation. The `E-*` result **MUST** satisfy its own predicate and the actual-work, evaluation, or observation requirements of §5.4; the `D-*` claim alone establishes no result or compliance. (`E-*` may also reference `A-*` for conditioning and `L-*` for metric or term meanings.)
* `D-*` claims **MAY** reference `L-*`, `A-*`, and `E-*` claims when needed, and **SHOULD** do so by ID or canonical location rather than restating content.

**Rationale (informative).** The L restriction keeps the reusable definition or law independent of a particular gate application, deontic claim or observation. Expose a varying policy or state as a declared parameter; bind it where the condition or claim uses it.

A and D may refer to one another for different reasons: a duty can require enforcing a gate, while that gate consumes a separately obtaining grant. Examine those reasons rather than treating every reference as one ordering relation. A grant justified only by a gate result that itself assumes that grant would leave both claims ungrounded.

Evidence and results may report on normative claims or evaluate conduct against them under their own predicates.

