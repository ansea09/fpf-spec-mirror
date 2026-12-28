---
chunk_kind: "child"
pattern_id: "A.19.SOURCE-SET-SPACE-SUBSTRATE"
pattern_title: "Source-Set and Search/Outcome-Space Substrate"
section_id: "A.19.SOURCE-SET-SPACE-SUBSTRATE:0"
section_title: "Use this when"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.SOURCE-SET-SPACE-SUBSTRATE/A.19.SOURCE-SET-SPACE-SUBSTRATE__002_use-this-when.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "A.19.SOURCE-SET-SPACE-SUBSTRATE — Source-Set and Search/Outcome-Space Substrate"
  - "A.19.SOURCE-SET-SPACE-SUBSTRATE:0 — Use this when"
line_start: 41100
line_end: 41126
dependencies:
  - "A.0"
  - "A.15.7"
  - "A.17"
  - "A.18"
  - "A.19"
  - "A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW"
  - "A.6.P"
  - "C.18"
  - "C.19"
  - "C.24"
  - "G.10"
  - "G.5"
keywords:
  - "DistortionPosture"
  - "SourceSetRef"
  - "SourceToOutcomeRelation"
  - "SpaceRefRelationKind"
  - "distinctDeclaredSpaceFrom"
  - "outcome-side space ref"
  - "sameDeclaredSpaceAs"
  - "search-side space ref"
  - "source set"
  - "source-set/space substrate"
---

### A.19.SOURCE-SET-SPACE-SUBSTRATE:0 - Use this when

Use this pattern when a search, comparison or synthesis requires you to say which sources the work covers and how outcomes depend on them. Identify what the recipient asks about those sources or the wider domain. A record of what a search retained can settle a question about the archive. For a claim about every eligible alternative, establish what makes that record cover them or what other grounds settle the claim. A substrate declaration makes the following choices inspectable.

- one declared source set or composition of source sets still matters and must stay recoverable;
- one search-side space reference and one outcome-side space reference must both be explicit;
- the line must say whether those refs resolve to one declared `CharacteristicSpace` or to two distinct declared `CharacteristicSpace` values;
- the reader must know what the source-to-outcome relation connects, in which direction, and through which declared carrier, declared map ref, or qualifier ref;
- distortion, uncertainty, or error must be specified.

This is the right pattern for QD, OEE, archive/front, or adjacent synthesis lines when the problem is no longer only "what space exists?" and not yet "what shortlist or shipped result do we publish?".

Not this pattern when:

- you only need to declare or compare `CharacteristicSpace` itself, with no source-set or source-to-outcome requirement; use `A.19`;
- you are publishing selector or shipping metadata such as `SelectorOutcomeKind`, `SetResultFamily`, `HandoffKind`, or public shortlist identity; use `G.5` to declare the result, `G.10` to ship it in a Part-G pack and `E.24.PUB` for the publication occurrence and availability;
- you are building one interpretive view over an already-declared substrate; use `A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW` or a local specialization such as `G.2`;
- you need live-pool or frontier-retention policy; use `C.19`. Use `A.15.7` to choose a situation-responsive next action and `C.24` to plan tool or service calls after the action is fixed.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:0.1 - What goes wrong if missed

A published front can hide which candidates were examined. A descriptor or distance can tell you how two candidates compare without telling you which changes could produce one from the other. A learned map can add uncertainty even when both uses refer to the same space.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:0.2 - What this buys

Readers can recover the source set, both space uses and the limits of the mapping. They can tell which conclusions survive a change of presentation and which require another assessment.

