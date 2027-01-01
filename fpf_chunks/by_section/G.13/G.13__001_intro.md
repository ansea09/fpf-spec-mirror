---
chunk_kind: "child"
pattern_id: "G.13"
pattern_title: "External Interop Hooks for SoTA Discipline Packs (conceptual)"
section_id: "G.13:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/G.13/G.13__001_intro.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.13 — External Interop Hooks for SoTA Discipline Packs (conceptual)"
  - "G.13:intro — Intro"
line_start: 163177
line_end: 163189
dependencies:
  - "A.18"
  - "A.19"
  - "E.10"
  - "E.18"
  - "E.5.2"
  - "F.17"
  - "F.18"
  - "G.0"
  - "G.12"
  - "G.13"
  - "G.2"
  - "G.7"
  - "G.8"
  - "G.9"
  - "G.Core"
keywords:
  - "CHR-typed SoS features"
  - "ClaimMapperCard@Context"
  - "ExternalIndexCard@Context"
  - "InteropSurface@Context"
  - "RSCRTriggerKindId"
  - "UTS twins"
  - "claim mapper"
  - "edition pins"
  - "embedding spec"
  - "external index"
  - "interop"
  - "mapping policy"
  - "plane map"
  - "telemetry pin"
---

## G.13 - External Interop Hooks for SoTA Discipline Packs (conceptual)

**Use this when.** A SoTA author or downstream consumer needs to derive an FPF input from an external scholarly source. Start at the step where the recipient will use the result. Name the fact, quantity or other input they need. If you already have a source, identify its edition. If you need to find one, look for work where someone obtains this input or records what you could derive it from (G.2 §4.3). Compare what the source records with what the recipient needs to establish. Use §4.3.1 to find out where the same transformation would work again. A sufficient direct source citation needs no interop kit.

Use §4.3 to establish what follows from the source definitions and records. For a reusable mapping, show how to recover the source edition, transformation, outputs and conditions. Publish the required cards and revisions under §4.3.2. Provider-specific ingestion, embedding and entity-resolution methods retain their own grounds; the extensions below identify their required wiring.


**Status.** Stable

**Normativity.** Normative when a `G.13` surface is authored, emitted or consumed. Informative otherwise.



