---
chunk_kind: "child"
pattern_id: "C.28.IE"
pattern_title: "Intervene and Keep the Evidence Needed Later"
section_id: "C.28.IE:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.28.IE/C.28.IE__012_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.28.IE — Intervene and Keep the Evidence Needed Later"
  - "C.28.IE:11 — SoTA-Echoing"
line_start: 79678
line_end: 79691
dependencies:
  - "C.11.DUA"
  - "C.28.CM"
  - "C.28.MR"
  - "C.43"
  - "C.43.EX"
keywords:
---

### C.28.IE:11 - SoTA-Echoing

**Which difference must survive an intervention?** Adopt the distinction between identifying the state reached and identifying the state at the outset. [Kushik, El-Fakih, Yevtushenko and Cavalli, §1 and Proposition 3](https://publications.hse.ru/pubs/share/direct/310646128.pdf#page=5) give a test for weakly initialized observable finite state machines: on every possible trace of the completed test, the terminal candidates must reduce to one and distinct candidate states must not merge on the same input and output. Section 4.2 adapts the reasoning to an investigator who may need only part of the earlier answer or may lack the operator's record. Follow any additional witness too. A merge in the device need not erase a distinction elsewhere.

**Could different experiments settle different parts?** [Türker and colleagues, 2023, §5, Definition 5.2](https://eprints.whiterose.ac.uk/id/eprint/200869/1/Adaptive_Distinguishing_Set_of_NFSMs_accepted.pdf) cover pairs by a family of incomplete adaptive tests. Adopt this option where the tests can be made on the requisite starts. Reject coverage alone as a guarantee for one intervention. Sections 4.3–4.4 require one executable rule, including compatible instructions for a later reader. Reconsider combining separate tests if the initial conditions can be restored and the results related to the original occurrence.

**Can control itself make a fault detectable?** Adapt [Haddad, Lefaucheux and Schwoon, §§1–2](https://doi.org/10.4230/LIPIcs.CONCUR.2026.37): choose actions for what they let us learn and compare costs along the resulting courses. Equal delays can incur different losses (§4.2). In their model a faulty state cannot return to a correct one. Here restoration may be compulsory and may erase the indication. Check the obligations right through restoration and the evidence still available to the investigator (§§4.2–4.4). Reconsider the choice if restoration changes the cost or what can still be observed. The finite search here gives no decision procedure for unrestricted runs.

**When does an observation change the comparison?** Adapt [Blackwell and colleagues, §§4.1–4.3](https://doi.org/10.1017/pan.2025.3). Measuring a potential moderator early can prime responses. Measuring it late can classify participants by a result of treatment. Where both risks matter, compare those designs with random placement of the measurement. Even that extra experiment may leave the sign of an interaction open without further assumptions. Sections 4.1 and 4.6 require us to establish the link to the original groups and outcomes. The paper's bounds for its designs do not identify what a particular person would have done. Reopen the comparison when an independent earlier record can replace the prompt.

**Can we reduce the number of entries without trying every assignment?** Adapt [the interval partitioning argument in Kleinberg and Tardos, §4.1](https://www.cs.princeton.edu/~wayne/kleinberg-tardos/pearson/04GreedyAlgorithms-2x2.pdf#page=4). In §4.5 each interval is a range of possible later evidence, each reusable resource a label. Touching closed ranges conflict at the shared reading. Sorting by lower end avoids a search through assignments, but first we have to establish the actual ranges and the freedom to reuse labels. Grouping counts by the thresholds still open and deciding when to stop for an exact count rely on the possible initial and final counts, not on the scheduling problem. If two groups can share an answer or some labels are restricted, test which labels each writer may use and which answers would work on the evidence left to the reader (§§4.3, 4.5). See §5.3 for a change in the answers required.

**How far should we search?** In [designing tests for a later decision](https://fpf.tools/MMP.16:4.5.1), keeping alternative instructions for that decision can save a test. In §4.4 it can let us wait for a sign without making the eventual evidence ambiguous. Trying every combination can cost far more than checking a known working rule. When the investigator can identify each branch, choose a continuation for each separately under the conditions in §4.4. Reconsider the need to coordinate the choices if an independent observation becomes available or a new test would change what survives.

