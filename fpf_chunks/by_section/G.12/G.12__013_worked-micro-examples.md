---
chunk_kind: "child"
pattern_id: "G.12"
pattern_title: "DHC Dashboards (Discipline-Health Time Series and Views)"
section_id: "G.12:11"
section_title: "Worked Micro-examples"
source_path: "FPF-Spec.md"
output_path: "by_section/G.12/G.12__013_worked-micro-examples.md"
commit_sha: "4f2ece17f0a03994781037126715cf2840540941"
heading_path:
  - "G.12 — DHC Dashboards (Discipline-Health Time Series and Views)"
  - "G.12:11 — Worked Micro-examples"
line_start: 147339
line_end: 147344
dependencies:
  - "A.19"
  - "A.2.6"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.2.1"
  - "C.21"
  - "C.29"
  - "E.10"
  - "E.24.PUB"
  - "E.5.2"
  - "F.17"
  - "F.18"
  - "F.9"
  - "G.0"
  - "G.10"
  - "G.11"
  - "G.2"
  - "G.5"
  - "G.6"
  - "G.7"
  - "G.8"
  - "G.Core"
keywords:
  - "DHC"
  - "DHCReplayBasis"
  - "DHCSeries"
  - "coordinate results"
  - "dashboard"
  - "discipline health"
  - "optional publication"
  - "selective refresh"
  - "time series"
  - "views"
---

### G.12:11 — Worked Micro-examples

**Decision-making dashboard.** Can a dashboard showing 60% adoption among respondents settle whether at least half of all eligible units adopted the practice? The portfolio owner needs a conclusion about the eligible population. Recover how many units replied, how many were eligible and which period the row covers. Use an established C.21 result for that population. When deriving the verdict from incomplete counts, first establish that at least one assignment of statuses fits the population and the evidence used. If the records are jointly inconsistent, report that conflict. If feasibility is unresolved, say what the records still establish. For a nonempty set of admissible counts, if every count reaches the threshold, it is met. If every count falls short, it is missed. Two admissible counts on opposite sides leave the answer open. If only an outer bound crosses the threshold, report the limit of that calculation. A tighter calculation with the existing observations may settle the question. For example, suppose ten of twenty eligible units reply, six reporting adoption and four reporting non-adoption. Taking these reports as accurate, any total from six to sixteen adopters fits them. Four or more adopters among the ten nonrespondents would bring the total to at least ten. If separate records confirm adoption by four distinct nonrespondents in the same period, the half-population threshold is met even though the exact total remains open.

**Evolutionary architecture dashboard.** Did a greater share of tested claims replicate this quarter? C.21 counts distinct claims under its stated protocol. Two teams testing one claim can add two attempts but only one claim to the denominator. Six of last quarter’s ten claims were confirmed. Confirmations arrive for two distinct claims among the remaining four. If both qualify within the original window, update that cohort’s result to 8/10. If both fall outside it, retain 6/10 for that window and report 8/10 at the later cutoff. To compare quarters, identify this quarter’s claims and give both cohorts comparable time for confirmation under the same rules. For a question about success per attempt, count attempts under a separate measure. The series orders results by their declared windows. E.24.PUB governs making it available.

