---
chunk_kind: "child"
pattern_id: "C.19.1"
pattern_title: "Bitter‑Lesson Preference (BLP)"
section_id: "C.19.1:5"
section_title: "Archetypal grounding (post-2015; informative)"
source_path: "FPF-Spec.md"
output_path: "by_section/C.19.1/C.19.1__007_archetypal-grounding-post-2015-informative.md"
commit_sha: "b3afa1ddf451abe2dcc66e17bc6af88a787ced43"
heading_path:
  - "C.19.1 — Bitter‑Lesson Preference (BLP)"
  - "C.19.1:5 — Archetypal grounding (post-2015; informative)"
line_start: 68855
line_end: 68888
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

If the receiving choice is confined to 100 CPU-seconds, the specialist's bounded advantage can be used under that question's comparison rule. A separately declared prefer-general policy, if applicable, needs its own tie-break or waiver treatment. No such policy is stipulated here, so no waiver or debt entry is created merely to report these results. If a tariff changes, measured CPU time can remain usable while monetary costs are recalculated. For a new mix of tasks the overall percentages here leave the group differences open (§2). This is a constructed application, not a new benchmark finding.

**Example of two changes that need each other.** Apply the two limits in §2 to the laboratory in C.40.OP §5.4. Tests A and B need service X and cost 2 and 3 respectively. C needs Y and costs 4. D needs neither and costs 5. Score a recommendation as correct if it names a cheapest available test among all four. This is a calculation before any orders are placed. Take one case for each combination of service states. A wins both cases with X working. When X is down, C wins if Y works and D wins otherwise. B never wins. Start with the old shortlist A and C. The chooser knows the fixed list and whether X works, with no other clues.

| What the program can recommend | Cases with a winning proposal | Best count with X status only | Best count with both reports |
| --- | ---: | ---: | ---: |
| A, C | 3 | 3 | 3 |
| A, C, D | 4 | 3 | 4 |

With D on the list and X down, recommending C or D earns one of two points. An accurate, timely report about Y lets the chooser earn both. Without D, learning about Y still leaves the joint failure unsolved. Neither change alone raises the best count from three. Together they make four possible. To meet the promise under the new failure conditions, the laboratory needs four correct choices and the means to carry them out.

Now suppose a dispatcher starts with A, C and D and removes C exactly when Y fails. With X down the program can tell what to recommend from the list itself. The earlier limit of three for the longer list assumed that the list never changed. Check which report the dispatcher used, whether the program relied on the changed list and what it cost to prepare and deliver the list (E.18.NET §4.7).

**Risk of accepting an error.** With only wrong proposals, up to 100 independent attempts and a 1% chance of passing at each attempt, the risk in §2 is `1 − 0.99^100`, about 63%. Keeping it at most 5% requires a per-attempt probability no greater than `1 − 0.95^(1/100)`, just under 0.0513%, under the same assumptions.

