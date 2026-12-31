---
chunk_kind: "child"
pattern_id: "A.19.SOURCE-SET-SPACE-SUBSTRATE"
pattern_title: "Source-Set and Search/Outcome-Space Substrate"
section_id: "A.19.SOURCE-SET-SPACE-SUBSTRATE:5"
section_title: "Archetypal Grounding"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.SOURCE-SET-SPACE-SUBSTRATE/A.19.SOURCE-SET-SPACE-SUBSTRATE__009_archetypal-grounding.md"
commit_sha: "fe60ff6cc53f5f90b645efe78f2f8301315f85d7"
heading_path:
  - "A.19.SOURCE-SET-SPACE-SUBSTRATE — Source-Set and Search/Outcome-Space Substrate"
  - "A.19.SOURCE-SET-SPACE-SUBSTRATE:5 — Archetypal Grounding"
line_start: 41745
line_end: 41812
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

### A.19.SOURCE-SET-SPACE-SUBSTRATE:5 - Archetypal Grounding

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:5.1 - System

One QD line keeps saying that one archive is both the search-side role and the evaluation basis. Downstream readers need to see that the same declared `CharacteristicSpace` can still occupy two different role positions without turning the archive or the descriptor map into the space itself.

In this constructed case, `Archive-12` is the selected candidate set. Here each entry identifies a tested system configuration. Recover the behaviour from its run under the stated conditions. A prediction from its design would require a different account of the mapping. The declared descriptor map assigns behavior Coordinates to its members; the separately declared neighborhood metric is used to assess coverage in that same behavior space.

```text
SourceSetFamily       = Archive
SourceSetRef          = Archive-12
SearchSpaceRef          = BehaviorCharacteristicSpace@ed=12
OutcomeSpaceRef         = BehaviorCharacteristicSpace@ed=12
SpaceRefRelationKind    = sameDeclaredSpaceAs
SourceToOutcomeRelation = QDDescriptorMap@ed=9 assigns each Archive-12 candidate
                          its Coordinates in BehaviorCharacteristicSpace@ed=12;
                          a coverage comparison uses ArchiveNeighborhoodMetric@ed=4
                          on those Coordinates
DistortionPosture       = metric/model-dependent; descriptor realization and
                          neighborhood metric qualifier are active
DescriptorMapRef        = QDDescriptorMap@ed=9
DistanceDefRef          = ArchiveNeighborhoodDistance@ed=4
SpaceMetricRef          = ArchiveNeighborhoodMetric@ed=4
```

The archive identifies the candidate members, and both space references resolve to the same declared `CharacteristicSpace`. The descriptor map and metric let the reader assess coverage by those members under the specified neighborhood rule. To rule out filling a gap, establish what excludes every candidate that could fill it. Use the allowed edits or transition rule to work back from the missing behaviour to possible preceding candidates (§4.5, step 1). Use §4.8 to identify any transition rule the claim relies on. Include several edits if the search permits them. If selection determines which parents can undergo those changes, follow the choices that actually enable them (C.40 §4.8.3). Check whether any such route starts from the available material. Include all the parents an edit needs and establish whether they can be available together. If every possible starting candidate has a property that the gap excludes and all available changes preserve it, even repeated use of those changes cannot fill the gap.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:5.2 - Episteme

When search and use favour different properties, check whether eliminating an alternative during search could discard the best outcome for the user (§4.5). Here the search compares techniques and prerequisites. The team wants to compare the effects of adopting them. In `TraditionComparisonSpace@ed=3` keep a profile unless another covers at least the same techniques with at most as many prerequisites and improves at least one of the two.


```text
SourceSetFamily        = Front
DerivedViewKind        = TraditionFront
BasePaletteRef         = SoTAPaletteDescriptionId
SearchSpaceRef         = TraditionComparisonSpace@ed=3
OutcomeSpaceRef        = AdoptionOutcomeSpace@ed=2
SpaceRefRelationKind   = distinctDeclaredSpaceFrom
SourceToOutcomeRelation = for each retained tradition profile, AdoptionEstimate@ed=1
                          uses the prerequisites for adopting the profile's techniques and the named team's
                          capability and workload facts to estimate adoption cost
                          and expected benefit in AdoptionOutcomeSpace@ed=2
DistortionPosture      = metric/model-dependent; the estimate is conditional on those
                         team and workload facts and omits unmodelled adoption effects
```

Estimate adoption for those survivors. Their front derives from the recoverable palette. `AdoptionEstimate@ed=1` uses the team’s capabilities and workload. For a best choice under the team’s adoption rule, establish that it is at least as good as every eligible profile, including any outside the front. Check which prerequisites the team already meets. Two familiar prerequisites can cost less to satisfy than a single unfamiliar one. An atlas may rearrange the presentation while preserving the mapping and its limits.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:5.3 - Boundary anti-case

One note says only that "the shortlist front is the published result for the current selector result" and names no source-to-outcome relation, no search-side space, no outcome-side space, and no posture.

This is not a substrate declaration. It is publication metadata over one already-selected set.

Check the selector claim against the G.5 declaration. Use G.10 for a Part-G shipment and E.24.PUB to establish what was published and who can obtain it.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:5.4 - Use-situation spread

Use the pattern this way across different working situations:

| Working situation | What to do with this pattern | What must stay explicit | Common miss avoided |
| --- | --- | --- | --- |
| Archive-side QD line where navigation and evaluation stay in one declared behavior space | Use the shared-space profile. Recover the source basis, both space uses, their same-space relation, the source-to-outcome connection and its limitations; add descriptor/metric qualifiers when used. | The archive as source set, both role-refs, the same declared space and applicable qualifications. | Treating the archive or descriptor map as if it were the space itself. |
| Derived tradition/front line that is judged against one different outcome space | Use the cross-space profile. Keep the derivation and base palette recoverable where the receiving use depends on them; add `DerivedViewKind` and `BasePaletteRef` when needed or required by its selected publication contract. | The derived view stays derived, the needed base palette remains recoverable, and the cross-space relation stays explicit. | Letting the visible front replace the base palette or hiding the adoption model's limitations. |
| Learned, adaptive, or uncertainty-bearing line where the space is declared but heavier qualification remains case-bound | Keep the substrate core recoverable and state the uncertainty, adaptation or refresh conditions that affect the receiving use. Add a posture token when the selected interface requires it. | The reader can distinguish the declared substrate from unresolved accuracy, applicability or stability claims. | Pretending every case is either fully transparent or fully described by one metric specification. |
| Shortlist or publication note that only says what set result or publication form is shown or shipped | Do not use this pattern. Use `G.5` for the selector declaration, `G.10` for a Part-G shipment and `E.24.PUB` for the publication form and availability. | The note stays publication-facing instead of imitating substrate depth. | Padding publication metadata with pseudo-substrate language. |

