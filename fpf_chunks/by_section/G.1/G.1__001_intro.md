---
chunk_kind: "child"
pattern_id: "G.1"
pattern_title: "Author a Reusable CG-Frame Generator and Selector Kit"
section_id: "G.1:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/G.1/G.1__001_intro.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "G.1 — Author a Reusable CG-Frame Generator and Selector Kit"
  - "G.1:intro — Intro"
line_start: 157373
line_end: 157391
dependencies:
  - "A.10"
  - "A.15.2"
  - "A.15.3"
  - "A.19.CN"
  - "C.17"
  - "C.18"
  - "C.19"
  - "C.23"
  - "E.10"
  - "E.19"
  - "E.8"
  - "G.0"
  - "G.10"
  - "G.11"
  - "G.2"
  - "G.3"
  - "G.4"
  - "G.5"
  - "G.Core"
keywords:
  - "CGFrameLibraryId"
  - "CGKitId manifest"
  - "RSCR linkage surfaces"
  - "RefreshReadinessCardId"
  - "ShortlistId"
  - "SoTA_SetId"
  - "UTS/Name Cards"
  - "VariantPoolId"
  - "and set-result scaffold"
  - "edition pins"
  - "generator"
  - "generator chassis"
  - "selector"
  - "set-result outcome"
  - "set-return selection"
  - "shipping and refresh boundaries"
  - "six-card kit (M1-M6)"
---

## G.1 - Author a Reusable CG-Frame Generator and Selector Kit

> **Status:** Stable

**Purpose.** Prepare a reusable kit for generating candidates and specifying how to select or return them. Its six linked cards let another user recover the task, the sources of candidates, the selection basis and the result to hand over.
**Normativity.** normative, except sections explicitly marked *informative*
**Stage.** *design‑time* authoring of a generator‑kit with a *run‑time* execution façade (policy‑governed; edition‑aware)
**Primary output.** Publish the six cards `M1…M6` as a reusable CG‑Frame kit. The versioned **kit manifest**, identified by `CGKitId`, binds all six by their card ids.
**Primary hooks.** see **§12 Relations** (notably `G.Core`, `G.0`, `G.2`, `G.5`, `G.10`, `G.11`)
**Working model.** Try the work once from a request a user could receive. Trace where each candidate comes from, what would let the user include or exclude it and what they could return. Explain how the same kit answers the selection question across the jobs it promises to cover (§4.2). Show a run where it helps readers see the connection between the rules and the result. Identify a proposed example as such when there has been no run. Use a formal check when the decision, risk or terms of the order require it (E.8).


**Start here when.** You are authoring a reusable generator, selector, or set-result scaffold rather than a one-off plan, one-off comparison, or tool-specific method recipe. For a single declaration of agreed members, use G.5:4.4b directly.


**Neighboring FPF patterns.** Use `G.2` to gather candidates and `E.8 §11` to establish which solutions are currently undominated for the intended use. Use `G.5` for governed set-return selection, `G.10` for shipping surfaces, `G.11` for refresh wiring, and `F.17` when the result must also land on a human-facing UTS surface.

**Use another pattern when.** For a one-off governed comparison, use `A.19.CPM` to compare an admitted profile pair under an explicit comparator, with `G.0` for comparison legality; use `G.5` for a shortlist. For project alignment, use `A.15`. When authoring a kit, establish which declarations and results each card needs from the others before choosing tools to implement it.

