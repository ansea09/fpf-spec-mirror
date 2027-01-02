---
chunk_kind: "child"
pattern_id: "C.22.PFR"
pattern_title: "Problematic-For Relation"
section_id: "C.22.PFR:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.22.PFR/C.22.PFR__002_problem-frame.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.22.PFR — Problematic-For Relation"
  - "C.22.PFR:1 — Problem frame"
line_start: 72866
line_end: 72889
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.19"
  - "A.3.4"
  - "A.6.5"
  - "A.6.REL"
  - "B.3"
  - "C.22"
  - "C.22.2"
  - "E.18.1"
  - "E.23"
  - "G.11"
keywords:
---

### C.22.PFR:1 - Problem frame

**Use this when.** Use this pattern when an actual condition may be adverse for one entity and use, and a receiving claim needs to distinguish the actual Problem from a signal, criterion description, evaluation, assessment claim, ProblemCard, or claim that no suitable method is currently known.

**First useful move.** Start with the situation at issue, even if nobody has complained. Identify who or what could be worse off and in which activity. Trace how the situation could hinder that activity. Check what the activity depended on at the time and which rules, undertakings or prohibitions applied. Trace what actually happened. To state the relation precisely, name the actual condition and the test that classifies it as adverse or otherwise (the predicate). Identify the affected entity, the scope of the test and the time it applied. If you have only a signal or a proposed criterion, use C.22.2 §2.1. If the condition falls on the adverse side of that applicable predicate, say plainly: "This condition is a problem for this entity in this scope." Expose a PFR occurrence only when another claim needs that Problem identity.

**What goes wrong if missed.** A card or evaluation result is allowed to create a Problem; the same criterion is applied to the wrong entity or scope; a new description edition creates a false new Problem; or one continuously adverse episode is split every time evidence is sampled. Conversely, two adverse episodes separated by actual non-adverse behavior collapse into one occurrence.

**What this buys.** Actual Problems can exist before discovery, can be referenced while still ongoing, and can be distinguished across repeated adverse episodes. One applicability relation supplies the predicate, problem-for entity, claim scope, and declared criterion-applicability window used by PFR; its actual occurrence extent is separately derived from uninterrupted obtaining. Measurements, evaluations, evidence, claims, cards, and method search remain available without becoming Problem identity.

**When the work succeeded, what was missing?** A customer may have received the right result while the team lacked a required way to check it independently. Ask separately what was delivered, what had to be possible for whom at the relevant choice, and what the available evidence can establish. To claim a loss, establish earlier availability under comparable conditions. To claim a loss of skill, account for changes in access, authority and assistance ([A.2.2:2.1](https://fpf.tools/A.2.2:2.1)). If the team needs to be ready now, check what it can do with the information, means and authority available today. A gap in that ability can already matter before any order fails. Even if the check was possible at both inspections, [could someone have needed it and lost access in between](https://fpf.tools/C.22.PFR:4.5.1)? For a need that arises only on some occasions, could the need and the lapse have coincided in one possible history? A forecast of a future failure has different grounds (§4.6).

**Battery example.** A technician needs to know whether a vehicle may be released for its intended start. Recover the release rule, its battery and load conditions, and what the available reading establishes under those conditions. A bound wholly below the permitted voltage can settle that decision. A different question arises if a service history must identify the particular low-voltage episode. That use needs an actual voltage-state relation with defined participants, conditions of occurrence and temporal identity. The reading, alarm and report can support the claim about the battery. The formal PFR occurrence remains unresolved while those grounds are missing.

Once such a governor exists, the applicability relation can connect its selected voltage predicate to the vehicle, intended-start `U.ClaimScope`, and declared criterion-applicability window. Finding a way to recharge the battery leaves its voltage unchanged.

**Use another pattern when.** Use `C.22.2` when the current object is a problem-side card, signal, hypothesis, forecast, scenario, anticipated-condition claim, or reviewable formulation rather than an actual PFR.

Use `C.27` when a rate, rhythm, recovery, or regime claim matters to an explanation or a choice, `C.28` when causal support is at issue, or the direct forecast, scenario, counterfactual, or anticipated-condition governor when that claim is current.

Use the selected A.19 comparison, `G.4` acceptance, state, gate, or measurement pattern when the current question is how to evaluate or support the adverse predicate.

Use `E.18.1`, `E.23`, and the direct NQD or OEE patterns for repeated problematization, search, work, evaluation, and continuation.

