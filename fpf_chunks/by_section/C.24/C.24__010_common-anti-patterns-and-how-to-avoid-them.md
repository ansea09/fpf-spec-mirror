---
chunk_kind: "child"
pattern_id: "C.24"
pattern_title: "Plan Tool or Service Calls for a Fixed Action (C.Agent-Tools-CAL)"
section_id: "C.24:8"
section_title: "Common Anti-Patterns and How to Avoid Them"
source_path: "FPF-Spec.md"
output_path: "by_section/C.24/C.24__010_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "C.24 — Plan Tool or Service Calls for a Fixed Action (C.Agent-Tools-CAL)"
  - "C.24:8 — Common Anti-Patterns and How to Avoid Them"
line_start: 74644
line_end: 74654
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

### C.24:8 - Common Anti-Patterns and How to Avoid Them

- **Planning the whole tool lifecycle.** Keep candidate generation, selection, execution, scoring, and publication outside C.24.
- **Route description as Method.** Recover the Method or keep the route in probe state.
- **Plan as execution.** Put actual burn and call facts in Work-side results and the trace.
- **BLP slogan as comparison.** Use C.19.1's probe and any selected comparison; keep a waiver separate or return no scale claim or no scale-based preference.
- **Catch-all policy or profile ref.** Cite the PoolPolicyResult, EmitterPolicy, C.19.1 result, B.3 result, or domain-defined constraint, or omit the branch.
- **Confidence threshold as assurance.** Use a direct condition and cite B.3 only for a named assurance use.
- **Executable adaptation by implication.** Store the binding in a route description; identify any executable adaptation independently.
- **Successful probe as commitment.** Identify who could adopt the route and what their terms require. A reserved decision remains to be made. Prior conditional adoption can settle the route when its conditions hold. Check any separate obligation to decide whether to leave the probe (§4.2). Establish permission to perform the calls at work entry.

