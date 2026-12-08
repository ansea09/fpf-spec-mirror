---
chunk_kind: "child"
pattern_id: "G.12"
pattern_title: "DHC Dashboards (Discipline-Health Time Series and Views)"
section_id: "G.12:11"
section_title: "Worked Micro-examples"
source_path: "FPF-Spec.md"
output_path: "by_section/G.12/G.12__013_worked-micro-examples.md"
commit_sha: "4d41bbdc142b072a3c0d57bd3ada09f3f6e63333"
heading_path:
  - "G.12 — DHC Dashboards (Discipline-Health Time Series and Views)"
  - "G.12:11 — Worked Micro-examples"
line_start: 142749
line_end: 142754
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

**Decision-making dashboard.** Can a dashboard showing 60% adoption among respondents settle whether at least half of all eligible units adopted the practice? The portfolio owner needs a conclusion about the eligible population. Recover how many units replied, how many were eligible and which period the row covers. The local view identifies the result for `PracticeAdoptionRate` separately from its `ReproducibilityRate`, `FormalRecognitionStatus`, `AlignmentDensity`, `TraditionShareEntropy` and `TraditionShareConcentration` results. Use an established C.21 result for that population. When deriving the verdict from incomplete counts, first establish that at least one assignment of statuses fits the population and the evidence used. If the records are jointly inconsistent, report that conflict. If feasibility is unresolved, say what the records still establish. For a nonempty set of admissible counts, if every count reaches the threshold, it is met. If every count falls short, it is missed. Two admissible counts on opposite sides leave the answer open. If only an outer bound crosses the threshold, report the limit of that calculation. A tighter calculation with the existing observations may settle the question. For example, suppose ten of twenty eligible units reply, six reporting adoption and four reporting non-adoption. Taking these reports as accurate, any total from six to sixteen adopters fits them. Four or more adopters among the ten nonrespondents would bring the total to at least ten. If separate records confirm adoption by four distinct nonrespondents in the same period, the half-population threshold is met even though the exact total remains open. Entropy and HHI occupy separate rows with their directions visible. A portfolio panel preserves the G.5 selected set. No audience publication is claimed.

**Evolutionary architecture dashboard.** A research lead asks whether a larger fraction of reproduction attempts succeeded this quarter than last quarter. Last month a dashboard showed six confirmed reproductions in ten named attempts. This month it shows eight in ten. The result references date all ten attempts to last quarter. New evidence confirmed two more of those **same ten attempts**, so the lead can revise last quarter's confirmed fraction from 6/10 to 8/10. For the requested comparison, use this quarter's attempts with the same inclusion and confirmation rules. A `DHCSeries` episteme can order the resulting reproducibility and DisruptionBalance values over their declared windows. Preserve transfer events as separate telemetry. E.24.PUB can make the selected series edition available on the dashboard.

