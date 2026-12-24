---
chunk_kind: "child"
pattern_id: "C.19.1"
pattern_title: "Bitter‑Lesson Preference (BLP)"
section_id: "C.19.1:5"
section_title: "Archetypal grounding (post-2015; informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.19.1/C.19.1__007_archetypal-grounding-post-2015-informative.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "C.19.1 — Bitter‑Lesson Preference (BLP)"
  - "C.19.1:5 — Archetypal grounding (post-2015; informative)"
line_start: 66055
line_end: 66106
dependencies:
  - "A.0"
  - "A.10"
  - "A.15.1"
  - "A.15.2"
  - "B.1.6"
  - "B.3"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.24"
  - "E.23"
  - "E.3"
  - "E.5"
  - "F.7"
  - "F.9"
  - "G.11"
  - "G.5"
  - "G.8"
  - "G.9"
keywords:
  - "BLP‑waiver"
  - "Scale‑Audit"
  - "alpha and delta tolerances"
  - "general-solution preference"
  - "iso‑scale parity"
  - "scale‑amenability"
  - "slope vector"
---

### C.19.1:5 - Archetypal grounding (post-2015; informative)

These computational examples illustrate where a scale comparison may be useful; they supply no empirical conclusion for another bearer family. Each comparison needs its task family, comparator, budget and safety basis, uncertainty, applicable alpha/delta tolerances and any source-currentness condition required by its receiving use.

* **LLMs:** prompt programs, **retrieval-augmented** policies, and **MoE** policies compared with narrow task-specific pipelines; set-returning selection across editions and budgets.
* **RL and planning:** model-based optimization and general agents compared with hand-coded controllers, subject to alpha and delta tolerances and safety.
* **Preference learning:** comparisons between **RLHF** and **DPO** families.
* **QD and OEE:** MAP-Elites, **CMA-ME**, **DQD**, and **QDax**; **POET** and **Enhanced-POET**; illumination remains **report-only telemetry** unless policy promotes it.

**Completed bounded comparison.** Suppose a specialist and a general search method are tested on the same fixed task set at three matched budgets on the same processor. The account includes the full computational cost, keeps the other material conditions fixed and supplies the following uncertainty bounds for the percentage of tasks solved. Both methods satisfy the same applicable safety and eligibility conditions; no separate assurance result is consumed. The budget tolerance is `alpha = 0` CPU-seconds at each matched point.

| Budget | Specialist: solved tasks | General method: solved tasks |
| --- | --- | --- |
| 100 CPU-seconds | 83–85% | 79–81% |
| 200 CPU-seconds | 85–87% | 89–91% |
| 400 CPU-seconds | 86–88% | 94–96% |

The specialist wins at the first probed budget, while the general method wins at the other two even after allowing for the supplied uncertainty. Neither response dominates across all three probed budgets. Return `no scale-based preference` for that whole comparison; the word general does not reverse it. The result supports the stated comparisons at those points, not an interpolated law between them or a claim outside the window.

If the receiving choice is confined to 100 CPU-seconds, the specialist's bounded advantage can be used under that question's comparison rule. A separately declared prefer-general policy, if applicable, needs its own tie-break or waiver treatment. No such policy is stipulated here, so no waiver or debt entry is created merely to report these results. If a tariff changes, measured CPU time can remain usable while monetary costs are recalculated. If the task mix changes, compatible results for the affected groups can sometimes be reweighted. A previously untested group needs its own evidence or justified transfer. Reuse only the conclusions supported for the new choice. This is a constructed application, not a new benchmark finding.

**How far could more computation improve selection alone?** Consider a finite set of cases scored once each. The program recommends one proposal from a fixed, nonempty list for each case. An independent check tells the evaluator which recommendations would pass in each case. Several can pass, or none. Keep mandatory restrictions in force. Here the score counts correct recommendations only.

1. **What reached the chooser?** Count the cases in which at least one proposal on the list at decision time passes. Even a chooser who knew the check results could do no better on those proposals.
2. **What could the chooser tell?** Group cases by everything the chooser can observe before the deadline. Include the proposals themselves, their order and any other clues, such as past observations. Hold this input fixed for each case. A log of what one rule asked for can omit a fact another rule could request. In that case the count limits only rules with the recorded inputs. In each group, count how many cases each proposal passes. Take the largest count in the group, then add these largest counts across groups.
3. **What did the rule achieve?** Compare the number it got right with the second limit. When comparing two rules, check both the errors the change corrects and the right answers it spoils. Include the recommendations made when an internal check times out.

