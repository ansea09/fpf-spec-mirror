---
chunk_kind: "child"
pattern_id: "C.41.QC"
pattern_title: "Qualify Checklist Criteria and Checking Means"
section_id: "C.41.QC:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.41.QC/C.41.QC__012_sota-echoing.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.41.QC — Qualify Checklist Criteria and Checking Means"
  - "C.41.QC:11 — SoTA-Echoing"
line_start: 110279
line_end: 110304
dependencies:
  - "A.10"
  - "C.41"
  - "C.41.SR"
  - "C.41.UA"
keywords:
---

### C.41.QC:11 - SoTA-Echoing

Which checking means and qualification effort fit the intended reliance? **Adopt** a direct comparison of the observable property; **adapt** selective rubric or pairwise judging for an interpretive or relative question, with discriminating cases when its adequacy is uncertain.

These are alternatives, not successive compulsory stages. Use a direct comparison when the observations establish the very property at issue (§4.2). In §5 a match in the agreed field settles storage for that item. To establish retrieval, check which item the earlier order now finds. An overall score from a model settles neither question. Pairwise judging can instead help choose between two explanations, but the preferred one needs a separate answer to an absolute suitability question.

[Selective Checklist Evaluation](https://aclanthology.org/2025.emnlp-main.538/) supplies a current rival to full-rubric/direct scoring, with effects that differ by setting and comparison mode. It warrants choosing and qualifying the mode for the receiving question, not declaring one universally superior. The study by [Hong and colleagues](https://arxiv.org/html/2607.12835v1) supplies counterevidence about detail and uneven emphasis in generated criteria. Section 4.2 therefore examines consequential errors, missing answers and induced weighting alongside judgement cost. The extra qualification is worthwhile when it can defeat misplaced reliance or select better means; an applicable prior qualification remains sufficient for its unchanged scope.

[Bagaria and colleagues, §§5.1–2](https://arxiv.org/html/2609.02942v1) found cases where changing the answer or reversing a criterion failed to elicit the expected change in a model’s verdict. The generated contrasts can themselves leave the expected answer in doubt. Sections 4.2 and 5 separate changes of facts, meaning and wording. Qualify each verdict against independently established facts. Counting reversals alone would credit a judge that consistently got the direction wrong.

[RIPD](https://arxiv.org/html/2602.13576v1) shows that rubric edits can preserve benchmark performance while changing judgements systematically on target work. Use §4.2 to inspect both directions of change there. The study does not establish the effect of any given local edit.

For single, grouped or repeated model judgements, **adapt** protocol comparison to the consequential uncertainty in §§4.1–4.3 and the comparison of unchanged and altered catalogues in §5. [RuVerBench v2](https://arxiv.org/html/2606.29920v2) supplies counterevidence about prompting, grouping and voting under long research/coding contexts; its selected binary cases exclude substantial ambiguity. [PReMISE v1](https://arxiv.org/html/2605.30803v1) separates stability from preference fit and robustness under model-mediated evaluation. Neither determines this deployment's best arrangement. Compare saved calls with consequential errors and examination effort; retain adequate prior qualification, and reopen its affected scope when a changed arrangement can alter a relied-on answer.

[AutoChecklist](https://arxiv.org/html/2603.07019v1) and [RLCF](https://arxiv.org/html/2507.18624v2) supply criterion refinement and checklist-feedback training alternatives. **Reject** their benchmark or training gains as substitutes for qualifying this checker.

[CHERRL](https://arxiv.org/html/2606.04923v1) and [Rubric Dropout](https://arxiv.org/html/2608.11669v1) expose proxy exploitation and divergence in bounded training settings; the latter's single-run configurations and fallible external judge limit the result. Its training intervention gives no general reason to omit operational checks. Section 4.2 instead examines work results and new cases beyond the optimized signal.

The trade-off is the cost of obtaining discriminating grounds against the cost of a consequential false answer. None of these studies supplies a common error/cost ranking for every domain.

**Can the recipient act on the findings?** [Kim et al., §3.1, Figure 1](https://arxiv.org/html/2608.30397v1) report different gains on WritingBench when different models revise from the same critique. Adapt their separation of critique quality, use and improvement. In §§4.2 and 5 vary what a correction can reach even for the same recipient. A correct diagnosis can leave a second obligation unmet. An improvement can also come from the recipient’s own discovery. The experiment supplies no estimate of either effect for a new team. Reopen the test when the recipient’s means or the consequences of the correction change.

[Anthropic's harness-design account](https://www.anthropic.com/engineering/harness-design-long-running-apps) supplies a worked calibration candidate as models and tools change; [A.3.1.WT](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a31wt---design-and-interpret-a-method-work-trial) and [C.11.MV](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11mv---compare-the-worth-of-a-method-option) guide the local trial and worth comparison when the choice remains consequential.

Reopen qualification for a material criterion, tool or use change, an unexplained verdict on a known contrast, or a cheaper adequate observation.

