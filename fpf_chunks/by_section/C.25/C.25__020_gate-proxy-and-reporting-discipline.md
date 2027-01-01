---
chunk_kind: "child"
pattern_id: "C.25"
pattern_title: "Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
section_id: "C.25:19"
section_title: "Gate, Proxy, and Reporting Discipline"
source_path: "FPF-Spec.md"
output_path: "by_section/C.25/C.25__020_gate-proxy-and-reporting-discipline.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.25 — Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
  - "C.25:19 — Gate, Proxy, and Reporting Discipline"
line_start: 74628
line_end: 74660
dependencies:
  - "A.15"
  - "A.18"
  - "A.2.6"
  - "A.6.1"
  - "B.3"
  - "C.16"
  - "C.16.Q"
  - "C.24"
  - "C.26.3"
keywords:
  - "failure mode"
  - "ility"
  - "mechanisms"
  - "proxy"
  - "quality bundle"
  - "quality family"
  - "scope"
  - "status"
  - "viability envelope"
  - "window"
---

### C.25:19 - Gate, Proxy, and Reporting Discipline

#### C.25:19.1 - Report-only summary proxy
Apply the report-only proxy rule in section 14.4 to the exact source episteme or addressed claims.

#### C.25:19.2 - Gate binding rule
When a gate uses a quality family, identify what the gate decides and recover the criteria from the rule or agreement governing that decision. If they are still being designed, distinguish the proposed criteria from any already in force (§17.1). Cite the quality-claim episteme or its addressed claims and identify which conditions each supports, such as a measure in a specified window or a required mechanism. Reuse other evidence for any condition the supplied claim leaves open. The gate's own rule determines what to do with a known failure or an unresolved condition.

#### C.25:19.3 - Roll-up caution
A roll-up about the receiving whole has its own claim-bearing episteme. Cite the source epistemes or ClaimAddresses. Direct observation may settle the question. Otherwise establish how the contributions determine the result.

**How many requests met every condition?** Take the same `N` requests for each of a nonempty set of tests. For a designated reply, apply every test to that reply. With a pass or fail on every test, count failures `fᵢ` per test. **How many successes can we confirm?** For that question instead let `fᵢ` count requests without a confirmed pass on test `i`, including unknowns.

Count each affected request once in the union. Its size lies between the largest count and the sum capped at `N`. In either reading the corresponding number of successes satisfies

`max(0, N − Σ fᵢ) ≤ joint successes ≤ N − maxᵢ fᵢ`.

With only these totals both ends are attainable. Nest the smaller sets inside the largest or spread them over distinct requests until you run out of requests or marks. Use [C.2.2 §4.3.1](https://fpf.tools/C.2.2:4.3.1) when a specified number of passes suffices.

A required minimum at or below the lower bound is met. Above the upper bound it is missed. Between them, ask whether the union exceeds the allowed number of unsuccessful requests. For confirmed success include in the union every request lacking confirmation on any required test.

For actual performance with unresolved outcomes, the lower bound on confirmed successes still holds. An upper bound is `N` less the largest count of known failures on any one test. If the bounds leave the decision open, try matching records or resolving unknowns. Missing confirmation alone cannot establish failure.

**What if we know only the pooled total?** Suppose each of `N` requests has one designated result, each with `m ≥ 1` definite checks. Of the `mN` checks, `F` fail. The failures must affect at least `⌈F/m⌉` requests and at most `min(N,F)`. Pack them into as few requests as possible or give one to each distinct request before assigning a second. Thus `max(0,N − F)` to `N − ⌈F/m⌉` results pass all checks. These bounds are sharp given only those counts. If we know more, use it. With two tests and `d` double failures, exactly `N − F + d` pass both ([§5](https://fpf.tools/C.25:5)). If at most `B` requests may fail, it suffices to establish whether `d ≥ F − B`. Check the denominators before using a pooled ratio.

**When only successful results advance**, count first failures along that route. If every request enters once, all and only those passing each stage proceed to the next required stage, and all tests reached yield definite results, the first-failure groups are disjoint. Subtract their sum from the original total. A later test describes the survivors it received. A change in order can expose other requests to it.

**Can any one reply qualify?** Totals of requests with some passing reply per test bound the number with all the kinds of reply. To count requests with one reply passing all tests, establish coincidence on that reply or show why the protocol guarantees it. Count each qualifying request once ([§5](https://fpf.tools/C.25:5)).

Return to the affected requests to decide a repair. Which answer reached which action? Which arrangement could the next operator change? A count for the old order cannot establish what would happen after reordering if later inputs or responses would change.

Before losing access, check which changes in use or in the acceptance rule the next developer may need to assess. Today's first failure can settle rejection. If that one limit might be relaxed, find out whether the other conditions hold or can still be checked later (C.39.MC:4.4.1). Preserve or recover the candidate and the grounds for changing it. If a change could make an excluded or untried alternative relevant, find where it was rejected or what kept it from being proposed. Use earlier observations where they suffice. If the successor will need to try it, preserve a way to reopen selection or generate it in time (C.40:4.2.10). Establish separately who actually resumed the search.

