---
chunk_kind: "child"
pattern_id: "E.17.0"
pattern_title: "Viewpoint and View Recognition for Multi-View Describing"
section_id: "E.17.0:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.0/E.17.0__001_intro.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.17.0 — Viewpoint and View Recognition for Multi-View Describing"
  - "E.17.0:intro — Intro"
line_start: 134921
line_end: 134946
dependencies:
  - "A.22"
  - "A.6.3"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "A.6.5"
  - "C.13"
  - "C.2.1"
  - "C.29"
  - "E.10.D2"
  - "E.17"
  - "E.17.1"
  - "E.17.2"
  - "E.18"
  - "E.24.PUB"
keywords:
---

## E.17.0 - Viewpoint and View Recognition for Multi-View Describing
> **Status:** Stable

**At a glance.** A viewpoint specifies what descriptions made for a purpose must cover. To choose one, start from what the reader needs to decide or explain (§4.8). To recognize an existing view, test the identified account against the specified viewpoint’s rules (§§4.1–4.5). Its label, layout, generation history or place in a bundle can help locate the account.

**Use this when.** Someone needs to choose or construct a viewpoint for a description, or needs to know whether a particular description, model slice, query result, diagram or other claim-bearing episteme qualifies as a view under a given viewpoint.

**What goes wrong if missed.** A `viewpointRef`, familiar face name, generated table, or readable diagram is accepted as a view without testing the viewpoint's concerns and rules. The opposite failure is to rebuild a viewpoint convention, bundle, evaluation package, and publication dossier before an ordinary reuse can proceed.

**What this buys.** A description can be planned before its first instance exists. The author can select an adequate viewpoint or fix the concerns and rules for a new one. Once an episteme E is proposed as a view, the same fixed conformance test applies to a directly authored or derived E. The viewpoint and description retain their own identities.

**First action.** For selection, try answering the reader’s question with the information available to them. Look for changes that would affect the answer or its grounds yet leave that information unchanged. Use §4.8 to decide what the description must distinguish. Use §4.6 if a needed convention must be authored or revised. For recognition, recover candidate E through C.2.1, resolve the existing `U.ViewpointRef` to P, and read the rules fixed by P. The first result of that test is the conformance judgment below.

**Result for the commission.** Select an existing viewpoint whose distinctions serve the use. An answer from an adequate description may suffice. When constructing a viewpoint, give its reference and fix the test a later author can apply. For recognition, identify episteme E and viewpoint edition P. If all P’s required conditions hold, E conforms to P and that same E is a `U.View`. Name any failed requirement that rules out this P. Preserve established conformance to other viewpoints. If the pair is unclear or the available interpretation settles neither result, report what remains unresolved.

**Ordinary stop.** If the next work needs only view recognition, stop after that judgment. Add an occurrence designator, explicit result ValueKind, evaluation package, source-viewing relation, correspondence model, collection or structure, publication occurrence, form, or carrier only when a named receiving use depends on it.

> **Tech-name:** `MultiViewDescribing`
> **Plain-name:** recognizing viewpoints and views in multi-view describing

`MultiViewDescribing` names this pattern's method. It is not a public U-kind, a family record, or an extra entity beside the epistemes and relations recovered below.

**Builds on:** C.2.1 for episteme identity; C.13 for collections; A.22 for selected structures; A.6.5 for relation-signature participant SlotSpecs; A.6.3 for an optional source-to-view construction relation; C.2.1:6 for description and specification use, with E.10.D2 for naming; E.24.PUB for publication; A.6.3.RT/A.6.3.RT.OE for expression construction and C.29 for mathematical representation.

**Used by:** E.17 publication, E.17.1 viewpoint bundles, E.17.2 TEVB, E.18 transformation-flow descriptions, and domain patterns that compare several views.

