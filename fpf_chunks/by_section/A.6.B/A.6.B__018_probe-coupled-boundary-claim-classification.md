---
chunk_kind: "child"
pattern_id: "A.6.B"
pattern_title: "Boundary Norm Square (Laws / Admissibility / Deontics / Work‑Effects)"
section_id: "A.6.B:15a"
section_title: "Probe-coupled boundary claim classification"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.B/A.6.B__018_probe-coupled-boundary-claim-classification.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.B — Boundary Norm Square (Laws / Admissibility / Deontics / Work‑Effects)"
  - "A.6.B:15a — Probe-coupled boundary claim classification"
line_start: 18214
line_end: 18265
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

### A.6.B:15a - Probe-coupled boundary claim classification

When boundary text says that an interaction changes the state represented by its
output, identify the interaction, the changed state, and the receiving use, then
classify the atomic claims through the same L/A/D/E square. Such interactions may
include asking a question, measuring or intervening through a metric, reading a
dashboard, conducting a workshop, exporting through a Bridge, or making an API
read.

Action classification:

1. Copy the boundary sentence being used for a decision.
2. Split it into its atomic claims before judging it, retaining only the classes
   present in the source: definition or law, runtime admissibility, generic
   prescription, individual duty or grant, occurrence, work effect, observed condition or evaluated result, and any
   separate evidence-support claim.
3. Give each atomic claim its quadrant and any identifier required by a later reference.
4. Apply `A.6.P` when a relation or its participants remain unclear; use `F.18` only when recovered terms
   need durable names. Use §5.4's evidence-use route for needed support, `B.3` for a named
   assurance question, `C.16` for measurement, and `F.9` for a Bridge question.
   Use `C.26.1` when the interaction could change the state
   or what the output conveys and its interpretation remains in question.
   Check the effect before accepting or rejecting a passive reading.
5. Use a Claim Register when the claim set needs persistent reuse, dispute resolution or cross-face citation; otherwise keep the atomic prose.

For a local working note, atomize the sentence mentally and write one or more
atomic L/A/D/E-classified sentences, preserving every source claim. One sentence
suffices only when one logical job remains. Use the Claim Register when the claim
set must survive reuse or dispute.

| Claim in the boundary text | Claim class | What the user writes |
| --- | --- | --- |
| The term, variable, state, frame, or relation being defined | `L-*` law or definition claim | Definition or invariant, without agent obligation language |
| The admission condition for using a probe, metric, question, or bridge at the decision point; declaration-level intended-use scope remains in `Signature.Applicability` | `A-*` runtime-admissibility claim | Entry predicate and its required inputs; include failure behavior or a neighboring-pattern continuation when the declared rule or receiving use requires it |
| What policy prescribes about applying, retaining, exposing, or avoiding overuse of the probe result; or which actual bearer has that individually instituted duty or which rule or grant currently permits the action; and, if separately claimed, who bears responsibility | generic `D-*` prescription or individual `D-*` duty or permission claim; separate direct responsibility claim or missing governor | Normative source and rule content for the generic branch; actual duty bearer and `U.Commitment` for an individual duty; the rule and facts or the grant, beneficiary, action and terms under §4.5; L/A/E claim IDs or canonical locations for material dependencies; responsibility predicate and participants only when that relation independently obtains |
| The actual occurrence, work effect or observed before-state or after-state, plus any separate evidence relation or carrier used for reliance | `E-*` occurrence, observed-condition, work-effect or evaluated-result claim; separate evidence-support claim when current | Predicate and object, any occurrence the predicate requires (including Work, evaluation or observation), conditions and window, and result; add evidence support under §5.4 when the receiving use needs it |

Useful outputs:

- a Claim Register when persistent reuse, dispute resolution or cross-face citation needs it;
- one or more atomic L/A/D/E-classified sentences preserving every source claim
  for a local working note;
- an ordinary A.6.B L/A/D/E-classified claim set when no probe-coupled
  state-reading question remains;
- the `C.26.1:4.2` decision and finish result for a residual probe-coupled question
  that meets the activation condition above;
- the evidence-support, assurance, measurement, or Bridge result or continuation
  required by `A.10`, `B.3`, `C.16`, or `F.9` for the corresponding current question.

Identify the interaction and its receiving use, split and classify the claims,
then apply the `C.26.1` activation condition above to any remaining question.

