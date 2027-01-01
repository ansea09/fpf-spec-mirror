---
chunk_kind: "child"
pattern_id: "G.12"
pattern_title: "DHC Dashboards (Discipline-Health Time Series and Views)"
section_id: "G.12:11"
section_title: "Worked Micro-examples"
source_path: "FPF-Spec.md"
output_path: "by_section/G.12/G.12__013_worked-micro-examples.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.12 — DHC Dashboards (Discipline-Health Time Series and Views)"
  - "G.12:11 — Worked Micro-examples"
line_start: 163169
line_end: 163174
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

**Decision-making dashboard.** Can a dashboard showing 60% adoption among respondents settle whether at least half of all eligible units adopted the practice? The portfolio owner needs a conclusion about the eligible population. Recover how many units replied, how many were eligible and which period the row covers. Use a sufficient C.21 result for the whole population if available. Otherwise check what follows from the respondents’ result (§4.2, Stage B). Suppose ten of twenty eligible units reply, six reporting adoption and four reporting non-adoption. If the reports are accurate and there are no other constraints, any total from six to sixteen adopters fits them. Consider two possible findings about the ten nonrespondents. In one case, seven are confirmed non-adopters. At most three more can qualify, leaving at most nine adopters overall. In the other case, look for records of adoption. If separate records confirm adoption by four distinct nonrespondents in the same period, the half-population threshold is met even though the exact total remains open.

**Which event places a confirmation in a quarter?** Did a greater share of tested claims replicate this quarter? C.21 counts distinct claims under its stated protocol. Two teams testing one claim can add two attempts but only one claim to the denominator. Six of last quarter’s ten claims were confirmed. Confirmations arrive for two distinct claims among the remaining four. Which date does the protocol use, the replication or receipt of its report? Count each newly qualifying claim once in the appropriate window. If both qualify within the original window, update that cohort’s result to 8/10. If both first qualify later, retain 6/10 for the original window. If the protocol also tracks cumulative confirmations for those same ten claims, report 8/10 for that cohort at the later cutoff, assuming the other results stand. To compare quarters, identify this quarter’s claims and give both cohorts comparable time for confirmation under the same rules. For a question about success per attempt, count attempts under a separate measure. The series orders results by their declared windows. E.24.PUB governs making it available.

