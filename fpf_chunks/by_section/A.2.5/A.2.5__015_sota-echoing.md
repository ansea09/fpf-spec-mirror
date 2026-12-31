---
chunk_kind: "child"
pattern_id: "A.2.5"
pattern_title: "SystemRoleAssignmentStateRelation - Assignment-State Recognition for Work Admission"
section_id: "A.2.5:12"
section_title: "SoTA-Echoing"
source_path: "FPF-Spec.md"
output_path: "by_section/A.2.5/A.2.5__015_sota-echoing.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.2.5 — SystemRoleAssignmentStateRelation - Assignment-State Recognition for Work Admission"
  - "A.2.5:12 — SoTA-Echoing"
line_start: 7981
line_end: 7993
dependencies:
  - "A.15"
  - "A.15.1"
  - "A.2"
  - "A.2.1"
  - "A.2.2"
  - "A.2.7"
  - "A.21"
  - "A.6.5"
  - "A.6.REL"
  - "C.3"
keywords:
  - "Work admission"
  - "assignment-state predicate"
  - "assignment-state relation"
  - "evidence boundary"
  - "state condition"
  - "time window"
---

### A.2.5:12 - SoTA-Echoing

| Current or mature line | What it contributes | Practical use in A.2.5 |
|---|---|---|
| [W3C SCXML §§3–4](https://www.w3.org/TR/scxml/), 2015 | Concurrent regions can be active together. A transition can run actions. | **Adapt** for executable models in §4.7. A single current label may hide simultaneous conditions. Recover the transition and its effects before inferring a change of readiness. For a static test use §4.2 directly. |
| Bauer, Leucker and Schallhart, [LTL₃ semantics, Def. 2.4](https://christian.schallhart.net/publications/2011--tosem--runtime-verification-for-ltl-and-tltl.pdf#page=11), and Esparza and Fischer, [§1](https://arxiv.org/html/2508.07963v1), 2025 | The former test continuations of a finite word. The latter give a binary verdict with confidence for an unknown finite Markov chain under stated transition assumptions. | **Adapt** the first comparison in §§4.3 and 4.5 to all histories consistent with observations, including gaps. **Reject** confidence alone as proof of uninterrupted truth. If the rule accepts a risk of error, check whether the stochastic assumptions and confidence suffice for that decision. |
| [Cedar authorization algorithm](https://docs.cedarpolicy.com/auth/authorization.html) | Evaluates the principal, action, resource and context. With no satisfied permit it denies. A policy with an evaluation error is skipped and the error reported. | **Adopt** the distinction in §4.5 between the decision and what was established about the assignment. Neither an error alone nor a role label determines every decision. Recheck how the consumer handles errors when the policy changes. |
| David Mellafe Zuvic, [*Capability Gates Are Not Authorization*, §III-A](https://arxiv.org/abs/2606.28679), 2026 preprint | The audit separates access to a tool from control over the values passed in a call. | **Adapt.** Keep capability in A.2.2. Apply §4.5 to the actual arguments before the effect. Check the deployed configuration when it differs from the audited versions. |
| Siu et al., [*A Framework for Formalizing LLM Agent Security*, §4.3](https://arxiv.org/html/2603.19469v1), 2026 preprint | Task alignment, action alignment, source authorization and data isolation are separate tests. The model assumes oracles. | **Adapt** the four questions in §4.5. For each material check establish what the agent or authorizer can actually determine in time. Reopen the decision on a change of source or recipient (§7). |
| `A.6.REL`, `A.2.1`, `A.19`, `A.2.4`, and `A.10` | FPF already separates relation obtaining, occurrence identity, assignment episodes, characteristic-space predicates, assertions, and evidence use. | Use §4.3 to distinguish state episodes; record an assertion and evidence use only when the receiving use requires them. |

These comparisons guide the choice of checks. A.10 governs reliance on the evidence. A.2.5 supplies the state claim, leaving authority, evaluation and any required assurance to their own rules.

