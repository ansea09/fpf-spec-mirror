---
chunk_kind: "child"
pattern_id: "C.29"
pattern_title: "Mathematical Lens Use"
section_id: "C.29:7"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.29/C.29__008_archetypal-grounding.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.29 — Mathematical Lens Use"
  - "C.29:7 — Archetypal Grounding"
line_start: 79205
line_end: 79309
dependencies:
  - "A.1.1"
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "A.15.4"
  - "A.19"
  - "A.3.3"
  - "A.6.0"
  - "A.6.1"
  - "A.6.3.CSC"
  - "A.6.3.RT"
  - "A.6.P"
  - "A.6.RCD"
  - "B.3"
  - "B.5.MPC"
  - "C.11"
  - "C.16"
  - "C.16.P"
  - "C.18.1"
  - "C.19.1"
  - "C.2.P"
  - "C.26"
  - "C.27"
  - "C.27.TA"
  - "C.28"
  - "C.29.1"
  - "C.29.2"
  - "C.29.3"
  - "C.29.BB"
  - "C.29.PO"
  - "C.31.ASAP"
  - "C.39"
  - "E.10"
  - "E.17.EFP"
  - "E.17.ID.CR"
  - "E.18.1"
  - "E.19"
  - "E.8"
  - "F.19"
  - "F.9"
  - "G.10"
  - "G.2"
  - "G.5"
  - "G.9"
keywords:
---

### C.29:7 - Archetypal Grounding

| Archetype | Candidate lens | Preservation | Loss | Output and stop condition |
|---|---|---|---|---|
| Production line as queueing network | Queueing network | flow, service and waiting under stated premises | station failures, rework and blocking if omitted | MiniCard for the conditional comparison in §7.6 under the rule in §4.4; FullCard with validation when the same result is used for actual capacity or latency reliance. Withdraw the affected result when its premises fail. |
| Team backlog as queue | Queueing lens | work arrival, work in progress, service time, waiting time | obligation, motivation, priority legitimacy, skill learning | `MathLensUse.OneLine` or mini-card; admits bottleneck reasoning; moral or managerial authority, when claimed, needs its own basis. |
| A manager asks whether another station would increase throughput | A queue or flow model if unfinished work waits for service | how arrivals, waiting, service and batching constrain departures | work legitimacy, skill learning and other conditions outside the model | First find where jobs wait and whether the proposed station supplies the missing service. Keep `MathLensUse.LensCandidateNote` while its usefulness is uncertain. Use `MathLensUse.OneLine` or a mini-card when the correspondence supports the next inference. |
| Measurement comparison as declared distance or scoring choice | Metric-space distance, embedding, or scoring-function lens | comparability, distance, proximity, clustering, threshold structure | evidence relation, causal mechanism, value judgment | `MathLensUse.OneLine` or mini-card; admits comparison design and sensitivity checks, not truth or priority by itself. |
| Stabilizing system as state-space dynamics | State-space or transition lens | state variables, transition relation, attractor, control handle when the neighboring relation is named by value | unobserved motivation, obligation, causal mechanism beyond the model | `MathLensUse.OneLine` or mini-card; admits state inspection or transition inspection, not full dynamics ontology. |
| Research field as citation graph or category-like network | Graph or categorical structure | which text cites which. Establish the direction of the arrows from the rule for drawing them or check a link for which just one of the two articles cites the other. Check that the same convention applies to the other links you use. To compose transformations, show how the first supplies what the next requires. Missing evidence can block the second step | semantic truth, evidence relation, social meaning | For diagnosis compare relations (`MiniCard`). Use F.9 when the comparison needs semantic correspondence across contexts. Apply §4.4 (`FullCard`) for model reliance that depends on that Bridge. Graph proximity alone settles neither truth nor evidence. |
| Quantum-like dashboard | Quantum-like probe and order lens | the contextual relations established by the chosen mathematical construction | distinctions discarded by that representation; physical quantum ontology is not implied by the lens | Apply C.26's ordinary-pattern comparison and residual-obstruction test before claiming QL use. An admitted C.26 use retains the C.29-compatible stop condition `QL-NQ`; QL-lite alone does not require a FullCard. |
| RG-like scale-law claim | Coarse-graining or fixed-point lens | scale variable, coarse-graining rule, invariants across scales | micro-mechanism identity and universal applicability | `C.29` plus `C.18.1` or `C.19.1`; stops outside scale window. |
| Learned operator as scientific lens | Learned operator, latent space, surrogate solver | trained input-output structure, resolution behavior when validated | causal mechanism, out-of-domain generalization, unobserved variables | Recover the learned-lens information; claimed prediction or generalization requires its validation regime and use limits. |

