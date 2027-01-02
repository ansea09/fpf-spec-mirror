---
chunk_kind: "child"
pattern_id: "A.2.2"
pattern_title: "System Capability: Conditions, Measures and Fit"
section_id: "A.2.2:12"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.2/A.2.2__013_sota-echoing.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.2.2 — System Capability: Conditions, Measures and Fit"
  - "A.2.2:12 — SoTA-Echoing"
line_start: 7004
line_end: 7017
dependencies:
  - "A.1"
  - "A.15"
  - "A.2.3"
  - "A.2.6"
  - "C.2.1"
  - "C.32.MWA.PP"
  - "E.23.CDI"
keywords:
  - "Method-relative capability"
  - "attained bounds"
  - "capability fit"
  - "currentness"
  - "holder ability"
  - "qualification"
  - "support"
  - "usable Method structure"
  - "work conditions"
---

### A.2.2:12 - SoTA-Echoing

**Practice question.** When can measured performance support a new job, and which change calls for reconsidering the holder's ability, the qualification of its assertion, or its fit to that job?

For repeatable production, use the NIST/SEMATECH *e-Handbook of Statistical Methods*, [§3.4.5](https://www.itl.nist.gov/div898/handbook/ppc/section4/ppc45.htm) on stability and [§6.1.6](https://www.itl.nist.gov/div898/handbook/pmc/section1/pmc16.htm) on capability indices, estimation and non-normal data. [Texas Instruments, *Zener Diodes Introduction*, §3.1.2](https://www.ti.com/lit/an/slvag00/slvag00.pdf#page=7) describes monitoring centering and variation and checking Cpk at qualification.

Adopt the distinction between potential after centering and fit at the actual mean. The width test alone can pass while one margin is too small. With the same measurements, §3 works back to the adjustments that could suffice. Recheck stability and spread after making one (§6.1).

The operating question can concern a joint service. [Waymo’s outage account](https://waymo.com/blog/2025/12/autonomously-navigating-the-real-world/) reports a surge of confirmation requests and response delays. [Amazon’s analysis of queue recovery](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/) includes work left waiting when service resumes. Adapt both in §3. Compare the work due together and the backlog with the service available through recovery (§3). If actual performance remains in doubt, check the records before commissioning a joint trial. Such a trial alone does not establish how often the disturbance will occur.

Separate attained performance, the grounds for relying on it and fit to the job (§7). Keep the production indices for processes meeting their assumptions. A change in demand can instead require a [new service analysis](https://fpf.tools/OPS.10.1:4.3).

Reopen this selection when instability or a changed distribution defeats the retained measurement model, when the decision needs a different loss or uncertainty criterion, or when a rival method distinguishes the same relevant failures with less required evidence. A changed job specification alone calls for a new fit comparison, not a new ability claim or a new method survey.

