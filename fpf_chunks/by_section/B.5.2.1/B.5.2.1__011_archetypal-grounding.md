---
chunk_kind: "child"
pattern_id: "B.5.2.1"
pattern_title: "Instrument Abductive Hypothesis Generation with Novelty–Quality–Diversity (NQD)"
section_id: "B.5.2.1:10"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.2.1/B.5.2.1__011_archetypal-grounding.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.5.2.1 — Instrument Abductive Hypothesis Generation with Novelty–Quality–Diversity (NQD)"
  - "B.5.2.1:10 — Archetypal Grounding"
line_start: 57549
line_end: 57602
dependencies:
  - "A.17"
  - "A.18"
  - "B.4"
  - "B.5"
  - "B.5.2"
  - "C.11"
  - "C.17"
  - "C.18"
  - "C.19"
  - "G.5"
keywords:
---

### B.5.2.1:10 - Archetypal Grounding

**Explanatory rivals and a separate next action.** In a constructed service case, O1 is a latency rise above eight concurrent requests, O2 an increase in blocked threads, O3 a higher cache-miss rate, and O4 normal latency in a serial replay. The question is what explains this contrast. These are stipulated teaching inputs, not empirical results about a real service.

**Construction.** Declare hypothesis grammar v1 with three mechanism flags: lock contention, cache churn and scheduler stalls. The seeds are A, a lock-contention explanation, and B, a cache-churn explanation. NQD-Generate enumerates two declared variations: combine A with B to construct C, an interacting lock/cache explanation; replace A’s mechanism with scheduler stalls to construct D. The finite budget is four hypotheses including the seeds. Provenance records each seed, constructor and resulting claim. The comparison’s must-constraints are that a candidate addresses these service observations using the declared mechanism grammar and predicts at least one of O1–O4. A rival’s silence on an observation leaves its prediction open. All four pass after construction.

**Coordinates and comparison.** Q has two ordered count Scales: predicted observations among O1–O4, maximized, and auxiliary assumptions not established by the case facts, minimized. Prediction coverage is calculated under each candidate’s stated auxiliary assumptions; it is not independent confirmation.

A predicts O1/O2/O4 with one unverified lock-scope assumption. The seed cache model B predicts O1/O3 from the stipulated inputs with no additional assumption. C predicts all four using the lock-scope and lock/cache-coupling assumptions. D predicts O1/O4 using unverified scheduler-threshold and recovery assumptions. Their complete comparison is:

| Hypothesis | Descriptor (lock, cache, scheduler) | Predicted observations ↑ | Unverified auxiliaries ↓ | Novelty | Front result |
| --- | --- | ---: | ---: | ---: | --- |
| A: lock contention | (1,0,0) | 3 | 1 | 0 | retained |
| B: cache churn | (0,1,0) | 2 | 0 | 2 | retained |
| C: interacting lock/cache | (1,1,0) | 4 | 2 | 1 | retained |
| D: scheduler stalls | (0,0,1) | 2 | 2 | 2 | dominated by A, B and C |

The declared DominanceSet is exactly the two Q coordinates, with ε=0. Novelty is Hamming distance on the three Boolean flags to the preceding archive containing A only; it is an integer count from 0 to 3 and stays outside dominance. The descriptor grid has one cell per flag tuple, K=1. Exact duplicate claims are removed; none of these four is a duplicate.

Our archive keeps one candidate in each occupied cell, so D stays available despite domination. The comparison uses no diversity increment, Surprise or IlluminationSummary.

A, B and C form the complete front. Each trades prediction coverage against auxiliary assumptions. Under C.18 record the unthinned front separately from the archive {A,B,C,D}. Name the generation procedure, seeds and operators. A reviewer can recover the front from four rows. Repeating the enumeration would require another execution under the requested conditions.

**What do the counts hide?** A rival predicting O1, O3 and O4 with one unverified assumption would tie A on Q. For blocked threads keep the proposed mechanism and whether it predicts O2. Of these two, only A predicts O2. This comparison tests the coordinates. The run still has four hypotheses.

**Qualified abductive result.** For O2, admit explanations needing at most one unverified auxiliary. Under B.5.2, A is the qualified prime conjecture, conditional on lock scope. If the blocked threads never wait on that lock, the explanation fails. C needs two assumptions. B and D leave O2 unexplained.

A leaves O3 open. Return to the full contrast. C predicts all four on two unverified assumptions. The limit for O2 does not exclude C here. Check the assumptions or find another ground for preference. Generation and counts supply no assurance level or empirical corroboration.

**Next-use choice.** The immediate question is whether to pursue A for O2. The existing traces distinguish waits on this lock from other waits for the affected threads. Spend the available hour reading them if the choice warrants it. A record of blocked time alone would not identify the lock. C’s combined intervention takes three. This C.11 choice leaves C on the front and D in the archive. Permission to act is a separate question.

**Reopening the choice in this example.** Suppose a new facility brings the combined intervention within the hour. This removes the time objection. An improvement after changing both the lock and the cache could still have two independent causes. What would single out coupling?

For example, add two specific accounts to guide the test. In one, a cache miss makes the thread wait for the lookup to finish before releasing the lock. In the other, the same extra wait occurs after release. Hold the request sequence and the lock settings fixed. Arrange a hit and then a miss for the same lookup in matched replays. With other delays fixed, only the first account predicts a longer holding time on the miss. Can the facility distinguish those holding times within the hour? A measurement of overall latency alone could leave both accounts open. These additional assumptions supply a new comparison (C.28.CM §§4.5–4.6).

Return to the original choice. A shorter test leaves the limit of one unverified assumption for the O2 enquiry intact. Evidence against the lock-scope assumption would call for revisiting both A and C, even if only A had been investigated. The front alone would not tell the next investigator which assumption they share.

**Will keeping D help the next search?** Suppose a new operator takes D as input and makes the scheduler threshold depend on queue length. The only other way to obtain D is to apply the replacement to A. With one operation left, a successor holding D can try the refinement. Starting from A would take one operation to recreate D and another to refine it. Now allow a direct refinement from A. Losing D need no longer cost that opportunity. The earlier front stays the same. To establish actual reuse, find which explanation the successor used and what they did with it.

#### B.5.2.1:10.1 - Will the next investigator still find rival predictions?

In a second service, earlier warning has always come with priority access. Work finishes in time. Was the extra time decisive, or did priority get the work through? Keep priority as it was and vary the notice. Then hold notice fixed and vary priority. Suppose both changes can be made separately and we have the following rival explanations.

* Either advantage alone suffices.
* Early warning is necessary and sufficient.
* Priority is necessary and sufficient.
* We need both advantages.

Suppose all four predict success with both advantages. Try early warning alone. The first two predict success, the other two failure. Suppose the archive groups candidates by whether early warning alone suffices and keeps any one from each group. The next investigator can still see the disagreement over early warning alone. Could they also find a disagreement over priority alone?

[Check the possible unanimous answers](https://fpf.tools/B.5.2.1:4). The first and third accounts would both predict success with priority alone. The second and fourth would both predict failure. Either unanimous pair can survive. To keep both disputes, one possibility is to reserve the second and third accounts together. Their predictions differ on each trial. That choice still loses the first and fourth explanations. To recover **each account’s predictions** for both trials from its cell alone, use all four pairs of predictions as separate cells. [How many places would still protect both disagreements if selectors could choose freely within each of the original two groups?](https://fpf.tools/C.19:5.4)

Before investing in those comparisons, establish whether earlier notice can really vary without changing priority and whether the trial itself changes which jobs get recorded. If notice and priority always come together by design, what could we vary closer to the operation that uses them?

