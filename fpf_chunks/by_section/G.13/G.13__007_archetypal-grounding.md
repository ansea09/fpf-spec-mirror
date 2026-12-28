---
chunk_kind: "child"
pattern_id: "G.13"
pattern_title: "External Interop Hooks for SoTA Discipline Packs (conceptual)"
section_id: "G.13:6"
section_title: "Archetypal grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/G.13/G.13__007_archetypal-grounding.md"
commit_sha: "e63a5140c4c2a88a604bbf739677adb742bd0ecc"
heading_path:
  - "G.13 — External Interop Hooks for SoTA Discipline Packs (conceptual)"
  - "G.13:6 — Archetypal grounding"
line_start: 160462
line_end: 160486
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

### G.13:6 - Archetypal grounding

**Worked mapping.** Suppose a review needs the number of distinct research articles in a named collection first published during 2025, and source-grounded ClaimSheets about their methods. The available index supplies records with `work_id`, `year`, `record_type`, a citation and an abstract. In this illustrative provider contract, `year` means first publication year, `work_id` identifies a work across duplicate records, and `record_type = research_article` is the relevant inclusion class.

Filter the collection by year and class, group qualifying records by `work_id` and count the groups. Three qualifying records with `work_id` values `w1, w1, w2` establish two works in that slice. One further qualifying work outside it raises the lower bound to three. An exact total needs complete coverage or evidence accounting for the remainder. A DHC measurement also requires the C.16 result and C.21 replay basis.

For the ClaimSheets, the citation leads to the article text. The reviewer extracts the method claim with its tested population and conditions under G.2; an abstract that omits those conditions leaves an extraction gap to settle from the article. The count and metadata alone supply no performance claim.

If `work_id` instead identifies an index entry, two distinct entries can still describe a single work. Check which matches are possible. Suppose two entries describe different works and a third duplicates one of them. The three entries represent exactly two works even if the match is unknown. If the third could also describe a new work, the count for these entries is two or three. To settle the exact count, establish whether the third entry describes a different work.

If `year` records ingestion, search across ingestion years and establish which works were first published in 2025. Keep the same coverage limit. The ingestion field alone dates the records, not the articles.

**System.** *Software architecture portfolio design.*
A cache study reports lower latency on a read-only workload. Keep the tactic for investigation. Can the service adopt it when records also change? Cite the index and study editions. In the ClaimSheet retain the workload and tested performance. Use G.3 to type those features. Establish performance under the intended mix of reads and updates or leave that claim open. Include the tactic for deployment with this gap only if the applicable rule permits it and the remaining requirements hold. For a G.5 selection or declaration, give the warranted outcome and its basis. A shipped pack cites the interop surface.

**Episteme.** *Science‑of‑science discipline dashboard.*
A research editor wants the number of completed replication attempts. Suppose an external index includes a project when its replication protocol is registered. The registration entries identify protocols and their declared targets. Suppose five registrations each concern one distinct attempt and the records establish that three of those attempts were complete by the counting date. This establishes at least three completions. Exactly three follows if the other two are known to be incomplete at the counting date and those five are the whole target population.

C.21 §4.1 defines `ReproducibilityRate` for a nonempty set of tested claims. Link attempts to claims and apply the protocol for counting each claim once. Three completions could concern a single claim and leave its replication outcome open (C.21 §6.1). For DHC coordinates use C.16 results and the active C.21 `DHCReplayBasis`. For a series order comparable results by window. For audience publication use G.12 §4.2, Stage C. Cite the index and mapper editions, policy and any feature transformation used. For monitoring and notification apply §4.

**OEE/QD.** *Open‑ended environment generation.*
A teacher needs puzzles that require opening a door. An index splits its barrier tasks into ‘wall only’ and ‘includes a door’. Use the latter tag to find candidates. Can a learner bypass the door? Find an allowed solution and establish that every allowed solution requires opening a door, or rely on a provider rule that establishes both. Apply the same test to tasks from the older edition.

Register the old and new editions of an external task taxonomy on their index cards. In a generator-family registry, cite the mapping that preserves the common barrier category and the source that justifies a door-specific assignment. Coverage and regret describe the search in this example. Neither establishes that a particular puzzle requires opening a door. When the taxonomy edition changes, use G.11 to assess the mappings and downstream uses that depend on it; realign those whose basis no longer suffices.

