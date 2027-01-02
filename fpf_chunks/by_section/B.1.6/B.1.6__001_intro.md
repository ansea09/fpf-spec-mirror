---
chunk_kind: "child"
pattern_id: "B.1.6"
pattern_title: "Work-Resource Aggregation"
section_id: "B.1.6:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/B.1.6/B.1.6__001_intro.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "B.1.6 — Work-Resource Aggregation"
  - "B.1.6:intro — Intro"
line_start: 49656
line_end: 49669
dependencies:
  - "A.1"
  - "A.10"
  - "A.14"
  - "A.15.1"
  - "A.15.2"
  - "A.15.5"
  - "A.3.1"
  - "A.3.2"
  - "A.3.4"
  - "A.6.1"
  - "B.1"
  - "B.1.4"
  - "B.1.6"
  - "B.2"
  - "B.2-family"
  - "B.2.P"
  - "C.13"
  - "C.16"
  - "C.2.1"
  - "C.27"
  - "C.29"
  - "E.17"
  - "E.24.PUB"
  - "G.11"
  - "G.6"
keywords:
---

## B.1.6 - Work-Resource Aggregation

> **Type:** B-family aggregation pattern
> **Status:** Stable
> **Normativity:** Normative unless marked informative

**Use this when.** You need to design or apply an account combining measured or estimated resource use, such as effort, time, energy, material, information or cost, across identified accounting subjects. To find what you can still promise, include demands on the same stock or capacity across the relevant accounting subjects. These may include dated Work occurrences, A.15.1 temporal or operational Work parts, event-bounded episodes, non-Work carrier phases with an established identity and `PhaseOf` relation, or boundary partitions with the relations needed for their resource account.

**Not this pattern when.** Use `A.3.1` to identify a Method, `A.3.2` for a MethodDescription or reliance on its claims, `A.15.2` for a WorkPlan. Use `A.15.1` for occurrence, temporal and operational Work parts, episodes, retries and resumptions, `A.15.5` for entry readiness including resources and full kit. For time relations alone use `B.1.4`, for transformations `A.3.4`, for whole identity `B.2` and for unclear emergence wording `B.2.P`.

**What goes wrong if missed.** A convenient resource total is taken from a method description, plan, dashboard or phase label without warranted input values, identified accounting subjects and a combination rule that handles any overlap.

**What this buys.** Design the account or justify a total, vector, interval or bound. Establish which uses to count once and when an upper bound suffices. To find what remains available for a new commitment, follow earlier reservations through use and release, and check which demands can coincide (§§2 and 5).

