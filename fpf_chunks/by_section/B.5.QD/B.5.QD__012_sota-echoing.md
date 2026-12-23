---
chunk_kind: "child"
pattern_id: "B.5.QD"
pattern_title: "Develop a Question from a Result or Construction"
section_id: "B.5.QD:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/B.5.QD/B.5.QD__012_sota-echoing.md"
commit_sha: "760d0c01aff92ffc95d8926d197f55f120b5b4d2"
heading_path:
  - "B.5.QD — Develop a Question from a Result or Construction"
  - "B.5.QD:11 — SoTA-Echoing"
line_start: 52828
line_end: 52849
dependencies:
  - "B.5.MPC"
  - "B.5.RA"
  - "B.5.RR"
  - "C.11.DUA"
  - "C.39"
  - "C.40"
  - "E.10.INT"
keywords:
---

### B.5.QD:11 - SoTA-Echoing

For §4.2.2 **adapt** [Angluin’s repair of an inconsistent observation table in L*, pp. 93–95](https://neurart.tmit.bme.hu/sites/default/files/learningRegSetsFromQueriesAndCounterExamples.pdf#page=8). When two histories give identical rows but appending the same symbol gives different rows, put that symbol before the test that distinguishes them. This constructs a question without naming a hidden state. [Littman, Sutton and Singh’s predictive representations of state](https://papers.neurips.cc/paper/1983-predictive-representations-of-state.pdf) use predictions of observations under actions. For uncertain responses the predicted probabilities can differ while individual observations agree. Neither a reliable answer to every query nor a complete model is generally available in field inquiry.

For developing a question after a failed proof or conjecture, **adapt** Lakatos's proof-analysis method in *Proofs and Refutations (I)* (1963), §3 and the beginning of §4. Distinguishing a counterexample to a lemma from one to the main conjecture preserves recoverable reasoning; asking for the missing construction improves on protecting the claim by convenient restrictions alone. Sections :4.1–:4.3 and :5.1 use that contribution.

The historical dialogue supplies a method of criticism and question change; the resulting mathematical claims need their arguments. Reopen the choice when a different failure prevents recovery of the consequential dependency. [Original article](https://pi.math.cornell.edu/~mann/classes/chicago/Lakatos.pdf).

For obtaining questions from either an unfinished proof or available constructions, **adapt** the distinction between goal-directed lemma discovery and bottom-up theory exploration in Zhang and Tan's *Automated Conjecturing and Theorem Finding: A Survey* (2026), §§3 and 5. The two approaches support different entries in :4.2. The surveyed filters for false, redundant or uninteresting conjectures help theorem search; using those filters as a general question filter would discard a useful counterexample.

Section :4.3 instead evaluates the question's contribution separately from a proposed answer's truth. Syntactic complexity and proof-related scores remain local heuristics. Reopen when a stronger generation method offers more useful questions at comparable effort for the receiving practice. [Survey](https://jcst.ict.ac.cn/cn/article/pdf/preview/10.1007/s11390-026-6040-0.pdf).

For deriving an inquiry from competing substitution rules, **adapt** [Dyer and Richerby, *An Effective Dichotomy for the Counting Constraint Satisfaction Problem*, Lemma 1](https://algorithms.leeds.ac.uk/wp-content/uploads/sites/117/2017/09/DR-2013.pdf#page=6) and [Damásdi et al., *On Covering Numbers, Young Diagrams, and the Local Dimension of Posets*, §4](https://page.math.tu-berlin.de/~felsner/Paper/loc-bip.pdf#page=15). Apply the first result on rectangular relations to methods paired with tasks by equality of labels. The sets of tasks served by any two methods are identical or disjoint. The second source describes nested sets in difference graphs. Ranking by a single score with a threshold for each task gives just such sets. Section :4.2 uses these consequences to find a case worth investigating. How well a method serves a task calls for evidence from the work itself. Reconsider both rules when the answer depends on who performs the work or on which adaptations are allowed.

For a successful computation **adopt** the all-prefix-sums operation in [Blelloch (1993), §1.1](https://www.cs.cmu.edu/afs/cs/academic/class/15750-s11/www/handouts/PrefixSumBlelloch.pdf). Keeping intermediate results opens other questions. Associativity alone does not supply subtraction. Reconsider §5.3 with different arithmetic, operators or workloads. The parallel implementations are separate methods.

**Extend** the [AtCoder range-sum argument](https://atcoder.jp/contests/abc238/editorial/3370?lang=en) from the grand total to finding an unanswerable question. Shift the prefix values on one component and subtract the new value at boundary 0 from all prefixes. This preserves [all observed differences](https://www.cs.columbia.edu/~djhsu/coms3251-f22/notes/connectivity.pdf#page=8). Section 5.3 turns that shift into both a rival account and an obstruction to editing. Compare [Sevi and Laulainen, p. 4](https://arxiv.org/pdf/2611.30070#page=4), a preprint on alternatives that agree throughout the observed combinations. For §4.2 ask what can still vary before choosing which uncertainty to reduce. Revisit the alternatives if the admissible changes or observations differ.

For questions beyond a fixed objective, **adapt** Wang et al.'s *Enhanced POET* (2020), §§2–3, through C.40's coupled development of problems and ways. Relative difficulty and transfer can make a question worth retaining even when it is poorly served by the present best method. Against requiring a known route to a final objective, :4.5 keeps a useful nearer contribution and examines its cost.

The reported computational environments demonstrate that search approach under their conditions; they do not establish a universal measure of interest or development. E.10.INT supplies the broader distinction. Reopen when retained questions cease to enable useful transfer or the contributors' capabilities change. [Paper](https://proceedings.mlr.press/v119/wang20l/wang20l.pdf).

