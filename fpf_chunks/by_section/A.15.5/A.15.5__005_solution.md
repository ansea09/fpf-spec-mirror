---
chunk_kind: "child"
pattern_id: "A.15.5"
pattern_title: "Work-Entry Readiness and Full-Kit Preparation"
section_id: "A.15.5:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.5/A.15.5__005_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.15.5 — Work-Entry Readiness and Full-Kit Preparation"
  - "A.15.5:4 — Solution"
line_start: 36452
line_end: 36543
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.15.3"
  - "A.15.4"
  - "A.2.8.PER"
  - "A.20"
  - "A.21"
  - "A.3.4.P"
  - "B.1.6"
  - "B.3"
  - "C.32.P2S"
  - "E.10.MOVE"
  - "E.11.PUR"
  - "E.18"
  - "E.18.1"
  - "E.24"
keywords:
  - "WIP and flow policy"
  - "blocked readiness overread"
  - "commitment disposition"
  - "full-kit condition"
  - "full-kitting"
  - "launch gate"
  - "planned slot fillings"
  - "prospective permission inputs"
  - "readiness before work entry"
  - "resource-readiness refs"
  - "retrospective exercise evidence"
  - "work-entry readiness"
---

### A.15.5:4 - Solution

State readiness as a domain-local result about the identified plan content. When the result needs its own reference, identify its C.2.1 episteme; retain a durable representation when later access requires it.

**Full-kitting.** Decide how far the preparation must carry you. To protect a piece of work through delivery, find what could bring it to a halt for lack of an input. Secure those inputs or a dependable way to obtain each by the time it matters. Readiness for the next step alone leaves the rest open. If only an inquiry is ready, decide separately whether to undertake it (§§4.2–4.3).

#### A.15.5:4.1 - One work-entry readiness claim

For a verdict on a particular plan item, start with this sentence:

> At evaluation time T, criterion C applied to intended performance I in PlanItem J of WorkPlan P yields readiness value R for use through window V; stop or recheck when Q occurs.

`P` is a WorkPlan episteme; `J` and `I` are its plan-local ClaimGraph content. A.15.3 applies when that content selects a member of an admitted declaration. `C` is the criterion episteme applicable to that item and evaluation time. `R` is one local `ReadinessResultValue`. If the account also identifies a dated checking occurrence W, admit it independently under §4.2's A.13/A.15.1 rule and add F.6 only for a consumed assignment-bound claim. The readiness verdict remains separate from that Work, a gate decision, permission or commitment.

Require C to give one verdict on the stated facts. If its rules conflict, recover their precedence or repair C before relying on a result. Apply failure and closure rules with any exceptions C allows.

- `ready` — all required inputs are determined and satisfy C together for V without a gap allowance.
- `readyWithKnownGaps` — at least one gap is established. C admits the actual combination of gaps for this use, every remaining requirement is established, and V and the stop condition expose the remaining risk.
- `notReady` — the facts establish an applicable failure or closure condition in C.
- `unknown` — a required fact, currentness result, predicate, or applicability basis cannot be determined, and no already determined applicable failure or closure condition settles the result as `notReady`. Absence of an assertion or persisted episteme is not by itself `notReady`.

When the result needs a separate identity, its C.2.1 episteme has P as EntityOfConcern and a ClaimGraph stating J, I, C, R, the evaluated facts, evaluation time, reliance window and recheck condition under the effective reference scheme. Include W only when its occurrence is a claimed input. C.2.1 supplies identity. For reusable predicate semantics use A.6.RCD's corresponding branch; open relation-kind admission only when a receiving use needs distinct readiness occurrences.

When reporting what a particular evaluation returned, identify its actual application and result binding or a direct evaluation-result predicate with its obtaining facts (A.15.1:4.6). Retain the ordinary result format when the receiving use asks for readiness itself.

The result episteme states the readiness judgement. If a current claim says that exact checking or preparation Work first constituted that episteme, recover that local entity-identity inception claim under A.15.PROD.

#### A.15.5:4.2 - Readiness criterion and full-kit inputs

