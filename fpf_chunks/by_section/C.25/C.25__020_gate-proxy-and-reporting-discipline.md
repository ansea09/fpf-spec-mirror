---
chunk_kind: "child"
pattern_id: "C.25"
pattern_title: "Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
section_id: "C.25:19"
section_title: "Gate, Proxy, and Reporting Discipline"
source_path: "FPF-Spec.md"
output_path: "by_section/C.25/C.25__020_gate-proxy-and-reporting-discipline.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "C.25 — Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
  - "C.25:19 — Gate, Proxy, and Reporting Discipline"
line_start: 69756
line_end: 69784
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
When a gate uses a quality family, take its acceptance conditions from the receiving decision. Cite the quality-claim episteme or its addressed claims and identify which conditions each supports, such as a measure in a specified window or a required mechanism. Reuse other evidence for any condition the supplied claim leaves open. The gate's own rule determines what to do with a known failure or an unresolved condition.

#### C.25:19.3 - Roll-up caution
A roll-up about the receiving whole has its own claim-bearing episteme. Cite the source epistemes or ClaimAddresses. Direct observation may settle the question. Otherwise establish how the contributions determine the result.

**How many requests met every condition?** Take the same `N` requests for each of a nonempty set of tests. For a designated reply, apply every test to that reply. With a pass or fail on every test, count failures `fᵢ` per test. **How many successes can we confirm?** For that question instead let `fᵢ` count requests without a confirmed pass on test `i`, including unknowns.

Count each affected request once in the union. Its size lies between the largest count and the sum capped at `N`. In either reading the corresponding number of successes satisfies

`max(0, N − Σ fᵢ) ≤ joint successes ≤ N − maxᵢ fᵢ`.

With only these totals both ends are attainable. Nest the smaller sets inside the largest or spread them over distinct requests until you run out of requests or marks. Use C.2.2:4.3.1 when a specified number of passes suffices.

A minimum at or below the lower bound is met. A minimum above the upper bound is missed. In between, establish the size of the corresponding union. For confirmation include requests lacking confirmation on at least one required test. For actual performance with unresolved outcomes, the lower bound on confirmed successes still holds. For an upper bound subtract from `N` only the largest count of known failures. If neither bound settles the target, try matching the records and resolving the outstanding cases. Missing confirmation alone cannot establish failure.

**Can any one reply qualify?** Check for one usable reply meeting all conditions. A count of requests with a quick reply and a count with a fresh reply bound how often both kinds arrived. Even if both counts equal `N`, quick stale replies and late fresh replies could account for every request. Establish coincidence on the same reply or show why the protocol guarantees it. Count each request with at least one qualifying reply once.

**Return to a designated reply.** Two stages test the same designated reply for each of 100 requests. Each stage fails one reply. At least 98 pass both. For 99, check whether they failed the same reply. A log of stage two covering only requests that passed stage one answers a different question. Count failures along that actual route. If exactly the first-stage successes continue and each gets one pass or fail, subtract both failure counts from the original total because the failures are disjoint.

Return to the affected requests to decide a repair. Which answer reached which action? Which arrangement could the next operator change? A count for the old order cannot establish what would happen after reordering if later inputs or responses would change.

Before losing access, ask which revised requirements the next developer must handle. Today's first failure can settle rejection. If that one limit might be relaxed, find out whether the other conditions hold or can still be checked later (C.39.MC:4.4.1). Preserve or recover the candidate and the grounds for changing it. For alternatives excluded before testing or never generated, reopen selection or generation (C.40:4.2). Establish separately who actually resumed the search.

