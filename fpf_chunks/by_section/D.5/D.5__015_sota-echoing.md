---
chunk_kind: "child"
pattern_id: "D.5"
pattern_title: "Bias Audit and Ethical Assurance"
section_id: "D.5:10"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/D.5/D.5__015_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "D.5 — Bias Audit and Ethical Assurance"
  - "D.5:10 — SoTA-Echoing"
line_start: 117945
line_end: 117954
dependencies:
  - "A.10"
  - "B.3"
  - "C.11.DUA"
  - "C.16"
  - "C.28"
  - "D.1"
  - "D.2"
  - "D.3"
  - "D.4"
  - "D.7"
  - "E.13"
  - "E.5.4"
keywords:
---

### D.5:10 - SoTA-Echoing

For deciding what a fairness result supports, **adapt** C.16’s measurement interpretation and C.28:4.6’s claim-specific identification and estimation conditions. An overall accuracy figure can leave outcomes in a group open (§§2.1, 6). Establish what the comparison supports for the people concerned. For a claim that changing a rule would alter their outcomes, also establish the causal basis (§4). Section :3.1 reuses an adequate audit account and selects further work from the reliance, while a missing required basis leaves the stronger conclusion unsupported. B.3 supplies any assurance relation and D.4 its ethical decision use. Reopen the affected basis when the population, intended use, claimed effect, evidence conditions or binding requirement changes.

For **deciding whose outcomes to compare**, **adapt** Kearns, Neel, Roth and Wu, [*Preventing Fairness Gerrymandering* (2018)](https://proceedings.mlr.press/v80/kearns18a.html), Example 1.1. Passing separate tests on each attribute can conceal a failure on their combination. In §§2–2.1 recover the possible intersection counts before accepting the claim. The criterion and the groups to cover come from the intended use. Reopen when a newly relevant combination was outside the audit. Exhaustive allocation can be expensive. The paper also considers searching for violations over a structured class of groups.

For **outcomes visible only after selection**, **adapt** the two failures distinguished in [Žliobaitė, *Fairness interventions and case shift* (2026)](https://proceedings.mlr.press/v350/zliobaite26a.html). Missing reference outcomes can prevent estimation. Even if a comparison is settled on the selected cases, a change in prevalence can overturn a conclusion about parity in use. In §2.1 bound the missing counts and test sensitivity to the mix of cases separately. The calculation in §6 assumes stable conditional rates. Reopen when access, selection or the intended population changes.

For **comparing proposed replacements**, **adapt** the least favourable completion in [Liu, Molinari and Velez, *Identification and Inference for Algorithmic Frontiers with Selective Labels*, §3.1, equation (19)](https://arxiv.org/abs/2606.14977v2) (2026 preprint). §§2.1 and 6 compare errors on the same finite records. Choosing a different winner for each completion could leave the auditor without a recommendation. Under the assumptions of their Theorem 3.1, including the endpoint margin condition, if the current binary rule is off the fairness and accuracy frontier for every completion, Proposition 3.1 gives one rule that strictly reduces both groups’ expected classification errors without increasing the absolute gap in positive decision rates for any completion. The finite comparison tests the actual candidates. It establishes neither that population result nor an ethical priority. Reopen when the permitted rules, evidence about the missing labels or criterion changes.

