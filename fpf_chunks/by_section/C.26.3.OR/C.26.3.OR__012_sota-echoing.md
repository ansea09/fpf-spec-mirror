---
chunk_kind: "child"
pattern_id: "C.26.3.OR"
pattern_title: "Choose Observations and Responses within a Shared Reserve"
section_id: "C.26.3.OR:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.26.3.OR/C.26.3.OR__012_sota-echoing.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.26.3.OR — Choose Observations and Responses within a Shared Reserve"
  - "C.26.3.OR:11 — SoTA-Echoing"
line_start: 75703
line_end: 75712
dependencies:
  - "C.26.3"
  - "C.27.RTA"
  - "C.32.LCA"
  - "C.39"
  - "C.44"
keywords:
---

### C.26.3.OR:11 - SoTA-Echoing

**How much must we learn?** Adopt the stopping test in [Javdani and colleagues, equation (2)](https://proceedings.mlr.press/v33/javdani14.pdf#page=3): the remaining possibilities must fit in a region where one decision works. Identifying the true situation can cost unnecessary tests. Their objective minimises the expected number of tests with given, possibly overlapping regions. In §§4.2–3 adapt the test to a hard limit shared with the response. Recompute the regions at each expense. The spending limit lets us reject many sets at once, but the search can still be expensive. With separate budgets and a credible distribution, compare the adaptive policies on their own objective.

**Which observations belong in the design?** Adopt the dependence of later choices on what we decide to observe in [Vayanos, Georghiou and Yu, §3.2](https://arxiv.org/pdf/2004.08490#page=9). We use their restriction to decisions on available evidence, not an assumption that we can respond separately to each eventual outcome. [Konsta, Lluch Lafuente and Matheja](https://arxiv.org/abs/2405.10768) design observation capabilities under a budget for a target on expected reward. Reject an expectation alone for a guarantee on every course. Sections 4.4–4.4.1 derive a finite alternative for a single decision with memory. Work back from each usable time and response to the courses it must be distinguished from. This permits different stopping times without listing every rule for stopping. Return to §4.7 if earlier action changes later evidence. The finite calculation gives no decision procedure for an unbounded process.

**Could the person with the information send the right message?** Adapt [Nayyar, Mahajan and Teneketzis on prescriptions](https://cim.mcgill.ca/~adityam/projects/info-structures/journal/partial-sharing.pdf#page=1) to §§4.5–6. Agree in advance on instructions each participant can follow locally. A central observer able to read every report can otherwise suggest impossible instructions. Where exchanging all reports is affordable and allowed, compare that simpler arrangement first. Here the test concerns every permitted outcome, rather than an expected cost in the stochastic control model.

Adopt the possibility of [informative silence in remote estimation](https://arxiv.org/pdf/1205.6018#page=3). In [Nayyar and colleagues, equation (2)](https://arxiv.org/pdf/1205.6018#page=5) the receiver can tell that no transmission took place. This need not reveal why. In §4.6 we also allow the receiver to miss a transmission. Use only what the absence of a call rules out. In §4.6 the observer also has work to do. Checking the message and local action as a pair can spare a call just when the work needs the entire reserve (§5.4). A policy for estimation alone need not preserve that option. Reconsider the agreement when delivery, the sender's other work or what the recipient knows changes.

