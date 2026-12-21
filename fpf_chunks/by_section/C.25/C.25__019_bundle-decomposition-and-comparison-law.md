---
chunk_kind: "child"
pattern_id: "C.25"
pattern_title: "Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
section_id: "C.25:18"
section_title: "Bundle Decomposition and Comparison Law"
source_path: "FPF-Spec.md"
output_path: "by_section/C.25/C.25__019_bundle-decomposition-and-comparison-law.md"
commit_sha: "d3212970e4c6348277db705d37a2d7ec3b9ef787"
heading_path:
  - "C.25 — Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
  - "C.25:18 — Bundle Decomposition and Comparison Law"
line_start: 69815
line_end: 69835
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
Identify a published slice as one contributor to the source claim. **What would the summary have to preserve?** Take two realizable cases with the same summary. If the decision differs, keep the distinction or restrict the use. To justify the reduction, show why the decision is determined throughout the proposed range.

For example, compare diagnostic calls that give equivalent usable answers and leave the same repair to do (C.24:4.1). If the repair needs `k` free blocks, a test with peak `h` and retention `d` requires `max(h, d + k)` blocks for the whole route. Assume exact requirements, the same `k` after either test and a fixed pair for each test throughout the family.

**Will a replacement ever need more space?** Compare at the smallest and largest required `k` in the family. Let `F(k)` be the old requirement. The replacement fits within it exactly when its peak is at most `F(k)` and its retention is at most `F(k) − k`. The first limit is tightest at the smallest repair because `F` never decreases. The second is tightest at the largest because `max(h − k, d)` never increases. Gaps between sizes do not matter. With only outer bounds on size, passing at both bounds suffices. Failure at an unreachable size leaves the decision open. With no upper limit, test the peak at the minimum size and compare retention directly. With only upper estimates of the pairs, this compares sufficient reserves. The actual minima may rank differently.

In the example, replacing the eight-block diagnostic by the five-block one saves space for a one-block repair but costs a block for a five-block repair. If every repair needs one to four blocks, the replacement never needs more, even though it retains more. For unrestricted nonnegative sizes, testing zero and a size at least as large as both peaks gives the familiar two conditions. Neither peak nor retention may increase. These comparisons cover space only.

#### C.25:18.3 - Cross-context family comparison
Begin with §18.1 and establish which contributors the receiving comparison needs.

For each semantic correspondence the comparison needs, resolve the two exact `F.17` senses and test the direct `F.9` predicate only when their `<ReferenceScheme, LocalSenseClaim>` projections differ. Cite a Bridge only when it obtains, then state the proposed use separately with its direction, correspondence rule, tolerated loss, and polarity.

Keep observed loss in evidence, use `A.10` for ordinary reliance, and open `B.3` only on its own assurance trigger. None of this changes the Q-Bundle or supplies an automatic penalty.

