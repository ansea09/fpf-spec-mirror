---
chunk_kind: "child"
pattern_id: "A.15.2"
pattern_title: "U.WorkPlan: Plan Content for Coordinating Future Work"
section_id: "A.15.2:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.2/A.15.2__001_intro.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.15.2 — U.WorkPlan: Plan Content for Coordinating Future Work"
  - "A.15.2:intro — Intro"
line_start: 35489
line_end: 35520
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.15.3"
  - "A.15.4"
  - "A.15.5"
  - "A.2.1"
  - "A.2.2"
  - "A.20"
  - "A.21"
  - "A.3.1"
  - "A.3.2"
  - "A.6.1"
  - "A.6.5"
  - "A.6.RCD"
  - "A.6.REL"
  - "B.1.4"
  - "B.1.6"
  - "B.3"
  - "B.5.MR"
  - "C.2.1"
  - "C.27.TA"
  - "C.32.P2S"
  - "E.17"
  - "E.24"
  - "E.24.UK"
  - "F.9"
  - "U.Method"
  - "U.MethodDescription"
  - "U.SystemRoleAssignment"
  - "U.Work"
keywords:
  - "PlanItem content"
  - "horizon"
  - "intended-work episteme"
  - "no actuality by plan"
  - "performer and capability conditions"
  - "positive or governed-negative local fulfilment assertion"
  - "possible future performance"
  - "present EntityOfConcern"
  - "reusable predicate semantics"
  - "variance"
---

## A.15.2 - `U.WorkPlan`: Plan Content for Coordinating Future Work

> **Type:** Architectural (A)
> **Status:** Stable
> **Normativity:** Normative unless marked informative

**At a glance.** Use `U.WorkPlan` when a system needs one plan to coordinate possible future performed Work for an already existing subject over a stated horizon. Work back from what is due to the intended performances, their Methods, windows and performer conditions. State the dependencies and common constraints that govern their coordination. The plan states what is intended; A.15.1 identifies actual Work separately.

**Use this when.** Coordinate possible future Work through a schedule, rota, ticket or other plan content. Identify the existing subject of the plan, its horizon and reference scheme. Choose the performances and constraints needed to make the current coordination decision. Use §4.3 when schedule or workflow wording leaves the claim unclear.

**First useful object.** One WorkPlan about a present subject, interpreted under one reference scheme, with a horizon and one or more PlanItems that together support the coordination decision. Later fulfilment or variance checking is a separate use.

**What if we know the method but have no sound estimate yet?** Try a reservation. With what it would leave, which operating conditions would the method require of the subject? Include the work of securing those conditions. [Refine the method and the plan together](https://fpf.tools/C.39.MWP:4.4) and bring back the demands with the choices they depend on. To leave a choice open, include the [common preparation](https://fpf.tools/C.39.MWP:4.6) and when each participant must learn enough to respond. If disclosure moves later, check that the same commitment can still be met, even if every option remains individually feasible.

**Ordinary path.**

1. Establish what must be supplied over the horizon, to whom and by when. Identify the existing subject the plan concerns, whether it is an asset to be serviced, a service System or another present entity. Work back from each result to what someone will have to do, including any handoff that makes it usable. Which contributions are already satisfied on the stipulated terms, including any prescribed method or performer? For an existing plan item, [check fulfilment under its rule](https://fpf.tools/A.15.2:4.5). For the work still needed, [establish what to prepare](https://fpf.tools/A.15.5:4.2).
2. Choose PlanItems at the points where someone needs to allocate a performer, reserve a resource or coordinate a dependency. For each, state the intended performance, Method or Method family, window or entry condition, and intended performer System or local system-role-kind condition.
3. To schedule jobs with known durations and resource needs, try a start for each job and mark the times when it will need each resource. Keep the starts for which the resources are available when needed and the job can finish on time. Try placing a job with few remaining choices first. For example, fit the uninterrupted hour for each job into the times when its tool and the technician are both free (§6.2). After each allocation check what remains possible for the other jobs. If a job can no longer fit under those choices, go back and try another allocation. To conclude that no schedule works, show why every allowed arrangement fails. With finite options you can apply the search in §4.5 to intended assignments and starts instead of matching jobs to past performances. Keep untested arrangements open. Establish that the intended performances fit together under all their common constraints. One feasible allocation can settle an order to make a schedule. For a service guarantee, find which choices the terms leave open and until when. Keep all the promised options available from the same preparation, whoever will decide. At each decision group the possible histories by what the agent authorised to decide can tell then. Try one feasible, authorised response throughout each group. If another agent must act on it, check what can reach that agent in time and what it enables them to do. Carry the consequences into later decisions. Check that the responses work together through every permitted continuation (A.15 §4). If they fail, revisit earlier choices, including those that affect what the performers will know. For a risk limit, evaluate the proposed course under the agreed measure of risk. State the extent of the coordination actually justified.

**When plans change.** What has the earlier plan already set in motion? Check which reservations and actions the change will affect (§4.1). To move an inspection when the machine will be unavailable, see [§6.4](https://fpf.tools/A.15.2:6.4).

**Detailed authoring and later comparison.** Use §4.1–4.4 to settle plan identity, item content and organization. Use §4.5 for fulfilment or variance, including whether any performance or permitted combination qualified by the deadline. Choose the smallest A.6.RCD result that this comparison needs.

**Stop condition.** Stop once a system can coordinate the intended work at the needed granularity. Assess any separate claim introduced at step 3 under its governing pattern, while retaining a WorkPlan whose intended-work content meets §4.1. If no pattern states the predicate needed for a later fulfilment, variance, or occurrence-facing relation, stop only that stronger use; the plan and any local comparison whose predicate and supporting facts can be stated remain usable.

**What goes wrong if missed.** Intended work can be mistaken for completed performance, and later changes to the plan can erase the baseline needed for comparison.

**What this buys.** The team can coordinate intended Work now and, when needed, compare actual performance with the identified plan under an explicit policy.

**Not this pattern when.** Use the direct pattern when the current claim is a dated performed work occurrence (`A.15.1`), A.15.3 declaration-local planned-filling content, work-entry readiness or full-kit condition (`A.15.5`), a reliance appearance being used before the governing pattern or relation is recovered (`A.15.4`), a method (`A.3.1`), a method description (`A.3.2`), evidence or assurance (`A.10` or `B.3`), an internal constraint result (`A.20`) or gate decision (`A.21`), publication-use behavior (`E.17`, with `E.24.PUB` for publication identity), a non-agentive forecast or dynamics model (`A.3.3`), or a declarative representation overread as a work-control or method claim (`C.2.P.DR`).

