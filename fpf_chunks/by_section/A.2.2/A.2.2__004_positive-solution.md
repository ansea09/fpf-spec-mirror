---
chunk_kind: "child"
pattern_id: "A.2.2"
pattern_title: "System Capability: Conditions, Measures and Fit"
section_id: "A.2.2:3"
section_title: "Positive Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.2/A.2.2__004_positive-solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.2.2 — System Capability: Conditions, Measures and Fit"
  - "A.2.2:3 — Positive Solution"
line_start: 6753
line_end: 6799
dependencies:
  - "A.1"
  - "A.15"
  - "A.2.3"
  - "A.2.6"
  - "C.2.1"
  - "C.32.MWA.PP"
  - "E.23.CDI"
keywords:
  - "Method-relative capability"
  - "attained bounds"
  - "capability fit"
  - "currentness"
  - "holder ability"
  - "qualification"
  - "support"
  - "usable Method structure"
  - "work conditions"
---

### A.2.2:3 - Positive Solution

1. **Identify the required work and whose ability matters.** Start with the proposed or required result for each recipient. Include any work already promised. Which operations, decisions or performances are entrusted to a particular holder? Which may be supplied by someone else? An organized team or a configured machine can be the holder when the required result depends on its parts working together. A claim about what one participant can do needs grounds for that participant's own part.
2. **State the qualified ability.** Name the work family, the criterion the holder meets and the configuration, tools, assistance and other conditions on which this depends. A holder can carry out a decision supplied by a helper. To assess whether the holder can choose or adapt the Method, use §2.1. To establish who actually made that choice and how the holder used the help, follow the work (A.15 §4).
3. **Recover sufficient grounds for this use.** Comparable earlier work, an applicable qualification, or an argument from how the System is organized may already establish what the holder can do. Check its relevance to the required action and the help that will actually be available. A first assignment under permitted supervision can be justified on those terms. Check which evidence the applicable rule calls for and whether the support still covers the holder’s configuration, help and work at the time in question. Preserve uncertainty when it could change the result.
4. **Compare the claim with the demand.** Use A.2.6 to compare the WorkScope and performance with the proposed `JobSlice`, including units, bounds, translations and qualification policy. Return the supported fit, mismatch or open question. If the assessment of fit is all that was asked for, stop here. To find what would have to change, keep the terms of use fixed and work back from the criterion to the range of performance that would suffice.
5. **Establish what can be assigned together.** Recover the terms for the whole service. A result made once can serve several recipients if each can obtain it in time and the terms permit reuse. Separate performances, independent judgements or continuous coverage require their own provision. If the terms specify a minimum number or share, use the specified population, period and counting rule and preserve any promises to named recipients. A justified bound can settle the threshold.
6. **Test the whole promise.** Include existing commitments, shared support and every allowed coincidence of demands and outages. One feasible allocation can settle a choice entrusted to the planner. For a guarantee the plan must work across the permitted cases, including choices left to recipients. At each decision require one authorized action with a feasible continuation for all cases the participant cannot yet distinguish. Pairwise agreement can leave none. Check the participants’ rules together with the information each will have in time (C.27.RTA §4.4). Use C.32.MWA.PP §4.7 to construct the arrangement. For a risk allowance establish the risk over the specified population and horizon.
7. **What can we undertake now?** State what the authorised party can assign now and on what conditions it could make a later assignment. Where work can accumulate, [compare the load, including unfinished work, with service actually available](https://fpf.tools/OPS.10:4.2). An allowed case can defeat one proposal. Ruling out every arrangement calls for a failure for each. A shortage in the joint service can leave each participant’s ability intact (§8). If recovery from a backlog is promised, follow the queue through the promised recovery period. If the evidence runs out first, find what would settle the choice. Apply §5 to admission and A.15.1 to work performed.

**What would let us take on the missing work?** Take the same result, conditions and acceptance criterion into design. For each permitted way of working identify which contributions would have to work together, which fall short and which remain in doubt. At a shortfall, compare changing the way of working with obtaining help or developing the missing capability. Check what each option would still require of the other contributors. Where a new arrangement is needed, [design it and establish how to provide and test it](https://fpf.tools/A.1.STM:4.1.1). Before relying on it, repeat the comparison with what is now available, allowing for the work of making the change and sustaining the result (§§6.1, 6.3).

For a stable normal production process with positive standard deviation σ and limits L < U, a job may call for a minimum Cpk of k > 0 (§12). The nearer limit must be at least 3kσ from the mean μ on the inside. Thus `Cpk = min(μ − L, U − μ)/(3σ)` meets the target exactly for `L + 3kσ ≤ μ ≤ U − 3kσ`. At fixed spread this range exists exactly when `Cp = (U − L)/(6σ) ≥ k`. If it is empty, adjusting the mean alone cannot work. Otherwise check which means are attainable and whether the adjustment preserves the spread (§6.1). Allow for estimation uncertainty before relying on either bound.

One possible record of the comparison follows.

```text
CapabilityStatementRecord:
  capabilityHolderRef: U.System
  canDo: WorkFamilyOrResultClass
  workConditionBasis: U.WorkScope
  supportedPerformance: result criterion or grade met
  attainedMeasureBounds?:

  actualTimeOrConfiguration?:
  capabilityStatementRef?: C.2.1 episteme
  evidenceOrSourceUseRefs:
  qualificationPolicy:
  currentnessAssessmentRefs?:

CapabilityFitCheck:
  holderAbilityClaim: the qualified proposition above
  receivingJobSlice:
  requiredPerformance: receiving criterion
  requiredMeasureBounds?:

  evaluationTime:
  scopeCoverage:
  criterionSatisfied:
  measureComparison?:

  qualificationResult:
  result: fit, mismatch, or named unresolved premise
```

The record separates what is claimed about the System from the grounds for believing it and from what another use demands. The same supported ability may fit one demand and fail another.

