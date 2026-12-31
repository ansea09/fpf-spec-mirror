---
chunk_kind: "child"
pattern_id: "C.24"
pattern_title: "Plan Tool or Service Calls for a Fixed Action (C.Agent-Tools-CAL)"
section_id: "C.24:11"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/C.24/C.24__013_sota-echoing.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "C.24 — Plan Tool or Service Calls for a Fixed Action (C.Agent-Tools-CAL)"
  - "C.24:11 — SoTA-Echoing"
line_start: 73881
line_end: 73897
dependencies:
  - "A.10"
  - "A.15"
  - "A.15.1"
  - "A.15.2"
  - "B.1.6"
  - "B.3"
  - "C.11"
  - "C.16"
  - "C.18"
  - "C.19"
  - "C.25"
  - "C.28"
  - "C.40.JF"
  - "C.44"
  - "C.5"
  - "E.17"
  - "E.23"
  - "E.24.PUB"
  - "G.5"
  - "G.6"
  - "G.9"
  - "U.PromiseContent"
keywords:
  - "agentic tool-use"
  - "call planning"
  - "route probe"
  - "service calls"
---

### C.24:11 - SoTA-Echoing

**Which calls can we afford together and what should we change after a failure?**

| Contribution | Adopted, adapted, or rejected move | Boundary and trade-off |
| --- | --- | --- |
| [Hoffmann, Das and Weng, operational cost semantics, p. 5](https://www.cs.cmu.edu/~janh/papers/HoffmannDW17.pdf#page=5) and [Gottschau et al., Observation 6](https://arxiv.org/pdf/1905.13740#page=5) | Adapt the peak and release calculation to a call and the work still due (§4.1). | Sorting by release here assumes free order and nonnegative depletion. Recompute for dependencies or competing uses. |
| [PyTorch, selective activation checkpointing](https://pytorch.org/blog/activation-checkpointing-techniques/) | Adapt the choice between retaining a value and recomputing it. In §4.2 reopen that choice when the price changes. | Reproduction costs time and may depend on state or access no longer available. An order for evidence of a past event may rule it out. |
| [Wu et al., ToolPlanner](https://aclanthology.org/2024.emnlp-main.1018/), EMNLP 2024 | Adapt the separate checks on task completion and following the instruction (§§4.0–4.2). | Their training feedback leaves open who may adopt a revised plan during work. |
| [Zheng et al., PlanningArena](https://aclanthology.org/2025.acl-long.1499/), ACL 2025 | Adapt the separation of instruction interpretation, tool selection and reasoning to locate the first failed connection (§4.2). | Simulated applications expose different failures. They supply no priorities for this user. |
| [IBM Research, From Grounding to Planning](https://research.ibm.com/publications/from-grounding-to-planning-benchmarking-bottlenecks-in-web-agents), ECAI 2025 | In Mind2Web experiments planning was the larger obstacle. Adopt the separate test of what the plan would achieve (§4.2). | Do not assume the same ordering of difficulties on a live service. |
| [Aghzal et al., Why Do LLM-based Web Agents Fail?](https://arxiv.org/abs/2603.14248), 2026 preprint, §§2–3 | Low-level execution limited their agents on Mind2Web-Live. Check the actual operation and scope for recovery separately (§§4.2–4.3). | Different tasks and interventions leave the cause of a local failure open. |
| [DeepPlanning](https://aclanthology.org/2026.acl-long.335/), ACL 2026 | Adapt the joint treatment of acquiring information, local constraints and the budget for the whole task. Test what remains possible after a probe (§§4.1–4.2). | Weigh an optional probe’s contribution to the plan or its justification against cost, delay and risk. Keep required checks. |
| `C.19.1` current scale-comparison sources and method | **Adopt conditionally:** use Bitter-Lesson pressure only with the probe and a named bearer, scale window, evidence, cost, safety, and uncertainty. | Generality is not a winner by label; local policy and waiver stay separate from empirical comparison. |

Reopen the route when a changed instruction, interface, price, outcome or ability to recover can change the next choice. In the route description, keep only information that affects planning, stopping, reliance or replay.

