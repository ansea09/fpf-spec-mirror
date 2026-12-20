---
chunk_kind: "child"
pattern_id: "C.44"
pattern_title: "Engineer Attention Control for Work with Multiple Demands"
section_id: "C.44:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.44/C.44__012_sota-echoing.md"
commit_sha: "ec1bd0cc4847a8e611ef8a69feb65b2bb674d0ec"
heading_path:
  - "C.44 — Engineer Attention Control for Work with Multiple Demands"
  - "C.44:11 — SoTA-Echoing"
line_start: 100561
line_end: 100578
dependencies:
  - "A.15.8"
  - "C.27.RTA"
  - "C.39.QR"
  - "C.43"
keywords:
---

### C.44:11 - SoTA-Echoing

**Choosing an observation.** [Control with costly observations](https://biblio.ugent.be/publication/8082628) treats acquiring information as a decision. [Modelling low-level interrupts](https://doi.org/10.1371/journal.pcbi.1005916) shows how limited sensing can guide interruption. In §4.2 charge sensing to the work that must continue. In §5, given time for one reading, the office name selects the report. The verdict still requires reading it. Without that signal, reliable frequencies might favour reading one report to prevent more errors on average. Either choice still risks error.

A guarantee can leave feasible arrangements unranked. Where trade-offs are acceptable, compare expected effects using defensible probabilities, costs and assumptions about change. Revisit the choice as these change. For §5 the [covering number](https://dmgordon.org/papers/hcd.pdf#page=1) counts groups selected in advance. A [decision tree](https://homepages.cwi.nl/~rdewolf/publ/other/tcs.pdf#page=1) lets the next reading depend on the last answer. The argument in §5 identifies when one path already forces a covering and when a new observation makes branching useful.

**When to intervene.** [Event-triggered and self-triggered control](https://heemels.tue.nl/assets/content/papers/HeeJoh_CDC12a.pdf) distinguishes detecting a condition from selecting a future check. [Iqbal and Bailey](https://interruptions.net/literature/Iqbal-CHI08.pdf) studied deferral to task boundaries. [Just-in-time adaptive interventions](https://pubmed.ncbi.nlm.nih.gov/27663578/) distinguish the occasion, suitability of support, available interventions and near and later outcomes. In §4.5 work out how far to defer contact by comparing the first useful break with the last time a response can still work. Keep the option to offer no help. Comparing two ways of delivering the same message is useful only after checking whether the recipient will still be able to act. Evidence of less frustration alone cannot settle that question.

**Which gap can cost a response?** [Günzel et al. (2023), Definitions 2 and 4](https://doi.org/10.4230/LIPIcs.ECRTS.2023.10) follow a change just after a read through the next read and the ensuing work to the output. In §4.5 also check whether the evidence lasts until that read and when the response takes effect. A recorded output may still await delivery or use.

**Which delays can coincide?** [Dechter, Meiri and Pearl, *Temporal Constraint Networks*, §3, Theorem 3.1 and Corollary 3.2](https://cse.unl.edu/~choueiry/Documents/DechterMeiri-AIJ.pdf#page=9) give consistency and extreme times for simple temporal problems. Section 4.5 uses the fact that taking the later of two schedules event by event preserves difference bounds. With alternative modes of operation, check what can happen within each mode before comparing channels across them.

**What else changes?** In [a study of reminder spillovers](https://doi.org/10.1073/pnas.2322549121), more correct actions overall could coexist with losses on actions left unmentioned. In [an interruption study](https://doi.org/10.1007/s00426-026-02270-0), faster resumption in frequently interrupted groups coexisted with slower uninterrupted performance in the highest-frequency group. When the authors compared the first 23 interruptions in each group to account for practice, the difference in resumption times was no longer statistically significant. [Experiments with support removal](https://pubmed.ncbi.nlm.nih.gov/42241083/) found a cost after removal on the previously supported task. These findings motivate the separate comparisons in §4.6. They give no general optimum frequency. [Observation of manufacturing work](https://doi.org/10.1007/s10111-016-0399-6) shows how an interruption can involve work beyond one individual. When assigning the observation to a helper in §4.4, follow the information through the team and check what work the helper had to set aside.

**AI agents.** A prompt to inspect available channels in [PM-Bench](https://arxiv.org/pdf/2607.12385#page=19) supplies a different contribution from the evidence and retirement of individual intentions examined in [PRO-MEMORY](https://arxiv.org/pdf/2611.05731#page=7). In that study an agent can retire an intention when it issues the action. If the work depends on its effect, use §4.3 to check what happened before repeating or retiring it. [Liu and colleagues, §5.3.2](https://arxiv.org/html/2604.12147v3) periodically repeated the standard plan. To find the effect of repeating a plan with an omission, make the separate comparison in §4.6. On [Wu and colleagues' τ²-Bench results](https://arxiv.org/pdf/2607.08716#page=8), selective reminders score above forced reminders when domains count equally (64.3% versus 63.5%) and below when tasks count equally (61.2% versus 61.5%). Choose the basis of comparison from the intended use. None of these averages establishes the joint result on a given occasion. The findings concern the tested arrangements. Test an agent's actual access and behaviour before attributing the failure to a mechanism studied in people.

**What arrives at each opportunity?** In [*Omni-Life*, Table 10](https://arxiv.org/html/2611.02835v1#S4.SS5), every second the interface repeated either the full task or a general reminder. All five models covered more required events on time with the full task. They also responded more often during expected silence. Compare content at a fixed schedule and timing at fixed content. Check what the interface delivers and whether receiving a message itself invites a reply.

