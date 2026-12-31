---
chunk_kind: "child"
pattern_id: "B.2.5"
pattern_title: "Supervisor-Subholon Feedback Relation"
section_id: "B.2.5:0"
section_title: "Use This When"
source_path: "FPF-Spec.md"
output_path: "by_section/B.2.5/B.2.5__002_use-this-when.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "B.2.5 — Supervisor-Subholon Feedback Relation"
  - "B.2.5:0 — Use This When"
line_start: 50764
line_end: 50785
dependencies:
  - "A.1"
  - "A.10"
  - "A.12"
  - "A.14"
  - "A.15.1"
  - "A.2.1"
  - "A.20"
  - "A.21"
  - "A.3.3"
  - "A.3.4"
  - "A.6.M"
  - "A.6.RCD"
  - "B.1"
  - "B.2"
  - "B.2.P"
  - "B.3"
  - "C.13"
  - "C.2.1"
  - "C.27"
  - "C.28"
  - "C.29"
  - "C.30.LCA"
  - "E.10"
  - "F.19"
  - "G.6"
keywords:
---

### B.2.5:0 - Use This When

Use this pattern to describe two-sided feedback between one supervising acting system and one or more supervised holons, or to specify that coupling in a proposed control arrangement. If the supervision is conditioned by a local system-role kind or assignment, recover that classification and assignment separately.

What do you need to establish about a specified exchange, supervision of each member, control of an organized whole or a policy to be designed? Select the participants, scope and interval that matter for that question. For a proposed arrangement, work back from the times when a response could still help (§4.4).

**Where did the report first make a difference?** Begin with the proposed work. A forecast of its consequences can already change the plan ([C.43 §4.1.1](https://fpf.tools/C.43:4.1.1)). For that return inside the planner alone use C.43. For supervision, follow an observation into the choice and the response back. Whose state was reported? Did the response reach that same holon? Which rule connected them on that occasion? For a claim about every member, apply §4 to each.

**What goes wrong if missed.** A control diagram, policy note, dashboard, publication channel, or supervisor word starts carrying part-whole, agency, safety, assurance, timing, gate, or architecture claims that belong elsewhere.

**What this buys.** To establish feedback or locate a break, trace an observation into the supervisor’s choice and the resulting influence back to the observed holon. For a proposed policy, check which situations the supervisor must distinguish in time to act (§4.4). Each observation, influence and coupling needs its own grounds.

**Not this pattern when.**

- If the question is a control-structure view, use `C.30.LCA`.
- If the question is architecture or selected structure, use `C.30`, `A.22`, and `C.30.ASV`.
- If the question is reusable dynamics, timing, rate, or temporal validity, use `A.3.3` and `C.27`.
- If the question is causal use, use `C.28`.
- If the question is evidence, provenance, assurance, or a gate decision, use `A.10`, `G.6`, `B.3`, or `A.21` respectively. Use `A.20` for its internal-constraint test in a transformation-flow structure; other constraint claims need their pattern.
- If module or interface wording hides the claim, use `A.6.M` to recover it; use the pattern for an already precise allocation or commitment claim.
- If the question is whole reidentification, use `B.2`.

