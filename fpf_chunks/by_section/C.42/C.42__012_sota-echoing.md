---
chunk_kind: "child"
pattern_id: "C.42"
pattern_title: "Reduce Work While Preserving the Needed Result"
section_id: "C.42:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.42/C.42__012_sota-echoing.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "C.42 — Reduce Work While Preserving the Needed Result"
  - "C.42:11 — SoTA-Echoing"
line_start: 110513
line_end: 110530
dependencies:
  - "A.11.OP"
  - "A.3.1.MI"
  - "C.11.CRC"
  - "C.11.DUA"
  - "C.28.CM"
  - "C.39"
keywords:
---

### C.42:11 - SoTA-Echoing

**Practice question and selected line.** How can a practitioner reduce avoidable work while preserving the result and conditions over the relevant horizon? The selected answer is the conditional synthesis in section 4: purpose and use, diagnosis, intervention construction, complete comparison, introduction and later reconsideration. It is a method proposal grounded in the comparisons below, not an empirical claim of universal superiority.

**Where can recurring work be prevented?** Google's [*Site Reliability Workbook*, ch. 6, “Measuring Toil” and “Toil Management Strategies”](https://sre.google/workbook/eliminating-toil/) (2018) already compares elimination, simplification and automation, including maintenance and indirect costs. **Adapt** its comparison of recurring demands (§4.2), batching (§4.3), removal at source and safeguards before automation (§4.4) to the receiving use. The minimum number of preparations for a fixed sequence is derived in §4.3 under its own assumptions. It need not give the best delivery times. Use the domain practice when it already supplies the answer.

For the broader question, sections 4.1 and 4.3 also compare changes when knowledge or capability is the needed result and purposeful repetitions contribute to it. The trade-off is extra diagnosis where those distinctions matter; this synthesis offers no established gain from repeating them when they are already settled. Reopen the comparison if the measure of work stops tracking effort or the change transfers an exception to someone else.

**An improvement cycle can already suffice.** IHI's PDSA guidance connects prediction, a bounded test, observation, learning and adaptation; its implementation guidance distinguishes testing from changes in ordinary provision. **Adopt** that separation and the return from an unexpected result to a revised prediction and test in §§4.6–4.7. IHI also requires a causal basis for permanent implementation. The provisional local choice in §4.7 stops short of that conclusion. An effect that depends on support during the trial need not survive implementation. **Adapt** the earlier construction in 4.1–4.5 when the uncertainty is which demand to remove or which complete alternative to test.

PDSA can handle combined changes and unintended effects. If an existing improvement practice already carries the needed construction and comparison, use it without another pass. Reopen the selected synthesis if an equally usable simpler treatment preserves these distinctions at lower burden. [Testing Changes](https://www.ihi.org/library/model-for-improvement/testing-changes), [Implementing Changes](https://www.ihi.org/library/model-for-improvement/implementing-changes).

**Does the absence of a suggestion mean there is nothing to cut?** In the experiments of Adams and colleagues, cues, repeated opportunities and cognitive load affected the discovery of advantageous removals. Juvrud and colleagues found variation with the task and participants. Fillon and colleagues found that instructions and social norms affected which changes people reported. **Reject** a general preference for removal: finding or reporting a proposal does not establish its worth.

**Adapt** the search in §4.4 by inviting a separate attempt to find work to remove. Distinguishing discovery from reporting and selection also matters when judging independent performance. With other work unchanged, an added check saves effort when the work it prevents exceeds its whole cost (§4.5). A saving from a package of changes leaves the separate contribution of the check open. Reopen the search cue if evidence for the reader and task makes it ineffective or unnecessarily burdensome. [Adams et al., 2021](https://doi.org/10.1038/s41586-021-03380-y), [Juvrud et al., 2024](https://doi.org/10.1038/s41598-024-51549-y), [Fillon et al., 2025](https://doi.org/10.1002/jocb.1535).

The worked cases establish consequences of their stipulated premises. They do not validate expected savings, a universal human or AI bias, or the comparative effectiveness of the whole method. A stronger practical claim needs evidence from its conditions.

