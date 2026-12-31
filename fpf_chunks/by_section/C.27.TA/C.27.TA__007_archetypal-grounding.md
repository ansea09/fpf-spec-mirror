---
chunk_kind: "child"
pattern_id: "C.27.TA"
pattern_title: "Temporal Aspect: Time Windows, Rhythm, Cadence, and Currentness"
section_id: "C.27.TA:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/C.27.TA/C.27.TA__007_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.27.TA — Temporal Aspect: Time Windows, Rhythm, Cadence, and Currentness"
  - "C.27.TA:5 — Archetypal Grounding"
line_start: 76683
line_end: 76736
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

### C.27.TA:5 - Archetypal Grounding

#### C.27.TA:5.1 - Release Cadence

“Run a review every Friday while this plan applies” states the intended workshop rhythm. To establish what actually happened, find the relevant dates and occurrences. Apply [§4.4](https://fpf.tools/C.27.TA:4.4) to a release cadence.

Suppose R14 comprises four full reporting weeks, Monday through Sunday. Operations needs at least one release in each week. Four dated release events, one in each week, show that Operations got that cadence in R14. A total of four alone establishes an average of one per week and leaves their distribution open. A week with no releases defeats the weekly requirement. A blank in a log establishes that absence when the log covers every release in the week.

A support agreement might instead limit the elapsed time between releases to seven days. Consecutive releases on Monday of one week and Sunday of the next meet the one-per-week requirement for those two weeks while leaving thirteen days between releases at the same hour. Two log entries thirteen days apart leave room for intervening releases. To report a breach, establish an interval longer than seven days with no release. A series of confirmed releases spaced at most seven days apart can show coverage even if additional releases went unrecorded. Include releases on either side of R14 when the agreement covers gaps crossing those boundaries.

#### C.27.TA:5.2 - Source Freshness

A benchmark comparison uses a model report from April and a competitor report from June.

Identify what each report needs to be current about for the comparison, the relevant date or edition, and any period over which validity is claimed. April versus June publication dates alone establish neither staleness nor comparability. If no currentness basis is available, retain only the supported dated-report claim. `G.9` and the applicable source, evidence and benchmark patterns govern the separate parity, provenance and reliance questions.

**Which update matters now?** An observation made and reported at noon arrives at 12:08. One made and reported at 12:03 arrives at 12:05. At 12:09 the report received a minute ago describes a nine-minute-old observation. The observation in the earlier arrival is six minutes old. If the first observation supports the limit for twelve minutes from noon and the second for seven minutes from 12:03, the older one covers three minutes ahead and the newer only one.

**Can we rely on the two updates together?** In a separate arrangement a dispatcher must decide at 12:10. One report is usable from 12:08 through 12:10, the next from 12:10 through 12:12, except that both windows can shift together by up to one minute either way. Both endpoints count. The service automatically supplies a valid report whenever either works. No fixed report suffices. With a late shift the dispatcher needs the first, with an early shift the second. Can the first expire too early and the second start too late? That would require the same shift to be both early and late. The two reports together suffice. If the first window could shift earlier while the second shifts later, that guarantee would be lost. With either arrangement return to [§4.5](https://fpf.tools/C.27.TA:4.5) if the dispatcher must name the source before learning the shift.

#### C.27.TA:5.3 - Architecture Recovery Timing

For an architectural change, distinguish the time allowed for recovery from the evidence that recovery occurred. In a pump station each maintenance team can meet its own service target by taking its pump offline on demand. Overlapping outages can leave the station short of capacity. The operations service expects a new rule for authorizing outages to reduce hours below required capacity during overlapping outages in R15 compared with the last full cycle under the old rule.

Identify the arrangement in the station independently of its description (A.22, C.30). Compare cycles of equal duration and comparable demand and maintenance load. For the forecast, take the requests for maintenance and work out which outages the new rule could allow together. Include existing commitments. Put the resulting outages on a common time axis. To establish the actual duration of shortfalls, use the recorded or otherwise established outages. During overlaps, compare what the remaining pumps could deliver together with the required capacity. Count each period of shortfall once (§4.6). When could the new rule first change an outage decision? Outages committed earlier can still affect the total. Apply §4.2. A.3.4 concerns the change itself. The following example keeps the questions separate.

```text
TemporalAspectStatementClaimContent:
  entityOfConcernRef: the arrangement for authorizing pump outages in the station operations service.
  entityRulePatternCitation: A.22 plus the applicable C.30 architecture-structure pattern.
  sourceOrUseBoundaryRef?: the C.30 architecture claim supplying this expected recovery-timing assertion.
  claimOrWorkScopeRef?: A.2.6 claim scope for the pump-station operations service in the two comparison cycles.
  aspectPredicate: recoveryTiming. Total time below capacity during overlaps. Fewer hours below required capacity during overlapping outages in R15 than in the last full cycle under the old rule.
  temporalReference: the station’s maintenance cycles, timed from the start of each cycle.
  windowOrInterval: all of R15 and the last full cycle under the old rule. Record separately when the new rule first applied to outage decisions.
  measuredReadingRef?: hours below required capacity during overlapping outages in each cycle, including the last full cycle under the old rule, if measured under C.16.
  directRelationDeclarationRef?: A.3.4 transformation declaration, if that relation is current.
  obtainingRelationOccurrenceRef?: omitted here; the expected reduction is not an obtaining transformation occurrence.
  receivingUseRulePatternCitation: A.3.4 for bounded transformation, C.30 for selected architecture structure, and the evidence/result pattern for an observed effect.
  validityOrCurrentnessCondition?: forecast for the specified authorisation arrangement, demand, available capacity and maintenance load.
  refreshOrReopenCondition?: reassess the forecast if those conditions, the outage commitments or the applicable rule change before R15 closes.
  blockedLocalOverread: compare shortfalls under comparable demand. To attribute a difference to the rule, establish which decisions it could affect and what would have happened under the alternative (C.28).
```

#### C.27.TA:5.4 - Work Rhythm

“Each approval follows its corresponding review” states relative order even without a calendar date ([§4.1](https://fpf.tools/C.27.TA:4.1)). A deadline adds a different constraint.

A review service promises a final answer within two elapsed days of submission. Two reviewers work in sequence. To state the service's timing claim, follow the same request from submission through receipt, handoff and delivery of the final answer. Even if each reviewer answers within two days of receiving it, the final answer can arrive four days after submission. Suppose the first reviewer receives the request at submission, each reviewer finishes within one elapsed day of receiving it, and the transfers to the second reviewer and to the final recipient are immediate. The two one-day bounds then cover the entire promised interval. Waiting before the first stage or after the second has to fit that same interval. For a completed review, the times established for actual submission and delivery can give the duration directly.

A turnaround commitment allows irregular arrivals and deliveries. If the question concerns the rhythm of the work, identify the events meant to recur and the relation their timing must preserve. For example, a second review scheduled before the next publication depends on the phase of the first handoff within each publication cycle. Check that relation over the cycles covered by the claim.

If the agreement instead gives each reviewer two days from receipt, assess the two obligations on their respective intervals. If the task is to establish synchronization, recover the relation the work requires between the events. An account of how the participants bring about that timing also needs grounds for the coordinating mechanism.

