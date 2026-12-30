---
chunk_kind: "child"
pattern_id: "C.25"
pattern_title: "Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
section_id: "C.25:18"
section_title: "Bundle Decomposition and Comparison Law"
source_path: "FPF-Spec.md"
output_path: "by_section/C.25/C.25__019_bundle-decomposition-and-comparison-law.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.25 — Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
  - "C.25:18 — Bundle Decomposition and Comparison Law"
line_start: 73905
line_end: 73925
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

### C.25:18 - Bundle Decomposition and Comparison Law

#### C.25:18.1 - Local decomposition rule
Align each measure with the corresponding measure, each scope with its scope, and likewise mechanisms, statuses, windows and evidence. Check the relation between them. A mechanism on one side cannot stand in for measured performance on the other.

#### C.25:18.2 - Narrow slice versus whole family
Identify a published slice as one contributor to the source claim. **What must readers still be able to tell from the summary?** Trace how the summary was made. Look for two possible cases giving the same summary. If it pools test results, try moving a failure from one reply to another without changing the totals (§5). For other summaries, vary a feature the calculation omits or change several contributions so their effects cancel. Check that both cases can occur and still give the same summary. If the answer or required justification differs, keep the distinction or restrict the use. Show how to obtain the required result from the summary throughout the proposed range (§13).

**Can one service replace another across different continuations?** Compare services supplying the same usable result, followed by the same work requiring `k` free units of an interchangeable resource. Each service needs `h` units at its peak, then keeps `d` of them through the remaining work, with `0 ≤ d ≤ h`. With sequential use and these as the only limits, the requirement is `max(h, d + k)` (C.24 §4.1). Assume exact requirements and a fixed pair for each service throughout the family.

**Will a replacement ever need more space?** Compare at the smallest and largest required `k` in the family. Let `F(k)` be the old requirement. The replacement fits within it exactly when its peak is at most `F(k)` and its retention is at most `F(k) − k`. The first limit is tightest at the smallest continuation requirement because `F` never decreases. The second is tightest at the largest because `max(h − k, d)` never increases. Gaps between sizes do not matter. At an omitted finite endpoint that allowed sizes approach arbitrarily closely, use the limiting value. Both limits are continuous and allow equality. With only outer bounds on size, passing at both bounds suffices. Failure at a loose outer bound alone leaves the decision open. Check whether the family reaches or approaches sizes where the replacement fails. With no upper limit, test the peak at the lower endpoint, taking the limit if needed, and compare retention directly. If all nonnegative sizes are allowed, neither peak nor retention may increase. At zero only the peak matters and beyond both peaks the difference in requirements equals the difference in retention. With only upper estimates of the pairs, this compares sufficient reserves. The actual minima may rank differently.

For an application where peak and retention move in opposite directions, see [§5](https://fpf.tools/C.25:5).

#### C.25:18.3 - Cross-context family comparison
Begin with §18.1 and establish which contributors the receiving comparison needs.

For each semantic correspondence the comparison needs, resolve the two exact `F.17` senses and test the direct `F.9` predicate only when their `<ReferenceScheme, LocalSenseClaim>` projections differ. Cite a Bridge only when it obtains, then state the proposed use separately with its direction, correspondence rule, tolerated loss, and polarity.

Keep observed loss in evidence, use `A.10` for ordinary reliance, and open `B.3` only on its own assurance trigger. None of this changes the Q-Bundle or supplies an automatic penalty.

