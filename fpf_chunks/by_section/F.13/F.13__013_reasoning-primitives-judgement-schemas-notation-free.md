---
chunk_kind: "child"
pattern_id: "F.13"
pattern_title: "Lexical Continuity & Deprecation"
section_id: "F.13:12"
section_title: "Reasoning primitives (judgement schemas, notation‑free)"
source_path: "FPF-Spec.md"
output_path: "by_section/F.13/F.13__013_reasoning-primitives-judgement-schemas-notation-free.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "F.13 — Lexical Continuity & Deprecation"
  - "F.13:12 — Reasoning primitives (judgement schemas, notation‑free)"
line_start: 150639
line_end: 150691
dependencies:
  - "F.1"
  - "F.17"
  - "F.18"
  - "F.2"
  - "F.3"
  - "F.5"
  - "F.7"
  - "F.8"
  - "F.9"
keywords:
  - "deprecation"
  - "historical reading"
  - "lexical continuity"
  - "local aliases"
  - "renaming labels"
  - "retirement"
  - "splitting and merging labels"
---

### F.13:12 - Reasoning primitives (judgement schemas, notation‑free)

Use these schemas to decide which continuity claim the recovered facts support.

Let `meaningOf(ℓ)` recover the exact `<ReferenceScheme, LocalSenseClaim>` projection for one local label use; let `useOf(ℓ)` recover its intended naming use.

Where a value is being named, recover it independently under its subject rule. `pref(t)` denotes the preferred expression for that exact naming use, not a global preferred word.

#### F.13:12.1 - Same‑sense & same‑place

Two expressions with the same `meaningOf`, intended use and independently governed value where applicable may receive a rename. A changed `LocalExpression` still changes the exact F.17 cell. An external label change preserves a cell only when the target coordinate itself is unchanged.



#### F.13:12.2 - Local alias


Under the same conditions, a legacy expression may remain a read-path to `pref(t)`. Retain its coordinate and any source basis. Aliasing does not establish cell identity.

#### F.13:12.3 - Split detection

When the naming decision now separates senses or rows previously covered by one label, record the split and prefer the precise later labels. Use the old passage and its circumstances to distinguish them where possible. Report any readings still possible and what follows under all of them. If an action is proposed, check its grounds under each remaining reading. If the grounds differ, show what warrants the action in each case or what would settle which reading applies in time. Check any further explanation the reader must give, even when the action is the same.

#### F.13:12.4 - Merge admission

Consolidate local labels only after recovering their common semantic projection and use, with the same governed value where applicable. Consolidate comparison-row labels only after establishing duplicate F.7 comparison content. Neither move merges distinct cell coordinates or subject entities.

#### F.13:12.5 - Retirement

Retire a misleading label when no single successor preserves its earlier use. Point historical readers to the relevant meanings or rows.

#### F.13:12.6 - Cross‑context guard

Different `meaningOf` projections do not support a pure rename or alias. A needed semantic correspondence goes to F.9; relation obtaining, a bounded-use claim and reliance are separate questions.

#### F.13:12.7 - Writing discipline

Use the current preferred expression for the exact naming use. Keep aliases for historical reading.

#### F.13:12.8 - Reading resolution

Resolve a legacy label to its earlier meaning and use first, then to any justified present-name read-path. Include an epoch when it changes interpretation. A successor's changed meaning must not replace the old one retroactively.

#### F.13:12.9 - Alias budget

Keep the historical aliases needed by the naming use, with their meanings and editions recoverable and the preferred current designation clear.

#### F.13:12.10 - Row‑level continuity

A Concept-Set display label may change while the exact comparison content and receiving use remain unchanged. Recover changed row content under F.7 first.

When an F.17 UnifiedTermRow's identity-bearing claims change, retain the earlier and corresponding later epistemes under C.2.1/F.17; a stable row designator is not identity proof.

