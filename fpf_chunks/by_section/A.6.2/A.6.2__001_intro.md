---
chunk_kind: "child"
pattern_id: "A.6.2"
pattern_title: "Effect-Free Episteme Morphing: Laws for Mathematical Relations Between Epistemes"
section_id: "A.6.2:intro"
section_title: "Intro"
source_path: "FPF-Spec.md"
output_path: "by_section/A.6.2/A.6.2__001_intro.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "A.6.2 — Effect-Free Episteme Morphing: Laws for Mathematical Relations Between Epistemes"
  - "A.6.2:intro — Intro"
line_start: 21471
line_end: 21500
dependencies:
  - "A.6.0"
  - "A.6.1"
  - "A.6.3"
  - "A.6.4"
  - "A.6.5"
  - "C.2.1"
  - "C.29"
  - "C.3"
  - "C.6"
  - "E.10.D2"
  - "E.17"
  - "E.17.0"
  - "E.18"
  - "F.9"
  - "U.Mechanism"
  - "U.Signature"
keywords:
---

## A.6.2 - Effect-Free Episteme Morphing: Laws for Mathematical Relations Between Epistemes
> **Status:** Stable
> **Type:** Definitional pattern

**One-line summary.** Effect-free episteme morphing (EFEM) is a local mathematical discipline for law-constrained arrows between epistemes. It compares what the source and receiving epistemes say, what they concern, and the schemes that make their claims interpretable, then states the allowed ClaimGraph difference. If its rule needs grounding, representation, conformance, or another separately obtaining relation, it names and reads that occurrence without changing it. The declaration, arrow, use claim, operation application, and performed Work remain distinct.

**Use this pattern when** a project needs to state and reuse a law-constrained mathematical relation between two epistemes while keeping that arrow distinct from a claim that it suits one use, an operation application, publication, and performed Work.

**First useful move.** What must the recipient be able to infer or do? If you need only the mathematical relation between two given accounts, go directly to the endpoint comparison below (§4.1). If the receiving account is still to be written about the same subject, use A.6.3. To use one account for a conclusion about a different subject, work back from that conclusion to what the source establishes and what else would connect the two subjects. Draft the claim those grounds support if you need to write the second account. Check any proposed transfer under A.6.4. Where a use is at issue, try it with each account, including a proposed one. Identify the two endpoint epistemes and compare their claim content, EntitiesOfConcern and effective schemes. Trace each needed conclusion back to the claims that could support it. Use that correspondence to propose the arrow rule and test it against the laws below. A direct wording comparison or publication rendering can remain under its own pattern when no such mathematical relation is needed.

**What goes wrong if missed.** A view, retargeting, refinement, representation change, publication rendering, mechanism application, or work occurrence is treated as the same operation, so the project can no longer tell whether the EntityOfConcern changed or only the episteme changed.

**What this buys.** EFEM gives one law-constrained episteme-to-episteme morphism discipline with explicit preserve/retarget mode, boundaries among actual values, declaration-local participant meanings, and references, plus conservativity and composition conditions.

**Builds on.**

* A.6.0 `U.Signature` for subject, vocabulary, laws, and applicability.
* A.6.1 `U.Mechanism`.
* A.6.5 for declaration-local SlotSpecs.
* C.2.1 for `U.Episteme` identity and direct constitution, empirical-grounding, and edition relations.
* E.10.D2 for the EntityOfConcern, Description-episteme, describing-use, and specification-use boundary.
* C.3 plus F.9 for kind-level and cross-local reasoning.

**Used by.**
A.6.3 epistemic viewing; A.6.4 EntityOfConcern retargeting; E.17.0 multi-view describing; E.17 (MVPK); and E.18 structural reinterpretation over transformation-flow structure.

**EntityOfConcern change-mode discipline.** EFEM classifies each arrow as `preserve` or `retarget` by comparing the C.2.1 EntitiesOfConcern resolved from its endpoint references.

**Object settlement.** EFEM and `EpMorphism` are local mathematical classes defined here in the selected formal substrate, not admitted durable U-kinds. `U.Episteme` is reused from C.2.1. An A.6.0 FormalSubstrate signature that declares EFEM vocabulary and laws is a separate episteme; one arrow, one use-specific assertion about that arrow, any operation application, performed Work, and publication remain separate objects under their direct governors.

