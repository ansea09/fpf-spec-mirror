---
chunk_kind: "child"
pattern_id: "C.25"
pattern_title: "Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
section_id: "C.25:13"
section_title: "Decision Test: Single Characteristic or Bundle?"
source_path: "FPF-Spec.md"
output_path: "by_section/C.25/C.25__014_decision-test-single-characteristic-or-bundle.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "C.25 — Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
  - "C.25:13 — Decision Test: Single Characteristic or Bundle?"
line_start: 69654
line_end: 69669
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

### C.25:13 - Decision Test: Single Characteristic or Bundle?

For the intended use, hold the proposed reading fixed and vary an admissible condition. Could it change the decision? A different use may require different contributors.

#### C.25:13.1 - Use one `U.Characteristic` when

One measurable aspect on one scale carries the conclusion for the fixed bearer, scope and conditions. No separate certification, mechanism or other check enters that conclusion. For example, a latency percentile can settle the specified response-time question for a fixed window.

#### C.25:13.2 - Use a `Q-Bundle` when

A second measure, a scope to verify, a required mechanism, a status or a qualification window can independently change the conclusion. State how. A score that hides which component failed may be inadequate for deciding a repair.

#### C.25:13.3 - Borderline cases

A narrow uptime commitment and a broader claim including failover can concern the same service. The uptime figure settles only the first. Conversely, a proved relation can make one measure sufficient for a particular decision. Recheck that reduction when the use changes (§18.2).

