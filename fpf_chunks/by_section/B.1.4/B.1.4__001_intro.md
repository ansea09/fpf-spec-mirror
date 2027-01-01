---
chunk_kind: "child"
pattern_id: "B.1.4"
pattern_title: "Specify Order-Sensitive or Temporal Aggregation (Γ_ctx, Γ_time)"
section_id: "B.1.4:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.4/B.1.4__001_intro.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "B.1.4 — Specify Order-Sensitive or Temporal Aggregation (Γ_ctx, Γ_time)"
  - "B.1.4:intro — Intro"
line_start: 48088
line_end: 48101
dependencies:
  - "A.14"
  - "A.15.1"
  - "A.15.2"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "B.1"
  - "B.1.1"
  - "B.1.6"
  - "B.2"
  - "B.2.P"
  - "C.13"
  - "C.2.1"
  - "C.27"
  - "C.27.TA"
  - "C.29"
  - "E.18"
  - "E.18.2"
keywords:
---

## B.1.4 - Specify Order-Sensitive or Temporal Aggregation (Γ_ctx, Γ_time)

> **Type:** B-family aggregation pattern
> **Status:** Stable
> **Normativity:** Normative unless marked informative

**Use this when.** Which result depends on the order, timing or coverage of the inputs? Specify the rule or use it to combine ordered steps, arguments, asset histories, phases, rolling windows or time-sliced evidence. For instance, could a replacement arrive too late even if issued before its predecessor expires (§2.1)?

**Not this pattern when.** For ordinary parts and collections use B.1, A.14 and C.13. For episteme identity or edition continuity start with C.2.1. For a method, its description, a plan, dated Work or a Work temporal part or episode use A.3.1, A.3.2, A.15.2 or A.15.1 respectively. B.1.6 covers work-resource accounting and C.27 temporal adequacy of a claim. For changed identity use the subject pattern. For whole reidentification test the existing whole under B.2. Use B.2.P first only when emergence wording hides the claim kind.

**What goes wrong if missed.** A reader may mistake an ordering for parthood, a planned sequence for performed work, a phase for a new whole, or temporal coverage for evidence currentness.

**What this buys.** Determine what the order already settles and which timing differences matter. Can one additional precedence ensure that a usable alternative is available when needed? Can whoever must choose identify a usable alternative in time (§2.1)? Use the same intervals to distinguish covered time from elapsed span.

