---
chunk_kind: "child"
pattern_id: "C.28"
pattern_title: "CausalUse-CAL: Causal-Use Questions, Identification, and Realizability"
section_id: "C.28:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.28/C.28__013_sota-echoing.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.28 — CausalUse-CAL: Causal-Use Questions, Identification, and Realizability"
  - "C.28:11 — SoTA-Echoing"
line_start: 77919
line_end: 77932
dependencies:
  - "A.10"
  - "A.15"
  - "A.2.4"
  - "A.3.2"
  - "A.6"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.19"
  - "C.24"
  - "C.26"
  - "C.27"
  - "D.5"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
  - "CausalUseSupportResult"
  - "Pearl Causal Hierarchy"
  - "Structural Causal Model"
  - "association"
  - "causal diagram"
  - "causal estimand"
  - "causal fairness"
  - "causal support components"
  - "causal-RL evaluation"
  - "causal-use question"
  - "causality ladder"
  - "counterfactual"
  - "counterfactual sampling realizability"
  - "identification"
  - "intervention"
  - "natural choice"
  - "off-policy causal evaluation"
  - "target trial"
---

### C.28:11 - SoTA-Echoing

**Which question does the available model answer?** In §5.2, applying §4.4 to the observed alarm distribution gives `P(H=1 | S=0)=0.1`, while replacing the alarm mechanism gives `P(H=1 | do(S=0))=0.5` under the stipulated no-feedback model. Reusing the observational answer is cheaper but answers the wrong question when the user proposes to set the output. Mechanism replacement, as explained in [Pearl, Glymour and Jewell's corrected primer, p.55](https://bayes.cs.ucla.edu/PRIMER/mueller-edits-questions-pearl-etal-2016-primer-errata-pages-august2019.pdf), supplies the operation used in the second derivation.

Use the observation directly when it suffices. To derive an intervention result from a model, change how the selected output is produced and trace what now depends on it (C.28.MR). If the alarm starts cooling, this includes the later load.

**What supports a counterfactual-fairness conclusion?** The analysis by [Ma, Melnychuk, Frauen and Feuerriegel, 2026](https://proceedings.mlr.press/v323/ma26a.html) identifies two failures in counterfactual-fairness baselines: missing counterfactual-identifiability assumptions and inconsistent counterfactual estimation. Their analysis uses identification up to a measure-preserving indeterminacy and a compatible consistency condition. More of the same data does not generally supply either missing condition.

For disparity alone, stop at association. For the stronger guarantee :4.6 requires identification and, if estimating, consistency before D.5. Preserve the remedy's assumptions and scope. Reopen on changes to premises, estimator or fairness question.

**Can we use the ordinary choice?** [Stensrud, Laurendeau and Sarvet, Lemma 1](https://arxiv.org/pdf/2203.03020#page=9) recover a binary action mean within an ordinary choice group by removing the contribution of the other group. [Laurendeau, Sarvet and Stensrud](https://arxiv.org/abs/2404.11510) study what bounds on effects permit in choosing a regime. For the population contrast in :4.10.1 we sum before dividing, so even an empty group needs no conditional mean. For more actions :4.10.2 allocates the residual by the two rules' differences. This can spare collecting a full table, but does not supply missing intervention means or access to a proposal.

**How much interface is useful?** In :0.4 a short report preserves the question, grounds and limits. For several recipients, identifying shared components (:4.0–:4.2) can save repeated extraction of a proof, estimate or sampling construction. Reuse an adequate existing result. Revisit the form if it obscures a distinction or demands unused information.

