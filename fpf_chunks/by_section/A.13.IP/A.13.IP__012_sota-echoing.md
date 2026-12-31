---
chunk_kind: "child"
pattern_id: "A.13.IP"
pattern_title: "Infer an Agent’s Policy or Aim from Its Actions"
section_id: "A.13.IP:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.13.IP/A.13.IP__012_sota-echoing.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "A.13.IP — Infer an Agent’s Policy or Aim from Its Actions"
  - "A.13.IP:11 — SoTA-Echoing"
line_start: 33671
line_end: 33678
dependencies:
  - "A.13"
  - "A.6.CO"
  - "A.6.CO.RE"
  - "C.16.IR"
  - "C.28.CM"
  - "C.40"
keywords:
  - "Promise Theory"
  - "inverse planning"
  - "inverse reinforcement learning"
  - "revealed preference"
  - "reward identification"
---

### A.13.IP:11 - SoTA-Echoing

[Burgess, *Quantitative Promise Theory*, §§I and III.M–O](https://arxiv.org/html/2606.08552v1) asks what one can infer in the absence of a declared promise. We use the question without treating a fitted pattern of behaviour as evidence of a declaration. [Baker, Saxe and Tenenbaum, Fig. 1b and (1)](https://web.mit.edu/9.s915/www/classes/cognition2009.pdf#page=5) work back from actions to possible goals under probabilistic planning in a given environment. If the agent’s understanding of that environment is uncertain, it too needs grounds.

[Jabbari et al., known constraints](https://proceedings.neurips.cc/paper/2016/file/ca8155f4d27f205953f9d3d7974bdd70-Paper.pdf#page=8), use inequalities from optimal choices to constrain a linear objective. Section 4.3 needs the comparisons, not their assumptions for bounding prediction mistakes. [Ng, Harada and Russell, Theorem 1](https://people.eecs.berkeley.edu/~pabbeel/cs287-fa09/readings/NgHaradaRussell-shaping-ICML1999.pdf) give the potential transformation used here with the sign of the potential reversed. [Xi-Ren Cao and Xianping Guo](https://doi.org/10.1109/TAC.2007.894520) show how observed rewards can inform choices when the agent cannot see the whole situation. Hence the check on information in §4.3.

[Cao, Cohen and Szpruch, Theorems 1–2](https://arxiv.org/pdf/2106.03498#page=6) show how even a full policy can leave rewards undetermined and under what conditions two settings identify a common reward up to a constant in an entropy-regularised model. [Skalse and Abate](https://arxiv.org/abs/2411.15951) examine what survives an incorrect account of how rewards affect behaviour. A good fit alone does not justify that account.

