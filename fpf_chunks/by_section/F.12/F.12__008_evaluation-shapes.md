---
chunk_kind: "child"
pattern_id: "F.12"
pattern_title: "Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
section_id: "F.12:7"
section_title: "Evaluation shapes"
source_path: "FPF-Spec.md"
output_path: "by_section/F.12/F.12__008_evaluation-shapes.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "F.12 — Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
  - "F.12:7 — Evaluation shapes"
line_start: 152011
line_end: 152046
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.17"
  - "A.18"
  - "A.2.3"
  - "A.3.2"
  - "A.6.1"
  - "A.6.RCD"
  - "B.3"
  - "C.16"
  - "C.16.P"
  - "C.2"
  - "E.13"
  - "F.0.1"
  - "F.1"
  - "F.10"
  - "F.11"
  - "F.17"
  - "F.2"
  - "F.3"
  - "F.5"
  - "F.9"
  - "U.PromiseContent"
keywords:
  - "ClauseStatus"
  - "EvidenceStatus"
  - "PromiseContent"
  - "declared result scale"
  - "delivery Work"
  - "evaluation Work"
  - "indicator recovery"
  - "measured value"
  - "observation"
  - "operation result binding"
---

### F.12:7 - Evaluation shapes

Choose the calculation by asking what one failure would do to the verdict. A promise for each occurrence can fail on a single case. For a required share, apply the fraction to the eligible total (§6.2). When cases have equal weight and count in full, round the minimum number of successes up. For a percentile recover the ordering and rank convention. For time, distinguish a duration, selected instants, complete windows and the entire interval. Apply the agreed treatment of missing observations. Bound the effect of unresolved gaps (§6).

#### F.12:7.1 - Availability share

For a share of elapsed time, take the positive duration in scope as denominator. For the lower bound on successful time measure the union of periods known to meet the requirement. For an upper bound add all unclassified time or a justified upper bound on its successful part. Intersect with the period in scope before measuring and count overlap once. Divide each bound by the denominator. When the rule counts whole windows, classify each by the stated test. A brief failure can disqualify an entire window. The number of affected windows alone cannot tell you the total duration lost.

Include all covered time even when no delivery Work took place. Match any such Work to the period it served. For an account of evaluation Work identify the evaluator and the observations used. For the exact A.6.1 application bind the inputs in scope to the declared result ([§9.1](https://fpf.tools/F.12:9.1)).

If the observation model already concerns the promised characteristic, there is no proxy relation. If synthetic probes measure a different characteristic, identify the rule relating it to the promised characteristic, such as access from a user’s location. State which regions or degradations the probes leave uncovered and how that limits use of their evidence. Without a defining or testing rule return `missing-governor`. If the rule exists, apply it and limit the verdict to what the probe evidence supports.

**What do successful probes tell us about time lost?** Suppose each of finitely many spot checks establishes availability at that instant for the service in question. If changes are unrestricted, the service could be down for nearly the whole period and still pass every check. Look for a constraint on outages. If independent evidence limits unavailability to at most $k$ intervals in one continuous period, mark the confirmed instants of availability. The gaps run from the start to the first check, between checks and from the last check to the end. With no checks the whole period is one gap. A continuous outage cannot straddle a confirmed instant of availability. Even several outages in one gap can use at most its length. Add the lengths of the $k$ longest gaps, or all gaps if there are fewer. If the sum fits an inclusive allowance for total downtime, the time limit is met. A larger sum alone leaves the actual duration open. Could earlier reports, change records or a limit on how long an outage can last settle the decision? Apply a promise about the share of successful **checks** to those checks directly.

#### F.12:7.2 - Latency percentile

Apply the agreed sampling and exclusion rules. Check that the available observations support the stated population. A biased sample can leave the threshold open. For an upper limit on the value at ascending rank $k$ (counting from one), count how many eligible values are at or below the limit. At least $k$ are needed and suffice. A rule interpolating between ranks can depend on the values themselves. Use its formula. Where requests may be missing, check how including them affects the population, ranks and values together (§6.2).

**Before discarding the individual times**, check the stored counts. For an inclusive limit and a rank rule, the cumulative count through the limit and the total suffice when the total determines the required rank. If the limit cuts a histogram bucket, count first those certainly within the limit and then include those that might be. Can the two counts fall on opposite sides of the required rank? Check whether both outcomes fit the evidence. [Prometheus explains how bucket boundaries affect interpolation](https://prometheus.io/docs/practices/histograms/). An agreed calculation on a histogram can yield a definite estimate while the rank test on actual requests stays open ([§11.1](https://fpf.tools/F.12:11.1)).

#### F.12:7.3 - Safety or quality band

If the promise covers the entire interval, what limits the change between readings? If the equipment changes, check the bound across the switch or assess the two sides and the switch separately. For a reading $x$ with absolute error at most $e$, start from $[x-e,x+e]$. Use [C.27 §3.5](https://fpf.tools/C.27:3.5) to check consistency and mark the times covered. For an inclusive band $[L,U]$ test the upper limit $U$ on the quantity and the upper limit $-L$ on its negative. With absolute change bounded by $vh$ in any elapsed time $h$, mark where $x+e+vh\le U$ and separately where $x-e-vh\ge L$, using $h$ as the distance in time from the reading. The limits can rely on different readings. Each set of marks must cover the full interval, including its ends, to establish compliance this way.

**Does a gap leave both verdicts possible?** Suppose the only restrictions are a nonempty finite set of compatible reading ranges and a common bound on absolute change per unit time. Then take the lowest and highest possible curves $a(t)$ and $b(t)$ from C.27 §3.5. Both can occur. An excursion by either curve makes failure possible. Where $a(t)>U$ or $b(t)<L$ during the required period, failure is certain.

Otherwise a compliant history exists. At each time take the point of $[a(t),b(t)]$ nearest $L$. This gives $\max(a(t),\min(L,b(t)))$. It fits the readings and stays in band during the required period. Taking a minimum or maximum preserves the common rate bound, since none of the arguments changes faster. With additional restrictions, including a shared calibration error, check the candidate histories against them. Failure of one candidate alone leaves others to examine. Without grounds for extending readings, they may settle only the sampled values.

For a promise covering an entire product, also establish what each measurement warrants at other locations. A direct test covering the product may suffice. To try extending a point reading, trace what could vary between the locations and look for a bound on that difference in the material properties, arrangement and operating conditions. If you can bound the difference, widen the interval for the measured point by that bound and check which locations and times it covers (§9.2). If that leaves a gap, seek a tighter relation or observations there. Use the agreed sampling and uncertainty rules for the actual subject. Recover the evaluation Work and its exact application where required (R4). A ClauseStatus follows through its own rule ([§9.2](https://fpf.tools/F.12:9.2)).

#### F.12:7.4 - Incident duration

For a limit on each incident, identify all incidents from the agreed starting event and match each to any handling Work. Establish elapsed time to restoration under the terms. Evidence that the incident continued beyond the limit can already settle a failure even if its end is unknown. A last observation before the deadline can leave both outcomes open.

A process design can supply a MethodDescription (A.3.2). Establish separately what work the provider performed and when the service returned. For an evaluation Work account, follow the observations of start and restoration into the elapsed-time calculation and its declared result ([§9.3](https://fpf.tools/F.12:9.3)).

