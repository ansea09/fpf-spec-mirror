---
chunk_kind: "child"
pattern_id: "C.32.MWA.RL"
pattern_title: "Choose Which Changes to Release Together"
section_id: "C.32.MWA.RL:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.MWA.RL/C.32.MWA.RL__012_sota-echoing.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.32.MWA.RL — Choose Which Changes to Release Together"
  - "C.32.MWA.RL:11 — SoTA-Echoing"
line_start: 91410
line_end: 91415
dependencies:
  - "A.3.1.MI"
  - "C.31.IA"
  - "C.32.MWA"
keywords:
---

### C.32.MWA.RL:11 - SoTA-Echoing

* [Sangwan and colleagues on release planning](https://www.sei.cmu.edu/library/optimization-of-software-release-planning-considering-architectural-dependencies-cost-and-value/) connect early value with architectural dependencies and later rework. For a practice, §4.1 follows the change beyond implementation to the conditions for using it. [DORA on small batches](https://dora.dev/capabilities/working-in-small-batches/) gives a reason to seek early feedback. Deployment can precede exposure to users. If a smaller trial would give the same timely feedback, compare it with wider release. Would the extra users gain enough before the next release to warrant moving them twice? Reopen the comparison if the trial leaves the main uncertainty about their work unresolved (§§4.1–3, 5.1).
* [Casanova Pietroboni and colleagues](https://doi.org/10.3390/math14183305) (§§3.2.4, 4.5) compare plans at different confidence levels. Even nested sets of requirements can reverse the order of two changes. They rule out such reversals. In §4.3 keep the earlier order where it is binding. An open choice may benefit from a change of order after new information. Comparing whole instructions costs more than pricing each continuation separately. Do it when decisions taken before the information arrives could conflict (§5.1).
* [Haynes, Eckley and Fearnhead](https://arxiv.org/abs/1412.3617) find optimal segmentations over a range of penalties by looking for changes of optimum. Section 4.4 uses the common mathematical structure: consecutive groups, costs that add and a price per group. Here readiness, first use and support determine which runs are possible and what they cost. Check the conditions for replacing a prefix before using this calculation. Keeping a separate cost per achievable count takes extra work. That extra work also lets us explain the cost of a compulsory number of releases, even one that never wins on price, and preserve ties (§5.2). If a new promise changes which runs can follow one another, recheck the calculation.

