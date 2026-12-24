---
chunk_kind: "child"
pattern_id: "C.28.CM"
pattern_title: "Construct and Challenge a Causal Model"
section_id: "C.28.CM:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.28.CM/C.28.CM__012_sota-echoing.md"
commit_sha: "891e266e252832781c8ffc078cddff0eb0a77958"
heading_path:
  - "C.28.CM — Construct and Challenge a Causal Model"
  - "C.28.CM:11 — SoTA-Echoing"
line_start: 73309
line_end: 73325
dependencies:
  - "A.15.9"
  - "B.5.2"
  - "B.5.FM"
  - "C.11.DUA"
  - "C.16"
  - "C.27"
  - "C.28"
  - "C.28.MR"
  - "C.29"
keywords:
---

### C.28.CM:11 - SoTA-Echoing

The comparison concerns usable construction and criticism for a bounded causal question. It does not rank causal-discovery algorithms or claim a universally best empirical workflow.

| Practice question and selected move | Alternative, trade-off and concrete use | Source role, limits and reopening |
| --- | --- | --- |
| How can a working account become explicit causal assumptions? **Adapt** extraction, translation and critical integration of subject claims. | Directly drawing the preferred story is cheaper but can hide missing or conflicting premises. :4.2–4.3 recover meanings and alternatives; a full evidence synthesis is reserved for questions that need it. | [Ferguson et al., 2020, Table 1 and Discussion](https://pdfs.semanticscholar.org/cb52/45fd90f7942f734911ebd1492c3d3e5a4e24.pdf) supplies a developed construction comparator. Its integration heuristics do not establish causal truth. Reopen when this extraction loses a subject mechanism or a simpler adequate construction is available. |
| Which conditioning changes the causal question or opens a misleading path? **Adopt** whole-graph path inspection; **reject** deciding from a variable's name or one three-node picture. | Classifying a few familiar motifs is quicker but can miss another open path or conditioning through selection. :4.4 works the entire graph and :5.3 preserves assignment and selection. | [Geiger, Verma and Pearl, 1990](https://ftp.cs.ucla.edu/pub/stat_ser/r116.pdf) gives the formal separation basis; [Cinelli, Forney and Pearl, 2022](https://ftp.cs.ucla.edu/pub/stat_ser/r493-reprint.pdf) supplies a practice comparison for controls. These are conditional graphical results, not tests of omitted subject premises. Change the rule when the graph class or estimand changes. |
| Must we enumerate paths? **Adapt** directional reachability in :4.4. | Tracing by hand explains a small DAG. Marking ancestors and recording directions bounds the work on larger ones. | [Shachter, Bayes-Ball](https://arxiv.org/pdf/1301.7412#page=4) and [van der Zander and Liśkiewicz, §5](https://proceedings.mlr.press/v115/van-der-zander20a/van-der-zander20a.pdf#page=6) inform the search. We test ordinary d-separation, without exploiting deterministic relations. |
| Does a proposal precede assistance? **Adapt** prior commitment as an intervention. | Requesting an initial choice can make it observable but can also change the process. In §4.6.2 look for an ordinary proposal. Check what it would establish before using it (§5.3). | [Buçinca, Malaya and Gajos](https://arxiv.org/pdf/2102.09692#page=7) study an explicit initial decision before advice. Its effect in another task or on another kind of agent requires separate evidence. |
| Will asking first affect the comparison? **Adapt** the Solomon four-group design. | Asking everyone can make answers available but can alter both alternatives. Cross the two choices where feasible, or bound the unequal shifts needed for the decision (§4.6.2). | [El Karkri et al., 2025](https://doi.org/10.1002/rev3.70050) explain the design. [Zwane et al., 2011](https://doi.org/10.1073/pnas.1000776108) found changes in some settings. [Sheagley and Clifford, 2025](https://doi.org/10.1111/ajps.12814) found little evidence of priming across their timings. Check the comparison and its precision for the intended use. |
| Is measuring later a remedy? **Adapt** the comparison of biases before and after exposure. | An earlier question can cue a response. A later answer can misclassify who belonged to an initial group. Check what membership each procedure can establish (§4.6.2). | [Blackwell et al., 2025](https://doi.org/10.1017/pan.2025.3) derive bounds for effects conditional on a moderator under specified designs and assumptions. The subtraction in §4.6.2 concerns population means and cannot recover those initial groups. |
| How can a change reveal or erase evidence about the past? **Adapt** the distinction between identifying the initial state and identifying the state reached by an experiment. | A test of the final state can be enough for restoration. For the earlier state, §4.6.1 follows what can still be observed across the change. A surviving record outside the system can resolve a difference lost inside it. | [Kushik, El-Fakih, Yevtushenko and Cavalli, *On adaptive experiments for nondeterministic finite state machines*, §1](https://doi.org/10.1007/s10009-014-0357-7) distinguish the two experiments. Here we use that question about time. Neither a finite machine nor causal attribution follows from a list of observed states. |
| What if the graph itself is uncertain? **Adapt** comparison of the causal query over admissible structures. | Selecting one convenient graph simplifies calculation but can suppress a result-changing rival. :4.5 retains the remaining family and states its shared or differing consequences. | [Padh et al., 2025, §§2 and 6](https://arxiv.org/html/2502.17030v2) supplies a computational line with explicit structural uncertainty; its procedure assumes no hidden confounding and has optimization limitations. [Peters et al., 2014](https://jmlr.org/papers/volume15/peters14a/peters14a.pdf) shows how additional model assumptions can identify structure. Neither licenses assumption-free discovery. Reopen when a qualified result excludes a live rival or reveals another. |
| How should feedback affect construction? **Adopt** temporal distinction where it answers the query; otherwise request a suitable cyclic model. | Forcing an equilibrium loop into a DAG can delete the operative mechanism. :4.4 and :5.2 retain the horizon and the controller dependency. | [Bongers et al., 2021](https://staff.fnwi.uva.nl/j.m.mooij/articles/21-AOS2064.pdf) supplies existence and interpretation conditions for cyclic structural models. Its theory makes a cyclic alternative available under conditions, not automatically solvable. Reopen when the chosen temporal resolution or equilibrium premise changes. |
| Is specialized construction needed at all? **Retain** direct use of sufficient general modeling or a supplied mechanism model. | B.5.FM can construct the thermal limiting argument without a causal-model family; C.28.MR can transform supplied equations directly. This pattern adds work only when the causal account or a material alternative is missing. | These internal alternatives determine :1 and :4.7. In :5.2 the additional work distinguishes supply, display and feedback before choosing a transformation. The examples establish conditional reasoning, not superior field performance. Prefer the simpler route when it supplies that distinction already. |

