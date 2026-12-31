---
chunk_kind: "child"
pattern_id: "G.Core"
pattern_title: "Discipline SoTA Kit Invariants, Defaults and Refresh Triggers (Part G)"
section_id: "G.Core:8"
section_title: "Common anti-patterns and how to avoid them"
source_path: "FPF-Spec.md"
output_path: "by_section/G.Core/G.Core__009_common-anti-patterns-and-how-to-avoid-them.md"
commit_sha: "de15024943881132b766518167456654e7b1f59d"
heading_path:
  - "G.Core — Discipline SoTA Kit Invariants, Defaults and Refresh Triggers (Part G)"
  - "G.Core:8 — Common anti-patterns and how to avoid them"
line_start: 155962
line_end: 155984
dependencies:
  - "A.15.3"
  - "A.19"
  - "A.19.CHR"
  - "A.6.7"
  - "E.10"
  - "E.19"
  - "E.8"
  - "G.0"
  - "G.13"
  - "G.Core"
keywords:
  - "Default Governing Definition Index"
  - "ID continuity"
  - "Part‑G invariants"
  - "RSCR trigger kinds"
  - "core linkage"
  - "delegation-first core"
---

### G.Core:8 - Common anti-patterns and how to avoid them

* **Anti-pattern:** Restating CN‑Spec/CG‑Spec rules inside a `G.x` “for convenience”.
  **Repair.** Cite the applicable specification (`A.19.CN`, `G.0` or both) through `CC‑GCORE‑CN‑CG‑1`.

* **Anti-pattern:** Adding a fourth guard status (“unknown”, “maybe”, “probe-only”) as a separate decision value.
  **Repair.** Use `pass`, `degrade` or `abstain`. When an input is unknown, apply the rule for this case in the specified policy (§4.1). Missing information alone gives no permission to proceed. Where only a probe is permitted, record which rule and branch apply in the audit record.

* **Anti-pattern:** Treating mandatory invariants as “defaults” to centralize them.
  **Repair.** Cite mandatory invariants through their `CC‑GCORE‑*` items and governing definitions. Reserve the Default Governing Definition Index for defaults, including constants and conditional default rules.

* **Anti-pattern:** Turning partial orders into scalar ranks silently.
  **Repair.** Report what the declared comparator established about its operands. To obtain a frontier, apply the dominance rule to the candidate domain (C.18). Use G.5-3 to select candidates or G.5-6 to declare members already fixed for this use. Use an explicit policy for a total order. To rank by a scalar summary, establish that the comparator is admitted for this use (CC‑GCORE‑SET‑1).

* **Anti-pattern:** Competing defaults scattered across multiple patterns.
  **Repair.** Use the Default Governing Definition Index. Refer each duplicate to the one governing definition.

* **Anti-pattern:** Local trigger tokens without canonical mapping.
  **Repair.** Supply or cite a `TriggerAliasMap` with namespace‑qualified aliases.

* **Anti-pattern:** Breaking public CC ids during dedup.
  **Repair.** Keep each public CC ID. Make its entry point to every `CC‑GCORE‑…` item that governs the check (§4.5).

