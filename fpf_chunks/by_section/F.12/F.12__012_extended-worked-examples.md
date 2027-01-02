---
chunk_kind: "child"
pattern_id: "F.12"
pattern_title: "Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
section_id: "F.12:11"
section_title: "Extended worked examples"
source_path: "FPF-Spec.md"
output_path: "by_section/F.12/F.12__012_extended-worked-examples.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "F.12 — Evaluate Promise Fulfilment from Work Evidence (Service Acceptance)"
  - "F.12:11 — Extended worked examples"
line_start: 153399
line_end: 153424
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

### F.12:11 - Extended worked examples

#### F.12:11.1 - CDN latency by region

Promise content: p95 end-user latency ≤ 200 ms per region per month. For each region establish which requests count, including how to treat requests that received no response. Match those requests to the delivery Work in that month. Evidence: response-time observations tagged by region and path. If probes measure the promised characteristic directly, use C.16 and A.10 without a proxy. If they indicate a distinct user-experience characteristic, name the exact probe-to-user relation, its defining or testing pattern, and last-mile loss.

Evaluation Work applies the regional rule to its observations. A numerical p95 needs a nonempty population with the required measurement basis. If the population was empty, use the contract’s specified empty-region treatment. Missing observations alone do not establish an empty region. A single region that breaches its threshold suffices to reject a promise made to every region. To accept it, the evidence must cover them all. A separate promise about the pooled population uses that population’s latency distribution and can give a different answer.

**Can we discard the individual times?** A second agreement sets a 120 ms limit for the 95th percentile. It uses the value at ascending rank $\lceil 0.95n\rceil$ for $n>0$ eligible requests. Out of 100 requests, 94 took at most 100 ms, two took over 100 and at most 150 ms, and four took longer. Both middle requests could have taken 110 ms or both 140 ms. Those same counts allow either verdict ([§7.2](https://fpf.tools/F.12:7.2)). Keep the count through 120 ms and the population size for this rank test. For another percentile using the same rank convention and time limit, change the required count. For a different time limit you may need a count at another boundary (§§6.1, 7.2).

#### F.12:11.2 - Stroke care door-to-needle

Promise content: at least 90% of in-scope ischemic-stroke episodes achieve door-to-needle ≤ 30 minutes in the quarter. The eligible population consists of the episodes specified in the agreement. Include eligible episodes even if the promised intervention never occurred. Evidence: observations of defined door and needle events. Evaluation Work binds those events and divides the qualifying count by the eligible count when the denominator is positive. For an established empty eligible population, use the stipulated empty-population treatment or report that the percentage is undefined.

If missing triage tags or ambiguous events leave both threshold outcomes possible, identify what remains unresolved. A formal evidence status, clause status or local acceptance result needs its own applicable rule.

#### F.12:11.3 - Cold-chain warehouse

Promise content: product temperature remains in `[2,8] °C` for at least 99.5% of each day. Delivery Work: the daily storage occurrence or defined population. Evidence: calibrated thermistor observations. First ask whether the measurement model directly concerns product exposure. If the measurement concerns another characteristic, such as air temperature at the sensor, establish its indicator relation to product temperature and account for stratification loss. Return `missing-governor` if no rule defines or tests that relation. Preserve what direct evidence can establish. Where a rule exists apply it with the available coverage.

Apply the promise to the entire in-scope day. For a duration test, bound time in band. Brief excursions in eight different minutes might total less than one minute. Suppose instead the agreement counts whole minutes, in band only if the product stays in range throughout. The known in-band count is a lower bound. Adding all unclassified minutes gives an upper bound. Of 1,440 minutes, 1,433 in band suffice for 99.5%. Eight confirmed out of band already establish failure. With 1,430 confirmed in band and ten unclassified, two further in-band minutes would give 1,432 and four would give 1,434. If both completions are compatible with the evidence and the applicable rule, both outcomes remain possible. An independent bound establishing that at least three of the ten minutes were in band already settles this threshold. Use the contract's own treatment of missing readings and assess a separately promised trace on its own terms. Retain relevant indicator limits in the result, status and reliance claim.

#### F.12:11.4 - SaaS incident restoration duration

Promise content: restoration within 60 minutes for each in-scope incident. Delivery Work: each incident-handling occurrence. Use the start event named by the contract and the observed restoration event. If notification at 10:00 starts the clock and service returns at 11:15, the interval is 75 minutes. This incident misses the agreed limit by 15 minutes. The 35 minutes from the start of repair at 10:40 to restoration at 11:15 exclude the first 40 minutes after notification. Apply the declared duration rule per incident. Quarterly reporting aggregates those results or their separately warranted statuses.

