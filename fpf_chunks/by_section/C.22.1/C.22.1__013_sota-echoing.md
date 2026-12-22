---
chunk_kind: "child"
pattern_id: "C.22.1"
pattern_title: "Task-family adaptation signature"
section_id: "C.22.1:12"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.22.1/C.22.1__013_sota-echoing.md"
commit_sha: "5da65e6986f79fc64e5fa4a797f26996c0a24ac1"
heading_path:
  - "C.22.1 — Task-family adaptation signature"
  - "C.22.1:12 — SoTA-Echoing"
line_start: 67556
line_end: 67580
dependencies:
  - "A.15"
  - "C.19.1"
  - "C.22"
  - "C.22.1"
  - "C.24"
  - "E.10"
  - "E.16"
  - "E.23"
  - "G.11"
  - "G.5"
  - "G.9"
keywords:
  - "adaptation signature"
  - "budget-to-threshold"
  - "corridor entry"
  - "downside field"
  - "prior exposure"
  - "retention"
  - "stepping stone"
  - "task-family specialization"
  - "time-to-threshold"
  - "transfer"
---

### C.22.1:12 - SoTA-Echoing

**Claim 1.** Two systems passing the first monthly check could have acquired the capability weeks apart. Preserve what was observed and when (§7).

**Practice source, local alignment, and adoption decision.** [FactorMiner v1 (2026-02-16)](https://arxiv.org/html/2602.14670v1), §§4.1–4.4, separates factor quality and redundancy, the effect of experience memory on screening yield, and factor-evaluation computation time. [SkillOpt v2 (2026-05-25)](https://arxiv.org/html/2605.23904v2), §§3.1, 3.4–3.5 and 4.3–4.4, changes an external skill text while holding the task-execution model fixed, selects text revisions through held-out validation, and evaluates transfer and training tokens per test-score gain. This pattern **adopts** these distinctions among the changed object, attained result, evaluation or training cost, and tested reuse.

**The shared field set is an original FPF construction.** Section 7 adapts these comparisons to one task family and work threshold. Recording the history costs extra. A final score, faster evaluation or lower cost per point gained can leave the time and cost to threshold unresolved.

Reopen the comparison if a rival protocol supports the same specialization judgement with less observation, or exposes a consequential difference that these fields cannot express.

**Claim 2.** A corridor-entry claim needs a baseline and evidence for the claimed difference.

C.17 separates novelty and diversity relative to a declared comparison basis; C.18 distinguishes generated candidates, retained archives and fronts. Here that distinction supplies a conditional question: when acquisition includes a claimed new corridor, which prior repertoire and observations establish it? The fields in §8 make that evidence recoverable without treating one unfamiliar sample as reproducible entry.

**Claim 3.** Selector and parity comparisons depend on compatible interpretations of the fields they consume.

G.5 and G.9 consume this shared field set. Their users must retain its threshold, prior-exposure and conditional reuse meanings when comparing candidates; a silent downstream redefinition would change the comparison basis.

**Evidence of acquisition.** Ask whose capability changed when a tool, external text or test protocol changed. For a claim about the holder, check which operations the holder could perform before and after under comparable support (§7.1).

| Source-bound anchor family | Source-use relation/currentness | What it disciplines in this pattern |
| --- | --- | --- |
| Novelty and search accounts | C.17 and C.18 provide the internal distinctions used above. | Corridor baseline, descriptor shift, stepping-stone evidence, and whether novelty is reproducible rather than one unfamiliar sample. |
| Agentic adaptation studies | FactorMiner v1 and SkillOpt v2: versioned preprints, used for the bounded comparisons above. | FactorMiner distinguishes factor quality, memory-guided yield, and evaluation cost; SkillOpt distinguishes text revision, validation, transfer, and training cost. The common acquisition field set is constructed in §§7–11. |
| Transfer / retention evaluation | The applying comparison must name its observations, task family and evaluation conditions. | Transfer target, retention window, downside and reuse evidence remain separate from first threshold attainment. |
