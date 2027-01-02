---
chunk_kind: "child"
pattern_id: "A.9"
pattern_title: "Choose and Check an Aggregation Law for the Intended Result"
section_id: "A.9:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.9/A.9__006_archetypal-grounding.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.9 — Choose and Check an Aggregation Law for the Intended Result"
  - "A.9:5 — Archetypal Grounding"
line_start: 32049
line_end: 32067
dependencies:
  - "A.19.CN"
  - "A.19.ULSAM"
  - "B.1"
  - "B.2"
  - "C.29"
keywords:
  - "aggregation law"
  - "bounds"
  - "cross-scale consistency"
  - "dependency model"
  - "intended result"
  - "ordered composition"
  - "singleton identity"
---

### A.9:5 - Archetypal Grounding

These six cases are constructed model checks, not empirical performance reports. Read each row from the intended result through its model to the warranted answer.

| Intended result and stated model | Selected law, result and limit |
|---|---|
| Total of disjoint exact resource contributions 2 and 3 on one additive quantity scale | Addition gives `2 + 3 = 5` under B.1.6. No weakest-part cap applies to this total; exceeding either part creates no new whole. |
| Probability that both independent components succeed, with probabilities .9 and .8 | The joint-success model selects multiplication: `.9 × .8 = .72`. A minimum would not calculate that probability. |
| Probability that at least one of those same independent components succeeds | The alternative-success model selects `1 - (1-.9)(1-.8) = .98`. Identical marginals and unchanged components support a different law because the intended event changed. |
| Apply `f(x)=x+1` first and then `g(x)=2x` on the reals | `g(f(x))=2x+2` differs from `f(g(x))=2x+1`. Keep the order; no Characteristic or measurement Scale is required for this function-composition claim. |
| Reorder or repartition disjoint exact additive resource contributions | Exact addition permits the stated reorder and regrouping. That argument establishes neither arbitrary floating-point regrouping nor independence of repeated-source evidence. Check the numerical and source conditions when they matter. |
| Independence is no longer warranted. The decision requires a joint success probability of at least .70, with success probabilities .9 and .8 over the same trials. | The two failure probabilities are .1 and .2. The probability of either failure is at most their sum, .3, so both succeed with probability at least .70. Accept that threshold. Joint success is at most .8, so a threshold of .85 would fail. The earlier .72 and .98 calculations for joint and alternative success lose their independence premise. |

A data logger records a pair exactly when both probe reports arrive in the sampling window. An indicator lights exactly when at least one arrives. For independent arrivals the first two reliability calculations give the chances of a record and a light on the same trial.

For the additive construction, the singleton base case returns 2 from the one-element input `[2]`. It does not claim `2 + 2 = 2`. Nor does writing the same observation twice create two independent observations.

In the reliability case without an independence assumption, if the failures are disjoint, joint success is .70. If the .1 failures are all among the .2 failures, it is .80. Both arrangements have the stated marginals. A threshold of .75 therefore remains undecided from those marginals alone. The subject is the same assembly throughout.

