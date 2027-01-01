---
chunk_kind: "child"
pattern_id: "A.19.SOURCE-SET-SPACE-SUBSTRATE"
pattern_title: "Source-Set and Search/Outcome-Space Substrate"
section_id: "A.19.SOURCE-SET-SPACE-SUBSTRATE:4"
section_title: "Solution"
source_path: "FPF-Spec.md"
output_path: "by_section/A.19.SOURCE-SET-SPACE-SUBSTRATE/A.19.SOURCE-SET-SPACE-SUBSTRATE__008_solution.md"
commit_sha: "6673b6bac5ceacc10f1da24b639b7229d7c60a13"
heading_path:
  - "A.19.SOURCE-SET-SPACE-SUBSTRATE — Source-Set and Search/Outcome-Space Substrate"
  - "A.19.SOURCE-SET-SPACE-SUBSTRATE:4 — Solution"
line_start: 41829
line_end: 42003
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

### A.19.SOURCE-SET-SPACE-SUBSTRATE:4 - Solution

Declare the source set, both space uses and the source-to-outcome relation with its limitations. Add conditional fields or companion declarations when the intended use requires them.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:4.1 - Substrate declaration and related work

Recover the source, spaces and relation under §4.2. Use §0 to distinguish this work from declaring a space, interpreting the relation, choosing what to keep or publishing the selection.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:4.2 - Minimal declaration

The notation below names the required content and conditional fields:

```text
SourceSetSpaceSubstrate := <
  SourceSetFamily?,
  SourceSetRef?,
  SearchSpaceRef,
  OutcomeSpaceRef,
  SpaceRefRelationKind,
  SourceToOutcomeRelation,
  DistortionPosture,
  SourceSetComposition?,
  DerivedViewKind?,
  BasePaletteRef?,
  OutcomeMapRef?,
  SpaceMetricRef?,
  TransitionRelationRef?,
  BridgeDistortionNote?
>
```

Interpret the fields as follows:

- `SourceSetFamily?` names the declared family of the immediate source set and is required for a single-source account. For a composition without a distinguished source, `SourceSetComposition` supplies the source basis by identifying each contributing source, its family and member contribution rule. If the receiving use singles out a primary source, identify that source and retain its family in `SourceSetFamily`.
- `SourceSetRef?` names the declared source set or set result when its identity would otherwise be ambiguous, including when a neighboring governing pattern supplies that identity. For a composition, recover each contributing set through `SourceSetComposition`; add a separate `SourceSetRef` when the receiving use also depends on the identity of a combined set result. A reference may be omitted only when its intended set is otherwise unambiguous.
- `SearchSpaceRef` points to one declared `A.19` `CharacteristicSpace` in the search-side position.
- `OutcomeSpaceRef` points to one declared `A.19` `CharacteristicSpace` in the outcome-side position.
- `SpaceRefRelationKind` states how those two refs relate. In ordinary use, the token is either `sameDeclaredSpaceAs` or `distinctDeclaredSpaceFrom`.
- `SourceToOutcomeRelation` identifies the source members or values, target outcome values, direction and relation mode, with the defining map, model, operation or rule in `carrier`. The mode distinguishes a description, projection, prediction, scoring relation or other declared connection; naming it does not establish that its output is accurate or suitable for a receiving use.
- `DistortionPosture` states the conditions and limits needed by the receiving use. A primary token may organize this account or satisfy a selected interface requirement. It does not make the qualifications mutually exclusive: a learned map may also be uncertain and model-dependent. The local tokens include `transparent-for-current-use`, `lossy-bridge`, `metric/model-dependent`, `transition-dependent`, `uncertainty-bearing`, `learned/adaptive`, and `unstable-under-refresh`.
- `SourceSetComposition`, `DerivedViewKind`, and related `...Kind` values remain declaration fields or controlled field values unless some governing pattern promotes them; they are not automatically independent heads merely because their names end with `Kind`.

The two reference fields designate A.19 spaces. `SpaceRefRelationKind` reports whether their resolved values are the same or distinct under A.19 meaning. Two identifiers or declaration documents may describe the same space; different spellings alone establish no distinction. Recover a changed basis, Scale meaning or other space-defining content before asserting distinctness. This local token field is not itself an A.6.5 reusable relation-kind declaration.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:4.3 - Substrate declaration laws (SS-0..SS-7)

**SS-0 - Required declaration content.**
Treat a line as declared substrate only if one recoverable source-set basis, two recoverable space refs, one explicit ref-to-ref relation kind, one explicit source-to-outcome relation, and one explicit posture are present together.