Worked micro-cases by failure mode:

| Failure mode | Reader sees | C.29 repair |
|---|---|---|
| No-lens repair | "Throughput is slow, but we have no model." | Recover the question. A count of completed jobs in the agreed interval can settle whether the output target was met. To find out whether extra service capacity would help, look for unfinished jobs, when work becomes available and what allows it to proceed. Waiting for service makes a queue a candidate; a batch-release rule can postpone work even with an idle station. Retain a `MathLensUse.LensCandidateNote` if the choice is still open. |
| Under-specified-lens repair | "The market is a field." | For a price comparison, first specify the good, location and time. If several prices apply at one point, represent that variation before treating price as a single value there. Write `MathLensUse.OneLine` only if you can show how the chosen mathematical object represents the prices, which comparisons it permits, which it leaves open, what you gain and where to stop. Otherwise remove the phrase or keep it as a metaphor. |
| Overread repair | "The latent manifold explains reality." | Use the learned-lens overlay, name observation map and validation slice, and stop causal or ontology overread unless an exact causal or ontological predicate is defined and current facts satisfy it. |
| Wrong-neighbor repair | "The same graph appears in two contexts, so the meanings are the same." | Apply `F.9` for Bridge semantics; keep `C.29` only for mathematical-lens use. |
| Local-math non-use | Accepted Markov kernel inside local dynamics. | Stay in `A.3.3`; return `NoMathLensUseNeededNote` if useful; do not use C.29 merely because local mathematics appears. |
| Speculative SoTA stress | A proposed metric/noise coupling is carried from a learning model to a physical or biological system. | Use :13.2's candidate conditions; identify variables and assumptions and test the correspondence before using the transferred result. |

A speculative learning-dynamics model can be tried as a candidate with a concrete mathematical object and a testable correspondence. The bounded source use is in :13.2.

#### C.29:7.1 - Preserve a reservation operation

A display that retains on-hand quantity n but omits reserved quantity r merges (n,r)=(1,0) and (1,1), although only the first permits another reservation. **C.29.1:5.1** constructs the available quantity `F(n,r)=n-r`, compares reservation before and after mapping, and establishes the shared permission condition. It returns a quantity that supports the reservation question while retaining separate totals when another question needs them.

#### C.29:7.2 - A route summary changes the cost question

Routes costing 1 and 4 can have the same endpoints without having the same cost. **C.29.1:5.2** shows why the cost of a chosen route cannot be assigned to their common endpoint summary, then constructs a different answer: the minimum over admissible routes. A shared continuation preserves that minimum; a continuation available only after the more expensive prefix defeats minimizing the first stage alone. The repair retains the continuation condition or compares compatible complete routes.

#### C.29:7.3 - Make calculation rules available as data

The same executor can perform different integer calculations when their instructions are supplied as data. **C.29.2:5.1** constructs its state and instruction rules, obtains 8 and 7 from two orders applied to input 3, and gives separate arguments for the result, termination and cost. Adding jumps, interaction or larger stored integers returns to the corresponding behavior or resource question.

#### C.29:7.4 - A correct distance calculation meets a finite command range

A calculated count of 63,662 motor increments cannot be sent as a positive signed 16-bit command. **C.29.3:5.1** derives the count from a stated motion model, shows the wrapped command's contrary motion, and tests splitting the count under relative and absolute command meanings. It returns a command procedure with its supported range and motion conditions; B.5.MPC:5.1 shows the joint physical, mathematical and computational reasoning.

