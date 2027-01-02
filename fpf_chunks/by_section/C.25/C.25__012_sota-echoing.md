---
chunk_kind: "child"
pattern_id: "C.25"
pattern_title: "Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
section_id: "C.25:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.25/C.25__012_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.25 — Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
  - "C.25:11 — SoTA-Echoing"
line_start: 74848
line_end: 74868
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

### C.25:11 - SoTA-Echoing

Which properties must we keep distinct when deciding whether the quality has been achieved?

| Current problem-solving line | What it solves well | Remaining limit or effort cost | C.25 disposition |
| --- | --- | --- | --- |
| [ISO/IEC 25010:2023 product quality model](https://www.iso.org/standard/78176.html) | The ICT product taxonomy can suggest an overlooked characteristic. | A category leaves the local bearer, operating conditions and success rule open. | Use it for that search. Test proposed contributors by §4.1 before keeping them. |
| [Google SRE Workbook, Implementing SLOs](https://sre.google/workbook/implementing-slos/) and [Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) | Separate the service outcome from the observations available. A short window alongside a longer one can distinguish continuing loss from a past burst. | At low volume a single failure can dominate. Timely warning and achievement over the agreed period answer different questions. | Adopt the distinction in §§4.4 and 14.3. Revisit coverage if failures can escape observation or traffic changes. |
| [GitLab, Engineering Error Budgets](https://handbook.gitlab.com/handbook/engineering/error-budgets/), availability calculation | The formula pools satisfactory Apdex observations and error-free operations over the sum of the two totals. | This can track the chosen budget. For a promise about both properties on one operation we also need to know how the two populations correspond. | Keep the pooled measure for its own objective. For a joint promise, derive what the totals can settle before paying for more detail (§§4.4, 5 and 19.3). |
| [NIST SP 800-160 Vol. 2 Rev. 1](https://doi.org/10.6028/NIST.SP.800-160v2r1), cyber resilience | Separates the outcomes sought from the techniques used. | The presence of a technique can leave recovery under a particular disruption untested. | Adapt that separation in §§4.3 and 15.2. Keep a mechanism as a condition when the promise requires it. |
| [OMG SACM 2.3](https://www.omg.org/spec/SACM/2.3) | Distinguishes claims, arguments and evidence for interchange. | Their separation leaves the rule for joint success open. | Keep the distinction in §4.3. Use A.10 or B.3 for reliance or assurance when needed. |

**What we derive here.** Identify the unit on which the properties have to coincide. For a given summary, vary the overlap it leaves open. Make any required checks. For extra work, weigh what it can add to the answer or its grounds against its cost (C.11.DUA §4.2).

**Defeating and reopen conditions.** Prefer a direct domain pattern when it already supplies a clearer composite-quality identity, aggregation law, and practitioner route. Reopen C.25 when:

- a useful quality claim cannot be stated through the available typed contributors without inventing filler;
- a non-conjunctive trade-off or dependency cannot be named under its direct pattern;
- the record costs more than the receiving decision warrants; or
- a proxy repeatedly becomes the decision object despite the source claims remaining load-bearing.