Why does the second limit hold? A deterministic rule must give the same recommendation on identical inputs. It can achieve the sum if each group can be assigned a recommendation independently and the rule can be implemented. Shared constraints or a restricted family of programs can lower the attainable score. With no extra clues, random choice can only average the counts in a group, so the bound then applies to the expected score. Fitting a rule to these cases tells you nothing by itself about its score on new ones. Where some checks are missing, counting every unknown result as a pass gives only an upper bound.

**Would an extra observation help?** Keep the proposals and earlier information fixed. Suppose each case produces one definite report. Split the group according to that report. With fully known scores, the second limit increases there exactly when **no one proposal is among the best in every part**. A single proposal tied for best or winning outright in every part already gives that total. Otherwise every fixed answer falls short in at least one part. The test concerns the limit. A report that leaves it unchanged might still make the choice easier to compute.

If a case can produce several reports with known probabilities, split its one point among those reports in proportion to their probabilities. For each combination of earlier information and report, sum the weights of cases each proposal passes. Add the maxima for an upper bound on expected score. For error-free selection one response must pass every case still possible at each choice (C.39 §4.3.4). To guarantee at least a specified number of successes, use **one implementable rule** and bound its total from below over jointly possible reports. The best expected count need not be guaranteed.

**Example of two changes that need each other.** Return to the laboratory in C.40.OP §5.4. Tests A and B need service X and cost 2 and 3 respectively. C needs Y and costs 4. D needs neither and costs 5. Score a recommendation as correct if it names a cheapest available test among all four. This is a calculation before any orders are placed. Take one case for each combination of service states. A wins both cases with X working. When X is down, C wins if Y works and D wins otherwise. B never wins. Start with the old shortlist A and C. The chooser knows the fixed list and whether X works, with no other clues.

| What the program can recommend | Cases with a winning proposal | Best count with X status only | Best count with both reports |
| --- | ---: | ---: | ---: |
| A, C | 3 | 3 | 3 |
| A, C, D | 4 | 3 | 4 |

With D on the list and X down, recommending C or D earns one of two points. An accurate, timely report about Y lets the chooser earn both. Without D, learning about Y still leaves the joint failure unsolved. Neither change alone raises the best count from three. Together they make four possible. To meet the promise under the new failure conditions, the laboratory needs four correct choices and the means to carry them out.

Now suppose a dispatcher starts with A, C and D and removes C exactly when Y fails. With X down the program can tell what to recommend from the list itself. The earlier limit of three for the longer list assumed that the list never changed. Check which report the dispatcher used, whether the program relied on the changed list and what it cost to prepare and deliver the list (E.18.NET §4.7).

**Back to the investment decision.** If the first count falls short of the target, locate a missing proposal. Was it never generated, rejected along the way or delivered too late? Check what the chooser would actually receive after the proposed repair (C.40 §4.2). If the first count reaches the target but the second falls short, try a better observation or a proposal that works across the unresolved cases. If both reach the target and the program falls short, check the cost and feasibility of implementing a better rule. Recalculate for changes that may work only together. These limits alone establish no advantage at a larger budget.

**Could more attempts make the check unreliable?** For example, suppose every proposal is wrong. The search accepts the first one that passes its internal check and tries up to 100 times. If each proposal independently has a 1% chance of passing, the chance of accepting an error is `1 − 0.99^100`, about 63%. Avoiding that outcome requires all 100 proposals to fail the check. A 5% limit for this series would require a per-attempt probability no greater than `1 − 0.95^(1/100)`, just under 0.0513%, under the same assumptions.

For a different search, establish the risk under its own selection and stopping rules. A shared blind spot or feedback from earlier trials can invalidate the independence calculation. If you can bound the chance of a false acceptance at each attempt under the actual search, counting an unreached attempt as no acceptance, adding the bounds gives a conservative upper bound for the series. An average on unrelated trials cannot justify those bounds.

When feedback can redirect generation, compare the full searches from the same starting problems. To test performance on new work, assess their outputs on common checks withheld from development, watching for errors the internal and external checks could share. To estimate the share of good proposals among those rejected by the internal check, independently examine a suitable sample of those rejections. If the check improves, reconsider how many attempts you can allow within the risk and cost limits, the generation methods and the tasks you set aside because you could not verify a solution.

