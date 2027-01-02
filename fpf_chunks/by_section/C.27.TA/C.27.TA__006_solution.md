---
chunk_kind: "child"
pattern_id: "C.27.TA"
pattern_title: "Temporal Aspect: Time Windows, Rhythm, Cadence, and Currentness"
section_id: "C.27.TA:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/C.27.TA/C.27.TA__006_solution.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.27.TA — Temporal Aspect: Time Windows, Rhythm, Cadence, and Currentness"
  - "C.27.TA:4 — Solution"
line_start: 77452
line_end: 77574
dependencies:
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "A.20"
  - "A.21"
  - "A.3.3"
  - "A.3.4"
  - "A.6.5"
  - "A.7"
  - "B.3"
  - "C.16"
  - "C.2.1"
  - "C.27"
  - "C.28"
  - "C.29"
  - "E.18"
  - "E.24"
  - "G.11"
  - "G.9"
keywords:
  - "cadence"
  - "currentness"
  - "freshness"
  - "recovery timing"
  - "rhythm"
  - "temporal aspect"
  - "time window"
  - "validity window"
---

### C.27.TA:4 - Solution

#### C.27.TA:4.1 - Definition

A temporal-aspect claim says that an object or claim has a time-bearing or order-bearing property. Recover its temporal reference and extent. For relative order, say which events correspond. For a rule specify which occurrences count. For a history match the actual occurrences. For duration, identify the events that start and end the interval and the basis for comparing their times. For recurrence, specify what recurs, the rule and when it applies. A calendar window is needed only if it affects the claim ([§5.4](https://fpf.tools/C.27.TA:5.4)). Use C.27 for a separate adequacy judgement when its answer could change the receiving use.

Typical predicates and qualifiers include `timeWindow`, `duration`, `latency`, `freshness`, `currentness`, `validityWindow`, `cadence`, `rhythm`, `synchronization`, `trajectory`, `recoveryTiming`, `stabilizationTiming`, `effortOverTime`, `inertiaOrResidue` and `refreshOrReopenCondition`.



#### C.27.TA:4.2 - Temporal Aspect Statement

Use this fuller statement when the receiving use needs the corresponding references or distinctions:

```text
TemporalAspectStatementClaimContent:
  entityOfConcernRef:
  aspectPredicate:
  temporalReference:
  windowOrInterval?:
  entityRulePatternCitation?:
  effectiveReferenceSchemeRef?:
  claimOrWorkScopeRef?:
  selectedStructureRef?:
  sourceOrUseBoundaryRef?:
  localUseCondition?:
  measuredReadingRef?:
  directRelationDeclarationRef?:
  obtainingRelationOccurrenceRef?:
  receivingUseRulePatternCitation?:
  validityOrCurrentnessCondition?:
  refreshOrReopenCondition?:
  blockedLocalOverread?:
```

When the statement is materialized, its claim content belongs to a `C.2.1` episteme. `entityOfConcernRef` resolves the bearer or claim being qualified; `aspectPredicate` states the property; `temporalReference` supplies the clock, event order or other timing basis. Include `windowOrInterval` when the claim is restricted to that extent or its interpretation requires one. Preserve any interval already asserted by the claim.

Add the remaining fields only when their values matter to the claim, its grounds or its use. PatternID citations identify applicable rules. A claim about another direct relation needs that relation's declaration; an assertion of an obtaining occurrence also needs its actual participants and conditions. Scheme, scope, Structure, source and use references retain the identity and conditions defined by their respective patterns.

#### C.27.TA:4.3 - Direct Use and Rule Citation

| Temporal use | Direct pattern or rule citation |
| --- | --- |
| positive temporal-aspect claim about an object or claim | `C.27.TA` |
| adequacy or supported use of an authored temporal claim | `C.27` |
| bounded transformation under conditions with temporal reference | `A.3.4` plus `C.27.TA` |
| state-space or transition-law model | `A.3.3` |
| planned work timing | `A.15.2` |
| dated work occurrence or trace | `A.15.1` for the occurrence; `A.10` for evidence and provenance when a claim relies on the trace |
| measurement construction for rate, duration, latency, or freshness | `C.16` and related characterization patterns |
| causal-use timing, intervention window, comparator, or follow-up interval | `C.28` |
| benchmark freshness, baseline window, comparator edition, or parity window | `G.9` |
| source currentness, evidence decay, provenance, or assurance refresh | evidence, source, provenance, assurance, and refresh patterns |



#### C.27.TA:4.4 - Rhythm, Cadence, And Synchronization

A rhythm or cadence claim needs its bearer, recurrence or ordering property and timing reference. For an observed cadence give the observation window. For an intended one give the plan’s recurrence rule and period of applicability. Add phase, synchronization, entrainment or other cross-bearer relations when the claim depends on them ([§5.1](https://fpf.tools/C.27.TA:5.1)).

Choose the timing rule by what the recipient needs. An average rate can leave all the events clustered. For coverage of each calendar period, assign dated events to their periods. With successive periods of equal duration and events allowed anywhere in them, the gap can approach twice that duration. Put the first event as early as possible in one period and the next as late as possible in the following period. For a maximum gap, check elapsed time between successive events, including across the boundaries the agreement covers. Additional events can only shorten those gaps. A series of recorded events can therefore establish coverage despite omissions. To infer a violation from a blank, establish that the record would have shown any qualifying event in that interval.

For synchronization, pair the events that belong together and state which times of one allow the other. Equal rates allow different offsets. For a promise from request to receipt, follow the same request through its waits, transfers and processing. Add delays along a sequence. When the parallel results are all required, each remains usable and nothing else is missing, the last arrival determines readiness. Include resource conflicts and count a common delay only once along each path. Separate upper bounds may secure the deadline even if they cannot all occur together. One permitted late outcome refutes a guarantee for that plan. To rule out even a possible timely completion, exclude a timely finish on every feasible course (C.43 §4.5). Compare [two ways of timing the same work](https://fpf.tools/C.27.TA:5.4).

**Was it available before the choice?** Identify the event that made the result usable by this participant. A chain of established dependencies can tell you the order without dates. Connect each sending to the receipt of that very message. Follow the order within each process and the transfers between them. Would a link still hold if the recipient used an earlier copy? Try the other [possible matches](https://fpf.tools/A.6.REL:4.2.1). For what the order alone settles, see [B.1.4 §2.1](https://fpf.tools/B.1.4:2.1).

**Must the clocks agree?** With calibrated rates in one time unit and an unknown fixed origin per clock, add each reading to its clock’s origin to obtain the event time. The origin cancels in a difference on the same clock. Take events A and B with exact readings a and b on different clocks. Subtract the two event times. The delay from A to B is `b − a` plus the second origin minus the first. Subtract `b − a` from both limits on the delay to bound that difference of origins. For a single event observed by both clocks, set the delay to zero. With rounded readings, bound each event time relative to its origin by the interval the reading represents. Give a clock a new origin after a reset.

When do the records establish timely readiness? Include the possibility that the result never became usable if the evidence allows it. For each possible matching in which both events occurred, use the choice as time zero. For finitely many closed rational bounds on time differences, [check that the times fit and find what bounds readiness](https://fpf.tools/C.44:4.5). Discard inconsistent matchings. If B occurs at least three minutes after A, then A must be at least three minutes before B. Write that bound as `A ≤ B − 3`. Follow upper bounds from the choice. If B must occur no later than five minutes after A, add five minutes to any upper bound for A to bound B. If any path reaches readiness, take the tightest upper bound over all such paths. Under these bounds alone it is attainable. If no such path exists, the bounds alone allow arbitrarily late readiness. A negative upper bound proves strict precedence. Zero suffices if simultaneous readiness counts. If the bounds leave out other constraints, check those too before claiming a late arrival is possible. Require at least one account consistent with all the evidence. Rely on timely readiness only if every such account puts it in time.

Optional reference-bearing form:

```text
RhythmAspectClaimContent:
  entityOfConcernRef:
  aspectPredicate: rhythm | cadence | synchronization
  timingReference:
  rhythmWindowRef?:
  intervalStructure?:
  rulePatternCitation?:
  directCouplingRelationDeclarationRef?:
  obtainingCouplingOccurrenceRef?:
  validityWindowRef?:
```

The optional fields appear only when the receiving use relies on them. A PatternID citation identifies the rule used to judge a claim; it is not the coupling relation.

Use this account when cadence or rhythm affects transformation, work planning, comparison, source selection, assurance, coordination or reliance on a claim. When the recipient already has the timing information needed, use it directly.

#### C.27.TA:4.5 - Currentness, Freshness, And Validity Window

**Which report is freshest?** Among comparable updates already received, find the latest generation time. The time elapsed since then is the age of the freshest received update. A late delivery of an older update cannot reduce this age. When a report draws on an earlier observation, date that observation separately. Its age matters for what could have changed since.

**Which report still supports the decision?** Fix what it must establish and until when. Start from the time its information describes. Allow for uncertainty there and for the changes possible up to the required effect. Find the times through which those grounds still hold ([C.27 §3.5](https://fpf.tools/C.27:3.5)). Intersect the supported times for acting with the times the chooser can actually use the report, allowing for the delay to the effect ([C.27.RTA §4.4.1](https://fpf.tools/C.27.RTA:4.4.1)). An older, more precise reading can give longer cover ([§5.2](https://fpf.tools/C.27.TA:5.2)). A forecast can already guide planning. Reconsider it when the proposal it describes changes (C.43 §4.1.1).

**Can several reports keep one decision open?** If a result can expire or be withdrawn, locate the choice between the start and end of usable access. Both comparisons must hold in the same history. Work back from the effect to the times at which action can still help ([C.27.RTA §4.4.1](https://fpf.tools/C.27.RTA:4.4.1)). Check the boundary before assuming there is a last such time. A different report in each history can suffice when the recipient automatically gets a usable result and can act on it. If the recipient has to choose a source first, which one can they rely on given what they know then? If they must judge which reports to trust, [restore what they can tell apart](https://fpf.tools/C.27.RTA:4.4).

**Could all the reports fail the same choice?** Consider finitely many reports that could each justify the action on their own. Each becomes usable once and stays usable through an expiry time. Take the choice as time zero. A report can fail by starting too late or by expiring too early. Try one reason per report. Could all those reasons hold together? If so the set gives no guarantee. If every assignment is impossible, at least one report covers the choice in every history.

There is a shorter test for a fixed assignment of reasons when the possible schedules are closed under taking the earlier time of each event in two schedules and also under taking the later time of each event. This holds when compatible bounds of the form `B ≤ A + d` describe the schedules exactly. For the later times, use the schedule that supplied the later B. Its A can only move later. For the earlier times use the schedule that supplied the earlier A. Its B can only move earlier ([C.44 §4.5](https://fpf.tools/C.44:4.5)).

1. Establish that a schedule exists. Check that each assigned failure is possible. Then pair each late start with each early expiry. For every pair, is there one schedule in which both failures occur?
2. If any test fails, reject this assignment. If all pass, take one late start. Combine its paired schedules by taking the earlier time of each event. That start stays late in every one, so even its earliest time is late. Every assigned early expiry now occurs.
3. Do the same for each late start. Combine these resulting schedules by taking the later time of each event. Every assigned start is now late and all the early expiries remain early. If the failures are all of one kind, combine their individual schedules directly, taking later times for late starts or earlier times for early expiries.

This proves sufficiency of the pair tests for these reasons under the stated closure conditions. Ruling out one assignment can leave others. Use the actual endpoint rule for each comparison.

**Which reports would have to expire early for all of them to fail?** Fix the moment of choice. Establish that a schedule is possible. Apply the closure conditions above to times measured from that moment. If the decision time itself varies, check closure again on these relative times.

* Mark every report whose window cannot start late. To miss the choice, it would have to expire early.
* For each marked report, could it expire early while another started late? If that combination is impossible, mark the other report too. Keep the reason for the mark. Continue until no more marks follow.
* A marked report that cannot expire early rules out a joint failure. Trace the marks back to see which timing constraints give the guarantee. Otherwise assign early expiry to every marked report and a late start to each remaining one. Every assigned failure is possible. Each late start is compatible with each early expiry, or we would have marked that report too. By the preceding argument all the failures can occur together. In a finite list each report needs marking at most once.

With several modes, apply the argument within each, covering every possible history. This settles whether some report covers the choice. If the source has to be chosen in advance, one source must work across the modes and histories the chooser still cannot tell apart then. With dependence outside these conditions, a different matching of messages or a missing report, test joint failure on the allowed histories ([§5.2](https://fpf.tools/C.27.TA:5.2)).

A rule may independently require a particular edition, a current authorization or a fresh check. Establish provenance, benchmark parity or actual updating separately.

#### C.27.TA:4.6 - Recovery, Stabilization, Inertia, And Effort Over Time

To establish recovery in use, identify the work a disruption would interrupt and what service would let it resume. For recovery under a service agreement, use its criterion. State which condition you are timing. Distinguish return to service from sustained service. For a required stay of duration `h`, find the times from which the condition holds throughout the next `h`. Keep the earliest such time if there is one. If the interval of eligible starts excludes its lower endpoint, give the bound and say whether any proposed start works. A later loss within the required stay rules out a start. With a record ending too soon, return may have occurred while persistence remains open (C.27 §3.5). For total disruption, measure the union of the intervals when the service failed its condition. Establish these intervals from what the parts could supply together. Overlapping local losses can cause a single interruption or leave enough service throughout ([§5.3](https://fpf.tools/C.27.TA:5.3)).

For effort or inertia, identify when the input could first change the work. Which commitments made earlier still govern what follows? Keep them in the account of actual performance. To assess the effect of changing a rule, compare the courses it could still alter (C.27 §3.3, C.28).

