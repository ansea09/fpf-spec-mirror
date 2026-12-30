---
chunk_kind: "child"
pattern_id: "C.26.3"
pattern_title: "Viability-Envelope Boundary Regulation"
section_id: "C.26.3:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.26.3/C.26.3__002_problem-frame.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.26.3 — Viability-Envelope Boundary Regulation"
  - "C.26.3:1 — Problem frame"
line_start: 75238
line_end: 75279
dependencies:
  - "A.10"
  - "A.15"
  - "A.19"
  - "A.3"
  - "A.3.3"
  - "A.6"
  - "B.3"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.25"
  - "C.26"
  - "C.26.1"
  - "C.26.2"
  - "C.26.3.OR"
  - "U.Dynamics"
keywords:
  - "allostasis"
  - "boundary regulation"
  - "failure mode"
  - "homeostasis"
  - "metric-induced distortion"
  - "quality bundle"
  - "sensor/probe/actuator split"
  - "service viability"
  - "viability envelope"
---

### C.26.3:1 - Problem frame

Use this pattern when protecting a function across boundaries depends on several conditions holding together under disturbance. Start with what the recipient still needs to be able to do during a disturbance. Follow that work to a step that could fail. Use each failure to identify what state to assess, which effects the proposed method must sustain and what the operator would need to observe or change in time.

**What goes wrong if missed.** The team treats one dashboard value, stability slogan, or local metric as viability, while another envelope variable, intervention cost, boundary condition, or failure mode is already breaking the protected promise or function.

**What this buys.** The practitioner can derive the envelope from the work or promise being protected, locate the basis of its limits, and judge a disturbance or proposed change against all relevant constraints. A supported diagnosis can finish without a remedy; missing limits or effect grounds leave a bounded open question.

Use C.26.3 for the general envelope-regulation claim when several characteristics must remain inside a viable region under a disturbance and a candidate intervention, boundary condition, adaptation cost, or failure mode matters. Continue to use the direct control, quality, SRE, causal, measurement, boundary, and work patterns for the objects and claims they define; C.26.3 governs the resulting envelope claim.

QL is an optional coordination branch. Use `C.26` and its QL vocabulary only when a probe, frame, export, coarsening, order, incompatible representation, or measurement-changing-state issue remains after the ordinary patterns have carried their part and leaves a specific contextual-model obstruction that changes what may be inferred or done. FEP, allostasis, and active inference remain source analogies rather than a second entry condition.

| Working card | Value |
| --- | --- |
| Primary reader | Architect, platform lead, reliability lead, product manager, or operations lead preserving viability under changing conditions. |
| Primary EntityOfConcern | The viability bearer: either one System with its A.1 identity, one A.22 `U.Structure` identified by its four discriminators, or another subject identified under its direct identity rule. The primary result is a `C.2.1` episteme about that bearer, not a plan or the writing card. |
| Admissible move | Identify the bearer and protected result. Trace possible failures to the quantities involved and check the limits set by the work, the promises made and the available support. Compare observed or expected effects, including costs and changed conditions. |
| Outside work | One-metric quality tuning, generic control theory, biological proof, full FEP doctrine, and ordinary feedback without an envelope/boundary claim. |
| What changes in practice | The team stops treating one dashboard value as viability and checks the conditions together. Where needed, it designs a way to keep them satisfied. |

Plain glosses:
- `viability bearer`: a local lens position, not a kind or relation.
  - If the bearer is a System, cite that System's A.1 identity.
  - If it is a selected organization of systems, system-role kinds, and assignment occurrences, identify one A.22 `U.Structure` from independently identified constituents, selected obtaining relation occurrences, constraints as applied, and one named selection-use frame. Kind declarations or assignment occurrences listed together do not identify a Structure.
  - A population or market slice instead needs a declared domain and effective reference scheme, membership or scope, and identity basis.

  For any other subject, use its own identity rule. Stop if you cannot identify one object.
- `protected promise / function`: the separately governed `U.PromiseContent`, stakeholder-value claim, function claim, operating-regime claim, commitment payload, or delivery promise whose continued satisfaction or realization the regulation decision is meant to protect. It is not a slot or part of the object in the local viability-bearer position.
- `service` or market wording: the wording does not itself identify the viability bearer. Apply the A.1 System branch, the four-discriminator A.22 Structure branch above, the population/market-slice branch or the direct rule for another subject, as applicable. Keep claims about promise content, access points, assignments, commitments, Work occurrences, evidence, and direct relations separate. If no branch identifies one object, stop; do not turn the phrase or a list of role kinds and assignments into a bearer kind, situation kind, or bundle.
- `viability envelope`: the region of declared characteristic values within which the object remains inside the viability bounds stated for the current protected claim or use.
- `envelope variable`: one characteristic that must stay within bounds, such as latency, reliability, support load, compliance exposure, safety margin, energy, or operator attention.
- `actuator` / `candidate intervention`: *actuator* is a control-theory or source label, not an FPF kind and not a synonym for Work. Use *candidate intervention* only as a local prompt until its proposal-side object is recovered:
  - a Method;
  - a `U.MethodDescription` or policy episteme;
  - a proposed setting change;
  - a `U.WorkPlan`;
  - an access or permission claim;
  - a Bridge proposal or description.

  Separately identify any dated `U.Work`, independently grounded `U.Transformation`, obtaining relation occurrence, or resulting state claimed to exist. Keep these objects distinct.
- `allostasis`: preserving function through separately governed changes to settings, environment relations, boundary conditions, or operating regime when circumstances change.

