---
chunk_kind: "child"
pattern_id: "C.40.LG"
pattern_title: "Establish What Learning Would Add"
section_id: "C.40.LG:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.40.LG/C.40.LG__012_sota-echoing.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.40.LG — Establish What Learning Would Add"
  - "C.40.LG:11 — SoTA-Echoing"
line_start: 108822
line_end: 108831
dependencies:
  - "C.40"
  - "C.40.JD"
keywords:
---

### C.40.LG:11 - SoTA-Echoing

**What can be supplied?** [Kerschke et al., *Automated Algorithm Selection*](https://arxiv.org/abs/1811.11597) consider selecting an algorithm for the instance at hand. Give a supplied selector that advantage over a single fixed design. [Kuş et al., *Frugal Algorithm Selection*](https://arxiv.org/abs/2405.11059) address the cost of running candidates to obtain training data. In §4.2 adapt their use of uncertainty and increasing time limits to decide where to spend preparation effort. Count the cost of training as well as the cost of choosing on a particular order. A guarantee for every allowed order needs its own argument.

**What did the performer infer?** [Wang et al., §2](https://arxiv.org/pdf/1611.05763#page=3) show how recurrent activity can support adaptation with fixed weights. [Pan et al.](https://arxiv.org/abs/2305.09731) separate recognising a task from acquiring an unfamiliar mapping in context. [Xiaolei Wang et al.](https://proceedings.iclr.cc/paper_files/paper/2025/hash/83d349b6eb8125588b5f091e2d47525c-Abstract-Conference.html) report competition between them during pre-training. Before attributing a gain to either one, derive what their combination could explain and check the available evidence for those effects (§4.3). For claims of transfer, [de Wynter](https://arxiv.org/abs/2509.10414) examines the effects of prior knowledge and how tasks are presented. Use those distinctions to design the comparison in §4.3. Evidence about a particular model and task does not identify how a new performer succeeded.

**When can testing stop?** Adapt [Javdani et al., equation 2](https://proceedings.mlr.press/v33/javdani14.pdf#page=3): one decision must cover the remaining possibilities. Use their stopping condition. Their objective is expected test cost. [MMP.16 §4.5.1](https://fpf.tools/MMP.16:4.5.1) asks for the smallest number of tests sufficient in the worst case. Here the decision can be a rule for later designs. A destructive trial also changes what can be built. [Abel et al.](https://proceedings.mlr.press/v108/abel20a.html) connect available options and abstractions of state for near-optimal behaviour. Keep the joint choice of operations and distinctions. Preserving one sufficient continuation can require less than preserving near-optimal value.

Reopen the comparison when the work, rights to prior experience, cost of preparation, available feedback or means of retaining what was learnt change.