#### C.29:7.5 - Realize a capacity bound with a shared stock of cards

Three unique admission cards can support a three-visitor bound when their possession and transfer rules control entry. **C.29.3:5.3** follows free, reserved, inside and awaiting-return states. The free-card count gives a sufficient occupancy bound during handover; an occupancy equality additionally needs the intermediate states. A second entrance must share or partition the same stock. The worked construction shows how copying the stock defeats the bound and how controlled transfers restore it.

#### C.29:7.6 - From a candidate to a justified comparison

Micro-template examples:

Architecture and P2W first-use slice:

```text
MathLensUse.LensCandidateNote@ArchitectureP2W := {
  TargetPhenomenon: cooling-fixture deformation problem accepted as a problem-side distinction,
  ProblemStructureCue: heat-flow balance, boundary condition, interface reference plane, and deformation residual change the next architecture or method-choice question,
  CandidateLensFamily: boundary and variational heat-flow lens,
  CandidateMathObject?: temperature field with boundary-condition relation and optional energy functional,
  WhyThisLensCouldHelp: compare the change in stored energy with the net energy entering the fixture. A mismatch calls for checking the accounting, including the assumed boundary conditions. Even when the totals agree, different temperature distributions, loads or constraints can lead to different deformations,
  ExpectedVisiblePayoff: net energy inflow determines storage change but a total alone leaves spatial gradients open,
  ObservableOrControllableCue?: boundary temperatures, heat-flow observations, reference-plane assignment, deformation readout,
  NextLensUseAction: define the control volume and account for heat, work, energy carried by matter and other transfers. Apply the fixture’s thermomechanical model to the temperature field, loads and constraints,
  OrdinaryRivalOrFallback: ordinary deformation narrative plus local measurement note,
  StopCondition: keep this as a candidate until the energy balance and thermomechanical correspondence are specified; return to the deformation question when omitted gradients or constraints can change its answer,
  NextMathLensUseOutput: MathLensUse.OneLine or NeighborGoverningPatternNote
}
```

The energy balance is the proposed first mathematical operation. A formal vocabulary/law declaration uses A.6.0 only when that separate declaration is needed; carrying accepted problem-side distinctions into later work uses E.18.1. The receiving conditions are stated in :4.4.6.


**From a candidate to a correspondence.** Slow Product-X work may be waiting for service (`LensCandidateNote`). Observe when work becomes available, when service begins and ends, how much remains in progress and whether a batch release or a storage limit holds up a start. Which restriction warrants investigation?

For a single queue (`MathLensUse.OneLine`), match release, service and wait to the recorded events. Check whether the available work and server occupancy account for starts. An idle server with work apparently ready suggests checking batch and priority rules. A queue omitting learning, motivation, contractual priorities and quality cannot on its own settle their effects. Where they matter, recover the work process before deciding. For a proposed change compare the resulting flows under the applicable assumptions.

**Which event was recorded?** For example, a timestamp may record the release of a job or the start of service. Use independent observations to find a job for which those events were farther apart than the timing uncertainty. Check the clocks and match each observation to that job. If only one event fits, rule out other recording rules such as logging the time of data entry before relying on that reading. If necessary, arrange an authorised trial with a delay. A trial today can show how the recording works today. For an earlier event, establish how the record was made then. If several readings still fit, use only what follows on all of them.

**Worked conditional queue comparison.** A production manager asks whether speeding station A would raise the line's output. The manager may need the sustained production rate or the number of finished jobs by a specified deadline. Keep both questions open until the intended use selects one. To choose the model, hold the two station times fixed and ask what could change the answer. If each station independently completes a different product, there is no handover between them. If every item must pass through both in order, release from A makes that item available to B, and B may still be occupied by the previous item. For the latter arrangement, keep each item's arrival and each station's availability. They determine when the next completion can occur. For a count of yesterday's departures, a complete and reliable dispatch record could already supply the answer. Here the manager asks about a proposed change, so the model must also represent what the change would leave in force. Use a stipulated case: identical jobs arrive at `a_n = 10n` minutes, starting with `n = 0`, and pass through A then B. Both stations have one server, first-come-first-served non-preemptive service, no failures or rework, and an unbounded intermediate queue in the model. For a finite run the same calculation applies while its actual buffer does not fill. Transfer time is zero. A takes 10 minutes per job; B takes 15. The line starts empty.

