---
chunk_kind: "child"
pattern_id: "C.25"
pattern_title: "Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
section_id: "C.25:14"
section_title: "Slot Interaction Law"
source_path: "FPF-Spec.md"
output_path: "by_section/C.25/C.25__015_slot-interaction-law.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.25 — Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
  - "C.25:14 — Slot Interaction Law"
line_start: 74913
line_end: 74932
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

### C.25:14 - Slot Interaction Law

Ask which contributors can vary independently and what relates them in this use.

#### C.25:14.1 - Scope and measure remain orthogonal

`ClaimScope` answers **where** or **under what contextual slice** the quality claim holds; `WorkScope` answers where the capability's deliverability claim may be evaluated. `Measures[CHR]` answer **how** a measurable aspect behaves. A broader scope is not a larger measurement value; a narrower scope is not a penalty value. Scope is governed by set inclusion and coverage, not by scalar order.

#### C.25:14.2 - Mechanism and status are gating slots

Check the governing rule or promise for any mechanism or status it requires separately from measured performance. A passing reading can leave such a prerequisite open, as with required redundancy for resilience or certification for publication.

#### C.25:14.3 - Declare windows that affect the claim

Retain any observation period, rolling window, maintenance interval, disruption horizon or recovery time that can change the verdict. For an early warning, [work back from when an intervention could still help](https://fpf.tools/C.27.RTA:4.4.1). If even the quickest warning could arrive too late, what protection could be in place before the loss? When a longer window shows excessive loss, test a recent interval for continuing loss. Could one earlier burst account for both readings? Check the timing and volume of relevant work. Test the original objective over its own interval.

#### C.25:14.4 - Report-only summary proxies

A publisher may compute a report-only summary proxy, such as a compact quality summary value. Identify the source quality-claim episteme or exact `ClaimAddress`, and state which Q-Bundle slots the proxy summarizes and omits. The proxy is a separate Characteristic or claim under its direct pattern; it does not replace that source in a norm, gate, comparison, endpoint classification or cross-context use.

