---
chunk_kind: "child"
pattern_id: "C.25"
pattern_title: "Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
section_id: "C.25:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/C.25/C.25__001_intro.md"
commit_sha: "471664ac441f48c38a36064dddaed493e9ed5740"
heading_path:
  - "C.25 — Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle"
  - "C.25:intro — Intro"
line_start: 73422
line_end: 73451
dependencies:
  - "A.15"
  - "A.18"
  - "A.2.6"
  - "A.6.1"
  - "B.3"
  - "C.16"
  - "C.16.Q"
  - "C.24"
  - "C.26.3"
keywords:
  - "failure mode"
  - "ility"
  - "mechanisms"
  - "proxy"
  - "quality bundle"
  - "quality family"
  - "scope"
  - "status"
  - "viability envelope"
  - "window"
---

## C.25 - Q-Bundle: Express a Quality Claim as One Characteristic or a Structured Bundle

> **Type:** Definitional (D)
> **Status:** Stable
> **Normativity:** Normative unless marked informative

**Plain-name.** Quality-bundle normal form.

**Builds on.**

- `C.2.1` for the enclosing quality-claim episteme;
- `A.2.6` for scope algebra;
- `A.6.1` for operation-declaration references when current;
- `C.16` / `A.18` for Characteristic and Scale legality.

**Coordinates with.**

- `C.17-C.19` for quality-related measurement families;
- `C.16.P` when characteristic/scale/score wording is not yet recoverable;
- `A.15` to distinguish the Method, WorkPlan and performed Work, and `A.21` for a decision at a gate;
- `C.16.Q` for quality/evaluative-characterization wording before the endpoint is one explicit characteristic, Q-Bundle-shaped claim content, objective, or another governing pattern.

**Use this pattern when** an engineering quality such as availability, resilience, security or maintainability may depend on several contributors that a reader must distinguish.

**First useful move.** What do you need to establish about which system or other subject? Hold a proposed characteristic’s value fixed. What could still change the answer or its required grounds? If one Characteristic on one declared Scale settles the question, state it and stop. If several contributors must hold together, express their connection in one Q-Bundle.

**First result.** Write one readable quality claim about one exact bearer and include only the contributors needed to establish it, explain it or act on it. Ordinary prose can express that structure; no separate template is required. Before dropping several contributors, check what the proposed shorter account still tells its reader (§13).

**Nearest non-use.** Stay with the direct Characteristic pattern when one measure and Scale carry the claim. Use the direct scope, measurement, evidence, assurance, gate, publication, viability-envelope, or temporal pattern when that neighboring question—not quality-family decomposition—is the current work.