The mathematical object is a deterministic two-station tandem queue. A job represents one part; an arrival is its release to A; service is uninterrupted processing at the named station; a departure from A is the arrival at B. Job numbers give the order at A. Every part follows the same route, and no part can overtake another. The times let us calculate how long each station is occupied and how long the part waits between stations. Variable product mix, stoppages, rework and finite-buffer blocking are omitted. The network correspondence and the importance of blocking are introduced in [Wu's queueing-network lecture, slides 9 and 23–24](https://web.mit.edu/1.041/spring2023/lectures/L10-queuing-network-models-2023sp.pdf); the following deterministic numbers and derivation are constructed here.

Both stations start each job as soon as it arrives and the server is free. With previous departures initialized to zero, its departure times therefore obey:

```text
d_A(n) = max(a_n, d_A(n−1)) + 10
d_B(n) = max(d_A(n), d_B(n−1)) + 15
d_A(−1) = d_B(−1) = 0
```

| Job n | Arrival a_n, min | Departure A, min | Departure B, min | Total latency, min |
| --- | --- | --- | --- | --- |
| 0 | 0 | 10 | 25 | 25 |
| 1 | 10 | 20 | 40 | 30 |
| 2 | 20 | 30 | 55 | 35 |
| 3 | 30 | 40 | 70 | 40 |

The recurrence gives `d_A(n) = 10n + 10` and `d_B(n) = 15n + 25`: after its first arrival B remains occupied. The output spacing is 15 minutes, hence the long-run rate is 4 jobs/hour. The station-capacity bound is `min(6, 4) = 4` jobs/hour, attained in this stipulated run. Latency is `d_B(n) − a_n = 25 + 5n` minutes. It keeps growing; the calculation supplies no finite steady-state mean delay.

Now halve A's service time to 5 minutes while leaving the arrivals and B unchanged. The same recurrence gives `d_A(n) = 10n + 5` and `d_B(n) = 15n + 20`. The rate is still 4 jobs/hour; each job's latency falls by 5 minutes but still grows with n. The useful distinction is between a shorter initial traversal and a higher sustained output rate. For a requirement of two finished jobs by minute 35 after an empty start, count the departures up to and including that minute. The original line has one, at minute 25. With faster A it has two, at minutes 20 and 35. For sustained output, investigate B’s service, interruptions and queue growth. For the deadline, also establish that the actual line starts and operates as modeled. An observed-output dashboard is the ordinary fallback and a complementary check; output counts alone do not derive the two station-change scenarios.

**Use and return.** This is a MiniCard-level conditional derivation and comparison, reusable with the same premises. It directs observation, not a capacity commitment about an unvalidated line. Actual prediction, equipment selection or operational reliance uses :4.4's full applicable account and :4.5a's validation. Keeping A's original 10-minute service, if an omitted inspection adds 5 minutes to every B service, B's service becomes 20 minutes: `d_B(n) = 20n + 30`, the rate is 3 jobs/hour and latency is `30 + 10n`. Withdraw the 4-job/hour and `25 + 5n` results. If finite storage instead blocks A, reconstruct the blocked-service recurrence before reusing the schedule.

**What carries over to a laboratory?** In the calculation above each station serves the jobs in order. Each job starts when it has arrived and its predecessor has finished, whichever happens later. For the first job use the time the station opens in place of its predecessor’s finish. In a laboratory a sample may already be waiting at an idle instrument. Check who releases it for testing and when. If permission also has to arrive, and these three prerequisites suffice for immediate service and stay in force, take the latest of the three times. If permission can expire, find an interval when the prerequisites hold together for as long as each is needed. With several possible appointments, compare the intervals offered for a single feasible booking. A laboratory that records starts alone may first have to arrange to record waiting samples and releases separately to explain delays.