**SS-1 - Ref typing is preserved.**
`SearchSpaceRef` and `OutcomeSpaceRef` must resolve to declared `A.19` `CharacteristicSpace`. They do not become parallel space kinds, slot aliases, or role claims.

**SS-2 - Source-set recoverability is mandatory.**
The reader must be able to recover the source set and its declared family. For a composition, recover every contributing set, its family and its member contribution rule; identify a primary source only when the receiving use distinguishes one. Use `SourceSetRef`, `SourceSetComposition` or an accessible source that uniquely supplies the needed identities. A family name alone does not resolve several same-family sources.

**SS-3 - Relation requirement must be explicit.**
`SourceToOutcomeRelation` is conforming when its participants, direction, mode and defining map, model, operation or rule are recoverable. Add an interpretive qualifier only when it changes that relation's use.

**SS-4 - Posture honesty is mandatory.**
`DistortionPosture` must say whether the line is transparent for current use or qualified by loss, metric/model dependence, transition dependence, uncertainty, learning/adaptation, or instability under refresh. State all material qualifications, even when one primary token is used for indexing. A token alone supplies no error bound, validation result or permission to rely on the outcome.

**SS-5 - Conditional and qualifier fields stay subordinate.**
`SourceSetComposition`, `DerivedViewKind`, `BasePaletteRef`, `OutcomeMapRef`, `SpaceMetricRef`, `TransitionRelationRef`, and `BridgeDistortionNote` may clarify the substrate, but they do not replace the required declaration content and do not become mandatory everywhere.

**SS-6 - Publication and policy stay outside.**
Publication metadata, shortlist identity, live-pool policy, and enactment policy remain neighboring decisions. A substrate line may feed them, but it does not decide them.

**SS-7 - Admission is fail-closed.**
If the source basis cannot be recovered, either space ref is unresolved, `SpaceRefRelationKind` cannot be chosen, relation direction, mode or carrier remains vague, or a qualification needed by the receiving use is unresolved, then the complete substrate claim is not established. Preserve the recovered source and space facts, state the missing basis and withhold only the use that depends on it. Use the applicable subject pattern when it can supply the missing result.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:4.4 - Profiles

Use one of these ordinary profiles:

- **Shared-space profile.**
  `SearchSpaceRef` and `OutcomeSpaceRef` both resolve to the same declared `CharacteristicSpace`, and `SpaceRefRelationKind = sameDeclaredSpaceAs`.
- **Cross-space profile.**
  `SearchSpaceRef` and `OutcomeSpaceRef` resolve to two distinct declared `CharacteristicSpace` values, and `SpaceRefRelationKind = distinctDeclaredSpaceFrom`.
- **Derived-source supplement.**
  When the use depends on how the set was derived, show how to obtain its members, including any comparisons that decide retention. Use `DerivedViewKind` and `BasePaletteRef` when the receiving use needs that derivation or would otherwise lose the base palette, as §4.7 specifies.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:4.5 - Operational declaration sequence (fail-closed)

When declaring one substrate-bearing line, proceed in this order:

