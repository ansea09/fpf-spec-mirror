---
chunk_kind: "child"
pattern_id: "E.17.1"
pattern_title: "Viewpoint Bundle Library - Reusable Viewpoint Reference Bundles"
section_id: "E.17.1:14"
section_title: "Import, Subset, and Multi-Bundle Coordination"
source_path: "FPF-Spec.md"
output_path: "by_section/E.17.1/E.17.1__015_import-subset-and-multi-bundle-coordination.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "E.17.1 — Viewpoint Bundle Library - Reusable Viewpoint Reference Bundles"
  - "E.17.1:14 — Import, Subset, and Multi-Bundle Coordination"
line_start: 135780
line_end: 135824
dependencies:
  - "A.16.0"
  - "A.22"
  - "A.6.2-A.6.4"
  - "A.6.3.RT"
  - "A.6.3.RT.OE"
  - "A.7"
  - "C.13"
  - "C.2.1"
  - "C.2.2a"
  - "C.29"
  - "E.10"
  - "E.17"
  - "E.17.0"
  - "E.17.2"
  - "E.18"
  - "E.24.PUB"
  - "E.7"
  - "F.9"
  - "F.9.1"
keywords:
---

### E.17.1:14 - Import, Subset, and Multi-Bundle Coordination

Importing a family, selecting a subset and coordinating several families show why viewpoint bundles are useful. Make each choice explicit so that other users can tell what the project has reused and what it has changed.

#### E.17.1:14.1 - Subset selection

A `MultiViewDescribing` use may import only a subset of a bundle's viewpoint references. When it does so, it should declare:

- which ordinary family designator is the source,
- which viewpoint members are in local use,
- and whether the omitted members are unused or are intentionally excluded because the local scope does not require them.

To choose a subset, recover the question the descriptions must answer. Compare it with the concerns each viewpoint addresses (§13.1). Try answering with what a candidate viewpoint requires and what the recipient can already use (E.17.0 §4.8). Could two situations agree on all of it yet require different answers or grounds? Follow the work to the first missing distinction. Which contribution from one part could change what another needs to do? Select viewpoints whose rules together ensure that recipients can derive the answer on the grounds they will have in time. Where the commission requires an explicit statement in a view, check that requirement separately. For an exact answer on a short, complete list of cases, suppose each viewpoint gives one fixed report per case, available in time. Count reports as different when the reader can tell them apart by then. Suppose readers can combine all these distinctions with what they know and gain no other clue from the combination itself. For each pair needing different answers that the reader cannot already distinguish, list the viewpoints whose reports differ. An empty list exposes a gap in the family. Otherwise retain at least one viewpoint from each list. If you miss a list, that pair still looks alike. If every list is covered, all cases left together have the same answer. To recover it, start with the cases consistent with what the reader already knows. Strike out those whose reports disagree with what they receive. If none remain, check the reports and assumptions. Otherwise use the answer of any remaining case. Make the comparison and the answers available in time, or show another way to obtain the result. With variable reports compare whole combinations that can actually arrive together (E.17.0 §4.6.1). A single member may cover a whole service. If the decision depends on how two parts of the service work together, establish that the descriptions can be related under the conditions of that decision. If the catalogue leaves a needed claim uncovered, identify where to obtain it. A commission confined to importing a specified subset ends when its members and provenance are recoverable.

#### E.17.1:14.2 - Local overlays vs new bundles

A local project often wants a small adaptation: one extra concern note, one narrower stakeholder emphasis, one local naming convention. `E.17.1` prefers explicit overlays or new editions over silent mutation.

A practical rule is:

- if the local project selects a subset or adds only didactic/publication material, keep catalogue edition L and its declaration unchanged and declare the local subset or annex; do not treat the overlay as declaration content;
- if the project proposes or adopts a change to viewpoint membership or meaning, identify the proposed or adopted local catalogue edition and its revised family declaration. Issue it when the commission or standing duty calls for publication, through a party authorized for that audience and use.

#### E.17.1:14.3 - Multi-bundle coordination: provenance first, comparison separately

Many description families need more than one bundle, for example:

- one engineering viewpoint family,
- one safety or assurance family,
- and one governance or publication-oriented family.

Preserve the provenance of every imported `U.ViewpointRef` and resolved P by identifying the catalogue edition L, family and member reference. Use L’s scheme even if another library uses the same labels. Provenance establishes no semantic sameness, difference, correspondence, translation, substitution, or admissible comparison by itself.

Identify the P editions or claim subgraphs being compared, the comparison predicate, polarity, scope and participants. Recover how each source interprets the values used by that predicate, then apply its subject method. Different schemes may require a representation or quantity conversion without requiring a semantic Bridge. If the material supports only a lexical or structural contrast (such as members, omissions, order, target criteria or claim-shape differences), state that limited result.

When the comparison or proposed reuse depends on a semantic relation between distinct local senses, resolve their F.17 `SchemeSenseCell` endpoints and establish the F.9 Bridge. Test suitability for the proposed use, direction, rule and tolerated loss (`<u,d,r,t>`, F.9 §4.2). If the grounds settle it, state the affirmative or negative judgement as a separate C.2.1 claim about that Bridge. Otherwise leave suitability open.

For reliance on an affirmative claim, retain the same-use A.10 provenance. Ordinary reliance requires `RelianceDisposition=pass`; when a named assurance claim is current, require its B.3 result with `disposition=supported-for-use` for that bounded use.

If a required meaning, correspondence or reliance ground is missing, withhold the dependent conclusion and retain the supported contrast or exact inquiry. Catalogue provenance identifies the sources in every branch.

#### E.17.1:14.4 - Engineering vs publication families

Some contexts need both engineering viewpoints and publication viewpoints. A shared family designator must preserve the distinction between engineering and publication viewpoints. A family that imports both kinds must keep the namespaces and catalogue origins explicit so that authors can distinguish *how the holon is being understood* from *how a publication face/form chooses to expose that understanding*.

