---
chunk_kind: "child"
pattern_id: "A.1.RI"
pattern_title: "Reidentifying an Object across Observations"
section_id: "A.1.RI:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.1.RI/A.1.RI__005_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.1.RI — Reidentifying an Object across Observations"
  - "A.1.RI:4 — Solution"
line_start: 3885
line_end: 3949
dependencies:
  - "A.1"
  - "A.3.3.PI"
  - "A.3.3.TR"
  - "B.5.RR"
  - "B.5.TC"
  - "B.5.TU"
  - "C.11.DUA"
  - "C.16.IR"
  - "C.16.MR"
  - "C.2.1"
keywords:
---

### A.1.RI:4 - Solution

Recover the continuation question, construct the relevant associations under the subject rules, test their joint compatibility and use the distinctions they support.

**Name the continuing object → recover observations and rules → construct competing connections → test them together → resolve what the use needs → continue or reopen.**

#### A.1.RI:4.1 - Recover the continuation question

State which object the observations may concern and what would count as its continuation through the interval or change. A continuing software service, one process run and one execution of a requested job have different boundaries. Choose the object required by the question.

Recover the relevant temporal and contextual scope. Coordinates need a frame; a local process number needs the system and naming scope in which it was issued. If the observations use different references, establish their correspondence before comparing values.

State the receiving use. To find one object's displacement, first establish which histories fit (§§4.2–4.4). If none fit, revisit the evidence and the model. If the object need not exist at both times, say where the displacement is defined and limit the comparison to those histories. For every pair of positions still possible, subtract the initial position from the final position in the same frame. If the displacements agree, you have the answer even if different observations could be the object's. Otherwise keep the alternatives or establish which displacement applies (§4.5). For a fixed population observed in full once per object at each time, permuting the associations leaves the sum of the positions at each time unchanged, so you can compare the means directly.

#### A.1.RI:4.2 - Separate observations, rules and assumptions

Recover the observations already available, their occasions and the limitations that matter to this question. Distinguish the observed indication from a position, identity or event inferred through it. C.16.MR and C.16.IR help when the measurement interpretation itself remains unresolved.

Recover the subject rules used to connect those observations: allowed changes, motion bounds, lifecycle events or other continuity conditions. Include the observation conditions needed by the connection. Before matching both lists in full as the same population, check that the objects persisted and that each observation round yielded one distinct detection per object with no omissions or extras.

Keep an assumed rule available as an assumption. A conclusion derived under it can be useful while a later question requires a different or better-supported account. Use the assurance and information work appropriate to that receiving question.

#### A.1.RI:4.3 - Construct the materially different connections

Construct the associations still possible under the available account. A connection states which observations concern the continuing object and how the subject rules permit the intervening change. In a small finite case, start with one observation and try each permitted continuation, including an end where possible. For each choice, extend the remaining connections in turn, respecting the rules for detection. If one connection leaves no way to complete the rest, go back and try another (§5.2). Listing these alternatives can suffice. Larger cases can use the domain's assignment, constraint or probabilistic Methods.

Include a missed observation, new object, ended object or reused identifier when the observed situation and subject rules make that alternative live. For example, a process can terminate between reports and its number can later be reused. A fixed two-object motion exercise can instead supply persistence and complete detection as premises.

When several objects share observations, construct complete associations for the relevant group. Retain the conditions linking their choices. When several observations depend on one unknown setting, work back from each proposed connection to the settings it allows. Intersect those sets with the permitted settings before accepting the combination. An empty intersection rules it out. Otherwise try a common setting and check that the observations and intervening changes can all be realized together. If the sets are only outer bounds, a remaining value may still fail. For independent point motions a pair of admissible paths may suffice; interacting bodies can require a joint evolution satisfying their interactions.

With one distinct observation per object in each of two finite rounds, no extras, the same objects throughout and only pairwise eligibility constraints, treat earlier observations as jobs and later ones as slots. Starting from a complete matching, forbid one of its pairs and try to complete the matching again ([C.32.MWA.PP §4.7.1](https://fpf.tools/C.32.MWA.PP:4.7.1)). Restore that pair before trying the next. Every alternative must omit at least one original pair. A second matching disproves uniqueness under those premises. Additional joint constraints require a separate compatibility check.

#### A.1.RI:4.4 - Test compatibility and the strength of the conclusion

Apply the subject constraints to each materially different connection. Construct a permitted realization where feasibility matters, or identify a violated condition that excludes it. A numerical solver can help perform this step; its returned result still needs the intended observation and subject interpretation.

Compare the surviving alternatives at the distinction required by the receiving use:

- When the supported premises and considered alternatives determine the association, use that conditional identification.
- When they exclude a proposed association, set it aside for this use. If the conditions may change, keep the reason for excluding it or a way to recover that reason.
- When materially different associations remain, retain the unresolved distinction.
- When none fits, inspect the failed observation, rule or assumption before extending the same account.

A best score answers the ranking question defined by that score. If the work uses the top-ranked association provisionally, carry its selection rule and relevant uncertainty into that use. Claiming that the observations uniquely determine it requires the corresponding exclusion of alternatives.

#### A.1.RI:4.5 - Resolve only the distinction the next use needs

Try the receiving calculation on the surviving alternatives. If they give the same required result, use it and leave the unused identity question open. In §5.1 the mean position is the same under both associations.

**Can you act without resolving the association?** If you must commit now, ask which actions are available on the information you have. To guarantee the outcome, find one that works under every surviving association. Follow it through any service you rely on. If the service makes a further choice, check what it can distinguish in time (C.39 §4.3.4, C.44 §4.2).

For example, inspectors A and B checked in at terminals 1 and 2 respectively. Only A still owes a report. You must deliver a reminder to A alone. If they stayed put, send the reminder to terminal 1. If they swapped places, use terminal 2. You cannot tell which happened. Can you reply to A’s earlier message? Check whether the service delivers to A alone in time at either terminal. If so, you can act without locating A. If the service sends replies to the original terminal, the same button leaves the problem unsolved. To establish who supplied the eventual report, trace that contribution separately (A.15 §4).

If a required answer, its grounds or the choice still depends on the association, follow two rival histories to where they diverge. Check which subject rule might exclude one history. Look for a witness, a record from the time or a difference still observable now. Use the rules for the object and the observation to exclude only histories that conflict with what you establish. Repeat for remaining alternatives that matter. Use an available distinction first. Carry out any observation required in its own right or report what prevents it. Weigh the likely contribution of further inquiries against their cost and delay (C.11.DUA).

Some work permits a provisional action with the unresolved risk. State what that action assumes and what observation would call for correction. Work that requires the identity to be settled must return to the missing identifying contribution. An unresolved identification need not stop other work whose result is unaffected.

#### A.1.RI:4.6 - Carry the result into use and revise it locally

Use the association to join the relevant observations, calculate the change or address the continuing object. Keep the premises and unresolved alternatives that can change that use.

When new evidence arrives, a report is corrected or a rule changes, check which connections lose their support and which earlier exclusions lose theirs (B.5.RR). A complete association can remain possible and cease to be the only one. If you started from pairs, recover those that fit separately, including ones that could not take part in any complete association. Rebuild the affected alternatives under the revised conditions. Preserve identifications and calculations whose grounds still hold.

The observations retain their own occasions and claims after their subject is identified. C.2.1 governs observation epistemes and their identities. For a use that needs a separately designated relation occurrence, apply A.6.REL using the direct relation pattern's predicate and occurrence-identity rule.

