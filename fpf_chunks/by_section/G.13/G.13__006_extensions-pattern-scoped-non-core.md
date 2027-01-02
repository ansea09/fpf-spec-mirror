---
chunk_kind: "child"
pattern_id: "G.13"
pattern_title: "External Interop Hooks for SoTA Discipline Packs (conceptual)"
section_id: "G.13:5"
section_title: "Extensions (pattern‑scoped; non‑core)"
source_path: "FPF-Spec.md"
output_path: "by_section/G.13/G.13__006_extensions-pattern-scoped-non-core.md"
commit_sha: "aebe2cf754b8d505f213b52bab30d3707638f76a"
heading_path:
  - "G.13 — External Interop Hooks for SoTA Discipline Packs (conceptual)"
  - "G.13:5 — Extensions (pattern‑scoped; non‑core)"
line_start: 164650
line_end: 164719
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

### G.13:5 - Extensions (pattern‑scoped; non‑core)

Use `GPatternExtension` blocks with stable **PatternScopeId**s for provider- and method-specific requirements. The blocks identify the required pins, editions and policies. Cite the governing pattern and the provider or method that supplies the meaning or transformation used.

#### G.13:5.1 - `G.13:Ext.ExternalIndexProviderWiring`

- **PatternScopeId:** `G.13:Ext.ExternalIndexProviderWiring`
- **GPatternExtensionId:** `ExternalIndexProviderWiring`
- **GPatternExtensionKind:** `InteropSpecific`
- **GoverningPatternId:** `G.13` (source registration and refresh wiring)
- **Uses:** `{G.13}`
- **⊑/⊑⁺:** `∅`

**RequiredPins/EditionPins/PolicyPins (minimum):**

* `ExternalIndexType`
* `ExternalEdition` *(as published on `ExternalIndexCard@Context`)*
* `Licence?`
* `CoverageScope`
* `ProviderChangePolicyId?` *(if provider‑specific “schema drift” handling exists)*

**RSCRTriggerSetIds / RSCRTriggerKindIds:** `∅` *(covered by `G.13:4.1`)*

**Notes (wiring-only):**

* Provider‑specific ingestion choices (e.g., OpenAlex‑class, Crossref‑class, ORKG‑class, discipline repositories) **must not** become Part-G-wide norms. This module only records which provider cards exist and which editions/policies are pinned.

#### G.13:5.2 - `G.13:Ext.EmbeddingBasedAlignment`

- **PatternScopeId:** `G.13:Ext.EmbeddingBasedAlignment`
- **GPatternExtensionId:** `EmbeddingBasedAlignment`
- **GPatternExtensionKind:** `MethodSpecific`
- **GoverningPatternId:** `G.13` (mapping interface); the selected alignment method governs its transformation and qualification.
- **Uses:** `{G.13, A.19, E.5.2}`
- **⊑/⊑⁺:** `∅`

**RequiredPins/EditionPins/PolicyPins (minimum):**

* `ScaleEmbeddingSpecRef.edition`
* `NormalizationMethodRef.edition?` *(when a declared normalization/representation transform is used)*
* `MappingPolicyRef`
* `EvidenceGraphId?` *(when evidence paths for alignment decisions are published)*

**RSCRTriggerSetIds / RSCRTriggerKindIds:** `∅` *(covered by `G.13:4.1`)*

**Notes (wiring-only):**

* A search by similarity can suggest records worth examining. Establish the relation from the sources independently of the proposed matches. Compare its conditions with the rule. A pair that meets one criterion but fails the other disproves equivalence. A derivation in both directions over the intended range settles it. For observed performance, compare the matches with independent judgements. Include cases on the same topic that differ in the claim, its direction or the conditions of use. To estimate omissions when the relation and rule leave them open, use an existing suitable sample or take one from the source collection without using the search results. Judge relevance from the records, then check which relevant ones the search missed. Limit the finding to the cases examined unless you can justify extending it. Give the transformation and the grounds for using it for this relation. Cite that method and its edition with the applicable `ScaleEmbeddingSpec` and `NormalizationMethod` references. For sensitivity to evidence, hold the claim fixed. Can an admissible change in its support alter the warranted verdict? If so, use that contrast. Otherwise give the grounds for stability or identify what still prevents a comparison. For the comparison you can make, trace what reaches the rule in each case. If the inputs are identical and no one verdict is acceptable in both cases, the rule cannot guarantee a correct answer. Where several verdicts may be acceptable, look at all cases giving that input. Which verdicts would be sound throughout? Different pairs may have different answers in common. For a proposed rule, check the verdict it actually prescribes against the whole group. Where the inputs differ, follow both through the rule and compare its conclusions with what the evidence warrants. For actual responses or unaided discovery, use evidence of performance (§12). Which choice did the selection of records leave open? A given paper can leave the reader to find the decisive passage. To credit the reader with finding the paper independently, trace how the reader searched [before anyone suggested it](https://fpf.tools/G.9:4.2).

#### G.13:5.3 - `G.13:Ext.EntityResolutionAndAliasDocking`

- **PatternScopeId:** `G.13:Ext.EntityResolutionAndAliasDocking`
- **GPatternExtensionId:** `EntityResolutionAndAliasDocking`
- **GPatternExtensionKind:** `InteropSpecific`
- **GoverningPatternId:** `G.13` (mapping interface), `F.18` (naming), `F.17` (UTS); the selected entity-resolution method governs the identity judgement.
- **Uses:** `{F.17, F.18, E.10}`
- **⊑/⊑⁺:** `∅`

**RequiredPins/EditionPins/PolicyPins (minimum):**

* `UTSRowId[]` *(for externally‑sourced entities that become publicly citable)*
* `ExternalIdAliasSetId?` *(keep the provider’s identifiers in their namespace and cite the F.17 rows for FPF public names)*
* `TokenizationPolicyId?`

**RSCRTriggerSetIds / RSCRTriggerKindIds:** `∅` *(covered by `G.13:4.1`)*

**Notes (wiring-only):**

* Establish source-entity identity through the selected resolution method before docking its external identifiers as aliases. Preserve the basis for identifying two records as one entity, or leave that identity unresolved; publishing an alias does not establish it.