0. **Entry test.** Confirm that the line needs source-set plus search/outcome-space plus relation/posture discipline. If it only needs `CharacteristicSpace` typing, use `A.19`. If it only needs publication or policy, apply the governing pattern that carries that publication or policy question.
1. **Choose or recover the source basis.** Start with the alternatives the terms of the task allow. For a design search without a starting candidate, work back from the required effect to operations that could supply it (C.39.INV §4.4.1). Vary a permitted choice, follow the changes it requires elsewhere and check the combination against the terms. For a claim about the search actually made, trace starting candidates, permitted edits and records of attempts, including rejections. Derive the necessary coverage from the claim. If the work prescribes an archive, use its identity and membership for the stated edition. If several sets contribute, use `SourceSetComposition` to identify them, their families and how their members contribute, including overlaps where they alter the answer. Designate a primary source when the receiving use singles one out. Add `SourceSetRef` or a citation where needed to fix the identity. If the question concerns who chose the coverage, distinguish a prescribed archive from a set or inclusion rule the investigator selected. Use grounds for that choice. A member list can establish the composition regardless of who chose it.

   **What would warrant a conclusion about the full set?** Follow eligibility through generation, examination and retention. At the first loss, could an omitted member supply a missing result, complete a combination or generate a successor that would change the answer? A bound on all omitted members can settle the first question while leaving the others open. For continued search, [trace what the retained alternatives can generate](https://fpf.tools/C.18:4.4.3). To exclude a whole region, look for a property shared by all available starts, preserved by every permitted operation on jointly available inputs and incompatible with every result in that region ([C.18 §4.3a](https://fpf.tools/C.18:4.3a), §5.1 below). Failure to find a member rules out existence only over the domain covered by the argument.

   When joining several views, match entries through the underlying participants and how each entry was derived. Respect shared sources and restrictions on reuse. If the correspondence was lost, retain every jointly possible matching. If no consistent matching exists, recheck the assumptions and data before drawing a conclusion. A conclusion shared by all surviving matchings can settle the use even when the pairing is unknown.
2. **Recover the space refs.** Point `SearchSpaceRef` and `OutcomeSpaceRef` to the declared spaces for the choices or descriptors used in search and the results used in judgement. If either declaration is missing, construct it first (A.19 §0). For §1, the order of tests can be varied while the durations on two workloads are the results to compare.
3. **Choose the ref-to-ref relation kind.** Declare `sameDeclaredSpaceAs` when both references resolve to the same A.19 space by value, and `distinctDeclaredSpaceFrom` when their defining contents establish distinct values. If that identity question is unresolved, retain the uncertainty rather than inferring difference from two declarations.
4. **State the source-to-outcome relation.** Follow the calculation, simulation or trial from the chosen inputs to the reported outcome. For a proposal, construct that step from the observations or predictions the comparison needs. Match outcomes to their sources and conditions. To attribute a difference to the choice under study, trace what else could affect the outcome. Compare under conditions that keep those influences the same or justify how you account for them. Otherwise limit the claim to what the observations establish. For a duration comparison, identify the start and finish events and check which procedures ran on the same workloads. For incomplete observations establish what is still bounded. Evidence that the work was unfinished at a known cutoff gives a lower bound on its duration. A missing reply alone can also reflect a delivery failure. Distinguish a prediction from an observation of the same quantity. Give direction, mode, and carrier. If one named `OutcomeMapRef` or another declared interpretive qualifier carries the relation, cite that qualifier. Otherwise state the relation definition or supplying operation in prose.
5. **State the qualifications.** Identify the loss, model or metric dependence, transition dependence, uncertainty, adaptation or refresh limit that affects the use. For a claim of transparency, hold the reported outcomes fixed. Could a different source assignment, model or allowed error change the conclusion the recipient draws from them? Establish why the conclusion survives the possibilities left open, or state the limitation. Retain every material condition; use a primary token when useful for indexing or required by a selected interface.
6. **Add only needed fields.** Add composition, derived-view, base-palette, metric, transition, or bridge qualifiers only when the case depends on them.
7. **Run the boundary check.** If the line starts deciding publication metadata, shortlist identity, live candidate policy, enactment policy, or interpretive-view organization, stop and apply the pattern that governs that question.

**Incomplete-account result.** An unresolved requirement in steps 1-5 leaves the complete substrate claim unestablished. Apply SS-7: preserve what is known and withhold only uses that require the missing basis. A declared uncertainty is a qualification to preserve, not by itself a failure to identify the substrate.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:4.6 - Canonical rewrite forms

The §4.2 schema can express either profile: both space references may resolve to the same A.19 value or to distinct values. Use a block, prose or an existing model account that makes the source, spaces, relation and limitations recoverable. A new block is not required when that content is already sufficient.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:4.7 - Conditional fields stay conditional

Use `SourceSetComposition` when the account consumes several declared source sets. Identify each contributing set and its family, and state how its members enter the source basis, such as a union or specified subsets when that is the construction.

For a single immediate source, `SourceSetFamily` remains required. For a composition, retain a primary source and its family only when the receiving use distinguishes one. Otherwise the recoverable composition supplies the source basis without inventing a primary family. Neither branch silently changes any contributing set's identity or family.

For example, a comparison may consume the union of declared `Front-F` and `Archive-A` without privileging either. `SourceSetComposition` identifies both sets, their families and the union. No primary `SourceSetFamily` is required; both space refs and the source-to-outcome rule apply to that declared source basis.

Use `DerivedViewKind` only when one derived view is active and the reader must be able to recover that derivation.

Use `BasePaletteRef` only when a derived tradition or palette view would otherwise hide the recoverable base palette.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:4.8 - Qualifier refs stay substrate-side

`OutcomeMapRef`, `SpaceMetricRef`, `TransitionRelationRef`, and `BridgeDistortionNote` are admitted as substrate-side qualifier refs.

Use them when:

- one `OutcomeMapRef` or named declared map ref disciplines the source-to-outcome relation;
- one metric disciplines spread, neighborhood, or comparison claims;
- one `TransitionRelationRef` disciplines dynamic coupling or transfer;
- or one bridge-loss note is the reason the relation is qualified.

These qualifiers help explain the relation. They do not replace the recoverable source basis, the search-side and outcome-side spaces, or the declared relation and its applicable limitations. The source basis may be one set or the composition described in §4.7.

**Can we follow the search in the new coordinates?** Suppose a finite search has known starts and moves and each candidate maps to one position. If the reports start at the beginning and cover every move, keep the permitted starts that give the first reported position. At each step take the permitted successors of the candidates still possible, then keep only those giving the next reported position. If reports can skip moves, allow every intervening sequence consistent with the reporting rule, including before the first report. Include any history and remaining budget that constrain the next move. This retains exactly the possible ends of that reported path when all permitted starts and moves are covered. Each survivor extends an allowed beginning, and every realisation of the path survives each step. Checking pairs of positions separately can switch candidates in the middle without a permitted move.

To predict the position one move later under a given randomised search rule with known transition probabilities, add the chances of all successors mapped to it, for each possible current state. If the totals for each destination agree across all the states that the position can represent, the position suffices for this prediction. If the totals differ, retain the underlying state or average using a justified distribution over the possible states. Include stopping as an outcome. Repeat the comparison after each further move. To predict the next reported position instead, follow each possible course up to the next report, allowing for skipped moves and delay. Add the probabilities of courses giving the same next report. Include the chance of no further report. This calculation needs grounds for the chances of reporting as well as moving. If they are unknown, keep what follows across all reporting rules still possible. The distances between positions alone give neither the moves nor their chances.

The substrate cites the qualifier definition on which it relies. A view can introduce a qualification that concerns only its representation. To compare an alternative source-to-outcome mapping, declare a separate substrate or mark the alternative as hypothetical. When evidence changes where an existing mapping applies, reconsider the conclusions you control. A change to a shared declaration belongs to its authorized maintainer. Follow the mapping actually in force for the use and retain earlier grounds where they still apply.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:4.9 - Descriptor maps and distance definitions dock here, but do not replace the space refs

When a neighboring line already uses `DescriptorMapRef` or `DistanceDefRef`, dock it:

- `DescriptorMapRef` may realize or qualify the search-side or outcome-side representation requirement, as the current line requires;
- `DistanceDefRef` may realize or qualify the metric requirement over that representation on either side, as the current line requires;
- but neither one replaces `SearchSpaceRef` or `OutcomeSpaceRef`;
- and `CharacteristicSpace` remains a different kind from `DescriptorMap`.

Use this rule when a reader could mistake a descriptor map or distance definition for the declared space.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:4.10 - Publication and shipping remain downstream consumers

`G.5` and `G.10` may carry metadata such as `SelectorOutcomeKind`, `SetResultFamily`, `SourceSetFamily`, `SourceSetComposition`, `DerivedViewKind`, and `BasePaletteRef` when one selected or shipped result is being published.

That does not mean `G.5` or `G.10` defines the substrate.

Read the boundary this way:

- this pattern defines the substrate that later publication must preserve;
- `G.5` publishes selector-facing outcome metadata;
- `G.10` ships a Part-G pack with its publication metadata and pins;
- neither one redefines the search-side reference, the outcome-side reference, or the source-to-outcome relation.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:4.11 - Ordinary and heavier use

Stop with the source set, both resolved spaces, their same/distinct relation, the source-to-outcome connection and its applicable limits. Add composition, derivation, map, metric, transition or Bridge detail only when it changes the receiving use. A later view or publication can reuse this account without copying it into another declaration.

#### A.19.SOURCE-SET-SPACE-SUBSTRATE:4.13 - Using the substrate with neighboring patterns

Once the substrate is declared, select the neighboring pattern for the remaining question:

- Use `A.19.DECLARED-SUBSTRATE-INTERPRETIVE-VIEW` when the next requirement is interpretive help over the same substrate. The interpretive view may foreground the line, but it does not become the ontology.
- Use `G.2` when that interpretation becomes palette-first, tradition-facing atlas work. Keep the base palette and the cited substrate recoverable while doing it.
- Use `A.6.P` when one passage collapses source set, space ref, interpretive view, atlas view, or map/ref wording into one umbrella word. Repair the wording back to the substrate declaration before adding more theory.
- Use `F.18` when the problem is label choice or naming-side comparison around this declaration. Naming notes may explain why one head is better named; they do not settle the substrate relation.
- Use `A.0` when the task is cold-reader glossing of these tokens. Glosses explain the terms; the source, spaces, relation and limitations required by §4.2 must still be recoverable from the account.

For another mapping or qualification, distinguish trying an alternative from changing the declaration that governs other users. Apply §4.8 to the affected conclusions and to the maintainer’s decision. Reuse unaffected content.

