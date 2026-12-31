---
chunk_kind: "child"
pattern_id: "A.15.8"
pattern_title: "Work-Performance Configuration and Recovery Testing"
section_id: "A.15.8:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/A.15.8/A.15.8__002_problem-frame.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.15.8 — Work-Performance Configuration and Recovery Testing"
  - "A.15.8:1 — Problem frame"
line_start: 37182
line_end: 37204
dependencies:
  - "A.1"
  - "A.10"
  - "A.13"
  - "A.15.1"
  - "A.15.2"
  - "A.15.4"
  - "A.15.5"
  - "A.15.7"
  - "A.15.8"
  - "A.2.1"
  - "A.2.2"
  - "A.2.4"
  - "A.22"
  - "A.6.RCD"
  - "A.6.REL"
  - "C.11"
  - "C.2.1"
  - "C.2.P.DR"
  - "C.27.TA"
  - "C.30"
  - "E.23.CAE"
  - "E.23.CDI"
  - "F.6"
keywords:
---

### A.15.8:1 - Problem frame

**When the difficulty is remembering**, go directly to §4.2.1. What can you recall about the past? What help will you need to remember an intention while you are busy with something else? Use that branch on its own, including when work has continued uninterrupted. You can check your recollection, arrange to recover past information later or make it easier to act on an intention in time.

**Use this when.** A recipient needs a service to continue or recover after interruption, handoff, delay, support loss or replacement. To design the support, trace the recipient’s next operation to what they need and how long they can wait. Find which interruptions the arrangement should withstand. Include any promises about continuity or recovery time. Work back to the contributions, access and state needed through those disruptions (§4.2). This can yield a reusable design before a particular shift has a plan. To assess an arrangement for a particular performance, choose the relevant branch:

- **Actual-Work branch:** start from one dated `U.Work` occurrence already admitted under `A.15.1`. Name actual performers, assignments, and attribution only where the rules governing those claims pass. If the only starting point is a reminder, a service call or a report, first use A.15 §4 to establish what happened and who used what. A reminder of intended work may still belong with the plan.
- **Present-WorkPlan branch:** start from one present `U.WorkPlan` under `A.15.2`. Intended performers and intended performance remain declaration-local plan content; they are not an existing future `U.Work`, obtaining assignment, or actual attribution.

For an assessment, say who performed the Work or whom the plan names, what supports the performance and how to recover what the next performer needs. Give the grounds for proceeding, revising the arrangement or stopping (§4.3).

**What to return.** For a design, describe an arrangement that can maintain or restore the proposed or promised service. State which disruptions it can withstand, how soon it can restore service and what it depends on. If the design relies on a handoff, explain how the next performer can take up the work in time. For a particular Work or WorkPlan, identify the performers or intended performers, supports and continuation state relevant to the decision. State what the arrangement can support. Identify any remaining uncertainty about the disruption, the means of recovery or what the recipient can still do.

**What changes in practice.** A team can choose which resources to provide and which state to retain, identify a loss that would prevent the intended or promised service or justify continued service under the allowed changes. It can then retain or repair the configuration, find out whether support will be available in time or stop the affected use.

**Cheap non-use.** Do not use this pattern merely because Work uses a tool, a person takes notes, software has state, a bacterium responds to its environment, or several Systems participate.

Stop when the available grounds establish the configuration and recovery conditions needed for the decision. A reusable design can settle a design commission. To settle an assessment of a particular performance or plan, the grounds must apply to that Work or WorkPlan.

If `A.15.5` has established an ordinary full kit and no interruption, handoff, support loss, or configuration ambiguity can change entry, stop there. If the configuration is adequate and only the next action during current Work is open, use `A.15.7`. For ordinary preparation and return after an interruption, use `A.15.10` when the purpose, method or unfinished contribution must be recovered; that use does not require a configuration test.

**Not this pattern when.** Use `A.1` to recognize a proposed System, and `B.2` when changed facts require comparison with an established prior whole; `A.2.2` for capability of one admitted holder; `A.15.1` for Work occurrence identity or resumption segmentation; `A.15.2` for the WorkPlan; `A.15.5` for ordinary entry readiness; `A.15.7` for next-action selection; `A.22` for one selected Structure; `C.30` for architecture; the pattern governing a representation; `A.2.4` for the first evidence-use or status-use classification and `A.10` when the bounded source-to-use account must remain replayable; or the applicable domain Method when only its test, threshold, algorithm, safety rule, or intervention is missing.

