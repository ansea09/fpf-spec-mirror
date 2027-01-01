---
chunk_kind: "child"
pattern_id: "C.44"
pattern_title: "Engineer Attention Control for Work with Multiple Demands"
section_id: "C.44:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.44/C.44__012_sota-echoing.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.44 — Engineer Attention Control for Work with Multiple Demands"
  - "C.44:11 — SoTA-Echoing"
line_start: 113229
line_end: 113254
dependencies:
  - "A.15.8"
  - "C.27.RTA"
  - "C.39.QR"
  - "C.43"
  - "C.44.AR"
  - "C.44.BR"
  - "C.44.RG"
keywords:
---

### C.44:11 - SoTA-Echoing

**What competes for attention?** [Oberauer](https://pubmed.ncbi.nlm.nih.gov/39418416/) relates human attention control to giving priority to mental representations relevant to a current goal. [Kane and Engle](https://pubmed.ncbi.nlm.nih.gov/12656297/) distinguish maintaining the goal from resolving competition between responses. [Duncan and colleagues](https://pubmed.ncbi.nlm.nih.gov/18248133/) examine how the parts of a task are organised. Adding another part when learning the task can matter even where making one part busier during performance has little effect on neglect of another. Use §4.1 to find what won priority during the work. [Check how the performer first understood the task](https://fpf.tools/C.44.RG:4.3) as well. Changing the pace now may leave an early omission untouched. At the next choice, [reconstruct the missing part or redirect attention to an available one](https://fpf.tools/C.44.RG:4.3).

A designer can change the priority of information by changing what the work makes easy to find. If only scores appear on the first page, ask how the workshop leader could discover who never received a form. For an AI agent, identify what was available at the choice and how its behaviour varies with that information. An input omitted by a system gathering the records calls for a different repair from a distinction lost as the agent continues working. Neither finding diagnoses a human memory mechanism in the agent.

**Choosing an observation.** [Control with costly observations](https://biblio.ugent.be/publication/8082628) treats acquiring information as a decision. [Modelling low-level interrupts](https://doi.org/10.1371/journal.pcbi.1005916) shows how limited sensing can guide interruption. In §4.2 charge sensing to the work that must continue. In §5 the office name selects the report while the verdict still requires reading it. When taking a reading changes the action still affordable, [choose the observation and the response together](https://fpf.tools/C.26.3.OR:4.3). A favourable average can still leave some cases without a workable choice (§§4.2, 5). Recheck when the observation itself changes the work.

**What counts as an occasion?** [Lakkaraju et al. §1](https://www.cs.cornell.edu/home/kleinber/kdd17-selective.pdf#page=1) show how earlier decisions can determine which outcomes are observed. [Perdomo et al.](https://proceedings.mlr.press/v119/perdomo20a.html) examine decisions that change the outcome being predicted. In §4.6 work back to what would be observable before a cue could alter selection or the work itself. That starting point alone cannot tell us what would have happened without help.

A guarantee can leave feasible arrangements unranked. Where trade-offs are acceptable, compare expected effects using defensible probabilities, costs and assumptions about change. Revisit the choice as these change. For the inspection problem in §4.6 the [covering number](https://dmgordon.org/papers/hcd.pdf#page=1) counts groups selected in advance. A [decision tree](https://homepages.cwi.nl/~rdewolf/publ/other/tcs.pdf#page=1) lets the next reading depend on the last answer. §4.6 derives when a single path forces a covering. §5 shows how a further observation can reduce the number of cues.

**When to intervene.** [Event-triggered and self-triggered control](https://heemels.tue.nl/assets/content/papers/HeeJoh_CDC12a.pdf) distinguishes detecting a condition from selecting a future check. [Iqbal and Bailey](https://interruptions.net/literature/Iqbal-CHI08.pdf) studied deferral to task boundaries. [Just-in-time adaptive interventions](https://pubmed.ncbi.nlm.nih.gov/27663578/) distinguish the occasion, suitability of support, available interventions and near and later outcomes. In §4.5 find the breaks that protect ongoing work. At which of them would the recipient still have time to respond? Keep the option to offer no help. Recheck the time to resume when [control of the interruption changes](https://fpf.tools/C.44.BR:4.5). Comparing two ways of delivering the same message is useful only after checking whether the recipient will still be able to act. Evidence of less frustration alone cannot settle that question.

**Which gap can cost a response?** [Günzel et al. (2023), Definitions 2 and 4](https://doi.org/10.4230/LIPIcs.ECRTS.2023.10) follow a change just after a read through the next read and the ensuing work to the output. In §4.5 also check whether the evidence lasts until that read and when the response takes effect. A recorded output may still await delivery or use.

**Which delays can coincide?** [Dechter, Meiri and Pearl, *Temporal Constraint Networks*, §3, Theorem 3.1 and Corollary 3.2](https://ftp.cs.ucla.edu/pub/stat_ser/r113-reprint.pdf#page=9) give consistency and extreme times for simple temporal problems. Section 4.5 uses the fact that taking the later of two schedules event by event preserves difference bounds. With alternative modes of operation, check what can happen within each mode before comparing channels across them.

**What else changes?** In [a study of reminder spillovers](https://doi.org/10.1073/pnas.2322549121), more correct actions overall could coexist with losses on actions left unmentioned. In [an interruption study](https://doi.org/10.1007/s00426-026-02270-0), faster resumption in frequently interrupted groups coexisted with slower uninterrupted performance in the highest-frequency group. When the authors compared the first 23 interruptions in each group to account for practice, the difference in resumption times was no longer statistically significant. [Experiments with support removal](https://pubmed.ncbi.nlm.nih.gov/42241083/) found a cost after removal on the previously supported task. These findings motivate the separate comparisons in §4.6. They give no general optimum frequency. [Observation of manufacturing work](https://doi.org/10.1007/s10111-016-0399-6) shows how an interruption can involve work beyond one individual. When assigning the observation to a helper in §4.4, follow the information through the team and check what work the helper had to set aside.

**AI agents.** A prompt to inspect available channels in [PM-Bench](https://arxiv.org/pdf/2607.12385#page=19) supplies a different contribution from the evidence and retirement of individual intentions examined in [PRO-MEMORY](https://arxiv.org/pdf/2611.05731#page=5). In that study issuing the associated action retires a one-shot intention (§3.4, eq. 9). The external effect may still be pending. In §4.3 distinguish stopping the reminder, checking the effect and deciding whether to try again. [Featonby on late requests](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) explains why the service may need to recognise the request even after it has acted. [Liu and colleagues, §5.3.2](https://arxiv.org/html/2604.12147v3) periodically repeated the standard plan. To find the effect of repeating a plan with an omission, make the separate comparison in §4.6. In [Wu and colleagues’ τ²-Bench comparison, Table 2](https://arxiv.org/pdf/2607.08716#page=8), the ranking of selective and forced reminders reverses with the weighting. Adopt the separate comparisons. Section 4.6 derives which workloads can reverse a choice (§5.4). Choose the weighting from the intended use and check the uncertainty before ranking arrangements. None of these averages establishes the joint result on a given occasion. The findings concern the tested arrangements. Test an agent's actual access and behaviour before attributing the failure to a mechanism studied in people.

**What arrives at each opportunity?** In [*Omni-Life*, Table 10](https://arxiv.org/html/2611.02835v1#S4.SS5), every second the interface repeated either the full task or a general reminder. All five models covered more required events on time with the full task. They also responded more often during expected silence. The comparison also changed message length. It leaves the cause of the improvement open. Compare content at a fixed schedule and timing at fixed content. Check what the interface delivers and whether receiving a message itself invites a reply. Section 4.6 compares the gains against the occasions for restraint. Reopen the comparison if a new interface changes when an agent can act without being addressed.

**Can the proposed correction still affect the choice?** In [Wink, §3](https://arxiv.org/html/2602.17037v2), preparing advice can overlap the work. In [Cadence, §3](https://arxiv.org/html/2610.12269v1), an action can also be refused before execution. Distinguish observing sooner, delivering advice sooner and actually preventing use. In §§4.3 and 4.6 try the required change on the next choice that distinguishes the governing grounds from a substitute. If help takes over the choice, judge the protection it affords separately from an improvement in the agent.

