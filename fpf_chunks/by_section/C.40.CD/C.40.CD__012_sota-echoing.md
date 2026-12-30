---
chunk_kind: "child"
pattern_id: "C.40.CD"
pattern_title: "Develop Problems and Ways of Solving Them Together"
section_id: "C.40.CD:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.40.CD/C.40.CD__012_sota-echoing.md"
commit_sha: "4434196b18f2b8cd50da334ec143d8f2ce0be2ed"
heading_path:
  - "C.40.CD — Develop Problems and Ways of Solving Them Together"
  - "C.40.CD:11 — SoTA-Echoing"
line_start: 105032
line_end: 105049
dependencies:
  - "B.5.MPC"
  - "B.5.MPC.R"
  - "B.5.QD"
  - "B.5.RC"
  - "B.5.TU"
  - "C.11.DUA"
  - "C.18"
  - "C.19"
  - "C.39.INV"
  - "C.39.RO"
  - "C.40"
  - "C.40.CD"
keywords:
---

### C.40.CD:11 - SoTA-Echoing

For one fixed task, improving the method can suffice. To develop problems and methods together, follow a change in the task into the construction, then a change in the construction back into the choice of tasks.

[POET v3](https://arxiv.org/html/1901.01753v3), §3, supplies a paired environment/agent construction with environment generation, optimization and cross-environment transfer. Adapt those connections in §§4.2–5. [Figure 7](https://arxiv.org/pdf/1901.01753v3#page=17) shows transfer back to an already solved task. In §4.6 we use that possibility to design a new task. POET did not need to foresee which change would help. Its fixed thresholds and copying of policy parameters belong to that computational implementation.

[Enhanced POET](https://arxiv.org/html/2003.08536v1), §§3.2.1–2 and Appendix A.1, distinguishes environment encoding from behavioral characterization and changes when costly transfer adaptation is attempted. Original POET allowed a gain either directly or after adaptation. The revised rule requires both scores to beat the incumbent’s recent best and tries adaptation only after direct success. In §4.6 use the comparison to decide whether the saving warrants missing transfers that need a change. Revisit that decision when a particular obstacle to direct use has an affordable remedy.

**Which apparent successes could disappear on another task?** [Nolfi and Pagliuca, *Global progress in competitive co-evolution*, Algorithm 4](https://pmc.ncbi.nlm.nih.gov/articles/PMC11791907/) use a subset of opponents to generate an update and periodically assess performance against a wider set. Use that separation in §4.4. The second comparison can expose adaptation to a particular set of opponents. It cannot cover every future change. [Enhanced POET §3.2.1](https://proceedings.mlr.press/v119/wang20l/wang20l.pdf#page=4) compares environments through rankings of available agents after scores are clipped. We keep a tie when breaking it could manufacture a difference (§4.6). In §4.5 ask which **future** comparison the present choice would prevent. Two tasks can rank every available method alike yet differ for one we can still devise. Reopen selection when the repertoire or the required judgement changes.

[LLM-POET](https://arxiv.org/html/2406.04663v1), §§2–4, changes the environment generator while retaining the need to make its generated representation usable in the environment. Generated dimensions or symbols may need correction. In §4.2 check which question the correction actually leaves the solver. Its reported performance comparison has substantial uncertainty and concerns the tested generators and environments.

[Environment Evolution for Terminal Agents](https://arxiv.org/html/2609.04128v1), §§3–4, develops tasks through changed situations, operations and sequence length. It realizes those edits as environments and checks solvability and rejection of an empty solution separately. Adapt the constructive connection between a proposed task and its usable examination. The preprint's difficulty account depends on a reference distribution and modeling assumptions; it supplies no observer-independent scale for all problems.

A gain over direct transfer alone leaves open what the recipient could have obtained locally for the effort of adapting the source method (§4.6).

Reopen the Method's use when the proposed problem cannot be interpreted or examined, an available operation already supplies the whole wanted result more affordably, or target use reveals a consequential condition that the construction omitted.

