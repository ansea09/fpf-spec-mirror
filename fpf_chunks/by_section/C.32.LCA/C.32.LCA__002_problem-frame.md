---
chunk_kind: "child"
pattern_id: "C.32.LCA"
pattern_title: "Construct and Compare a Control Architecture"
section_id: "C.32.LCA:1"
section_title: "Problem frame"
source_path: "FPF-Spec.md"
output_path: "by_section/C.32.LCA/C.32.LCA__002_problem-frame.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "C.32.LCA — Construct and Compare a Control Architecture"
  - "C.32.LCA:1 — Problem frame"
line_start: 88741
line_end: 88764
dependencies:
  - "A.3.3.PI"
  - "B.2.5"
  - "C.30.LCA"
  - "C.32"
  - "C.32.MWA.PP"
keywords:
---

### C.32.LCA:1 - Problem frame

Use this pattern when a result depends on decisions and actions that use different information, take different amounts of time, or belong to participants with different authority, and you need to construct or change how those contributions work together.

For a proposed command, trace what the sender can know, who or what can act and what means, authority and time the action needs (§§4.3–4.8). Sections 5.1–5.2 show how to do this.

**First useful move.** Start with a result someone relies on. Pick a demand on the system, or a disturbance that could make it miss that result. If you have no controller yet, work out what would happen without a new action. Trace a possible loss back to what could still alter it, such as an input to the process or the time when it reaches the process. Try changing that input or timing. Use §§4.1–4.4 to work out which action to take and what the decision would need. Follow the response from the information available at the time, through the decision and permitted action, to the receiving result. Check whether the arrangement supplies the conditions along that path. A missing condition directs construction of an alternative; an adequate path can be retained while examining another consequential case or a justified improvement. Follow each proposed change through the same whole.

**What this buys.** The reader obtains comparable control arrangements, the mechanism by which each could obtain the intended result, their conditions and costs, and a reason to retain, select or revise an arrangement. A result can be a simpler incumbent, a bounded proposal, a qualified technical construction, or a finding that the requested outcome is unavailable under the supplied conditions.

The broad subject is functional organization: how contributions combine to obtain a whole result. This pattern develops its **control-architecture branch**. It constructs the organization of observation, decision and intervention, including coordination needed between controllers or participants. A designer can propose functional layers to distribute control responsibilities or choose an undivided controller. An analyst describing the incumbent can group observation and decision functions in a model for comparison. To establish the division in operation, recover which participants actually supply and use each contribution. Layered and multirate control are important alternatives within this question.

The primary working reader is an architect, engineer or operations practitioner who can explain the relevant work and obtain the subject knowledge needed for its consequential claims. The common method requires reasoning about dependencies, time and conditions. A numerical stability or safety claim additionally requires the appropriate control-engineering competence and model.

**Ordinary boundaries.**

- If an available controller or working arrangement already answers the question, use it. A new architecture exercise needs a consequential reason.
- If the question is what control structure a description represents, use **C.30.LCA**. Its result can supply the present arrangement here.
- If the difficulty is functional construction without a control dependence, use **C.32** for the candidate-configuration question or **C.39** for a missing way to obtain the required contribution. Return here when the observation, decision and intervention dependence is the unresolved part.
- If the task is to establish the purpose or legitimate priority itself, obtain that decision from its governing practice and participants. Here the question is how that decision affects feasible control and when feedback requires its reconsideration.
- If a project needs a controller, estimator or safety proof, construct or obtain that technical result. The common architecture method below identifies and uses its necessary contribution; it does not replace the subject mathematics.

A proposed arrangement and an operating arrangement have different evidence. The explanation can justify a candidate before implementation. Claims about its actual effectiveness require observations of its use under the conditions that matter.