**What must we be able to finish?** Apply a prescribed entry criterion as given and say how far its verdict reaches. To design one, begin with the result you need, when you need it and how you will know you have it. For a promise to others, include what each must receive, in what condition and by when. Work back from each use through the checks and handovers it depends on. Where could the work stop for lack of something you could arrange now?

**How much should we commit to now?** Where the scope is open, identify what the recipient could use on its own. For an inquiry, what could they learn in time to change a decision? Try leaving out work while keeping all the agreed terms. Follow what remains through delivery and use. Include any new burden that would fall on the recipient. If the result would no longer serve, try another way to supply the missing contribution. Check combinations as well as individual omissions. To claim least effort, compare the feasible alternatives on the same basis or show why none can use less. A smaller commitment that serves a different purpose needs its own agreement.

**What do we still need?** Is a fresh observation, a particular method or someone’s own contribution required? Keep every such condition. What already meets the terms, and what requires new work? Where the means are open, consider other ways of satisfying the need, including reuse. Establish that it serves the same use under the actual conditions. Keep each sufficient combination intact. For each combination, what is already secured, what can you dependably obtain in time and what remains to arrange before starting? To postpone an arrangement, establish who can make it and how late they can still do so. Include any preparation the performer will need.

**What must be ready together?** For each condition find the starts that let you meet it when required. For one continuous period of availability and fixed offsets from the start, subtract the delay to first use from the opening time and the delay to last use from the closing time. Keep starts between those two limits, respecting the endpoint rules. If the lower limit exceeds the upper, the work cannot fit. For separate periods of availability, test each required stretch of use and keep the starts that fit them all. If the timing can vary, check the combinations you have to cover (§4.2 below). If the rig must be available from ten to thirty minutes after starting and is free from 09:00 to 10:00, start no earlier than 08:50 and no later than 09:30, assuming handovers at the endpoints are allowed. A condition may have to hold at entry, throughout an operation or again at a later use. Intersect the sets of starts within one feasible arrangement. For each combination of demands you must serve, count an exclusive resource only once at a time. For stock, fix the opening time and [follow the balance](https://fpf.tools/C.29.BB:4.3) from the usable quantity then. Count each later supply once, when we can rely on using it. At each withdrawal time check whether the remainder covers the quantities due together, then deduct them. Two jobs can each have a suitable start and still compete for the same resource. Where each job needs one of its eligible slots and distinct slots are compatible, [find a joint assignment](https://fpf.tools/C.32.MWA.PP:4.7.1) under its stated conditions ([§5.4](https://fpf.tools/A.15.5:5.4)).

**What can only be learned by doing?** First derive what the rules and available evidence already settle. For an outstanding question that matters, secure a way to get the missing evidence or judgement. Work out what each finding would let you do. Where others must act on it, trace the message and the rule they can use to interpret it through to their joint response. For a claim about their actual performance, start with existing work. For each preparation ask [what you can still learn in time](https://fpf.tools/C.32.MWA.PP:4.7.2), including late or missing answers. Allow for the cost and delay of finding out. Which choices can you settle now? Which must you leave open, until when and for whom? For a guarantee, find a preparation that allows you to honour every choice still owed. At each decision choose one action that works across the possibilities the chooser still cannot distinguish, with the authority and resources then available. Apply [C.43 §4.3](https://fpf.tools/C.43:4.3) to later decisions. If only the inquiry can be assured, define what would complete it and when to stop and reconsider the larger undertaking ([§5.2](https://fpf.tools/A.15.5:5.2)).

**Which demands conflict?** First establish that some preparation is possible under the fixed conditions alone. If a finite set of demands defeats every preparation and dropping a demand only relaxes the test, try dropping each in turn. Leave it out if the remainder is still infeasible. To establish minimality, show that removing each retained demand permits a preparation. If a test is inconclusive, keep that demand and leave minimality open. With all these tests settled, each demand left at the end is essential to this conflict. When you tried removing it, some preparation met all the other demands then present. That preparation still covers the remaining ones. This identifies one conflict minimal by inclusion. Could earlier information or a later commitment resolve it? To change an obligation, return to those entitled to change it.

For a reusable criterion, specify the work it covers, the conditions that would permit or prevent entry and the time at which each condition must be met. Give the rule for resolving any overlap between verdicts. Show how the rule treats the combinations of demands and later choices within the agreement. When applying it to a proposed start, state:

- the exact WorkPlan and its present EntityOfConcern, PlanItem, intended-performance designator, any exact intended-work target and intended outcome or value claim current in the plan, any current intended-work kind or work-family classification, target Method or family as required, evaluation time, and applicability window it judges;
- each required positive or negative predicate, the allowed named gaps if any, and the rule for `ready`, `readyWithKnownGaps`, `notReady`, and `unknown`;
- which changed fact, expired interval, new conflict, source revision, or resource or assignment change ends reliance; and
- the stop, degraded-use, preparation, or recheck action for each non-ready result.

Full-kit thinking helps recognize possible inputs. Check only the input claims that C consumes:

1. exact A.15.2 plan content and any A.15.3 planned fillings, with the declaration member and conditions that give each filling meaning;
2. current information, source-currentness, publication, measurement, evidence, or assurance claims under their subject patterns;
3. resource-availability or reservation claims, intended performer Systems and local system-role-kind conditions, any already obtaining occurrence of an exact directly declared `U.SystemRoleAssignment` species when C requires an assignment, [any condition it must satisfy at the required time](https://fpf.tools/A.2.5:4.5), capability threshold or fit result, and commitment claims when C uses them; plus any current work-in-progress or load and flow-policy claims under the pattern that defines their counted work, boundary, threshold, and qualification window;
4. preparation or checking results required by C, and separately admitted preparation/checking Work only when its occurrence is consumed by the criterion;
5. the applicable prospective permission basis, including a standing rule and the facts satisfying it, or the particular A.2.8.PER grant or finding the criterion uses, within its effective scope and time; and
6. an exact A.21 `GateDecisionResult` only when a current A.21 profile application governs the declared check applications and their mappings to that decision. A gate used as a premise needs an independent basis. Exclude the decision that depends on this readiness verdict.

A post-launch variance or recheck result may enter only after the target Work is actual and only through the measurement, comparison, evaluation, resource, temporal, acceptance, or other pattern that defines that result. Name the target Work, comparison or evaluation rule, local result, qualification window, and subject pattern. It may trigger or inform an explicitly marked recheck; it neither proves that readiness held before entry nor rewrites the earlier readiness result.
For each input, name the subject pattern, exact proposition or relation occurrence, and the interval or currentness result on which this readiness check relies. A generic input, evidence, context, resource, assignment, or policy reference supplies none of those facts. Omission says only that the current criterion did not consume that input; it does not prove absence.

Full-kit preparation can include gathering information, coordinating intended performer Systems and local system-role-kind conditions, producing a missing source `U.Episteme` or source publication, reserving a resource, pinning a planned filling, or creating shared understanding. When a dated occurrence is claimed as `U.Work`, actual performance and the admission basis below must be established. Plan the preparation beforehand; cite its actual result or admitted Work only after the corresponding facts are established.

For every cited preparation or readiness-checking Work occurrence, apply the complete A.15.1:4.0–4.1 admission test. Establish the common A.1:4.2 construction of that same candidate, each actual performer's A.13 core, grounded performance history following at least one identified Method, temporal extent, and the factual conditions of a locally declared relation containing the complete occurrence within a System boundary. Admit the candidate, then state its typed Method-enactment and containing-System relations. Only when the readiness claim needs precise assignment-bound attribution, establish F.6 afterward through the same obtaining A.13 assignment and keep its declared species, participants, holder, coverage, and exact Work-assignment link recoverable. Name another enacted Method, boundary, direct participant relation, or A.6.1 binding when the readiness claim uses it. A planned preparation task remains A.15.2 content until the occurrence facts obtain.

**Boundary with planned fillers and appearance-based reliance.** An ordinary missing plan choice stays with A.15.2. Use A.15.3 when the proposed choice is declaration-local planned-filling content: recover the actual declaration member and its meaning and use conditions. A known evidence, currentness, publication, gate, permission or assurance claim goes directly to its subject pattern. Use A.15.4 while an appearance is being relied on before the required predicate and its basis have been recovered.

#### A.15.5:4.3 - Commitment and Launch Boundary

Keep commitment facts separate from the readiness value. The criterion may consume current commitment claims and their qualification intervals, but `ready`, `readyWithKnownGaps`, `notReady`, or `unknown` does not mean `committed`, institute a commitment, discharge one, or authorize entry. State the practical next move—stop, prepare, probe, seek a separately governed commitment, submit to a gate, launch only under its separately satisfied entry conditions, or recheck—as the result's bounded use and return condition, not as another ontic status family.

The older labels `readyForProbe`, `readyForCommitment`, `committed`, `blocked`, and `requiresGateDecision` therefore resolve to a local readiness value plus an explicit next move, commitment claim, stop, or gate question; they are not additional `ReadinessResultValue` members.

When the readiness criterion depends on permission, establish how it arises under `A.2.8.PER`. A standing rule and the qualifying facts can directly permit entry. For a criterion that calls for one or more of the following values, identify each required value within its qualification: a current `GrantedPermissionRelation@Context` occurrence with its beneficiary, permitted-action specification, `U.ClaimScope`, and `validityWindow`; a distinct `NonProhibitionFinding@Context` with its frame and `evaluationWindow`; and any `PermissionNormConflictFinding@Context` with its `overlapWindow` and disposition. For a settled conflict, retain the applicable precedence rule and its qualification, or the current resolution result and `effectiveWindow`, according to A.2.8.PER:4.6. Non-prohibition is not a grant, and a grant does not itself settle a conflict. An unresolved conflict limits the readiness use under C; the affected action remains blocked under the permission rule. Cite `PermissionExerciseRelation@Context` or `NonViolationFinding@Context` only for already dated Work: either as evidence about a different Work occurrence or in an explicitly marked post-launch recheck after the target Work is actual, retaining its own `exerciseInterval` or `evaluationWindow`. Those retrospective findings support their named past claims; prospective grant, capability, readiness and entry claims need their own current grounds.

Use A.21 when a current profile application governs the declared check applications and their mappings to a distinct `GateDecisionResult`. If the gate supplies an input, first establish that result independently of the readiness check. Keep that result, scope, currentness and qualification window recoverable. Use `DecisionLogRef` when a log supplies the access, audit or replay path or the applicable policy requires it.

#### A.15.5:4.4 - Relation to A.15 Family

| Current claim | Subject pattern |
| --- | --- |
| Intended target work and horizon | `A.15.2 U.WorkPlan`. |
| Planned fillings before work | A.15.3 declaration-local planned-filling content inside the `U.WorkPlan`. |
| Preparation activity that actually happened | `A.15.1 U.Work`. |
| Target work that actually happened | `A.15.1 U.Work`. |
| Readiness before work entry | `A.15.5` local result claim; C.2.1 identifies a result episteme when that content needs its own reference. |
| Resource budgets or reservations before work | `A.15.2` plan content plus the exact predicate and source for the current resource-availability or reservation claim; A.15.5 cites the current claim only when the criterion consumes it. |
| Resource consumption by work | `B.1.6` plus `A.15.1`. |

#### A.15.5:4.5 - Relation to P2W and Pattern Use

When readiness depends on an accepted claim about the problem, show how it changes what must be secured. Return the verdict and its limits to [the decision that needed it](https://fpf.tools/E.18.1:4.0). A failed preparation can rule out one plan while leaving another method or [a change to the creator’s capability](https://fpf.tools/A.1.STM:4.1.1) open. [Recheck affected conditions](https://fpf.tools/E.18.1:4.5) when the plan changes or the means available to carry it out change. Use E.11.PUR to choose among pattern uses you have inspected.

